# 新建资产或成员

## 新建与定位

- `w=c.work()`。新建用 `o=w.open(新包路径,"Blueprint",{"parent":"/Script/Engine.Actor"})`，无输入省略末项。类名、类路径或 `create.type` 都可用。同目录多种类型用 `c.asset.find(at={"folder":folder},want="addable",where={"names":names})`，按 `needs` 补所选 `create.inputs` 后用 `c.asset.open(at=新包路径,create=create)`。
- 同处多项用 `rows=w.addable(o,键路径,names,file=文件名)`，入口文件省略 file。每项是名称或 `{"name":名称,"select":所选项}`。对应 `asset.find` 的 `want="addable",where={"names":names}`，按序收齐各页。模糊查询用 `text=词,template=True`。
- 先看草稿已有成员，包含工厂默认生成的事件和根组件。需要新增的再按名成组查。`choose` 需消歧，`options/miss` 只供参考，按 `query` 补未决项。`pending`、复制或特殊工厂见[专用入口](project-and-import.md#特殊创建)。
- 单成员用 `d=c.draft(o,row)`、`body=d.add(row,key,properties={"组":{"字段":值}})`。字段直接给值，SDK 自动包一层 `value`。省略 key 用建议键。跨资产同上下文用 `c.draft(o,row["into"]["file"])`。同文件共用 d，改 body 后 `d.save()`。数组或多键按 `into/entry` 写。复用新增模板，不整条复制读回节点。
- 蓝图组件、控件和槽位、动画图、PCG、Sound Cue、关卡 Actor 及组件用 `properties.<组>.<字段>.value`，变形器图用 `settings`。新增与修改同写法。未知字段先保存本地代表项，用 `want="rules"` 查具体路径。已知结构体成员可直接追加 `value,fields,成员名`，枚举取 `rule.choices`。未知组才看 `rule.fields`。原型值以提交后 UE 读回为准。
- 外部引用不明确时，用 `c.asset.registry_record(target=包名).raise_for_error().payload["assets"]` 核对 `class_path` 和 `object_path`，保留已有对象名。只填有意指定的字段，保留候选选择。关闭、清零、清空文本、解除可空引用用 `false`、`0`、`""`、`null`。

## 控件与布局

- Widget Blueprint 是蓝图。控件在 `widgets.hjson`，同一容器 `key=["widgets"]` 用 `where.names` 查齐类型。复用同一 `d=c.draft(o,"widgets.hjson")`，每次 `v=d.add(row,实例名)`，按需设 `v["parent"]=父实例名`、`v["make_variable"]=True`。根用面板。实例键默认也作成员名，优先用带用途的名称，避免与继承属性重名。
- 先保存本地代表项，合查 `["widgets",实例名,"properties"]` 与 `["widgets",实例名,"slot","properties"]` 的规则。父容器决定槽位。同类批量写好后 `d.save()`，可直接按下节查新控件的变量和事件，界面与图表一次提交。
- 交互与尺寸用 [PIE 批量合图](pie.md#开始运行查看继续)，多次运行的回执可一起传给 `uai.video.encode`。要观察 Designer 时读[预览](preview-types.md#umg)。

## 蓝图声明和连线

- 固定外观、相对变换和组件参数优先写类默认值，放进关卡即可见。蓝图自建组件查 `components.hjson`，原生继承组件查 `defaults.hjson` 的 `properties.<组>.<组件>.value.owned_object.properties`，用 `d.matches` 定位。需在运行中变化的部分再接事件。只在 BeginPlay 赋的值不会出现在编辑器静态实例上。
- 用 `d=c.draft(o)`，变量可直接写 `d.root["members"][变量名]={"kind":类型}`，如 bool、int。结构体用 `{kind:"struct",class:结构体对象路径}`。查类型和路径用 `["members",变量名]` 的 `rules`。新函数在 `graphs` 下写 `Refresh: {kind:"function",file:"graphs/Refresh.hjson"}`，保存后用 `c.draft_file(o,文件名)` 创建 `{nodes:{}}`，UE 生成入口。键、文件名和连线来源同步。
- 同一上下文一次查齐并复用。组件用 `["components",父组件键]` 并保留 parent。图节点可填 UE 菜单原名，成员用 `Get 属性名`，控件事件用 `事件名 (实例名)`，同名函数用 `函数名 (所属类)`。保留模板的 select，歧义看 choose。

```python
rows = w.addable(o, "nodes", names, file=graph_file)
print(uai.brief(rows))  # * 表示必须接线
if rows and all("entry" in x for x in rows):
    d = c.draft(o, rows[0])
    for x in rows: d.add(x)  # 可一起传 values={"A":1}, links={"B":("上游键","输出名")}
    d.save()  # 补完本图连线后保存
```

- 只写 `entry`。新增节点键供本次连线，重开按实际函数、引脚和连线定位，键可能重命名。用 `inputs/outputs` 的实际引脚名。输入填 `{from:[{node:上游键,pin:输出名}]}`（含执行线）或 `{value:值}`。K2 向量引脚用 `"X,Y,Z"` 文本。`connect` 中的输入必须接线。支持同型常量的只读引用可填 `value`，UAI 自动接线，重开后改常量节点。`pins:inspect_after_creation` 需查看创建后的引脚。重载要匹配实参类型，无排版要求时省略坐标。
- 查某个对象的成员时，本地 `d.save()` 后将上面 pos 的 key 换成 `["nodes",源节点键,"outputs",输出名]` 再查。同样适用于控件和动画蓝图。拖出引脚的来源只作默认连线。同一输入显式写 `from` 时用所列来源，多来源一次列全。
- 无依赖冲突时 `c.asset.apply([o1,o2])`，逐包核对[编译及读回](hjson-workspace.md#资产编辑)，保存成功后再引用。失败读 `payload.issues` 的定位、选项和 `related`，同图一起修。背景查询允许未完成节点，拖出引脚查询需要有效连线和类型。

[材质](hjson-graphs.md#材质图连线) · [Niagara](hjson-graphs.md#niagara-发射器与模块) · [动画图](hjson-graphs.md#动画蓝图) · [有序数组](hjson-graphs.md#有序数组与蒙太奇)
