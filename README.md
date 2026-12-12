# ScriptMotion 3D

A mobile-friendly, browser-based 3D animation editor. Describe an animation in natural language, compile it into an ordered timeline with an LLM, preview it on the built-in character or an imported animated GLB, adjust clip parameters, save/load projects, and record the viewport.

## Run it

Serve or open `index.html` from a static host such as GitHub Pages or Vercel. The app loads Three.js r128, GLTFLoader, OrbitControls, Tailwind CSS, fonts, and Puter.js from public CDNs. An internet connection is required for these dependencies and the Puter.js AI compiler.

## Current architecture

- The application is intentionally a **single-file app**: `index.html` contains the UI, styles, and application JavaScript.
- Rendering and animation use **Three.js r128**.
- Imported `.glb`/`.gltf` models are loaded with Three.js GLTFLoader.
- Natural-language scripts are compiled through **Puter.js AI** into validated timeline clip data. The AI output is checked before it replaces the current timeline.
- Project save/load uses portable JSON. Keep the project schema backward-compatible when changing serialization.

## Current features

- Procedural low-poly knight scene, sword, target dummy, and environment.
- Natural-language animation compilation through Puter.js AI.
- Ordered action timeline with playback, scrubbing, restart, and looping.
- Built-in animation actions and imported GLB animation-clip matching.
- Import animated `.glb` and `.gltf` character models.
- Per-clip settings for supported movement distance, turn angle, jump height, and duration.
- Direct imported-model **Scale Multiplier** slider and number input.
- Save/load portable JSON projects.
- Orbit and cinematic camera modes, scene controls, and viewport recording where supported.

## Imported GLB scale behavior — important

The imported model scale control is a **raw multiplier**, not a target-height or human-height normalizer.

- Slider and number input range: `0.001` to `5`, step `0.001`, default `1`.
- The current implementation applies the selected value directly to the imported-model wrapper with `loadedGLB.scale.setScalar(Number(sizeSlider.value))`.
- `1.0` preserves the model's original imported scale; `0.5` halves it; `0.01` scales it to one percent.
- Do not reintroduce `glbOriginalHeight`, `glbTargetHeight`, height-normalization ratios, or bounding-box-derived scale calculations. Different GLB assets have different authoring units and proportions, so height normalization caused unstable results.
- Bounding-box calculations used only for positioning/grounding are separate from scale and should not be repurposed as a scale factor without explicit design approval.

## Development and agent instructions

Before changing code, read [`AGENTS.md`](AGENTS.md). It contains the required workflow, architecture constraints, known scale behavior, and verification expectations.

## Verification status

Static JavaScript syntax validation has been used for recent changes. **Do not claim browser/runtime verification unless the app has actually been launched and tested in a browser.** Keep source-level checks and runtime checks clearly distinguished.

## Known limitations

- Puter.js AI compilation requires network access and a working Puter.js session.
- CDN dependencies mean the app is not fully offline.
- Browser support for viewport recording depends on `canvas.captureStream()` and `MediaRecorder`.
- Imported GLB assets may use different units, origins, rigs, and animation naming conventions; direct scale does not automatically retarget or normalize them.
- This is an evolving prototype; verify changes on desktop and mobile browsers before calling them complete.

## License

No license has been selected yet. Do not assume the code or future assets are open for unrestricted reuse.
