# galvo — orientation for another LLM (or a newcomer)

**What it is:** an FFGL 2.1 effect for Resolume Arena/Avenue that traces the
outlines in a clip and scans them the way an ILDA laser projector does. C++17 +
GLSL 4.10, CMake, universal macOS `.bundle` and a Windows `.dll`. MIT,
intended home `github.com/stoatworks-labs/galvo`.

`CLAUDE.md` is the command reference — build, install, verify. This file is the
*why*: read it before touching the tracer, the point stream, the scanner or the
beam renderer.

---

## The one idea

**A laser show is a path scanned by two mirrors with a finite point budget.**
The picture is where the beam went, at the brightness its dwell time gave it,
and nothing else is drawn.

That is the whole plugin, and every artefact anybody recognises falls out of it
rather than having been arranged:

- **Corners have bright dots** because the point stream repeats a sharp vertex
  several times over. The beam is on and it is not going anywhere, so the light
  piles up in one place.
- **Corners round off** because a galvo is a mass on a spring and cannot change
  direction in zero time. How much depends on the point spacing (Density), the
  dwell at the vertex (Corner Dwell) and Damping — **not on Galvo Speed**. The
  natural frequency does come down with the point rate (`OmegaFromPointRate`),
  but the point period lengthens by the same factor and Density is points per
  picture height, so the mirror's path in *points* is unchanged and the scanned
  path is bit-identical at 8 and 60 kpps. Galvo Speed decides how much of that
  path one host frame draws, which is the crawl and the flicker below, and the
  budget Scan Rate Floor thins against. Until v0.1.1 this file and the README
  said lowering Galvo Speed rounds corners; that was wrong, and the model never
  did it.
- **An under-damped scanner overshoots and rings** past a corner, which is what
  Damping under 1 does and why it is a control rather than a constant.
- **Hooks and tails** appear when Blanking Delay is mis-set: the beam comes on
  before the mirrors have arrived, so it draws the tail of the approach.
- **A busy frame flickers and crawls.** The scanner draws `pps / fps` points
  per host frame and continues where it left off, so a frame needing more than
  that is drawn across several output frames.

If you are ever tempted to draw one of those directly, stop: either it already
falls out of the chain, or the chain is wrong somewhere and that is the bug.

The rule is made arithmetic in two places and both are load-bearing.

**In the renderer, `1/v` is never computed.** A fixed quantum of energy is
deposited per *sample interval* and spread over whatever screen distance the
mirrors covered in that interval. Brightness proportional to dwell time is then
what "equal energy per unit time" *means*, not a term applied on top of
something else. The fragment shader evaluates the exact convolution of a
uniform segment with a Gaussian spot, which conserves energy for any length and
any spot size and stays finite when the beam stops — with no clamp and no
divide-by-zero guard anywhere. (This is vectrix's renderer, and the same
lineage of code.)

**In the scanner, `dt` is carried per sample.** That is what makes the light in
a frame independent of the point rate as an *identity* rather than a
calibration: the total is `BeamPower × beam-on time`, in which the number of
samples does not appear. `gvtest --energy` measures it across a 100:1 range of
galvo bandwidths and an 8:1 range of point rates.

### What falls out, and what does not

The honest limit of this release is that **the tracer is a tracer, not a
vectoriser**. It thins a thresholded edge mask and walks it, so what it finds
is the *skeleton of the edge band*, not the artwork's own outline:

- On logos, titles and line art it finds a small number of long clean contours
  and the result reads exactly like a laser drawing.
- On real footage it finds a mess of short strokes and the picture becomes a
  scribble. That is a property of the problem, not a bug to be tuned out, and
  the README says so.
- A junction is walked as whichever arm the neighbour order reached first, so a
  letter with a crossing (an X, a K) can come out as two contours that share a
  point rather than one path through it.

`Min Length` and `Simplify` are the controls that make the difference between
those two regimes, and `Background = Edge Mask` is how you actually set them.

---

## The traps

Ordered by how much time they will cost you.

**☠️ A draw is not a frame.** Resolume draws each instant two or three times —
its preview, its output, a thumbnail — with `SetTime` handing over the same time
each draw. Everything in this plugin with memory is stepped per draw: the
stabilise filter, the scanner's cursor and mirrors, the accumulation buffer. So
until v0.1.1 the second draw scanned another `kMinFrame` of points on top of the
first: busy frames crawled faster than the point rate says, Stability and
Persistence lasted half as long, and with Persistence at 0 the second draw
cleared the light and showed only what the beam drew in that extra
quarter-frame — **a fragment of the outline**, in whichever view Resolume drew
second. The harness drew each frame once and could not see it.

