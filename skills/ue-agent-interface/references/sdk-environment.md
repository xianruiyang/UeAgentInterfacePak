# 安装和项目绑定

## 项目与安装

默认从 CLI 进程的当前工作目录向上找最近的 `.uproject`，其所在目录是项目根。从项目外调用时用 `ueagentinterfacecmd --project <项目根或.uproject文件> exec ...`。同一目录有多个项目时指定目标 `.uproject`。显式选项目后，`--params-file` 和 `--report` 的相对文件名仍从 CLI 当前工作目录解析。命令参数中的 UE 内容目录、资产引用与草稿文件按[资产编辑](hjson-workspace.md#资产编辑)定位。
独立部署才使用明确提供的 `--connection <connection.toml>`；已有本地项目使用托管入口，
不搜索其他任务的连接文件或读取凭据。CLI 是 `ueagentinterfacecmd` 可执行程序；`cli/uai/` 是 SDK 包目录。

首次安装或明确更新时，在项目根执行：

```powershell
python.exe UeAgentInterfaceCMD/tools/sdk_environment.py install
```

同一工具的 `status` 查看安装，`uninstall` 同时卸载用户 CLI 和专用 SDK 环境。正常调用不重复安装或检查环境。
动画脚本需要 NumPy 或 SciPy 时，用支持该选项的 CMD 执行 `install --with-animation`。
数值库与 SDK 共用 `.venv-sdk`，用 `status` 查看版本或缺项，脚本仍通过同一个 `run` 入口执行。[连续 SDK 操作](sdk-and-runners.md)

Windows 原生入口位于 `%USERPROFILE%/.local/bin/ueagentinterfacecmd.exe`；宿主尚未继承 PATH 时可用完整路径。
不要换成 `.cmd` 包装器，以免改变 JSON 引号。CLI 与 SDK 共用同一公开实现，不依赖特定代理或编排工具。

## 项目内运行 Python

Windows Codex 会话已将 `VIRTUAL_ENV` 绑定到项目的 `.venv-sdk` 时，在项目根或子目录直接用 `py <script.py>`。脚本启动 Python 子进程时沿用 `sys.executable`。未加载项目绑定的会话在含 `.uproject` 的项目根用以下入口。

```powershell
python.exe UeAgentInterfaceCMD/tools/sdk_environment.py run -- <script.py>
```

SDK 与 CLI 共用预装环境，安装与卸载见 [CLI](#项目与安装)。`uai.connect_project()` 从当前目录向上发现项目。项目外可以显式传入项目文件或项目根。见 CMD `docs/PYTHON_SDK_AND_CLI.md`。

## 项目单命令 runner

仅在任务需要项目 runner 的机器收据时使用此入口；普通命令发现、查询和留存 Result 用 [CLI](cli.md)。
参数/输出文件是 runner 收据路径的要求，不是普通命令的前置步骤：

```powershell
python.exe scripts/ue/InvokeUaiCommand.py `
  --mode execute `
  --expected-command-id "<exact-command-name>" `
  --params-file "<task-temp-json>" `
  --output "<task-result-json>"
```

参数文件放本次 `tmp/<run-id>/`。首次使用或参数不明时查 `--help`，已有适用调用无需重复查询。
runner 的 search resolve 要求预期精确命令，未知名称的首次发现使用公开 `command_search`。
不手工建立连接配置、猜 endpoint 或调用静态打包的旧 CLI。
