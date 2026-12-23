# HJSON 资产编辑

<a id="导出"></a>

## 资产编辑

项目内的 `Content/Animations` 在 UE 中对应内容目录 `/Game/Animations`。例如，`client.asset.find(at={"folder": "/Game/Animations"}, want="addable")` 查询该目录可创建的资产，`client.asset.open(at="/Game/Animations/Run")` 按包路径打开已有资产。需要对象引用的参数使用该资产的对象路径，如 `/Game/Animations/Run.Run`。

打开成功后，本机文件工具读取 `Path(payload["draft"]) / payload["file"]`。例如返回的 `file` 为 `animation.hjson`，它位于本次返回的草稿目录。可选的 `preview` 也相对于同一 `draft`。用文件工具直接编辑 HJSON，只读取目标及其实际依赖。草稿的内部基线由 UAI 管理。见 [SDK 打开示例](sdk-and-runners.md#连续-sdk-操作与环境)。

查询或诊断的 `at` 指向草稿文件时，用同一条 `at` 的 `root` 和 `file` 拼路径，保留 `file` 中已有的 `preview/` 等子目录。`key` 定位文件内的字段或数组元素。遇到“文件不存在”，先核对该参数的路径类型和来源，再按它所属的项目或草稿目录定位。

<a id="新增内容"></a>

### 新建与定位

新建时，在目标所在内容目录用 `asset.find(want="addable")` 选原生工厂，把选中的 `create` 传给 `asset.open`。根据 `needs` 填写父类、骨架等必需输入。打开后得到本地草稿。首次 `asset.apply(drafts=[draft])` 返回 `status="applied"` 后，后续 UE 操作即可引用创建目标的包路径。默认草稿也可以直接提交。完整公开示例见 CMD 仓库的 `docs/PYTHON_SDK_AND_CLI.md`。

创建 IK Rig 时可在首次提交前填写 `rig.hjson` 的 `preview_mesh`。创建 IK Retargeter 时可在同一文件设置 `rigs.source` 和 `rigs.target`。需要从骨架导入 Control Rig 骨层级、创建默认网格为空的 Shape Library，或创建动画层接口时，查询相应原生操作。

需要从已有 Niagara 模板保留内容并重新编译时，用 `niagara.asset.duplicate`。内容目录中显示 `pending` 的种类还没有可用的创建草稿。需要直接构造包时，用 `asset.factory.candidates("asset.object.create")` 确认该构造器实际可用，再调用 `asset.object.create`。原生放置菜单、未放置候选的字段说明、绑定事件、求值、生成和烘焙可按目标查询专用操作。

- 向已有资产添加节点、组件或集合项时，以真实所属图、父组件、数组或引脚为落点，查 `want="addable", template=True`。在 `into` 所指的集合加入选中的 `entry`。动态引脚或输入须等原生上下文建立时，沿返回的待确认位置继续。
- 查具体字段的合法值、单位、编辑条件或容器元素，用 `want="rules"`。查依赖、挂接或同名实例时，用 `want="relations"` 或 `where.links`。按返回的图、父级与端点消歧，保留确切业务键。显式 `source="ue"` 读取已生效值，`source="draft"` 读取选定草稿的编辑意图。查询有 `unexamined` 时保留未查范围。
- 独立观察 UE 原生属性时，用 `client.content_graph.compound(target, input={"section": "properties", "options": {"owners": [owner], "fields": [field], "include_presence": True}})`。结果在 `payload["sections"]`。图的引脚接口、原生成员和关系也可按实际范围选择单节。编译状态与告警使用 `content_graph.diagnostics`。

### 逐骨制作

新建单角色动作优先用[逐骨动作的短路径](motion-authoring.md)完成同一套 HJSON 操作。需要手动查询时，`bones` 集合地址用 `asset.find(want="rules",text="frames",source="ue",select={"mesh": mesh_object_path})` 一次取 `rule.frames`，其余按需查单骨。显示率和新建成品的 `output.sample_rate` 分别设置。重开时核对两者和实际键数。

**从同一事件姿势提取独立目标。** 用同一组骨变换导出骨点、局部偏移与道具标记。只将所需的独立意图写进 `targets`。同一刚体已有完整位姿时，其他标记留作读回对照。重叠段按各自的曲线同时取样，还原到同一空间，用[整链目标相容性](../../ue-essential-knowledge/references/06-animation-controlrig/bone-chain-contact-follow.md#整链目标相容性)反推相邻骨和固定间距。修正道具平移时也核对其转动、作用面与接触。逐骨短路径见[刚性附件试摆](motion-authoring.md#刚性附件先和骨链一起摆)。

制作、复刻和重做动作时，打开实际 Level Sequence 的 `animation.hjson`，在 `bone_animation.<绑定>` 保留可重算的动作源。复用已有成品时，引用它作为底姿或保留其中已确认的分量。脚本可帮忙取姿、测量和批量填写作者字段，普通动作按逐骨轨迹、速度、交接、关节限位和随动公式生成中间帧。先定可见姿势和相对运动，保存重开后独立检测穿插。需要编辑既有 Control Rig 控件时，按 CMD 仓库 `docs/active/t22_sequence_domain.md` 的对应流程操作。

从空序列开始时，目录查询返回的 `create.type` 可能已本地化。选中对应的候选后原样交给 `open`，无输入时省略 `inputs`。先在 `movie_scene.hjson` 建立真实绑定，选择序列草稿目录应用并重开，确认绑定能解析到目标网格，再写 `bone_animation`。播放时给已有绑定按 `timeline.track_candidates` 返回的名称添加轨道，属性轨还要给 `property_path`。重开后用原生轨道模板建节，别把导出的 `track_kind` 用作创建参数。已有序列按骨名和绑定查到地址，打开后先将定义路径和 `range` 写进当前绑定，再按草稿查首个目标。把返回的 `entry` 以名称为键合入 `into`，补上各主动段的范围和键时。已有序列的 `animation.hjson` 可以和新建输出动画的草稿目录一起提交。

**连续循环。** 在 `output` 写 `loop_continuity:true`。有位移时另给 `loop_delta`，用序列世界空间的一圈净位移、旋转与缩放。单写 `loop_delta` 只测接缝。沿直线匀速前进的根位移可只给首尾两个键，差值要与净位移一致。局部通道首尾同姿，默认单段覆盖整圈时自动从两侧共同算切向和速度。明确停留、换向、分段或自定交接时看对应段的速度。重开后扣除每圈位移，对比缝前、缝后及圈内速度，防止两侧一起减到零。用支撑面上的实际点检查承重时的滑移，分别核对落地、滚动和离地。连续播放多圈，检查重置、重复端帧和画面停顿。

**开工先读参考尺寸和逐骨位置。** 以实际绑定使用的 Skeletal Mesh 为准。在 `asset.open` 返回的该网格工作区读取 `mesh.hjson`，原始导入包围盒位于 `mesh.bounds.BoxSphereBounds`。`Origin.value` 给中心，`BoxExtent.value` 给各轴半尺寸，单位为厘米。每轴完整尺寸为半尺寸的两倍，范围为中心减、加半尺寸。`asset.sample` 的 `bounds` 返回含自定义扩展的包围盒，适合查使用中的资产边界。

在 `SkeletonDefinition` 的 `bones.<骨>` 地址用 `asset.find(want="rules", select={"mesh": mesh_object_path})` 按实际网格读骨。核对 `frame.reference_source`，用 `frame.reference_component` 的位置、旋转和缩放与上述尺寸在同一网格组件空间定位目标。`frame.reference_local` 是直接父骨空间，`frame.zero_local` 是定义的求解零位。已有逐骨父级和参考变换时可沿父链合成，复用同一网格的参考数据。根据这套基线确定关键姿势、目标幅度和骨链达距后，再安排主动目标及关键帧。

1. **先完成整副骨架的可复用定义。** 重开适配实际骨架与网格的 `SkeletonDefinition`，或用 `asset.find(want="addable")` 取候选并交给 `asset.open`。用真实骨表和 `bones.<骨>` 的 `rules`、`relations` 核对每根骨的骨轴、可动分量、`limits`、耦合和派生，包括本次不动的骨。按真实用途补齐缺测的限位，确实需要自由的分量记录依据。现有动作只证明它经过的姿势可用，不能把见过的最小屈角当成伸直的极限。沿连续枢轴和末端实际网格检查中立姿势、轴向及零位。确有标定偏差时，在独立定义中校准并复测受影响的两端，别扩大角域来消除接触误差。将保存重开验证过的定义填入 `bone_animation.<绑定>.skeleton_definition`。

   **只准备本次要用的运动学输入。** 选 `base.source` 的参考姿态或既有序列起姿，只保留明确要沿用的分量。无需制作完整底轨、配置重量或搭物理场景。已有定义含物理数据可以直接复用。检查复用稿里的 `physics_scene`（空对象也算）、`effort`、`drive_group`、物理专属目标及显式自动避碰。要沿用其中的动作，另存一份保留原稿，抽取变换目标、姿态、时段、必要的锁和实际道具轨。不要把旧场景整块抄到普通动作里。

2. **按实际作用部位和独立时段安排动作。** 用 `asset.find` 的 `where={"kind":"bone","binding":绑定名}` 找真实骨，打开返回的 `at`，按目标 `rules` 给出的 `into`、`entry` 建目标。用 `where.frame` 在实际参照下取姿，按[关键姿势验证](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#关键姿势验证)摆准两端及决定轨迹的过点。完整刚体轨迹选 `select={"channel":"transform"}`，目标 `frame` 写相对骨骼的固定平移与旋转，每个 `keys[].value` 都用 `translation_cm` 和 `rotation_xyzw` 表示同一控制架在目标参照下的姿势。共用一份 `timing`，过点省略 `at` 即自动排时。详见[刚性附件](motion-authoring.md#刚性附件先和骨链一起摆)。独立分量用 `position`、`orientation` 或 `scale`。在各通道 `active.<时段>.actions.<动作>` 填范围、目标 `keys`、速度 `timing` 和动势 `handoff`。一个主动时段内的动作首尾相接，随动空档拆开。

   **按[起终点、过点与经过时间](../../ue-essential-knowledge/references/06-animation-controlrig/speed-time-model.md#起终点过点与经过时间)精简 `keys`。** `range` 定这次发力的起止，`keys` 按行进顺序给路径，`timing` 决定沿路径的进度。随动期间留给骨链和刚性求解。重新接管时按本次参照取实际起姿，避免直接跳到下一目标。

   | 需要表达的内容 | 在同一个动作里怎么写 |
   | --- | --- |
   | 保持或直接移动 | 保持只写一个带 `value` 的键，从动作起点生效。移动先写起终两键，省略首末键的 `at`，默认取动作两端。位置用三分量，朝向用单位四元数。 |
   | 必须走特定路线 | 在两端之间插入必要的过点，只写 `value`。插件按路径累计行程和速度曲线反求经过时刻。无需给过点均分帧号或另拆发力段。 |
   | 必须在段内某一时刻经过 | 只给该事件键填 `at`，使用 Sequence 显示帧。其余过点保留 `value`，省略 `at`。显式时刻在动作内依次递增。事件已落在 `range` 边界就沿用边界。 |

   例如位置动作 `range:[20,44]`，先写 `keys:[{value:[0,0,0]},{value:[20,0,0]}]`。若中途要抬高绕行，在两键之间插入 `{value:[8,0,5]}`。仅当必须在第 31 帧经过该位置时，才将它改成 `{at:31,value:[8,0,5]}`。此处 `at` 指定目标经过时间，能否实际到达还要读回骨轨。

   **快慢用曲线调。** 常规平滑运动可沿用默认 `hermite`。需要明确升速、持速、制动时，在动作填 `timing:{profile:"beta",accel_frames:6,brake_frames:9}`。数值按实际行程和可用时长选，要有持速段就让升速与制动帧数之和小于动作时长。调整节奏前先清掉模板或旧稿中无事件依据的中间键 `at`。

   **相接、保持、释放分开写。** 同一主动通道中连续两次发力各填自己的 `range`，交界两端表达同一姿势。公式求解在交接处只取后段起点，缺省或前段 `handoff:"carry"` 会将实际运动换到下一段参照，延续相容的动势。确实停稳时给前段 `handoff:"stop"`。若提前到位，给末键写较早的 `at`，或让最后一个动作提前结束。末值在原参照中自动保持到主动区间末尾，之后无接管才转随动。例如主动区间 `[0,60]` 内最后一个动作 `range:[20,45]` 的末值会保持至 60，不必另写 60 的重复键。

   保存重开后，按通道分别核对动作数、源目标键总数和显式定时的中间键数。提前到位的末键单列，烘焙采样另计。用实际骨轨对照事件、绕行净空、交接前后的线速度与角速度、保持段的相对误差。移动参照下要扣除参照本身运动。若目标正确而骨链没到位，先查参照、可达性、限位和其他目标的影响。

   **按控制目的选参照。** `target.frame` 是骨上的安装偏移，省略时用骨原点及骨轴。`target.reference` 独立指定路径参照，世界用 `{space: "sequence_world"}`，省略时用组件空间。同绑定根骨参照会随根骨运动。先按[作用点与参照](motion-authoring.md#先选作用点和运动参照)设计独立路线，仅规定关节自身转动时用父骨局部目标。移动道具先确定物体轨迹，再按物体或同刻已知的参照表达相对目标。目标不自动驱动物品。无相互同步要求的分量各自排时。

   先选能表达意图的最少自由度。在骨的 `at` 上用 `asset.find(want="rules",source="draft",text=模式名)` 取 `into` 和 `entry`。只约束朝向用 `direction`，可自由绕轴。只管两点间距用 `distance`，只守轴向边界用 `axis_range` 的 `min/max`，不填界才追踪单轴值。镜头证据用 `camera_projection`，换成实测的 `reference.frame`、水平视场角和画宽高比。键写左上原点的 `[x,y,0]`，遮挡段单列 `occluded:true`。投影对齐只能证明该视角。草稿截图先看 `camera_source` 和实际构图。`viewport_fallback` 用的是当前视口，不能把它当作原片机位。 同机位复核且 `camera_projection_supported` 为真时，把该帧的 `camera_reference` 填到目标的 `reference`，将 `camera_hfov_deg`、`camera_aspect` 填到 `position`。换机位、变焦或裁切后重新标定。

   **按时间把控制交给随动。** 各通道分别安排接近、转正、收拢、保持和松开。用实际关键姿势验证路径、主动幅度和入出速度。只给需要保持的轴加锁。未主动、未固定的通道沿链继承并保留可传递的速度，在 `bones.<骨>.<分量>.follow` 的实际时段按需覆盖刚性。使用 `base:{source:"sequence"}` 时，先核对[已有骨轨](verification-and-knowledge.md#保存后的全骨运动检查)，只在确实要保留的分量与范围设置 `keep_native`。按公式求姿时，承重、失衡、退让与滑动要体现在动作和物体轨迹里。

   **需要指定对应点时**，先定位 `from.frame` 与 `target.frame` 对应的表面点。用相同模板入口取 `touch` 追两点、`slide` 沿切面滑动、`roll` 控制接触点滑差、`avoid` 保持单侧间隙、`release` 交还动势。目标局部法线 `direction` 与有符号间隙 `gap`（厘米）一起定义平面。滚动半径 `radius_cm` 为正时源点选中心。交接时在切换帧结束旧接触和不用的旧锁，按新参照另建下一段。`release` 不会取消仍在生效的旧锁。松手默认不强制停下，只有已知离开速度时才写 `release_velocity`（目标帧厘米/秒）。这些是软意图。确需固定的轴才写 `lock`。

   需要多处同时贴合时，用同一模板入口取 `patch`，在 `contacts.<组名>` 描述双方的相对关系。两条分支要能一同移动时，`target` 用实际绑定及另一根骨。多条分支围住同一物件时，各组用同一份实际物体轨道。部件能独立运动就分别指定参照。接近、贴合、保持和分离各有时间，接触结束后不要继续追逐旧表面。

同一套接触在多段动作里重复时，从已验收的来源序列读取 `contacts`，只取承担当前意图的组。不要复制已解出的骨轨。保持握位、允许滑动和局部让位可分时生效。需要同步变动的组共用文档根 `events` 中的时间，组内可写 `range: [{event:"grip"}, {event:"release"}]`。其余主动骨和分量仍独立排时。复用前核对绑定、双方局部帧、骨架及实际网格、LOD 和缩放。换了物体外形或运动部件时保留动作时序，重新取得对应面和握点。先用分散的固定对应或局部贴合覆盖主要关系，再按读回暴露的漏贴、滑动和交线补充必要的区域。旧动作的避让点和强度不能当通用默认值。

   - `from_lod` 和 `target_lod` 选实际蒙皮或刚体网格。在 `pairs.<点名>` 填两个局部帧下的 `from_cm`、`target_cm`。同骨架可用 `from_surface_bone`、`target_surface_bone` 改选区，坐标仍在组的帧内。不填某侧 LOD 时该侧只有标定锚点。先看两侧命中面和 `*_snap_cm`，确认提示确实落在预期区域。
   - 需要保持握位时选分散的 `stick` 对应点（默认）。单点仍可转动，两点仍可绕连线扭转，确定接触面至少要三个不共线的对应点。双方点序要对应。能滑动的部分用 `slide`，只限制向内的部分用 `avoid`，指定目标局部向外 `direction` 和所需 `gap`。若刚体有 `target_lod`，外围只需贴合或避让的部分可选 `fit` 或 `outside`，无需填写 `target_cm` 和 `direction`。最近点可换面，保持期间仍需固定对应才能检查滑移。
   - 点已经对齐而附近表面仍悬空或切入时，给组设 `from_lod`，给相应点设 `support_cm`。半径按参考姿态下这一块接触面的宽度选，避开相邻的独立部位。`slide`、`fit` 能主动收紧到指定间隙，`avoid`、`outside` 只推开过近的部分。读 `from_support_samples` 和适用时的 `target_support_samples`，只有 1 表示只有中心。刚体最近面还会在粗三角形内部补样。最先触到的位置会变，另留分散的 `stick` 点检验握位。
   - 平面只在所选位置和方向上有效。杆件棱角、曲面及活动部件要区分法向引导和实体边界。从 `native_mesh_reviews[].peak_by_bone` 取真实交线的 `from_bone` 和同一局部空间的 `from_cm`，核对交线是否落在已有支撑区。若是另一个连杆或采样点之间的漏碰，在对应部位加小范围 `outside`，覆盖提前接近和松开的时间。若要控制接近方向，可同时设局部方向和实际表面让位。零间隙只对已经切入的部分加额外回推，正间隙在内半段增强软回推。若保持时贴合、进出时却擦过边缘，给实际经过的部位单独设短时让位，先留出接近和退出所需的净空，到达时让回固定对应。检查握持时的间距和滑移是否也发生变化。检查接触区外的交线和另一侧的脱离，不靠加大间隙掩盖问题。
   - 选区按落点处的主导蒙皮权重确定，允许共享边界。`*_skin_share` 是中心点的所选骨占比，`*_secondary_only` 表示整片网格上这根骨都没有主导区域。先复核部位和 `*_snap_cm`。命中错误先换提示或选区，继续加大强度可能让另一条分支离开。
   - 只有确实需要固定材料对应的引导时，才从观察过的接近姿势取点。检查同一保持时刻的 `soft_contact_readback[].native.capture`，刚体看命中面与 `signed_cm`，两片接触区沿给定方向压合还要看 `tangent_cm`。两点横向错开时，法向间隙再小也不能算握住。把合适且分散的 `capture.pair` 原样放回相同局部帧与 LOD 的 `pairs`，按需补回 `weight`。需要保持的点改为固定对应，允许滑动和只需避让的区域各保留原响应。
   - 保存重开后，在 `native_engaged_patches` 检查整组同时覆盖、最差点、共线退化与反向次数。同时看逐点 `engaged` 的向内量、向外量、沿面漂移，以及 `selected_distance_cm` 与 `tangent_offset_cm`。前者量当前选中两点的实际距离，刚体最近面时量到该面距离。后者量沿指定平面错开多少，区别于从建触以来滑动了多少。支撑极值可能来自两个不同位置，法向距离接近零也可能没有贴住。短促相碰要在碰前、峰值及分离后分别核对，持续接触要包含双方运动及形变最大的时刻。随动能跟上同一个点，仍可能绕点旋转或在点外穿插。面贴合时，还要量边缘与内部未设对应点的位置。两端都接触仍可能在中间拱起。用实际网格核对全过程。
   - 接触刚体时，两侧都选了 LOD 后，在需要核对的 `patch` 组设 `review_mesh: true`。成品读回 `native_mesh_reviews` 按绑定和两侧 LOD 合并请求时段，检查整副蒙皮与实际刚体网格，包含组内没选中的部位。只检查请求覆盖的时刻。需要看建触前后时，让相应时段也落在核对范围内。默认关闭，不启动全身自动避碰。角色内部的相交用[成品检查](verification-and-knowledge.md)单独看。
   - 先看 `key_error_cm` 与 `between_keys_error_cm` 的峰值、发生时刻和样本数。键上已对齐、键间仍滑时，检查实际输出采样率、目标轨道的转向和两侧的格间插值。`from_chord_cm`、`target_chord_cm` 分别量出两侧偏离相邻键连线的程度，`relative_chord_cm` 量出二者偏差之差。只比同一时刻、同一对点。共同转弯可以很大，二者相对偏差依然很小。缺测不能算零。先查目标是否有误键，再根据有意保留的最快变化选择合适的输出采样率，重开后复核。持续增加 `grip` 不能恢复两个键之间丢掉的运动。
   - 多处同时接触时，把会相互挤压的分支放进同一求解，单独拉开其中一对可能把碰撞挪向另一对。接触目标与单侧让位可以使用不同时间段。只在需要持续保留间隙的部位延长让位，释放后复核邻近分支与躯干。
   - 组内用正数 `weight` 调相对权重，组间用 `strength`，`grip` 调相对速度。用 `fade_in_s`、`fade_out_s` 过渡，需绕开对面再接触时给出 `clearance_cm` 和对应点外法线。保持段仍用原间隙。短促相碰和持续握持用同一规则，区别在保持时长、切向意图与离开运动。软贴合不代替指定轴的硬锁，也不要求打开全网格自动避碰。

   用同一实际时刻重建双方局部点。握持段查多点覆盖、相对朝向和漂移；松开段查离开速度。若手只贴到球的边缘，先看掌面和近端姿势，再调各指相对旋转。支撑、夹持和多肢动作同理。

   **需要同时成立的关系。** 在同一绑定上查 `asset.find(at=绑定位置,want="rules",text="marker_groups",source="draft")`。按 `into` 写入 `marker_groups.<组名>`。`entry` 是填法示例，`existing_members` 只计示例成员，实际名称和有效时段取自草稿 `targets` 和 `contacts`。每个成员引用已有名字，保留原始控制和各自时段。更换参照时，若既有 `reference.space` 改为 `binding` 与 `bone`，在原 `space` 写 `{$delete:true}`，否则草稿合并后仍保留两种参照。先用反例核对成员是否够用。末端位置相同但翻面时，补朝向或偏轴标记。要求面接触时，用实际表面中心和边缘的局部偏移分别设目标，按共同接触期分组，核查各自误差。可移动的参照和支撑也要同步核对。组误差随求解阶段和目标一起加权，仍是软意图。

   需要近端配合时，按实际动作给近端设独立的目标和时段。仅为末端增加重复标记并不能说明近端应该怎样动。对照修改前后的同一小段，检查根部、支撑点和其他分支的最大单步位移及转角。若末端误差减小却新增全身晃动，检查姿态、参照和控制分工，避免继续缩小容差迫使其他分支代偿。

   例如两处贴合还要保持相对位置和朝向，在共同有效的显示帧范围内填 `{range:[0,18], targets:{reach_arc:{position:0.3}, A_heading:{orientation:2}}, contacts:{left_pad:0.1, right_pad:0.1}}`。数值为各项容差，按实际尺寸和可接受误差选择。空间位置、间距、接触用厘米，朝向用度，方向用单位向量弦长，投影用归一化画面距离。要分辨视线前后，再加 `depth_order:{stack:{near:"leading", far:"trailing", gap_cm:1, tolerance_cm:0.1}}`，两者须是同一光学参照下的投影目标。前后顺序不能证明遮挡或表面贴合。分离阶段另设有效的间隙或避让目标，别把已结束的接触延用到下一组。

3. **先找出误差从哪一步开始。** 用 `asset.find(at=绑定或具体骨的位置,want="rules",text="motion_analysis",source="draft")` 查原键突变、折返、静止段与刚性、保留轨覆盖。局部可加 `where={"frame":显示帧}`。先把原片帧号换成当前 Sequence 显示帧。`roles.active_actions` 是该骨锚点的目标，`component_spans` 是局部关节分量的随动或保留规则，两者可同时生效。沿返回的源键定位，先纠正错误的过点与时刻。静态链长估计、关节余量和未捕获的 `keep` 均不能单独证明不可达。 `where={"view":"intent","frame":显示帧}` 可直接在目标位置读取分组后每个成员的所求值、单位、源键和授权。此时尚未模拟。

   **先查实际求值路径。** 草稿预览读 `bone_preview_coverage` 各绑定的 `motion_solver`，提交读 `readback[].result.motion[].motion_solver`。普通逐骨稿应为 `formula`。`surface_relations` 是独立的表面关系路径，`archived_physics` 表示请求进入已封存的整段动力学。遇到后两者先核对本批次参与的所有绑定、场景和关系。单看 `auto_avoidance:false` 不能推断路径。

   改动后用指定草稿与帧做 Sequence capture。`asset.apply(mode="check")` 可能实际求解整窗，确认需要整窗校验时再用，日常查键与局部预览无需先跑它。在回执的 `bone_preview_coverage` 对比 `support_start_s`、`support_end_s` 和原始窗，再核 `native_keys`、`witnesses`、`compressed_times`、`unmeasured_surfaces`。改变关键姿势后同看相邻切线、支撑切换和受影响的参照链。`reused_playback_pairs` 指已验证可复用的播放观测对，不能当作删掉的求解帧。`formal:false` 的局部预览仅供编辑。`bone_preview.clips[].solve_ms` 只计该片段求解，另计整次预览和提交至保存重开的时间。控制、随动和接触共用骨链时，一起复核交接前后。若预览与目标偏离，按骨、时刻和参照调整相应目标或接触，保留原草稿与诊断以区分求解、写入和重开问题。 对同一草稿使用返回的绝对路径。`capture.image_execute` 返回异步操作时按 `operation.finish()` 读取生命周期，校验 `native_exited_success` 与 `cleanup_complete`。提交和重开分开计时。独立碰撞检查另计时间。

   用独立草稿缩短求解范围时，按合并后的数据检查每条主动时段、动作、接触和随动区间是否落在对应的上级范围内。短窗保留的旧条目裁到有效交集，短窗不用的旧条目显式删除。省略旧条目会继续继承其范围。

4. **保存动作源并验收成品。** 通过 `output.anim_sequence` 指定输出，新输出的创建草稿随动作源一并提交。重开源 Sequence，确认实际目标、分段、接触和输出引用可继续编辑。按[动画成品验收](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#动画成品验收)亲自原速看完最终输出，多绑定和道具须同场同步播放。再用保存的原生骨轨和实际网格核实幅度、节奏、接触及过渡，必要时查半帧。各条轨道读回正确不能证明合成动作正确。调用示例见 CMD 仓库的 `docs/active/t22_sequence_domain.md`，字段、单位和诊断见 Plugin 仓库的同名文档。

**分窗并回长动画。** 新建输出从 `start_frame:0` 起，长度由源窗决定。已有足够长度的动画时，优先让各段的 `output.anim_sequence` 指向同一工作副本。`start_frame` 填该段在目标原生采样率下的起始帧，不能直接照抄源显示帧。共享边界和重叠分量要在同一底轨上协调，必要时把接缝纳入共同求解窗。保留每窗完整回读作为对照。不要从不同版本的 `bone_tracks` 挑几根骨的 `RotKeys` 代替合片。同一局部旋转在不同父链下会得到不同的末端位置。重新打开长动画，从根沿父链合成到组件空间，在同一时刻带上道具和参照复算整组标记，检查首尾相邻原生键及半帧，再核对最终播放画面。

   预览读 `bone_motion_analysis`，提交后读 `readback[].result.motion[]`。先看 `motion_analysis` 中相应单位下的 `matched_loss`。核对 `native_points / points` 和键覆盖，按 `worst_native` 找实测最差采样，按 `worst_author_key` 找最差主动键。二者重合时看 `worst_author_key_at_native_peak`。沿同份回执的 `source_id` 定位动作，统一骨、时刻、参照及轴。不要拿不同峰值相减。

   在同一行依次看 `key_to_plan`（键到计划）、`sequence_error`（已有底轨偏离计划）、`candidate_error` 和 `native_error`（求解候选和实际播放各自偏离计划）、`candidate_to_native`（回写前后直接差）。候选已经偏了就查求解和意图之间的取舍。只有回写后才偏时查插值、压缩和合并。两侧 `*_chord_per_s` 用来定位反向或急停。`largest_retained_increase` 给出同目标在哪两次保留版本之间退步。`context` 内的刚性、接触、限位和表面观测只能提示排查方向。缺测项保留未知。

   对每个动作事件核对 `marker_groups.<组名>` 的范围是否涵盖实际建立、保持和释放。先看 `missing_s` 和 `members[].first_missing_reason`，再看 `satisfied_sides / measured_sides`、`satisfied_s`、`interrupted_s` 和 `longest_interruption`。`max_ratio` 取已观测成员的最大误差与容差之比，缺测时比值小于 1 仍不能认定整组达标。用 `worst_observed_term` 和 `at_s` 查共同失败时刻。短促事件还须核对采样实际落点和相邻半帧。未同时满足要回到失败时刻处理，不能只凭写入成功、最小间距或个别成员达标就沿用该段。诊断保持软反馈，制作验收按用户要求和实际画面判断。

   组内有同一参照下的直接父子骨位置目标时，读 `fixed_links[]` 的 `parent`、`child` 目标名。在 `worst_length` 及另列的 `worst_midpoint` 内对齐 `at_s`、`side`。用 `plan_length_cm` 对照同刻实播 `native_length_cm`。按该长度保持不变时，`max_ratio_floor` 大于 1 表示两个目标的容差无法同时满足，先回到目标角色重摆两端。长度误差很小而 `midpoint_error_cm` 大时，查共同参照、上游位姿和目标跟踪。两项峰值重合可只列前者。偏轴点、局部滑移等情况可能没有该项，不能据缺项判断目标可达。

在局部编辑后先对照底轨与输出的根、支撑和末端，尤其是首帧相对下一原生键的倾斜、高度和位移。出现整身突变时，定位首个变化的祖先及对应时刻。按读回的实际覆盖范围核对结果，关节越界、接触锁偏差和避碰残余分别查看。局部修正后复查相邻时刻。若目标值正确而候选已严重偏离，保留草稿、源片段和读回定位求解问题，勿仅换回根轨隐藏偏差。

两个原生键都合规时，插值和压缩仍可能偏出锁定平面。分开比较目标求值、限位内的姿势、写出的局部键和重开后的格间播放。记录时基、关节、限位、误差与对应帧，不靠放宽限位或直接改成品键处理。

   用 `soft_contact_readback` 核对各指定标记的间隙、切速与释放速度。点位贴合后仍须独立检查真实网格、接触覆盖与原视角。沿用已有骨轨前和最终合片、补轨后都要查实际版本的[全骨运动](verification-and-knowledge.md#保存后的全骨运动检查)，先前的发布回执只描述当时的版本。

   对 `patch` 查 `soft_contact_readback[].native.engaged` 的采样覆盖、向内或向外距离与保持期间漂移。再看 `native_engaged_patches.<组名>`。先核对 `complete` 和 `scheduled`，再核对 `worst_point_cm`、`correspondence_normal_deg`、`reversed_samples`。同一时刻各点都观测到只证明覆盖完整。缺少朝向读数不能当作零偏差。结合整帧和半帧的接触面两侧、物体运动、真实网格交线判断接近与释放，不能用一个点碰到、无遮挡单视角或一次没有交线代替整个接触。

`auto_avoidance` 省略或填 `false`。在[独立网格自穿插检测](verification-and-knowledge.md#骨骼动画网格自穿插)里选择实际保存的序列、网格与 LOD。覆盖整个交付动作，接触、极值、交接和疑似片段查相邻帧与半帧。长片可按原生帧号分批，保留边界覆盖。未测时段不能报无穿插。用见证面定位后先微调有余量的随动分量，必要时重摆主动姿势和参照；再对照原幅度、里外次序和接缝。检测只报告，不会改姿、自动贴合或阻止保存。道具和另一网格分开查。

#### 用表面关系编排交互

两组表面相抵用 `fit`，多条分支从间隙穿入用 `interleave`，包围关系可查 `wrap` 的适用对象。在已标定的定义里复用 `physics.sets`。整条分支可用 `{branch:{root:"实际骨名"}}`，查询后核对末端、表面和方向。需要确定哪两个材料点不能相对滑动时再写点对。普通包覆不必预填各关节对应哪个接触点。

1. 先完成上述网格、定义与限位核对，在实际绑定上设 `skeleton_definition`、时段和输出。在序列 `animation.hjson` 的 `["bone_animation",绑定名,"relations"]` 查 `asset.find(at=该位置,source="draft",want="addable",template=True,text=关系类型)`。按模式及双方集合选中候选，把 `entry` 并入 `into`。用 `want="existing"` 复核展开。查不到时先核对实际绑定与定义。
2. 关系继承绑定时段，也可用 `range` 缩短。用 `hold:[形成帧,保持末帧]` 安排接近、保持、退出。保持覆盖全段可先看静态姿势。延迟松开只改保持末帧。只有实际需要移动方向、压入或朝向时才加对应的独立目标。先查首个错误是在入口排列、受阻路径、保持、释放还是解码，再改那一层。
3. 同绑定姿势编排可从参考姿势出发，无需先造整段底轨。在提交回执的目标资产 `readback[].result.motion[]` 中看 `relation_review.relations` 的截面次序与真实面覆盖，结合 `material_motion` 的滑移、脱离和 `motion_checks` 的首处跳变，再看实网与原速。这里验收几何关系和运动。依赖物理响应或多参与者的关系可能进入 `archived_physics`；普通公式稿用两侧动作、物品轨和明确的接触条件表达。

公开 SDK 示例见 `UeAgentInterfaceCMD/docs/active/t22_sequence_domain.md` 的 `Request a surface relationship`。

#### 用局部目标形成接触

接触意图和保形方法见[用接触目标完成贴合](../../ue-essential-knowledge/references/06-animation-controlrig/bone-chain-contact-follow.md#用接触目标完成贴合)。在已有姿势上收握时，按[逐骨制作](#逐骨制作)设置底姿和要保留的分量，留出用于闭合和调整间隙的旋转分量。

- 使用 `targets.<目标>.bone` 的真实骨名，父相对目标的 `reference` 指向本绑定与实际父骨。按 `rules`、`where.frame` 取得起始量，填 `orientation.active.<区间>.actions.<动作>.keys` 的 `at` 与单位四元数 `value`（XYZW）。
- 先按接触区放好主弯折和覆盖。用局部锚点或姿态控制接近哪一片表面。在只有检测的路径中，直接把目标放进对方内部可能照样穿过。用可见截面和见证位置回调姿势，按需要加相对目标或局部间隙引导。检测器不会替作者求出恰好相切的位置。
- 分开查目标、实际骨链、原生写回与重开后的表面。保持段看贴合范围、相对方向及滑移，交接前后看双方的速度。用正面与侧面防止视角遮挡漏判。

#### 导入或恢复已有原生骨轨

明确要导入、恢复或直接修订已有成品骨轨时，打开输出 `Animation Sequence` 的 `animation.hjson`，核对原生采样格后修改指定 `bone_tracks`。例如导入已确定的局部旋转时只替换相应 `RotKeys`，保留 `PosKeys`、`ScaleKeys`。用 `asset.apply` 保存，按已保存轨道和实际网格执行[读回](verification-and-knowledge.md#抓握接触的读回)。

## 最小编辑

普通字段在所属类别的属性条目里修改 `value`，使用实际文件给出的键和类型。改名或换父级时沿原条目写入新名称、归属和所需变换。省略既有成员会保留该成员。删除绑定成员用 `{$delete: true}`；`null`、`[]` 和恢复继承按对应字段的规则表达。保留同名成员的完整可读键和已有相对文件引用。

资产内容与预览可单独提交。在已打开的资产中修改 `preview/` 再用 `scope="preview"`，两部分都需提交时使用 `scope="both"`。截图消费已经生效的视图和设置。网格生成、外部文件导入、资产包删除及播放沿各自公开入口。Control Rig 烘焙和 Sequencer 采样可从[预览截图与时间轴](preview-capture.md)进入。

### Level HJSON 第二步检测

1. 关卡摆放用 `asset.open(at=地图包, profile_id="scene_editing")`。按 `level.hjson` 定位 Actor、组件、变换、挂接、网格或材质覆盖。原生灯光亮度、衰减半径和后处理体的完整 Settings 也在此范围。需要碰撞、物理、其他灯光、PCG 或建模配方时用 `asset.open(at=地图包)` 打开另一份完整草稿。两份草稿分别按返回的 `draft` 查询、重开和提交，未导出的字段保留原值。
2. 让目标地图处于当前 Editor 世界，再对该草稿调用 `world.scene_context`。用 `workspace_root` 传实际 `draft`，并选择 `surface_overlap`。省略 `regions` 时检查草稿改动影响的旧位置、新位置及邻域；需要限域时显式提供世界坐标区域。
3. 需要独立的区域粗查或其他几何事实时，使用 `world.geometry_overlap`，按命中、覆盖与限制解释结果。
4. 用 `asset.apply(drafts=[draft])` 提交。重面检查在第二步报告，常规提交无需绑定或重跑该项。

```python
result = client.world.scene_context(
    input={"workspace_root": draft, "surface_overlap": "fragments"},
)
result.raise_for_error()
surface = result.payload["analysis"]["surface_overlap"]
```

`exists` 可以在首次确认重面后返回，`fragments` 返回分组位置。结合 `presence`、`region_coverage_complete` 与 `limitations` 判断同向共面、近面和未查范围。`absent_in_examined_source` 仅覆盖本次检查的来源与区域。拟改布局和提交后实际结果各自读回。参考[完成面与连接](../../ue-essential-knowledge/references/07-world-level-rendering/blockout-and-traversal.md#完成面与连接)及 CMD 仓库 `docs/PYTHON_SDK_AND_CLI.md` 的关卡编辑章节。

<a id="导入"></a>

## 提交与恢复

需要预检时用 `asset.apply(drafts=[draft], mode="check")`，直接提交时省略 `mode`。逐骨草稿可能触发整窗求解，局部调整按[逐骨制作](#逐骨制作)查询与预览。检查业务 `status` 及 `issues`，沿诊断返回的文件、键和行列修正。已生效的可编辑结果会回到对应文件。在 UE 中独立保存的修改可通过 `asset.open(at=draft)` 合并到同一草稿。不同字段保留各自变更。出现同字段冲突时，根据 `opened`、`current` 和 `desired` 决定目标值。确认保留草稿值时，把对应 `at` 和已查的 `current` 传给 `resolve`，UE 值更新后重新确认。

部分提交依据逐资产、逐范围状态处理，已经保存的原生动作只核实一次。若返回 `draft_refresh_pending` 且确认原生已保存，解除占用后打开同一草稿补发布。继续只读受影响的业务文件，其他草稿保留各自的编辑状态。编译、保存、重载或原生归一化按领域结果判断，作者文件自身不能证明应用成功。只补当前作品需要的读回，见[验证与知识](verification-and-knowledge.md)。

## 项目设置与外部来源

项目设置使用设置索引及原生设置更新。用 `project.settings` 的 `project_settings.index` 和 `project_settings.page` 定位真实 section 和字段。设置效果区分已保存、实时生效与需重启。

从外部文件导入时，SDK 的 `client.external_source.from_project("fixtures/Walk.fbx")` 按连接项目的根目录定位本机源文件。FBX 动画导入的目标包可为 `/Game/Animations/Walk`，骨架则取已有 UE 资产的引用。后续使用导入结果中确认的目标。Fab 下载和导入的实际资源路径见 [Fab 资源](fab.md)。项目设置与外部导入合同分别见 Plugin 的 `docs/active/t06_non_hjson_query_migration.md` 和 CMD 的 `docs/active/t28_external_factory_import.md`、`docs/active/t60_hjson_external_input_domain.md`。

遇到重构前生成的目录，先保留草稿与已有回执。需要恢复时按本项目开发版的兼容合同确认实际工作区格式和保存状态。默认从新入口开始新的编辑任务。

## 仅保存既有资源

后续 Editor 操作留下 dirty 资源时，用 `editor.save_resources` 保存指定资源。`resource_refs` 使用持久资产的包或对象路径，也可取 `editor.dirty_resources` 返回的引用。检查逐项 `status`、失败项 `reason` 与 `remaining_dirty_resources`，只补保存仍待处理的资源。需要关闭 Editor 时使用正式生命周期 runner。
