# AI Agent Instructions — ScriptMotion 3D

**Read `PROJECT_STATUS.md` before making changes.** It describes the current project state, implemented systems, known limitations, and planned work. Then inspect the actual latest source; documentation is context, not a substitute for reading code.

## 1. General Rules

- **Single-file architecture:** The application lives in the root `index.html`. Do not split it into modules unless explicitly requested.
- **No new dependencies:** Do not add npm packages or introduce a build system. Use existing CDN dependencies; add another CDN dependency only when the user explicitly approves or the task cannot reasonably be completed otherwise.
- **Fetch latest source first:** Before every code change, fetch the latest `index.html` from `main`. Never patch from an old chat copy or stale commit.
- **Inspect before editing:** Trace the relevant functions, state, event listeners, and rendering/playback call sites. Do not assume a feature is missing because a previous summary says so.
- **Minimal changes:** Fix the requested issue without unrelated refactors, redesigns, or cleanup.
- **Preserve compatibility:** Keep existing UI IDs, project save/load compatibility, and working features unless the user explicitly asks to change them.
- **Browser testing:** If you cannot run the app in a real browser/device, label the code and result **unverified** and ask the user to test. Never claim runtime success based only on source inspection or syntax checks.
- **After editing:** Run a JavaScript syntax check on the inline script, inspect the final diff or re-fetch the file, and verify the requested changes and relevant event wiring.
- **Commit discipline:** Use the latest fetched file SHA for GitHub updates. Do not commit speculative or unrelated changes.

## 2. The GLB Scale Rule

The imported GLB scale control is a **direct raw scalar multiplier**.

- Slider ID: `glbSizeSlider`
- Number input ID: `glbSizeInput`
- Range: `0.001` to `5.0`, step `0.001`, default `1.0`
- Current scale operation: `loadedGLB.scale.setScalar(Number(sizeSlider.value));`
- The multiplier is applied to the `loadedGLB` wrapper group, not the internal `gltf.scene` root. This keeps wrapper scale separate from animation tracks.

**Never** reintroduce:
- `glbOriginalHeight` or `glbTargetHeight`
- `glbTargetHeight / glbOriginalHeight`
- Bounding-box-derived scale ratios or guessed standard character heights.

Bounding-box calculations may be used for model positioning/grounding only. Keep positioning separate from scaling. Different GLB assets may have different authoring units and root-motion behavior; the user controls the raw multiplier manually.

## 3. The Puter.js AI Rule

- Puter.js is the primary natural-language compiler path and uses `puter.ai.chat()`.
- Keep the strict output extraction/validation path intact. Validate AI output before replacing the active timeline.
- Do not remove the fallback regex parser (`buildTimelineFromScript`) if AI compilation fails.
- Preserve error handling and user feedback for network, session, popup, and malformed-output failures.
- Do not claim arbitrary natural-language understanding; verify the actual prompt/compiler behavior.

## 4. Procedural Bone Override — Planned Work

The planned feature is to use procedural pose data to animate imported GLB skeletons when a matching embedded animation clip is unavailable.

- Inspect the current `calculatePoseAtTime()` implementation and its returned data shape before designing the adapter.
- Keep `calculatePoseAtTime()` pure: it should calculate and return pose data, not mutate Three.js objects.
- Apply the returned pose through a separate GLB skeleton/bone adapter.
- Never assume every imported skeleton uses Mixamo names such as `mixamorigRightArm`. Discover and map bones safely; handle missing bones without crashing.
- Preserve normal `AnimationMixer` playback when an embedded clip is available.
- Avoid fighting the mixer by applying procedural overrides without a clearly defined animation blending/ownership strategy.
- Do not mark this feature complete until it has been tested on multiple representative GLB rigs.

## 5. Animation Mapping — Planned Work

Current automatic matching uses action aliases and exact/partial clip-name matching. A manual mapping UI is planned for generic animation names such as `Take 001`.

- Keep automatic matching as the default.
- Allow users to map timeline actions to imported clip names.
- Handle model replacement and missing clip names without stale mappings or runtime errors.
- Do not assume a clip's purpose from its name alone.

## 6. Regression Precautions

- Keep the UI usable on narrow/mobile screens.
- Preserve existing DOM IDs and event listeners.
- Avoid duplicate IDs.
- When changing scale controls, verify slider/number-input synchronization and direct wrapper scaling.
- Do not alter camera, movement, timeline, animation timing, project persistence, AI compilation, or fallback parsing as collateral changes.
- If documentation conflicts with the current source, inspect the source and explain the discrepancy before making a potentially destructive change.

## 7. Verification and Reporting

Use precise labels:
- **Source inspection passed:** relevant implementation and call sites were reviewed.
- **Static syntax check passed:** the inline JavaScript parses.
- **Browser/runtime tested:** only when the app was actually run and the relevant behavior exercised in a browser/device.
- **Unverified:** code was changed but runtime behavior could not be tested.

A successful GitHub commit is not proof that the app works. Report the exact files changed, commit, checks performed, and remaining tests honestly.
