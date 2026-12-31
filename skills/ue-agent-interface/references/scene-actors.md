# 场景对象与搭建

## 把设计约束落到对象和 workspace

- 布局未定时从[场所设计](scene-creation.md#场景创作按图还原与验收)进入。已有图纸或参照时统一单位、原点、轴向与标高，区分固定接点和试摆尺寸。把轮廓、落脚线和开口落实到几何。路线中心线和房间标记只表示走向与定位。
- 按实际接面安排朝向、厚度、支撑、操作空间及相邻连接。功能和行为落在承担它的 Actor、组件或 Blueprint 上，随动件按真实父对象、组件或 socket 挂接。文件夹只管理归属。
- 可玩内容从来向、状态与动作结果确定入口、视线、触发、反馈和后继去向。用地图中的实际实例和引用承接[玩法与表现](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#可玩内容与状态承接)，分别说明已绑定和已观察的行为。

## 白盒与尺度

[关卡白盒](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#关卡白盒空间职责尺寸与连接)一起搭出活动面、围合或地形、关键遮挡与邻区接点。[美术白盒](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#形体与内容的完成程度)进一步表达构造、内容与光照。按所需编辑方式选工具。

- 重复已有网格或只需色块，用[批量摆放](level-edit.md#批量摆放)。普通 Cube 和纯色材质不自带 UAI 尺寸线。需要刻度时显式绑定适用的刻度材质，或用下列入口。
- [尺寸化基础体](scene-modeling.md#基础体)和新 [CubeGrid](cubegrid.md) 首次生成默认带尺寸材质。`color=[r,g,b]` 用线性 RGB，指定其他 `material_ref` 时按相应入口填写。后续编辑留意已有覆盖。颜色区分职责，格距与实际几何比对，曲面投影线不量弧长。
- 需要改截面、开洞或组合实体见[可改实体](scene-solids.md)。可见表面、实体布尔与角色碰撞各按需要检查。

## 使用公开入口搭建

已有资产先用已知预览选型。看不清时从[文件夹总览](asset-browser.md#文件夹资产总览)收窄到[单资产预览](asset-preview.md)。在关卡中组合看[实际效果](scene-creation.md#制作中按问题取得反馈)。

在[关卡草稿](level-edit.md#地图与摆放)批量摆放。改现有 Actor、组件、灯光和后处理时只编辑相关属性与覆盖标志，未知写法用 `asset.find` 查对应位置。新增实例组件从该 Actor 的 `components` 查 `world.component.candidates`。继承或构造的组件按原定义处理，Blueprint 组件走自身组件树。地图默认玩法查实际 WorldSettings，沿用有效玩家入口。

无依赖的编辑同批提交，复用读回。位置变化用更新后分片，已保存但 `draft_refresh_pending` 时重开补发布，保留其他草稿意图。涉及网格重导、旧内容退出或引用转接时见[替换](scene-replacement.md)。

## 阶段归属

分阶段时用完整 Level 草稿。纯新增用下例替换[摆放示例](level-edit.md#批量摆放)中的 `place` 调用。`folder_path` 属于 Actor 的 `state`，不填进摆放参数或 `properties`。

```python
d = w.place(o, actors)  # 纯新增，返回本地分片
for key in actors:
    d.root["actors"][key].setdefault("state", {})["folder_path"] = stage_path
d.save()  # 同一草稿的其余编辑结束后统一 apply
```

`stage_path` 沿用“场景根/阶段/可选子目录”。更新或合并模式返回变更路径。仅改文件夹时直接按[实例所在分片](level-edit.md#直接编辑分片)改相同字段。移交或恢复见[阶段切换](scene-stages.md)。

## 流送与分区

按[加载需要](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#加载边界与性能组织)选择。流式子关卡从 `level.hjson` 查，实例归属看 `state.level`。Editor 可见、已加载及运行时初始状态分别核对。

已有地图转 World Partition 用 `job.compile_build` 的 `policy:world-build:partition-convert/v1`，默认生成独立 `_WP` 地图。新建 WP 或切换 Enable Streaming 各有不同作用。WP 流送、Actor 空间加载、HLOD 引用按草稿字段写。HLOD Layer 与 DataLayerAsset 各用资产草稿，地图 `state.data_layers` 维护实例初始配置。`world.partition` 的 `include_actor_descriptors` 可查询未加载 Actor。HLOD 生成另走公开 job。区域和 Data Layer 的临时 Editor 状态用 `editor.session` handle，关闭时恢复。限制见 CMD `t59_world_command_migration.md`。
