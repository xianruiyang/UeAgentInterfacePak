# 世界、关卡与渲染

构思场所时，从[场地、用途与构造](scene-production-stages.md#概念设计)出发，同时用[区域内活动与开闭状态](level-layout-and-player-guidance.md#从场所到可玩的区域)推演玩法。开始搭建时，用[完整空间与邻接](scene-production-stages.md#关卡白盒空间职责尺寸与连接)对照实际体量；要判断能否通行或绕过前置，从[实际落脚与动作链](blockout-and-traversal.md#从一个实际落脚走到下一个)查证。继续换资产时，查[替换时继承的关系](scene-production-stages.md#替换与衔接)。

| 当前问题 | 知识条目 |
| --- | --- |
| 场地、用途与历史如何形成完整建筑，内外和上下怎样相接，各阶段继承什么，何时修局部、做样段或回设计 | [关卡设计与场景制作](scene-production-stages.md) |
| 主体空间里的活动、初见与进出、路线次序、合法捷径与意外绕行、遭遇引导及空间记忆 | [关卡路线结构与玩法选择](level-layout-and-player-guidance.md) |
| 按真实角色和状态复现通行，核净空、完成面、接缝、实际碰撞与机关运动 | [白盒、通行与机关空间](blockout-and-traversal.md) |
| 可玩相机明暗、光源与光度、材质/直间接与GI方案、曝光/环境表现、阴影与时域稳定和成本 | [光照、材质与曝光](lighting-and-exposure.md)，按疑点补读其光源/GI或阴影引用 |
| 透视与正交、FOV、取景、遮挡、编辑器视图与玩家相机 | [视口投影与取景](viewport-projection-and-framing.md) |
| 玩家入口、控制关系、关卡机关状态、检查点与存档 | [游戏框架与状态](../10-gameplay-framework/index.md) |
| 子关卡归属、Editor 与运行时流送、WP 空间加载、HLOD 配置和生成 | [流式关卡、World Partition 与 HLOD](streaming-partition-hlod.md) |

判断路线可读性、遮挡和加载变化时，从玩家视高按实际移动节奏连续观察进入、转向、通过和回望。记录地标何时可见、岔路何时可辨、遮挡解除前后是否闪现、停顿或断音。对照前后版本时保持路径、速度、视野与曝光可比。采样缺口先与帧时间和加载事件核对。编辑器漫游能说明取景，实际通行、运行时流送与声场切换应依据相应运行状态。

World、Level、Actor 与 Component 的对象关系见[核心概念](../01-core-concepts/index.md)。本目录只展开会改变设计选择的关键关系，不是Lumen、Nanite、Virtual Shadow Maps、Landscape、Water等系统的完整手册；具体支持与限制按所缺问题查对应版本资料，不从某个白盒案例推导通用渲染或流送配置。