Now a draw whose raw host time has moved less than `kRepeatSeconds` (0.5 ms) only
calls `Composite()` on the buffers as they stand, reading Background and Mix
live, and steps nothing: no detect passes, no readback, no trace, no scan, no
decay. That makes an extra view one full-screen pass, where it used to cost
about 0.84 ms. `haveFrame` stays false until a draw has finished a frame, so a
repeat after `InitGL` or a failed frame has nothing half-built to show and steps
instead. More than `kMaxRepeats` (8) in a row is not a repeat but a stopped
clock, and every draw counts again so the scanner never freezes. The step is
measured in seconds once the clock unit is known and as if seconds before, which
is the strict reading; a millisecond host's repeat moves by exactly 0 either way.

`gvtest --repeat N` draws every frame N times at one host time. `verify.sh`
renders the default look, the memory turned up (noise, Stability, Persistence,
an 8 kpps crawl) and restart-each-frame once and with `--repeat 3`, and needs
them byte-identical; then `--repeat 12` must differ from one draw, because a
stopped clock has to keep scanning.

**☠️ Hand the host its GL state back.** FFGL's contract is that a plugin leaves
the default state behind it, and three things here didn't:

- **The beam texture stayed bound on unit 1.** `ffglex::ScopedSamplerActivation`
  sets the active unit back to **0** when it ends, and `Scoped2DTextureBinding`
  unbinds whichever unit is active when *it* ends. Interleaved for two units
  that happens to come out right; for three, unit 2 unbinds itself, then unit
  1's binding ends while unit 0 is active. The composite's three textures now go
  through `UnitTexture`, which unbinds its own unit and returns to unit 0.
- **The readback set `GL_PACK_ALIGNMENT` to 1 and left it.** A one-byte-per-texel
  mask needs 1 for any width that isn't a multiple of four, so it still sets
  it, but saves the host's value first and puts it back.
- **`PassBuffer::Clear` left the clear colour at transparent black.** `Ensure()`
  clears every new buffer, so a resize or a Trace Size drag changed the host's
  clear colour. It saves and restores `GL_COLOR_CLEAR_VALUE` now.

`gvtest --glstate` sets a host-chosen state before each of 11 kinds of draw
(first frame, steady, a repeat, a reallocation, every Background, Persistence
on) and reports anything left different.

**☠️ Nothing slow, and no shell, in a constructor.** Arena 7.29 builds a new
instance while it deinitialises the old plugin on another thread, and the SDK's
`instantiateGL` reads its prototype again after the constructor returns: a slow
constructor is the window the prototype gets deleted in (Spasis crashed that
way). The first constructor here opens the diag log, and it used to make the
folder with `std::system( "mkdir -p '…'" )`: a shell spawned inside the host,
about 4.6 ms, and broken by a quote anywhere in the path. It is `mkdir(2)` a
component at a time now. `gvtest --ctor` times the first construction in a fresh
process (0.11–0.26 ms on 2026-11-28, most of it opening the log) and the next
nineteen (about 4 µs), against a 2 ms limit each.

**Alpha through an effect is premultiplied.** Resolume hands an effect
premultiplied colour and treats what comes back the same way (measured on
downpour, Arena 7.29); it is a *source* whose output it reads as straight.
Background = Alpha writes the light over nothing premultiplied, and the other
Backgrounds add the beam to an opaque or clip background. There is no `--alpha`
check in this repo, so that is by reading the composite, not measured.

