# 场景制作

本页维护通过 UAI 将场景设计落实到 UE 对象、组织和公开操作的方式。布局、构造和可见关系通常在 Editor 状态下处理；
需要运行证据时仍遵守 [PIE 启动边界](../SKILL.md#先选择工作路径)，静态复核不自动授权试玩。

## 与 UE 基础知识的分工

[场景设计与制作阶段](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md)维护概念、功能空间、阶段职责及 UE 与外部软件的分工。
房区怎样接入路线见[关卡布局与玩家引导](../../ue-essential-knowledge/references/07-world-level-rendering/level-layout-and-player-guidance.md)，尺寸、碰撞与接边见[白盒与通行](../../ue-essential-knowledge/references/07-world-level-rendering/blockout-and-traversal.md)。
光照和视口问题从[关卡知识入口](../../ue-essential-knowledge/references/07-world-level-rendering/index.md)选读，角色控制、检查点与存档见[游戏框架与状态](../../ue-essential-knowledge/references/10-gameplay-framework/index.md)。
空间坐标、脚点、边界和净空的推理按需使用当前环境可用的 `understand-space`。
这里只维护实际执行方式，不复制设计原理，也不把知识阅读或新文档设为每次操作的前置阶段。

## 从空间设计到UE搭建

从[设计链](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#从背景到具体场景的设计链)取得本轮功能空间的用途、使用者或设备、与邻层邻区的实际接点。制作脚本按各输入的本义取数。路线站点确定经过的位置，高程线给出标高，房名和网格标签用于定位；这些信息单独不足以推出楼板轮廓、梯段、平台、墙或门的位置。将已定轮廓、完成面和接点按 SVG 单位、原点和轴向转换到 UE。具体场景搭建承接美术白盒已定的关系，需调整时按[阶段衔接](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#阶段衔接与回流)回到对应来源。原画透视或截图像素不足以确定实际尺寸。

### 选择制作单位并保留阶段身份

按[阶段归属与制作单位](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#阶段内容的归属与替代)确定对象边界。Actor `folder_path` 统一采用“场景内容根/阶段/可选多级子目录”；每个场景内容Actor都须在一个阶段文件夹下面，阶段内层级按实际需要安排。导入到工具默认位置的正式内容归入此结构；标签仅辅助查询，不替代文件夹归属。灯光、机关及共享玩法也在所属阶段内分组，不在场景根下另设绕过阶段的分类。需要独立替换的墙、地坪、屋面或陈设保留分别定位的对象身份，组件跟随所属Actor，不能等退场时再从整区网格猜归属。阶段切换用下节现有入口组合，不为分类先启动Data Layer或子关卡开发。

按[制作单位](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#制作单位与ue外部软件的分工)选择实际写入对象：布局编辑Level Actor及组件，部件内容编辑网格或材质资产，整体行为或复用组合编辑相应Blueprint/组件。需要随角色或机构运动的装备沿真实组件、父对象和socket建立挂接，使用当前导出及所属公开入口；文件夹分组不承担装配关系。

从当前场景、选择、阶段文件夹和必要查询确定本次替换范围，最终落到具体导出对象身份；名称token可以辅助查找，不能证明完整退场集合。包含邻区或其他容器中实际被替代的内容，保留仍有用途的基础与独立玩法。按[资产替换与引用承接](#资产替换与引用承接)完成退场后再审阅新状态；尚不能定位的旧面保持未知。仅在跨轮、协作或复杂任务确需恢复时沿已有记录保留必要信息，不把另写替换表、账本或审批作为普通操作前提。

处理历史混合聚合时，先判断能否按完整职责退出、将需保留构件接收到当前阶段，或使用已有局部编辑能力；不要默认连续布尔切除。每步写入的partial、未知结果或语义不一致先按公开恢复与诊断处理，再判断依赖动作，不从顶层ok推定已完成全部意图。只有当前替换确需的部分进入处理范围，不能为追求规整自动拆改全场。

### 阶段隐藏、停用与恢复

复用Level的HJSON workspace，不新增阶段指令、统一停用字段或整区容器。按当前区域的替换关系定位Actor及组件；留作旧阶段备份的对象保留原归属，继续使用的玩法或构件则保持实例身份、修改 `folder_path` 迁入接收阶段，保留恢复所需原归属后再处理旧阶段，不动未涉及的集合行。迁移文件夹不改变显示、碰撞或行为。只作临时显示对照可用 `asset.open(at=地图包, profile_id="scene_editing")`；涉及碰撞、导航或其他完整属性时使用 `llm_authoring`，不能向精简profile硬补字段。

1. 从当前导出保留实际要改的Actor/组件身份、字段原值及预期退场值，供本次操作与恢复使用；需要跨轮或协作恢复时才写入已有记录。碰撞保留原配置，包含继承标志、profile、启用状态、对象类型和通道响应，承接原生归一化可能联动的值。无需复制全图或另建通用状态系统。新阶段创建需要先刷新时，保留这个中间状态，不把重叠画面作为完成证据。
2. 静态白盒退出显示用Actor `bHidden` 和各相关组件 `bVisible` / `bHiddenInGame`；退出碰撞用原生 `BodyInstance` 的无碰撞配置。StaticMeshComponent还须在同批明确 `bUseDefaultCollision=false`，否则网格资产默认碰撞仍可能覆盖实例设置。重叠与阴影分别处理；旧照明、导航贡献及烘焙残留按其实际owner处理，不由隐藏网格推定已清除。字段、碰撞profile及恢复方式见CMD `t26_level_world_domain.md` 的阶段操作节，保留原导出的类型与无关值。
3. 行为型Actor按其现有Blueprint/组件/玩法生命周期停用；`bStartWithTickEnabled`、`bAutoActivate`只是初始化配置，不能证明当前行为已停止。没有已支持的停用方式时明确该对象仍活动，不能将静态白盒配方外推到AI、音频、Niagara、机关或计时器，也不使用休眠旧指令绕过。
4. 同范围改动合批导入，消费警告、`workspace_refresh` 与必要读回；顶层成功但存在相关 `readback_mismatch` 时，按实际值定位原因，不能宣布已停用。状态字段证明配置，针对旧专用碰撞的静态查询证明该查询范围已退出；运行行为和实际画面各需对应证据，不因此自动启动PIE或全面重测。
5. 恢复时用已刷新或重新导出的当前workspace，对仍是同一身份的对象恢复此前保留的原值，并处理同范围当前替代件；保留期间新增Actor和无关编辑。当前值已被其他工作修改时，按实际意图合并，不回灌旧整图workspace、不一律恢复为可见/有碰撞。删除后重建会产生新身份，应走资产替换及引用处理，不能称为原实例恢复。

以上保留对象的方式不卸载地图、不释放资源或排除打包。实际区域加载沿下文公开入口处理，其阶段分工见[加载边界与性能组织](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#加载边界与性能组织)；不把旧阶段隐藏配置当成运行时流送实现。

### 把设计约束落到对象和 workspace

动手前，将会改变本次搭建的设计决定转成实际对象与输入。沿现有设计、布局或workspace定位，不要求每件物品新建表格：

| 当前设计关系 | 创建或修改时的落点 |
| --- | --- |
| 容量、标高、连接与使用范围 | 将已定楼层边界、完成面和门窗开口落到 Actor/Component，保留使用者通行或设备运转所需的空间。相邻楼层共用已定接点；起落平台、走向与梯段尺寸已定时，可复用一整跑楼梯，再核两端实际接面 |
| 用途、构造与邻接 | 按具体用途落实支承、朝向和功能接面。例如吊挂长度取该处真实支承面的高度，操作侧与相邻房区之间的开口留在设计指定的位置 |
| 来向、可观察信息与行动条件 | 入口、落脚面、遮挡、线索和目标的实际位置，结合当前能力、敌人及机关配置表达可采取的行动；不能只在俯视路线图中成立 |
| 行动结果、奖励使用与回返目标 | 由交互或玩法对象承接状态变化、受影响的连接/人物/资源及玩家可察觉的反馈；区分设计计划、已实现配置、运行结果和玩家理解，不以摆放模型代替这些关系 |
| 动作叙事、人物调度与停留 | 将所需站位、朝向、声源、动作及到位、回应、停留和退出条件落实到对应对象与现有玩法入口；以[最低必要表现](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#关键声音与动作的最低必要表现)参与当前组合，动画/音频资产沿各自公开入口处理 |

按[代表性整体与逐步扩展](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#代表性整体与逐步扩展)分批写入。一批围绕一个能体现用途的完整空间及其与邻层、邻区的接面，将结构、实际占用和本阶段所需的功能一起落图。相同部件可复用已定轮廓和尺寸，各实例按所在处的接面放置。缺少决定布置的基本用途、找不到实际接点，或两侧设计相互抵触时，把受影响的位置和缺项反馈给设计方；其余明确部分可继续。移动、旋转或换网格时一并处理受影响的接触、通路和使用空间。

按[可玩内容与状态承接](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#可玩内容与状态承接)将条件、操作、结果和反馈接到实际关卡实例的 Blueprint、组件或机关。优先复用已有行为，缺失部分在授权内补齐，临时占位说明尚待实现的作用。写入后按[制作中按问题取得反馈](#制作中按问题取得反馈)核这一批的空间及状态，旧内容按其替换归属退场。

白盒按[白盒尺度与材质](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#白盒尺度与材质)绑定颜色和尺寸刻度材料，将刻度单位与UE实际尺寸对应。对象缩放或投射改变后，不能沿用失真的格线判断大小。原画/叠绘使用已知白盒视角和空间关系作为输入；它决定当前视觉目标，不代替真实几何和关卡绑定。

UAI primitive 新建和新 voxel-grid 首次 apply 默认使用插件自带尺寸材质；可用 `color=[r,g,b]` 指定线性 RGB，或用 `material_ref` 显式选择其他材质。颜色和首次网格原点随组件保存，不为每件白盒生成一个材质资产。曲面格线是投影尺度参照，不作为沿曲面的长度尺；后续改颜色、覆盖材质和 Modeling Mode 新建结果的适用边界见 Plugin `docs/active/t38_modeling_geometry_operation.md` 的 Bundled metric material。

### 使用公开入口搭建

资产/候选查询按 [CLI](cli.md) 定位，选型依据沿[选型与组合反馈](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#选型与组合反馈)。先消费已有的有效预览；尚未认识的候选用[文件夹资产总览](asset-preview.md#文件夹资产总览)批量查看，需要辨认本体或细节时再用该页资产预览入口，不先批量摆入场景试猜。对已保存地图用 `asset.open`，编辑 `level.hjson` 指向的相应分片，再用 `asset.apply` 提交。见[公共 HJSON 流程](hjson-workspace.md)。
摆放、网格和材质槽、灯光、后处理等属性沿实际 Actor 或组件条目读取。用 `asset.find` 按所选位置查询写法，保留同一对象上未编辑的成员和覆盖标志。
Level HJSON 改动按[第二步检测](hjson-workspace.md#level-hjson-第二步检测)检查草稿影响的旧、新位置和邻域，再按需取几何事实。范围按实际摆放变化确定；构造、变形或加载状态使覆盖不全时，保留未查范围。
按草稿及原生查询返回的业务键定位。新增 Actor 时从 `world.actor.candidates` 取原生类型，在目标分片的 `actors` 中填 `class`、`state.label` 与所属关卡 `state.level`。给已有 Actor 添加组件时，沿其实际对象引用查 `world.component.candidates`，使用当前 Actor 的 `components` 集合及该处原生候选写法。Blueprint/SCS 用其自身组件树。删除明确拥有在实例上的成员时，在原条目用 `{$delete: true}`；来自蓝图或构造的组件按其实际定义处理。组件与 Actor 的挂接遵照当前草稿返回的业务位置。
内容资产具备当前组合所需的形态和接口即可摆放，材质与光照在实际关系中继续调整；不把整套资产精修设为首次落图的前置。共用生成或材质方法先用真实消费者取得能判别其效果的反馈，再复用到有依据的同类对象；同源错误修正式源并更新真正受影响的消费者。
Level/Actor/Component 合同见项目 `Plugins/UeAgentInterface/docs/active/t26_level_world_domain.md`，
新资产编辑 SDK 示例见 `UeAgentInterfaceCMD/docs/PYTHON_SDK_AND_CLI.md` 的关卡章节。
网格/材质替换、一对多组合、旧内容退场与引用处理按下节执行；具体公开字段与例子沿上述T26文档，不在skill复制整套schema。
需要调整 GameMode 时，先查询地图关联的实际 WorldSettings 条目及其写法，再修改对应属性，保留其它设置。
玩家入口按目标选择，优先复用已有场景入口。

白盒搭建消费[加载边界与性能组织](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#加载边界与性能组织)的阶段职责，将候选区域和跨区关系沿用到独立Actor及既有布局来源；仅预留边界时不要求配置整套流送。实际场景搭建时，按该知识来源的默认选型与实际需求使用下述公开入口，落实对象的加载归属、常驻内容与跨区依赖。阶段 `folder_path` 与加载配置分别维护；建立子关卡或分区不替代阶段分类，移动文件夹也不改变加载归属。性能预算同时参与资产与灯光配置；复用已有性能证据，缺少运行验证时明确限制，并遵守既有PIE授权边界。

流式子关卡从 `level.hjson` 的实际配置查找，Actor 归属读写 `state.level`。按所选位置的规则修改并读回涉及的关卡包。已加载、Editor 可见性和运行时初始标志分别核对；玩家移动触发的流送需相应运行证据。
普通已保存 Level 转为 World Partition 使用 `job.compile_build` 的 `policy:world-build:partition-convert/v1`，默认原生转换配置输出独立 `_WP` 地图并保留源；新建空白 WP 是另一入口，Enable Streaming 不是转换操作。World Partition 的流送开关、Actor 空间加载和 HLOD 引用从当前关卡草稿编辑；HLOD Layer 和 DataLayerAsset 用各自资产草稿，地图 `level.hjson` 的 `state.data_layers` 控制实例初始配置。Actor 成员归属按自身字段规则写入。`world.partition` 可选 `include_actor_descriptors` 无加载查询未加载 Actor。配置保存后，HLOD 原生生成另走公开 job policy；区域加载与 Data Layer 临时 Editor 加载/可见状态使用有明确生命周期的 `editor.session` handle，后者 close 恢复原状态。具体参数、转换限制与等待条件见 CMD `t59_world_command_migration.md`，不把配置成功当成生成或运行时流送通过。原理见[流式关卡、World Partition 与 HLOD](../../ue-essential-knowledge/references/07-world-level-rendering/streaming-partition-hlod.md)。

同一空间内已明确、可共同表达且没有生成结果依赖的改动合并应用，复用已有候选和实际读回。再次打开同一草稿时沿返回的位置读取受影响的分片。若已经保存而返回 `draft_refresh_pending`，重新打开补发布，保留独立草稿的编辑意图。重复构件确需 ISM/HISM 时，沿制作单位边界按独立编辑、实例定位、替换与性能成本选择。

### 用 UAI 建模白盒

按同一份关卡放样取轴向、标高、净宽和接边，把米制尺寸换成对应命令的厘米。先用 UAI 原生建模完成有真实约束的代表段，例如墙、斜梯、上下落台及其净空。常规件用 `client.mesh.primitive_box_create`、`primitive_stairs_create` 等基础体，单件内按格连续增减体积可用 [CubeGrid](cubegrid.md)。保留需要独立移动、改尺寸或替换的部件。重复件可用 Python 读取放样并编排公开 SDK 调用，设计变更仍从该放样重建受影响部分。

已有合用资产直接复用。碰到原生入口无法表达的具体构形，再按任务授权与[UE 与外部软件的分工](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#制作单位与ue外部软件的分工)选择外部制作和导入，避免另写整区三角网格生成器。图纸与实装的空间关系见[关卡白盒](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#关卡白盒空间职责尺寸与连接)。

**从截面生成可改实体。** 单独放置固定半球用 `client.mesh.primitive_hemisphere_create`，给 `target_ref`、世界 `placement`、`radius_cm` 和经纬段数。需要持续编辑截面或布尔组合时，用 `client.mesh.modeling_session` 保存配方。例中 `client` 是已连接的公开 SDK 客户端，创建用当前地图中未占用的 Actor 名，后续用返回的精确路径。

```python
def solid(action, target, **parameters):
    result = client.mesh.modeling_session(action, target=target, input=parameters)
    result.raise_for_error()
    return result.payload["observation"]

outline = {"start": [-50, 0], "segments": [
    {"id": "sill", "kind": "line", "to": [50, 0]},
    {"id": "jamb", "kind": "line", "to": [50, 100]},
    {"id": "arch", "kind": "arc", "via": [0, 150], "to": [-50, 100]},
    {"id": "back", "kind": "close"}]}
arch = solid("create_solid", "ArchProfile", placement={"translation_cm": [0, 600, 0]}, recipe={
    "kind": "loft", "base": "outline", "profiles": {"outline": outline}, "height_cm": 40})
```

截面使用本地 XY 厘米，末段闭合。三次贝塞尔段用 `kind="bezier"` 与 `c1/c2/to`。省略另一端时给 `height_cm`；有另一端时改用 `end`，给已命名且定位的 `{"kind":"profile","profile":"top"}`、局部顶点 `{"kind":"point","point_cm":[0,0,180]}`，或双端脊线 `{"kind":"ridge","points_cm":[[-30,0,180],[30,0,180]]}`。需竖立截面时设置截面的 `pose` 或结果的 `placement`。后续只改有变的段，例如 `/profiles/outline/segments/arch/via`。

**保留母体与刀体。** 用有序的 `union/difference/intersection` 步骤表达加、减、交。下例的门洞宽度可以缩小，原墙会在两侧恢复。

```python
wall = solid("create_solid", "CourtyardWall", recipe={
    "kind": "boolean", "collision": "walkable",
    "base": {"kind": "box", "size_cm": [400, 40, 300]},
    "steps": [{"id": "door", "operation": "difference", "operand": {
        "kind": "box", "size_cm": [200, 40, 200], "pose": {"translation_cm": [0, 0, -50]}}}]})
source = wall["actor_ref"]
current = solid("read_solid", source)
solid("edit_solid", source, expected_revision=current["recipe_revision"], changes=[
    {"op": "set", "path": "/steps/door/operand/size_cm", "value": [120, 40, 200]}])
```

路径用稳定的段或步骤 ID。`set` 改值，`append/remove` 增删，`order` 用完整 ID 顺序重排，`changes=[]` 从所存母体重算。操作数可为盒、半球、放样体或闭网格快照 `{"kind":"mesh","source_ref":exact_path}`。引用场景对象且省略 `pose` 时，其当时的世界位姿冻结到结果局部空间，原场景对象仍保留自己的用途。配方中的私有操作数和中间体没有独立场景碰撞或重面样本。

齐平刀具按设计尺寸求差，读回洞口内壁和通路。两实体仅面贴面时，其并集应接成连续实体，交集没有体积；空结果也应没有碰撞。按体积关系选择运算，避免靠移动几毫米改写设计边界。

用 `read_solid` 联读配方、几何和碰撞；按所属关卡或外部 Actor 包定向保存。明确要放弃配方且保留原 Actor 上的最终网格时用 `solid("bake_solid", source)`。需要留源另存独立 StaticMesh 时，使用 `client.mesh.modeling_session("create_static_mesh_asset", target=source, input={"destination_ref": "/Game/Blockout/SM_CourtyardWall"})`，读取 `result.payload["observation"]["created_asset_path"]`。放置新资产时沿用源组件世界变换，避免在同一位置让源与副本重复绘制或阻挡。参数与返回实例见项目 `UeAgentInterfaceCMD/docs/active/t38_modeling_geometry_operation.md`。

**核最终结果的碰撞。** 配方的 `collision` 默认 `preview`，仅展示。带通道、踏面或凹口的静止场景件用 `walkable`，凸形静物可用 `convex`，可动件用 `movable` 并检查实际生成的简单凸碰撞。让 Pawn 胶囊在角色使用的通道内通过落面、洞口及其两侧，同时从脚下和应当挡人的实体侧壁取得命中；单次无阻挡也可能是组件根本没有碰撞。运动件核关键姿态的进出。按[空间查询](#有需要时使用空间查询)读取目标组件、通道和实际覆盖的几何表示，区分体积布尔与跨件同向重面。

能力缺口或反复失败出现时，先核对现有公开入口、实际输入和结果语义；能用已支持的方法完成当前内容时沿用。确需修工具则按现有授权和项目维护流程处理，明确工具改动与地图实际变化，不能把普通场景任务自动扩成命令开发或无界排障。工具准备、选型及恢复记录不算新增场景进度。

### 重导关卡引用的静态网格

场景代理重导已放置的 StaticMesh 时，在已授权的 `client.asset.reimport_static_mesh(source, target, options={"surface_overlap": "fragments"})` 调用中显式启用预检，并保留本次已有的导入选项。引擎在写入目标前按原生设置准备待导入 FBX 的源 LOD0，并套用每个已加载有效组件或 ISM/HISM 实例的实际世界变换。只比较有目标放置参与的近邻网格或 Landscape 瓦片；同一网格的两个放置均用新几何，单个放置内部的面不参加。

只需知道有无时用 `"exists"`，首个确认命中即可返回；定位重面用 `"fragments"`。从成功回执的 `result.payload["surface_overlap"]` 读取对象对、世界位置、面积与覆盖范围。区分同向正面积共面与近面候选；有意重叠也照实报告。预算耗尽、管线无法预测或邻居未覆盖时写明限制。此项只提供源几何证据，无需 PIE；检查结果不拦截重导，也不触发自动修面。

### 资产替换与引用承接

先区分同实例换表现、改变构件数量，还是改变玩法职责。明确本次旧Actor/组件、新部件、承接的关系、保留引用及旧内容去向，已有场景和操作上下文足够时直接执行；引用交给实际承担相应职责的对象，不能把一个单值引用直接扩成整个多部件组合。

同Actor换网格/材质，从 `level.hjson` 定位目标 Actor 分片，在 `actors → Actor 键 → components → 组件键 → properties → 类别` 下改 `StaticMesh` 或 `OverrideMaterials` 的 `value`，保留槽位顺序、类型声明和实例身份，不重建同名Actor、不修改共享资产冒充实例替换。按[替换与衔接](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#替换与衔接)判断材质覆盖的保留范围，再按新网格槽位映射，只清除已失效的覆盖；pivot、尺寸、socket和碰撞差异按实际用途处理。普通静态组件的原引用继续指向同一对象；Blueprint构造可能重建组件，不能据此保证所有组件引用均保留。

一对多替换仍用同一 `actors` 集合。已知摆放且不依赖新对象引用时可合批增删；需要新组件属性或真实引用时，先提交新件，从更新后的 Actor 文件或 `asset.find` 取得实际 `file`、`key`；按目标字段的 `rules` 填引用，再合批配置并转接已知消费者。永久退出只删除明确旧键；可恢复内容按[阶段操作](#阶段隐藏停用与恢复)保留停用，同时保留恢复所需的被转移引用原值。保留无关行和共享玩法，不把新旧同时存在的中间状态当作完成。

查找和转接碰撞、玩法等引用时，用默认 `asset.open(at=地图包)` 打开完整草稿。摆放用的 `scene_editing` 仅提供已声明的场景字段。精确搜索旧对象路径，按 Actor 分片和实际属性改所属的值。对已知消费者做原生定向读回，可用 `content_graph.compound` 的 `properties` 单节，在 `options` 给出 `containers`、`owners` 和 `fields`。`asset.relations` 查询磁盘资产依赖，Level 的 `relations` 单节查询成员和所属关系。跨地图、图节点、Sequence 绑定、构造逻辑和名字查找依实际消费者核对，记录未查范围。

不要假定新Actor继承旧身份或原生删除会自动重映射。缺少可用转接入口的关系，保留仍承担职责的逻辑对象并仅退出旧表现，或说明该项迁移未完成；不能为删旧件清空引用或复制玩法。Actor 挂接沿 `state.attachment.parent.at` 指向目标 Actor 的实际 `file` 和 `key`；同 Actor 的组件挂接指向该 Actor 下目标组件的实际位置。一般属性引用沿所选字段的原生填写规则处理。

用 `asset.apply(drafts=[draft])` 提交后，检查结果与警告，按返回位置和更新的 Actor 文件定向读回，明确旧内容实际退出方式、引用接收者及未覆盖消费者。同实例引用与属性保留、静态碰撞退出、画面和运行行为分别按已有证据判断；不为引用检查自动启动PIE，也不每换一个部件重新导出全图。

## 制作中按问题取得反馈

按本批空间实际承担的作用选读回。结构与使用空间看已放置的几何、位姿、支承面和相邻开口；通行有疑点时在实际接点查脚下碰撞或角色净空。对依靠设备、机关或其他角色发挥作用的空间，查相应实例的操作面、配置、绑定及受影响对象，即使玩家不进入该处也能核实这些关系。可见信息与受光按[实际查看与有效画面](verification-and-knowledge.md#运行与视觉任务)查看。只有运行获授权且确需时才核实际交互或状态切换；仅有配置读回时说明已接入的行为和仍未验证的运行效果。

引导疑点明确来向、当前目标、相机以及有关门、机关、奖励、人物事件和威胁状态，选择真正改变判断的访问顺序、遭遇后位置或回返出口。通行目标与额外收益分别定位；先前经历和结束位置不能仅由设计预设为事实。一处入口或总览图不代表其他差异视角，不机械采集全部入口与状态组合；具体设计原则由[路线与玩法选择](../../ue-essential-knowledge/references/07-world-level-rendering/level-layout-and-player-guidance.md)维护。

已有有效信息足够就继续搭建，仅补改变后的关系或尚存疑点。新旧叠置的诊断图不作新组合完成证据，退场后只重取受影响画面；不为每件物体固定拍摄，也不以密集查询或全场巡检代替设计。反复微调仍无法解释问题时，返回设计、对象归属或实际绑定。

### 有需要时使用空间查询

空间查询按问题逐步收窄：`nearby_shapes`的组件Bounds只作候选定位，`overlap`/射线/形状查询回答各自碰撞表示下的问题。命中聚合组件时不能编造内部墙、屋顶或道具身份；转到当前workspace及部件来源判断，仍无法定位时明确未知，不用名称猜HJSON selector。
只消费下一决定需要的目标引用、位置、计数或属性，完整回执按任务需要保留，不默认展开全部通道或组件字段。

只查当前现役表现面时，`world.geometry_overlap`可显式用`input.geometry_scope="main_pass_eligible"`，在抓三角前按已注册、Native `IsVisible()`、Actor未Editor隐藏且MainPass开启筛选；这是原viewport几何资格，不是完整渲染show-flag判定，普通查询默认`all`不变。该scope不接`workspace_root`，同`analysis_ref`不可换scope；未支持的表现组件仍留coverage未知，相关已消费几何/资格/成员变化仍使ref失效，不把粒子bounds变化或纯物理退场Root当成已消费表现面。参数、分页与source LOD0边界见CMD `docs/active/t26_level_world_domain.md`，不能据此声称完整渲染覆盖或无Zfight。

`world.capsule_path`默认只给阻挡段数；下一步需要定位障碍时，在该次调用显式请求`include_first_hit=true`，
直接消费首阻挡，避免为同一命中机械追加sweep。首命中的native组件引用不是HJSON selector；初始穿透的位置不证明精确接触面。
`trace_complex`只选择原生碰撞查询表示，仍受资产设置影响，不能用复杂查询通过替代Pawn实际表示下的通行结论。
输入与返回细节按CMD `docs/active/t06_non_hjson_query_migration.md`及当前`describe`读取，不默认展开全部命中或组件属性。

### 形成目标画面

制作或调整目标画面时，主动使用 Editor 场景视口及适用的公开截图入口并查看结果。多个视口并存或投影类型影响判断时，
从 `viewport.instance.list` 选择目标 world 对应的 `viewport_ref` 和 `viewport_type`，后续配置、取景与截图使用同一视口。
材质、照明、曝光和构图的判断回到 UE 基础知识；实际参数以当前对象与公开合同为准。
摆放辅助显示只回答形体、位置或遮挡问题；转入照明评价时，核对当前 Lit、曝光和后期是否仍带有该辅助设置，按任务恢复正式评价状态，不沿用临时提亮来证明场景照明。这里限制临时展示覆盖，不冻结当前授权内的正式灯光、曝光与后处理设计；设计原理由 UE 基础知识维护。无需为此固定重设全部视口参数。
临时调整视口时保留 `viewport.state_read` 的完整 `payload`，恢复时原样交给 `state_restore`，不重建字段白名单。
视口选择、配置与有效状态的区别及支持的显示标志见 CMD `docs/active/t45_viewport_graph_control.md`；参数取当前 `describe`。

静态画面可省略 `policy_id`，对 `capture-subject:viewport:active` 默认使用 `viewport/v1`；观察场景中的动态效果显式使用
`policy:image-capture:viewport-sequence/v1`，同一操作内按真实 Editor engine frame 连续采集。
两者 subject 都是 `capture-subject:viewport:active`；序列的 `frame_count` 与 `interval_frames`
按要观察的变化选择，精确参数查当前 `describe`。普通单图的 `warmup_frames` 不证明 Editor World 已持续推进。
移动取景先看原速视频，再查具体遮挡、曝光过渡和跳变。MP4、音轨、逐帧原图与实际时间见[预览截图与时间轴](preview-capture.md)。
单张输出不等于即时采集；默认时序采样、显式尺寸和冷初始化的调度以[预览截图与时间轴](preview-capture.md)及当前 T44 合同为准。尺寸来源、实际引擎帧和固定尺寸约束恢复信息见原回执，不在此维护第二份采集时序说明。

本体形态、材质或动画疑点可用[资产预览](asset-preview.md)隔离观察；实际受光、遮挡、尺度和组合关系用场景视口。按问题选择，不固定先后双轮；一幅有效画面已回答本体与组合问题时直接复用。不能确定可见表面归属时，先结合 `viewport.ray_trace` 的命中主体定位；最小化视口的显式冷尺寸用法见上述 T45 文档，采用截图回执尺寸，并区分碰撞命中与可见面的差异。目标被遮挡或裁切时先修正取景；为辨认暗部形体使用的辅助显示应说明用途。评价照明时呈现当前正式方案，不用仅为取图设置的曝光或补光掩盖问题；截图与用户画面明暗不一致时先核对同机位显示与捕获条件，不以这种差异为依据修改正式灯光。取景回执正确不等于目标可见。

角色本体预览可核实际网格、材质槽与外观。角色在场景中的受光用正式地图上出现的实例和玩家来向判断；同一场景视口的对位图能够把材质和灯位改动与遮挡区分开。玩家角色只有运行时出现时，如实保留资产预览与现场受光各自的覆盖，按[人物活动空间布光](../../ue-essential-knowledge/references/07-world-level-rendering/lighting-and-exposure.md#给人物实际活动的空间布光)选择足够的可编辑代表来向。

玩家输入、碰撞交互或游戏逻辑确需运行证据，且满足入口的授权边界时，才进入[运行时 PIE](pie.md)。
无需为静态场景制作额外建立运行时测试。

## 保存与交付边界

后续编辑留下 dirty 地图时，按[仅保存既有资源](hjson-workspace.md#仅保存既有资源)只保存该地图。
设计被实际关系推翻时，按[阶段衔接与回流](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#阶段衔接与回流)在已授权范围返回所属设计或构造输入；保留仍有效的结果，收窄已被推翻的结论，不自动重做全场。
交付按[目标质量与组合反馈](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#选型与组合反馈)说明哪些功能空间及接面已落图、实际核到了什么、哪些作用仍未验证。静态路线线段、Actor 数量和保存回执只能说明各自的布局或写入事实；仅完成源码、资产或工具准备时，说明尚未绑定的关卡实例。局部修补只覆盖受影响部分。用户停止检查时保留未覆盖范围。通用证据复用、后续修改的影响和收尾由[验证与知识](verification-and-knowledge.md)维护。
