[English](README.md) · **简体中文**

# UAI · 用 AI 和 Python 编辑 Unreal Engine 项目

让助手用少量通用操作处理蓝图、材质、特效和关卡。UAI 把当前可编辑的内容写成 HJSON 草稿，助手可以查找、修改、批量提交，再回到 Unreal Editor 看实际效果。

**[下载 UE 5.9 源码包](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9.0-Win64-Source.zip)**　[安装指南](docs/INSTALL.zh-CN.md) · [本版改动](docs/releases/2026-12-29.zh-CN.md) · [80 秒成品合集](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

**UE 5.9.0 · Windows x64 · 插件 0.8.0 · Python SDK 0.9.0**
源码包包含插件、SDK、CLI 和两套 Codex skill。插件需要在本地编译。GitHub 自动生成的 Source code 压缩包缺少子模块。

## 同一个代理连续完成八道题

| [Niagara · 电球触墙放电](docs/benchmarks/README.zh-CN.md#case-04) | [UMG · 技能树选中状态](docs/benchmarks/README.zh-CN.md#case-03) |
|---|---|
| [![电球实录](docs/benchmarks/media/04-niagara.gif)](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4) | [![技能树三个状态的截图轮播](docs/benchmarks/media/03-ui.gif)](docs/benchmarks/README.zh-CN.md#case-03) |

这组题分别检查交互、材质、界面、特效、程序化生成、角色动画、空间布局和敌人决策。上图取自同一轮连续制作。左侧为 UE 实录，右侧为三张实际操作截图轮播。

| 含全部缓存输入 | UAI 平均 Token | UE 5.9 官方 MCP Token | UAI 少用 |
|---|---:|---:|---:|
| 分别从新工程开始 | 13,791,598 | 20,354,130 | **32.24%** |
| 同一工程连续八题 | 24,898,434 | 38,687,204 | **35.64%** |

同一模型，揭题后计量，UAI 各取两次通过的均值，MCP 各测一次。UAI 两组总耗时均略长，独立白盒题多用 0.97% Token。主要差额来自缓存输入，不能直接折算为费用降幅。

[八题原文与成品](docs/benchmarks/README.zh-CN.md) · [基础资源与三张参考图](docs/benchmarks/INPUTS.zh-CN.md) · [逐次测量 CSV](docs/benchmarks/runs.csv)

## 为什么只需要少量操作

1. **定位**　用 `asset.find` 查对象或当前可添加的内容，保留 UE 返回的标识与候选。
2. **编辑**　用 `asset.open` 打开草稿，在本地修改 HJSON。遇到陌生字段再查该位置的规则。重复工作可交给脚本批量完成。
3. **应用与检查**　用 `asset.apply` 提交，按返回的位置修正问题。读回保存结果，按任务需要查看场景、预览或运行录像。

可直接使用 [Python SDK](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/v2026.12.29/README.zh-CN.md)，无需配置 MCP。

## 第一次使用

1. [把插件装进项目](docs/INSTALL.zh-CN.md)，编译后在 UE 的 **Window → UeAgentInterface** 下启动服务。
2. 安装 SDK，在 `.uproject` 所在目录运行 `ueagentinterfacecmd exec project.summary`，确认返回 `ok: true` 和 `GeneralProjectSettings`。
3. 使用 Codex 时，按[安装 skill](skills/README.zh-CN.md) 配置操作指南。也可以直接写 Python 脚本。

可以先给助手一个只读任务。

> 在当前关卡找出所有点光源，按亮度从高到低列出名称、位置和强度。先不要修改场景。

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

[UE 插件与编译](https://github.com/xianruiyang/UeAgentInterface/blob/v2026.12.29/README.zh-CN.md) · [Python SDK 和 CLI](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/v2026.12.29/docs/PYTHON_SDK_AND_CLI.md) · [其他版本](docs/UPGRADING.zh-CN.md) · [历次发行](https://github.com/xianruiyang/UeAgentInterfacePak/releases) · [许可证](LICENSE)
