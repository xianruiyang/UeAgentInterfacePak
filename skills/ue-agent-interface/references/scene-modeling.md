# 关卡白盒

## 基础体

已有可用素材先复用。[建图、摆 Actor 或配相机](level-edit.md#地图与摆放) · [视口取景与截图](scene-view.md#形成目标画面)。按同一放样确定局部轴、标高、净宽与接边。可把重复构件编排到一个 SDK 会话，保留需单改的部件。

```python
r = c.mesh.primitive_box_create(target_ref=名称, anchor="base_center",
    size_cm=[长,宽,高], subdivisions=[1,1,1], color=[0.4,0.4,0.4],
    placement={"translation_cm":[x,y,z]}).raise_for_error()
actor = r.payload["actor_ref"]
```

- 位置单位厘米。摆放可加 `rotation_quaternion_xyzw`、`scale`。颜色可省。同色多用或已有网格可复用[材质实例](hjson-graphs.md#材质实例)。后续用返回的 Actor 路径；逐项检查 `status`、`effect_outcome`、`warnings`，写入有疑问时先读回。多件写入可以把完整回执留在本地，汇总成功项，只展开异常。用 `uai.video.capture(c,"tmp/view.png",view=dict(location_cm=机位,look_at_cm=焦点))` 临时取景，自动恢复。
- 同一 `c.mesh` 下，盒、圆柱锚点用 `center` 或 `base_center`。圆柱用 `primitive_cylinder_create`，尺寸改用 `radius_cm,height_cm,radial_segments,height_segments,cap_ends`。整段台阶用 `primitive_stairs_create`，给 `step_count,step_width_cm,step_depth_cm,step_height_cm,rise_axis,rise_direction`（轴 x/y，方向 positive/negative），不传 anchor。
- 按需进入[截面、布尔、另存网格](scene-solids.md) · [逐格编辑](cubegrid.md) · [空间设计](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#关卡白盒空间职责尺寸与连接) · [外部制作与导入](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#制作单位与ue外部软件的分工)。
