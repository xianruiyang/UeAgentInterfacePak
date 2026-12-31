[English](INSTALL.md) · **简体中文**

# 在 Windows 上安装 UAI · UE 5.9.0

[下载完整源码包](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.31/UAI-UE5.9.0-Win64-Source.zip) · [返回首页](../README.zh-CN.md)

本指南使用 **插件 0.9.0** 和 **SDK 0.10.0**。请准备 Win64 开发环境、Python 3.10 或更高版本，以及当前引擎要求的 Visual Studio C++ 工具和 Windows SDK。复制和编译插件前先关闭目标项目的编辑器。

## 1. 取得配套文件

把 [UAI 压缩包](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.31/UAI-UE5.9.0-Win64-Source.zip) 解压到项目以外的固定目录。打开 PowerShell，进入能同时看到 `UeAgentInterface`、`UeAgentInterfaceCMD`、`docs` 和 `skills` 的目录。GitHub 自动生成的源码压缩包缺少插件和 SDK。使用 Git 时执行下面两行即可取得完整内容。

```powershell
git clone --recurse-submodules --branch v2026.12.31 https://github.com/xianruiyang/UeAgentInterfacePak.git UAI-5.9
Set-Location UAI-5.9
```

**首次编译直接用原版 UE 5.9.0。** 只有需要特定编辑器行为时才查看[可选引擎补丁](https://github.com/xianruiyang/UeAgentInterface/blob/v2026.12.31/EnginePatches/README.zh-CN.md)。

## 2. 复制插件并配置项目

把开头两行换成实际路径。后续命令继续使用同一个 PowerShell 窗口。已有插件目录和配置文件会保留，遇到这种情况请先核对版本和端口。

```powershell
$Project = 'D:\Games\Demo\Demo.uproject'
$UE = 'D:\Epic Games\UE_5.9'
$Root = Split-Path -Parent $Project
$Plugin = Join-Path $Root 'Plugins\UeAgentInterface'
$Config = Join-Path $Root 'Config\DefaultUeAgentInterface.ini'

New-Item -ItemType Directory -Force -Path "$Root\Plugins", "$Root\Config" | Out-Null
if (-not (Test-Path -LiteralPath $Plugin)) {
    Copy-Item -LiteralPath .\UeAgentInterface -Destination $Plugin -Recurse
}
if (-not (Test-Path -LiteralPath $Config)) {
    Copy-Item -LiteralPath .\docs\DefaultUeAgentInterface.ini -Destination $Config
}
```

确认项目内有 `Plugins/UeAgentInterface/UeAgentInterface.uplugin`。保留整个插件目录，包括 `Content` 和 `Resources`。SDK 从项目的 `Config/DefaultUeAgentInterface.ini` 读取端口。[示例文件](DefaultUeAgentInterface.ini) 内容如下。

```ini
[/Script/UeAgentInterface.UeAgentInterfaceSettings]
Port=17777
```

同时开启多个编辑器时，为各项目选用不同的空闲端口。服务启动时会自动生成本地凭据，请勿提交凭据。

## 3. 编译并启动编辑器

纯内容项目使用 `UnrealEditor`。C++ 项目改为自身的编辑器目标名。例如 `Source/DemoEditor.Target.cs` 对应 `DemoEditor`。

```powershell
$Target = 'UnrealEditor'
& "$UE\Engine\Build\BatchFiles\Build.bat" $Target Win64 Development "-Project=$Project" -WaitMutex -NoHotReloadFromIDE
```

编译成功后，用 UE 5.9 打开项目。需要时在 **编辑 → 插件** 启用 **UeAgentInterface** 并按提示重启。如果服务还未运行，选择 **窗口 → UeAgentInterface → Start UeAgentInterface Server**。

![窗口菜单下的 UeAgentInterface 服务入口](images/ue-agent-interface-menu.png)

## 4. 安装 SDK 并验证连接

继续在源码包目录执行以下命令。

```powershell
$SDK = '.\UeAgentInterfaceCMD\tools\sdk_environment.py'
python.exe $SDK install
python.exe $SDK status
python.exe $SDK cli -- --project "$Project" exec project.summary
```

`status` 应显示 `ready`，最后一条命令应返回 `ok: true`，默认列出 `GeneralProjectSettings`。安装程序创建 `UeAgentInterfaceCMD/.venv-sdk`，将 `ueagentinterfacecmd` 注册到 `%USERPROFILE%\.local\bin`。在项目内新开终端后，可直接运行 `ueagentinterfacecmd exec project.summary`。

## 5. 开始使用

- **AI 助手**　[安装两个 Codex skill](../skills/README.zh-CN.md)，然后用 Codex 打开项目目录。
- **Python**　参阅 [SDK 示例](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/v2026.12.31/README.zh-CN.md)。在源码包目录使用 `python.exe $SDK run -- script.py` 运行脚本。
- **可选依赖**　`python.exe $SDK install --with-animation` 可安装 NumPy 和 SciPy。录制 MP4 时，把支持 libx264 和 AAC 的 FFmpeg 以及 FFprobe 加入 PATH。

## 首次连接排查

| 现象 | 检查方法 |
| --- | --- |
| 菜单里找不到插件 | 核对引擎版本和插件描述文件路径，确认 Development 编译成功。 |
| 找不到项目或配置文件 | 显式指定 `.uproject` 的绝对路径，检查第 2 步的项目配置。 |
| 连接被拒绝 | 在目标编辑器启动服务，核对端口，使用同一个 Windows 账户重试。 |
| 找不到 CLI 命令 | 直接使用第 4 步的 `cli --` 命令，或新开终端。 |

卸载本套 SDK 环境和启动器时，在源码包目录执行 `python.exe $SDK uninstall`。

<details>
<summary>旧工程使用 UE 5.6.1</summary>

[旧版安装说明](https://github.com/xianruiyang/UeAgentInterfacePak/blob/ue5.6/docs/INSTALL.zh-CN.md) · [下载对应源码包](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.6.1-Win64-Source.zip) · [维护分支](https://github.com/xianruiyang/UeAgentInterfacePak/tree/ue5.6) · [必需的引擎补丁](https://github.com/xianruiyang/UeAgentInterface/blob/ue5.6/EnginePatches/README.md)

请按旧版指南先构建所需的引擎补丁，再使用包内配套的插件与 SDK。该分支可以独立维护。

</details>
