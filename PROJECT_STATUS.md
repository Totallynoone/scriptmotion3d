# ScriptMotion 3D — Project Status & AI Handoff

**Last updated:** 2026-12-12  
**Repository:** https://github.com/Totallynoone/scriptmotion3d  
**Default branch:** `main`  
**Current UI milestone:** Prototype v0.5

This file is the working handoff for another AI developer. Read this before changing the application. Treat the repository source as authoritative; do not assume features are complete merely because they are listed here.

## 1. What this project is

ScriptMotion 3D is a browser-based, mobile-friendly procedural animation editor. A user writes a short natural-language scene description, the app converts recognizable action phrases into an ordered timeline, and a procedural 3D character performs those actions in a Three.js viewport.

The intended direction is a lightweight accessible animation tool: script → editable action sequence → preview → save/load → export. It is not currently an AI model that understands arbitrary instructions, and it is not yet a general-purpose 3D animation package.

The earlier external prototype referred to as **“Mid”** was inspiration/reference material only. It is not the product specification and should not be copied blindly. Keep useful ideas, but make engineering decisions based on this repository's goals and actual code quality.

## 2. What is implemented

### Scene and character
- Three.js r128 scene rendered in a browser canvas.
- Procedurally assembled low-poly knight/soldier with articulated torso, head, arms, elbows, hips, knees, hand-attached sword, and scabbard.
- Procedural environment with floor/grid, studio lighting, ruined pillars, and a target dummy.
- Scene props can be toggled.
- Four camera modes: orbit, follow, cinematic side, close-up.

### Script-to-timeline
- Deterministic regular-expression/keyword parser.
- Recognized action types: `idle`, `walk`, `run`, `turnLeft`, `turnRight`, `jump`, `jumpBack`, `crouch`, `draw`, `attack`, and `wave`.
- Three sample scripts/presets; the default ambush now moves into the dummy's range before attacking.
- Direction-aware backward jump action (`jumpBack`) parsed from phrases such as “jump back” and “jump backwards”.
- Timeline segments store action type, label, color, start/end time, duration, start/end position, start/end yaw, and sword state.
- Character root movement and joint rotations are evaluated procedurally from the current timeline time.
- Each clip has an editable duration (0.2–30 seconds); changing it recalculates following clip timestamps.
- Timeline blocks and cue-sheet controls can seek to a clip.

### Playback and output
- Play/pause, restart, loop toggle, and timeline scrubbing.
- WebM capture using `canvas.captureStream()` and `MediaRecorder`, when supported by the browser.
- **New in v0.2:** Save Project downloads a versioned JSON file containing the script and per-clip durations. Load Project validates the format, version, clip types, durations, and that the saved clip sequence matches the parsed script before applying it.

## 3. Current architecture

The app is currently a single-page, single-file implementation in `index.html`.

Main code regions:
1. HTML/CSS layout and CDN imports.
2. `SCRIPT_PRESETS` and `ACTION_META`: supported sample scripts and action metadata.
3. `state`: timeline, playback, camera, props, and recording state.
4. Three.js scene, lighting, floor, and environment.
5. `buildKnightCharacter()`: procedural character hierarchy.
6. `parseScriptToActions()` and `buildTimelineFromScript()`: phrase parsing and timeline construction.
7. `evaluatePoseAtTime()`: root transforms, procedural joint poses, sword visibility, and dummy hit flash.
8. `updateCameraRig()`: camera modes.
9. Timeline UI, clip duration editor, scrubber, and cue sheet.
10. Project JSON save/load.
11. Playback, presets, camera/prop controls, WebM recording, resize, and animation loop.

External runtime dependencies are loaded from CDNs: Three.js r128, OrbitControls, Tailwind CDN, and Google Fonts. An internet connection is currently required.

## 4. Known limitations and likely bugs to investigate

These are source-level observations, not all confirmed runtime failures. Test them in a real browser before marking them fixed.

### Script understanding
- The parser is deterministic keyword/rule matching, not an LLM or semantic parser. It reports recognized and ignored clauses in the UI and handles common negators immediately before an action keyword.
- It splits on punctuation and conjunctions; each clause currently yields at most one action. Compound instructions inside one unsplit clause may lose intent.
- Turns require “turn left/right”; standalone direction words do not trigger turns. Idle requires idle/wait/stand; standalone stop/look/pause do not trigger it. Pull/equip require a weapon noun.
- Negation detection uses a short preceding-word window for not, no, never, don't, doesn't, didn't, won't, without, avoid, and skip. This remains a deterministic heuristic, not full language understanding.
- Script modifiers are not parsed into parameters automatically; movement distance, turn angle, and jump height can now be edited manually per timeline clip in the Clip Settings panel.
- “Notice” and “crouch” share one action; “draw” and “attack” use simple sword-state rules.

