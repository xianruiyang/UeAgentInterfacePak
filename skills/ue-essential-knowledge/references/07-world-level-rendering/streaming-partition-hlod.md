# 流式关卡、World Partition 与 HLOD

[区域边界](scene-production-stages.md#加载边界与性能组织)依据资产负担、可见范围和使用路线确定。制作早期遇到跨区依赖就纳入布局。正式分区需结合代表性资产与目标平台验证，已有工程沿用其加载方式。

传统流式关卡由持久关卡关联多个地图包。为优化性能而划子关卡时，按玩家进出时能一起加载、卸载的空间划分，让离开视野、碰撞和导航需求的区域释放不再需要的内容。沿玩家可走的路辨认边界，尤其留意隔层对望、双向捷径和跨区移动平台。守卫、机关、灯光等编辑分类用 World Outliner 的 Actor 文件夹，可在各区内继续分组。按 Actor 类型分包或沿坐标一刀切，本身不会随玩家进出卸载内容。

**让玩家察觉不到区域切换。** 从玩家最早可能看见、听见、落脚或操作内容的位置倒推，按最快合法走法和目标平台的加载耗时提前请求，让相应的画面、音效、碰撞和交互在用到前就绪。相邻区域的预载范围应重叠，离开时留出能立即回头或折返的缓冲。玩家在高台驻足、乘升降梯途中或透窗跨谷张望时，仍要保留当时可感知、可接触的内容。待这些需求消失且进度可恢复再卸载，避免用额外的门或强制减速遮掩过晚的加载。

让真正跨区需要的基础内容随持久关卡常驻，或为远处仍看得见的轮廓保留远景表示。把需要延续的进度与区域实例分开，例如桥已放下的状态可以常驻，桥体重新加载时据此恢复姿态与碰撞。Always Loaded 子关卡随持久关卡驻留；仅将对象移入这类包不会减少驻留。Actor 所属 Level 决定保存位置，关卡放置变换决定组合后的空间位置。解除关联与删除地图资产也具有不同影响。

World Partition 在一个持久 Level 中按空间网格组织内容，运行时根据流送源加载单元。Open World 等模板可以直接创建分区地图；已有普通 Level 则需要独立的原生转换流程。Enable Streaming 只控制已存在 World Partition 的流送行为，开启它不能把普通地图转换为分区地图，关闭它也不转换回传统子关卡。Actor 的空间加载设置决定它是否参与空间距离加载，Data Layer 状态还可能影响其加载资格。外部 Actor 包允许分开保存 Actor，但 Actor 仍属于该分区地图；仅使用外部 Actor 保存也不等于启用 World Partition。见 [Epic UE 5.6 World Partition](https://dev.epicgames.com/documentation/en-us/unreal-engine/world-partition-in-unreal-engine?application_version=5.6)。

Data Layer Asset 定义可复用的层类型，地图中的 Data Layer Instance 保存该世界的层配置，Actor 再引用其所属层。Editor 层与 Runtime 层职责不同；初始运行时状态是持久配置，Editor 临时加载/可见状态只服务编辑。改变后者不能证明运行时激活或卸载。见 [Epic UE 5.6 Data Layers](https://dev.epicgames.com/documentation/en-us/unreal-engine/world-partition---data-layers-in-unreal-engine?application_version=5.6)。

HLOD 为未加载区域提供远景表示。HLOD Layer 保存生成方式及层级、单元大小和加载范围等设置；Actor 可以指定 Layer，地图也可以提供默认 Layer。设置引用与原生生成是两个阶段：已有 Layer 资产不代表代理内容已经生成。Instancing 产生实例化表示，Merged Mesh 和 Simplified Mesh 分别合并或合并后简化网格；生成结果和效果应按所选类型判断，不能要求所有类型都生成独立代理网格。见 [Epic UE 5.6 World Partition HLOD](https://dev.epicgames.com/documentation/en-us/unreal-engine/world-partition---hierarchical-level-of-detail-in-unreal-engine?application_version=5.6)。

在允许的运行环境，沿代表性玩家眼位和最快合法路线检查首次进入、离开和回访，包括抬头、回头或立即折返。将玩家所见所闻、脚下支撑、交互与引导，对到同一时刻的请求、实际 loaded/visible、碰撞与交互就绪、卸载及帧耗时。体验上应没有突然刷出或消失、黑屏、表面跳变、声音或引导中断、失足穿空或可感卡顿；回访时机关也应保持应有状态。无感结论限于实际观察的路线、状态和目标平台。说明性能收益时，再比较同条件下的驻留内存与帧耗时。只查过 Editor 配置、保存结果或预载状态时，运行时体验仍待验证。
