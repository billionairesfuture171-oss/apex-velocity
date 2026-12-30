# AGENTS.md — APEX VELOCITY

Guidance for AI coding agents and contributors modifying `APEX VELOCITY — Photorealistic World Circuit Racer.html` (single-file Three.js r128 web game, ~8,116 lines).

> **Core Rule:** Preserve every existing feature and mobile optimization guardrail listed below. Because the entire game lives in one self-contained HTML file with zero build step, changes must stay self-contained, dependency-free (besides the existing Three.js r128 CDN scripts), and safe on mid-range Android hardware—specifically the **Samsung Galaxy A17** (both 4G/5G variants).

---

## 1. Repository & File Overview

| File | Purpose |
| --- | --- |
| `APEX VELOCITY — Photorealistic World Circuit Racer.html` | Entire application: inline CSS, HUD/menu HTML, procedural PBR textures, Web Audio engine, physics, AI, Three.js renderer, post-processing, and UI bindings. |
| `README.md` | Minimal repository description. |
| `AGENTS.md` | This file — feature inventory & Samsung Galaxy A17 optimization contract. |

### Key External Dependencies (Do Not Remove or Upgrade Casually)
- `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`
- `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/examples/js/loaders/GLTFLoader.js`
- **No external fonts** are loaded (system font stack only) so the UI boots instantaneously with zero render blocking.

---

## 2. Complete Inventory of Existing Features

Future updates must **never break or silently remove** any of the following features:

### 2.1 Circuits & Locations (`LOCATION_CONFIGS`)
7 closed-loop spline circuits (`TRACK_SCALE = 1.55`, `TRACK_HALF_WIDTH = 9.8`, `BARRIER_DIST = 14.2`, `NUM_CHECKPOINTS = 6`):
1. **NEO TOKYO** (`tokyo`) — Urban night circuit, neon skyscrapers, wet reflections, hairpin.
2. **ALPINE PASS** (`alpine`) — Mountain climbs, snowy peaks, pine hills, sunset default.
3. **COASTAL RIVIERA** (`riviera`) — Turquoise ocean (`createNaturalWaterMaterial`), golden sand, palm curves, villas, sailboats.
4. **EMERALD JUNGLE** (`jungle`) — Rainforest canopy, ancient ruins, tropical palms, blossom instancing.
5. **MONACO HARBOR** (`monaco`) — GP street circuit, harbor chicanes, yachts, sunlit grandstands/hotels.
6. **SAHARA CANYON** (`desert`) — Red-rock mesas, boulders, sweeping dunes, high-speed bends.
7. **NORDIC AURORA** (`arctic`) — Glacial ridge, frosted pines, ice formations, Northern Lights night sky.

Tracks also include sculpted terrain (`createSculptedTerrain`), viaduct skirts, 3D barriers, curbs, overhead highway sign gantries, tunnels (`createTunnelShellGeometry`), chevrons, lamp posts, and distant billboard imposters.

### 2.2 Vehicles & Customization (`CAR_SPECS`, `PAINT_FINISHES`)
- **9 Hypercars / GT Cars** (`createHypercarMesh`):
  - `mclaren_p1` (MCLAREN P1 — default)
  - `lamborghini_veneno` (LAMBO VENENO)
  - `ferrari` (SCUDERIA F-XX)
  - `mclaren` (WOKING 765-GT)
  - `koenigsegg` (VALKYRIE JESKO)
  - `bugatti` (CHIRON W16)
  - `bmw` (M4 GT3-CSL)
  - `mercedes_amg` (AMG GT BLACK)
  - `audi_r8` (AUDI R8 V10)
- **4 Superbikes** (`isBike: true`, routed via `createSuperbikeMesh` with counter-steer lean angle):
  - `ninja_h2r` (KAWASAKI NINJA H2R)
  - `hayabusa` (SUZUKI HAYABUSA)
  - `ktm_rc8c` (KTM RC 8C)
  - `ducati_v4r` (DUCATI PANIGALE V4 R)
