**English** · [简体中文](README.zh-CN.md)

# Connect Codex to UAI · UE 5.6.1

[Install the editor plugin and Python SDK](../docs/INSTALL.md) first. Run `ueagentinterfacecmd exec project.summary` in your project and confirm `ok: true` before asking an assistant to edit it. Python and CLI users can skip skill installation.

## Install the two included skills

- [ue-agent-interface](ue-agent-interface/SKILL.md) explains how to query the editor, edit drafts and check the result.
- [ue-essential-knowledge](ue-essential-knowledge/SKILL.md) covers level design, modeling, animation and other Unreal workflows.

From the root of the UAI package, copy both complete folders. This example uses the default Codex home and skips existing copies. Check that any existing copy belongs to the same release. Preserve your local changes before replacing a skill.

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

Open a new Codex session at your project root. If the SDK lives outside the project, give Codex the location of `UeAgentInterfaceCMD` so it can run scripts with `tools/sdk_environment.py run --`. The CLI is available by name in a new terminal.

Try a read-only request.

> Use the ue-agent-interface skill to identify the open project and list the lights in the current level. Leave the project unchanged.

## Optional reference library

A [recursive Git checkout](../docs/INSTALL.md) also provides `ue-kb` and its search tool `kbcli-knowledge-base`. These optional directories are separate from the two skills in the ZIP. Keep the versions pinned by the repository.

[Back to UAI](../README.md)
