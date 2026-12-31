**English** · [简体中文](INSTALL.zh-CN.md)

# Install UAI on Windows · UE 5.9.0

[Download the complete package](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.31/UAI-UE5.9.0-Win64-Source.zip) · [Home](../README.md)

This guide pairs **plugin 0.9.0** with **SDK 0.10.0**. Use a Win64 development machine with Python 3.10+, Visual Studio C++ tools and the Windows SDK required by your Unreal build. Close the target editor before copying or building the plugin.

## 1. Get the matching files

Extract the [UAI ZIP](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.31/UAI-UE5.9.0-Win64-Source.zip) to a permanent folder outside your project. Open PowerShell where you see `UeAgentInterface`, `UeAgentInterfaceCMD`, `docs` and `skills`. The automatic GitHub source archives omit the plugin and SDK. If you prefer Git, use this checkout instead.

```powershell
git clone --recurse-submodules --branch v2026.12.31 https://github.com/xianruiyang/UeAgentInterfacePak.git UAI-5.9
Set-Location UAI-5.9
```

**Stock UE 5.9.0 is sufficient for the first build.** Check [feature-specific engine patches](https://github.com/xianruiyang/UeAgentInterface/blob/v2026.12.31/EnginePatches/README.md) only if you need the listed editor behavior.

## 2. Add the plugin and project configuration

Set the first two paths. Keep this PowerShell session open. These commands leave an existing plugin or configuration untouched. If either already exists, verify its version and settings before building.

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

After the build succeeds, open the project in UE 5.9. Enable **UeAgentInterface** in **Edit → Plugins** if necessary. Restart if prompted. Choose **Window → UeAgentInterface → Start UeAgentInterface Server** if the server is stopped.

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
- **Python** — See the [SDK example](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/v2026.12.31/README.md). Run your script with `python.exe $SDK run -- script.py` from the package folder.
- **Optional tools** — `python.exe $SDK install --with-animation` adds NumPy and SciPy. For MP4 recording put FFmpeg with libx264 and AAC, plus FFprobe, on PATH.

## If the first request fails

| Symptom | What to check |
| --- | --- |
| The menu is missing | Confirm the editor version, the path to the descriptor and the successful Development build. |
| Project or configuration missing | Supply the absolute `.uproject` path and check the project INI in step 2. |
| Connection refused | Start the server in the intended editor, check its port and retry from the same Windows account. |
| CLI command missing | Run the `cli --` command from step 4 or open a new terminal. |

To remove this SDK environment and its launcher, run `python.exe $SDK uninstall` from the package directory.

<details>
<summary>Older projects on UE 5.6.1</summary>

[Installation guide](https://github.com/xianruiyang/UeAgentInterfacePak/blob/ue5.6/docs/INSTALL.md) · [Matching source ZIP](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.25/UAI-UE5.6.1-Win64-Source.zip) · [Maintenance branch](https://github.com/xianruiyang/UeAgentInterfacePak/tree/ue5.6) · [Required engine patches](https://github.com/xianruiyang/UeAgentInterface/blob/ue5.6/EnginePatches/README.md)

Build the required engine patches first. Use the plugin and SDK paired in that ZIP. This branch can receive fixes independently.

</details>
