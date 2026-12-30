---
name: game-builder
description: Quality checklist for building games - 34 named techniques covering realistic visuals, character animation, and performance, plus a guide to choosing engines and asset tools. Use whenever the user asks to build, prototype, improve, or fix a game (browser, Three.js, WebGL/WebGPU, Unity, Godot, Blender assets), and when they say a game looks fake, moves stiffly, lags, has low FPS, or is too large to download, even if they name no technique.
---

# Game Builder

Vague goals ("make it realistic", "make it smoother", "fix the lag") do not say what to change. Turn each one into the named techniques below and implement those.

Apply every technique that has something to act on in this game. Skip one only when its subject does not exist (no hand IK without hands, no volumetric clouds indoors), and tell the user which were skipped and why. In a 2D game, use the 2D equivalent where one exists, such as sprite atlases for trim sheets.

## Workflow

1. **Scope.** Settle the core loop, camera, controls, target device and FPS. Default: Three.js in the browser, 60 FPS on a mid-range laptop, keyboard plus touch. To choose an engine, physics, or asset tool, read `references/tools.md`.
2. **Make it playable first** with placeholder shapes. Good graphics do not rescue a dull loop.
3. **Build in the performance structure** that is costly to retrofit: seeded generation, instancing, pooling, shared materials.
4. **Animate** the characters or vehicles. Read `references/animation.md`.
5. **Add the visuals.** Read `references/visuals.md`.
6. **Profile and optimise.** Read `references/performance.md`.
7. **Verify** by running the game, then report using the checklist.

## Checklist

**Visuals (7)**: procedural geometry, PBR textures, atmospheric scattering, volumetric clouds, GPU particles, motion blur, color grading

**Animation (15)**
- Run: gait, foot locking, counter-rotation, overlapping action, additive lean
- Sprint: stride warping
- Jump: anticipation, hang time, landing recovery
- Tricks: motion warping, surface normal alignment, hand IK
- Fight: inertialization, kinetic chain, active ragdoll

**Performance (12)**
- Frame rate: frustum culling, occlusion culling, draw call batching, level of detail, billboard impostors, light baking, object pooling
- Download size: mesh quantization, trim sheets, tree shaking, audio synthesis, procedural generation

## Rules

- **Playability beats effects.** If the frame budget is exceeded, lower cloud steps, particle counts and blur before dropping resolution or input response.
- **Offer quality levels** (low/medium/high) and a toggle for motion blur and camera shake, which make some players ill.
- **Input stays responsive.** Jump anticipation and attack wind-up must not make controls feel late.
- **Use original assets and names.** A request for "a game like X" means the genre and feel, not X's characters, logos, maps or music.

## Verify

- Run it in a real browser, play the main loop, and check for console errors.
- Take screenshots of several moments, and look at them.
- Measure before and after optimising: frame time, `renderer.info.render.calls`, triangles, and build size. Headless browsers often render in software, so do not report their FPS as the player's FPS.
- Report techniques as applied, skipped (with the reason), or not verified. Never quote a number that was not measured.
