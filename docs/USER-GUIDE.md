# Photofinish user guide

Photofinish is a strip camera for [Resolume](https://resolume.com) Arena and Avenue, as an FFGL
effect. It photographs one column of your clip over and over, so the horizontal axis of the
picture is **time, not space**.

A photo-finish camera has no frame. It has one column of sensor with the film moving past it, and
Photofinish points that column at your clip. Anything standing still becomes a streak, anything
moving is stretched or squashed by how fast it crosses, and anything going the other way comes
out backwards. None of that is drawn on. It's just what one column sampled over and over does.

![A strip: an orange arrow pointing left, a green arrow pointing right, thin blue bars, and flat horizontal streaks](strip.png)

*The demo card through the plugin, rendered offline by its own harness rather than captured from
Resolume. Both arrows have the same shape in the source and both cross the slit at exactly the
film speed, so both keep their true size. The orange one was travelling right and comes out
mirrored. The thin blue lines are one bar crossing at three times the film speed, so each crossing
is a third as wide. Everything that stood still is a flat streak.*

> **Before you rely on this:** this is **v0.1.1**, and it's still early days. The behaviour is
> measured against its closed form rather than asserted. A moving object's rendered width matches
> `b·c/v` to within 0.016 of a column, and an object crossing at the film speed comes out at its
> own width to within 0.031 of a column at two different resolutions. A still picture renders as
> bit-for-bit constant streaks, and the same take started at t = 0 and at 499,217,238 ms (about
> 5.8 days into a session) comes out bit-identical. All 13 controls are confirmed to change the
> picture, and the bundle registers, instantiates and renders in the fleet's own test host. On
> macOS, v0.1.1 has been loaded into Resolume Arena 7.29, where its six presets are listed and
> recall exactly, but it was only drawn there on a still test card: **the strip on moving video
> has never been watched in Resolume**, and how the controls feel under a hand is untested.
> In Resolume Arena 7.27.1 on software rendering, v0.1.1 passes the fleet's Arena gate: it loads, draws and stays up, 9 controls change the picture, and all 6 presets are listed and recall exactly. Time Per Column, Fill, Background and Interpolate can't show anything on the gate's one still picture (a strip camera pointed at a still writes the same column every time); `tools/sweep.py` checks them on moving video. Before that, on Windows, a build of v0.1.0 loaded, registered and rendered in
> Resolume Arena 7.27.1, with every control matching what the plugin declares, but on software
> rendering, so that says nothing about a GPU. **Try it on a spare layer first**, and please tell
> me about anything that misbehaves.
>
> This codebase was created with AI assistance, directed and reviewed by a human author.

---

## Installing

Download the build for your machine from the
[releases page](https://github.com/stoatworks-labs/photofinish/releases):

| | |
|---|---|
| **macOS** | A universal `.dmg` or `.zip` (Apple Silicon and Intel) containing `Photofinish.bundle` |
| **Windows** | An x64 installer, or a `.zip` containing `Photofinish.dll` |

Drop the plugin into Resolume's Extra Effects folder and restart Resolume:

```
macOS    ~/Documents/Resolume Arena/Extra Effects/
Windows  %USERPROFILE%\Documents\Resolume Arena\Extra Effects\
```

Avenue uses the same layout under its own folder name. The plugin then shows up under **Effects**
as **SW Photofinish**.

The macOS build is **Developer ID-signed and notarised**, so the bundle just loads. There's
nothing to clear and no `xattr` step. The Windows build isn't code-signed. Plugin files aren't
gated the way `.exe` files are, so Resolume loads the DLL normally, but the installer trips
SmartScreen once: click **More info**, then **Run anyway**.

---

## Start here

Put Photofinish on a clip where **something is moving**, and leave every control alone. The
defaults give a one-pixel slit down the middle of the picture, a film speed of about four columns
per frame at 60 fps, and a strip as long as the picture is wide, scrolling. You should see the
newest column appear at the right edge and the picture slide left. At 1920 wide, one whole sweep
takes about eight seconds.

What to point it at:

- **Things crossing the frame sideways.** Traffic, dancers, a crowd walking past, a slow pan.
  Things crossing the middle of the picture are what the slit sees.
- **A static shot shows only streaks.** That's correct: a picture that isn't moving is the same
  column over and over. Move the **Slit Position** to where the action is.

Then reach for **Time Per Column**. That's the film speed, and the whole effect hangs off it.

---

## The Slit group

The slit is the one column of sensor. These controls say where it is and what it looks through.

**Slit Position** is where the slit sits across the picture, from one edge to the other. On the
Horizontal axis it's a vertical line and this moves it left and right. On the Vertical axis it's
a horizontal line and this moves it up and down. The middle is the default.

**Slit Width** is how many source pixels wide the slit is, from 1 to 64. The scale is geometric, so
most of the slider sits at the narrow end, and the middle of the slider is about 8 pixels. One
pixel is the default. It looks like a blur control, but isn't one. A wider slit averages across
the direction of travel. Because that direction is time in the output, the average is over the
time an object takes to cross the slit, which makes it **motion blur along the time axis**. It
does nothing at all along the slit, and that's how you can tell. Think of it as exposure time.

**Slit Angle** leans the slit. The middle of the slider is upright, and each end leans it to 45°
one way or the other. The lean is measured in the picture's own proportions, so it's exactly 45°
on screen only on a square picture. On a 16:9 clip the ends are a little shallower or steeper than
that. A leaned slit reads different rows at slightly different places across the picture, so
something crossing the frame is caught at a different moment at the top than at the bottom.

**Axis** sets which way the film runs.

| Axis | The slit is | Time runs |
|---|---|---|
| **Horizontal** | a vertical line | left to right across the picture. The default. |
| **Vertical** | a horizontal line | top to bottom down the picture |

Vertical is the one for things that fall or rise. It also swaps the roles of the two axes: a static
diagonal becomes a vertical streak, and moving things draw diagonal traces whose slope is their
speed.

![The same card on the vertical axis: a broad orange diagonal band, thin blue diagonals, and one vertical yellow streak](vertical.png)

**Direction** sets which end of the strip holds the newest column.

| Direction | Newest column at |
|---|---|
| **Forward** | the right (Horizontal) or the bottom (Vertical). The default. |
| **Reverse** | the left (Horizontal) or the top (Vertical) |

This is what decides **which way of travelling comes out mirrored**. On Forward, things travelling
right come out back to front and things travelling left don't. Reverse swaps them round. If the
subject that matters looks backwards, flip Direction.

---

## The Time group

**Time Per Column** is the film speed: how much of the clip's time goes into each column, from
0.5 ms to 500 ms. It's the only rate in the plugin. The scale is geometric, so the middle of the
slider is about 16 ms, which is roughly one column per frame at 60 fps. The default is about 4 ms,
or four columns per frame at 60 fps.

This is the control that decides what everything looks like. An object comes out at its **true
proportions** when it crosses the slit at the film speed. Anything slower is stretched and anything
faster is squashed. So turn it until the thing you care about is the right shape, and everything
else in the picture will be smeared or crushed around it. That's the look of a photo finish: the
winner is normal and the crowd behind isn't.

- **Shorter than a frame** (below about 16 ms at 60 fps): several columns are taken per frame, and
  the ones between two frames are built from the frames either side. See **Interpolate**.
- **Longer than a frame**: the strip stands still for a frame or two and then moves on a column.
  It never writes the same column twice.

**Sweep Length** is how many columns the strip holds, from 8 up to the full length of the picture
along the time axis. It's a length, not a duration. One sweep takes Sweep Length × Time Per Column
seconds. At the full length, one column is one output pixel. Anything shorter is magnified to fill
the picture **in blocks**: each column is one instant, and a blend of two neighbours would be a
moment nobody photographed.

Moving Sweep Length to a different step **clears the strip** and it builds up again from empty.
Changing the length reshuffles what every stored column means, so starting over is the only
sensible answer. The slider is quantised to 48 steps so that a nudge usually changes nothing and a
real move clears once.

**Sync** says where the film speed comes from.

| Sync | Film speed |
|---|---|
| **Free** | **Time Per Column**. The default. |
| **Beat** | One whole sweep per beat of Resolume's tempo. Time Per Column is ignored. |
| **Bar** | One whole sweep per bar. Time Per Column is ignored. |

Under Beat or Bar the film speed is the beat or bar divided by Sweep Length. So a shorter strip
also means slower film, and the full length at 120 bpm on Bar is about 1 ms per column. Sync sets
a **rate, not a phase**: one sweep takes one bar, but the sweep doesn't start on the bar line.
Locking the head to the bar line would make it jump on every tempo change or scrub and tear the
strip.

**Interpolate** decides how columns that fall between two frames are made. It only matters when
Time Per Column is shorter than a frame, which it is at the default.

| Interpolate | Between two frames |
|---|---|
| **Nearest** | Takes whichever frame is closer. Edges crossing the slit show as stair-steps. |
| **Linear** | Blends the two frames. The default, and smoother. |

Neither can invent what the host never delivered. If something crosses the slit in less than one
frame, it was never over the slit in any frame the plugin was given, and it won't appear.

---

## The Output group

**Fill** decides how the strip is laid out and what happens when it's full.

| Fill | What you see |
|---|---|
| **Build** | The write head marches across and wraps, writing in place. It builds up from empty the first time, then keeps sweeping, with a moving seam where the newest column meets the oldest. This is what a strip printer looks like. |
| **Once** | Fills the strip once and holds it. Nothing more is written. |
| **Scroll** | The newest column is always at the same edge and the whole picture slides. The default. |

Once has no reset button. To take another shot, move **Sweep Length** to a different step or change
**Axis**. Either one empties the strip and it fills again.

**Background** is what a column shows before anything has been written to it. It's what you see
while the strip first fills, and all the time on Build and Once until the head gets there.

| Background | Unwritten columns show |
|---|---|
| **Black** | Black. The default. |
| **Source** | The live clip, so the strip grows over the picture. |
| **Transparent** | Nothing, so whatever is on the layers below shows through. |

**Mix** crossfades with the untouched clip. At zero the clip passes through as it arrived. The
default is fully on.

**Freeze** stops the film. No more columns are taken while it's on, so the strip holds just as it
is, whatever the Fill mode. Turn it off and the film carries on from where it stopped.

---

## Presets

Photofinish puts six presets in **Resolume's own preset menu** for the effect, the dropdown at the
top of its panel:

| Preset | What it is |
|---|---|
| **Finish Line** | The defaults. A one-pixel slit, about four columns a frame. |
| **Long Exposure** | A 16-pixel slit, so anything moving blurs along time. |
| **Strip Printer** | Build over the clip, so the seam marches across and prints over the picture on its first pass. |
| **Beat Sweep** | One blocky, stepped sweep per beat across half the strip. |
| **Rolling Shutter** | A slanted slit, so moving things shear. |
| **Fast Film** | Half a millisecond a column, a sweep about a second long. |

There's nothing to install. Photofinish writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Photofinish/` the first time Resolume loads it,
before Resolume reads that folder, so they're there on the first launch.

They're ordinary Resolume presets. Photofinish only ever replaces one it wrote and you haven't
touched: edit one and your version stays, delete one and it stays gone. Delete the whole
`SW Photofinish` folder to get them all back. To stop Photofinish writing anything there, set the
environment variable `STOATWORKS_ARENA_PRESETS=off`.

What a preset leaves alone:

- **Slit Position, Axis, Direction, Mix, Freeze** and Arena's own **Opacity**. Those depend on
  your footage and your show, so they stay as you set them.
- **Time Per Column, on Beat Sweep.** Under Beat the film speed comes from the tempo, so it
  leaves your own setting for when you go back to Free. Every other preset sets Sync to Free,
  because a Time Per Column under Beat or Bar would be ignored.

A preset that changes **Sweep Length** clears the strip, as moving it by hand does. None of them
uses Fill = Once.

---

## How it works

There's one relation underneath everything. An object `b` pixels wide, crossing the slit at `v`
pixels per frame, photographed at `c` columns per frame, occupies

    b · c / v   columns

and each thing the effect is known for is that expression at a different value of `v`:

- **`v = 0`**: a still object. Infinitely wide: a horizontal streak.
- **`v` smaller than `c`**: it crosses slowly and is stretched.
- **`v` larger than `c`**: it crosses quickly and is squashed.
- **`v = c`**: it comes out at its true proportions.
- **`v` negative**: it's travelling the other way, and its leading edge reaches the slit first, so
  it lands at the older end of the strip. It comes out mirrored.

Each tick, the plugin copies one column from under the slit onto a ring of stored columns, then
lays the ring out across the picture in time order. That's all there is to it. Nothing is warped,
blurred or displaced on purpose, and the streaks, the stretching and the backwards runner all come
from that one swap of time for space.

---

## Performance

Measured on macOS, Apple Silicon only:

| | ms/frame, default film speed | ms/frame, fastest film speed | share of a 60 fps frame |
|---|---|---|---|
| 1280×720 | 0.17 | 0.20 | about 1% |
| 1920×1080 | 0.27 | 0.29 | about 1.7% |
| 3840×2160 | 0.96 | 1.03 | about 6% |

The fastest film speed takes 33 columns a frame instead of four, and the cost barely moves: a column
is one pixel wide, so the frame is dominated by copying the picture in and laying the strip out.

Resolume draws each moment two or three times, for the preview, the output and the thumbnails.
Only the first draw takes columns; the others show the strip again and skip copying the picture,
so three draws a frame at 4K cost about 1.1 ms.

Video memory is two picture-sized frame copies plus the ring, which at the full Sweep Length is
another picture's worth: about 25 MB at 1080p and about 100 MB at 4K, all at 8 bits per channel.
Shorter Sweep Lengths make the ring smaller.

---

## Known limits

- **Never watched on moving video in Resolume.** On macOS it has been loaded into Arena 7.29, where
  the six presets list and recall exactly, but only on a still test card. Everything else above
  was measured offline against the real plugin, plus one load in the fleet's own test host. How the
  three groups read in Arena's inspector, and whether Sweep Length clearing the strip mid-drag
  feels acceptable under a hand, is untested.
- **The host's clock unit is checked offline, not watched.** The plugin works out whether Resolume
  is sending seconds or milliseconds by watching the first few frames. That path is now checked
  offline against what Resolume was measured sending (milliseconds, days into a session, each
  moment drawn three times), but it hasn't been watched running in a real host on moving video. If
  the strip races across far too fast or barely moves, this is the first suspect, and the log says
  which unit it settled on.
- **Sync has never seen a real tempo** and doesn't align to the bar line. See **Sync** above.
- **Nothing faster than a frame can be recovered.** FFGL gives a plugin the frames the host sends
  and no way to ask for others.
- **Slit Angle is 45° only on a square picture.**
- **No OpenFX version.** The presets are Resolume's own (see **Presets**); there's no preset control
  inside the effect.
- **There's a browser demo** at [photofinish-demo.stoatworks-labs.com](https://photofinish-demo.stoatworks-labs.com).
  It's a port to a web page rather than the plugin: the shaders run in WebGL2 and any CPU
  half is rewritten in JavaScript. The page lists what it doesn't reproduce.
- **Never run on Intel** (the universal build contains the slice; only Apple Silicon has run it),
  **or on any GPU but Apple Silicon's**.

---

## If it looks wrong

| What you see | Usually |
|---|---|
| Only streaks | Nothing is moving under the slit. Move **Slit Position**, or try **Axis** Vertical. |
| Everything squashed into slivers | The subject is faster than the film. Shorten **Time Per Column**. |
| Everything stretched into smears | The subject is slower than the film. Lengthen **Time Per Column**. |
| The strip keeps going blank | **Sweep Length** or **Axis** was moved, or the composition changed resolution. A preset that changes Sweep Length does it too. |
| It stopped | **Freeze** is on, or **Fill** is on Once and the strip is full. |
| The subject is back to front | Flip **Direction**. |

---

## Diagnostics

The plugin writes a small log, and it's the most useful thing to attach to a bug report:

```
macOS    ~/Library/Logs/photofinish/photofinish.YYYY-MM-DD.log
Windows  %LOCALAPPDATA%\photofinish\logs\photofinish.YYYY-MM-DD.log
```

It records the build, the GL driver, which shader failed to compile if one did, which clock unit
the host turned out to be sending, and the ring's shape every time it's rebuilt. The last two are
invisible from the picture, and both change what every column means. In Resolume it also notes
what it did with its presets whenever it writes or updates any.

---

## About

The **About** group at the bottom of the inspector carries the credit line and buttons that open
the project's pages in your browser. It does nothing to the picture.

Bugs and ideas are welcome at [github.com/stoatworks-labs/photofinish/issues](https://github.com/stoatworks-labs/photofinish/issues).
