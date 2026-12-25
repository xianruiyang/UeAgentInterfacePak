**English** · [简体中文](INSTALL.zh-CN.md)

# Install UAI on Windows · UE 5.6.1

[Download the complete package](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.6.1-Win64-Source.zip) · [Other engine versions](UPGRADING.md) · [Home](../README.md)

This guide pairs **plugin 0.5.0** with **SDK 0.6.0**. Use a Win64 development machine with Python 3.10+, Visual Studio C++ tools and the Windows SDK required by your Unreal build. Close the target editor before copying or building the plugin.

## 1. Get the matching files

Extract the [UAI ZIP](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.6.1-Win64-Source.zip) to a permanent folder outside your project. Open PowerShell where you see `UeAgentInterface`, `UeAgentInterfaceCMD`, `docs` and `skills`. The automatic GitHub source archives omit the plugin and SDK. If you prefer Git, use this checkout instead.

```powershell
git clone --recurse-submodules --branch ue5.6 https://github.com/xianruiyang/UeAgentInterfacePak.git UAI-5.6
Set-Location UAI-5.6
```

**Prepare the engine first.** Use the [5.6.1 patch guide](https://github.com/xianruiyang/UeAgentInterface/blob/ue5.6/EnginePatches/README.md) in `UeAgentInterface/EnginePatches`. Build PropertyEditor, UMGEditor, AudioEditor, MetasoundEditor and UnrealEd with the three required patches. A stock 5.6.1 installation lacks the exports this plugin uses.

## 2. Add the plugin and project configuration

Set the first two paths. Keep this PowerShell session open. These commands leave an existing plugin or configuration untouched. If either already exists, verify its version and settings before building.

```powershell
$Project = 'D:\Games\Demo\Demo.uproject'
$UE = 'D:\Epic Games\UE_5.6'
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

You should have `Plugins/UeAgentInterface/UeAgentInterface.uplugin` under the project. Keep the entire plugin folder, including `Content` and `Resources`. The SDK reads `Config/DefaultUeAgentInterface.ini` from the project. The [sample](DefaultUeAgentInterface.ini) contains just the port.

```ini
[/Script/UeAgentInterface.UeAgentInterfaceSettings]
Port=17777
```

Choose a different free port for each editor running at the same time. The server creates its local credentials when it starts. Keep them out of source control.

## 3. Build and start the editor

For a content-only project use `UnrealEditor`. For a C++ project replace it with the editor target name, for example `DemoEditor` for `Source/DemoEditor.Target.cs`.

```powershell
$Target = 'UnrealEditor'
& "$UE\Engine\Build\BatchFiles\Build.bat" $Target Win64 Development "-Project=$Project" -WaitMutex -NoHotReloadFromIDE
```

After the build succeeds, open the project in UE 5.6. Enable **UeAgentInterface** in **Edit → Plugins** if necessary. Restart if prompted. Choose **Window → UeAgentInterface → Start UeAgentInterface Server** if the server is stopped.

![The UeAgentInterface entry under Window](images/ue-agent-interface-menu.png)

## 4. Install the SDK and check the connection

From the same directory, run the following commands.

```powershell
$SDK = '.\UeAgentInterfaceCMD\tools\sdk_environment.py'
python.exe $SDK install
python.exe $SDK status
python.exe $SDK cli -- --project "$Project" exec project.summary
```

Look for `ready` in the status report and `ok: true` in the summary. The default response lists `GeneralProjectSettings`. The installer creates `UeAgentInterfaceCMD/.venv-sdk` and registers `ueagentinterfacecmd` in `%USERPROFILE%\.local\bin`. In a new terminal inside the project, run `ueagentinterfacecmd exec project.summary` directly.

## 5. Start working

- **AI assistant** — [Install the two Codex skills](../skills/README.md) and open the project folder in Codex.
- **Python** — See the [SDK example](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/ue5.6/README.md). Run your script with `python.exe $SDK run -- script.py` from the package folder.
- **Optional tools** — `python.exe $SDK install --with-animation` adds NumPy and SciPy. For MP4 recording put FFmpeg with libx264 and AAC, plus FFprobe, on PATH.

## If the first request fails

| Symptom | What to check |
| --- | --- |
| The menu is missing | Confirm the editor version, the path to the descriptor and the successful Development build. |
| Project or configuration missing | Supply the absolute `.uproject` path and check the project INI in step 2. |
| Connection refused | Start the server in the intended editor, check its port and retry from the same Windows account. |
| CLI command missing | Run the `cli --` command from step 4 or open a new terminal. |

To remove this SDK environment and its launcher, run `python.exe $SDK uninstall` from the package directory.
