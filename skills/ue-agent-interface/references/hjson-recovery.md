# HJSON 核实与恢复

## 核实字段

- 零命中看 `miss.reason`。范围过窄用 `wider_at`，空页看 `last_page`，过滤不符看 `seen_kinds`。命中用 `at=hit`，保留完整 `root/file/key`。属性可从根查 `where={"kind":"field","category":分组名}`。
- 查具体字段的合法值、单位、编辑条件或容器元素，用 `want="rules"`。查依赖、挂接或同名实例时，用 `want="relations"` 或 `where.links`。按返回的图、父级与端点消歧，保留确切业务键。显式 `source="ue"` 读 UE 当前对象，`source="draft"` 读选定草稿。受开关或上游输入影响时，查看 `condition`、`depends_on`、`enabled` 和值的来源。只在意图需要时一并修改依赖。查询有 `unexamined` 时保留未查范围。
- 独立观察 UE 原生属性时，用 `client.content_graph.compound(target, input={"section": "properties", "options": {"owners": [owner], "fields": [field], "include_presence": True}})`。结果在 `payload["sections"]`。图的引脚接口、原生成员和关系也可按实际范围选择单节。编译状态与告警使用 `content_graph.diagnostics`。

## 提交与恢复

蓝图草稿里选错节点时，先在该图的 `["nodes"]` 查 `want="addable", template=True`，用返回的 `entry` 和选择项修正。若需从一个已保存且类型未改的引脚查候选，草稿中的错误妨碍查询时用 `source="ue"` 查该引脚。新增引脚或类型依赖本次修改时，要先修正草稿才能确定引脚菜单。

用 `client.asset.apply([opened])`，需要预检才传 `mode="check"`。逐骨草稿可能触发整窗求解，局部调整见[逐骨制作](motion-hjson.md#逐骨制作)。看 `status` 和 `issues`，先看 `related`，再按文件、键及 `expected/actual/choices/fix` 修正原稿。`asset.open(at=draft)` 合并外部修改。即使成功也可能提示冲突，按提示下标从 `w.notices` 或原回执核对 `opened/current/desired`。保留草稿值时把 `at` 和已查的 `current` 传给 `resolve`，UE 值变化后重新确认。

若回执含 `effects`，`expected` 表示预期，`saved` 表示已保存。受条件限制的字段即使保存也可能未启用。按目标核对 `enabled` 与 `effective_source`，缺少证据时按该项的 `at` 查实际值或查看成品。跨版本合并时保留冲突位置和作者修改，按实际类型、单位和条件修正。

部分提交依据逐资产、逐范围状态处理，已经保存的原生动作只核实一次。若返回 `draft_refresh_pending` 且确认原生已保存，解除占用后打开同一草稿补发布。继续只读受影响的业务文件，其他草稿保留各自的编辑状态。编译、保存、重载或原生归一化按领域结果判断，作者文件自身不能证明应用成功。只补当前作品需要的读回，见[验证与知识](verification-and-knowledge.md)。

遇到重构前生成的目录，先保留草稿与已有回执。需要恢复时按本项目开发版的兼容合同确认实际工作区格式和保存状态。默认从新入口开始新的编辑任务。

## 仅保存既有资源

后续 Editor 操作留下 dirty 资源时，用 `editor.save_resources` 保存指定资源。`resource_refs` 使用持久资产的包或对象路径，也可取 `editor.dirty_resources` 返回的引用。检查逐项 `status`、失败项 `reason` 与 `remaining_dirty_resources`，只补保存仍待处理的资源。需要关闭 Editor 时使用正式生命周期 runner。
