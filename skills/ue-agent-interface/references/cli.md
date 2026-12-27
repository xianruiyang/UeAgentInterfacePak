# CLI：查询与单次命令

使用已安装的 `ueagentinterfacecmd`。适用于取得一次公开 Result 即可完成的查询或命令；
需要 workspace、operation、artifact 或 PIE 会话句柄时，按所属流程使用 [SDK](sdk-and-runners.md)。

## 发现与调用

已知命令和参数直接用。只搜索缺少的能力，将选中的原名合成一组查用法，保留相关参数与返回字段。

```powershell
ueagentinterfacecmd exec query.command.search --params-json '{"intent":"asset clone"}'
ueagentinterfacecmd exec query.command.usage --params-json '{"commands":["asset.object.clone"]}'
```

从 `command_search` 取精确命令名。`command_usage` 的紧凑输出给 SDK 示例及 `required_params` 名称和类型，CLI JSON 按名称填。参数、可选项和结构不明时离线查生成合同。

```powershell
ueagentinterfacecmd describe animation.sequence.pose.sample
ueagentinterfacecmd describe animation.sequence.pose.sample --parameter input --pointer /properties/time_point
```

先看短列表与 `variants`，需要分支时传 `--variant <variant_id>`。再按需用 `--parameter`、`--pointer` 缩到必填、类型、固定值及枚举。SDK 对应 `uai.describe_command(...)`。`schema_available: false` 时核对所选分支，领域语义查对应合同。

默认 stdout 紧凑展示 `ok/payload/error`，`[N]` 表示列表长度，表头对应各列。程序解析用 `--format json`，完整公开结果用 `--report` 保存为 JSON，二者不含 CLI 提示。先判 ok，再查状态和警告。按诊断路径和 expected 修正参数。复杂输入用 `--params-file` 或 `--params-stdin`，`cli_params_invalid` 指向连接 UE 前的 JSON 行列。

候选只对当前目标、图或引脚有效，复用返回的可读名。已知且参数接受的类路径或资产引用可直接使用。参数来源和退出码见 CMD `docs/PYTHON_SDK_AND_CLI.md`。

项目外、多个项目、独立部署或安装见[项目与安装](sdk-environment.md#项目与安装)。