- **4 Paint Finishes:** `glossy`, `satin`, `matte`, `chrome` (metalness, roughness, clearcoat, `envMapIntensity`, flake strength).
- **Custom 3D Car Upload (`.glb` / `.gltf`):** File picker (`#btn-load-glb`, `#input-glb-file`) parsed via `GLTFLoader` in `attachGLBToPlayerVisual()` with automatic wheel handling and fallback to the procedural car if reading/parsing fails.

### 2.3 Weather & Atmosphere (`WEATHER_PRESETS`)
5 presets with smooth transition blending (`updateWeatherTransition`):
- `night` (Neon Night — wet road, headlights, stars)
- `sunset` (Golden Hour)
- `rain` (Wet Rain — wet road, headlights, 3D `InstancedMesh` rain streaks, rain ripples on wet asphalt)
- `cloudy` (Overcast)
- `day` (Midday)

Includes a procedural sky dome shader with drifting multi-layer cumulus/cirrus clouds, Mie sun scattering, and twinkling night starfield.

### 2.4 Gameplay Modes, Physics & AI
- **Auto-Drive ON** by default (auto-acceleration; player steers, brakes, drifts, boosts).
- **Laps:** Selectable 1–5 laps (`#laps-selector`).
- **AI Difficulty:** `amateur` (`0.84`), `pro` (`0.96`), `legend` (`1.06`) via `DIFF_MULT`.
- **3 AI Rivals** (`AI_DRIVERS`: L. Moretti, K. Vance, H. Richter) with steering, cornering, and stun/spin reactions.
- **3-DOF Spring-Damper Suspension Physics:** Heave, weight-transfer pitch, lateral roll, and wheel travel inside `updatePlayer()`.
- **Fixed-Timestep Accumulator:** `FIXED_DT = 1 / 60`, clamped accumulator (`max 4 steps` per frame) so physics stay refresh-rate invariant (15–240 Hz).
- **Arcade Drift:** Hold Space or `#touch-drift`; awards live drift pill and cumulative drift score (`totalDriftScore`).
- **Nitro Boost:** Tap Shift or `#touch-nitro` to toggle ON/OFF (180 ms debounce), plus track **Nitro Pads** (`nitroPads`). Triggers radial speed lines (`#speed-lines`), exhaust trails, and FOV/blur response.
- **Stunt Ramps & Takedowns** (toggleable `#toggle-stunts`): 3 curved launch ramps per track (`rampUs = [0.075, 0.54, 0.89]`), slow-mo effects (`slowMoTimer`), takedown spins, impact flash (`#impact-flash`), and 50% NOS slam refill.
- **Police Chase Mode** (toggleable `#toggle-police`): 2 siren interceptor cruisers (`policeCars`), Busted Risk bar (`#busted-fill`), 15 s Escape Timer (`#escape-fill`), Busted finish state, and Escape bonus (+5,000 drift score, 100% NOS).
- **Race Flow:** 3-light starting countdown with beeps, wrong-way detection (`#wrong-way-badge`), car reset (`R` / `#btn-reset`), pause/resume (`Esc` / `#btn-pause`), cinematic letterbox bars (`#cinema-bar-top`/`bottom` + caption), finish slow-mo, and full standings table (`#results-tbody`).

### 2.5 Cameras
3 switchable modes (`CAMERA_MODES`, key `C` or `#btn-camera`):
- `CHASE` (default, with car-center mask for motion blur)
- `HOOD`
- `BUMPER`

### 2.6 Procedural Web Audio Engine (`audio`)
Pure Web Audio API (no external audio files):
- 3-oscillator engine synth (`sawtooth` + `triangle` + `sine` sub-osc) through lowpass filter; pitch multiplier `1.42×` for superbikes.
- Bandpass noise tire screech & wind rush.
- Proximity-scaled police siren oscillator.
- Location- and weather-aware ambient soundscape (ocean waves for Riviera, jungle breeze for Emerald Jungle, mountain wind for Alpine, highway hum for city/others).
- Highpass rain audio when `weather.rain` is active.
- Countdown/finish beeps and mute toggle (`M` / `#btn-mute`).
- Resumes cleanly on user gesture (`audio.resume()`).