### Animation and timeline
- Adjacent clips use a centered 0.20-second blend (shortened for short clips), sampling poses at the actual start/end edges of the blend window. Pose calculation remains separate from scene application so transition samples do not repeat dummy, sword, or HUD side effects. Source-level only; browser verification pending.
- Editing duration changes the time available for the same procedural movement and fixed root displacement; it changes perceived speed, not the distance travelled.
- Movement distance, turn angle, and jump height are editable per clip through sliders; values are stored in each segment's `param` object. Speed and target selection remain unsupported.
- Sword visibility changes discretely during the draw action; there is no detailed draw/sheath animation or collision.
- The dummy reaction is a proximity/time-window visual effect, not actual hit detection, weapon contact, or combat simulation.
- Timeline clips can be moved left/right, duplicated, deleted (the final remaining clip is protected), and a new Idle clip can be inserted. Each structural edit rebuilds contiguous timing and recomputes root positions, yaw, and sword-state progression from the start of the sequence.

### Save/load
- Project JSON schema version 2 stores each clip's `param` object. The loader accepts version 1 (assigning current action defaults) and version 2 (validating and restoring custom parameters).
- The format stores the source script and clip durations, not a full scene snapshot. Camera choice, prop visibility, character customization, and other future settings are not persisted.
- Compatibility/migration for future project format versions has not been implemented.
- Verify import failure leaves the visible scene and editor state unchanged in all edge cases.

### Recording and browser support
- WebM depends on browser support for canvas capture and MediaRecorder/MIME types. Support and download behaviour vary, especially on mobile browsers.
- The current recorder is real-time and can be affected by background-tab throttling or device performance.
- Stream tracks are now stopped after a normal recording completes; recorder error handling and cleanup on exceptional exits still deserve review.
- Export currently records the viewport canvas, not a full editor UI capture.
- CDN failures or offline use will prevent startup; there is no bundled/offline build.
- Mobile layout, touch orbit controls, file picker, JSON download, and WebM download need testing on actual Android Chrome/Samsung Internet.

### Engineering quality
- The app has no automated test suite, linting, build pipeline, or module separation.
- Most logic is global and lives in one large HTML file, which makes regressions easy.
- No license has been selected. Do not add third-party models, textures, or animation assets without checking their licenses and recording attribution.

## 5. What remains — recommended order

### P0 — Verify and stabilize
1. Run the app in desktop Chromium and Android Chrome/Samsung Internet.
2. Check console errors, WebGL initialization, resize/orientation changes, all camera modes, and playback controls.
3. Test every preset and each supported action individually, including forward and backward jumps and the default ambush dummy reaction.
4. Test JSON round-trip: save → reload page → load → compare script, clip order, durations, and playback.
5. Test malformed JSON, wrong version, invalid action, out-of-range duration, and mismatched script/clip sequence.
6. Test WebM export where supported; confirm recorder stops, downloads, and releases media tracks.

### P1 — Improve the core animation experience
1. Browser-verify updated blend-window edge sampling at every action boundary, including short clips, turns, jump transitions, and draw/attack sword state.
2. Expand parser diagnostics and refine deterministic parser rules/negation based on real scripts.
4. Add action parameters: distance, speed, turn angle, jump height, and optional target.
5. Add drag-and-drop clip reordering, split/trim handles, and richer per-clip editing.

### P2 — Make it a useful editor
1. Add keyframe editing or a compact curve/timeline representation.
2. Persist more project settings and add format migrations.
3. Separate JavaScript into modules and add tests for parser, timeline construction, pose evaluation, and project validation.
4. Add undo/redo and autosave.
5. Add more characters and properly licensed animation assets.

### P3 — Export and distribution
1. Add GLB export only after confirming animation data can be represented correctly.
2. Improve deterministic/offline recording or provide a clear export capability matrix.
3. Bundle dependencies for offline use and production deployment.
4. Add deployment workflow (GitHub Pages or another static host) and test the hosted build.

## 6. Rules for future AI contributors

- Read this file and the current `index.html` before editing.
- Do not overwrite the app with a generated template or replace the architecture without a concrete reason.
- Do not claim browser/runtime verification unless you actually ran the app.
- Keep the app usable on narrow mobile screens; test touch interactions and file controls.
- Keep project import defensive: validate version, size, types, ranges, and consistency before mutating current state.
- Avoid `innerHTML` with user-controlled text. Prefer `textContent` or DOM construction.
- Do not introduce paid APIs or require an API key for core functionality.
- Keep external asset licenses and attribution explicit.
- Update this file and README when features or limitations materially change.
- Add tests for pure logic before making broad parser/timeline changes.

## 7. Verification record for this update

