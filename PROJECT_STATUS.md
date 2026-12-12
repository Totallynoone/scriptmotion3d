# ScriptMotion 3D — Project Status

**Last updated:** 2026-12-12  
**Current Version:** v0.7.1 (AI Compiler + GLB Importer)  
**Repository:** https://github.com/Totallynoone/scriptmotion3d  
**Branch:** `main`

## 1. Project Overview

ScriptMotion 3D is a browser-based, mobile-friendly 3D animation editor. Users enter a natural-language script, an AI compiler converts it into an ordered timeline, and a 3D character performs it. The app supports both the built-in procedural knight and imported rigged `.glb`/`.gltf` models.

The app is intentionally maintained as a single-file web application in the root `index.html`.

## 2. Implemented Features

The following are present in the current source. This is source-level confirmation, not a claim of end-to-end browser verification.

- **3D Engine:** Three.js r128, OrbitControls, studio lighting, floor/environment, target dummy, and scene props.
- **Procedural Knight:** Procedural character rig and pose evaluation for the built-in action set.
- **Puter.js AI Compiler:** Uses `puter.ai.chat()` to convert natural-language prompts into validated timeline clip data.
- **Regex Fallback:** If AI compilation fails, `buildTimelineFromScript()` builds a deterministic fallback timeline.
- **Timeline & Playback:** Play/pause, scrubber, looping, clip selection, duplication, deletion, reordering, and per-clip settings.
- **Clip Parameters:** Editable duration and supported movement parameters, including distance, turn angle, and jump height.
- **GLB Import:** Uses Three.js `GLTFLoader` to load external `.glb`/`.gltf` models and `THREE.AnimationMixer` to play embedded animation clips.
- **Animation Matching:** Matches timeline actions against animation names using aliases and exact/partial matching (for example Walk, Run, Jump, Attack, and Idle).
- **Pose Evaluation:** `calculatePoseAtTime()` computes procedural pose data; smoothstep easing is present in the pose evaluation.
- **Project Save/Load:** Portable JSON project save/load. Preserve the existing schema and backward compatibility when changing serialization.
- **WebM Export:** Uses `canvas.captureStream()` and `MediaRecorder` where the browser supports them.

## 3. Critical Architecture Rules

### GLB Scale Multiplier

The GLB size slider (`glbSizeSlider`) and number input (`glbSizeInput`) use a **raw scalar multiplier**, not a target-height normalizer.

- Range: `0.001` to `5.0`
- Step: `0.001`
- Default: `1.0`
- Current implementation: `loadedGLB.scale.setScalar(Number(sizeSlider.value));`

Interpretation:
- `1.0` preserves the asset's original imported scale.
- `0.5` halves the asset's original scale.
- `0.01` applies one percent of the asset's original scale.

**Do not** calculate a scale factor from bounding-box height. **Do not** reintroduce target heights, `glbOriginalHeight`, `glbTargetHeight`, or a bounding-box-derived scale ratio. Bounding-box calculations may still be used for positioning/grounding, but must remain separate from scaling.

The multiplier is applied to the `loadedGLB` wrapper group, not the internal animated `gltf.scene` root.

### AI Parsing

Puter.js is the primary natural-language compiler path. The AI response is extracted and validated before replacing the active timeline. The deterministic regex parser (`buildTimelineFromScript`) remains as a fallback and must not be removed during unrelated work.

Puter.js is loaded from a CDN. AI availability may depend on internet access, the user's Puter session/login state, and browser popup or permission behavior. Preserve fallback and error handling.

## 4. Known Limitations and Pending Work

These items are planned investigations/features, not completed functionality.

### Procedural Bone Override for Imported GLBs
The planned behavior is to use procedural pose data to animate compatible GLB skeleton bones when an imported model has no matching embedded clip for a timeline action.

Implementation direction:
- Inspect the actual skeleton and bone names; do not assume every rig uses Mixamo names such as `mixamorigRightArm`.
- Keep `calculatePoseAtTime()` pure (calculate/return pose data without mutating scene objects) so the result can be consumed by both the procedural knight and a separate GLB bone adapter.
- Preserve `AnimationMixer` playback when a matching embedded clip exists.
- Handle missing or incompatible bones safely.
- Define a clear blending/ownership strategy so procedural overrides do not fight the mixer.

### Manual Animation Mapping
Automatic matching currently relies on action aliases and exact/partial clip-name matching. A manual mapping UI is planned so users can map timeline actions to generic clip names such as `Take 001`. Keep automatic matching as the default.

### Backwards Movement
The `walkBack` action exists. Its procedural leg animation and imported-GLB mapping may need further refinement.

## 5. Verification Status

- Source inspection confirms the integrations and functions listed above are present in `index.html`.
- Static JavaScript syntax checks have been performed on recent code changes.
- Browser/device runtime verification is separate and must not be claimed unless the relevant behavior was actually tested in a browser/device.
- Treat new code as **unverified** until runtime-tested. Report source checks and runtime checks separately.
