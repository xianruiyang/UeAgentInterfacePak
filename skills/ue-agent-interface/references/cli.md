# CLI 查询与单次命令

要继续用草稿、会话或文件句柄时用 [SDK](sdk-and-runners.md)。

## 发现与调用

已知直接调。未知用 `c.query.command_search(intent)`，从 `payload["commands"]` 取原名合查 `c.query.command_usage(names)`。按示例调用或 `c.execute(原名,参数字典)`。参数结构用 `ueagentinterfacecmd describe 指令名`。

```powershell
ueagentinterfacecmd exec query.command.search --params-json '{"intent":"asset clone"}'
```

大参数用 `--params-file` 或 `--params-stdin`。核对 `ok/payload/error` 及警告。`--format json` 供程序读，`--report` 留完整公开回执。

## 本地参数结构

```powershell
ueagentinterfacecmd describe animation.sequence.pose.sample
ueagentinterfacecmd describe animation.sequence.pose.sample --parameter input --pointer /properties/time_point
```

SDK 对应 `uai.describe_command(...)`。先读 `variants`，多分支用 `--variant <variant_id>`，再按字段取类型、固定值和枚举。`schema_available: false` 时核对分支。`cli_params_invalid` 指向连接前的 JSON 行列。参数来源和退出码见 CMD `docs/PYTHON_SDK_AND_CLI.md`。项目外、多个项目、独立部署或安装见[项目与安装](sdk-environment.md#项目与安装)。
