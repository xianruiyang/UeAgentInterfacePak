# 光源、材质与间接照明

用于光源选型、亮斑与暗部失衡、材质响应以及GI方案选择。空间主次、曝光和正式画面由[光照、材质与曝光](lighting-and-exposure.md)维护；阴影与时域细节见[阴影、视图稳定与渲染成本](lighting-shadows-and-view-stability.md)。以下技术条件以UE5.6官方资料为基准，其他版本或渲染路径需按实际支持核对。

## 光型与配光先于强度数字

| 光源 | 适合表达的关系 | 选择时保留的区别 |
| --- | --- | --- |
| Directional | 太阳、月光等近似平行的远处主光 | 朝向决定大范围形体与阴影，不按局部点光的半径理解 |
| Sky Light | 天空/环境的方向性照明与反射信息 | 遮蔽、捕获内容和GI方案影响室内结果，不等于在所有房间放无阴影白色底光 |
| Point | 局部向四周出光的灯泡、火头或聚合近似 | 近墙亮斑、自遮挡和对不需要区域的贡献也会出现 |
| Spot | 有方向的灯具、引导或受限受光区 | 锥角、朝向、距离与单位共同决定能量分布；不是免费覆盖整间房的填光 |
| Rect | 窗、屏幕、面板等矩形源的近似 | 不在所有Mobility/渲染路径下都是完整面积光；宽高影响什么需核实际实现 |

光型与Mobility分别选择：Static/Stationary的Lightmass预计算职责，不等于Movable的动态直接照明；Movable也不自动提供间接照明。[Epic：Light Types and Mobility（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/light-types-and-their-mobility-in-unreal-engine?application_version=5.6)

UE5.6 Rect文档区分Lightmass对Static/Stationary面积的采样与Movable的中心发光/高光尺寸表现，并提示Forward路径限制。因此“矩形灯匹配窗口”只能是选型线索，不能据源宽高保证光绕过遮挡或产生预期软影；涉及其他阴影实现时另核其支持。[Epic：Rectangular Area Lights（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/rectangular-area-lights-in-unreal-engine?application_version=5.6)

## 光度、尺度与衰减

先识别实际光型、组件世界位置/方向、`IntensityUnits`及反平方衰减状态，再比较Intensity。不能把Actor原点等同附属光组件光心，也不能把所有Intensity数字统称lm。Directional常用lux；局部光可用lm、cd或Unitless，它们表达的量不同。

反平方衰减下，距离改变照度，Attenuation Radius主要截断贡献，不会使半径内均匀明亮。Spot用lm时同一总光通量集中到更窄锥角可产生更高照度；不能只复制Intensity比较不同锥角、距离或光型。关闭反平方属于另一种配光选择，其单位和衰减参数须随之理解，不能继续套物理单位的比较。[Epic：Physical Lighting Units（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-physical-lighting-units-in-unreal-engine?application_version=5.6)

SourceRadius/SourceAngle等源尺度影响高光及受支持阴影的半影，不是照明范围或曝光。扩大源不能代替改变实际出光方向、衰减和遮挡；宽大源接近遮挡物也可能增加采样困难。IES或Light Function可用于匹配灯具配光/图案，但它们不改变实体开口或自动修复光心被灯罩封住的关系。

角色或特定部件不吃直接光时，优先核对实际网格组件与光源组件的世界变换、衰减范围、遮挡、显隐和光照通道。通道须在灯与接收组件相交，UE5.6这一路径作用于符合条件的动态不透明直接光；诊断GI、反射或透明材质需回到各自路径。角色蓝图、场景实例和武器附属件可能使用不同组件或材质槽，查实际消费者。[Epic：Lighting Channels（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-lighting-channels-in-unreal-engine?application_version=5.6)

## 材质不是被动的“接受亮度”

对标准PBR表面，Base Color/反照率影响表面与反弹颜色；Roughness控制镜面瓣宽度和清晰度，不能把高粗糙度解释为所有材质都变成漫反射。Metallic影响金属与非金属的能量分配；不要用降低全部Specular来抹掉正常反射，也不要把物理测量表当所有风格的固定数值。[Epic：Physically Based Materials（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/physically-based-materials-in-unreal-engine?application_version=5.6)

