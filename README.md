# Photofinish

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. Each claim is *measured* against a
> closed form rather than asserted. A moving object's rendered width matches `b·c/v` to within
> 0.016 of a column, and an object crossing at the film speed comes out at its own width to
> within 0.031 of a column at two different rasters. A still picture renders as **bitwise**
> constant streaks over 2.2 million samples, the ring holds the right frames in the right order,
> bitwise, at three rasters, and the same take rendered from t=0 and from 499,217,238 ms is
> **bit-identical**. The slit reads the column it says it does, a slit one pixel out is caught,
> and nine perturbations of the model, made on purpose, are shown to make those checks *fail*.
> Resolume's own clock (milliseconds, the unit undeclared, every instant drawn three times)
> gives the same strip, column for column, as a clock that says it is in seconds.
> All thirteen controls are proven to change the picture, and the bundle registers,
> instantiates and renders 120 frames in the fleet's `oxbow` host. In Resolume Arena 7.29 on
> macOS it loads and its six presets recall exactly, but there it has only been drawn on a still
> picture: **the strip on moving video has been measured offline, never watched in Resolume.**

A strip camera, as an effect for Resolume Arena and Avenue.

A photo-finish camera has no two-dimensional frame. It has **one column of sensor**, and
the film moves past it. So the horizontal axis of the picture is **time, not space**, and
that one swap produces every artefact the thing is famous for, the backwards runner
included.

![A strip: an orange arrow pointing left, a green arrow pointing right, thin blue bars, and flat horizontal streaks](docs/strip.png)

<sub>The demo card through the plugin, rendered by its own offline harness (`pftest --out`)
rather than captured from Resolume. Both arrows are the same shape in the source and both cross
the slit at exactly the film speed, so both come out at their true size. But the orange one is
travelling right and comes out <b>mirrored</b>, because its leading point reaches the slit
first and so lands at the older end of the strip. The green one is travelling left and doesn't.
The thin blue lines are a single bar crossing at three times the film speed, so each crossing
is squashed to a third of its width. Everything that was standing still (the stripes, the
colour bar, the diagonal) is a flat horizontal streak, because it's the same column written
over and over.</sub>

<!-- downloads:start -->

## Download

