# photofinish — orientation for another LLM (or a newcomer)

**What it is:** an FFGL 2.1 effect for Resolume Arena/Avenue that photographs a
clip the way a photo-finish camera photographs a race — one column of sensor,
with the film moving past it. C++17 + GLSL 4.10, CMake, universal macOS
`.bundle` and a Windows `.dll`. MIT. Public at
`github.com/stoatworks-labs/photofinish` since 2026-09-23, released at v0.1.0
on 2026-09-23; v0.1.1 (built 2026-11-28) fixes what Resolume's own clock and
its repeat draws did to the strip and adds six presets in Resolume's own menu.
User guide: `docs/USER-GUIDE.md` (the only copy anyone edits),
rendered to `docs/USER-GUIDE.pdf` and to
https://stoatworks-labs.com/software/photofinish/guide/ by the website's
`build_guides.py`.

`CLAUDE.md` is the command reference — build, render, verify. This file is the
*why*: read it before touching the ring, the column schedule, or anything that
mentions time.

---

## The one idea

**A photo-finish camera has no two-dimensional frame. It has one column of
sensor, and the film moves past it. So the horizontal axis of the picture is
TIME, NOT SPACE.**

Everything the effect is known for is a consequence of that single
substitution, and none of it is coded anywhere:

- anything **static** becomes a horizontal streak, because it is the same
  column written over and over;
- anything **moving** is stretched or squashed by 1/its speed, because the
  faster it crosses the slit the fewer columns it occupies;
- an object crossing at exactly the film speed comes out with its **true
  proportions** — which is why the winner looks normal and the crowd behind is
  smeared;
- an object crossing the *other way* comes out **reversed**, the famous
  backwards runner.

There is exactly one relation underneath all four. An object `b` source pixels
wide, crossing the slit at `v` source pixels per frame, photographed at `c`
columns per frame, occupies

    b · c / v   columns

and the four bullets are that expression at `v = 0`, at general `v`, at `v = c`
and at `v < 0`.

### The discipline

Nothing is warped, blurred or time-displaced on purpose. One column is sampled
per tick and pushed onto a ring, and everything above falls out. **If a term
ever appears whose job is to produce one of those artefacts, the mechanism has
been lost and the term is the evidence.**

Two places where that pressure was real and the answer was to leave it alone:

- **`Slit Width` looks like a blur control and is not.** A slit wider than one
  pixel averages the picture *across the direction of travel*, and because the
  scan axis is time, that average is over the time an object takes to cross the
  slit. It is motion blur in the time axis, arrived at rather than added. It
  does nothing at all to the other axis, which is the giveaway that it is not a
  blur: a real blur control would soften both.
- **A magnified strip is blocks, not a gradient.** At a `Sweep Length` shorter
  than the picture's axis, one ring column covers several output pixels. The
  obvious thing is to interpolate between adjacent columns, and it is wrong:
  two adjacent columns are two *instants*, and a blend of them is a picture of
  a moment nobody sampled. The strip pass uses `texelFetch` and the ring is
  `GL_NEAREST`. A side effect is that `pftest --static` can be a bit-for-bit
  claim at every Sweep Length rather than only at 1:1 — which is how you can
  tell the decision was right rather than merely defensible.

---

## The traps

Ordered by how much time they will cost you.

**The clock overflows a float, and this plugin is a clock with a picture
attached.** Resolume's `SetTime` has been measured at 499,217,238 ms into a
session. A 32-bit float's spacing there is about 0.03 s — larger than a frame —
so any phase computed from absolute time stops resolving anything and the
plugin quietly stops producing columns at an even rate some hours into a show.
Nothing about that shows up in a test that starts at t = 0, which is every test
anybody writes. So: the host's clock is used for the DIFFERENCE between two
frames and for nothing else, every phase is a `double` in 0..1 by construction,
and the only time-like number that reaches a shader is `Blend`, which is also
in 0..1. `pftest --clock` renders the same take from t = 0 and from
499,217,238 ms and requires the two strips to be identical bit for bit. Keep
that check. It is the cheapest insurance in the repo.

**`floor` on an exact-looking number drops a column, once, for ever.** The
harness drives `SetTime( frame / fps )`, so `dt` is the difference of two exact
quotients: `3/60 - 2/60` comes out one ulp *below* `1/60`. With a column period
of exactly one frame — the single most likely setting an operator picks — the
accumulated phase is 0.9999999999999998, `floor` says no column, the next frame
recovers it, and the strip is permanently one column behind where it should be.
It is invisible in a picture. It broke `--ring` on the first run. The fix is a
snap: `n = floor( x + kColumnSnap )`.

**The snap has to be sized against the clock's ORIGIN, not against 1/60.** The
first value tried was 1e-9 and `--clock` failed with it. At 499,217,238 ms a
double's spacing is about 1.1e-10 s, so a frame difference taken there carries
a couple of ulps of error — roughly 1.3e-8 of a column period at 60 fps, which
is *ten times larger* than a 1e-9 snap. `kColumnSnap` is 1e-6 of a column: half
a nanosecond at the fastest column rate, twelve orders of magnitude below
anything the effect can represent, and four orders above the clock's own noise
floor at the far end of a long session. The remainder carried forward is
`x - floor( x + snap )` and is allowed to go very slightly negative, which is
what keeps the snap from throwing away a sliver of phase on every frame.

**`ScopedFBOBinding` does not restore the viewport.** It restores the
framebuffer binding and only that (SDK `b1afaf9`, `FFGLScopedFBOBinding.cpp`).
The slit pass sets a viewport ONE PIXEL WIDE, so without an explicit restore
the strip pass — which draws to the host's own framebuffer and has no buffer of
its own to size itself from — would render a single column of the frame and
leave the rest untouched. `ProcessOpenGL` captures the host viewport up front
and restores it before the strip pass.

**Every `ffglex::Scoped*` binding clears to 0 on scope exit — it does not
restore.** `FFGLFBO::Initialise` sizes its new colour texture under one of
those, so *allocating a buffer silently unbinds your input texture from the
active unit*. The symptom is the dangerous part: correct on every frame except
the one that allocates. Every `Ensure()` happens before anything binds a
texture.

