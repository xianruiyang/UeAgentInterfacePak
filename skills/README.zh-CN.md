[English](README.md) · **简体中文**

# 在 Codex 中使用 UAI · UE 5.9.0

先[安装插件和 Python SDK](../docs/INSTALL.zh-CN.md)，在项目内运行 `ueagentinterfacecmd exec project.summary`，确认返回 `ok: true`。只使用 Python 或 CLI 时可跳过 skill 安装。

## 安装两项随包提供的 skill

- [ue-agent-interface](ue-agent-interface/SKILL.md) 指导模型查询编辑器、编辑草稿和核对成品。
- [ue-essential-knowledge](ue-essential-knowledge/SKILL.md) 提供关卡设计、建模、动画等 UE 制作知识。

在 UAI 源码包根目录运行以下命令，复制两个完整目录。示例使用 Codex 默认位置，遇到已有目录会跳过。请确认已安装的副本与所选发行版匹配，替换前保留自己的修改。

```powershell
$Skills = Join-Path $HOME '.codex\skills'
New-Item -ItemType Directory -Force -Path $Skills | Out-Null
foreach ($Name in 'ue-agent-interface', 'ue-essential-knowledge') {
    $Destination = Join-Path $Skills $Name
    if (Test-Path -LiteralPath $Destination) {
        Write-Warning "Already installed. Check the version in $Destination"
        continue
    }
    Copy-Item -LiteralPath ".\skills\$Name" -Destination $Destination -Recurse
}
```

在项目根目录新开 Codex 会话。若 SDK 装在项目外，把 `UeAgentInterfaceCMD` 的实际位置告诉 Codex，方便它通过 `tools/sdk_environment.py run --` 运行脚本。新开终端后可以直接调用 CLI。

可先给出一条只读请求。

> 使用 ue-agent-interface 查看当前项目，列出当前关卡中的灯光，保持项目内容不变。

## 可选知识库

[递归克隆 Git 仓库](../docs/INSTALL.zh-CN.md)还可取得 `ue-kb` 和检索工具 `kbcli-knowledge-base`。这两个可选目录由 Git 版本单独提供，下载 ZIP 已包含上面的两项常用 skill。使用知识库时沿用仓库固定的版本。

[返回 UAI 首页](../README.zh-CN.md)
