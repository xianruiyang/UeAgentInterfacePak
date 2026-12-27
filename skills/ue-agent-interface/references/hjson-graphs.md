# 图与数组的补充规则

新增共用 [模板合入](hjson-create.md#新建与定位)。按图类型选一节。通常可省节点布局，若位置影响执行顺序，按执行意图排布。

## 材质图连线

- 保留 `entry` 的 `candidate`。`d.add(properties=…)` 直接给字段值，手改草稿写到 `properties.<组>.<字段>.value`。本地保存后以 `at={"root":o,"file":"graph.hjson","key":["nodes",节点键]}` 查 `want="rules"` 一次取属性和引脚。动态口先写声明再查 `inputs`、`outputs`，新增输出可能改变主输出名。
- 连线同蓝图，用 `d.add(row,key,links={"输入名":("源节点键","输出名")})`。已有节点含材质根填 `inputs.<输入名>.from={node:源键,pin:输出名}`，只接一条，`null` 断开。Custom 同时写 `custom_inputs`（不重名的字符串数组）、代码和接线。Custom 局部标识符用自定前缀，避开 HLSL 修饰符和内置名。编译出错直接改已有节点，按[逐包状态](hjson-recovery.md#提交与恢复)重交。
材质 `inherited` 表示沿用父级资源。材质函数的 `not_applicable` 不能证明使用方编译。

## 材质实例

同一着色只改参数，复用父材质。填线性 RGBA；参数和类型以草稿为准。多件各存草稿，再一起提交。

```python
parent = "/Engine/BasicShapes/BasicShapeMaterial.BasicShapeMaterial"  # UE 基础纯色
o = c.asset.open(at=实例包, create={"type":"材质实例","inputs":{"parent":parent}}).raise_for_error()
d = c.draft(o)
d.root["parameters"]["Color"].update(value=rgba, authored_override=True)
d.save()
```

## Niagara 发射器与模块

- 用 `c.asset.find(at={"folder":"/Niagara"},where={"kind":"NiagaraEmitter"})` 找发射器，按需换目录。`effect.hjson` 的 `emitters` 按实例名填 `{source: 已保存发射器路径, enabled: true}`。提交重开后，`stages` 和各阶段的 `modules` 都按键取值，遍历用 `.items()`。在 `["stages",阶段键,"modules"]` 用 `w.addable`，再用 `m=d.add(row)`，脚本路径自动带入。按需填 `m["index"]` 和 `m["inputs"]`。
- 模块的 `inputs` 查 `want="rules"`，按 `payload["items"]` 中的 `name` 取行。有 `entry` 才套模板，枚举看 `candidates`。草稿保存后能预查新增模块，`preview` 仅为预览。提交后用 `source="ue"` 读一组 `effective` 和 `source`，范围大用 `text`。模板、`stored`、`unverified` 都不能证明生效。删项用 `$delete: true`。渲染器条目提供 `type` 和 `bindings`，绑定写 `bindings.<绑定名>.from`，查 `rule.bindings`。
- 编译看系统提交回执的 `result.compile_status`，独立发射器的 `not_applicable` 不代表使用方。要验 Stack 时直接看 `uai.brief(c.content_graph.diagnostics(target=资产路径))` 的 `niagara_stack` 覆盖与诊断。只在缺证据时补查。

## 行为树与 EQS

黑板用 `rows=w.addable(o,["blackboard","blackboard_keys"],类型名列表)`，如 Bool、Object、Vector 或当前项目的自定义类型。`d=c.draft(o)` 后用 `d.add(row,键名)`，同类型复用模板。已有键可用 `where={"kind":"blackboard_key"}` 定位。

在 `graph.nodes` 查 `addable`，按模板的输入和输出名接线，勿按 In/Out 猜方向。行为树同级分支按 `pos.x` 从左到右排优先级。`graph.blackboard` 填黑板对象路径。
父节点 `d.add` 后 `d.save()`，直接在 `["graph","nodes",父键,"decorator"]` 或 `service` 查模板，EQS 的 Option 用 `test`。仍用 `d.add(row,键)`，挂接信息自动带入，父子可一批提交。
行为树节点可直接写 `property_changes=[{property_path:"BlackboardKey",value:{SelectedKeyName:"键名"}}]` 这样的局部改动，枚举填选项名。支持“值或黑板键”的字段，未绑定时可直接填布尔或数值，已有绑定时用 `{DefaultValue:值}` 只改后备值。已有属性见节点 `properties.properties` 的 `property_path` 和 `value`。

## StateTree

从目录创建候选的 `needs` 选择 `inputs.schema`。在 `["state_tree","items"]` 查顶层状态、颜色、绑定和全局节点，追加已存在的状态键查子状态、转移、任务和条件。查转移条件时从集合追加转移键。沿用模板中的 parent 和 placement。必需的输入绑定与节点同交。source、target 用项键，source_path、target_path 用相对于各自实例的字段路径，省去 `instance.`。属性函数在接收项后追加 `"properties",字段名` 查询，保留成对模板。

## PCG 图与生成

在 `graph.hjson` 的 `nodes` 查模板，`d.add(row,键)` 后 `d.save()`。对 `["nodes",键]` 查 `want="rules"`，一次取 `rule.fields` 和常用引脚 `rule.inputs`、`rule.outputs`。追加 `inputs` 或 `outputs` 查全名，再追加引脚名查 `allowed_types` 与多连能力。改设置后可重查，无需先提交空图。按 UE 编辑器直连，确认需要转换或过滤时 UAI 自动插入原生节点，重开按实际链路编辑。单连用 `links={输入名:(源键,输出名)}` 或 `inputs.<名>.from={node,pin}`，多连写 `from` 数组。结构沿 `value.fields` 或 `value.owned_object.properties` 填。生成组件与宿主根的 Mobility 要兼容。完整关卡里组件的 `rule.state.pcg` 是填写模板。绑定写 `state.pcg.graph.path`（图对象完整路径），现值读组件草稿。
编辑宿主输入后，关卡提交会等待符合原生自动重生条件的组件。只在需要主动重生时用 `c.editor.session("pcg_generation","pcg-component:"+组件对象路径,"policy:pcg-generation:generate/v1",{})`。用 `c.pcg.generated_spatial_data_read(地图对象路径,{},{})` 查状态和图输出。生成组件范围用 `c.world.scene_context(input={"targets":[宿主对象路径]})`，形状看视口。修改源输入，不编辑托管结果。实例或样条网格优先用已启用相应用途的材质或自有副本，避免 UE 自动改动外部材质。保存前核对脏资源。

## 动画蓝图

用 `create.inputs.skeleton` 绑定骨架。首次提交可同时编辑工厂生成的图。新增或修改节点时，沿 `properties → 类别 → 结构体 → value.fields` 填未暴露为引脚的设置。已暴露的引脚用 `inputs`。保留其他字段，按保存后的实际键用 `source="ue"` 核实。

## 有序数组与蒙太奇

带 `instance: "Entry…"` 的有序结构数组（如蒙太奇片段），编辑或重排原项时保留其 `instance`。新增项填业务字段，复制原项时去掉副本的 `instance`，提交重开后读取新标识。
