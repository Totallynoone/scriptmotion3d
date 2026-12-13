# ScriptMotion 3D — Project Status

**Last updated:** 2026-12-13  
**Current Version:** v0.8.3 (Side Shadow and Throttled Ground Rebuild)  
**Repository:** https://github.com/Totallynoone/scriptmotion3d  
**Branch:** `main`

## 1. Project Overview

ScriptMotion 3D is a browser-based, mobile-friendly 3D animation editor. Users enter a natural-language script, an AI compiler converts it into an ordered timeline, and a 3D character performs it. The app supports both the built-in procedural knight and imported rigged `.glb`/`.gltf` models.

The app is intentionally maintained as a single-file web application in the root `index.html`.

## 2. Implemented Features

The following are present in the current source. This is source-level confirmation plus the browser checks listed in section 5, not a claim of end-to-end verification on every device.

- **3D Engine:** Three.js r128, OrbitControls, studio lighting, floor/environment, target dummy, and scene props.
- **Procedural Knight:** Procedural character rig and pose evaluation for the built-in action set.
- **Puter.js AI Compiler:** Uses `puter.ai.chat()` to convert natural-language prompts into validated timeline clip data.
- **AI Timeout and Rate Guard:** Each Puter call races a 45 s timeout. A timeout, or any other failure, falls back to the offline parser with a toast that says so. A 1.2 s guard plus the disabled button stops a rapid double-click from sending two requests.
- **Regex Fallback:** If AI compilation fails, `buildTimelineFromScript()` builds a deterministic fallback timeline.
- **Repeated Actions:** `analyzeScript()` reads count words after an action and emits one clip per repeat, capped at 8 clips. Supported forms: `once`, `twice`, `thrice`, `two times` … `ten times`, `2x`, `3x`, `again`, `repeat`, `once more`, `one more time`, `a hundred times`. Modifiers, negations and backward variants keep working per repeat.
- **Timeline & Playback:** Play/pause, scrubber, looping, clip selection, duplication, deletion, reordering, and per-clip settings.
- **Clip Parameters:** Editable duration and supported movement parameters, including distance, turn angle, and jump height.
- **Undo / Redo:** Bounded history (50 entries) of clip arrays. Covers add, delete, duplicate, reorder, duration and parameter changes, file load, and timeline rebuilds from a script or the AI. Buttons sit next to the transport controls; Ctrl/Cmd+Z undoes and Ctrl/Cmd+Shift+Z redoes. Restore runs through `recalculateTimeline()` → `renderTimelineUI()` → `evaluatePoseAtTime()`.
- **Autosave:** The project is written to `localStorage` under the versioned key `scriptmotion3d:autosave:v1` about one second after a change, using the same schema as the JSON file save. On load the stored project is validated and restored with a “Restored your last session.” toast. Corrupt or unsupported data is dropped silently and the app starts with an empty script box. The Save/Load Project buttons remain the primary path.
- **GLB Import:** Uses Three.js `GLTFLoader` to load external `.glb`/`.gltf` models and `THREE.AnimationMixer` to play embedded animation clips.
- **Animation Matching:** Matches timeline actions against animation names using aliases and exact/partial matching (for example Walk, Run, Jump, Attack, and Idle).
- **Pose Evaluation:** `calculatePoseAtTime()` computes procedural pose data; smoothstep easing is present in the pose evaluation.
- **Project Save/Load:** Portable JSON project save/load. Preserve the existing schema and backward compatibility when changing serialization.
- **Export Dialog:** The header button opens one dialog with resolution, frame rate, bitrate, timeline length, an estimated file size and a progress bar. Recording starts only from “Start export” in the dialog; Escape or a backdrop click closes it. The file downloads when the recording ends, and the dialog reports the result.
- **Video Export:** Uses `canvas.captureStream()` and `MediaRecorder`. The mime list tries WebM (VP9, VP8) first and then MP4 for browsers that cannot record WebM, such as Safari. The blob type comes from `recorder.mimeType` (fallback: the selected mime, then `video/webm`) and the file extension follows the real container (`.mp4` or `.webm`). Button, banner and toast text say “video” instead of naming a format in advance.
- **WebGL Failure Handling:** Renderer creation is guarded. Missing WebGL, or a `webglcontextlost` event, shows a plain message in the viewport area instead of a black box; `webglcontextrestored` clears it and redraws. No exception is thrown.
- **Camera Framing:** A “⌖ Frame” action in the camera preset bar (and the F key) fits the visible character into the view by moving only the camera. It uses the character's world bounding sphere, the camera field of view and both screen axes, keeps the current view direction, switches to free orbit, raises `controls.maxDistance` for big assets, extends `camera.far` and thins the fog for wide shots. It never touches `loadedGLB.scale` or `glbSizeSlider`. Importing a GLB frames the new model once.
- **Scaled Ground Coverage:** `updateGroundCoverage()` sizes the floor, the grid and the key light shadow to the visible character and the current camera view. The floor plane and grid are centered on the character, the grid rebuilds with readable cells, the shadow camera frustum and map (up to 2048) fit the whole character, and the far plane plus fog fade the floor edge. It runs after a GLB import, on every raw scale change, on Frame, and after an orbit move. It never changes `loadedGLB.scale`.
- **Character Bar:** `#modelBar` sits at the top of the editor panel, full width, and stays visible (sticky on phones). It holds Load GLB, the file status and the scale slider plus exact multiplier, so the scale stays in view while clip settings are edited. Animation Mapping (clip-to-action selects, bone axis fix, Debug Bones) is the Mapping tab / right column.
- **Desktop Layout:** The viewport is on top. The editor panel below splits into two independent scroll areas: timeline and script on the left, Clip Settings and Animation Mapping on the right. The character bar spans both, above them.
- **Mobile Layout:** Below 640 px the bottom panel becomes tabs (Timeline, Clip, Mapping, Script) so the viewport, script box, timeline and clip settings do not compete for height. Timeline blocks wrap into equal cells instead of scrolling sideways. Every button and select is at least 44 px tall. Pinch-zoom is enabled.
- **Keyboard:** Space toggles play/pause, ArrowLeft/ArrowRight step the timeline by 0.2 s, Delete removes the selected clip, Ctrl/Cmd+Z and Ctrl/Cmd+Shift+Z undo and redo. None of these fire while a text field, a number field, a select or the script box has focus.
- **Empty State:** An empty script box shows a full example prompt as the placeholder and three tappable example chips that build a scene at once.
- **Toasts:** Messages stack up to three and expire on their own instead of overlapping.
- **Viewport Height:** `body` uses `100dvh` with a `100vh` fallback, so the newest Chrome toolbars do not cut off the bottom panel. A `ResizeObserver` and a CSS 100% canvas size keep the drawing buffer matched to the container after layout changes.
- **Page Metadata:** Inline SVG favicon, `description`, `theme-color`, Open Graph title and description, and a quiet footer that shows v0.8.2.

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

