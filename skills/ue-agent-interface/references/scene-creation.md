# 场景制作

## 场景创作、按图还原与验收

按交付范围选读。只讨论设计时留在设计层。已有设计从当前问题接续。

**完整关卡的美术白盒要能从头玩到结局。** 先按[可玩内容与状态承接](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#可玩内容与状态承接)确定玩家实际能做什么，再把一次完整行动连同失败、反馈、恢复做进代表场所。只有明确限定的布景、局部或构图任务才按局部交付。

强调弱引导时，先在[不透露路线的试玩](../../ue-essential-knowledge/references/07-world-level-rendering/level-layout-and-player-guidance.md#局部决策与引导)里查玩家为何行动。类魂箱庭另见[从冒险到返回](../../ue-essential-knowledge/references/07-world-level-rendering/interconnected-action-levels.md)。

- **从无到有**看[各阶段做到哪里](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#从背景到具体场景的设计链)。多区域先定[全局关系](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#全局设计)，选一个代表性场所做深再扩展。单个场所从[活动、画面和玩法](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#局部设计)构思。
- **画面创作**看[视觉设计](../../ue-essential-knowledge/references/07-world-level-rendering/scene-visual-design.md#视觉设计)。**按图还原**先看原图，按[参考图还原](../../ue-essential-knowledge/references/07-world-level-rendering/scene-visual-design.md#参考图还原)找机位与大形。还原可探索空间时，另处理单图看不到的接面和走法。
- **已有布局**按[白盒目标选形体与刻度](scene-actors.md#白盒与尺度)。可玩内容把[关键行动](../../ue-essential-knowledge/references/07-world-level-rendering/level-layout-and-player-guidance.md#从场所到可玩的区域)落实到[对象与行为](scene-actors.md#把设计约束落到对象和-workspace)。
- **已有场景**仅改布局用[地图与摆放](level-edit.md#地图与摆放)。换资产用[替换与引用](scene-replacement.md#资产替换与引用承接)。只看效果直接[取景核对](scene-view.md#核对画面)。

## 从空间设计到UE搭建

按[二维与三维分工](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#二维与三维如何配合)找出最影响布局的疑问。用[简化形体](scene-actors.md#白盒与尺度)把活动占用、空间边界、遮挡、邻区与主要光照放在一起，从[目标视角](level-edit.md#看场景)看实际组合。已知关系可合批，独立小改直接完成。

逐区试摆带上邻区的遮挡和阻挡。接近、操作、失败与离开要能连起来。续改既有工程时，先区分设想、已放置和实际生效的状态。依赖先前结果的检查跟着当前关卡、实例与状态走，未变的独立查询可合批。局部结果改变跨区视线、通行或状态时，先[调整相关设计](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#阶段衔接与回流)，再推广到条件相同处。交付时核对整个约定范围。

复杂遮挡难辨时，可用 `image-reading` 理清可见边界。深度、尺度或坐标转换存疑时，可用 `understand-space`。已有判断足够就沿用。

### 选择制作单位并保留阶段身份

[独立修改与共同运动](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#制作单位与ue外部软件的分工)决定用实例、组件或整体资产。采用分阶段交付时，按[阶段归属](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#阶段内容的归属与替代)在同一份草稿写[实例文件夹](scene-actors.md#阶段归属)。普通改摆沿用现有组织。

### 阶段隐藏、停用与恢复

只处理被替换的对象，分别确认显示、碰撞和行为，保留仍被引用的实例与恢复所需原值。操作见[阶段切换](scene-stages.md)。[流送](scene-actors.md#流送与分区)另按实际加载需求处理。

## 制作中按问题取得反馈

- 画面有差距时，保留主机位，区分取景、形体与受光的影响。实际玩法接替展示用占位时，核对两者的可见物、碰撞、提示和光源，尤其是触发、离开和重进后还剩什么。
- **落位前**先查[原位与邻接](scene-spatial.md#落位前看什么)，在草稿或建模源检查本批内部和与旧物的[接面、重面](level-edit.md#重面检查)。发现冲突就定位实际部件和生成依据，连同受影响的同类实例修正。分批替换后按最终装配复查，区分中途新旧件混用、共用制作原点与运行时确实同时可见的重面。
- 状态影响结果时，用实际入口、相机、行为和状态判断。仅在[授权范围](../SKILL.md#共用边界)内取运行证据，编辑器观察可完成的任务留在编辑器。

## 保存与交付边界

可玩关卡以最终玩家入口跑通各路线和改变去向的状态。先关闭额外引路，按[选择与确认](../../ue-essential-knowledge/references/07-world-level-rendering/level-layout-and-player-guidance.md#局部决策与引导)检查，再验辅助显示随任务和机关变化，接到可行走的站位，保持提示和交互一致。已知坐标的脚本实走只能证明通行。

复用提交的保存与读回结果。后续编辑留下 dirty 地图时按[保存既有资源](hjson-recovery.md#仅保存既有资源)处理。交付前亲自看[最终成品](../../ue-essential-knowledge/references/07-world-level-rendering/scene-visual-design.md#成品验收)，复刻要对照原图。说明实际效果、重要推断和未验证项。修改后只补受影响的[证据](verification-and-knowledge.md#运行与视觉任务)。
