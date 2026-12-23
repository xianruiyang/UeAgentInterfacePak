# 阴影、视图稳定与渲染成本

用于阴影方式、软硬变化、噪声、AA与时域结果、光照性能及分区一致性。空间明暗与曝光见[光照、材质与曝光](lighting-and-exposure.md)，GI与材质表示见[光源、材质与间接照明](lighting-sources-materials-and-gi.md)。以UE5.6原理为基准，默认值和能力必须区分版本、平台及实际渲染路径。

## 阴影方案与投影职责

灯的Mobility、GI和阴影方法不是同一个开关。预计算光影承担静态关系；传统Shadow Maps/CSM、Virtual Shadow Maps、Distance Field或硬件光追阴影各有几何、距离和平台边界。项目选择某方法，不代表所有灯、材质和几何都使用同一条路径；移动或变形对象也不能依赖一份不更新的静态阴影。

CSM按方向光与相机距离分配级联，不能把它的距离/级联参数套到已生效的VSM局部灯。Distance Field阴影依赖距离场表示，适用的刚体和远距组合与骨骼/变形对象不同；硬件光追还承担加速结构更新与光线成本，Nanite fallback也可能与屏幕几何不同。按当前路径选择表示，不能把漏光一律归真实网格破洞。[Directional Lights](https://dev.epicgames.com/documentation/en-us/unreal-engine/directional-lights-in-unreal-engine?application_version=5.6)、[Distance Field Soft Shadows](https://dev.epicgames.com/documentation/en-us/unreal-engine/distance-field-soft-shadows-in-unreal-engine?application_version=5.6)、[Hardware Ray Tracing](https://dev.epicgames.com/documentation/unreal-engine/hardware-ray-tracing-in-unreal-engine?application_version=5.6)（均为5.6）

VSM适合高细节几何与动态光，仍依赖实际页覆盖、缓存和受支持投影；其他阴影或光追可能接管部分内容。选择应消费场景变化与目标设备，不把“最高级名称”当质量或性能保证，也不因为灯过多就默认全关阴影。[Epic：Virtual Shadow Maps（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/virtual-shadow-maps-in-unreal-engine?application_version=5.6)

灯具、家具、建筑与角色的投影有不同作用。改变某组件的Cast Shadows通常影响它对多盏灯的投影，不等于只排除它对一盏灯的遮挡。关闭局部装饰投影可以是有依据的近似，但要保留所需的支承、接触和空间信息；不能用它修重复外露面或错误法线。

遇到灯下的大块怪影，可用一次同位、可恢复的单灯投影对照判断这盏灯是否产生该影，再从真实发光位置到暗区核对底盘、遮罩、梁或其他投影物。关影有效只能定位到该灯，具体遮挡者需几何或其自身的对照确认。因果成立后优先修灯具结构、有效出光或反弹位置，让该光仍承担需要的投影。

## 半影、采样与路径变化

光源角尺寸/SourceRadius与遮挡、接收表面的距离关系决定软影形态。SMRT的ray数影响噪声，设为0会退为单次硬影；过大的源尺度也可能增加漏光、扭曲和缺页问题。阴影硬不必然是质量差，正常接触硬化也会形成软硬差别；先明确形态是否符合实际源与几何。

不要按相似字段名调参：UE5.6 SMRT的局部源半径消费与BRDF的SoftSourceRadius不是同一职责，后者不能当等价软影旋钮。Contact Shadows是逐灯的屏幕深度射线，不是AO或完整世界遮挡；射线长度与世界单位选项影响含义，VSM已有足够接触细节时也未必需要再叠。AO不能替代直接光投影。[Epic：Contact Shadows（5.6）](https://dev.epicgames.com/documentation/unreal-engine/contact-shadows-in-unreal-engine?application_version=5.6)

UE5.6 OnePass对每像素/cluster tile可完整过滤的局部阴影灯有限制，超出者可能用单次硬查询，从而出现不连续。它只是候选机制：全关卡灯数、CPU衰减球计数、一个上限值或无日志警告不能证明GPU列表溢出。文档默认值也可能滞后于本机实现，应区分来源与实际值。参见上述VSM文档的SMRT与One Pass Projection章节。

该过滤灯编码限制与VSM物理页池不足是两种问题，不能将一项预算告警当成另一项已经成立。

阴影偏移、接触阴影、距离裁剪和传统CSM级联也会改变接触或远近关系；不要一见黑线就增大Bias、加厚几何或增加整场采样。先按当前实际方法判断，再修改能解释该现象的参数。仅有某个全局控制值，不证明最终pass选择、某灯的实际投影或每像素状态。

## AA与时域是正式渲染方案的一部分

FXAA等空间方法与TAAU/TSR等时域方法使用的信息不同；后者利用历史、运动和遮挡显露信息，在边缘与高频细节稳定、拖影和细节保留之间取舍。MSAA的Forward适用性与几何边缘采样，也不等于处理了材质高频。根据渲染路径、目标分辨率和设备选择，不强制所有项目None、TAA或TSR；版本文档的支持表与本机可能有差异，不能仅按名称保证所有平台可用。输出像素数与内部渲染分辨率不是一回事。[Anti-Aliasing and Upscaling](https://dev.epicgames.com/documentation/en-us/unreal-engine/anti-aliasing-and-upscaling-in-unreal-engine?application_version=5.6)、[Temporal Super Resolution](https://dev.epicgames.com/documentation/en-us/unreal-engine/temporal-super-resolution-in-unreal-engine?application_version=5.6)（5.6）

几何是否存在重复外露面，与正常AA能否改善合法几何的稳定性，是两项判断。AA不能代替[准确接缝与面所有权](blockout-and-traversal.md)，无闪烁也不是无重面的证明；反过来，禁止AA掩盖重面不等于永远禁止合理AA。时域重建可改变噪声的可见程度，但不能凭AA=None就定因某次阴影硬切换。

动态疑点需覆盖实际变化过程：相机运动、光或物体变化、GI更新、阴影缓存、曝光适应与历史重建都可能参与。固定机位可隔离部分变量，却可能漏掉运动时的问题；一次稳定短窗或静态A/B无差异，不等于原问题解决。临时单变量对照只证明当前改变的贡献，不能自动定成唯一根因。

## 实际视图与证据层

区分以下内容，不要求每次全部读取：

- 项目、Device Profile、Scalability和相机/Volume配置：说明期望或默认，不一定是当前运行值。
- 当前View的质量、显示标志、后处理、平台和可观测渲染值：说明它能观测到的生效条件，仍可能不是最终pass或逐像素事实。
- 同一目标的实际画面与时间过程：说明观察到的结果；捕获条件、背景限制与历史状态不同可能影响比较。
- 真实表面、材质/阴影表示及其覆盖：用于解释几何或表示原因，不能用碰撞代理、AABB或只读到的部分范围代替最终渲染。

工具只公开某个ShowFlags子集或配置页时，不能据缺省字段判其他功能关闭。取得数值也不等于需要改它；无法观测的最终条件保持未知，不用反复调参或新增全局工具来回避场景判断。实际采集与恢复由操作skill维护。

排查跨空间的光照异常时，先沿当前生效路径为受影响表面建立因果。配置和视图一致时，把实际光源及遮挡、材质槽/纹理、GI和反射覆盖、阴影表示、曝光/调色与雾分别定位；画面随距离、来向或加载改变时，再追相关质量覆盖、网格表示、光源与遮挡的加载归属及历史。用相同来向的原生画面和能区分假设的短对照选择改动；当前路径未启用的分支无需启用试验。以实据分别说明场景实修、已排除影响及需要运行才能确认的范围。

## 体积雾与快速变化的照明

体积雾能表达空气密度、深度和光束，靠近镜头的浓雾也会吞没轮廓。其相机视锥体素与时域重投影可能使快速变化灯产生拖尾；这不自动是AA或几何重面。可按光的用途减少特定灯的体积贡献，而非无条件关闭整个雾或光源。体积阴影、体素分辨率和局部Volume过绘都有成本；普通表面阴影参数的支持不能直接套到雾。[Epic：Volumetric Fog（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/volumetric-fog-in-unreal-engine?application_version=5.6)

## 成本与加载一致性

预算从目标设备、实际内部/输出分辨率和体验目标出发，不把官方主机示例帧率变成每个项目的硬门槛。灯数只是线索；屏幕影响范围、重叠、投影几何、动态变化、雾和所用渲染路径共同影响负担。缩小无意义影响范围、减少重复贡献或合理分配投影职责，通常比给每个暗角再加一盏大半径投影灯更有针对性；不要据此机械关闭必要阴影。

区分生成/更新阴影深度与投影过滤：前者受新页/失效范围、caster几何和提交影响，后者受屏幕覆盖、重叠灯与ray/sample影响，处理方向不同。硬件光追另有BLAS/TLAS更新、遍历与形变/重叠实例负担，不能把切换阴影方法当无成本修复。[Epic：Ray Tracing Performance Guide（5.6）](https://dev.epicgames.com/documentation/en-us/unreal-engine/ray-tracing-performance-guide-in-unreal-engine?application_version=5.6)

灯移动/转动、投影物运动或变形、内容加载可能影响阴影缓存和GI表示更新。流送减少驻留，不保证当前可见区域便宜；同一大范围灯仍可能影响多个区域。按[加载边界与性能组织](scene-production-stages.md#加载边界与性能组织)选择实际依赖：灯、投影壳体、天空/反射内容和局部后处理须承接正常进入、回返与传送，不能只卸遮挡几何却保留不合适的照明，也不靠阶段文件夹声称加载已解决。

Always Loaded子关卡主要提供组织，并不按流送体积自动卸载省内存。HLOD/LOD替换和纹理Mip流送还可能改变轮廓、开口、材质或阴影观感；源纹理4K不等当前采到4K，proxy简化也不能破坏所需门窗与受光。按实际转换范围保留连续性，不把所有明暗跳变都归阴影算法。[Level Streaming Overview](https://dev.epicgames.com/documentation/en-us/unreal-engine/level-streaming-overview-in-unreal-engine?application_version=5.6)、[HLOD](https://dev.epicgames.com/documentation/en-us/unreal-engine/world-partition---hierarchical-level-of-detail-in-unreal-engine?application_version=5.6)、[Texture Streaming](https://dev.epicgames.com/documentation/en-us/unreal-engine/texture-streaming-overview-for-unreal-engine?application_version=5.6)（5.6）

不同GI、阴影和后期质量档可能改变外观与稳定性，按实际目标档完成画面，不先用高成本单镜头调出结果再假定低档自然保持。已有代表内容的有效性能证据可反馈选型；未测运行帧率、显存或加载过程时保留边界，不为文档完善额外启动场景或新增固定验证矩阵。