**Reallocating a buffer CLEARS it, and one of ours is the previous frame.**
When the composition changes resolution, both frame copies are reallocated --
and a reallocated `PassBuffer` is cleared on purpose, because a buffer whose
contents are undefined is not "a bit of noise", it is whatever texture memory
the driver handed back. So on that one frame the copy that held the *previous*
frame is suddenly black, and every column taken in it is blended towards black:
at the fastest column rate, a third of the ring, once, reading as a dark band
nobody can account for. `EnsureBuffers` tracks the picture size itself and
clears `framesSeeded` when it moves, which makes the plugin copy the incoming
picture into BOTH buffers for that frame. `pftest --resize` is the guard, and
the audit is what found it -- nothing else would have.

**`ffglex::FFGLFBO::Release()` leaks the colour texture.** It deletes the
framebuffer and the depth renderbuffer, then tests `depthBufferID` a second
time where it plainly meant `colorTextureID`. `PassBuffer::Destroy()` deletes
it first. It matters here rather than being pedantry: the ring is a full
picture-sized RGBA8 buffer and it is reallocated every time the operator moves
`Sweep Length`.

**`FFGLScopedFBOBinding.h` is not in the umbrella header.** `FFGLSDK.h`
includes every other scoped binding and omits that one. Include it by hand; the
symptom is an unknown-type error on `ScopedFBOBinding` and nothing else.

**A float `mod` is not safe for a ring index.** GLSL defines `mod` as
`x - y * floor( x / y )`; where the subtraction lands on an exact multiple, the
division can round a hair below the integer, `floor` takes it down a whole
step, and the result comes back as `y` rather than zero. On a ring that is the
newest column appearing at the oldest end for one frame in a few thousand. The
strip pass uses integer `%` with both operands non-negative — which also keeps
clear of GLSL leaving `%` and `/` undefined on negative operands.

**A ranged parameter cannot have a ranged default.** `SetParamInfo` clamps an
`FF_TYPE_STANDARD` default into 0..1 *before* returning, and `SetParamRange`
can only be called afterwards. So every ranged parameter here is 0..1 and the
conversions live in `Controls.cpp`.

**Override `SetTextParameter` to return `FF_SUCCESS` for the About block.**
`instantiateGL` pushes every declared default back through the setters and
deletes the instance the moment one fails, and `CFFGLPlugin`'s stub is exactly
that failure. Omit it and the plugin cannot be created in any real host while
every in-repo check still passes.

**The plugin registers itself from a file-scope constructor.**
`CFFGLPluginInfo` is never referenced by name, so in a **STATIC** archive the
linker may drop the whole translation unit, giving a bundle that loads, exports
`plugMain`, and reports that it contains no plugins. The core is an **OBJECT**
library for that reason.

**The harness needs a synthetic clock, and this plugin needs it more than most.**
Left to the wall clock the harness renders a hundred frames in a few
milliseconds, so almost no time passes and almost no columns are produced —
the strip comes out empty and every control reads as dead. `oxbow selftest`
shows exactly this from the outside: it renders 120 frames as fast as it can
and does not drive `SetTime`, so its "lit pixels: 0.3%" is the plugin being a
clock, not the plugin being broken.

**The harness declares the clock's UNIT rather than letting the plugin infer
it** — everywhere but `--hostclock`. `SetClockScaleForTest( 1.0 )` says
"seconds" outright. An absolute time handed over in a single frame is genuinely
ambiguous, and an implicit unit is what let the milliseconds-or-seconds bug
through elsewhere in the fleet. The inference path (votes over several frames
against a steady clock) is what a real host puts the plugin through, and since
v0.1.1 `--hostclock` drives it: Resolume's milliseconds, undeclared, from
499,217,238 ms, each instant drawn three times, with `SetWallClockForTest`
saying what the real clock reads at every draw, because a harness that renders
a hundred frames in a few milliseconds has no real clock worth voting against.

**Settling the clock unit SWITCHES CLOCKS, so restate the previous frame's time
on the new one.** Until the vote settles, `NormalisedNow()` answers on the real
clock since the first draw, a fraction of a second; from the frame it settles,
on the host's, which in Resolume is days. `ProcessOpenGL` takes the difference
from the last frame's answer, so on that one frame the step was the gap between
two unrelated clocks, clamped by `kMaxFrameDelta` to a quarter of a second of
columns: about sixty at the default film speed, every one a blend of the same
two pictures, a frozen band scrolling across the strip a moment after the
effect is added. The fix restates `lastNow` as the previous raw time times the
new scale, so the settling frame's step is the host's own. On v0.1.0's code
`--hostclock` counted 163 columns where the declared clock writes 149.

**A draw is not a frame, and the unit vote must measure real time between
FRAMES.** Resolume draws each instant for its preview, its output and a
thumbnail, with the same `SetTime` before each (measured in Arena 7.29 across
the fleet). On the host's clock a repeat asks for no columns anyway. What it
broke was the first few frames, while the vote is undecided and the real clock
runs the film: the real clock moves between a preview draw and an output draw,
so every repeat took columns of its own (copies of one instant), and every
repeat moved the vote's real-time reference into the middle of the frame.
`IsRepeatDraw()` calls a host-time step under `kRepeatSeconds` (0.5 ms, i.e.
2000 fps) a repeat, measured on the host's raw numbers so it works before the
unit is decided; a repeat moves neither the clock, nor the vote, nor `lastNow`,
copies no picture and takes no column. After `kMaxRepeats` (8) in a row the
host's clock has stopped rather than repeated and every draw counts again,
which for a host that never moves its clock means the real clock, as before.

**The whole-ring cap must skip the EARLIEST owed columns.** At a short Sweep
Length and a fast film one frame can owe more columns than the ring holds.
Writing all of them would wrap and leave the newest `ringLength`; v0.1.0 capped
the count and wrote the first `ringLength` instead, the oldest instants of the
frame, so the strip showed the previous frame (under Nearest, all of it) and on
Build the seam stood still. The cap now advances `writePos` and `filled` past
the skipped columns and writes the last `ringLength`, with `blendAt( first + i )`
so each keeps its own instant. **Once is the exception**: it keeps the first
columns of the take, so there the earliest really are the ones to write.
`--overrun` checks it against writing every column, worked out from the ring's
rules alone. The browser demo carries the same change.

