# 图与数组的补充规则

新增共用 [模板合入](hjson-create.md#新建与定位)。按图类型选一节。通常可省节点布局，若位置影响执行顺序，按执行意图排布。

## 材质图连线

新建 `o=w.open(包名,"Material")`，入口 `m=c.draft(o)`。已有的根节点和属性按草稿原键改，改属性填 `m.root["properties"][组][字段]["value"]`。新节点与连线一次提交。布局可省，需排布时直接给节点填 `x,y` 整数。

```python
f = "graph.hjson"
d = c.draft(o, f)
rows = w.addable(o, "nodes", names, file=f)
# entry 用于写入。看行上的 inputs 和 outputs 选择初始端口。
print(uai.brief(rows))
node = d.add(rows[i], key, properties={group:{field:value}}, links={pin:(src,out)})
d.root["nodes"]["Material"]["inputs"][output]["from"] = {"node":key,"pin":port}
d.save()
m.save()
print(uai.brief(w.check(c.asset.apply([o]))))
```

- 输入只接一条，`null` 断开。输出取该节点返回的名字，单输出也可能有专名。Custom 用 `node["custom_inputs"]` 声明不重名的字符串列表，名字与 Code、输入连线一致。局部标识符避开 HLSL 内置名。函数、缺少引脚提示或改过动态口时查草稿规则。
- 不清楚组名、默认值或引脚时先 `d.save()`，同批按节点取 `uai.brief(w.rules(o,["nodes",key],file=f))`。保留 candidate。编译看 `readback[].result.compile_status`，重开按实际键核对，`inherited` 沿用父资源，函数 `not_applicable` 不能证明使用方编译。错误时改原稿[续交](hjson-recovery.md#提交与恢复)。
- 成品用[单资产预览](asset-preview.md#打开与收尾)直接拍摄。多机位共用一个会话，无需为此另建场景。

## 材质实例

[批量改色和调参](hjson-create.md#材质实例)

## Niagara 选材与返修

已知目标和改法时直接看[发射器与模块](#niagara-发射器与模块)或[材质实例](hjson-create.md#材质实例)。选表现方式或找课程示例时看[知识来源](verification-and-knowledge.md#知识来源)。查当前项目时按问题选入口。

- **能借哪部分**　用 `c.asset.find` 在相关目录找候选，[缩略图](asset-browser.md)筛外形。可用 `c.asset.relations(对象路径, input={"direction":"both","relation_kinds":["hard","soft"]})` 缩小范围，再从调用方组件、System 实例、Renderer 绑定和材质槽查实际用途。按证据指出能借的部分、可调项和未核实的依赖。只改当前效果时，核对[复制](project-and-import.md#特殊创建)后仍共享的依赖。缺合适素材可自制所需网格或通道图，再用[外部导入](project-and-import.md#项目设置与外部来源)。
- **改了没反应**　从实际 Renderer 的 `bindings` 反查属性。在模块行或具体绑定的 `at` 用 `c.asset.find(at=位置,want="relations")`，按 `items[].via` 的 `reads`、`writes` 和实例键追读写。保留 `unexamined`，静态关系只提示可能路径。结合阶段顺序和[当前生效分支](hjson-recovery.md#核实字段)，查后写覆盖、组件传参、材质实例与最终接线。只查到草稿时不要断言运行值。
- **改了但观感不对**　单资产看[预览](asset-preview.md)，沿途事件用适用的 [Continuous](preview-capture.md#选择时间推进方式) 并核对实际模拟年龄。依赖游戏输入时遵守 [PIE 边界](../SKILL.md#共用边界)。复用已有原帧[同步对照](video.md#录制-mp4-和同步对照)，看差异出现前后和需要保留的部分。关掉驱动发射器可能连带改变下游，不能据此把画面差异全归给它的绘制。

## Niagara 发射器与模块

- 新建 `o=w.open(包名,"NiagaraSystem")`。用 `w.check(c.asset.find(at={"folder":目录},where={"kind":"NiagaraEmitter"},text=词))` 从工程或 `/Niagara` 找源，取 `items[].at.root`。`d=c.draft(o,"effect.hjson")`，写 `d.root["emitters"][实例名]={"source":源路径,"enabled":True}`。保存、提交后重开。按实例、阶段和模块键定位，`stages`、`modules` 都是字典。
- 同一文件复用 `d`。新增用 `k=["stages",阶段键,"modules"]`、`rows=w.addable(o,k,names,file="effect.hjson")`、`m=d.add(row)`。候选含目标路径，换实例或阶段要在新位置查。已有模块直接取 `m=d.root["stages"][阶段键]["modules"][模块键]`。改值只填所需输入，删除用 `$delete:true`。

先从同一份 `d.root` 取所需阶段、模块与渲染器键，边查边组装一批。无依赖的包合并提交。结构确定后把同类输入的查询放进同一脚本，按返回键和可见条件写。无需逐层打印实例、逐个试名。

```python
# 在 d.save() 之后。targets 为实际 (阶段键, 模块键) 的非空列表，wanted 为所需名称集合，未知时用空集
paths = [["stages", st, "modules", mod, "inputs"] for st, mod in targets]
for pair, q in zip(targets, w.rules(o, paths, file="effect.hjson", all_pages=True)):
    fields = {r["name"]:r for r in q["items"]}
    selected = [r for n, r in fields.items() if n in wanted]
    print(pair, uai.brief(selected) if selected else list(fields))
```

单条也可 `uai.brief(fields[n])`。原名含空格和命名空间。`entry` 给出填法，`visible` 或 `editable` 为 false 时按条件和 `candidates` 修改开关、保存草稿后再查。提交后对关键位置合查 `source="ue"`，读 `effective` 与 `source`。草稿、存值或未验证结果不能证明生效。

渲染器在 `emitters/实例名/renderers/键`（独立发射器从 renderers 开始）。查该键下 `properties` 得 `rule["fields"]`，它是 **组名 → 原字段名列表**。用 `uai.brief(q)` 看组内字段。材质等资源槽新旧同写 `properties.<组>.<字段>.value`，核实材质用途。粒子属性走 `rule.bindings`，写 `bindings.<绑定名>.from`。

系统编译看 `readback[].result.compile_status`，独立发射器的 `not_applicable` 不证明使用方。验 Stack 看 `uai.brief(c.content_graph.diagnostics(target=资产路径))` 中的 `niagara_stack`。按实际触发方式用[预览](asset-preview.md)或 [PIE](pie.md) 观察，定位不生效见[选材与返修](#niagara-选材与返修)。

## 行为树与 EQS

黑板用 `rows=w.addable(o,["blackboard","blackboard_keys"],类型名列表)`，如 Bool、Object、Vector 或当前项目的自定义类型。`d=c.draft(o)` 后用 `d.add(row,键名)`，同类型复用模板。已有键可用 `where={"kind":"blackboard_key"}` 定位。

在 `graph.nodes` 查 `addable`，按模板的输入和输出名接线，勿按 In/Out 猜方向。行为树同级分支按 `pos.x` 从左到右排优先级。`graph.blackboard` 填黑板对象路径。
父节点 `d.add` 后 `d.save()`，直接在 `["graph","nodes",父键,"decorator"]` 或 `service` 查模板，EQS 的 Option 用 `test`。仍用 `d.add(row,键)`，挂接信息自动带入，父子可一批提交。
行为树节点可直接写 `property_changes=[{property_path:"BlackboardKey",value:{SelectedKeyName:"键名"}}]` 这样的局部改动，枚举填选项名。支持“值或黑板键”的字段，未绑定时可直接填布尔或数值，已有绑定时用 `{DefaultValue:值}` 只改后备值。已有属性见节点 `properties.properties` 的 `property_path` 和 `value`。

## StateTree

从目录创建候选的 `needs` 选择 `inputs.schema`。在 `["state_tree","items"]` 查顶层状态、颜色、绑定和全局节点，追加已存在的状态键查子状态、转移、任务和条件。查转移条件时从集合追加转移键。沿用模板中的 parent 和 placement。必需的输入绑定与节点同交。source、target 用项键，source_path、target_path 用相对于各自实例的字段路径，省去 `instance.`。属性函数在接收项后追加 `"properties",字段名` 查询，保留成对模板。

## PCG 图与生成

同一脚本用 `w.addable(o,"nodes",names,file="graph.hjson")` 批查、`d.add(row,键)`、`d.save()`。每种节点选一个键，`q={k:w.rules(o,["nodes",k],file="graph.hjson") for k in keys}`，只打印 `uai.brief(q)` 看字段和端口。追加 `"properties",组名` 查原型，按需读原值。细查引脚追加 inputs/outputs、引脚名，改设置后可直接重查。

- 结构沿 `value.fields` 或 `value.owned_object.properties`。单连用 `links={输入名:(源键,输出名)}` 或 `inputs.<名>.from={node,pin}`，多连用 from 数组。按编辑器直连，UAI 按需插入原生转换或过滤节点，重开核实实际链路。
- [宿主](level-edit.md#直接编辑分片)的根与生成组件 Mobility 要兼容。完整关卡的组件 `rule.state.pcg` 给模板，绑定填 `state.pcg.graph.path` 图对象完整路径。实例或样条网格用启用对应用途的材质或自有副本，检查 dirty，避免改动外部材质。已有网格满足要求可直接引用。仅自建网格才查[生成独立网格](scene-modeling.md#基础体)。
- 编辑输入，关卡提交会等符合条件的原生自动重生。仅需主动触发时用 `c.editor.session("pcg_generation","pcg-component:"+组件对象路径,"policy:pcg-generation:generate/v1",{})`。用 `c.pcg.generated_spatial_data_read(地图对象路径,{},{})` 查图输出。取该 `component_path.rsplit(".",1)[0]` 作宿主路径，用 `c.world.scene_context(input={"targets":[宿主路径]})` 查几何。逐种输入在同一循环留读回、取景、汇总数量和范围差，再合看。先验边界和常规输入，改动稳定后批量验收。分别统计采样点、实例与组件。只改输入。

## 动画蓝图

用 `create.inputs.skeleton` 绑定骨架。首次提交可同时编辑工厂生成的图。新增或修改节点时，沿 `properties → 类别 → 结构体 → value.fields` 填未暴露为引脚的设置。已暴露的引脚用 `inputs`。保留其他字段，按保存后的实际键用 `source="ue"` 核实。

## 有序数组与蒙太奇

带 `instance: "Entry…"` 的有序结构数组（如蒙太奇片段），编辑或重排原项时保留其 `instance`。新增项填业务字段，复制原项时去掉副本的 `instance`，提交重开后读取新标识。
