**English** · [简体中文](UPGRADING.zh-CN.md)

# Choose a UAI version

Use the package for your project's engine. Both downloads include matching plugin and SDK sources, the CLI installer and two Codex skills. Build locally on Windows.

| Engine | Plugin | SDK | Get started |
| --- | --- | --- | --- |
| UE 5.9.0 | 0.6.0 | 0.7.0 | [Download](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.9.0-Win64-Source.zip) · [Install](https://github.com/xianruiyang/UeAgentInterfacePak/blob/v2026.12.25/docs/INSTALL.md) |
| UE 5.6.1 | 0.5.0 | 0.6.0 | [Download](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.6.1-Win64-Source.zip) · [Install with engine patches](INSTALL.md) |

[main](https://github.com/xianruiyang/UeAgentInterfacePak/tree/main) tracks UE 5.9. The [ue5.6 branch](https://github.com/xianruiyang/UeAgentInterfacePak/tree/ue5.6) can accept independent fixes. The original [v2026.12.23 release](https://github.com/xianruiyang/UeAgentInterfacePak/releases/tag/v2026.12.23) is still available.

For a reproducible Git checkout, keep the component commits selected by the package. Run `git submodule update --init --recursive` from the checkout root. GitHub's generated source archives omit these components.

[Back to the package](../README.md)