**A constructor must take microseconds.** Arena constructs every plugin at its
startup scan, and Arena 7.29 builds a new instance on one thread while it
deinitialises the plugin on another; the SDK re-reads its prototype after the
constructor returns, and a slow constructor is the window that prototype is
deleted in (16 ms crashed Arena on every preset load in a sibling plugin).
v0.1.0 set up its log in the constructor with a shelled `mkdir -p`, 4 to 7 ms,
which also broke on a quote in `$HOME`. The log is now opened by `InitGL`, and
the folder made with mkdir(2) one level at a time. `--construct` times fifty
constructors, the first in the process reported on its own because only the
first ever did the work; it has to be the first Photofinish the process builds,
and it stays out of ctest because a timing on a shared runner can be wrong for
reasons that are not the plugin's.

**`PassBuffer::Clear()` changes the clear colour, and the clear colour is the
host's.** It runs inside `ProcessOpenGL` on every frame that allocates or
empties a buffer: the first, and any change of Sweep Length, Axis or size. It
already handed back the framebuffer and the viewport; v0.1.0 left the clear
colour at transparent black, so the host's next `glClear` went black on exactly
those frames. `--glstate` sets distinctive host values (clear colour, viewport,
pack and unpack alignment) and FFGL's defaults (every binding 0, unit 0 active,
blending off) before `InitGL` and every draw, and counts every way they come
back changed.

**macOS's `/usr/bin/make` (GNU Make 3.81) compares timestamps to the second.**
Proving a new check fails on the old code means swapping an old source in and
the new one back; done inside the same second, make keeps the stale object and
the "old" run is the new code. Delete the `.o` or `touch` the source after each
swap.

**`SetColumnPeriodForTest` exists because a geometric slider cannot land on a
frame period.** Every closed-form check is written at an exact ratio of columns
to frames, and `Time Per Column`'s mapping is `0.5 ms · 1000^t`. The real
control is still what `tools/sweep.py` exercises.

---

## Shape of the code

    source/Controls.*    0..1 host parameters to physical units, and the enums
    source/Strip.*       the column schedule, and the whole of the clock
    source/Shaders.cpp   the three passes, as GLSL
    source/PassBuffer.*  FFGLFBO with the leak fixed (copied from tinsel)
    source/Photofinish.* the plugin: parameters, buffers, the passes
    source/Diag.*        a log file, for the shader that will not compile
    source/ArenaPresets.* writes the presets into Resolume's folder (vendored)
    presets/             Resolume's own presets: arena.json and the XML built from it
    tools/pftest/        the offline harness
    tools/sweep.py       no control is silently dead
    tools/verify.sh      all of it

Three passes:

1. **copy** — picture size. The host's texture into one of two frame buffers,
   resolving `MaxUV` and the half-texel inset once so no later pass has to
   think about either. Two buffers, not one, because a column is generally
   taken at an instant *between* two frames the host delivered.
2. **slit** — ONE COLUMN wide, run once per column the schedule asks for. The
   viewport is `( writePos, 0, 1, rows )`, which is why the slit shader's
   `uv.x` is 0.5 at every fragment and carries nothing.
3. **strip** — output size. Reads the ring with `texelFetch`, oldest to newest
   along the scan axis, with the background under the columns that have not
   been written yet.

**Nothing is mirrored between GLSL and C++.** There is no shared library string
and no probe shader, because the only arithmetic a test needs to assert on is
the column schedule, and that is pure C++ in `Strip.cpp` that never reaches a
shader. The ring's *read* mapping does live only in GLSL, and it is proved
through rendered pixels by `pftest --ring` rather than by a second copy of it
in the harness.

---

## Decisions taken without asking

The brief said decide and write it down. These are the ones a reader will
otherwise wonder about.

**Sub-frame columns are interpolated between the two neighbouring frames, and
`Interpolate` chooses how.** This is the question the spec said not to answer
silently. When the column period is shorter than the frame period, the
intervening columns fall at instants the host never delivered. `Linear` blends
the two frames around each one; `Nearest` takes whichever it is closer to.
Linear is the default because a strip built from nearest-neighbour columns has
visible stair-steps wherever an edge crosses, at exactly the rate the operator
just turned up.

**The honest limit of that, stated plainly:** a linear blend of two frames is
not a picture of the moment between them. If an object crosses the slit in less
than one host frame, the plugin never saw it over the slit and no amount of
interpolation recovers it; if it crosses in a few frames, the blend is a ghost
of two positions rather than one intermediate position. That is not a defect in
the model, it is the consequence of a plugin being handed frames and nothing
else — FFGL has no way to ask for a frame it was not given. `pftest --width` is
therefore written with `Nearest`, where the arithmetic is exact, and
`pftest --interp` checks the blend on flat fields, where "a picture of the
moment between" and "a blend of two frames" are the same thing. The regime
where they differ is not checked because there is no right answer to check
against.

What *is* checked is that the width relation does not care which mode is on.
Over one frame the blends are `1/c, 2/c … 1`, so the frame contributes
`c − (c+1)/2` of the previous picture and `(c+1)/2` of this one, and those sum
to `c` — interpolating between two frames preserves the integral exactly. Two
of `--width`'s cases run under `Linear` and come out at 0.012 of a column
against 0.016 for `Nearest`. That is worth demonstrating rather than asserting,
because it is the reason the check is allowed to use the mode where the
arithmetic is simplest.

**When the column period is LONGER than a frame, columns simply do not
advance.** The spec says "columns repeat"; what that means here is that the
strip stands still for a frame or two and then moves on, rather than the same
column being written twice. The visible result is the same and the ring stays
honest about how many distinct instants it holds.

