# 场景制作

本页维护通过 UAI 将场景设计落实到 UE 对象、组织和公开操作的方式。布局、构造和可见关系通常在 Editor 状态下处理；
需要运行证据时仍遵守 [PIE 启动边界](../SKILL.md#共用边界)，静态复核不自动授权试玩。

只动已有 Actor 时用[关卡草稿](level-edit.md)。搭建时按当前工作选用。

- [分配对象与搭建](scene-actors.md) · [基础体](scene-modeling.md) · [可改实体](scene-solids.md) · [CubeGrid](cubegrid.md)
- [重导与替换](scene-replacement.md) · [空间与通行](scene-spatial.md) · [视口取景](scene-view.md)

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

### 阶段隐藏、停用与恢复

仅在替换或恢复时查[阶段切换](scene-stages.md)。先按对象身份确认范围并保留待变更的原值，分别处理显示、碰撞和行为，保留仍在使用的对象。旧内容退场后再看新组合。流送和资源释放另见[加载边界](scene-actors.md#流送与分区)。

## 制作中按问题取得反馈

按本批空间实际承担的作用选读回。结构与使用空间看已放置的几何、位姿、支承面和相邻开口；通行有疑点时在实际接点查脚下碰撞或角色净空。对依靠设备、机关或其他角色发挥作用的空间，查相应实例的操作面、配置、绑定及受影响对象，即使玩家不进入该处也能核实这些关系。可见信息与受光按[实际查看与有效画面](verification-and-knowledge.md#运行与视觉任务)查看。只有运行获授权且确需时才核实际交互或状态切换；仅有配置读回时说明已接入的行为和仍未验证的运行效果。

引导疑点明确来向、当前目标、相机以及有关门、机关、奖励、人物事件和威胁状态，选择真正改变判断的访问顺序、遭遇后位置或回返出口。通行目标与额外收益分别定位；先前经历和结束位置不能仅由设计预设为事实。一处入口或总览图不代表其他差异视角，不机械采集全部入口与状态组合；具体设计原则由[路线与玩法选择](../../ue-essential-knowledge/references/07-world-level-rendering/level-layout-and-player-guidance.md)维护。

已有有效信息足够就继续搭建，仅补改变后的关系或尚存疑点。新旧叠置的诊断图不作新组合完成证据，退场后只重取受影响画面；不为每件物体固定拍摄，也不以密集查询或全场巡检代替设计。反复微调仍无法解释问题时，返回设计、对象归属或实际绑定。

## 保存与交付边界

后续编辑留下 dirty 地图时，按[仅保存既有资源](hjson-recovery.md#仅保存既有资源)只保存该地图。
设计被实际关系推翻时，按[阶段衔接与回流](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#阶段衔接与回流)在已授权范围返回所属设计或构造输入；保留仍有效的结果，收窄已被推翻的结论，不自动重做全场。
交付按[目标质量与组合反馈](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#选型与组合反馈)说明哪些功能空间及接面已落图、实际核到了什么、哪些作用仍未验证。静态路线线段、Actor 数量和保存回执只能说明各自的布局或写入事实；仅完成源码、资产或工具准备时，说明尚未绑定的关卡实例。局部修补只覆盖受影响部分。用户停止检查时保留未覆盖范围。通用证据复用、后续修改的影响和收尾由[验证与知识](verification-and-knowledge.md)维护。
