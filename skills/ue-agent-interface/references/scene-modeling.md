# 生成独立几何

## 基础体

同轴放样，先定标高、净宽、支承与接缝。重复使用的网格、灯光、相机和任意可放类优先[按类批量摆放](level-edit.md#批量摆放)。需要尺寸化独立形体时用 `c.mesh`，同一脚本循环调用。

```python
r = c.mesh.primitive_box_create(target_ref=名称, anchor="base_center",
    size_cm=[长,宽,高], subdivisions=[1,1,1], color=[0.4,0.4,0.4],
    placement={"translation_cm":[x,y,z]}).raise_for_error()
actor = r.payload["actor_ref"]
```

- 位置单位厘米。摆放可加 `rotation_quaternion_xyzw`、`scale`。颜色可省。同色多用或已有网格可复用[材质实例](hjson-create.md#材质实例)。后续用返回的 Actor 路径；逐项检查 `status`、`effect_outcome`、`warnings`，写入有疑问时先读回。多件写入可以把完整回执留在本地，汇总成功项，只展开异常。临时[取景](scene-view.md#形成目标画面)用 `uai.video.capture(c,"tmp/view.png",view=dict(location_cm=机位,look_at_cm=焦点,fov_degrees=视角))`，自动恢复。构图迭代可先看缩略图，细节和最终验收按实际需要看清原图。
- 同一 `c.mesh` 下，盒、圆柱锚点用 `center` 或 `base_center`。圆柱用 `primitive_cylinder_create`，尺寸改用 `radius_cm,height_cm,radial_segments,height_segments,cap_ends`。整段台阶用 `primitive_stairs_create`，给 `step_count,step_width_cm,step_depth_cm,step_height_cm,rise_axis,rise_direction`（轴 x/y，方向 positive/negative），不传 anchor。
- 需独立网格时，用 `r=c.mesh.modeling_session("create_static_mesh_asset",target=actor,input={"destination_ref":新包路径}).raise_for_error()`，取 `r.payload["observation"]["created_asset_path"]`。保留源 Actor，放置副本时沿用源组件世界变换，避免重复绘制和阻挡。
- 按需进入[截面、布尔](scene-solids.md) · [逐格编辑](cubegrid.md) · [空间设计](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#关卡白盒空间职责尺寸与连接) · [外部制作与导入](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#制作单位与ue外部软件的分工)。
