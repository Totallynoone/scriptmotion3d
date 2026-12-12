# Agent Instructions — ScriptMotion 3D

These instructions apply to every AI coding agent working in this repository.

## Repository contract

- Repository: `Totallynoone/scriptmotion3d`
- Primary branch: `main`
- Current app architecture: a **single-file web app**. The application UI, styles, and JavaScript live in the root `index.html`.
- Rendering engine: Three.js r128.
- GLB loading: Three.js GLTFLoader.
- Natural-language animation compilation: Puter.js AI, loaded from its public CDN.
- Do not introduce a build system, framework migration, extra runtime dependency, or multi-file refactor unless the user explicitly requests it.

## Mandatory workflow

1. Fetch the latest `index.html` from `main` immediately before editing. Never base a patch on an old chat copy or an earlier commit.
2. Inspect the relevant implementation and its callers/listeners before changing it. Trace state from UI input through the update function to rendering/playback.
3. Make the smallest change that addresses the reported issue. Avoid unrelated cleanup, redesigns, renaming, formatting churn, or speculative refactors.
4. Preserve existing features and project compatibility. In particular, do not silently change the saved-project JSON schema or discard older-project loading support.
5. Run a JavaScript syntax check on the inline application script after edits. This is a static check only.
6. Review the final diff or re-fetch the committed file and verify the intended code is present, old faulty code is absent, and relevant IDs/listeners remain intact.
7. Commit to `main` only after those checks. Use the latest fetched file SHA for the GitHub file update.
8. Report exactly what was changed and what was verified. Never claim browser, device, visual, or runtime testing unless it was actually performed.

## Critical GLB scale contract

The imported model's Scale Multiplier is a **raw scalar multiplier**. It is not a target height and must not depend on a bounding-box height calculation.

Current expected behavior:
- Slider ID: `glbSizeSlider`
- Number input ID: `glbSizeInput`
- Range: `0.001` through `5`
- Step: `0.001`
- Default: `1`
- Scale operation: `loadedGLB.scale.setScalar(Number(sizeSlider.value));`

Interpretation:
- `1.0` preserves the imported asset's original scale.
- `0.5` halves the imported asset's original scale.
- `0.01` applies one percent of the imported asset's original scale.

Never reintroduce any of the following for scale normalization:
- `glbOriginalHeight`
- `glbTargetHeight`
- `glbTargetHeight / glbOriginalHeight`
- A bounding-box-derived scale ratio or a guessed standard human height.

Bounding-box measurements may still be used for positioning/grounding the model (for example, centering or aligning its feet). Keep that positioning logic separate from the scale multiplier. The scale is applied to the imported-model wrapper so animation tracks on the loaded glTF scene do not overwrite the wrapper's scale.

If a future requirement genuinely needs automatic size normalization, stop and ask for explicit approval before changing this contract.

## AI compiler safeguards

- Keep the Puter.js call and its error handling intact unless the task specifically concerns AI compilation.
- Validate and normalize model output before allowing it to replace the active timeline.
- Handle malformed or unexpected AI output without destroying the user's existing timeline.
- Do not claim the AI understands every possible sentence; describe supported behavior based on implementation and testing.

## Regression precautions

- Keep the app usable on narrow/mobile screens.
- Preserve existing DOM IDs used by JavaScript event listeners.
- Avoid duplicate IDs.
- Check both slider and number-input synchronization when changing GLB scale controls.
- Do not alter camera, movement, animation timing, timeline, project persistence, or parser/compiler behavior as collateral changes to an unrelated fix.
- If a bug report conflicts with the current source, explain the discrepancy and ask for the exact deployed build or reproduction details rather than reverting correct code blindly.

## Verification language

Use precise labels:
- **Static syntax check passed** means the inline JavaScript parses.
- **Source inspection passed** means the expected code paths and references were checked.
- **Browser/runtime tested** may be stated only after actually running the app and reproducing the relevant behavior in a browser.
- A successful GitHub commit does not prove the application works at runtime.