- GitHub source was fetched before modification.
- v0.2 project save/load controls and JSON handling were added to `index.html`.
- Added a distinct backward-jump action and stopped MediaStream tracks after normal recording completion.
- Static source checks confirmed the new handlers exist, braces are balanced, and the inline script closes.
- The application has **not** been executed in a browser as part of this update. Therefore rendering, actual file downloads, project round-trip, and mobile behaviour remain unverified.


## 8. Changes log — 2026-12-12

### P1: Adjacent-clip pose blending (source change committed)

- Refactored the former `evaluatePoseAtTime()` calculation into `calculatePoseAtTime()`, which returns a pose snapshot and does not write to Three.js objects, the dummy material, the sword visibility, or the HUD.
- Added a centered 0.20-second blend window around each adjacent clip boundary. The effective window is reduced when either neighboring clip is short (45% of each clip duration maximum).
- Samples the outgoing clip at its end and incoming clip at its start, then smoothstep-interpolates between those snapshots across the boundary.
- Blends root X/Z position, root yaw, pelvis height, and every articulated joint rotation (torso, head, shoulders, elbows, hips, knees).
- The normal within-clip root translation is linear in normalized progress; within-clip root yaw retains smoothstep easing.
- The final pose is applied once. Sword visibility, dummy hit reaction/emissive state, and HUD labels/readouts are taken from the actual current-time sample and applied once per evaluator call. Transition-only samples have no side effects.
- No recursive calls to `evaluatePoseAtTime()`; transition sampling calls only the side-effect-free `calculatePoseAtTime()`.

### Not changed

- Parser rules and supported action vocabulary.
- Timeline construction, clip duration editing, JSON project format, save/load controls.
- Camera modes, scene construction, character rig, presets, recording workflow, and dependencies.
- Single-file architecture, Three.js r128, and CDN dependency set.

### Verification status

- Source-level checks passed for the pose snapshot sampler, absence of scene writes in that sampler, absence of recursive evaluator calls, 0.20-second blend window, incoming/outgoing sampling, joint/root interpolation, one-time side-effect application, linear root translation, smoothstep yaw, and balanced braces.
- **No browser runtime test has been performed.** Visual smoothness, actual playback at boundaries, and interaction with the existing draw/attack/dummy behaviours remain unverified.
- Next AI should test boundary cases in a browser before claiming this feature works, and inspect the blend behaviour when the timeline has very short clips or multiple adjacent transitions.


## 9. Changes log — 2026-12-12 (P1 parser + transition correction)

### Changed
- Corrected transition sampling: outgoing pose is sampled at the beginning of the blend window and incoming pose at the end. The blend interpolates between those actual edge poses across the centered window; it no longer samples at boundary ± one microsecond.
- Added deterministic parser rules and analysis output containing recognized actions and ignored clauses.
- Added preceding-window negation handling for not, no, never, don't, doesn't, didn't, won't, without, avoid, and skip.
- Tightened turn parsing to require “turn left/right”; tightened idle parsing to idle/wait/stand; pull/equip require a weapon noun.
- Added a compact live Parser output strip below the textarea. Recognized actions appear as action-colored pills; ignored/negated phrases appear muted; no-match input shows a warning and the timeline uses the idle fallback.
- Preset source strings are retained; UI version label updated to v0.3.

### Untouched
- Character rig, camera, props, save/load schema and handlers, WebM recording workflow, Three.js r128, CDN dependencies, and single-file architecture.

### Source-level verification only
- Static checks cover transition edge sampling, parser rules/negators, diagnostics wiring, preset preservation, and protected sections being present.
- No browser execution or visual playback test was performed. User-reported ambush, JumpBack, and patrol results remain prior QA observations and are not re-certified here.
- Required live checks: all six supplied parser strings, ambush/patrol/combo presets, walk→attack scrubbing at the boundary, and short-clip/turn/jump/draw→attack transitions.


## 10. Changes log — 2026-12-12 (P1 clip operations)

### Changed
- Added per-clip left/right reorder, duplicate, and delete controls directly on taller timeline blocks. The final remaining clip cannot be deleted, preventing an empty animation state.
- Added an Insert Idle Clip control; insertion occurs immediately after the selected clip (or at the end if none is selected).
- Timeline blocks are horizontally scrollable with a 154px minimum width and 80px track height for mobile tap targets. Hover/focus/selection states highlight the active clip.
- Added `recalculateTimeline()` as the single source of truth for clip metadata, contiguous start/end times, root start/end positions, yaw, and sword state. It recalculates the complete sequence from the initial world transform after every structural edit and duration change.
- Re-rendering updates the visual track, cue pills, scrubber maximum, duration labels, and selected clip state.
- Preserved project JSON format version 1 (`script` plus `clips: [{type,duration}]`). Loading now treats the saved clips array as authoritative, so edited order, duplicates, deletions, and inserted Idle clips survive a save/load round-trip without changing the source script.
- UI version label updated to v0.4.

