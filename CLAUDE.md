# photofinish

A strip camera as an FFGL **effect** for Resolume Arena/Avenue: one column of
sensor, with the film moving past it, so the picture's scan axis is **time**.
C++/GLSL, CMake MODULE → universal `.bundle` (macOS) + Windows `.dll`. MIT.

Read `AGENTS.md` before changing the ring, the column schedule, or anything
that mentions time.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Build: `cmake --build build --parallel`
- Install into Arena: `cmake --install build`
- Render a frame offline: `./build/pftest --out /tmp/f.png --size 1920x1080 --frames 340`
- Set anything by name: `--set "Time Per Column=0.2" --set "Axis=1"`
- List parameters, with their kinds and real ranges: `./build/pftest --list`
- The demo card on its own: `./build/pftest --card /tmp/card.png`

## Verify
- Everything: `tools/verify.sh` (fresh **universal** Release build + every
  check, then every check again with each frame drawn three times + the sweep
  + plist, codesign, oxbow and the Arena presets' XML, ~15 s)
- Every check in one process (`--construct` first: it must be the first
  Photofinish the process builds): `./build/pftest --construct --schedule
  --static --ring --clock --interp --width --matched --reverse --sync --slit
  --resize --glstate --hostclock --overrun --negative`
- Any of them with each frame drawn N times, as Resolume does: add `--repeat 3`
- Or through ctest, one per check (fifteen; `--construct` is left out on
  purpose, a timing check on a shared runner): `ctest --test-dir build --output-on-failure`
- No dead controls: `python3 tools/sweep.py` (`--size WxH`, `--frames N`)
- The cost: `./build/pftest --bench --frames 200`, and at the fastest column
  rate: `--set "Time Per Column=0"`; three draws a frame, as in Resolume:
  `--repeat 3`
- The browser demo still runs the plugin's GLSL: `python3 demo/tools/check_shaders.py`

Each check, one line each:

| | what it proves |
|---|---|
| `--construct` | a constructor takes microseconds, the first in the process included. **No GL**; must run first; not in ctest |
| `--schedule` | when a column is taken. **No GL at all** — with `--construct`, one of the two checks a machine with no context can still run |
| `--static` | a still picture is exact horizontal streaks. **Bitwise** |
| `--ring` | the strip holds the last min(N, L) columns, in order. **Bitwise** |
| `--clock` | the same take from t=0 and from 499,217,238 ms. **Bitwise** |
| `--interp` | a column between two frames is their blend, to one code value |
| `--width` | a moving bar's rendered width against `b·c/v`, to one column |
| `--matched` | at the film speed, the object's own proportions, in absolute pixels |
| `--reverse` | the other way round comes out mirrored, measured as skewness |
| `--sync` | one whole sweep per bar, and per beat |
| `--slit` | the slit reads the column it says it does — the only check that measures **space** rather than time |
| `--resize` | a composition that changes resolution mid-take does not leak a freshly-cleared frame copy into the ring |
| `--glstate` | InitGL and every draw hand the host's GL state back as found (clear colour, viewport, pixel-store alignments, FFGL's default bindings) |
| `--hostclock` | Resolume's clock (milliseconds, unit **not** declared, 499,217,238 ms in, each instant drawn three times) gives the declared clock's strip: same column count, same columns, x3 = x1 **bitwise** |
| `--overrun` | a frame owing more columns than the ring holds keeps the **newest** (Once keeps the first) |
| `--negative` | the original nine perturbations, asserted to **fail**. `--construct`, `--glstate`, `--hostclock` and `--overrun` have none; each was shown to fail on v0.1.0's code instead |
| `--repeat N` | not a check: draws every frame N times with the same SetTime, under any check, `--out`, `--pipe` or `--bench` |

## Notes
- **Nothing is warped, blurred or time-displaced on purpose.** One column is
  sampled per tick and pushed onto a ring; the streaks, the stretch by 1/speed
  and the backwards runner all fall out of that. A term whose job is to produce
  one of those artefacts means the mechanism has been lost.
- **Time is frame-relative, always.** Resolume's clock overflows a float
  (measured at 499,217,238 ms, where a float resolves 0.03 s). Only differences
  of the host's clock are used, every phase is a `double` in 0..1, and the only
  time-like number that reaches a shader is `Blend`. `--clock` is the guard.
