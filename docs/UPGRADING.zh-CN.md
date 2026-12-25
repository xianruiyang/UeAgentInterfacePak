[English](UPGRADING.md) · **简体中文**

# 选择 UAI 版本

按项目使用的引擎选择源码包。两个版本都包含配套的插件源码、SDK、CLI 安装工具和两项 Codex skill，下载后在 Windows 本地编译。

| 引擎 | 插件 | SDK | 下载与安装 |
| --- | --- | --- | --- |
| UE 5.9.0 | 0.6.0 | 0.7.0 | [下载](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.9.0-Win64-Source.zip) · [安装](https://github.com/xianruiyang/UeAgentInterfacePak/blob/v2026.12.25/docs/INSTALL.zh-CN.md) |
| UE 5.6.1 | 0.5.0 | 0.6.0 | [下载](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.6.1-Win64-Source.zip) · [安装与引擎补丁](INSTALL.zh-CN.md) |

[main](https://github.com/xianruiyang/UeAgentInterfacePak/tree/main) 维护 UE 5.9。[ue5.6 分支](https://github.com/xianruiyang/UeAgentInterfacePak/tree/ue5.6)可单独修复问题。[v2026.12.23 原始发行版](https://github.com/xianruiyang/UeAgentInterfacePak/releases/tag/v2026.12.23)继续保留。

通过 Git 获取时，沿用发行仓库固定的组件提交。在仓库根目录运行 `git submodule update --init --recursive` 取得配套版本。GitHub 自动生成的源码压缩包缺少子模块。

[返回首页](../README.zh-CN.md)