**`Sync` derives a RATE from the tempo; it does not lock to the bar LINE.**
`SetBeatInfo` gives a plugin a bar *phase* as well as a tempo, and locking the
write head to it would align the sweep to the bar line exactly. It also makes
the head JUMP on a tempo change, on a scrub, and on any host that does not send
the phase (the SDK defaults it to 0) — and a head that jumps tears the strip in
a way that reads as a broken plugin. So `Sync` sets the column period to one
bar (or beat) divided by the ring's length, one sweep takes one bar, and
nothing ever jumps. **The sweep is not aligned to the bar line.** That is a real
limitation and it is the obvious v0.2.

**`Sweep Length` is the ring's LENGTH IN COLUMNS, not a duration.** Two
controls in the spec's Time group — `Time Per Column` and `Sweep Length` —
would be redundant if both were times. `Time Per Column` is the film speed;
`Sweep Length` is how much film you can see at once, from 8 columns to the full
axis. One sweep takes `Sweep Length × Time Per Column` seconds. Below the axis
length the strip is magnified to fill the picture, in blocks.

**`Sweep Length` is quantised to 48 geometric steps.** The ring's indexing is
modulo its own length, so changing the length does not shuffle its contents, it
*reinterprets* them: every column would still hold a real instant and every one
would be filed under the wrong time. Clearing is the only answer that is not
wrong, and an unquantised control would clear on every pixel of a drag. Forty-
eight steps means a nudge usually changes nothing and a real move clears once.

**`Slit Angle` is a SLOPE in normalised picture space, not degrees.** A slope
needs no trigonometry and has no pole — `tan` at 90° is the one value an
operator dragging to the end of a slider would find. ±1 is 45° in normalised
space, which is 45° *on screen* only on a square picture. That is stated rather
than corrected, because correcting it would make the control mean a different
number of pixels on every clip.

**The presets are Resolume's own, not a Preset control inside the plugin.** An
in-plugin preset dropdown brings the whole host-echo mechanism with it
(`hostValues[]`, `seedHostValues`, the three-way "who is writing this
parameter" test — see tinsel's AGENTS.md), and thirteen controls of which four
are the whole effect did not justify that for 0.1.0. Since v0.1.1 the plugin
ships six presets in Resolume's own preset menu instead, which need none of
it: they are ordinary Resolume preset files that set the plugin's parameters
by name. See *Arena-native presets* below.

**No OpenFX port.** Not required for 0.1.0. (The browser demo exists; see *The
browser demo* below.) The OFX port is
genuinely interesting here because OFX *can* ask for other frames — a strip
camera in Resolve could be exact rather than interpolated — and that is worth a
note rather than a rush.

---

## Every numeric check, audited

The brief for this round asked for an explicit pass over every numeric check,
asking of each one: **would this still hold on a different rasteriser, and at a
different raster?** Last round four of six plugins in this fleet shipped checks
calibrated to this Mac's GPU that failed on a GPU-less CI runner, and in all
four cases the test was wrong, not the plugin.

Two shapes were deliberately avoided throughout, on the evidence of the genlock
build, which found two of its own checks wrong this same pass:

- **An edge position found by interpolating to a 50% crossing is not
  translation-invariant.** Its bias comes from the curvature of the transition
  and moves with the very thing being measured. Every width here is an
  *integral over a window containing the whole transition* — a linear
  functional, exact under translation.
- **A thresholded centroid quantises to whole columns**, so the same object can
  read half a column further left at one raster than at another for no reason
  but where the threshold fell. Every centroid here is coverage-weighted.

And the positive discipline: prefer a tolerance derived from a lattice — one
column, one row, one source frame, one 8-bit code — over one fitted to the
number this Mac printed first, and show that the analytic bound sits
comfortably inside it.

| Check | Assertion | Tolerance, and where it comes from | Rasteriser-independent? | Raster-independent? |
|---|---|---|---|---|
| `--schedule` | columns produced over 600 frames `== floor( intervals · c )` | **None — exact equality.** A column is taken every time the running total crosses a whole number, so after `N` columns' worth of time exactly `floor( N )` have been taken | Yes — **no GL at all**. This is the one check a runner with no context can still run | Yes — no raster |
| `--static` | every sample along the time axis equals the first, **bitwise** | **Zero.** Two columns of a still subject are not close, they are the same arithmetic on the same numbers; `texelFetch` keeps the sampler out of it even when magnifying | Yes. No filtered fetch is involved on the path under test | **Run at 320×180, 640×360 and 1280×720**, at 1:1 and magnified, on both axes |
| `--ring` | column `i` holds frame `N − L + i`, **bitwise** | **Zero.** Flat fields carrying their own index: 8 bits in, 8 bits stored, 8 bits out, and the slit's position and the source's filtering are out of the question | Yes | **Run at 320×180, 640×360 and 1024×576**, including a magnifying Sweep Length where one ring column covers several output pixels — the raster-sensitive part of the whole plugin |
| `--clock` | the same take from t=0 and from 499,217,238 ms, **bitwise** | **Zero** | Yes | Run at one raster; the quantity under test is a `double`, not a pixel. Note what it is: a CONSISTENCY check. Both runs being equally wrong would pass it, which is why `--ring` runs the same rig first and is what says the strip is right at all |
| `--interp` | a column at blend `k/4` equals `lerp( was, now, k/4 )` | **One 8-bit code value**, from the ring's storage format. The two fields are 40 and 200 so every quarter blend is an exact code and the expectation is an integer | Yes. Flat fields, so no interpolation of the *source* happens anywhere | Run at 320×180 and 1280×720 |
| `--width` | integrated coverage `== b · c / v` | **One column**, which is the finest thing a strip can represent. The analytic quantisation bound is printed and asserted to be under a quarter of it; worst observed **0.122** | Yes. The measurement is a sum of code values; the bar's ramps are one column period wide, which makes the sum a partition of unity and so exact for every sampling phase | **Run at 320×180 and 1280×720**, at four column rates, under both interpolation modes, and including a non-integer speed so nothing can be passing by landing on whole pixels |
| `--matched` | rendered width `== b`, in absolute pixels | **One column**, as above; analytic bound **0.220** at the fastest rate | Yes | **Run at 320×180 and 1280×720 with the SAME absolute pixel sizes** — a 64-pixel object must come out 64 pixels wide at both |
| `--reverse` | skewness of the strip `== ∓` skewness of the object | **0.03**, stated. The *derived* part — the worst that sampling the object's profile on the strip's own column lattice can move its skewness, maximised over 64 phases — is computed each run and asserted to be inside it; it comes out **0.0001** | Yes. Skewness is dimensionless and invariant under the stretch, translation and scaling the strip applies, so the expected number is a property of the object alone. The expected value is obtained by integrating *the same function the card is drawn from*, never a constant typed in | Run at 320×180 and 1280×720 |
| `--sync` | one whole sweep per bar, and per beat | **Exact**: full one frame after a bar, not full one frame before | Yes | **Run at two ring lengths** (320 and 1024), so the derived column period is a different number each time |
| `--slit` | the slit reads the column it says it does: on the band 255, one band-width off 0, **bitwise**, on both axes; a leaned slit crosses the band at the row the geometry names; `N` taps over a one-pixel line give exactly `1/N` of full scale | **Zero** on position (a band is 255 and everything else is 0, so there is no tolerance to have); **one row** on the lean, from the lattice — the strip cannot locate something along the slit to better than the sample it is made of; **one 8-bit code value** on the width | Yes. The position readings are exact fetches; the lean is a **coverage-weighted** centroid, never a thresholded one | The position and width readings run at 320×180 on both axes; **the lean runs at 320×180 and 1280×720**, because the predicted row scales with the picture's height and a formula quietly fitted to 180 rows would show up at 720. It does not: 0.031 and 0.000 of a row |
| `--resize` | no column is darkened when the composition changes resolution mid-take | **Exact**: white in, white out, so any value below 255 is the defect | Yes | The check IS a raster change — 320×180 in, 400×200 in, with the output left at 320×180 |
| `--construct` | the first constructor in the process, and the slowest of fifty, take under a millisecond | **One millisecond**, stated: two orders above what declaring eighteen parameters costs (tens of µs here) and an order below the 11 ms Arena took to overtake a sibling's 16 ms constructor | Yes — **no GL at all**. But it is a TIMING, so it is not in ctest: a shared runner can be slow for reasons that are not the plugin | Yes — no raster |
| `--glstate` | after `InitGL` and every draw, the host's framebuffer, viewport, clear colour, pack/unpack alignment, blend, program, VAO, array buffer, active unit and units 0–7 come back as they were | **Zero.** A count of state left different; there is nothing to be near | Yes. It reads GL state, not pixels | Run at 320×180 through the frames that allocate: the first, a Sweep Length change, an Axis flip and a resolution change (320×180 → 400×200) |
| `--hostclock` | Resolume's clock (ms, undeclared, 499,217,238 ms in, each instant drawn three times, the real clock moving 2 ms between draws) gives the declared clock's column count and head **exactly**, the same strip column for column, and three draws against one the same picture **bitwise** | **Zero** | Yes. The count and head are plugin state; the strips are stamped flat fields; the x3-vs-x1 comparison is a picture against itself | Run at 320×180, half full (150 frames) and wrapped (500), and at the fastest film speed for x3 against x1 |
| `--overrun` | a frame owing 20 columns into an 8-column ring leaves the head, and every block, where writing all 20 would; Once keeps the first columns | **One 8-bit code value**, from the ring's storage; the fields are 40 and 200 so every blend k/20 is an exact code. The head is **exact** | Yes. Flat fields | Run at 320×180 under Scroll (Linear and Nearest), Build and Once |
| `--repeat N` | not a check: every check, `--out`, `--pipe` and `--bench` with each frame drawn N times under the same `SetTime` | verify.sh runs the whole suite at `--repeat 3`, and four looks drawn once and three times must be **byte-identical** PNGs | Yes | As the checks it runs |
| `--negative` | nine perturbations, asserted to FAIL | n/a | Yes | Run at 320×180 |
| `--bench` | — | **Not pass/fail.** There is no threshold worth asserting on somebody else's GPU | — | — |

The four checks added in v0.1.1 have no perturbation in `--negative`. Each was
shown to fail instead on v0.1.0's code, which carried the very defect it guards
(see the make trap above before repeating that).

### The negative controls

A check that cannot fail is not a check. `pftest --negative` perturbs the model
or the input by an amount a real defect would produce and asserts the relevant
assertion rejects it:

1. a column rate **15% out** — `--width` must reject it (it is 24 columns out)
2. a column rate **1% out** — `--width` must reject that too, which is the
   interesting boundary: a one-column tolerance on a 160-column measurement is
   about 0.6%, so if 1% got through the tolerance would be too loose for the
   size of the thing being measured
3. an **off-by-one in the ring's read index** — `--ring` must reject it (319 of
   319 columns mismatch)