- **`n = floor( x + kColumnSnap )`, and the snap is 1e-6 of a column.** Sized
  against the clock's *origin*, not against a frame period. 1e-9 fails
  `--clock`. See `Strip.h`.
- **A draw is not a frame.** Resolume draws each instant two or three times
  (preview, output, thumbnail) with the same SetTime. `IsRepeatDraw()` calls
  a step under `kRepeatSeconds` (0.5 ms of host time) a repeat, up to
  `kMaxRepeats` (8) in a row, after which the clock has stopped and draws count
  again. A repeat takes no columns, moves neither the clock nor the unit vote,
  and skips the picture copy. `--hostclock` and `--repeat 3` are the guards.
- **Settling the clock unit switches clocks.** Until it is settled the film
  runs on the real clock since the first draw; after, on the host's. On the
  frame it settles, the last frame's time is restated on the host's clock, or
  that frame's step spans two unrelated clocks and `kMaxFrameDelta` turns it
  into a quarter-second of columns (about 60 at the default film speed).
- **The whole-ring cap skips the EARLIEST owed columns.** Writing them all
  would leave the newest in the ring, so those are the ones to write; Once is
  the exception and keeps the first. `--overrun` is the guard.
- **The constructor must take microseconds.** Arena 7.29 deletes the SDK's
  prototype on another thread while a slow constructor runs, so the log is
  opened in `InitGL`, with mkdir(2) rather than a shell. `--construct`.
- **`PassBuffer::Clear()` hands back the clear colour** as well as the
  framebuffer and viewport: it runs mid-frame on every frame that allocates.
  `--glstate`.
- **The ring is `GL_NEAREST` and the strip pass uses `texelFetch`.** A column
  is one instant; a filtered read between two of them is a picture of a moment
  nobody sampled.
- **`ScopedFBOBinding` does not restore the viewport**, and the slit pass's
  viewport is ONE PIXEL WIDE. `ProcessOpenGL` captures and restores the host's.
- **Every `Ensure()` happens before anything binds a texture** — `FFGLFBO`
  allocation unbinds the active texture unit and only on the frame that
  allocates.
- **Reallocating a buffer clears it, and one of ours is the previous frame.**
  A resolution change reallocates both frame copies, so `framesSeeded` is
  cleared and the incoming picture is copied into both. `--resize` is the
  guard.
- **GLSL `%` and `/` are undefined on negative operands**, and float `mod` on a
  ring index returns the modulus instead of zero where the division rounds low.
  Both operands in the strip pass are non-negative integers.
- **Reserved GLSL words**: `patch sample input output filter common active half
  layout flat`. A shader that will not compile is `InitGL FAILED`, a black clip
  in the host, and one line in the diagnostics log.
- **Parameter names must be unique** — `--set` and the sweep find them by name.
- **A dropdown stores its element VALUE, not its display slot.** Lists are
  declared alphabetically and every entry keeps the value it shipped with;
  `Sync` and `Interpolate` are exempt because position is their meaning.
- `SetParamInfo` clamps a STANDARD default into 0..1 before a range can be
  attached, so every ranged control is 0..1 and `Controls.cpp` converts.
- Override `SetTextParameter` to return `FF_SUCCESS` for the About block, or no
  host can instantiate the plugin at all.
- `photofinish_core` is an OBJECT library, not STATIC — the plugin registers
  itself from a file-scope constructor nothing references by name.
- macOS build must be universal. Verify with `lipo`, never the build log.
- FFGL id is `PF01`, type `effect`, name `SW Photofinish`.
- 18 parameters (`./build/pftest --list`): 13 controls, then the five-entry
  About block (About, User guide, Project page, Source on GitHub, Support the
  work). `source/StoatworksAbout.h` is GENERATED by stoatworks-backend's
  `sync-about.py` and `ATTRIBUTIONS.md` by `sync-attributions.py` — re-run
  those, never hand-edit. The user guide is `docs/USER-GUIDE.md` (the only copy
  anyone edits); `docs/USER-GUIDE.pdf` and
  https://stoatworks-labs.com/software/photofinish/guide/ are rendered from it
  by the website's `build_guides.py`.
