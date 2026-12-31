[English](UPGRADING.md) · **简体中文**

# UE 5.9 版本选择

主线面向 Windows 上的 UE 5.9.0。[下载完整源码包](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.31/UAI-UE5.9.0-Win64-Source.zip)后，按[安装指南](INSTALL.zh-CN.md)一起安装插件 0.9.0 和 Python SDK 0.10.0。

用 Git 获取指定版本时，保留分发仓库记录的子模块提交。在仓库根目录运行 `git submodule update --init --recursive`。GitHub 自动生成的源码压缩包缺少这两个子模块。

[返回首页](../README.zh-CN.md)

<details>
<summary>旧工程使用 UE 5.6.1</summary>

[旧版安装说明](https://github.com/xianruiyang/UeAgentInterfacePak/blob/ue5.6/docs/INSTALL.zh-CN.md) · [下载对应源码包](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.6.1-Win64-Source.zip) · [维护分支](https://github.com/xianruiyang/UeAgentInterfacePak/tree/ue5.6) · [必需的引擎补丁](https://github.com/xianruiyang/UeAgentInterface/blob/ue5.6/EnginePatches/README.md)

请按旧版指南先构建所需的引擎补丁，再使用包内配套的插件与 SDK。该分支可以独立维护。

</details>
