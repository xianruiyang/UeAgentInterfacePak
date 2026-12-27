# 空间与通行

## 有需要时使用空间查询

当前几何用 `c.world.scene_context(input={"targets":[对象路径]})` 或给 `regions`。样条网格的 `bounds_cm` 已含弯曲，组件变换本身不含弯曲。`nearby_shapes`的组件Bounds只作候选定位，`overlap`/射线/形状查询回答各自碰撞表示下的问题。命中聚合组件时不能编造内部墙、屋顶或道具身份；转到当前workspace及部件来源判断，仍无法定位时明确未知，不用名称猜HJSON selector。
只消费下一决定需要的目标引用、位置、计数或属性，完整回执按任务需要保留，不默认展开全部通道或组件字段。

只查当前现役表现面时，`world.geometry_overlap`可显式用`input.geometry_scope="main_pass_eligible"`，在抓三角前按已注册、Native `IsVisible()`、Actor未Editor隐藏且MainPass开启筛选；这是原viewport几何资格，不是完整渲染show-flag判定，普通查询默认`all`不变。该scope不接`workspace_root`，同`analysis_ref`不可换scope；未支持的表现组件仍留coverage未知，相关已消费几何/资格/成员变化仍使ref失效，不把粒子bounds变化或纯物理退场Root当成已消费表现面。参数、分页与source LOD0边界见CMD `docs/active/t26_level_world_domain.md`，不能据此声称完整渲染覆盖或无Zfight。

`world.capsule_path`默认只给阻挡段数；下一步需要定位障碍时，在该次调用显式请求`include_first_hit=true`，
直接消费首阻挡，避免为同一命中机械追加sweep。首命中的native组件引用不是HJSON selector；初始穿透的位置不证明精确接触面。
`trace_complex`只选择原生碰撞查询表示，仍受资产设置影响，不能用复杂查询通过替代Pawn实际表示下的通行结论。
输入与返回细节按CMD `docs/active/t06_non_hjson_query_migration.md`及当前`describe`读取，不默认展开全部命中或组件属性。
