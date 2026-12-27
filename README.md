**English** · [简体中文](README.zh-CN.md)

# UAI · Edit Unreal Engine projects with AI and Python

UAI connects an AI assistant or a Python script to your running Unreal Editor. Find a node in a Blueprint, adjust a Niagara effect, build a level, or author a skeletal animation. Read the result back from Unreal and record it for review.

**[Download for UE 5.9](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.28/UAI-UE5.9.0-Win64-Source.zip)** · [Install](docs/INSTALL.md) · [Release notes](docs/releases/2026-12-28.md) · [UE 5.6.1 setup](https://github.com/xianruiyang/UeAgentInterfacePak/blob/ue5.6/docs/INSTALL.md)

**Eight-task benchmark** · Including cached input, UAI used **14.11% fewer tokens** on independent tasks and **4.64% fewer** in one continuous session versus earlier development runs. Against UE 5.9’s official MCP in this test, UAI used **11.94%** and **29.65%** fewer tokens, respectively. Some tasks cost more. [Results, method and limitations](docs/benchmarks/2026-12-28.md)

## Choose your engine

| Windows build | Source package | Plugin / Python SDK | Engine requirements |
| --- | --- | --- | --- |
| **UE 5.9.0** · `main` | [Download ZIP](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.28/UAI-UE5.9.0-Win64-Source.zip) | 0.7.0 / 0.8.0 | Builds against stock UE. [Some features need a patch](https://github.com/xianruiyang/UeAgentInterface/blob/v2026.12.28/EnginePatches/README.md). |
| **UE 5.6.1** · [ue5.6](https://github.com/xianruiyang/UeAgentInterfacePak/tree/ue5.6) | [Download ZIP](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.6.1-Win64-Source.zip) | 0.5.0 / 0.6.0 | Build the [required engine patches](https://github.com/xianruiyang/UeAgentInterface/blob/ue5.6/EnginePatches/README.md) first. |

Both ZIPs include the plugin source, Python SDK, CLI and two Codex skills. You compile the plugin locally. Use the downloads above. GitHub's automatic **Source code** archives omit the submodules.

## First session

1. [Install and build the plugin](docs/INSTALL.md). In the editor, start the server from **Window → UeAgentInterface**.
2. Install the SDK and run `ueagentinterfacecmd exec project.summary` next to your `.uproject`. Look for `ok: true` and `GeneralProjectSettings`.
3. [Add the Codex skills](skills/README.md) if you want an assistant to operate the editor. Python scripts work on their own.

Try a read-only request first.

> List the point lights in the open level, sorted by intensity. Include the name, position and intensity of each light. Leave the level unchanged.

For edits, UAI exports the selected content to a local HJSON draft. The assistant can find a field and edit the file directly. Unreal validates and applies the submitted changes. The same [SDK](https://github.com/xianruiyang/UeAgentInterfaceCMD/tree/v2026.12.28) handles discovery, edits and readback. No MCP setup is required.

<a id="效果一览"></a>

## Showcase

### V0.0.3 · Skeletal animation

**Revolver reload** · Watch the same eight seconds from two angles. The character loads six rounds one at a time, closes the cylinder, then spins it. Select a preview to play the full-speed video.

| [Third person](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six.mp4) | [First person](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six-fp.mp4) |
| --- | --- |
| [![Third-person reload](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six.webp)](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six.mp4) | [![First-person reload](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six-fp.webp)](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six-fp.mp4) |

**Dual blades** · The [reference](https://b23.tv/aFXBFlj) plays on the left and the Unreal animation on the right. The [full-speed comparison](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/dual-blades.mp4) repeats three times.

[![Dual-blade animation next to the reference](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/dual-blades.webp)](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/dual-blades.mp4)

### V0.0.2 · Level building

A walk from the exterior into the building, through its rooms and up the stairs.

https://github.com/user-attachments/assets/491e91bc-ac50-4a95-aefd-33d6c977eb98

### V0.0.1 · First playable blockout

A character runs through a greybox level. [Watch the full demo on Bilibili](https://www.bilibili.com/video/BV1RDxC67EXB).

https://github.com/user-attachments/assets/2cb24660-7e34-4d27-a46e-383c59d5cac0

These demo numbers identify earlier videos. The source packages do not include the demo projects.

## Documentation

[Plugin and build](https://github.com/xianruiyang/UeAgentInterface/tree/v2026.12.28) · [Python SDK and CLI](https://github.com/xianruiyang/UeAgentInterfaceCMD/tree/v2026.12.28) · [Branches and pinned versions](docs/UPGRADING.md) · [Releases](https://github.com/xianruiyang/UeAgentInterfacePak/releases) · [License](LICENSE)