4. **no interpolation**, judged against the interpolated expectation — 80 code
   values out
5. **a moving picture**, judged as a still one — 242 code values out
6. **two takes that went the same way**, judged as two directions — the
   opposite-signs assertion must fail
7. a column period **15% out** in the schedule itself, with no GL — 599 columns
   against 688
8. **a genuinely black previous frame**, judged by `--resize`'s own
   measurement. The reseed cannot be switched off from the harness, so the
   situation it prevents is reproduced instead — one black frame followed by
   white ones is exactly what a reallocated frame copy looks like from the
   ring's side

9. **a slit one pixel out of position** — the tightest spatial discrimination
   here: on a four-pixel band, the last texel centre inside reads 255 and the
   first outside reads 0

All nine reject. If one of them ever stops rejecting, the check it belongs to
has gone soft and the number it prints means nothing.

### What the audit changed

- `--schedule` was originally "within one column of `c × intervals`". It is now
  exact equality with `floor( c × intervals )`. The old form would have passed a
  plugin that systematically dropped one column in every run.
- `kColumnSnap` was 1e-9 and `--clock` failed. Sizing it against the clock's
  origin rather than against a frame period is the fix, and the reasoning is in
  `Strip.h` so the next person does not shrink it back.
- The `--width` bar was going to have hard edges, which leaves a genuine half-
  column of sampling-phase noise in every reading — exactly the kind of number
  that gets absorbed into a tolerance and then fails somewhere else. Ramps one
  column period wide make the integral a partition of unity and exact for every
  phase. The observed error dropped to 0.016 columns.
