**English** · [简体中文](INPUTS.zh-CN.md)

# Inputs for the eight tasks

[Benchmark](README.md) · [Inventory of all 215 content files by group](inputs.txt) · [Disclaimer](README.md#disclaimer)

Each standalone task starts in a fresh UE 5.9 project. A continuous session uses one copy for all eight. Counts cover .uasset and .umap files under Content. Engine content, plugins, project configuration and the three external images are separate. This repo includes the actual reference images and a path inventory. Supply your own maps and licensed character assets. The project, solved assets and internal test harness are excluded.

## Shared start · 142 files

- Entry level `/Game/UAI/Experiments/Foundation/R001/Work/Maps/L_Main` and a second level, `L_BasicScene`. These are project maps. An equivalent setup needs a playable level and a Player Start.
- 128 files under `/Game/Characters/Mannequins`, including Manny Simple, Quinn Simple, animations and materials.
- Three Blueprints in `/Game/ThirdPerson/Blueprints` for the character, GameMode and PlayerController. Nine files under `/Game/Input` supply input actions, mappings and touch UI.
- **Standalone** · Tasks 01, 02, 03, 04, 05 and 08 use this project set. Tasks 02 and 03 also have the image references below. Enable the UE features in use, including Niagara, PCG and Enhanced Input.

<a id="knight"></a>

## 06 Knight · add 53 files

`/Game/Characters/PaladinRootMotion/Mesh` contains `Paladin_WProp_J_Nordstrom_RM` and its `_Skeleton`. The sibling `Animations` folder contains 51 clips. The brief calls for `sword_and_shield_idle__4__RM` at rest and `sword_and_shield_slash__2__RM` for the normal combo. Using a different mesh or clips changes the experiment.

## 07 Standalone blockout · add 20 files

Both standalone tests inherited 20 files from the knight made in MCP run M08, bringing the total to 215 files. Keep `/Game/Work/Knight`, including `GM_Knight`, `BP_Knight`, mappings, animations and the example map. Reuse the knight in a new level. This task allows ordinary editing, saving and inspection in the editor only.

## Continuous suite · start with 195 files

Combine the 142 shared files and 53 Paladin files. Start without solved tasks. One agent keeps its project, context and prior outputs. Task 07 uses the knight made by that agent in task 06. Omit the 20 M08 files in this mode.

<a id="warmup"></a>

## Before the clock started

Provide the same basic workspace rules. Learn the interface before revealing the task. Withhold solutions and implementation hints.

| Path | Warm-up and handoff |
| --- | --- |
| UAI | Read the applicable workspace rules, [the UAI skill](../../skills/ue-agent-interface/SKILL.md), the introduction and discovery section of [CLI](../../skills/ue-agent-interface/references/cli.md), and the environment and result sections of [SDK](../../skills/ue-agent-interface/references/sdk-and-runners.md). Explain how to look up parameters, verify results and recover from a timeout. Do not connect to UE during this step. |
| UE 5.9 MCP | Initialize the official protocol, confirm the isolated connection and list available tools. Do not inspect the task or build content during this step. |

Disclose the task in the next message. Supply the brief and any reference image with your own project path. Keep the results and measurements out of the prompt.

## Task inputs and briefs

The three images below are the original inputs to tasks 02, 03 and 07. The [report](README.md#tasks) shows these references alongside the results.

| Brief and dispatch | Inputs and constraints |
|---|---|
| [01 Automatic double door](prompts/01-door.md) | Start with the player, spawn and scene. Build the door and its behavior from scratch. |
| [02 Animated Taiji](prompts/02-material.md) | The checkerboard represents transparency in an image viewer. The image is a visual reference only. [Input image](references/dynamic-taiji-material-reference.png) |
| [03 Dark skill tree](prompts/03-ui.md) | Match layout and hierarchy. Ignore the red annotation and unreadable text. [Input image](references/dark-skill-tree-ui-reference.png) |
| [04 Lightning orb](prompts/04-niagara.md) | No finished effect, projectile or texture was specified. Build the cast, flight and impact setup. |
| [05 Spline fence](prompts/05-pcg.md) | No fence or path was supplied. Author the editable generator and example splines. |
| [06 Playable knight](prompts/06-knight.md) | Add the Paladin mesh, skeleton and 51 clips. Use the [specified idle and slash clips](#knight). |
| [07 Fortress stairway](prompts/07-whitebox.md) | Use the standalone or continuous knight as described above. Reproduce the space in the reference, excluding the HUD. [Input image](references/fortress-stairway-whitebox-reference.png) |
| [08 Ranged enemy](prompts/08-enemy.md) | Use the player and map in the base project. Create the enemy, tree, patrol and range test scene. |

<a href="references/dynamic-taiji-material-reference.png"><img src="references/dynamic-taiji-material-reference.png" width="240" alt="Animated Taiji"></a> <a href="references/dark-skill-tree-ui-reference.png"><img src="references/dark-skill-tree-ui-reference.png" width="240" alt="Dark skill tree"></a> <a href="references/fortress-stairway-whitebox-reference.png"><img src="references/fortress-stairway-whitebox-reference.png" width="240" alt="Fortress stairway"></a>