Puter.js is the primary natural-language compiler path. The AI response is extracted and validated before replacing the active timeline. The deterministic regex parser (`buildTimelineFromScript`) remains as a fallback and must not be removed during unrelated work. The 45 s timeout and the rate guard wrap the AI call; they must not change the validation or tool-calling behaviour.

Puter.js is loaded from a CDN. AI availability may depend on internet access, the user's Puter session/login state, and browser popup or permission behavior. Preserve fallback and error handling.

### Undo, Autosave and Project Data

- History entries are plain clip arrays (`type`, `duration`, `param`). Do not store Three.js objects in history.
- Autosave uses `makeProjectData()`, so it keeps the same `format`/`version`/`script`/`clips` schema as the JSON file. Any schema change must stay readable by `normalizeProjectClips()` and must reject unknown versions safely.
- Restoring a session must never block startup. Failures are silent.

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

### Export Format Coverage
The MP4 branch of the exporter has not been run on Safari. The WebM path was recorded successfully in headless Chrome.

### AI Timeout Coverage
The timeout and the double-click guard were checked with stubbed `puter.ai.chat()` responses, not against the live service.

### Clip Count Limits
Repeats are capped at 8 clips per clause and the timeline at 200 clips. A clause such as “a hundred times” therefore builds 8 clips, not 100.