### 2.7 Rendering & Post-Processing Pipeline
- **Procedural PBR Textures:** Asphalt (dry & wet roughness maps), carbon fiber, terrain variants, ocean normal map, villa, rock, building windows, barrier, chevron, car paint flake normal, tire tread, brake rotor, curb, checker, contact shadow, light glow, rain streak, trim sheet, bark, foliage, tree imposters.
- **High Graphics Mode (`state.highGraphics = true`):**
  - Planar wet-road reflection pass (`planarRT`, 30% resolution, rendered every 4th–6th frame on wet presets, shadows disabled during reflection pass).
  - Main scene render target (`sceneRT`) with optional `DepthTexture`.
  - Selective HDR bloom (`bloomExtractRT` → 9-tap separable Gaussian `bloomBlurH`/`bloomBlurV` at 34% resolution).
  - Composite shader: FXAA edge anti-aliasing, speed/turn radial motion blur + chromatic aberration, fast 4-tap bilateral SSAO (only when depth texture exists and distance < 95), subtle vignette, pre-ACES color balance, ACES Filmic tone mapping (`0.92` exposure), vibrance boost, single sRGB gamma encode.
- **Low Graphics Mode (`state.highGraphics = false`):**
  - Direct screen pass with `ACESFilmicToneMapping`, `toneMappingExposure = 0.92`, `sRGBEncoding`. Zero post-processing FBO passes.
- **Culling & Batching:**
  - Sector frustum & distance culling (`cullSectors`, active in **both** Low & High modes, cutoff `2200²`).
  - Heavy use of `THREE.InstancedMesh` for buildings, trees, palms, villas, ruins, mesas, boulders, ice, boats, lamp posts, chevrons, tunnel ribs/lights, highway gantries, and rain drops.
- **Zero-Allocation Particle Pools (`fxPools`):** Pre-allocated `InstancedMesh` ring buffers for smoke (96), sand (64), sparks (64), skid marks (220), and nitro trails (64).

### 2.8 UI, Controls & Persistence
- **Main Menu:** Tabbed card (`Race` / `Garage` / `Track & Setup`) with quick-summary chips and responsive layout.
- **HUD:** Position, Lap, Time/Best/Drift timers, live drift pill, Police Pursuit panel, SVG tachometer/speedometer + gear + NOS bar, toolbar (`RESET`, `CAM`, live `FPS`, `GFX`, `SFX`, `PAUSE`), and **cached offscreen canvas minimap** (`minimapCacheCanvas`).
- **Controls:**
  - Keyboard: `A`/`D` or `Left`/`Right` steer, `S`/`Down` brake, `Space` drift, `Shift` toggle nitro, `R` reset, `C` camera, `M` mute, `Esc` pause.
  - Touch: `#touch-left`, `#touch-right`, `#touch-drift`, `#touch-nitro` with `PointerEvent` + `setPointerCapture`, fallback `touch*`/`mouse*` listeners, context-menu suppression, `navigator.vibrate()` haptics, and `clearAllHolds()` on `blur` and `visibilitychange`.
- **Persistence:** `localStorage` key `'apex_velocity_best_' + state.location` wrapped in `try/catch` for per-circuit best lap times.

---

## 3. Samsung Galaxy A17 Mobile Optimization Rules