- Test hooks: `SetClockScaleForTest( 1.0 )` declares seconds;
  `SetColumnPeriodForTest( s )` sets an exact column period, which a geometric
  slider cannot land on; `SetWallClockForTest( s )` says what the real clock
  reads (negative hands it back to steady_clock), so `--hostclock` can drive
  the unit vote a real host puts the plugin through.
- Arena presets (six, in Resolume's own preset menu): edit `presets/arena.json`,
  then `arena_presets.py build .` (the fleet kit in
  stoatworks-backend/resolume-presets) to regenerate the committed
  `presets/arena/**.xml`, then build: each XML is a `CMAKE_CONFIGURE_DEPENDS`,
  so CMake reconfigures and `cmake/ArenaPresets.cmake` compiles them in.
  `presets/arena-schema.json` is harvested from a running Arena by
  `arena_presets.py harvest`. verify.sh's "Arena presets" step checks the XML
  is current (it skips without the kit). `source/ArenaPresets.*` and
  `cmake/ArenaPresets.cmake` are vendored (MIT): fix them in the kit and re-run
  its `sync.sh`, never here. The installer runs at the end of the constructor,
  once per process, and does nothing outside Arena and Avenue.

## Released
- Public at github.com/stoatworks-labs/photofinish (created 2026-09-23),
  released at v0.1.0 on 2026-09-23. Registered on the website (projects.json,
  beta, with a guide) and in stoatworks-backend (sync-about TARGETS,
  names.json, visibility.json, derived.json).
- CI (`ci.yml`) has run on GitHub's GPU-less macOS runner, i.e. Apple's
  software renderer: every v0.1.0 ctest check (the twelve, `--schedule`
  through `--negative`) and `tools/sweep.py --size 160x90 --frames 24` passed
  there. The Windows x64 DLL has been compiled with MSVC by `ci.yml` and
  `release.yml`. The Windows Arena result is recorded in README Status and
  AGENTS.md.
- v0.1.1 (built 2026-11-28): the clock-switch burst, repeat draws, the
  whole-ring cap, the clear colour, the constructor's shell, and six
  Arena-native presets. On macOS, a local build in Arena 7.29 (Apple M4 Max),
  driven through its REST API: all six presets listed and recalled exactly,
  drawn on a still test card; `tools/verify.sh` passes. Windows:
  In Resolume Arena 7.27.1 on software rendering, v0.1.1 passes the fleet's Arena gate: it loads, draws and stays up, 9 controls change the picture, and all 6 presets are listed and recall exactly. Time Per Column, Fill, Background and Interpolate can't show anything on the gate's one still picture (a strip camera pointed at a still writes the same column every time); `tools/sweep.py` checks them on moving video.

## Not done yet
- Never watched in Resolume on moving video: in Arena the presets were drawn
  on a still test card, and moving video is checked only in `pftest`. Not
  tried in a show.
- No bar-line lock, no OpenFX port.
- The universal build has never run on an Intel Mac; render cost is measured
  on macOS (Apple Silicon) only.

## Browser demo

`demo/` is the page at **photofinish-demo.stoatworks-labs.com**: the plugin's
own three passes, copied across unedited, plus a hand port of `Strip.cpp`,
`Controls.cpp` and the ring bookkeeping in `ProcessOpenGL()`. It keeps its ring
and its previous frame across frames, as the plugin does. The kit in
`demo/vendor/` is vendored from `infrastructure/stoatworks-backend/resolume-demo/`
by its `sync.sh` — fix a kit bug THERE, never here. There is no build step;
`cf-run npx wrangler deploy` from the repo root uploads `demo/` as it stands,
and the page is verified by content rather than by status code. `AGENTS.md`
has what the page leaves out and why.

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside
Resolume).

    ~/Library/Logs/photofinish/photofinish.YYYY-MM-DD.log       (macOS)
    %LOCALAPPDATA%\photofinish\logs\photofinish.YYYY-MM-DD.log  (Windows)

It records the build, the GL driver, which shader failed to compile if one
did, what unit the host's clock turned out to be in, and the ring's shape every
time it is rebuilt. The last two are invisible from the picture and both change
what every column means.

The log is opened by the first `InitGL`, not at load: a constructor must take
microseconds (`--construct`), and the folder is made with mkdir(2), one level
at a time. In Resolume the preset installer's one line ("arena presets: ...",
written only when it installs or updates something, or is switched off) can
open it earlier, from the first constructor.
