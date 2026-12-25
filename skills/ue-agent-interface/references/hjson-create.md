# 新建资产或成员

## 新建与定位

- **新资产**　在目标目录查 `r=c.asset.find(at={"folder":folder},want="addable",template=True,where={"kind":kind}).raise_for_error().payload`。模糊查用 `text`。若无下一页且唯一匹配，直接在同一次调用取 `create=r["items"][0]["create"]`，按 `needs` 补输入，再 `o=c.asset.open(at=新包路径,create=create).raise_for_error()`。如 `kind="Blueprint"`、Actor 父类用 `create["inputs"]={"parent":"/Script/Engine.Actor"}`。多项看 `select`，不猜工厂名。
- **新增成员**　对目标图、引脚、父级或集合查 `want="addable",template=True`。唯一时用 `d=c.draft(o,item)` 按 `into` 定位，将 `entry` 合入 `d.value` 并 `d.save()`。查询不占名。遇 `select_owner` 选实际归属。重名仍有歧义才取 `choose` 一项原样填入 `select`，声明含 `candidate` 时用 `candidate.select`。
- 默认内容可直接 `c.asset.apply([o])` 提交。确认 `status="applied"` 后再引用新包。见[资产编辑](hjson-workspace.md#资产编辑)。仅 `pending`、复制或特殊工厂查[专用入口](project-and-import.md#特殊创建)。

## Niagara 发射器与模块

`asset.open` 返回的 `effect.hjson` 中，`emitters` 按实例名添加 `{source: 已保存发射器路径, enabled: true}`，提交并重开后按顶层 `stages` 的完整键定位。在 `modules` 新增 `{script: 模块脚本资产路径, index: 顺序}`。菜单显示名用于查询，`script` 填实际路径。提交后在 `inputs` 查 `want="rules"`。删除用 `$delete: true`。
读回的 `compile_scripts` 是受检脚本数。独立发射器的 `not_applicable` 不能证明使用方编译。

## 蓝图声明和连线

- 已知变量和函数结构可在打开后直接写。`d=c.draft(o)` 取入口，`d.root["members"][变量名]={"kind":类型}`，如 bool、int。其他类型及类型路径在 `["members",变量名]` 查 `rules`。需要声明示例时才从根查 `want="addable",template=True`。
- 新函数在 `graphs` 下写 `Refresh: {kind: "function", file: "graphs/Refresh.hjson"}`，`d.save()` 后用 `c.draft_file(o,文件名)` 创建对应新文件，内容为 `{nodes: {}}`。UE 自动生成入口。同步函数键、文件名和连线来源。
- 在新图的 `["nodes"]` 查原生候选，把 `entry` 合入该集合。首个执行节点加 `inputs: {execute: {from: [{node: "Refresh", pin: "then"}]}}`。其他输入写 `{value: 实际值}` 或 `{from: [...]}`，省略只读的 `kind`、`outputs`。组件在入口指定的组件文件、`["components", 父组件键]` 下查候选，保留其 `parent`。
- 新增节点可省略坐标。声明和连线一次 `c.asset.apply([o])` 提交，确认 `status="applied"` 和[编译状态](hjson-workspace.md#资产编辑)。

## 材质图连线

材质图的 `inputs.<输入名>.from` 是单个 `{node: 源节点键, pin: 源输出名}` 对象。Custom 的 `custom_inputs` 名称、代码和对应接线一起提交。预检看 `warnings`，`checked` 只表示预检完成，正式提交后再查编译状态和实际画面。
材质 `inherited` 表示沿用父级资源。材质函数的 `not_applicable` 不能证明使用方编译。

## 动画蓝图

用 `create.inputs.skeleton` 绑定骨架。首次提交可同时编辑工厂生成的图。重开后按实际节点键，沿 `properties → 类别 → 结构体 → value.fields` 修改未暴露为引脚的骨骼、引用等设置。已暴露的引脚仍用 `inputs`。保留其他字段，用 `source="ue"` 核实保存值。

## 有序数组与蒙太奇

带 `instance: "Entry…"` 的有序结构数组（如蒙太奇片段），编辑或重排原项时保留其 `instance`。新增项填业务字段，复制原项时去掉副本的 `instance`，提交重开后读取新标识。