- `--reverse` was going to compare against the closed-form skewness of a
  triangle (−0.5657). It compares against the numerically integrated skewness
  of the actual profile instead, so softening the object's edges to stop it
  aliasing cannot silently invalidate the expected value.
- `--slit` did not exist either, and the gap it fills is the worst kind: every
  other check places the slit at a texel centre and then measures TIME, and the
  width of a bar's crossing does not depend on where the slit is. **A slit
  reading the wrong column of the source would have passed every single one of
  them.** It is now the only check here that measures space.
- `--resize` did not exist until the audit asked what happens when the picture
  changes size. The answer was a real defect: both frame copies are
  reallocated, a reallocated buffer is cleared, so whichever held the previous
  frame goes black and every column taken in that one frame is blended towards
  black — at the fastest column rate, a third of the ring, once, reading as a
  dark band nobody can account for. The fix is three lines and a tracked
  picture size; the check is what found it.
- The first version of `--resize` failed on a correct plugin, because the
  resize also rebuilds the RING, so the output's 320 pixels map onto 400 slots
  and everything past the written ones is legitimately the black background.
  It reads only the written region now. Worth recording as the shape of an
  easy mistake: a check whose first run fails is not automatically a bug found.
- `--width` and `--matched` were wrapping the ring on the faster cases, which
  means the integral was of two halves of two different crossings — a number
  with no meaning that was nonetheless close enough to look like a pass on the
  slower ones. They now plan the take so the ring cannot wrap, and say so
  loudly if it does.
- **0.1.1.** Every check up to then declared its clock and drew each frame
  once, which is the one thing Resolume never does. `--hostclock` is the first
  that does neither, and it found two defects at once on v0.1.0's code: the
  settling frame's burst (163 columns where there should be 149, 17 of 320
  wrong) and repeat draws taking columns of their own (three draws against one,
  10,451 of 57,600 pixels different). `--overrun` found the whole-ring cap
  writing the oldest columns, `--glstate` the clear colour, and `--construct`
  the shell in the constructor. All four are in the traps above.

### One thing the audit did check, by breaking the plugin

A check that runs a *copy* of the code proves nothing about what ships. The
harness drives the real `Photofinish` class and the real `Shaders.cpp` strings,
and that was confirmed rather than assumed: adding `+ 1` to the strip pass's
ring index — one character in the shipped GLSL — fails five of `--ring`'s eight
configurations. Nothing was left behind; it is recorded here so the next person
does not have to wonder.

`--clock` passes under that mutation, and correctly: both runs are equally
wrong, so they are still identical. It is a consistency check, not a
correctness one, and `--ring` is what says the strip is right at all.

### What this audit does NOT cover

- **The GPU-less rasteriser is no longer a gap (2026-09-23).** `ci.yml` ran on GitHub's macOS runner, which has no GPU, so
  the harness ran on Apple's software renderer. All twelve of v0.1.0's ctest checks
  (`--schedule`, `--static`, `--ring`, `--clock`, `--interp`, `--width`,
  `--matched`, `--reverse`, `--sync`, `--slit`, `--resize`, `--negative`) and
  the control sweep (`tools/sweep.py --size 160x90 --frames 24`) passed there.
  The argument above — that none of these checks *can* depend on the
  rasteriser — has held on a second one. ctest now has fifteen (`--glstate`,
  `--hostclock` and `--overrun` added; `--construct` left out on purpose).
- **Nothing here has run on Intel.** The build is universal and `lipo` says so,
  but only the arm64 slice has ever executed.
- The `--reverse` tolerance of 0.03 is the one number in the table that is
  stated rather than derived. The derived bound inside it (0.0001) is computed
  every run, so if the sampling ever gets coarse enough to matter the check will
  say so before it fails.

---

## What is genuinely verified, and what is assumed

**Verified, by measurement, on this machine (Apple Silicon, macOS 26.4,
`4.1 Metal - 90.5`):**

- **120 assertions**, all passing, across sixteen check suites, and the whole
  suite again with every frame drawn three times. The headline numbers are in
  the table above and `tools/verify.sh` prints them on every run.
- **Resolume's own clock gives the declared clock's strip** — milliseconds,
  undeclared, 499,217,238 ms in, each instant drawn three times: the same
  column count and head exactly, 0 of 320 columns different, and three draws
  against one bit-identical (`--hostclock`).
- **The host's GL state comes back as it was** — 0 changes over every
  `InitGL` and draw of `--glstate`'s six cases, the allocating frames included.
- **A constructor takes microseconds** — tens of µs, the first in the process
  included, against a one-millisecond limit (`--construct`).
- **A still picture renders as bitwise-constant streaks** — 0 code values of
  difference over 2.3 million samples, at three rasters, at 1:1 and magnified,
  on both axes, and with a wide and leaned slit.
- **The ring holds the right frames in the right order** — 0 wrong columns over
  8 configurations at 3 rasters, including a magnifying Sweep Length, both
  fill modes, reversed, and the partly-filled case.
- **The rendered width follows `b · c / v`** to 0.016 columns, against a
  tolerance of one column and an analytic quantisation bound of 0.122.
- **An object at the film speed keeps its own proportions** to 0.031 columns,
  and one at twice the film speed comes out at 0.5002 of its width.
- **The two directions are mirror images** — skewness matches the object's own
  to 0.0002, against a lattice bound of 0.0001.
- **The clock survives 5.8 days** — the same take from t = 0 and from
  499,217,238 ms is bit-identical, including at the fastest column rate.
- **The slit is where it says it is** — bitwise on the band and bitwise black
  one band-width off, on both axes; a leaned slit crosses the band 0.031 of a
  row from where the geometry puts it at 320×180 and 0.000 at 1280×720; and
  `N` taps over a one-pixel line come
  back at exactly `1/N` of full scale for N = 1, 3, 8, 18 and 64.
- **No dead controls.** All **13** measurably change the picture
  (`tools/sweep.py`), with no CONTEXT table at all — which is itself a claim:
  every control reads on the defaults, because the defaults are a slit in the
  middle of a moving picture and that is the whole effect.
