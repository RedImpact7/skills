# Tools

These 20 projects are a menu, not a stack. Choose **one engine**, at most one crew tool, and then only what the game needs. Installing all of them would mix competing engines and physics libraries.

## Choose the engine

| Game | Engine |
|---|---|
| 3D in the browser, custom look (default) | [three.js](https://github.com/mrdoob/three.js) |
| 3D in the browser, with physics, GUI and inspector included | [Babylon.js](https://github.com/BabylonJS/Babylon.js) |
| 2D in the browser | [Phaser](https://github.com/phaserjs/phaser) |
| Desktop or mobile app, 2D or 3D, with an editor | [Godot](https://github.com/godotengine/godot) |

If the user already has a project, keep its engine.

## Crew: tools that plug into Claude

| Tool | Use when | Needs |
|---|---|---|
| [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | Large, long-running game that benefits from 49 role agents. Too heavy for a small one | Start the project from its template |
| [unity-mcp](https://github.com/CoplayDev/unity-mcp) | The user works in Unity | Unity 2021.3 LTS or later, Python 3.10+ |
| [mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | Custom models or animation are needed | Blender on the user's computer |
| [godogen](https://github.com/htdt/godogen) | A complete Godot game from a description | Godot 4; asset generation may need paid API keys |

## World

| Tool | Use for |
|---|---|
| [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) | One picture to a 3D model. Needs an NVIDIA GPU |
| [Terrain3D](https://github.com/TokisanGames/Terrain3D) | Large terrain, Godot only |
| [Material Maker](https://github.com/RodZill4/material-maker) | Procedural PBR materials |
| [Blockbench](https://github.com/JannisX11/blockbench) | Low-poly and blocky models |

## Action

| Tool | Use for |
|---|---|
| [Jolt Physics](https://github.com/jrouwe/JoltPhysics) | Rigid bodies, vehicles, ragdolls. Browser: `jolt-physics` on npm. Built into recent Godot 4 |
| [Rapier](https://github.com/dimforge/rapier) | Default physics for Three.js: `@dimforge/rapier3d-compat` |
| [Effekseer](https://github.com/effekseer/Effekseer) | Authored particle effects |
| [Recast Navigation](https://github.com/recastnavigation/recastnavigation) | Enemy pathfinding on a navmesh. Browser: `recast-navigation` on npm. Godot has its own navigation |

Use one physics engine per game.

## Art and sound

| Tool | Use for |
|---|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Generated concept art and textures. Needs a GPU for practical speed |
| [Pixelorama](https://github.com/Orama-Interactive/Pixelorama) | Pixel art and sprite animation |
| [ACE-Step 1.5](https://github.com/ACE-Step/ACE-Step-1.5) | Generated music |
| [Chatterbox](https://github.com/resemble-ai/chatterbox) | Character voices. Clone a real voice only with that person's consent |

## Before installing

- Check that the machine can run it. Editors and GPU models usually cannot run in a cloud session; use procedural assets there, or give the user the steps for their own computer.
- Read the project's setup page and what its install script does. Ask before large downloads, paid API keys, or anything that installs hooks or agents.
- Read the current LICENSE, and the licence of any model weights, before the game is sold. In particular:
  - TRELLIS.2 is MIT, but it depends on nvdiffrast and nvdiffrec, which have their own NVIDIA licences and are reported to be non-commercial.
  - Blockbench is GPL-3.0; models made with it belong to their author.
  - ComfyUI's own licence does not cover the image models loaded into it.
- Pin versions, then make one small playable level before adding another tool.
