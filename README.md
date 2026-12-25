**English** · [简体中文](README.zh-CN.md)

# UAI for UE 5.6.1

Use Python or an AI assistant to edit assets, build levels and author skeletal animations in Unreal Editor.

**[Download the UE 5.6.1 source package](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.6.1-Win64-Source.zip)** · [Installation guide](docs/INSTALL.md) · [Original release](https://github.com/xianruiyang/UeAgentInterfacePak/releases/tag/v2026.12.23) · [UE 5.9 main branch](https://github.com/xianruiyang/UeAgentInterfacePak)

| Engine | Editor plugin | Python SDK / CLI |
| --- | --- | --- |
| Windows UE 5.6.1 | [0.5.0](https://github.com/xianruiyang/UeAgentInterface/tree/ue5.6) | [0.6.0](https://github.com/xianruiyang/UeAgentInterfaceCMD/tree/ue5.6) |

Build the [required engine patches](https://github.com/xianruiyang/UeAgentInterface/blob/ue5.6/EnginePatches/README.md) before compiling the plugin. The ZIP includes the patch files, plugin source, SDK and two Codex skills. Engine binaries are not included.

For a Git checkout, select `ue5.6` to get the matching components. This branch can receive fixes independently. The tag `v2026.12.23` preserves the original release.

```powershell
git clone --branch ue5.6 --recurse-submodules https://github.com/xianruiyang/UeAgentInterfacePak.git UAI-5.6
```

Follow the [setup guide](docs/INSTALL.md) to start the server. In your project folder run `ueagentinterfacecmd exec project.summary` to verify the connection. Codex users can also [install the skills](skills/README.md).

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

[Branches and versions](docs/UPGRADING.md) · [License](LICENSE)
