# galvo

An ILDA laser projector as an FFGL **effect** (`GV01`) for Resolume
Arena/Avenue: the clip's outlines traced into contours, scanned by two
galvanometer mirrors at a fixed point rate, and lit by where the beam actually
went. C++17 + GLSL 4.10, CMake MODULE → universal `.bundle` (macOS) + Windows
`.dll`. MIT.

Read `AGENTS.md` before changing the tracer, the point stream, the scanner or
the beam renderer.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Universal (what ships): `cmake -B build-universal -DCMAKE_BUILD_TYPE=Release`
- Build: `cmake --build build`
- Install into Arena: `cmake --install build`
- Render a frame offline: `./build/gvtest --out /tmp/f.png --size 1920x1080`
- Set anything by name: `--set "Galvo Speed=12" --set "Corner Dwell=6"`
- List parameters, with type and range: `./build/gvtest --list`
- The test card alone: `./build/gvtest --card /tmp/card.png`
- Film a clip through it: `... | ./build/gvtest --pipe --size 1920x1080 [--script cues.txt] | ...`
  — raw RGBA frames on stdin, raw RGBA frames on stdout, the fleet's format, so
  one filming script drives any of the plugins. A `--script` line is
  `frame  Parameter Name  value`, in that parameter's own units, held before
  the first key and interpolated between. **A reel has to be filmed from its
  first frame**: the stabilise pass, the accumulation buffer and the scanner's
  cursor all carry across frames, so there is no seeking.

An **integer** parameter is set in its own units — `Galvo Speed=12` is 12 kpps,
`Trace Size=480` is 480 pixels. Everything else is 0..1.

## Verify
- Everything: `tools/verify.sh` (fresh universal build + every check + oxbow;
  26 checks, 22 without oxbow built beside the checkout)
- The demo's shaders are still the plugin's: `python3 demo/tools/check_shaders.py`
- The contour tracer: `./build/gvtest --trace`
- The galvo is a second-order system: `./build/gvtest --step`
- The point budget and the crawl: `./build/gvtest --budget`
- Light does not depend on the galvo: `./build/gvtest --energy`
- Corners are brighter by what dwell predicts: `./build/gvtest --dwell`
- The host's GL state comes back after every kind of draw: `./build/gvtest --glstate`
- A constructor takes microseconds, the first too: `./build/gvtest --ctor`
  (fresh process; limit 2 ms each)
- Every frame drawn N times at one host time, as Resolume does: add
  `--repeat N`. `verify.sh` compares `--out` once against `--repeat 3` byte for
  byte in four cases: the default look, memory turned up, restart each frame,
  and `--repeat 12` (a stopped clock) must still scan.
- No dead controls: `python3 tools/sweep.py` (`--size WxH`, `--jobs N`)
- Render cost: `./build/gvtest --bench` (0.70 / 0.75 / 1.35 ms at 720p / 1080p /
  4K on 2026-11-28; the harness draws each frame once)
- Resolume's preset menu: `verify.sh` runs the preset kit's `build . --check`
  (skipped, and said so, without `~/Projects/infrastructure/stoatworks-backend`)

`--step`, `--budget` and the synthetic half of `--trace` need **no GPU** — the
whole CPU half of this plugin is plain C++ — which is why CI runs them.

## Notes
- **Nothing is drawn.** The dwell dots, the rounded corners, the hooks and
  tails, the flicker of a busy frame: all of it falls out of a second-order
  mirror following a point stream at a fixed rate. If you are tempted to draw
  one of them, the chain is wrong somewhere and that is the bug.
- **`1/v` is never computed.** Energy per sample interval is spread over the
  distance covered; the dwell law falls out. Do not "simplify" it.
- **`dt` lives in the sample**, not in a block-wide rate. That is what makes
  the light independent of the point rate as an identity rather than a tuning.