### Untouched
- Character rig, camera, props, pose blending/evaluation, parser rules, recording workflow, Three.js r128, CDN dependencies, and single-file architecture.

### Source-level verification only
- Static checks cover structural-edit handlers, full timeline recalculation, project schema preservation, imported clip order, protected source sections, and JavaScript syntax parsing.
- No browser execution or touch-device testing was performed. Actual control hit targets, horizontal scrolling, visual highlighting, playback after reordering, and JSON download/import behaviour remain unverified.


## 11. Changes log — 2026-12-12 (v0.4.1 QA bugfix)

### Changed
- Confirmed that the v0.4 source already contained the Save Project and Load Project HTML elements, the hidden JSON file input, and their click/change listeners. The controls had been placed in a separate row below the preset controls, rather than alongside the main Generate Scene action. Moved the actual buttons and file input into the Generate Scene action row so they are visible beside it; retained the existing version-1 JSON download/import handlers.
- Made the timeline rebuild origin explicit and immutable for each rebuild: X=0, Z=-1.2, yaw=0, with sword state reset. Every clip's start/end transform is then recomputed in sequence from that origin.
- Added a simple segment-versus-circle movement guard for forward Walk/Run/Jump clips. Their path stops just before the target dummy's 0.9-unit collision radius, preventing repeated forward clips from passing through it.
- Replaced proximity-only dummy hit feedback with a combined reach-and-facing test. An attack now requires distance <2.3 units and a forward-vector dot product >0.5 (roughly within a 60-degree forward cone), as well as the existing attack animation window.
- Added timeline block CSS for centered clip labels, clean borders, hover/pressed feedback, and a stronger selected-clip border.
- Updated the visible prototype version to v0.4.1.

### Untouched
- Character rig and geometry.
- Parser and parser diagnostics.
- Pose blending and the pose sampling architecture.
- WebM recording workflow.
- Three.js r128, external dependencies, and the single-file index.html architecture.
- Project JSON format/version and its validation rules.

### Verification
- Fetched the current main branch source before editing.
- Confirmed exactly one saveProjectBtn, one loadProjectBtn, and one loadProjectInput element in the replacement HTML.
- Confirmed explicit event listeners for Save Project click, Load Project click, and JSON file-input change.
- Parsed the complete inline JavaScript successfully with the JavaScript parser (new Function syntax check).
- Confirmed the attack hit test includes both the <2.3 distance threshold and the forward-facing dot-product threshold.
- Confirmed forward locomotion recalculation includes a swept segment/circle check against the dummy before accepting each clip's end position.
- Confirmed timeline CSS includes centered headings, hover/active states, and a distinct selected state.
- No browser execution or live 3D playback test was performed. Actual browser downloads, file picker behaviour, spatial movement after repeated clips, dummy hit visuals, and mobile layout still require runtime QA. The facing vector assumes the same +Z-forward/yaw convention used by the timeline movement calculations.


## 12. Changes log — 2026-12-12 (P1 editable movement parameters, v0.5)

### Changed
- Added a mobile-friendly Clip Settings panel directly below the timeline. Selecting a timeline block or cue opens the selected action's settings.
- Added per-clip `param` objects. Defaults are Walk distance 1.45, Run distance 2.4, Jump/Jump Back distance 0.85 and height 1.15, and Turn Left/Right angle 90 degrees. These defaults preserve the current source behaviour.
- Added range sliders: Walk/Run/Jump/Jump Back distance 0.5–5.0 units; Jump/Jump Back height 0.5–2.5 units; Turn Left/Right angle 45–180 degrees. Every action also exposes a duration slider (0.2–30 seconds); non-movement actions show duration only.
- Slider input updates the selected clip and calls `recalculateTimeline()` immediately, then evaluates the current pose. Later clip positions and yaw therefore cascade from the edited value. Timeline UI refreshes when slider interaction completes.
- Duplicate now copies the selected clip's custom `param` object rather than reverting to defaults.
- Bumped project JSON to version 2 and save files now include `param` per clip. Loader accepts version 1 and assigns current defaults; version 2 restores custom parameters after validating the supported fields and ranges.
- Updated visible prototype version to v0.5.

### Untouched
- Character rig, camera, props, parser rules, pose blending implementation, WebM recording, Three.js r128, dependencies, and single-file architecture.
- Existing collision guard and facing-aware dummy hit check.

### Source-level verification only
- JavaScript syntax parsing passed after the edit.
- Source checks cover panel DOM, parameter defaults/ranges, slider listeners, immediate timeline recalculation, custom values used by movement/yaw/jump-height calculations, duplicate parameter copying, version-2 saving, and version-1/version-2 loading paths.
- **No browser/runtime test was performed.** Slider touch behaviour, visual panel layout, playback response to live edits, and actual v1/v2 JSON round-trips remain unverified.