**Target Device Profile:** Samsung Galaxy A17 (Android Chrome / WebView, ~6.7" 1080×2340 FHD+ display, 90 Hz capable, mid-tier mobile GPU such as Mali-G68 / Mali-G57 class with limited memory bandwidth and aggressive thermal throttling under sustained WebGL load).

**NEVER violate the rules below when adding or editing features.**

### 3.1 Pixel Ratio, Resolution & Adaptive Scaling
- **Cap `devicePixelRatio`:** Never use unclamped `window.devicePixelRatio`. Keep `baseDpr = state.highGraphics ? Math.min(window.devicePixelRatio || 1, 1.25) : 1.0`. On a high-DPR Galaxy A17 screen, uncapped DPR triples fragment shader cost and causes rapid overheating.
- **Preserve Adaptive Resolution Scaling (`adaptiveScale`):** Do not remove or bypass the FPS monitor in `animate()` (drops `adaptiveScale` down to `0.72` if FPS < 28 for 3 checks; recovers slowly when FPS ≥ 54). Floor total pixel ratio at `0.65`.
- **Keep Render Target Ratios Low:**
  - `planarRT`: ≤ `0.30 ×` render width/height.
  - `bloomExtractRT`, `bloomBlurH`, `bloomBlurV`: ≤ `0.34 ×` render width/height.
  - Never allocate full-resolution extra FBOs (e.g., extra bloom mip chains, shadow cascades, or SSR buffers).

### 3.2 WebGL2 Extensions & FBO Safety (Prevent White/Black Screens)
- **Check `HalfFloatType` Renderability:** Always keep the existing capability check before creating `WebGLRenderTarget`s:
  ```js
  const canRenderHalfFloat = !!(renderer.capabilities.isWebGL2 && (
    renderer.extensions.get('EXT_color_buffer_float') ||
    renderer.extensions.get('EXT_color_buffer_half_float')
  ));
  const rtType = canRenderHalfFloat ? THREE.HalfFloatType : THREE.UnsignedByteType;
  ```
  Assuming `HalfFloatType` or `FloatType` works unconditionally causes white-screen/incomplete-FBO failures on mid-range mobile GPUs.
- **Guard `DepthTexture` Usage:** Keep `hasDepthTex` gating around `sceneRT.depthTexture` and the SSAO shader branch (`if (uHasDepth > 0.5)`).
- **Avoid Heavy Fragment Features:** Do not add loops > 5–9 taps per pixel in the fullscreen `compositeMat` shader or increase `fbm()` octave counts (currently 4 octaves in the sky dome). Keep `maxAnisotropy` capped at `<= 8`.

### 3.3 Shadow Maps & Reflection Cadence
- **Keep `renderer.shadowMap.autoUpdate = false`** and update shadows on cadence via `shadowStep` (every 2–3 frames racing, every 12 frames in menu). Never switch back to every-frame shadow updates.
- **Keep Mobile Shadow Resolution at `1024`:** Do not raise `shadowRes` above `1024` when `isMobileGPU` is true, and keep `shadow.radius <= 1.6` on mobile.
- **Keep Wet Reflection Cadence Throttled:** Planar reflections (`reflCamera`) must stay throttled (`reflCadence = 4` or `6` frames), hidden when `roadMesh` isn't wet, and with `shadowMap.enabled = false` during the reflection pass.
- **Low Graphics Mode Parity:** Every new visual effect must either be free or properly disabled when `!state.highGraphics` so players on Galaxy A17 can always fall back to the direct single-pass renderer for locked smooth FPS.

### 3.4 Draw Calls, Memory & Disposal
- **Always Batch Repeating World Props with `THREE.InstancedMesh`:** Never spawn dozens or hundreds of individual `THREE.Mesh` objects for trees, buildings, lamps, chevrons, or rocks.
- **Never Allocate Inside `animate()` / `update*()` / `renderPipeline()`:** Reuse module-level scratch math objects (`_v1`..`_v8`, `_upVec`, `_dummy`, `_frustum`, `_projScreenMatrix`, `_cullSphere`).
- **Reuse `fxPools`:** Keep particles inside the pre-allocated object pools (`smoke: 96`, `sand: 64`, `spark: 64`, `skid: 220`, `trail: 64`) rather than creating/destroying meshes dynamically during gameplay.
- **Dispose GPU Resources on Location/Car Switch:** Always use `disposeObject3D()` when clearing tracks or entities so repeated circuit/car switching does not leak VRAM and trigger Android Chrome tab kills.
- **Keep `rainPoints` Instanced & Capped:** Do not raise `RAIN_COUNT` drastically above `480`.
- **Keep `cullSectors` Active:** Register large distant scenery groups in `cullSectors` with a `userData.cullRadius` so frustum culling skips them in both Low and High graphics modes.
- **Keep Minimap Cached:** Static track geometry in `drawMinimap()` must remain cached on `minimapCacheCanvas`; only redraw dynamic car/police dots each frame.

### 3.5 Main Loop, Power & Lifecycle
- **Always Pause on Hidden Tab:** Keep `if (document.hidden) { lastTimestamp = now; return; }` at the top of `animate()` and clear held controls on `visibilitychange` and `blur`.
- **Clamp Frame Delta:** Keep `rawDt = Math.min(0.05, ...)` and `FIXED_DT = 1 / 60` with `steps < 4` so brief mobile GC pauses or notification drops never cause cars to tunnel through barriers or launch into orbit.
- **Never Render Continuously When Paused:** Keep `_pausedRendered` single-frame pause rendering to save battery and cool the device while paused.
- **Throttle DOM Updates:** Use `hudCache` patterns and avoid forcing layout/reflow inside `requestAnimationFrame`. Avoid heavy CSS `filter` or huge animating `backdrop-filter` regions on gameplay HUD layers.

### 3.6 Touch Controls, Landscape Mode & Display Safety
- **Keep `force-landscape` Portrait Fallback Intact:** `enforceLandscape()` rotates `#game-container` using `100dvh`/`100dvw` on touch devices held in portrait. Any new overlay or HUD element must be placed **inside `#game-container`** and respect `.force-landscape` CSS overrides.
- **Use Pointer Events + Capture for Multi-Touch:** New hold buttons must follow `bindHold()` (`pointerdown` + `setPointerCapture` + `pointerup`/`pointercancel`/`lostpointercapture` + `touch-action: manipulation` + `user-select: none` + `contextmenu` preventDefault) so simultaneous Steer + Drift + Nitro works cleanly on Android Chrome.
- **Keep Child Elements `pointer-events: none`** inside buttons (`.side-btn > *`, etc.) so fast thumb slides never drop clicks.
- **Keep Coarse Pointer & Safe-Area Sizing:** Respect `@media (pointer: coarse)`, `@media (max-width: 640px)`, and `env(safe-area-inset-bottom)` so controls remain comfortably tappable and never sit behind Android gesture bars or display cutouts.
- **Guard Optional Browser APIs:** Wrap `navigator.vibrate()`, `localStorage`, `screen.orientation.lock()`, and `AudioContext` in `try/catch` or feature checks.

---

## 4. Pre-Commit Checklist for Future Changes

Before finishing any edit to `APEX VELOCITY — Photorealistic World Circuit Racer.html`, verify:
1. All 7 tracks, 13 vehicles (9 cars + 4 bikes), 4 finishes, and 5 weather presets still load without console errors.
2. Custom `.GLB`/`.GLTF` upload still falls back gracefully if invalid/missing.
3. No new `new THREE.Vector3()` / `new THREE.Mesh()` allocations were introduced in `animate()`, `updatePlayer()`, `updateAI()`, `updatePolice()`, `updateFX()`, or `renderPipeline()`.
4. `Low` and `High` graphics toggles both render cleanly, and `HalfFloatType`/`DepthTexture` capability guards are intact.
5. `devicePixelRatio` cap (`<= 1.25`), `adaptiveScale`, `shadowMap.autoUpdate = false`, and `isMobileGPU` shadow cap (`1024`) are untouched.
6. Multi-touch controls (simultaneous Left/Right + Drift + Nitro) and portrait `force-landscape` layout still fit inside `#game-container`.
7. Audio still starts on first tap/click, respects mute (`M` / `#btn-mute`), and stops/cleans up properly when paused or hidden.
8. Check JavaScript syntax cleanly (e.g., extract `<script>` and run `node --check` or test in browser).