- **Galvo Speed does not round corners.** `OmegaFromPointRate` scales the
  mirror's natural frequency with the point rate and Density is per picture
  height, so the scanned path is bit-identical at 8 and 60 kpps. Galvo Speed
  sets how much path a frame draws (the crawl, the flicker) and the Scan Rate
  Floor budget; rounding is Density, Corner Dwell and Damping. The docs said
  otherwise until v0.1.1; so do comments in `Galvo.h` ("rounded corners at
  speed") and the demo's Galvo Speed hint.
- ☠️ **A draw is not a frame.** Resolume draws each instant two or three times
  (preview, output, thumbnails) with the same `SetTime`. A draw whose raw host
  time moved less than `kRepeatSeconds` (0.5 ms) only calls `Composite()` on
  the buffers as they are: no stabilise step, no readback, no scan, no decay.
  More than `kMaxRepeats` (8) in a row is a stopped clock and steps again.
  `haveFrame` is false until a draw has finished one, so a repeat never shows
  half a frame. Before v0.1.1 a view with Persistence 0 showed only a fragment.
- ☠️ **Hand the host its GL state back.** `ScopedSamplerActivation` resets the
  active unit to 0 on exit, so three interleaved sampler/texture pairs left the
  beam texture bound on unit 1. Use the local `UnitTexture`. The readback saves
  and restores `GL_PACK_ALIGNMENT`; `PassBuffer::Clear` restores the clear
  colour. `gvtest --glstate`.
- ☠️ **Nothing slow, and no shell, in the constructor.** Arena 7.29 builds an
  instance while it deinitialises the old plugin on another thread, and the
  SDK's `instantiateGL` reads the prototype after the constructor returns.
  `diag::init()` still runs in the constructor here, so its folder is made with
  `mkdir(2)`; never `std::system` (it was ~4.6 ms and broke on a quote in the
  path).
- **Alpha through an effect is premultiplied**, in and out (measured on
  downpour, Arena 7.29; a *source* is read as straight). Background = Alpha
  writes the light over nothing premultiplied, which is right for that. There
  is no `--alpha` check in this repo, so that is by reading, not measured.
- The CPU half (`Tracer`, `PointStream`, `Scanner`) has **no GL in it at all**.
  Keep it that way: it is what makes the physics testable without a GPU.
- **One synchronous `glReadPixels` per frame**, of the small mask. It is a
  pipeline stall and it is the single biggest cost in the plugin — about 0.4 ms
  at 720p and 0.9 ms at 4K. `--bench` reports it separately for that reason.
- A **closed contour's first vertex is emitted once**, at the arrival. Emitting
  it at both ends made one corner of every square 19% brighter than the other
  three, and `--dwell` measured it.
- **Colour Mode = Clip reads the clip blurred**, at a mip level matched to the
  spot. A contour runs along a boundary, which is the one place a point sample
  is a coin flip between the two sides.
- `sample`, `half`, `layout`, `filter`, `input`, `output`, `common`, `active`,
  `patch`, `flat` are GLSL reserved words. A shader error surfaces only at
  runtime, in the diagnostics log, as "the effect does nothing".
- **`ScopedFBOBinding` restores the framebuffer and NOT the viewport**; every
  `ffglex::Scoped*` binding clears to 0 rather than restoring. Allocate every
  buffer before anything binds a texture, and bind textures with `UnitTexture`.
- `SetParamInfo` clamps a STANDARD default into 0..1 before `SetParamRange` can
  widen it. `FF_TYPE_INTEGER` is exempt, which is why Galvo Speed is in kpps.
- Override `SetTextParameter` to return `FF_SUCCESS` for the About block, or no
  host can instantiate the plugin at all.
- `galvo_core` is an **OBJECT** library, not STATIC — the plugin registers
  itself from a file-scope constructor nothing references by name.
- macOS build must be universal. Verify with `lipo`, never the build log.
- FFGL id is `GV01`. Display name `SW Galvo` (16 characters is the limit, for
  parameter names too: Arena, REST, Companion and OSC see a cut name, and
  renaming a control later resets it in every saved composition).

## Presets in Resolume's own menu

Six Arena-native presets (Pro Scanner Green, Hobby Galvo, Ringing Mirrors,
Hooks and Tails, Long Exposure Rainbow, Too Busy to Draw), written by the plugin
into `Documents/Resolume <Edition>/Presets/Video Effects/SW Galvo/`. There is no
Preset control, so **`presets/arena.json` is written by hand** and is the
source; there is no table tool.

- Workflow: edit `presets/arena.json` →
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build .`
  → rebuild → restart Arena (it reads the folder once, at startup) →
  `arena_presets.py check .` against it, then `shots .` and look at the sheet.
  An effect with no picture under it snapshots black, as the first sheet on
  2026-11-28 did (every frame identical, the source included); it had to be
  retaken. `verify.sh` runs `build . --check`.
- `keep`: Detect On, Detail, Threshold, Stability, Trace Size, Min Length,
  Simplify, Background, Mix and Arena's Opacity — the routing and the outline
  belong to the operator's clip. Edge Mask is a diagnostic Background, never a
  preset. Every preset writes every other control (the scanner and the beam).
- Too Busy to Draw only crawls on a clip with enough outline to overrun 8 kpps.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are **vendored**
  from `stoatworks-backend/resolume-presets`; fix the master and re-run its
  `sync.sh`. The installer runs once per process from the constructor (Arena
  lists presets after the SDK's prototype instance), only inside Arena or
  Avenue, never deletes, never overwrites a file it didn't write, keeps user
  edits and deletions via a ledger in
  `~/Library/Application Support/Stoatworks/arena-presets/` (`%APPDATA%\Stoatworks\arena-presets\`),
  logs one line when it does work, and is off with `STOATWORKS_ARENA_PRESETS=off`.
- Checked on macOS in Arena 7.29 on 2026-11-28: all six listed and applied
  exactly, and the contact sheet looked right. Windows: in Arena 7.27.1 in a virtual machine with no graphics card, the CI build loads with all 29 controls as they should be, draws, and lists all six presets, each recalling exactly.

## Windows
- The x64 `.dll` is **cross-compiled in the Parallels guest** on this Mac (ARM64
  Windows 11, MSVC 2022 Build Tools, `cmake -A x64`, vcpkg triplet
  `x64-windows-static-md`) — the route the fleet's
  `~/Projects/resolume/winbuild` scripts take. No x64 Windows machine builds it.
- Check it with `dumpbin /EXPORTS` for `plugMain`. The 2026-09-21 build was
  404,992 bytes.
- Tested on **win-lab** (x64 Windows 11 Pro, no GPU, Mesa llvmpipe beside
  Arena). **Start Arena through the session-1 scheduled-task wrapper** — an ssh
  session lands on the service window station and has no desktop. On 7.27.1
  the REST add-effect endpoint returned 200 and added nothing, so v0.1.0 was
  instantiated from Arena's own effects browser. See `AGENTS.md`.
- v0.1.1 on Windows: in Arena 7.27.1 in a virtual machine with no graphics card, the CI build loads with all 29 controls as they should be, draws, and lists all six presets, each recalling exactly.

## In Resolume on macOS
- v0.1.1, a local build, ran in **Arena 7.29** on 2026-11-28 on the Mac's GPU:
  `GL vendor=Apple renderer=Apple M4 Max version=4.1 Metal`, `initialised`, and
  the host clock in milliseconds (`scale=0.001000`). The preset kit added it
  through REST, all six presets checked exactly, and the contact sheet looked
  right. Nothing was timed in Arena.

## Not done yet
- **Never run on a GPU in Resolume on Windows.** Arena 7.27.1 on Windows
  registered, loaded and instantiated v0.1.0, and the shaders compiled — on
  llvmpipe, a software rasteriser. Nothing was timed there. v0.1.1 on Windows:
  in Arena 7.27.1 in a virtual machine with no graphics card, the CI build loads with all 29 controls as they should be, draws, and lists all six presets, each recalling exactly.
- No frame timing in any host; no long session or composition save/reload.
- No user guide, no OpenFX port.
- **The browser demo's CPU half is a port and nothing checks it.**
  `demo/plugin.js` re-implements `Tracer`, `PointStream`, `Scanner` and
  `Controls` in JavaScript, because without them the page has nothing to show.
  `check_shaders.py` covers the GLSL only. Change any of those four files and
  the page has to be changed by hand to match.
- `ATTRIBUTIONS.md` is still a provisional hand copy — `sync-attributions.py`
  does not know this repo. `source/StoatworksAbout.h` is generated by
  `sync-about.py` now; do not hand-edit it.
- No Plotter mode (the spec's optional second look).
- The demo's Galvo Speed hint and header still say a slow scanner rounds
  corners more, and its preset comment says the plugin ships no presets. Both
  stopped being true in v0.1.1; `demo/plugin.js` wasn't changed in this release.

## Browser demo

`demo/` is the page at **galvo-demo.stoatworks-labs.com** (`wrangler.toml`, no
build step; what is committed is what is served).
`.github/workflows/deploy.yml` deploys it on every push to `main` that touches
more than docs; `cf-run npx wrangler deploy` still works by hand. `demo/vendor/`
is copied in by
`~/Projects/infrastructure/stoatworks-backend/resolume-demo/sync.sh galvo` and
is not a place to edit. The repeat-draw guard is not ported: a browser draws
each frame once.

Verify a deploy **by content, never by status code** — a stale page answers a
cheerful 200:

    curl -s 'https://galvo-demo.stoatworks-labs.com/?cb=1' | grep -o '<title>[^<]*'

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside
Resolume), no bundle command. It exists for the one failure that actually
happens: a shader that will not compile, which otherwise looks like "the effect
does nothing" with no message anywhere.

    ~/Library/Logs/galvo/galvo.YYYY-MM-DD.log       macOS
    %LOCALAPPDATA%\galvo\galvo.YYYY-MM-DD.log       Windows

On Windows that log is the **proof of instantiation** — `plugin loaded build=…`,
then the `GL vendor=…` line and `initialised` — because Arena's REST API will
not show you an effect applied to the composition. `plugin loaded` alone is the
constructor, which Arena runs for its plugin scan and for presets; only
`GL vendor` and `initialised` mean it reached `InitGL`. The preset installer
adds one `arena presets:` line when it does any work.
