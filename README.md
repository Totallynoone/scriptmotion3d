# ScriptMotion 3D

A mobile-friendly, browser-based procedural 3D animation studio. Write a short scene description, generate an ordered action sequence, preview it on a rigged low-poly knight, adjust clip timing, save/load portable JSON projects, and record the viewport.

## Run it

Open the repository's `index.html` through a static host. GitHub Pages and Vercel are suitable deployment targets. The app loads Three.js, OrbitControls, Tailwind CSS, and fonts from public CDNs, so an internet connection is required.

## Current features

- Three.js scene with a procedural low-poly knight, sword, target dummy, and atmospheric environment
- Deterministic text parser for walk, run, left/right turns, jump, jump back, crouch/notice, draw, attack/slash, wave, and idle
- Three built-in scene-script presets (default ambush approaches the target before attacking)
- Direction-aware backward jump action
- Ordered action timeline with individual clip blocks and cue-sheet controls
- 0.20-second pose blending across adjacent clip boundaries (source-implemented; browser verification pending)
- Per-clip Clip Settings panel with mobile-friendly sliders for movement distance, turn angle, jump height, and duration
- Save and load portable `.json` project files (schema v2), including source script, per-clip durations, and custom movement parameters; version-1 projects load with defaults
- Scrubbing, play/pause, restart, and loop playback
- Orbit, follow, cinematic side, and close-up camera modes
- Toggleable scene props
- WebM recording through `canvas.captureStream()` and `MediaRecorder` when supported by the browser

## Important limitations

This is a procedural prototype, not a full AI animation system. The script parser uses deterministic keyword rules; it does not understand arbitrary natural language. Character geometry and movement are procedural rather than imported production-grade motion-capture assets. The editor does not yet support arbitrary keyframe manipulation, transition blending, GLB export, or robust cross-browser video export. CDN dependencies mean the app is not fully offline.

## Next milestones

1. Add transition blending between adjacent action clips.
2. Improve natural-language parsing, parser feedback, and add speed/target parameters.
3. Add editable keyframes and reusable animation assets.
4. Add GLB export and more reliable video export.
5. Add automated tests and a browser-based regression checklist.

## License

No license has been selected yet. Do not assume the code or any future assets are open for unrestricted reuse until a license is added.


### v0.3 parser and transition update
- Live parser diagnostics show recognized actions and ignored/negated phrases.
- Common negation is handled deterministically; standalone left/right, stop/look/pause, and weaponless pull/equip no longer trigger actions.
- Adjacent-clip blending samples both edges of the transition window. Browser verification remains pending.


### v0.4 clip editing update
- Timeline clips can be reordered left/right, duplicated, deleted, and followed by an inserted Idle clip.
- Structural edits recalculate contiguous timing and world-space position/yaw from the start of the sequence.
- The version-1 project JSON schema is unchanged; saved clip order and durations are restored as the authoritative edited timeline.
- Browser and mobile touch verification remain pending.


### v0.5 editable clip parameters
- Select a timeline clip to open Clip Settings below the track.
- Walk/Run/Jump/Jump Back distance, Jump/Jump Back height, and Turn Left/Right angle are editable per clip with sliders; all clips expose duration.
- Project JSON schema v2 persists clip parameters and the loader remains compatible with v1 projects.
- Browser and mobile runtime verification are still required.
