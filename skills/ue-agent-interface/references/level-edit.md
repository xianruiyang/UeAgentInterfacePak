# 关卡草稿与影响范围

## 地图与摆放

当前地图取 `c.world.summary().raise_for_error().payload["worlds"]` 中编辑器世界的 `object_path.split(".")[0]`，多项先确认。打开当前地图省略切换。仅在新建或切换时先处理已有改动，再执行 `session`。

```python
# 仅新建或切换时运行这两行
# policy = "policy:world-context:create-blank/v1"  # 切换已有地图用 policy:world-context:set-current/v1
# r = c.editor.session("world_context", "world:"+地图包, policy, {"save_existing_map":False}).raise_for_error()
# if r.operation: r.operation.finish().raise_for_error()
o = c.asset.open(at=地图包, profile_id="scene_editing").raise_for_error()
```

先按所需字段选一次 profile。精简草稿含挂接、网格、材质覆盖、灯光亮度和衰减、后处理体 Settings。需配相机参数、其他灯光属性、碰撞、物理、PCG 或建模配方时，直接省略 profile 用完整草稿。

新增用该层首个分片，按类查一次并复用模板。给实际实例命名，保存草稿即可查规则。各 profile 独立，切换后沿用已提交的那份修改，勿把另一稿的同名新增再提交。遇冲突查[提交与恢复](hjson-recovery.md#提交与恢复)。

```python
[level] = [v for v in c.draft(o).root["levels"].values() if v["package"] == 地图包]
f = level["actor_files"][0]
d = c.draft(o, f)
at = dict(root=o, file=f, key=["actors"])
classes = list(dict.fromkeys(类名列表))
rows = c.asset.find(at=at, want="addable", where={"names":classes}).raise_for_error().payload["items"]
catalog = dict(zip(classes, rows, strict=True))  # 有歧义先按候选消歧
for cls, name, xyz in zip(类名列表, 实例名列表, 位置列表, strict=True):
    actor = d.add(catalog[cls], name)
    actor["state"] = {"transform":{"translation":{"components":xyz}}}
d.save()
```

- **默认组件**　用 `c.asset.find(at=dict(at,key=["actors",name]),want="rules")`，`payload["rule"]` 有 `default_components` 和 `root_component`。直接写 `components.<名称>.properties.<组>.<字段>.value`，原生组件可省 class。另加组件在 `["actors",name,"components"]` 查 [addable](hjson-create.md#新建与定位)。改完再保存分片，一起 `c.asset.apply([o])`。
- **摆放**　Actor 的 `state.transform` 用世界空间。组件的 `state.attachment.transform` 用父空间，只改变换时保留挂接。按需给 translation、rotation、scale 各自的 components，位置 XYZ 厘米，旋转按 pitch、yaw、roll 度。可逐层查 rules，已有值看 value，缺项看 example。
- **已有**　`c.asset.find(at=o,text=名称)` 或 `where={"kind":"actor"}`，从 `c.draft(o,hit).value` 看实际挂接和绝对轴。按命中的分片批改。静态、动态网格用 `Rendering.OverrideMaterials` 按槽填对象路径数组。只要颜色时可批建[材质实例](hjson-graphs.md#材质实例)。按任务范围核对读回与实图。

<a id="level-hjson-第二步检测"></a>

## 重面检查

对当前地图已保存的本地草稿做检查。省略 `regions` 时覆盖改动影响的旧、新位置与邻域，也可指定世界坐标区域。

```python
r = c.world.scene_context(input={"workspace_root":o.payload["draft"], "surface_overlap":"fragments"}).raise_for_error()
surface = r.payload["analysis"]["surface_overlap"]
```

`exists` 可在首次确认重面后返回，`fragments` 返回分组位置。结合 `presence`、`region_coverage_complete` 和 `limitations` 判断同向共面、近面与未查范围。区域粗查或其他几何事实按需用 `world.geometry_overlap`。

用 `c.asset.apply([o])` [提交](hjson-workspace.md#资产编辑)，核对 `status`、`issues`，重开比对分片、实例与改动值。常规提交无需绑定或重跑重面检查。见[完成面与连接](../../ue-essential-knowledge/references/07-world-level-rendering/blockout-and-traversal.md#完成面与连接) · [静态网格重导](scene-replacement.md#重导关卡引用的静态网格) · [空间查询](scene-spatial.md)。
