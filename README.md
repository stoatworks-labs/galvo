# galvo

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The physics is checked
> numerically by an offline harness that drives the real classes: the galvo's
> step response against the exact second-order closed form, the light in a
> frame against the analytic energy, a corner's brightness against what its
> dwell points predict, and the contour tracer against shapes whose answer is
> known (see [Status](#status)). It's been registered, loaded and
> instantiated in **Resolume Arena 7.27.1 on Windows**, with the shaders
> compiling, but on a **software rasteriser**. v0.1.1 has run in **Arena 7.29
> on macOS**, on the Mac's GPU: its six presets install, list and apply
> exactly, and a contact sheet of them snapshotted from Arena looked right.
> v0.1.1 on Windows: in Arena 7.27.1 in a virtual machine with no graphics card, the CI build loads with all 29 controls as they should be, draws, and lists all six presets, each recalling exactly. It has never driven a real laser. Check
> it in your own rig before you trust it in front of an audience.

An ILDA laser projector, as an FFGL effect for [Resolume](https://resolume.com)
Arena and Avenue. It finds the outlines in a clip and scans them the way a real
projector does, with two galvanometer mirrors chasing a point stream at a fixed
rate, so what you see is where the beam went and how long it lingered there.
All of the look, and none of the laser safety paperwork.

**Video:** [What it does, in 50 seconds](https://www.youtube.com/watch?v=VdODFcz4YUY)

The [project page](https://stoatworks-labs.com/software/galvo/) has the downloads and the video.

![A laser drawing of the test card: a red square, a cyan ring, a yellow bar and a white octagon, each with bright dots at its corners](docs/hero.png)

<sub>The repo's test card scanned at 30 kpps. Note the bright dots at every
corner and the soft trail on the ring: neither is drawn. Rendered by `gvtest`,
the offline harness.</sub>

<!-- downloads:start -->

## Download

**[v0.1.0](https://github.com/stoatworks-labs/galvo/releases/tag/v0.1.0)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`galvo-0.1.0-macos-universal.dmg`](https://github.com/stoatworks-labs/galvo/releases/download/v0.1.0/galvo-0.1.0-macos-universal.dmg) | 247 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`galvo-macos-universal.zip`](https://github.com/stoatworks-labs/galvo/releases/latest/download/galvo-macos-universal.zip) | 208 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`galvo-0.1.0-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/galvo/releases/download/v0.1.0/galvo-0.1.0-windows-x86_64-setup.exe) | 233 KB |
| x64 · .zip archive | [`galvo-windows-x86_64.zip`](https://github.com/stoatworks-labs/galvo/releases/latest/download/galvo-windows-x86_64.zip) | 129 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/galvo/releases](https://github.com/stoatworks-labs/galvo/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## The one idea

A laser show is **a path scanned by two mirrors with a finite point budget.**
The picture is where the beam went, at the brightness its dwell time gave it.
Nothing else is drawn.

Everything anybody recognises about laser graphics falls out of that:

- **Corners have bright dots.** A sharp vertex is sent to the scanner several
  times over, so the beam sits there with nowhere to go and the light piles up.
  That's what `Corner Dwell` is, and it's why a laser-drawn square has four
  bright studs on it.
- **Corners round off.** A galvo is a mass on a spring and can't turn a corner
  in no time. How round a corner comes out depends on how far apart the points
  are (`Density`), how long the stream lingers at the vertex (`Corner Dwell`)
  and how the mirror is damped. Turn Density and Corner Dwell down and the
  corners soften, then the whole figure starts to look like handwriting.
  `Galvo Speed` doesn't change it: the mirror's natural frequency scales with
  the point rate and Density is points per picture height, so the scanned path
  is bit-identical at 8 and 60 kpps. What Galvo Speed changes is how much of the
  path a frame can draw, which is the crawl and flicker below.
- **A scanner rings.** `Damping` below 1 makes the mirror overshoot a corner
  and come back through it. Above 1 it never overshoots and rounds everything.
- **Mis-set blanking draws hooks and tails.** `Blanking Delay` shifts the beam's
  on/off against the mirrors' position. Negative brings the beam on early, so
  it paints the approach to a stroke as a hook leading into it.
- **A busy frame flickers and crawls.** The scanner draws `pps ÷ frame rate`
  points per host frame and *continues where it left off*. Give it more path
  than that and the drawing appears over several frames, visibly crawling,
  which is just what a real projector does with a frame that's too busy.
  `Scan Rate Floor` thins the stream to keep the rate up, the way show software
  does.

Turn `Corner Dwell` up and `Galvo Speed` down until a busy frame flickers, and
it stops looking like a computer drawing lines and starts looking like a laser.

## Finding the outline

![The edge mask on its own, white on black](docs/edges.png)

The clip is edge-detected at a small working resolution (`Trace Size`, 320
pixels wide by default), thinned to a one-pixel skeleton, walked into ordered
contours, and simplified so a straight edge is two points rather than two hundred.

**Detect On** picks what "different" means between two pixels, and it matters
more than the operator does: **Luma** for ordinary brightness edges, **Alpha**
for a logo delivered with transparency (which already has a perfect outline in
it), **Chroma** for the boundary between two colours of *equal brightness* that
a luma detector is blind to, and **Luma or Alpha** for artwork that could
arrive either way.

**Background → Edge Mask** shows the mask on its own, which is how you actually
set `Threshold`, `Detail`, `Min Length` and `Simplify`. Judging a threshold
through a layer of beam is guesswork.

**Mind what you feed it.** It works beautifully on logos, titles and line art,
where there are real outlines to find. On busy footage it finds a mess of short
strokes and the picture turns into a scribble. That's the nature of the problem
rather than a setting you haven't found yet.

## Blanking

![A stroke drawn with the beam switching on early, leaving hooks](docs/blanking.png)

<sub>`Blanking Delay = -5`: the beam comes on five points before the mirrors
arrive. Every stroke is led into by a hook, and the blanked jumps *between*
shapes are painted as faint lines across the frame: the "join the dots" look
of a projector whose blanking is out. Set it to zero and they vanish.</sub>

## Controls

| Group | |
| --- | --- |
| **Detect** | Detect On, Detail, Threshold, Stability, Trace Size, Min Length, Simplify. |
| **Scanner** | Galvo Speed (8–60 kpps), Damping, Density, Corner Dwell, Blanking Delay, Scan Rate Floor, Frame Sync. |
| **Beam** | Spot, Brightness, Persistence, Colour Mode, Colour, Hue Spread. |
| **Output** | Background (Black / Clip / Dimmed Clip / Alpha / Edge Mask), Mix. |

**Galvo Speed, Trace Size, Corner Dwell and Blanking Delay are real integers**
in their own units rather than 0..1 sliders. A scanner's rating is a number
people know, so the control shows it.

**Colour Mode = Clip** takes each point's colour from the clip underneath and
pushes it toward a saturated laser primary, so a pink logo becomes a red beam
rather than a washed-out one. **Palette** is one colour, or a hue sweep along
the path with `Hue Spread`.

**Persistence** is a camera's exposure, not a phosphor: it's how long the
shutter was open, which is how anybody has ever seen a laser photographed.

## Presets in Resolume's own menu

From v0.1.1 Galvo puts six presets in **Resolume's own preset menu** (the
dropdown at the top of the effect's panel):

- **Pro Scanner Green**: steady and crisp-cornered, with a thin green beam.
- **Hobby Galvo**: rounded corners, a fat spot and flicker.
- **Ringing Mirrors**: ripples after every corner.
- **Hooks and Tails**: hooks into the strokes, and the jumps between shapes
  painted as faint lines.
- **Long Exposure Rainbow**: the scan builds into a glowing whole, its hue
  sweeping along the path.
- **Too Busy to Draw**: the drawing crawls in a piece at a time. It needs a clip
  with enough outline to overrun the scanner.

There's nothing to install. The first time Arena or Avenue loads Galvo, it
writes them into `Documents/Resolume Arena/Presets/Video Effects/SW Galvo/`
(Avenue's own folder in Avenue) before Resolume reads that folder, so they're
there on the first launch. Loaded anywhere else, it writes nothing. The presets
set the scanner and the beam and leave the detection controls (Detect On,
Detail, Threshold, Stability, Trace Size, Min Length and Simplify), Background,
Mix and Arena's own Opacity alone, because what makes a good outline depends on
your clip. Galvo only replaces a preset it wrote and you haven't changed: edit
one and yours stays, delete one and it stays gone. Delete the folder to get them
all back, or set the environment variable `STOATWORKS_ARENA_PRESETS=off` to stop
it writing anything.

## Fixed in v0.1.1

- **With Resolume's preview open, or a second output, one view showed only a
  fragment of the drawing.** Resolume draws each instant two or three times (its
  preview, its output, its thumbnails) at the same host time, and every draw
  scanned the next stretch of the path and stepped the stabilise filter and the
  exposure again. So a view with Persistence at 0 showed only what the extra
  draw had scanned, busy frames crawled too fast, and Stability and Persistence
  wore off early. A repeated draw now shows the last result again and steps
  nothing, so an extra view costs one full-screen pass where it used to cost
  about 0.84 ms. More than eight in a row is a stopped clock, and the scanner
  keeps scanning.
- **The host's OpenGL state is handed back as it was found.** Galvo left its
  beam texture bound on unit 1 after every frame, changed the pixel pack
  alignment for its readback without putting it back, and left the clear colour
  at transparent black whenever a buffer was made (a resize or a Trace Size
  drag).
- **The first instance no longer starts a shell.** It made its log folder with
  `mkdir -p` through the shell, about 4.6 ms inside Resolume's plugin scan, and
  a quote in the home folder's name broke it. It uses `mkdir(2)` now; the first
  construction takes about a quarter of a millisecond, the rest a few
  microseconds.
- **The docs were wrong about Galvo Speed.** They said lowering it rounds the
  corners. It doesn't (see *The one idea*); the model is unchanged and only the
  description is fixed.

## Build

Needs CMake 3.15+, a C++17 compiler, and the FFGL SDK submodule.

```bash
git clone --recursive https://github.com/stoatworks-labs/galvo
cd galvo
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build    # → ~/Documents/Resolume Arena/Extra Effects
```

macOS builds universal (arm64 + x86_64) by default. Add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a faster development build.

## Building and testing

The offline harness drives the real classes, and most of it needs no GPU at
all: the tracer, the scanner and the point budget are plain C++.

    ./build/gvtest --out /tmp/frame.png     the test card, scanned
    ./build/gvtest --trace                  the contour tracer
    ./build/gvtest --step                   the galvo's step response
    ./build/gvtest --budget                 the point budget and the crawl
    ./build/gvtest --energy                 light vs the galvo
    ./build/gvtest --dwell                  corner brightness vs dwell
    ./build/gvtest --glstate                the host's GL state comes back as it was
    ./build/gvtest --ctor                   a constructor takes microseconds
    ./build/gvtest --repeat 3 --out f.png   every frame drawn three times, as Resolume does
    ./build/gvtest --bench                  720p through 4K
    python3 tools/sweep.py                  no control is silently dead
    tools/verify.sh                         all of it, plus a real host load

`tools/verify.sh` runs 26 checks, or 22 without
[oxbow](https://github.com/stoatworks-labs/oxbow) built beside the checkout.

The presets in Resolume's own menu are written by hand in
`presets/arena.json`; the XML compiled into the plugin is built from it by the
fleet's preset kit, and `verify.sh` fails if the two disagree:

    python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build .

Then rebuild, restart Arena (it reads its preset folder once, at startup) and
run the kit's `check .` against it. Without the backend checkout, `verify.sh`
skips that step and says the XML is unchecked.

## Status

**v0.1.1, and still early days.** Verified by measurement on an M4 Max,
macOS 26.4, except the three Windows rows, which come from a run of v0.1.0 on
**win-lab** (x64 Windows 11 Pro, no GPU) on 2026-09-21. The table dates from
2026-09-21; the v0.1.1 rows are from 2026-11-28:

| Check | Result |
| --- | --- |
| Galvo step response | overshoot within 0.1% of `exp(-πζ/√(1-ζ²))` at five dampings, both axes; the residual after eight points matches the **exact** closed form to three decimals |
| Energy conservation | **0.026%** spread across twelve galvos (8–60 kpps, damping 0.4–1.2) and **0.011%** across an 8:1 range of point rates — tolerance 0.5% |
| Dwell → brightness | a 4-point corner measures **4.27×** the side against **4.19×** predicted (+1.9%) |
| Contour tracer | a square is one closed contour of perimeter 319 vs 320, in four vertices; a 270° arc is one open contour; a 3-pixel band still traces as one contour |
| Point budget | 4000 points at 8 kpps take exactly 30 host frames, counter agreeing frame by frame |
| No dead controls | all **24** swept parameters measurably change the picture |
| Drawn three times a frame (v0.1.1) | byte-identical to drawn once in the default look, with the memory turned up (noise, Stability, Persistence, an 8 kpps crawl) and restarting each frame; twelve draws at one time is a stopped clock, and it still scans |
| The host's GL state (v0.1.1) | `--glstate`: 11 kinds of draw, a repeat, a reallocation and every Background included, all leave the state as the host set it |
| Constructor (v0.1.1) | `--ctor`: the first construction 0.11–0.26 ms (it was about 4.6 ms), the next ones about 4 µs |
| In an FFGL host (macOS) | `oxbow` instantiates it and renders 120 frames, no GL error |
| In Resolume, on macOS (v0.1.1) | Arena 7.29 loads it on the Mac's GPU (`GL vendor=Apple renderer=Apple M4 Max`), with the host clock in milliseconds; all six presets are listed, apply exactly the values `presets/arena.json` asks for, and a contact sheet of them from Arena's composition monitor looked right. Nothing was timed |
| In Resolume, on Windows (v0.1.1) | in Arena 7.27.1 in a virtual machine with no graphics card, the CI build loads with all 29 controls as they should be, draws, and lists all six presets, each recalling exactly |
| In Resolume, on Windows (v0.1.0) | Arena 7.27.1 (build 15990) lists `SW Galvo` under `idstring` `GV01` among 112 video effects, loads the DLL, and instantiates it from Arena's own effects browser; the shaders compile and it logs `initialised`. On **Mesa llvmpipe**, a software rasteriser — no GPU, and nothing was timed |
| In an FFGL host on x64 Windows | `oxbow selftest`: 120 frames, gl error `0x0`, **PASS**, with 35,726 of 921,600 pixels lit (3.9%) |
| macOS binary | a local build is universal (`x86_64 arm64`), exports `plugMain`, and ad-hoc signs |
| Windows binary (v0.1.0) | x64 `Galvo.dll`, 404,992 bytes, `dumpbin /EXPORTS` shows `plugMain` |
| Render cost | 0.7–1.0 ms/frame at 720p and 1080p (they are indistinguishable), 1.4–1.6 at 4K; v0.1.1 measured 0.70, 0.75 and 1.35 |

Most of that cost is **one synchronous readback** rather than the GPU: the beam
renderer is about 0.15 ms at every resolution, because it draws one quad per
scanner interval and there are as many of those at 720p as at 4K. That's why
720p and 1080p time the same, and why **lowering `Trace Size` is the
performance control** rather than lowering the output resolution.

**The Windows side.** The released x64 DLL is built by the release workflow on
a GitHub `windows-latest` runner. The one tested in Arena was cross-compiled in
the Parallels guest on this Mac (ARM64 Windows 11, MSVC 2022 Build Tools,
`cmake -A x64`, vcpkg triplet `x64-windows-static-md`), because there's no x64
Windows machine in the local build loop, and the CI that runs on every push
is macOS-only; only the release workflow builds for Windows. That hand-built
DLL was dropped into Arena 7.27.1 on win-lab, which has no GPU: the
OpenGL there is Mesa llvmpipe (`4.5 (Core Profile) Mesa 26.2.0`) placed beside
Arena. The plugin registered, the DLL loaded, and applying the effect from
Arena's own browser drew its inspector, groups and all, and logged
`initialised`. That's registration, load and instantiation in Resolume, with
the shaders compiling. It says **nothing about speed**, because a software
rasteriser isn't a GPU and no frame timing was taken on Windows. The ms/frame
figures above are the harness on macOS; nothing was timed in Arena on either
platform.

**Not yet done:** never used to drive a real laser: this models an ILDA
scanner, and it doesn't output ILDA. Never run on a GPU in Resolume on Windows:
the 2026-09-21 run was on a software rasteriser. v0.1.1 on Windows:
in Arena 7.27.1 in a virtual machine with no graphics card, the CI build loads with all 29 controls as they should be, draws, and lists all six presets, each recalling exactly. No frame timing in any host. No long session
and no composition save and reload in the host; the preset check sets values
and reads them back, which isn't a saved composition coming back. No OpenFX
port, no user guide, and no Plotter mode. The
[browser demo](https://galvo-demo.stoatworks-labs.com/) runs the plugin's own
shaders, but its CPU half (the tracer, the point stream and the galvo model)
is a hand port to JavaScript, and nothing checks a port but a reader; its
Galvo Speed hint still says a slow scanner rounds corners more, which v0.1.1
corrects here. See [AGENTS.md](AGENTS.md) for the full list of what's assumed
rather than measured, and for the traps.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT — see [LICENSE](LICENSE).
