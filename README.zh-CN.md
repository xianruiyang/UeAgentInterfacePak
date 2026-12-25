[English](README.md) · **简体中文**

# UAI · UE 5.6.1 维护版

用 Python 或 AI 助手在 Unreal Editor 中编辑资产、搭建关卡和制作骨骼动画。

**[下载 UE 5.6.1 源码包](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.6.1-Win64-Source.zip)**　·　[5.6.1 安装说明](docs/INSTALL.zh-CN.md)　·　[原始发行版](https://github.com/xianruiyang/UeAgentInterfacePak/releases/tag/v2026.12.23)　·　[UE 5.9 主线](https://github.com/xianruiyang/UeAgentInterfacePak)

| 引擎 | 插件 | Python SDK / CLI |
| --- | --- | --- |
| Windows UE 5.6.1 | [0.5.0](https://github.com/xianruiyang/UeAgentInterface/tree/ue5.6) | [0.6.0](https://github.com/xianruiyang/UeAgentInterfaceCMD/tree/ue5.6) |

UE 5.6.1 需要先应用[配套引擎补丁](https://github.com/xianruiyang/UeAgentInterface/blob/ue5.6/EnginePatches/README.zh-CN.md)并重编相关模块。源码包已带补丁、插件、SDK 和两项常用 skill，不包含引擎二进制。

使用 Git 时，选 `ue5.6` 拉取对应组件。这个分支可单独接收修复，`v2026.12.23` 保留最初的版本组合。

```powershell
git clone --branch ue5.6 --recurse-submodules https://github.com/xianruiyang/UeAgentInterfacePak.git UAI-5.6
```

按[安装说明](docs/INSTALL.zh-CN.md)启动服务，在项目目录执行 `ueagentinterfacecmd exec project.summary` 检查连接。使用 Codex 的用户还可以[安装配套 skill](skills/README.zh-CN.md)。

## 效果一览

### V0.0.3 · 骨骼动画

**左轮逐颗装填**　同一段 8 秒动作，六颗子弹逐颗装入，再合回、旋转转轮。点击画面查看原速视频。

| [外部视角](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six.mp4) | [第一人称](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six-fp.mp4) |
| --- | --- |
| [![外部视角下逐颗装填](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six.webp)](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six.mp4) | [![第一人称下逐颗装填](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six-fp.webp)](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six-fp.mp4) |

**高速双刀连段**　左侧为[参考视频](https://b23.tv/aFXBFlj)，右侧为 UE 中的双刀、角色和特效。[原速同屏视频](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/dual-blades.mp4)连续播放三遍，方便对照。

[![抽刀、连刺和交叉斩的原速同屏对照](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/dual-blades.webp)](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/dual-blades.mp4)

### V0.0.2 · 关卡搭建

从室外走入建筑，查看室内空间和楼梯的衔接。

https://github.com/user-attachments/assets/491e91bc-ac50-4a95-aefd-33d6c977eb98

### V0.0.1 · 灰盒流程

角色在灰盒关卡中运行。[查看完整视频](https://www.bilibili.com/video/BV1RDxC67EXB)

https://github.com/user-attachments/assets/2cb24660-7e34-4d27-a46e-383c59d5cac0

以上编号是演示批次。这些视频保留自先前版本，下载包不含演示工程。

[分支与版本](docs/UPGRADING.zh-CN.md) · [许可证](LICENSE)
