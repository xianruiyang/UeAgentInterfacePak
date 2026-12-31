# 空间与通行

## 落位前看什么

用拟建范围连同被移动或撤下部分定位当前邻域，包含上、下层、运动行程和两端落脚处。按实际尺寸分清要接住的面、必须保留的空处和同批要改变的对象。轮廓重叠时下钻到组件、源构件或视图，查明用途再取舍。场地已有可靠调查就只补变化处。

分开核实实体占用、[表面重叠](level-edit.md#重面检查)、玩家碰撞和视线。无碰撞的饰件仍可能遮住开口，互不相交的构件也可能应接未接。拟建结果还要与同批邻件互查。实例化或程序生成先核对一套完整组合，再按不同边界核对端部、转折及跨批交界。

## 有需要时使用空间查询

当前几何用 `c.world.scene_context(input={"targets":[对象路径]})` 或给 `regions`。样条网格的 `bounds_cm` 已含弯曲，组件变换本身不含弯曲。`nearby_shapes`的组件Bounds只作候选定位，`overlap`/射线/形状查询回答各自碰撞表示下的问题。命中聚合组件时不能编造内部墙、屋顶或道具身份；转到当前workspace及部件来源判断，仍无法定位时明确未知，不用名称猜HJSON selector。
核对尺寸时先统一单位和坐标系。刚性组件的局部包围盒各边长为 `d[i]`，按 `world_matrix_row_major` 转到世界轴后的边长为 `sum_i abs(M[4*i+j])*d[i]`，含实例旋转、缩放与父级。位置另核对枢轴与中心。变形或不同几何表示不能套用这个换算。
只消费下一决定需要的目标引用、位置、计数或属性，完整回执按任务需要保留，不默认展开全部通道或组件字段。

只查当前现役表现面时，`world.geometry_overlap`可显式用`input.geometry_scope="main_pass_eligible"`，在抓三角前按已注册、Native `IsVisible()`、Actor未Editor隐藏且MainPass开启筛选；这是原viewport几何资格，不是完整渲染show-flag判定，普通查询默认`all`不变。该scope不接`workspace_root`，同`analysis_ref`不可换scope；未支持的表现组件仍留coverage未知，相关已消费几何/资格/成员变化仍使ref失效，不把粒子bounds变化或纯物理退场Root当成已消费表现面。参数、分页与source LOD0边界见CMD `docs/active/t26_level_world_domain.md`，不能据此声称完整渲染覆盖或无Zfight。

`world.capsule_path`默认只给阻挡段数；下一步需要定位障碍时，在该次调用显式请求`include_first_hit=true`，
直接消费首阻挡，避免为同一命中机械追加sweep。首命中的native组件引用不是HJSON selector；初始穿透的位置不证明精确接触面。

角色在空处受阻时，保留失败位置和机关状态。确认查询指向实际运行的世界。可从本次 PIE 启动记录取得完整世界路径，用 `c.world.capsule_sweep(input, context={"world_identity": 路径})` 复核。按角色尺寸传起终点，设 `trace_channel="pawn"`、`include_hits=True`。避开角色自身的初始重叠，读命中组件和位置。默认编辑世界的空结果无法排除移动后的阻挡。
重导入后若净空与实际阻挡不符，读网格的 `mesh.collision.BodySetup.AggGeom` 及组件的碰撞响应。按来源核对形状数量与 `bIsGenerated`，旧自动体可能与新导入体并存。仅处理证实多余的形状，固定长度数组保留顺序，复查应通过和应阻挡的位置。
`trace_complex`只选择原生碰撞查询表示，仍受资产设置影响，不能用复杂查询通过替代Pawn实际表示下的通行结论。
输入与返回细节按CMD `docs/active/t06_non_hjson_query_migration.md`及当前`describe`读取，不默认展开全部命中或组件属性。
