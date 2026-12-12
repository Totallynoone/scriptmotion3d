# ScriptMotion 3D — Prototype 0.1

A phone-friendly browser prototype for turning short action descriptions into editable 3D character motion.

## Run it
This is a static web app. The simplest way to preview it is to deploy the folder to a static host (for example GitHub Pages or Vercel), then open the deployed URL on your phone. Three.js is loaded from jsDelivr, so an internet connection is required.

## Current features
- Interactive Three.js 3D viewport with orbit/zoom controls
- Procedural placeholder character
- Rule-based script parsing for walk, run, turn, jump, attack, wave and idle
- Keyframed action sequence with a scrubber and play/pause
- WebM video export where supported by the browser

## Honest limitations
- Script interpretation is rule-based, not an AI model yet.
- The character is procedural placeholder geometry, not a production rig.
- Actions are basic procedural motions, not motion-captured animation.
- Video export depends on browser MediaRecorder support.
- No user accounts, cloud storage, or server-side rendering.

## Next milestones
1. Add imported GLB characters and reusable animation clips.
2. Replace the basic parser with structured AI scene planning.
3. Add editable action durations, camera tracks, props and scene saving.
4. Add better motion blending and export formats.
