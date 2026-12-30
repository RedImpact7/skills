# Visuals

Add these in order: shape, surface, air, effects, then the final image. Names in code font are Three.js.

| Technique | Implement | Check |
|---|---|---|
| Procedural geometry | Displace terrain with layered (fBm) and ridged noise from a fixed seed. Scatter trees and rocks with `InstancedMesh`, filtered by slope and height. Build hero objects from real proportions, not single boxes. | Silhouettes read well with a flat grey material |
| PBR textures | `MeshStandardMaterial` with albedo, normal, roughness and AO; metalness is 0 or 1 for most materials. Add an environment map. Blend rock, snow and grass by slope and height. Put wear on edges. Color maps are sRGB; data maps are linear. | Surfaces react differently as the light moves |
| Atmospheric scattering | Sky shader with Rayleigh and Mie terms. Drive sun light, sky and fog from one sun direction. Fade distant objects toward the sky color. | Far mountains are paler than near ones |
| Volumetric clouds | Raymarch 3D noise inside a bounded layer, with light absorption and forward scattering. Render at half resolution with jittered steps and stop at scene depth. On low quality, use soft billboards. | Flying through has depth, with no banding |
| GPU particles | Keep position, velocity and age on the GPU, or compute motion in the vertex shader from spawn time. Layer fire, sparks and smoke with separate lifetimes. Use soft particles near surfaces. | Many effects at once cause no frame spikes |
| Motion blur | Per-pixel velocity from current and previous matrices. Scale by shutter time, clamp the length, and keep the player's vehicle or character sharp. | Speed is felt, and the target stays readable |
| Color grading | Work in HDR, then tone map (ACES or AgX) once, then grade contrast, temperature and saturation, with a LUT if useful. Add restrained bloom. | Highlights and shadows keep detail |

Common mistakes: applying tone mapping or sRGB conversion twice, bloom on everything, and fog that does not match the sky.
