# 关卡草稿与影响范围

## 地图与摆放

已有地图可直接打开。新建空地图或切换当前地图时，先确认现有改动已妥善处理。同一客户端可连续执行。

```python
policy = "policy:world-context:create-blank/v1"  # 切换已有地图用 policy:world-context:set-current/v1
c.editor.session("world_context", "world:"+地图包, policy, {"save_existing_map":False}).raise_for_error()
o = c.asset.open(at=地图包, profile_id="scene_editing").raise_for_error()
```

- 精简草稿含挂接、网格、材质覆盖、灯光亮度和衰减、后处理体 Settings。碰撞、物理、其他灯光、PCG 和建模配方用完整草稿（省略 profile）。两份分别按原目录查询、提交和重开。
- **新增**　按 `c.draft(o).root["levels"]` 选目标 `package` 的首个 `actor_files` 文件。在该文件 `["actors"]` 查 `want="addable",text=类名,template=True`，按[新增成员](hjson-create.md#新建与定位)合入 `entry`。原生类和蓝图类均可。仅查放置菜单名用 `c.world.actor_candidates(地图包,query=名称)`。
- **已有**　用 `c.asset.find(at=o,text=名称)`，列举用 `where={"kind":"actor"}`。在 `c.draft(o,hit).value` 对照 `state.transform` 和根组件的 `state.attachment.transform`，按挂接和绝对轴换算 `translation.components`。批改按 `actor_files` 分组，只保存改动分片。

<a id="level-hjson-第二步检测"></a>

## 重面检查

对当前地图已保存的本地草稿做检查。省略 `regions` 时覆盖改动影响的旧、新位置与邻域，也可指定世界坐标区域。

```python
r = c.world.scene_context(input={"workspace_root":o.payload["draft"], "surface_overlap":"fragments"}).raise_for_error()
surface = r.payload["analysis"]["surface_overlap"]
```

`exists` 可在首次确认重面后返回，`fragments` 返回分组位置。结合 `presence`、`region_coverage_complete` 和 `limitations` 判断同向共面、近面与未查范围。区域粗查或其他几何事实按需用 `world.geometry_overlap`。

用 `c.asset.apply([o])` [提交](hjson-workspace.md#资产编辑)，核对 `status`、`issues`，重开比对分片、实例与改动值。常规提交无需绑定或重跑重面检查。见[完成面与连接](../../ue-essential-knowledge/references/07-world-level-rendering/blockout-and-traversal.md#完成面与连接) · [静态网格重导](scene-replacement.md#重导关卡引用的静态网格) · [空间查询](scene-spatial.md)。
