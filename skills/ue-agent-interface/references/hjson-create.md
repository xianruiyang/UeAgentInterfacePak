# 新建资产或成员

## 新建与定位

- `o=w.open(新包路径,"Blueprint",{"parent":"/Script/Engine.Actor"})`。用类名、类路径或 create.type，无输入省第三项。多类型或特殊工厂见[工厂与候选](#工厂与候选)。
- 先看已有成员。同处用 `rows=w.addable(o,键路径,names,file=文件名)` 一次查齐，唯一归属省 file。菜单名或符号名都行，忽略大小写和空格。`uai.brief(rows)` 合并同一候选，行首为原下标，all 表示整批。按原顺序取 row，不拿名称索引 entry。
- 同文件共用 `d=c.draft(o,row)`，`body=d.add(row,实例键,properties={"组":{"字段":值}})` 返回可修改项，字段自动包 value。键可省。改完 `d.save()`。不明处存一个代表项，查 `w.rules(o,键路径,file=文件名)["rule"]` 的 fields、properties 或 choices。只有歧义和特殊结构再展开。

## 材质实例

只换颜色或参数时，多份实例同一循环建好，再 `c.asset.apply(草稿目录列表)` 核对后引用。UE 基础纯色可用下例。其他父材质按实例 parameters 实际键写。

```python
parent = "/Engine/BasicShapes/BasicShapeMaterial.BasicShapeMaterial"
o = w.open(实例包, "材质实例", {"parent":parent})
d = c.draft(o)
d.root["parameters"]["Color"].update(value=rgba, authored_override=True)  # 线性 RGBA
d.save()
```

## 控件与布局

- 自绘素材先用 `importlib.util.find_spec("PIL")` 检查 Pillow。它是可选制图依赖，与 SDK、NumPy 分开，缺哪项补哪项。
- Widget Blueprint 是蓝图。控件在 `widgets.hjson`，同一容器 `key=["widgets"]` 用 `where.names` 查齐类型。复用同一 `d=c.draft(o,"widgets.hjson")`，每次 `v=d.add(row,实例名)`，按需设 `v["parent"]=父实例名`、`v["make_variable"]=True`。根用面板。实例键默认也作成员名，优先用带用途的名称，避免与继承属性重名。
- 每种控件和槽位存一个代表项。父容器决定槽位。合查用 `paths=[["widgets",a,"properties"],["widgets",b,"slot","properties"]]; print(uai.brief(w.rules(o,paths,file="widgets.hjson",save="props")))`。批量写好后 `d.save()`。控件变量查 `[f"Get {k} (Self)" for k in keys]`，核对输出键 k，事件查 `OnClicked (实例名)`。界面与图表一次提交。
- 交互与尺寸用 [PIE 批量合图](pie.md#开始运行查看继续)，多尺寸先合看状态变化，尺寸或细节存疑再看对应原图。要观察 Designer 时读[预览](preview-types.md#umg)。

## 蓝图声明和连线

按需要模型做选择的地方分脚本。**首轮**把现有场景、草稿、组件和图一起读，声明新成员后查依赖它们的候选。已知值接着写。下面以新 Actor 为例，按需取用。

```python
w = c.work("tmp/session")
o = w.open(pkg, "Blueprint", {"parent":"/Script/Engine.Actor"}, save="bp")
d = c.draft(o)
d.root["members"].update(declarations)    # {变量名:{"kind":"double"}}，无新增用 {}
d.save()
f = d.root["components"]
g = d.root["graphs"]["EventGraph"]["file"]
parts = c.draft(o,f).root["components"]
[root] = [k for k,v in parts.items() if not v.get("parent")]  # 单根时
print(root, uai.brief(c.draft(o,g)))
print(uai.brief(w.addable(o, ["components",root], classes, file=f, save="parts")))
print(uai.brief(w.addable(o, "nodes", names, file=g, save="nodes")))
```

- 只改类默认值或相对变换直接写组件。继承的原生组件在 `defaults.hjson` 的 `properties.<组>.<组件>.value.owned_object.properties`，用 `d.matches` 找。BeginPlay 的赋值不改变编辑器静态实例。外观只改色可批建[材质实例](#材质实例)，需要新着色逻辑再建图。
- 成员类型查 `w.rules(o,["members",变量名])`，结构体填 `{kind:"struct",class:结构体对象路径}`。新函数在 graphs 加 `Refresh:{kind:"function",file:"graphs/Refresh.hjson"}`，存根稿后用 `c.draft_file(o,文件名)` 新建 `{nodes:{}}`，UE 生成入口。
- **写入**按文件共用 d，复用 `w.read("parts")` 和 `w.read("nodes")` 原行。新父组件、控件或变量写入本地 `d.save()` 后即可查其子项、当前蓝图的 `Get 属性名 (Self)`、`事件名 (实例名)`、`函数名 (所属类)`。从引脚拖出用 `["nodes",源键,"outputs",引脚]`，先有有效连接和类型。保留 parent 和 select。布局可省。
- `d.add(row,键,values={"A":1},links={"B":("上游键","输出名")})`。按 inputs/outputs 和 connect 连执行线及必接输入。显式 `from:[{node:键,pin:名}]` 覆盖默认连线，多来源一次列全。K2 数值分量可填数组或完整具名对象，如 `[x,y,z]`、`{R:1,G:0,B:0,A:1}`。`wildcard` 同批连入明确类型的输出，按实际引脚解析，别按搜索名猜类型。同型只读引用可用 value，重开改自动生成的常量节点。`pins:inspect_after_creation` 查实际引脚，重载匹配实参。
- **提交和使用**　组件和图一起提交。无依赖冲突的包用 `c.asset.apply([o1,o2])`。逐包核实[保存与编译](hjson-workspace.md#资产编辑)，按实际键读回。成功后同脚本可接[放置和取景](level-edit.md#批量摆放)，`w.place` 可直接用已保存蓝图类名。若需修正，按 issues、related 集中处理。

[材质](hjson-graphs.md#材质图连线) · [Niagara](hjson-graphs.md#niagara-发射器与模块) · [动画图](hjson-graphs.md#动画蓝图) · [有序数组](hjson-graphs.md#有序数组与蒙太奇)

## 工厂与候选

- 同目录多类型用 `c.asset.find(at={"folder":folder},want="addable",where={"names":names})`。按 needs 补 create.inputs 后 `c.asset.open(at=新包路径,create=create)`。复制与特殊类型见[专用入口](project-and-import.md#特殊创建)。
- 拿不准词序用辨识度高的名词或 `c.asset.find(at=位置,want="addable",text=词,template=True)`。choose 或 options 选完整 into/entry 或回传 `{"name":名称,"select":所选条件}`。miss.options 是重查建议。模板键可带 #2，不复制读回节点。跨资产相同上下文用 `c.draft(o,row["into"]["file"])`。数组或多键按 into/entry 写。
- 组件、控件、槽、动画图、PCG、Sound Cue、Actor 用 properties.组.字段.value，变形器图用 settings。普通反射结构体可直接填要改的成员，读回按实际 fields。外部引用查 `w.check(c.asset.registry_record(target=包名))["assets"]` 的 class_path 与 object_path。省略保留，显式关闭、清零、清空、解除可空引用用 false、0、""、null。