仅某一材质异常时，区分反照率、粗糙反射、自发光、纹理色彩空间与着色法线；同向墙面受光不同也可能是Normal输入空间错误。Normal只改变着色的边界见[材质原理](../04-materials-shaders/index.md#法线表面凹凸与几何位移)，不能通过加灯抵消错误法线，也不能由着色凹凸反推真实几何或碰撞。

深色服装和武器先看源底色是否已经带有烘入的暗影，及遮罩、法线和色彩空间是否正确。衣物与涂层、裸露金属可在一个材质中各有响应，视觉上像甲片并不说明 Metallic 输入及实际槽位已经正确。材质只做有依据的局部调整，保留身份、颜色与原始贴图用途；若中性代理有清楚受光而正式材质仍暗，再区分真实低反照率、烘入颜色和反射内容不足。以角色在正式环境中的结果决定改材质还是改入射光。

Emissive可以只让自身明亮，也可经适用的动态GI或静态烘焙向环境贡献；Bloom不证明出光。`Use Emissive for Static Lighting`属于相应Lightmass输入，不是Lumen动态出光开关。小而极亮的发光体能否稳定照亮环境，要看所用表示与采样，不靠无限提高Emissive代替合适光源。[Epic：Emissive Material Input（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-the-emissive-material-input-in-unreal-engine?application_version=5.6)

### 天空、反射与间接漫反射分责

天空看起来改变，不代表Sky Light的捕获已经更新。Static烘焙、Stationary/Movable的捕获或Real Time Capture有不同更新与成本；光照、反射捕获和主视图可见天空也可能取不同内容。按实际时段变化与室内遮蔽选择，不以不断增大天空强度替代局部受光。[Epic：Sky Lights（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/sky-lights-in-unreal-engine?application_version=5.6)

要区分天光输入过弱和室内遮蔽，先比较开敞但背主光的地面或人物，与同来向看进封闭空间时的相应表面。核实际Cubemap、颜色、半球处理和参与的间接照明，给予足以辨别贡献的可逆对照并等待实际GI更新；非常小的画面变化只能说明该次试值。开阔阴影恢复后，再为门内、深室或受墙挡住的路线组织环境反弹；强直射只影响受照亮面时，压低主光本身不能补回侧背信息。

已经有可用天空输入且大量遮挡内表面仍失读时，Lumen的 Skylight Leaking 可用作有意的暗部补偿。它取当前 Sky Light 的部分能量，距离参数影响补偿达到全量的距离及遮蔽观感，色调改变补偿颜色。旧天光很弱时的小幅试验不能代表新的天空基线。先保亮面细节和门槛遮挡再选择补偿量，比较室外背阴、封闭室内和过渡区。补偿应读成环境底光；需要方向感或亮斑的区域仍由[可推断的光源](lighting-and-exposure.md#光源依据)承担。[Epic：Lumen设置（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-global-illumination-and-reflections-in-unreal-engine?application_version=5.6)

镜面环境反射与间接漫反射是不同贡献。金属或光滑面黑暗、缺少环境层次时，先区分反射内容与照明；不要只加漫射补光。Reflection Capture是静态cubemap的近似投影，影响范围、投影形状和相邻房间光照会带来误差；SSR、Lumen反射等另有视野与路径限制。按材质、运动和成本选方案，不把静态捕获当动态GI。[Epic：Reflection Captures（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/reflections-captures-in-unreal-engine?application_version=5.6)

## 按动态需求与设备选择间接照明

| 方案 | 能承担的职责 | 不能省略的代价或边界 |
| --- | --- | --- |
| Lumen动态GI | 对动态光照与场景变化作响应 | 平台、RHI、软件/硬件追踪、表示覆盖与当前质量条件；不是项目勾选后处处自动生效 |
| Lightmass预计算 | 适合可预计算的环境与反弹光 | 构建数据、lightmap UV/分辨率和内存；光或场景变化不能假定立即重算 |
| Stationary与预计算环境 | 保留部分动态直接照明与预计算间接 | 关灯不自动重算已烘焙间接；仍受灯型、重叠、阴影与构建约束 |
| 较低成本环境光与有目的的局部配光 | 在目标设备预算内维持形体、路径与角色可读 | 不能冒称完整动态反弹或等价遮蔽；需按该方案真正完成画面 |

Lightmass可为静态表面预计算复杂光交互；移动角色可通过Volumetric Lightmap接收预计算间接。构建后的数据、动态直接光与角色采样分别负责，不能把灯改成Movable就认为GI随之获得。UE5.6传统VLM流送路径要求persistent及相关streaming sublevels一起构建，不能把各子图独立烘焙后随意组合当成角色跨区受光连续。[CPU Lightmass（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/cpu-lightmass-global-illumination-in-unreal-engine?application_version=5.6)、[Volumetric Lightmaps（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-lightmaps-in-unreal-engine?application_version=5.6)

Stationary可在运行时改直接光的强度/颜色，但若开关还要求反弹光同步变化，应选能承担该变化的动态间接方案或明确接受近似；只改Mobility不足以实现这一语义。[Epic：Stationary Light Mobility（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/stationary-light-mobility-in-unreal-engine?application_version=5.6)

### Lumen的生效条件与表示

项目方法只是选择的一层。实际View后处理、质量档、相关ShowFlags、平台/场景及软件距离场或硬件追踪条件共同影响功能。UE5.6默认Low/Medium质量档关闭Lumen特性；项目或运行时覆盖又可能改变它。配置解析不能冒充当前View的最终GI证据。软件与硬件路径的前提不同，不把其中一条的Shader Model、距离场或GPU要求泛化到所有GI/阴影。[Lumen Performance Guide（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-performance-guide-for-unreal-engine?application_version=5.6)

Surface Cache用有限Cards表示表面，大型复杂室内聚合体可能覆盖不足；增加Cards也不保证解决。必要时按墙、地、顶等结构拆分，保留坐标、材质和碰撞职责并退出旧对应面；不要机械拆散所有物品。薄面、距离场或极端缩放问题不能仅靠加灯补偿。屏幕追踪具有视角依赖，大幅间接增强与小发光体可能不稳定；这与最终渲染网格本身是否正确不同。[Lumen Technical Details（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-technical-details-in-unreal-engine?application_version=5.6)

`IndirectLightingIntensity`是所用照明路径的间接贡献倍率，不是独立发光。若降低同一灯Intensity又按反比提高间接倍率，可能主要保持原间接输入，而不是让暗部获得更多光。实际结果仍依赖GI是否参与、遮挡、材质和更新；不把无变化直接判成属性失效，也不持续叠加倍率掩盖未知。某些路径的大幅间接增强还会带来视角依赖，调参须回到实际组合。[Rect Light属性说明（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/rectangular-area-lights-in-unreal-engine?application_version=5.6)

Lumen GI、lightmap间接和反射方案不能任意视为可叠加的同一功能。选择混合或替代时，按当前版本的支持决定谁承担静态环境、动态物体、反射与遮蔽；不以单张静帧或一次配置保存承诺全部条件已经满足。