- **The build is universal and exports `plugMain`** — `lipo` reports
  `x86_64 arm64`, `nm -gU` finds `_plugMain`.
- **It registers, instantiates and renders 120 frames in a real FFGL host** —
  `oxbow selftest`, which also confirms the name, the id and the type a host
  sees: `SW Photofinish`, `PF01`, `effect`.
- **On GitHub (2026-09-23):** every ctest check and the control sweep passed on
  the GPU-less macOS runner (Apple's software renderer — see the audit above),
  and the Windows x64 DLL compiled with MSVC, in `ci.yml` and `release.yml`.
- **18 parameters** (`pftest --list`): the 13 controls and a five-entry About
  block (About, User guide, Project page, Source on GitHub, Support the work).
  `source/StoatworksAbout.h` is generated by stoatworks-backend's
  `sync-about.py` and `ATTRIBUTIONS.md` by `sync-attributions.py`; the project
  is registered in the website's projects.json (beta, with a guide) and in the
  backend's sync-about TARGETS, names.json, visibility.json and derived.json.
- **macOS, in Resolume Arena 7.29** (Apple M4 Max, 2026-11-28): a local v0.1.1
  build, driven through Arena's REST API. All six Arena-native presets are
  listed and recall exactly. Drawn there on a still test card only.
- **Windows, v0.1.1:** In Resolume Arena 7.27.1 on software rendering, v0.1.1 passes the fleet's Arena gate: it loads, draws and stays up, 9 controls change the picture, and all 6 presets are listed and recall exactly. Time Per Column, Fill, Background and Interpolate can't show anything on the gate's one still picture (a strip camera pointed at a still writes the same column every time); `tools/sweep.py` checks them on moving video.
- **Windows, in Resolume Arena 7.27.1** (win-lab, llvmpipe, 2026-09-23): a CI build loads, registers as `SW Photofinish` / `PF01` / effect, matches all 19 host parameters and renders — 8 of 9 gate checks. The time controls (Time Per Column, Interpolate, Fill, Background, Freeze) read dead on the gate's still picture, which a strip camera turns into identical streaks at any setting; the sweep proves them live on a moving card.
- **The render cost** (`pftest --bench --frames 200`, after a 20-frame warm-up,
  `glFinish` on both sides):

  | | ms/frame, default rate | ms/frame, fastest rate | % of a 60fps frame |
  | --- | --- | --- | --- |
  | 1280×720 | 0.174 | 0.200 | 1.0–1.2% |
  | 1920×1080 | 0.265 | 0.289 | 1.6–1.7% |
  | 3840×2160 | 0.963 | 1.029 | 5.8–6.2% |

  The two columns are four columns a frame and thirty-three. The cost barely
  moves, which is worth knowing: a column draw is one pixel wide, so the
  per-column work is draw-call overhead rather than fill, and the frame is
  dominated by the copy and the strip pass.

  Three draws a frame, as Resolume draws (`--bench --repeat 3`), cost about
  1.1 ms at 4K, down from about 1.45 ms in v0.1.0: a repeat skips the copy
  and takes no columns, so it is little more than the strip pass.

**Assumed, or not yet done:**

- **Never watched on moving video in Resolume.** On macOS the only Arena run
  (7.29, v0.1.1) went through the REST API and drew the presets on a still
  test card. Everything about the strip on moving pictures was compiled,
  rendered and measured offline against the real plugin class in a headless
  CGL context, plus one load in the fleet's own `oxbow` host. How the
  parameters *present* — whether three groups read sensibly in the inspector,
  whether `Sweep Length` clearing the strip mid-drag is acceptable in
  practice, whether `Time Per Column` wants a different curve once somebody
  has their hand on it — is untested.
- **Never run on an Intel Mac.** The build is universal and `lipo` says so, but
  only the arm64 slice has ever executed. The render cost above is macOS
  (Apple Silicon) only.
- **The host's clock unit is checked offline, not watched.** The
  milliseconds-or-seconds calibration is the fleet's, copied. Since v0.1.1
  `--hostclock` exercises the inference path against what Resolume was
  measured sending (milliseconds, undeclared, days in, each instant drawn
  three times), and it was wrong there in two ways until then. It has still
  not been watched settling on moving video in a real host. It remains the
  single most consequential path in the plugin: get the unit wrong by a
  factor of a thousand and every frame asks for a thousand times too many
  columns.
- **`Sync` has never seen a real `SetBeatInfo`.** The check runs at the SDK's
  default 120 bpm, which is what a host that never calls it leaves in place. A
  tempo change mid-take has not been tried.
- **No bar-line lock, no in-plugin preset control, no OpenFX.** See the
  decisions above.

---

## Arena-native presets (0.1.1)

Resolume's own preset menu is a folder of XML files,
`Documents/Resolume <Edition>/Presets/Video Effects/SW Photofinish/`, read once
when Resolume starts. The plugin writes its six there itself, from the end of
its constructor: Arena's plugin scan constructs it before Arena lists presets,
so they appear on the very first launch, with nothing to install.

    presets/arena.json            what the presets are (names + values, by control name, plus keep/leave)
    presets/arena-schema.json     what Arena calls each control, harvested from a running Arena
    presets/arena/**.xml          generated from the two, committed, compiled into the plugin
    cmake/ArenaPresets.cmake      turns the XML into a C++ array (vendored)
    source/ArenaPresets.{h,cpp}   writes them out under a ledger (vendored)

The kit is `stoatworks-backend/resolume-presets/` (MIT). Fix the vendored
copies there and re-run its `sync.sh`, never here. Its `arena_presets.py` has
`harvest` (the schema, from a running Arena), `build` (the XML), `check` (in a
running Arena: every preset listed, and recalling each gives the values asked
for) and `shots`.

**To change a preset:** edit `presets/arena.json`, run
`arena_presets.py build .`, then build. Each XML is a `CMAKE_CONFIGURE_DEPENDS`,
so an edited one re-runs CMake's configure on the next build and the new bytes
are compiled in. `tools/verify.sh`'s "Arena presets" step runs
`arena_presets.py build . --check` and fails if the committed XML is not what
`arena.json` says; it skips, saying the XML is unchecked, on a machine without
the kit (`ARENA_PRESETS_KIT` points it elsewhere). A new control, or a renamed
one, needs a fresh `harvest` first.

**What the installer does.** `stoatworks::arena_presets::installBundled()` is
the last thing the constructor does, and runs once per process
(`std::call_once`). Outside Arena and Avenue it returns before writing or
logging anything, which is also why `--construct` can hold the constructor to
microseconds: the harness is not Arena. Inside Resolume it is the one piece of
disk work a constructor does, at the plugin scan, where no instance is being
torn down beside it. Its ledger,
`~/Library/Application Support/Stoatworks/arena-presets/PF01-<edition>.txt`
(`%APPDATA%\Stoatworks\arena-presets\` on Windows), is what lets it replace only
a preset it wrote and nobody edited: an edited one keeps the edit, a deleted
one stays deleted, a file of the same name it never wrote is left alone, and a
missing `SW Photofinish` folder means a fresh install of all six.
`STOATWORKS_ARENA_PRESETS=off` stops it. Every failure is logged and swallowed.

**Its log line opens the log early.** The installer logs through `presetLog`,
which calls `diag::init()` first, so in Resolume its one line ("arena presets:
... written, ... updated, ...") can open the log from the first constructor,
before any `InitGL`. It logs only when it did something, failed, or was
switched off; once the ledger says this exact set is installed, it costs one small file read
and says nothing.

**What the presets set and leave.** `keep` is Opacity, Slit Position, Axis,
Direction, Mix and Freeze: they depend on the footage and the show, and no
preset stores them. Every preset that sets Time Per Column also sets
Sync = Free, because Beat and Bar ignore it; **Beat Sweep** sets Sync = Beat and
`leave`s Time Per Column, so the operator's own film speed is still there on
the way back to Free. A preset that changes Sweep Length clears the strip, as
the slider does. **Once is deliberately in no preset**: it fills one pass and
holds, and only a Sweep Length or Axis change starts it again.

Proved on macOS in Arena 7.29 (Apple M4 Max), a local build driven through
Arena's REST API: all six listed and recalled exactly. They were drawn there
on a still test card, so none of their moving-video behaviour has been seen in
Resolume; `pftest` is where that is checked.

---

## The browser demo

`demo/` is the page at **photofinish-demo.stoatworks-labs.com**, built on the
shared kit in `infrastructure/stoatworks-backend/resolume-demo/` (vendored into
`demo/vendor/` by its `sync.sh` — fix a kit bug there, never here). Added
2026-09-24.

**What is the plugin's own code.** The three passes: `kVertexShader`,
`kCopyShader`, `kSlitShader` and `kStripShader`, copied into `demo/plugin.js`
unedited. `demo/tools/check_shaders.py` compares all four character for
character and `tools/verify.sh` runs it.

**What is a port, checked by a reader and nothing else.** The other half of the
plugin, which is its clock and its state: `Strip.cpp` in full (`advance`,
`blendAt`, `kColumnSnap`, `kMaxFrameDelta`), `Controls.cpp` in full,
`ColumnPeriod()`, the sorted option lists `declareOptions` builds (the kit's
dropdown stores the display slot, so the page carries the slot-to-value table
the host would — Fill reads Build, Once, Scroll and stores 0, 2, 1), and
`EnsureBuffers()` / `ProcessOpenGL()` pass for pass: two frame copies, the
previous one seeded on the first frame and after a resize, the ring cleared
whenever its shape moves, the whole-ring cap (since v0.1.1 skipping the
earliest owed columns, as the plugin does), Fill = Once stopping, and one draw
per column into a one-pixel-wide viewport. v0.1.1's repeat-draw handling is
not ported, nor is the clock-unit vote (see *What is not the plugin*).

That port was cross-checked once, on 2026-09-24, and nothing re-runs it:
`SweepColumns` at 960 and 540, `SlitWidthPixels` and `TimePerColumnSeconds` at
six slider positions, and 3000 frames of `advance`/`blendAt` at four column
periods from a clock origin of 499,217.238 s (the column totals, the carried
phase and sampled blends) agreed with the C++ compiled beside it, printed to
twelve significant figures. To redo it, pull the port's functions out of
`demo/plugin.js` into a `.mjs` and compile `Controls.cpp` and `Strip.cpp` into a
one-file program beside it.

**The page keeps its buffers across frames**, as the plugin does — the ring and
the previous frame are PassBuffers the kit never clears. A strip rebuilt every
frame would be a different effect.

**What is not the plugin.** The clock is the page's, in seconds, and only its
differences are used: the page is the host and says seconds, as `pftest` does
through `SetClockScaleForTest( 1.0 )`, where the plugin would vote on the unit.
`Sync = Beat` and `Bar` run at 120 bpm, because a browser has no host tempo —
the SDK's default, which is also all `--sync` has ever seen. The About block is
absent. There is no audio caveat beyond that: the plugin has no audio input.

**Decided without asking.** The clip list starts on *Lights on black* — three
blobs crossing the slit both ways at different speeds put the stretched, the
squashed and the backwards runner on screen at once. The presets are the page's
own, plain parameter values, not the plugin's six Arena-native ones (which
live in Resolume's menu, not in the plugin's parameters). A line under the
canvas reports the ring's shape, the head and the columns taken last frame,
because the ring is state a visitor cannot otherwise see, and Sweep Length
clearing it would otherwise read as a glitch.

Deploy with `cf-run npx wrangler deploy` from the repo root; there is no build
step. Verify by content, not by status code:
`curl -s 'https://photofinish-demo.stoatworks-labs.com/?cb=1' | grep -o '<title>[^<]*'`.

---

## Siblings

`PassBuffer` and `Diag` are **tinsel**'s, copied rather than rewritten. The
`Ensure()`-before-binding discipline, the OBJECT-library registration, the
`sweep.py` shape and the `verify.sh` shape come from **tinsel**, **afterglow**
and **graticule**. The ring-of-recent-things idea is **afterglow**'s, one
dimension down. The `Sync` mapping is **regauss**'s, minus the phase lock.
Cross-cutting fleet knowledge lives in
[fleet-notes](https://github.com/stoatworks-labs/fleet-notes).
