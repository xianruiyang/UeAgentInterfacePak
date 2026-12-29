**English** · [简体中文](README.zh-CN.md)

# UAI · Edit Unreal Engine projects with AI and Python

Give an assistant a small set of operations it can reuse across Blueprints, materials, effects and levels. UAI exposes editable content as local HJSON drafts. The assistant can search, edit, submit a batch and inspect the result in the running Unreal Editor.

**[Download for UE 5.9](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9.0-Win64-Source.zip)**　[Install](docs/INSTALL.md) · [Release notes](docs/releases/2026-12-29.md) · [Watch the 80-second reel](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

**UE 5.9.0 · Windows x64 · Plugin 0.8.0 · Python SDK 0.9.0**
The ZIP includes the plugin source, SDK, CLI and two Codex skills. Build the plugin locally. GitHub’s automatic Source code archives omit the submodules.

## Eight tasks, one continuous session

| [Niagara · Orb hitting a wall](docs/benchmarks/README.md#case-04) | [UMG · Skill tree selections](docs/benchmarks/README.md#case-03) |
|---|---|
| [![Lightning orb recording](docs/benchmarks/media/04-niagara.gif)](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4) | [![Three skill tree screenshots in sequence](docs/benchmarks/media/03-ui.gif)](docs/benchmarks/README.md#case-03) |

We picked one task each for interaction, materials, UI, effects, procedural generation, character animation, level layout and AI. Both previews come from the same session. The left shows an editor recording. The right cycles through three screenshots.

| All cached input included | UAI mean tokens | Official UE 5.9 MCP tokens | Fewer with UAI |
|---|---:|---:|---:|
| Fresh project per task | 13,791,598 | 20,354,130 | **32.24%** |
| All eight in sequence | 24,898,434 | 38,687,204 | **35.64%** |

Same model, measured from task disclosure. We averaged two accepted UAI runs per mode and measured MCP once per mode. Both UAI time totals were higher. The standalone blockout used 0.97% more tokens. Most of the difference was cached input, so billing savings can differ.

[Briefs, outputs and measurements](docs/benchmarks/README.md) · [Starting assets and references](docs/benchmarks/INPUTS.md) · [Per-run CSV](docs/benchmarks/runs.csv)

## A small set of operations

1. **Find.** Use `asset.find` to identify an object or an action available in its current context. Keep the identifiers returned by Unreal.
2. **Edit.** Use `asset.open` to get a local HJSON draft. Query the rules for an unfamiliar field as needed. Script repeated changes in a batch.
3. **Apply and inspect.** Submit through `asset.apply`. Resolve any issues at the reported locations. Read back the saved result and inspect the scene, preview or recording.

The [Python SDK](https://github.com/xianruiyang/UeAgentInterfaceCMD/tree/v2026.12.29) works without MCP setup.

## First session

1. [Install and build the plugin](docs/INSTALL.md). In the editor, start the server from **Window → UeAgentInterface**.
2. Install the SDK and run `ueagentinterfacecmd exec project.summary` next to your `.uproject`. Look for `ok: true` and `GeneralProjectSettings`.
3. [Add the Codex skills](skills/README.md) if you want an assistant to operate the editor. Python scripts work on their own.

Try a read-only request first.

> List the point lights in the open level, sorted by intensity. Include the name, position and intensity of each light. Leave the level unchanged.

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

[Plugin and build](https://github.com/xianruiyang/UeAgentInterface/tree/v2026.12.29) · [Python SDK and CLI](https://github.com/xianruiyang/UeAgentInterfaceCMD/tree/v2026.12.29) · [Other versions](docs/UPGRADING.md) · [Releases](https://github.com/xianruiyang/UeAgentInterfacePak/releases) · [License](LICENSE)