**[v0.1.1](https://github.com/stoatworks-labs/photofinish/releases/tag/v0.1.1)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`photofinish-0.1.1-macos-universal.dmg`](https://github.com/stoatworks-labs/photofinish/releases/download/v0.1.1/photofinish-0.1.1-macos-universal.dmg) | 255 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`photofinish-macos-universal.zip`](https://github.com/stoatworks-labs/photofinish/releases/latest/download/photofinish-macos-universal.zip) | 212 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`photofinish-0.1.1-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/photofinish/releases/download/v0.1.1/photofinish-0.1.1-windows-x86_64-setup.exe) | 266 KB |
| x64 · .zip archive | [`photofinish-windows-x86_64.zip`](https://github.com/stoatworks-labs/photofinish/releases/latest/download/photofinish-windows-x86_64.zip) | 141 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/photofinish/releases](https://github.com/stoatworks-labs/photofinish/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## What falls out of it

Nothing below is coded anywhere. There's one relation (an object `b` pixels wide crossing
at `v` pixels per frame, photographed at `c` columns per frame, occupies `b·c/v` columns),
and these are that expression at four values of `v`:

- **Anything standing still becomes a horizontal streak.** Same column, over and over.
- **Anything moving is stretched or squashed by 1/its speed.** The slower it crosses the
  slit, the more columns it occupies.
- **Something crossing at exactly the film speed comes out with its true proportions.**
  Which is why the winner looks normal and the crowd behind is smeared.
- **Something crossing the other way comes out reversed.** The famous backwards runner.

Nothing is warped, blurred or time-displaced on purpose. One column is sampled per tick and
pushed onto a ring, and all of the above is what that does.

The one control that looks like an exception is **Slit Width**, and it isn't one: a slit wider
than one pixel averages the picture *across the direction of travel*, and since the scan
axis is time, that average is over the time an object takes to cross the slit. It's motion
blur in the time axis, which falls out of the model rather than being added, and it does
nothing at all to the other axis, which is how you can tell.

[![Photofinish — a slit-scan strip camera as an effect, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=gLk9shewRcU)

*[Watch it](https://www.youtube.com/watch?v=gLk9shewRcU) (50 seconds): one
column photographed over and over, whatever stands still smeared into a
streak, Time Per Column squashing and stretching what crosses, the film run at
the drift's own speed, Flip Direction, and the slit laid flat on the vertical
axis. It's all the plugin's own output. An FFGL plugin doesn't have a window to
film, so the footage comes from this repo's offline harness (`pftest --pipe`,
driven by a cue sheet) rather than a screen recording, and the clips are
Resolume's bundled demo media.*

## Controls

**Slit**: where the sensor is.

- **Slit Position:** where it sits on the axis it cuts across.
- **Slit Width:** 1 to 64 source pixels. See above: this is exposure time, not blur.
- **Slit Angle:** lean the slit. A slope, ±45° in normalised picture space.
- **Axis:** Horizontal (the slit is a vertical line, time runs across) or Vertical (the
  slit is a horizontal line, time runs down).
- **Direction:** which end of the scan axis is the newest column. This is what decides
  which way of travelling comes out mirrored.

**Time**: how fast the film runs.

- **Time Per Column:** 0.5 ms to 500 ms. The film speed, and the only rate in the plugin.
  Below a frame period the columns in between are built from the two frames either side.
- **Sweep Length:** how many columns the strip holds, from 8 to the full axis. Shorter is
  magnified to fill, in blocks: a column is one instant, and a blend of two of them is a
  moment nobody photographed.
- **Sync:** Free, Beat or Bar. On Beat or Bar the column period comes from the host's
  tempo so one whole sweep is one beat or one bar, and Time Per Column is ignored.
- **Interpolate:** Nearest or Linear, for the columns that fall between two frames.

**Output**

- **Fill:** Build (the head marches across and wraps, writing in place, with a moving seam
  where newest meets oldest), Scroll (the newest column stays at one edge and the picture
  slides), or Once (fill and hold).
- **Background:** what an unwritten column shows: Black, the live clip, or transparent.
- **Mix:** crossfade with the untouched clip.
- **Freeze:** stop the film.

![The same card on the vertical axis: a broad orange diagonal band, thin blue diagonals, and one vertical yellow streak](docs/vertical.png)

<sub>The same card with **Axis** set to Vertical. Now the slit is a horizontal line across
the source and time runs downwards, so the two axes swap roles: the static diagonal
becomes a vertical streak, and the things that were moving draw diagonal traces whose slope
is their speed.</sub>

## Presets in Resolume's own menu

Six presets in Resolume's own preset menu for the effect, the dropdown at the top of its panel:

- **Finish Line:** the defaults. A one-pixel slit, about four columns a frame.
- **Long Exposure:** a 16-pixel slit, so anything moving blurs along time.
- **Strip Printer:** Build over the clip, so the seam marches across and prints over the
  picture on its first pass.
- **Beat Sweep:** one blocky, stepped sweep per beat across half the strip.
- **Rolling Shutter:** a slanted slit, so moving things shear.
- **Fast Film:** half a millisecond a column, a sweep about a second long.

There's nothing to install. The first time Arena or Avenue loads Photofinish, it writes them into

    ~/Documents/Resolume Arena/Presets/Video Effects/SW Photofinish/

before Resolume reads that folder, so they're there on the first launch. Photofinish only replaces
a preset it wrote and you haven't changed since: edit one and yours stays, delete one and it stays
gone (delete the whole `SW Photofinish` folder to get them all back). Set the environment variable
`STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

The presets leave Slit Position, Axis, Direction, Mix, Freeze and Arena's own Opacity alone,
because those depend on your footage and your show. Every preset that sets Time Per Column also
sets Sync to Free, since Beat and Bar ignore it; Beat Sweep leaves Time Per Column as it is. A
preset that changes Sweep Length clears the strip, as moving it by hand does. None of them uses
Fill = Once, which fills the strip once and holds it.

## Status

**v0.1.1 (built 2026-11-28), after v0.1.0 (released 2026-09-23), and still early days.**

User guide: [docs/USER-GUIDE.md](docs/USER-GUIDE.md), also at https://stoatworks-labs.com/software/photofinish/guide/

- **On macOS, v0.1.1 has been in Resolume**: a local build in Arena 7.29 on an Apple M4 Max,
  driven through Arena's REST API. All six presets are listed and recall exactly. There it was
  drawn on a still test card only, so **the strip on moving video has never been watched in
  Resolume**: that, and everything else here, was compiled, rendered and measured offline
  against the real plugin class in a headless GL context, plus one load in the fleet's own
  [oxbow](https://github.com/stoatworks-labs/oxbow) host, which confirms it registers,
  instantiates and renders as `SW Photofinish` / `PF01` / effect.
- **On Windows**, for v0.1.1: In Resolume Arena 7.27.1 on software rendering, v0.1.1 passes the fleet's Arena gate: it loads, draws and stays up, 9 controls change the picture, and all 6 presets are listed and recall exactly. Time Per Column, Fill, Background and Interpolate can't show anything on the gate's one still picture (a strip camera pointed at a still writes the same column every time); `tools/sweep.py` checks them on moving video. For v0.1.0: a CI build of the v0.1.0 source went through the fleet's Arena gate on 2026-09-23 (Resolume Arena 7.27.1 on win-lab, Mesa llvmpipe, no GPU) and passed 8 of 9. It loads from Extra Effects, registers as `SW Photofinish` / `PF01` / effect, all 19 host parameters (Arena's Opacity plus these 18) match the declaration in name, order, type, range and default, it renders, and Arena's log stays clean. 9 of the 14 controls the gate probes moved the picture; **Time Per Column, Interpolate, Fill, Background and Freeze read as dead**, because the gate feeds an effect a still picture, and a strip camera pointed at a still picture writes the same column every time, so every setting of a time control produces the same streaks. That's a blind spot in the gate: `tools/sweep.py` proves all thirteen live against the moving test card. It says nothing about speed or a real GPU.
- 120 assertions across sixteen check suites, all passing, then all of them again with every
  frame drawn three times, as Resolume draws it (`tools/verify.sh`, ~15 s). Every
  tolerance is derived from a lattice (one column, one row, one source frame, one 8-bit
  code value) rather than fitted to a rendered number, and nine negative controls prove
  the checks can fail. The four checks added in v0.1.1 (the constructor's cost, the host's
  GL state, Resolume's clock and a frame that owes more than a whole strip) each fail on
  v0.1.0's code. The audit of every one of them is in `AGENTS.md`.
- **Resolume's clock is driven offline.** `pftest --hostclock` sends what Resolume was
  measured sending (milliseconds, 499,217,238 ms in, the unit never declared, every instant
  drawn three times with the real clock moving between draws) and requires the same strip as
  the declared clock, column for column. On v0.1.0's code it wrote 163 columns where there
  should be 149: the frozen band v0.1.0 wrote a moment after the effect was added.
- Measured on macOS (Apple Silicon) only: **0.17 ms/frame at 720p, 0.27 at 1080p, 0.96 at
  4K**, and 0.20 / 0.29 / 1.03 at the fastest column rate, which is thirty-three one-pixel
  draws a frame instead of four. Resolume draws each instant two or three times; a repeat
  draw takes no columns and skips the picture copy, so three draws a frame at 4K cost about
  1.1 ms (`pftest --bench --repeat 3`), down from about 1.45 ms in v0.1.0. The render cost
  has never been measured anywhere else, and the universal build has never run on an Intel Mac.
- **The checks have run on a second rasteriser.** GitHub's macOS runner has no GPU, so CI
  (`.github/workflows/ci.yml`) runs every check through ctest and the control sweep
  (`tools/sweep.py` at 160×90) on Apple's software renderer. For v0.1.0 that was twelve
  checks (`--schedule`, `--static`, `--ring`, `--clock`, `--interp`, `--width`, `--matched`,
  `--reverse`, `--sync`, `--slit`, `--resize` and `--negative`), and all of it passed.
  ctest now has fifteen, adding `--glstate`, `--hostclock` and `--overrun`; `--construct`
  is left out on purpose, because a timing on a shared runner can be wrong for reasons that
  have nothing to do with the plugin. The Windows x64 DLL has been compiled with MSVC on
  GitHub, by `ci.yml` and by `release.yml`.
- **Sync sets a rate, not a phase.** One sweep takes one bar, but the sweep isn't aligned
  to the bar *line*: locking the write head to the host's bar phase would make it jump on
  a tempo change or a scrub, which tears the strip. That's the obvious v0.2.
- **Sub-frame columns are interpolated between the frames the host delivered**, and that
  has a hard limit: anything crossing the slit in less than one host frame was never
  over the slit in a frame the plugin was given, and no interpolation gets it back. FFGL has
  no way to ask for a frame it wasn't handed.
- No OpenFX port, which 0.1.0 didn't need. The presets are Resolume's own (see above); there
  is no preset control inside the plugin.
- The [browser demo](https://photofinish-demo.stoatworks-labs.com) runs the plugin's own
  copy, slit and strip shaders ported to WebGL2, and `demo/tools/check_shaders.py` holds
  that GLSL character-for-character against `source/Shaders.cpp`. But the column clock
  and the ring's bookkeeping beside it are a hand port of `Strip.cpp`, `Controls.cpp`
  and `ProcessOpenGL()`, and nothing checks those.
- The About block has five entries (the About text, then User guide, Project page,
  Source on GitHub and Support the work), so the plugin shows 18 parameters in all
  (`pftest --list`): the 13 controls and the About block. `source/StoatworksAbout.h` is
  generated by the fleet's `sync-about.py` and `ATTRIBUTIONS.md` by `sync-attributions.py`.

## Installing

Copy `Photofinish.bundle` (macOS) or `Photofinish.dll` (Windows) into

    ~/Documents/Resolume Arena/Extra Effects        (or "Resolume Avenue")
    Documents\Resolume Arena\Extra Effects           (Windows)

and restart Resolume. It shows up under **Effects** as **SW Photofinish**.

## Building

    git clone --recursive https://github.com/stoatworks-labs/photofinish
    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build --parallel
    cmake --install build          # into Arena's Extra Effects, macOS

C++17 + GLSL 4.10, CMake, FFGL 2.1 (SDK vendored as a submodule, pinned to `b1afaf9`). The
macOS build is universal (arm64 + x86_64) by default; add `-DCMAKE_OSX_ARCHITECTURES=arm64`
for a quicker development build. Windows needs GLEW from vcpkg; see
`.github/workflows/release.yml` for the exact configure line.

## Building and testing

The offline harness renders the real plugin class without a window and measures it:

    ./build/pftest --out /tmp/f.png --size 1920x1080 --frames 340   # the demo card, as a strip
    ./build/pftest --list                                           # every control and its range
    ./build/pftest --schedule                                       # when a column is taken; no GL at all
    ./build/pftest --static --ring --clock                          # three bitwise claims
    ./build/pftest --width --matched --reverse --sync --slit         # the closed forms
    ./build/pftest --construct                                      # a constructor takes microseconds; run it first
    ./build/pftest --glstate --hostclock --overrun                  # the host: GL state, Resolume's clock, a full ring
    ./build/pftest --negative                                       # those checks, perturbed, must fail
    ./build/pftest --ring --clock --repeat 3                        # any check, each frame drawn three times
    ./build/pftest --bench --frames 200                             # 720p through 4K
    python3 tools/sweep.py                                          # no control is silently dead
    tools/verify.sh                                                 # all of it, on a fresh universal build

`tools/verify.sh` does the release job's work locally (universal build, `lipo`, the plist,
the exact `codesign` the release runs, and a real host load), because a check that only runs
in CI after a tag is a check that catches you after the tag.

## Diagnostics

Photofinish writes a plain-text log every time it runs:

    ~/Library/Logs/photofinish/photofinish.YYYY-MM-DD.log                     (macOS)
    %LOCALAPPDATA%\photofinish\logs\photofinish.YYYY-MM-DD.log                (Windows)

It records the build, the GL driver, any shader that wouldn't compile, what unit the host's
clock turned out to be in, and the ring's shape whenever it's rebuilt. The last two are
invisible from the picture and both change what every column means. In Resolume it also
records what it did with its presets, whenever it writes or updates any. If you're filing a
bug, it's the most useful thing you can attach.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT. See [LICENSE](LICENSE) and [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
