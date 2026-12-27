[English](README.md) · **简体中文**

# UAI · 用 AI 和 Python 编辑 Unreal Engine 项目

UAI 让 AI 助手在你打开的 Unreal Editor 里工作。它可以查找蓝图节点、修改材质和 Niagara 参数、搭建关卡、制作骨骼动画，再从编辑器读回结果或录制视频。

**[下载 UE 5.9 源码包](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.28/UAI-UE5.9.0-Win64-Source.zip)**　·　[安装指南](docs/INSTALL.zh-CN.md)　·　[本版更新](docs/releases/2026-12-28.zh-CN.md)　·　[UE 5.6.1 使用说明](https://github.com/xianruiyang/UeAgentInterfacePak/blob/ue5.6/docs/INSTALL.zh-CN.md)

**八题实测**　计入缓存输入后，UAI 独立制作的总 Token 比早期开发基线降低 **14.11%**，连续制作降低 **4.64%**。与本次 UE 5.9 官方 MCP 实测相比，UAI 分别少用 **11.94%** 和 **29.65%**。部分单题用量上升。[逐题结果、测试方法和局限](docs/benchmarks/2026-12-28.zh-CN.md)

## 选择你的引擎

| Windows 版本 | 下载 | 插件 / Python SDK | 使用条件 |
| --- | --- | --- | --- |
| **UE 5.9.0** · `main` | [源码包](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.28/UAI-UE5.9.0-Win64-Source.zip) | 0.7.0 / 0.8.0 | 原装引擎可编译主插件。[部分功能另需补丁](https://github.com/xianruiyang/UeAgentInterface/blob/v2026.12.28/EnginePatches/README.zh-CN.md) |
| **UE 5.6.1** · [ue5.6](https://github.com/xianruiyang/UeAgentInterfacePak/tree/ue5.6) | [源码包](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.6.1-Win64-Source.zip) | 0.5.0 / 0.6.0 | 先编译[配套引擎补丁](https://github.com/xianruiyang/UeAgentInterface/blob/ue5.6/EnginePatches/README.zh-CN.md) |

两个 ZIP 都带插件源码、Python SDK、命令行工具和两项常用 Codex skill。需在本机编译。GitHub 自动生成的 `Source code` 压缩包不含子模块，请用表中的下载链接。

## 第一次使用

1. [把插件装进项目](docs/INSTALL.zh-CN.md)，编译后在 UE 的 **Window → UeAgentInterface** 下启动服务。
2. 安装 SDK，在 `.uproject` 所在目录运行 `ueagentinterfacecmd exec project.summary`，确认返回 `ok: true` 和 `GeneralProjectSettings`。
3. 使用 Codex 时，按[安装 skill](skills/README.zh-CN.md) 配置操作指南。也可以直接写 Python 脚本。

可以先给助手一个只读任务。

> 在当前关卡找出所有点光源，按亮度从高到低列出名称、位置和强度。先不要修改场景。

编辑资产时，UAI 把选中的内容导出为可读的 HJSON 草稿。助手查到字段后可以直接改草稿，提交时由 UE 检查并应用。用同一套 [Python SDK](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/v2026.12.28/README.zh-CN.md) 就能完成查询、编辑和结果检查，不需要配置 MCP。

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

## 相关文档

[UE 插件与编译](https://github.com/xianruiyang/UeAgentInterface/blob/v2026.12.28/README.zh-CN.md) · [Python SDK 和 CLI](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/v2026.12.28/docs/PYTHON_SDK_AND_CLI.md) · [选择分支和固定版本](docs/UPGRADING.zh-CN.md) · [历次发行](https://github.com/xianruiyang/UeAgentInterfacePak/releases) · [许可证](LICENSE)
