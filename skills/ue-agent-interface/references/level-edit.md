# 关卡草稿与影响范围

## 地图与摆放

已有网格、蓝图类、灯光、相机可直接摆放。设计或还原见[场景制作](scene-creation.md)，带刻度的白盒见[形体选择](scene-actors.md#白盒与尺度)。

当前地图取 `w.check(c.world.summary())["worlds"]` 中编辑器 `object_path.split(".")[0]`。仅新建或切换才在处理已有改动后执行：

```python
r = c.editor.session("world_context","world:"+package,
    "policy:world-context:create-blank/v1", {"save_existing_map":False})  # 切换用 policy:world-context:set-current/v1
w.check(r)
if r.operation: w.check(r.operation.finish())
```

### 批量摆放

批量摆放直接传整份有意维护的清单，不必另查类、不用自己算新旧差异。位置世界厘米，旋转 pitch/yaw/roll 度，缩放倍率。类名、唯一属性直写，SDK 按类查模板与组件。

```python
o = w.open(package)
actors = {
    "Panel": dict(type="StaticMeshActor", translation=[0,0,80], rotation=[0,30,0], scale=[2,.1,1.6],
                  properties={"StaticMesh":"/Engine/BasicShapes/Cube.Cube", "OverrideMaterials":[material_path]}),
    "Key": dict(type="PointLight", translation=[40,-60,200], properties={"Intensity":1800})
}
paths = w.place(o, actors, update="merge")
if paths: print(uai.brief(w.check(c.asset.apply([o]))))  # 成功后在这里接取景
```

内置 Cube 边长 100 cm。原色省 OverrideMaterials，调色见[材质实例](hjson-create.md#材质实例)。未知路径按目录 `c.asset.find(at={"folder":目录},text=词)` 或 `w.check(c.asset.registry_record(target=包名))["assets"]` 取 object_path。

### 调整已有实例

只新增省 update，返回本地文档。只改已有用 `update=True` 并省 type。`"merge"` 按当前键修改，缺项带 type 才新增，不换类。两者自动找分片，返回本次改动路径。省略保留，删除显式写 `{"$delete":True}`。多层同名指定 file。重开沿用读回键。仅有其他草稿改动或此前未提交时也需显式 apply。

### 看场景

```python
view = dict(location_cm=机位, look_at_cm=焦点, fov_degrees=水平视角)
shot = uai.video.capture(c,"tmp/shot.png",view=view,parameters=dict(render_width=960,render_height=540))
print(shot["path"])
```

构图迭代用等比例小图，细部与交付亲自看足尺寸[最终画面](scene-view.md#核对画面)。静态构图可在 parameters 加 `temporal_check="off"`。用项目相对新路径，临时取景自动恢复。固定角度时用 `rotation_degrees=[pitch,yaw,roll]` 替换 `look_at_cm`。

## 直接编辑分片

- 同名属性可用 `("组件名","字段")`，Actor 用 `("","字段")`。多层取 `file=c.draft(o).root["levels"][层名]["actor_files"][0]`。只改变换、网格、材质、挂接、灯光强度、颜色、衰减半径或后处理 Settings，open 可加 `profile_id="scene_editing"`，其他配置用完整草稿，二者独立。持久机位用 CameraActor，地图设置看 `c.draft(o).root["properties"]`，改放置类后核对[脏资源](hjson-recovery.md#提交与恢复)。
- 需确认碰撞面时用 `h=w.check(c.world.ray_trace(input=dict(start=dict(components=xyz,frame_id="ue.world",unit="centimeter"),direction=dict(components=单位方向,frame_id="ue.world"),distance_cm=长度)))`，看 hit、target_ref 和 `list(map(float,h["impact_point"]["components"]))`。碰撞面和可见表面分别核实。

单个已有对象用 `c.asset.find(at=o,text=名称)`、`d=c.draft(o,hit)` 改 `d.value`。重开分片可变，批量按层遍历 `actor_files`。省略键保留 UE 对象，删除写 `{"$delete":True}`。

- 保留挂接与绝对轴。Actor 世界变换在 `state.transform`，组件父空间变换在 `state.attachment.transform`。
- 自选模板用 `w.addable(o,"actors",类名列表)`。多层才需选 `file=f`。按返回行 `d=c.draft(o,row); d.add(row,业务键); d.save()`。用 `f=row["into"]["file"]` 查 `w.rules(o,["actors",name],file=f)["rule"]` 的 `default_components/root_component`，组件属性写 `components.<名称>.properties.<组>.<字段>.value`。按需[加组件](hjson-create.md#新建与定位)。
- 同分片共用 d，核对实际命中的键后一起提交。核对[读回](hjson-recovery.md#提交与恢复)与[实图](#看场景)。

<a id="level-hjson-第二步检测"></a>

## 重面检查

安排几何时先确定外露面的唯一归属。对新增、移位、替换等尚未覆盖的接面，在提交前查询当前地图落盘的本地草稿。省略 `regions` 覆盖改动前后位置与邻域，也可指定世界区域。成组导入或合并还要在建模源检查网格内部，尤其是拼缝和被埋入却仍保留的面。

```python
r = c.world.scene_context(input={"workspace_root":o, "surface_overlap":"fragments"}).raise_for_error()
surface = r.payload["analysis"]["surface_overlap"]
```

`exists` 可在首次确认重面后返回，`fragments` 返回分组位置。结合 `presence`、`region_coverage_complete` 和 `limitations` 判断同向共面、近面与未查范围。区域粗查或其他几何事实按需用 `world.geometry_overlap`。

`c.asset.apply([o])` 后核对 `status`、`issues` 和相关[读回](hjson-workspace.md#资产编辑)。已有结果足够就复用，必要时重开对应分片。重面检查不随每次提交重跑。见[接面](../../ue-essential-knowledge/references/07-world-level-rendering/blockout-and-traversal.md#完成面与连接) · [重导](scene-replacement.md#重导关卡引用的静态网格) · [空间查询](scene-spatial.md)。