## 5. Verification Status

### Verified in a browser (headless Chrome) on 2026-12-13, v0.8.1 / v0.8.2
- Ground coverage, v0.8.2: a real `RobotExpressive.glb` at scale 5.0 (about 44 world units tall) was framed at 1280 × 800. The floor reached every screen edge with no corner cut, the grid covered the whole visible ground and faded at the far edge, and the 2048 shadow map cast a visible shadow on the floor (2009 canvas pixels darkened when `castShadow` was toggled back on). Shrinking back to 1.0 rebuilt a smaller floor and grid. The same checks passed at 1024 × 768 and at 390 × 844 with no horizontal scroll.
- Camera framing, v0.8.1: a GLB at scale 5.0 that overflowed the view was fully visible after pressing “⌖ Frame”, with the scale value still 5.000x. The F key framed the procedural knight. Framing from Follow Cam returned the bar to Orbit Free.
- The phone camera bar fits on one 54 px row at 360 px wide with the four presets and Frame, and the page still has no horizontal scroll.
- A real rigged GLB (`RobotExpressive.glb`, 464 KB, 14 embedded clips) imported through the file input. Status showed the file name, the scale control appeared, and the mapping selects listed the real clip names with Idle auto-matched.
- Slider and number input stayed in sync at 0.35, 1.1, 2.5 and 0.35 again, and the model visibly changed size in the viewport.
- The character bar and Clip Settings were both fully visible without scrolling at 1024 × 768 and 1280 × 800.
- Export dialog: 7.2 s timeline at 1280 × 720 and 30 FPS produced a 1,352,719-byte WebM download; progress reached 100% and the dialog reported the result.
- At 360 × 640, 360 × 740, 390 × 844, 768 × 700 and 1024 × 768 the footer ended at the window bottom with no page or horizontal scroll.
- The canvas resized with the window (1280 and 900 px checked) instead of keeping its load width.

### Verified in a browser (headless Chrome, 1280 px and 360 px wide) on 2026-12-13, v0.7.1
- Page loads with a WebGL canvas; the example chips build a timeline.
- Play/pause, scrubber steps, Space, ArrowLeft/ArrowRight, Delete, Ctrl/Cmd+Z and Ctrl/Cmd+Shift+Z behave as described, and the shortcuts stay inactive while typing in the script box.
- Select, duplicate, move left/right and delete update the timeline; undo and redo restore the earlier clip lists.
- Autosave writes after about one second; a reload restores the clips, the script and shows “Restored your last session.”
- Corrupt JSON and version 99 data in `localStorage` are ignored and the app starts cleanly.
- A simulated WebGL context loss shows the viewport message; context restore hides it.
- A stubbed AI double-click sent one request; a stubbed timeout fell back to the offline parser with the matching toast.
- Recording produced a 47 KB `video/webm;codecs=vp9` blob and a `.webm` download name.
- No visible button or select was below 44 px tall, and the page had no horizontal scroll at 360 px.

### Offline parser results
- “The knight walks forward slowly, turns left 90 degrees, jumps up high, then swings his sword twice, walks backward, and finally stands still.” → walk, turnLeft, jump, attack, attack, walkBack, idle.
- “Attack three times, then jump twice and wave.” → attack ×3, jump ×2, wave.
- “Walk to the pillar, stop, and look around. Not jump.” → walk only.
- “Attack a hundred times.” → 8 attack clips (cap).

### Not verified
- A real Puter.js request, its real 45 s timeout, and the AI correction step.
- Safari or iOS recording (the MP4 branch).
- Real phones and touch input.
- GLB import with rigs other than the tested robot, and the procedural bone override path.

Report source checks and runtime checks separately. A successful commit is not proof that the app works on a user's device.