**Resolume's own preset menu.** From v0.1.1 the plugin writes six presets into
`Documents/Resolume <Edition>/Presets/Video Effects/SW Galvo/`, so they appear in
the dropdown at the top of the effect's panel. There is no Preset control, so
`presets/arena.json` is written **by hand** and is the only source; the fleet's
kit (`stoatworks-backend/resolume-presets/arena_presets.py`) builds the XML that
`cmake/ArenaPresets.cmake` compiles in. Workflow: edit `arena.json` →
`arena_presets.py build .` → rebuild → restart Arena (it reads the folder once,
at startup) → `arena_presets.py check .` and `shots .`. `verify.sh` runs
`build . --check`. Each preset writes the scanner and the beam and leaves the
`keep` list alone: Detect On, Detail, Threshold, Stability, Trace Size, Min
Length, Simplify, Background, Mix and Arena's Opacity, because the outline and
the routing depend on the operator's clip. The installer runs once per process
from the constructor (Arena lists presets after the SDK's prototype instance),
only inside Arena or Avenue; it never deletes, never overwrites a file it didn't
write, keeps the user's edits and deletions through a ledger in Application
Support (`%APPDATA%` on Windows), logs one line when it does work, and stops with
`STOATWORKS_ARENA_PRESETS=off`. `source/ArenaPresets.{h,cpp}` and the CMake file
are vendored: fix the master and re-run its `sync.sh`. Checked in Arena 7.29 on
macOS on 2026-11-28: all six listed, applied exactly, and the contact sheet
looked right. On Windows: in Arena 7.27.1 in a virtual machine with no graphics card, the CI build loads with all 29 controls as they should be, draws, and lists all six presets, each recalling exactly.

**A closed contour's first vertex must be emitted ONCE.** It is the only vertex
the beam both departs from and arrives back at, and emitting it at both ends
gives it one lit point more than every other corner. The symptom is subtle and
the diagnosis is not: `gvtest --dwell` printed the four corners of a square as
`2.673 2.244 2.244 2.255` — one corner 19% brighter than the other three, from
a perfectly symmetrical input. It is emitted at the **arrival**, because that
is where the mirror is actually decelerating. `PointStream.cpp` says so at the
one `if` that does it.

**`ScopedFBOBinding` does not restore the viewport.** It restores the
framebuffer binding and only that (SDK `b1afaf9`). So every pass's
`ResizeViewPort()` leaks into the pass after it, and the composite — which
draws to the host's framebuffer and so has no buffer of its own to size itself
from — inherits whatever the last pass left. Here that would be the *trace-size*
stabilise buffer, so the whole effect would render into a 320-pixel corner.
`ProcessOpenGL` captures the host viewport up front and restores it before the
composite for that reason.

**Every `ffglex::Scoped*` binding clears to 0 on scope exit — it does not
restore.** `FFGLFBO::Initialise` sizes its new colour texture under one of
those, so *allocating a buffer silently unbinds your input texture from the
active unit*. The symptom is the dangerous part: correct on every frame except
the one that allocates. Every `Ensure()` in `ProcessOpenGL` therefore happens
before anything binds a texture. `ScopedSamplerActivation` has the same habit
with the active unit, which is what `UnitTexture` is for (above).

**`ffglex::FFGLFBO::Release()` leaks the colour texture.** It deletes the
framebuffer and the depth renderbuffer, then tests `depthBufferID` a second
time where it plainly meant `colorTextureID`. `PassBuffer::Destroy()` deletes
it first. It matters here rather than being pedantry: the trace buffers
reallocate whenever `Trace Size` changes, and an operator drags that.

**Colour Mode = Clip must read the clip BLURRED.** A contour runs along a
boundary, which is precisely the one place in the picture where the colour is
ambiguous — a point sample lands on whichever side the rounding fell. The
symptom was a ring whose outer circle came out cyan and whose inner circle came
out grey, from the same clip, for no reason an operator could see. It is read
at a mip level matched to the spot, so what the beam takes is the colour of the
region it is passing through.

**A ranged parameter cannot have a ranged default.** `SetParamInfo` clamps an
`FF_TYPE_STANDARD` default into 0..1 *before* returning, and `SetParamRange`
can only be called afterwards. `FF_TYPE_INTEGER` is exempt and passes its
default through untouched — which is why Galvo Speed really is declared in
kpps, Trace Size in pixels and Blanking Delay in signed points, and why those
four are the only parameters `--set` takes in real units.

**`SetParamGroup` collapses RUNS of consecutive same-group ids.** The enum
order in `Galvo.h` is therefore load-bearing: insert a parameter mid-enum and a
group silently splits in two, *and* every saved composition renumbers. Append
only.

**The plugin registers itself from a file-scope constructor.** `CFFGLPluginInfo`
is never referenced by name, so in a **STATIC** archive the linker may drop the
whole translation unit, giving a bundle that loads, exports `plugMain`, and
reports that it contains no plugins. The core is an **OBJECT** library for that
reason. Verify with `nm -gU … | grep _plugMain` *and* an actual host load —
`tools/verify.sh` does both, the second through `oxbow`.

**Binding texture 0 to a declared sampler makes the driver complain.** The
trace shader declares `CopyTexture` whether or not Colour Mode is Clip, and the
harness renders with no clip at all; binding 0 there logs `unit 0 ... is
unloadable and bound to sampler type (Float)` once per instance, from a plugin
that is working perfectly. The unused unit is pointed at the accumulation
buffer we are *not* drawing into.

**GLSL reserved words, and this plugin walks straight into several.** `sample`
is reserved and a plugin about beam samples wants it everywhere; `half` is
reserved and the segment maths wants a half-length. Hence `sampleA`/`sampleB`
and `halfLen`. Shader errors surface only at **runtime**, as "the effect does
nothing", with a line number in a file that does not exist because the trace
shaders are assembled from strings.

**`set -o pipefail` plus `grep -q` is a race, and the big binary loses.**
`nm -gU "$bin" | grep -q _plugMain` reports failure *because* the symbol was
found: `grep -q` exits at the first match, `nm` takes SIGPIPE, and `pipefail`
propagates it. It is output-size dependent, so it looks intermittent. Capture
into a variable and match with `case` — `verify.sh` and `release.yml` both do.

**The harness needs a synthetic clock.** Left to the wall clock it renders a
hundred frames in a few milliseconds, so the frame delta clamps to its minimum,
the scanner's budget is tiny and nothing is reproducible. `gvtest` drives
`SetTime` on a synthetic 60 fps clock and declares its unit outright rather
than letting the calibration infer one.

**The host clock unit is not the same in the two hosts.** Under `oxbow` this
plugin sees **seconds** — its detector settled on `scale=1.000000` by frame 60
on the 2026-09-21 Windows run. Under **Arena** the host time is in
**milliseconds** (raw ≈ 574,073 at the time of that run), which is what the
unit detection is for and the first time that code has met a real host. Arena
7.29 on macOS hands over milliseconds too (`scale=0.001000` on 2026-11-28). Do
not hard-code either unit, and do not assume a number logged under `oxbow` says
anything about what Arena hands over.

### Driving Arena on win-lab

**An ssh session on Windows lands on the service window station, which has no
desktop.** Launch Arena from there and it sits at about 31 MB doing nothing,
cannot be screenshotted, and never loads a plugin. Arena has to be started in
the console session (session 1) through the scheduled-task wrapper
(`C:\arena-lab\s1.ps1` on win-lab). Everything else about the run depends on
getting this right first.

**Arena's REST API lists effects by `idstring`, and its add-effect endpoint
lies.** `/api/v1/effects` and `/api/v1/sources` are a good registration check —
they name the plugin under its FFGL id (`GV01` here), with the description the
plugin declares — but POSTing an effect onto a layer or clip returns **200
while adding nothing**. Instantiation has to be driven from Arena's own effects
browser (double-click applies to the current selection), and the proof that it
instantiated is the plugin's **diag log**, not the clip's effect list: the
effect lands on the composition, and `/api/v1/…/clips/1` still showed only
`Transform` afterwards. That was 7.27.1 on win-lab. On **7.29 on macOS** the
preset kit adds effects to a layer through
`/composition/layers/N/effects/video/add` and reads their values back, and it
worked; but an effect on a layer with nothing playing is never drawn, so the
first contact sheet on 2026-11-28 was black throughout and the log had no
`GL vendor` line until it was retaken over a picture. A value read back is not a
frame drawn.

---

## Shape of the code

    source/Tracer.*        thin, walk, simplify. No GL.
    source/PointStream.*   order, sample, dwell, blank, decimate. No GL.
    source/Scanner.*       the second-order mirrors and the point budget. No GL.
    source/render/Beam.*   decay, then energy along the path. The GPU half.
    source/Shaders.cpp     all GLSL: copy, edge, stabilise, decay, trace,
                           composite.
    source/Controls.*      0..1 host parameters to physical units.
    source/PassBuffer.*    FFGLFBO with the leak fixed, three sampling modes.
    source/Galvo.*         the plugin: parameters, buffers, the frame, and the
                           repeat-draw guard.
    source/Diag.*          a log file, for the shader that will not compile.
    source/ArenaPresets.*  the installer for Resolume's own preset menu.
                           VENDORED from stoatworks-backend/resolume-presets.
    presets/arena.json     the six presets, by hand; presets/arena/**.xml is
                           built from it by the kit and compiled in.
    tools/gvtest/          the offline harness.
    tools/sweep.py         no control is silently dead.
    tools/verify.sh        all of it, plus what the release job would check.
    demo/                  the browser demo. plugin.js holds a copy of every
                           shader and a PORT of the four CPU files; vendor/ is
                           the shared kit and is not edited here.
    demo/tools/            check_shaders.py: the copies have not drifted.

The frame, in order:

1. **copy** — picture size, mipmapped. Resolves `MaxUV` once. The mip chain is
   what lets the edge pass detect at a scale rather than at a pixel.
2. **edge** — *trace* size. Sobel on the selected channel, reading the copy at
   the mip level that matches the trace resolution plus Detail. This is what
   makes the readback small: the mask is born at 320 pixels wide rather than
   being shrunk to it afterwards.
3. **stabilise** — trace size, ping-ponged. Asymmetric temporal filter, then
   the threshold. Red is the mask; green is the pre-threshold value that feeds
   back, so Threshold can move without the history re-converging.
4. **readback** — one `glReadPixels` of one byte per trace texel.
5. **trace, order, stream, scan** — CPU, no GL.
6. **decay + trace** — picture size, additive, into the ping-ponged
   accumulation.
7. **composite** — output size, to the host.

A repeat draw of the same instant (see the first trap) is step 7 alone.

**Three things live on the CPU because GL 4.1 core cannot do them**, not
because it was convenient: contour following is sequential pointer-chasing, and
FFGL on macOS has no compute shaders (4.3), no SSBOs (4.3) and no image
load/store (4.2). That constraint is also the gift — the entire physics of this
plugin is plain C++ that a test can call with no context at all.

---

## What is genuinely verified, and what is assumed

**Verified, by measurement, on this machine (M4 Max, macOS 26.4):** all of it
`tools/verify.sh`, 26 checks (22 without oxbow). The figures date from
2026-09-21 unless marked v0.1.1 (2026-11-28).

- **The galvo really is a second-order system.** Step overshoot matches
  `exp(-pi z / sqrt(1-z^2))` at five dampings on both axes — 0.2537 measured
  against 0.2538 predicted at z=0.4 — and the residual eight points after the
  step matches the *exact* closed form to three decimals at every damping,
  including the critically- and over-damped cases where the formula changes
  shape.
- **Energy is conserved.** The light in a frame varies by **0.026%** across
  twelve galvos spanning 8–60 kpps and 0.4–1.2 damping, and by **0.011%**
  across an 8:1 range of point rates. Tolerance is 0.5%. It sits 0.33% below
  the analytic prediction, and that deficit is the 16-bit accumulation buffer —
  measured, not guessed: RGBA32F brings it to 0.016%. See `render/Beam.h` for
  why 16F ships anyway.
- **Dwell predicts brightness.** A corner with four dwell points is **4.27×**
  the mid-side brightness against a predicted 4.19× (+1.9%), and the side's own
  peak is within 1.0% of its closed form. All four corners of a square now
  agree to 0.5%.
- **The tracer does what it claims.** A one-pixel square outline is one closed
  contour of perimeter 319 against 320 expected, in four vertices; the same
  square as a three-pixel band is still *one* contour after thinning; a 270°
  arc is one **open** contour of the right length; and a filled square pushed
  through the plugin's own detect passes comes back as one closed contour
  within 2.3% of its predicted perimeter.
- **The point budget behaves.** 4000 points at 8 kpps take exactly 30 host
  frames to scan, and the engine's own counter agrees frame by frame across
  four point rates. Restart-each-frame pins the cursor at 500 and completes no
  scans, which is the "too busy, cut it off" behaviour rather than the crawl.
- **No dead controls.** All **24** swept parameters measurably change the
  picture, each with the context that makes it mean anything (`tools/sweep.py`).
  `Min Length` was genuinely dead until the test card grew short dashes for it
  to drop — the control was fine; the card had nothing in the range it governs.
- **A repeat draw changes nothing (v0.1.1).** The default look, the memory
  turned up and restart-each-frame are byte-identical drawn once and drawn three
  times a frame, and twelve draws at one time (a stopped clock) still scan.
- **The host's GL state comes back (v0.1.1).** 11 kinds of draw, all leaving
  the state as the host set it.
- **The constructor takes microseconds (v0.1.1).** First construction
  0.11–0.26 ms, which includes opening the log; the next nineteen about 4 µs.
- **The preset XML is current (v0.1.1).** The kit's `build . --check`.
- **It loads in a real FFGL host.** `oxbow selftest` instantiates it and renders
  120 frames with no GL error, reporting `SW Galvo` / `GV01` / `effect` and 28
  parameters in four groups with the About line populated.
- **The build is universal and exports `plugMain`** — `lipo` reports
  `x86_64 arm64`, `nm -gU` finds `_plugMain`, the plist names a binary that is
  really there, and the ad-hoc codesign the release job runs succeeds.
- **The render cost**, by `gvtest --bench` (60 frames each, 20-frame warm-up,
  `glFinish` both sides, default controls), over four runs:

  | | ms/frame | of which CPU | readback alone |
  | --- | --- | --- | --- |
  | 1280×720 | 0.69 – 0.96 | 0.55 – 0.82 | 0.33 – 0.59 |
  | 1920×1080 | 0.77 – 0.90 | 0.64 – 0.76 | 0.33 – 0.45 |
  | 3840×2160 | 1.43 – 1.61 | 1.27 – 1.45 | 0.94 – 1.12 |

  Ranges rather than figures, because the spread is the finding. **720p and
  1080p are indistinguishable** — 720p came out slower than 1080p in two runs
  of four — and the reason is that this plugin's cost is not its rasterisation.
  The GPU half is about 0.15 ms at every resolution, because it draws one quad
  per scanner interval and the interval count depends on the point rate rather
  than on the raster. Everything else is `glReadPixels` stalling the pipeline,
  and how long that stalls depends on what was queued behind it.

  Two things follow. **Lowering Trace Size is the performance control**, not
  lowering the output resolution. And a PBO would move the needle here in a way
  nothing else would — see the assumptions below.

  v0.1.1 on 2026-11-28 measured 0.702 / 0.749 / 1.347 ms, readback alone 0.329 /
  0.322 / 0.907, inside the ranges above. The harness draws each frame once; in
  Resolume each extra view of the same instant now costs the composite alone.

**Verified on Windows, on win-lab, 2026-09-21** (x64 Windows 11 Pro, **no
GPU** — the adapter is the Microsoft Basic Display Adapter and OpenGL comes
from Mesa llvmpipe dropped in beside Arena):

- **The x64 DLL builds and exports the entry point.** It is cross-compiled in
  the Parallels guest on this Mac (ARM64 Windows 11, MSVC 2022 Build Tools,
  `cmake -A x64`, vcpkg triplet `x64-windows-static-md`) — the same route the
  fleet's `~/Projects/resolume/winbuild` scripts use, because there is no x64
  Windows machine in the *local* build loop. `Galvo.dll` is **404,992 bytes** and
  `dumpbin /EXPORTS` shows **`plugMain`**. The released DLL is a separate build,
  made by the release workflow on a GitHub runner.
- **Resolume Arena registers it.** Arena 7.27.1 (build 15990) lists `SW Galvo`
  among 112 video effects via `/api/v1/effects`, under `idstring` `GV01`, with
  the description the plugin declares.
- **Arena loads the DLL.** The diag log under `%LOCALAPPDATA%\galvo\` carries
  `plugin loaded build=<stamp>` with the stamp of the DLL built minutes earlier.
- **Arena instantiates it and the shaders compile.** Applied from Arena's own
  effects browser, it logged
  `GL vendor=Mesa renderer=llvmpipe (LLVM 22.1.8, 256 bits) version=4.5 (Core Profile) Mesa 26.2.0`
  followed by `initialised`, and Arena drew its inspector for it, groups and
  all. The log is clean of WARN/ERROR/FAIL.
- **It instantiates and renders headlessly on x64 Windows too.** `oxbow`, built
  x64 in the same guest, ran `selftest`: **120 frames, gl error `0x0`, PASS**,
  with **35,726 of 921,600 pixels lit (3.9%)**.

Note what that run does **not** say. Everything ran on a software rasteriser,
so there is **no GPU result and no performance result on Windows** — nothing was
timed there, and the ms/frame table above stays macOS-only. Nothing beyond
instantiation was exercised in the host either: no long session, no composition
save and reload, no preset recall. That was v0.1.0; v0.1.1 on Windows:
in Arena 7.27.1 in a virtual machine with no graphics card, the CI build loads with all 29 controls as they should be, draws, and lists all six presets, each recalling exactly.

**Run in Resolume Arena 7.29 on macOS, 2026-11-28** (v0.1.1, a local build,
driven through Arena's REST API):

- **It instantiates on the Mac's GPU.** The diag log has
  `GL vendor=Apple renderer=Apple M4 Max version=4.1 Metal - 90.5` and
  `initialised` from Arena, and the clock detector settled on milliseconds
  (`scale=0.001000`).
- **The preset installer ran** at Arena's start: `arena presets: …: 6 written,
  0 updated, 0 unchanged, …, 0 failed`.
- **The six presets are in Resolume's menu and apply exactly.**
  `arena_presets.py check`: every one listed under the effect, and adding the
  effect with each gives exactly the values `presets/arena.json` asks for.
- **They look like what they're called.** A contact sheet from Arena's
  composition monitor, each preset over the kit's test picture: green crisp
  outlines for Pro Scanner Green, soft fat strokes for Hobby Galvo, the hue
  sweep for Long Exposure Rainbow, and Too Busy to Draw caught mid-crawl with
  almost nothing drawn.

What it does **not** say: nothing was timed in Arena, the repeat-draw and
GL-state fixes are proved in `gvtest` rather than by measuring Arena, and no
composition was saved and reopened.

**Assumed, or not yet done:**

- **Never run on a GPU in Resolume on Windows.** Arena there has registered,
  loaded and instantiated it, and drew its inspector with the four groups — but
  only on llvmpipe. On macOS it has run on the GPU (above). Whether 28 controls
  is too many in practice and whether an operator can find Blanking Delay are
  still untested, and so is every question about speed in the host.
- **The kpps → bandwidth mapping is ours and is a rule of thumb.** A scanner
  rated at P pps is taken to settle a step in eight point periods at 0.7
  damping. That is stated in `Controls.h` so it can be argued with; it has not
  been checked against a real scanner's ILDA test-pattern figures.
- **No real projector has been driven.** This models an ILDA scanner; it does
  not output ILDA, and there is no DAC path. The point stream is ILDA-*style*,
  not ILDA-format.
- **Windows has been run, but only on a software rasteriser.** The x64 DLL
  builds, registers, loads and instantiates in Arena on win-lab (above), and
  passes `oxbow selftest` there. What is still missing is a GPU: no frame
  timing was taken on Windows and nothing about performance there is known.
  The DLL tested in Arena was the hand-built one; the released DLL comes from
  the release workflow's `windows-latest` job, which has run and passed, but
  that build has never been put in front of Arena. `ci.yml` is macOS-only, so
  no Windows build runs on a push.
- **The one-frame-old question does not arise, and that is a cost.** The
  readback is synchronous rather than a double-buffered PBO like vectrix's, so
  the trace is of *this* frame — at the price of a pipeline stall. A PBO would
  halve the frame cost and make the contours one frame late. That is the single
  most valuable thing left to try.
- **No Plotter mode**, which the spec offered as optional. The scanner is
  finished and verified; the plotter is not started.
- **No OpenFX port**, not required for 0.1.x. The browser demo came later; see
  *The browser demo* below.
- **The demo still describes Galvo Speed the old way.** Its Galvo Speed hint
  says "a slow scanner both rounds corners more and runs out of points sooner",
  and its header and description list "the rounding at speed"; `Galvo.h`'s
  header comment says "the rounded corners at speed". Only the docs were
  corrected in v0.1.1.
- **`ATTRIBUTIONS.md` is still a provisional hand copy**, written in the shape
  the fleet's sync scripts generate. `sync-attributions.py` does not know this
  repo yet, so the next thing to register it in is that script's master lists.
  `StoatworksAbout.h` is no longer hand-written: the project is registered in
  the website's `projects.json`, in `sync-about.py`'s TARGETS and in
  `attributions/names.json`, and the header is generated from there. It still
  carries `guide=""`, because no user guide exists.

---

## The browser demo

`demo/` is the page at **galvo-demo.stoatworks-labs.com**. It is the hard case
in that suite, and worth understanding before changing anything in it.

Every other demo in the fleet is a shader with some parameter arithmetic around
it, so porting one means copying the GLSL across and re-deriving a few
mappings. **This plugin is not a shader.** Between the edge passes and the beam
renderer sits the entire CPU half — `Tracer`, `PointStream`, `Scanner` and
`Controls` — and without it the page would render a black canvas. So all four
are ported into `demo/plugin.js`, in JavaScript, function for function, and
that port is the demo's weak point: `check_shaders.py` proves the GLSL is the
plugin's, and **nothing at all proves the port is**. Change one of those four
files and change the page by hand to match.

Three things in the page are deliberately not what the plugin does, each
because WebGL2 will not do the plugin's version:

- **The two stabilise buffers are RGBA8, not RGBA16F.** The plugin reads its
  mask back with `GL_RED`/`GL_UNSIGNED_BYTE`; WebGL2 refuses a byte read of a
  float framebuffer, and the alternatives (`RGBA`/`FLOAT`, or a half-float read
  and a manual decode) are either not portable or not worth it for a buffer
  whose useful channel is a byte in the plugin too. The cost is that the green
  channel — the pre-threshold value Stability feeds back — is quantised, so the
  temporal filter has coarser memory on the page than in the plugin.
- **The four `FF_TYPE_INTEGER` parameters are dropdowns**, because the demo kit
  has no integer control. Trace Size is the one that had to be thinned: 481
  entries is not a control, so the page offers every twentieth pixel.
- **The About block is absent**, as on every page in the suite.

The page also carries a line of statistics under the canvas — contours, points
in the stream, points scanned this frame, and the CPU cost. That is not
decoration. Galvo's most distinctive behaviour is what happens when a frame
exceeds the scanner's point budget, and without those numbers a crawling
picture reads as a broken page rather than as a projector running out of
points. The `Too busy to draw` preset puts a visitor there in one click.

The clip list is ordered `alpha` first on purpose. The Geometry card — the
fleet's default choice — is a fine-line test card, and at a 320-pixel trace
resolution taken from a 960-pixel picture its lines are below the mip level the
Sobel reads at, so it traces almost nothing. That is correct behaviour and it
looks like a bug. `Shape on transparency` is a logo-shaped outline, which is
what this plugin is for.

---

## Decisions taken without asking

The brief said to decide and move on, so: **Detect On** carries tinsel's four
modes verbatim rather than a reduced set, because the trap in the `Luma or
Alpha` default is worth inheriting the fix for. **Trace Size is an integer in
pixels** rather than a 0..1 scale, because an operator who wants 320 wants 320.
**The scan-rate floor decimates by regenerating the stream at a lower density**
rather than by dropping every Nth point, because dropping points from a
corner's dwell burst is exactly the wrong place to lose them. **Persistence is
an exposure, not a phosphor** — one decay, no colour cascade — because the
reference is a camera watching a laser, which is how anybody has ever seen one
photographed. **There is no Preset control**, because the fleet's in-plugin
preset mechanism carries a host-echo trap that deserves its own pass rather than
being copied in at the end of a build. From v0.1.1 the six looks worth naming
live in Resolume's own preset menu instead (see the traps), which needs no
control.

For the browser demo, again without asking: **the whole CPU chain is ported
rather than a subset of it**, because every part of it is load-bearing for the
picture — drop the tracer and there is nothing to scan, drop the scanner and
there is no crawl, drop the corner dwell and the thing the plugin is for is
gone. **The page's presets are the page's own** and are labelled as such, since
the plugin shipped none when the page was written (its comment still says so;
since v0.1.1 the plugin has six in Resolume's menu, which the page doesn't
mirror). **The repeat-draw guard is not ported**, because a browser draws each
frame once. And **`gvtest --pipe` reads whole frames or stops**: a
partial frame at the end of a pipe is the end of the stream, not a frame to
render, because half a frame of garbage through a plugin with memory poisons
every frame after it.

## Notes

Cross-cutting fleet knowledge lives in
[fleet-notes](https://github.com/stoatworks-labs/fleet-notes). The renderer's
lineage is **vectrix**; the detect chain's is **tinsel**; the readback-and-walk
shape is **vectrix**'s Trace source, done at higher resolution and with the
ordering moved into its own file.
