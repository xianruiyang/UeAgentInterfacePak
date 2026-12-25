# 场景对象与搭建

## 把设计约束落到对象和 workspace

动手前，将会改变本次搭建的设计决定转成实际对象与输入。沿现有设计、布局或workspace定位，不要求每件物品新建表格：

| 当前设计关系 | 创建或修改时的落点 |
| --- | --- |
| 容量、标高、连接与使用范围 | 将已定楼层边界、完成面和门窗开口落到 Actor/Component，保留使用者通行或设备运转所需的空间。相邻楼层共用已定接点；起落平台、走向与梯段尺寸已定时，可复用一整跑楼梯，再核两端实际接面 |
| 用途、构造与邻接 | 按具体用途落实支承、朝向和功能接面。例如吊挂长度取该处真实支承面的高度，操作侧与相邻房区之间的开口留在设计指定的位置 |
| 来向、可观察信息与行动条件 | 入口、落脚面、遮挡、线索和目标的实际位置，结合当前能力、敌人及机关配置表达可采取的行动；不能只在俯视路线图中成立 |
| 行动结果、奖励使用与回返目标 | 由交互或玩法对象承接状态变化、受影响的连接/人物/资源及玩家可察觉的反馈；区分设计计划、已实现配置、运行结果和玩家理解，不以摆放模型代替这些关系 |
| 动作叙事、人物调度与停留 | 将所需站位、朝向、声源、动作及到位、回应、停留和退出条件落实到对应对象与现有玩法入口；以[最低必要表现](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#关键声音与动作的最低必要表现)参与当前组合，动画/音频资产沿各自公开入口处理 |

按[代表性整体与逐步扩展](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#代表性整体与逐步扩展)分批写入。一批围绕一个能体现用途的完整空间及其与邻层、邻区的接面，将结构、实际占用和本阶段所需的功能一起落图。相同部件可复用已定轮廓和尺寸，各实例按所在处的接面放置。缺少决定布置的基本用途、找不到实际接点，或两侧设计相互抵触时，把受影响的位置和缺项反馈给设计方；其余明确部分可继续。移动、旋转或换网格时一并处理受影响的接触、通路和使用空间。

按[可玩内容与状态承接](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#可玩内容与状态承接)将条件、操作、结果和反馈接到实际关卡实例的 Blueprint、组件或机关。优先复用已有行为，缺失部分在授权内补齐，临时占位说明尚待实现的作用。写入后按[制作中按问题取得反馈](scene-creation.md#制作中按问题取得反馈)核这一批的空间及状态，旧内容按其替换归属退场。

白盒按[白盒尺度与材质](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#白盒尺度与材质)绑定颜色和尺寸刻度材料，将刻度单位与UE实际尺寸对应。对象缩放或投射改变后，不能沿用失真的格线判断大小。原画/叠绘使用已知白盒视角和空间关系作为输入；它决定当前视觉目标，不代替真实几何和关卡绑定。

UAI primitive 新建和新 voxel-grid 首次 apply 默认使用插件自带尺寸材质；可用 `color=[r,g,b]` 指定线性 RGB，或用 `material_ref` 显式选择其他材质。颜色和首次网格原点随组件保存，不为每件白盒生成一个材质资产。曲面格线是投影尺度参照，不作为沿曲面的长度尺；后续改颜色、覆盖材质和 Modeling Mode 新建结果的适用边界见 Plugin `docs/active/t38_modeling_geometry_operation.md` 的 Bundled metric material。

## 使用公开入口搭建

资产/候选查询按 [CLI](cli.md) 定位，选型依据沿[选型与组合反馈](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#选型与组合反馈)。先消费已有的有效预览；尚未认识的候选用[文件夹资产总览](asset-browser.md#文件夹资产总览)批量查看，需要辨认本体或细节时再用[单资产预览](asset-preview.md)，不先批量摆入场景试猜。对已保存地图用 `asset.open`，编辑 `level.hjson` 指向的相应分片，再用 `asset.apply` 提交。见[公共 HJSON 流程](hjson-workspace.md)。
摆放、网格和材质槽、灯光、后处理等属性沿实际 Actor 或组件条目读取。用 `asset.find` 按所选位置查询写法，保留同一对象上未编辑的成员和覆盖标志。
Level HJSON 改动按[重面检查](level-edit.md#重面检查)核对草稿影响的旧、新位置和邻域。构造、变形或加载状态使覆盖不全时，保留未查范围。
新增 Actor 见[地图与摆放](level-edit.md#地图与摆放)。给已有 Actor 添加组件时，沿其实际对象引用查 `world.component.candidates`，在当前 Actor 的 `components` 集合沿用原生候选写法。Blueprint/SCS 用其自身组件树。实例自有成员在原条目用 `{$delete: true}` 删除。蓝图或构造组件按原定义处理。挂接遵照草稿返回的业务位置。
内容资产具备当前组合所需的形态和接口即可摆放，材质与光照在实际关系中继续调整；不把整套资产精修设为首次落图的前置。共用生成或材质方法先用真实消费者取得能判别其效果的反馈，再复用到有依据的同类对象；同源错误修正式源并更新真正受影响的消费者。
Level/Actor/Component 合同见项目 `Plugins/UeAgentInterface/docs/active/t26_level_world_domain.md`，
新资产编辑 SDK 示例见 `UeAgentInterfaceCMD/docs/PYTHON_SDK_AND_CLI.md` 的关卡章节。
网格/材质替换、一对多组合、旧内容退场与引用处理见[场景替换](scene-replacement.md)；具体公开字段与例子沿上述T26文档，不在skill复制整套schema。
需要调整 GameMode 时，先查询地图关联的实际 WorldSettings 条目及其写法，再修改对应属性，保留其它设置。
玩家入口按目标选择，优先复用已有场景入口。

## 流送与分区

白盒搭建消费[加载边界与性能组织](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#加载边界与性能组织)的阶段职责，将候选区域和跨区关系沿用到独立Actor及既有布局来源；仅预留边界时不要求配置整套流送。实际场景搭建时，按该知识来源的默认选型与实际需求使用下述公开入口，落实对象的加载归属、常驻内容与跨区依赖。阶段 `folder_path` 与加载配置分别维护；建立子关卡或分区不替代阶段分类，移动文件夹也不改变加载归属。性能预算同时参与资产与灯光配置；复用已有性能证据，缺少运行验证时明确限制，并遵守既有PIE授权边界。

流式子关卡从 `level.hjson` 的实际配置查找，Actor 归属读写 `state.level`。按所选位置的规则修改并读回涉及的关卡包。已加载、Editor 可见性和运行时初始标志分别核对；玩家移动触发的流送需相应运行证据。
普通已保存 Level 转为 World Partition 使用 `job.compile_build` 的 `policy:world-build:partition-convert/v1`，默认原生转换配置输出独立 `_WP` 地图并保留源；新建空白 WP 是另一入口，Enable Streaming 不是转换操作。World Partition 的流送开关、Actor 空间加载和 HLOD 引用从当前关卡草稿编辑；HLOD Layer 和 DataLayerAsset 用各自资产草稿，地图 `level.hjson` 的 `state.data_layers` 控制实例初始配置。Actor 成员归属按自身字段规则写入。`world.partition` 可选 `include_actor_descriptors` 无加载查询未加载 Actor。配置保存后，HLOD 原生生成另走公开 job policy；区域加载与 Data Layer 临时 Editor 加载/可见状态使用有明确生命周期的 `editor.session` handle，后者 close 恢复原状态。具体参数、转换限制与等待条件见 CMD `t59_world_command_migration.md`，不把配置成功当成生成或运行时流送通过。原理见[流式关卡、World Partition 与 HLOD](../../ue-essential-knowledge/references/07-world-level-rendering/streaming-partition-hlod.md)。

同一空间内已明确、可共同表达且没有生成结果依赖的改动合并应用，复用已有候选和实际读回。再次打开同一草稿时沿返回的位置读取受影响的分片。若已经保存而返回 `draft_refresh_pending`，重新打开补发布，保留独立草稿的编辑意图。重复构件确需 ISM/HISM 时，沿制作单位边界按独立编辑、实例定位、替换与性能成本选择。

旧内容的阶段归属与退场见[场景制作](scene-creation.md#阶段隐藏停用与恢复)。
