# Performance

Profile first and find whether the limit is CPU, GPU or memory. Fixing the wrong one changes nothing. At 60 FPS a frame has 16.7 ms in total.

## Frame rate

| Technique | Implement | Watch for |
|---|---|---|
| Frustum culling | Three.js does this per object. Split large worlds into chunks with correct bounding spheres. | One `InstancedMesh` is culled as a whole, so make one per chunk |
| Occlusion culling | Skip what buildings or terrain hide: precomputed visibility cells, portals, or occlusion queries. | Queries lag by a frame, so keep bounds generous to avoid popping |
| Draw call batching | `InstancedMesh` for repeats, `BatchedMesh` or merged geometry for static objects sharing a material. | Merging a whole city defeats culling |
| Level of detail | `LOD` with 3-4 meshes chosen by screen size, with hysteresis or a dithered fade. | Triangles smaller than a pixel are waste |
| Billboard impostors | Render distant trees or towers to an atlas from several angles and show a flat card. | Match lighting and swap distance to hide the change |
| Light baking | Bake static light and AO to lightmaps, and use emissive materials for neon. Keep few real-time lights. | Moving objects need light probes or a similar cheap fill |
| Object pooling | Preallocate bullets, rain, enemies and effects, then reset and reuse. Reuse vectors in the game loop. | Reset all state on reuse. Dispose of GPU resources that are really finished |

## Download size

| Technique | Implement | Watch for |
|---|---|---|
| Mesh quantization | Store positions, normals and UVs as small integers (`KHR_mesh_quantization`), plus Meshopt or Draco through `gltf-transform`. | Cracks between adjoining meshes; use a shared grid |
| Trim sheets | One texture of reusable strips (trim, windows, signs) mapped across many models. | Keep texel density even |
| Tree shaking | ES modules, named imports, a production build, and a bundle analyser. | Side-effect imports keep dead code |
| Audio synthesis | Web Audio oscillators and filtered noise for engines, wind and impacts, driven by game values. | Start audio only after a user gesture |
| Procedural generation | Build the world from one seed with a seeded generator, never `Math.random()`. Generate chunks in a worker. | The same seed must give the same world |

## Measure
Use the same camera path before and after. Record median and worst frame times, draw calls, triangles, and compressed build size. Change one thing at a time, and keep only what helps.
