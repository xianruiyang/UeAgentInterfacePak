# 关卡白盒

## 用 UAI 建模白盒

按同一份关卡放样取轴向、标高、净宽和接边，把米制尺寸换成对应命令的厘米。先用 UAI 原生建模完成有真实约束的代表段，例如墙、斜梯、上下落台及其净空。常规件用 `client.mesh.primitive_box_create`、`primitive_stairs_create` 等基础体，单件内按格连续增减体积可用 [CubeGrid](cubegrid.md)。保留需要独立移动、改尺寸或替换的部件。重复件可用 Python 读取放样并编排公开 SDK 调用，设计变更仍从该放样重建受影响部分。

已有合用资产直接复用。碰到原生入口无法表达的具体构形，再按任务授权与[UE 与外部软件的分工](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#制作单位与ue外部软件的分工)选择外部制作和导入，避免另写整区三角网格生成器。图纸与实装的空间关系见[关卡白盒](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#关卡白盒空间职责尺寸与连接)。

**从截面生成可改实体。** 单独放置固定半球用 `client.mesh.primitive_hemisphere_create`，给 `target_ref`、世界 `placement`、`radius_cm` 和经纬段数。需要持续编辑截面或布尔组合时，用 `client.mesh.modeling_session` 保存配方。例中 `client` 是已连接的公开 SDK 客户端，创建用当前地图中未占用的 Actor 名，后续用返回的精确路径。

```python
def solid(action, target, **parameters):
    result = client.mesh.modeling_session(action, target=target, input=parameters)
    result.raise_for_error()
    return result.payload["observation"]

outline = {"start": [-50, 0], "segments": [
    {"id": "sill", "kind": "line", "to": [50, 0]},
    {"id": "jamb", "kind": "line", "to": [50, 100]},
    {"id": "arch", "kind": "arc", "via": [0, 150], "to": [-50, 100]},
    {"id": "back", "kind": "close"}]}
arch = solid("create_solid", "ArchProfile", placement={"translation_cm": [0, 600, 0]}, recipe={
    "kind": "loft", "base": "outline", "profiles": {"outline": outline}, "height_cm": 40})
```

截面使用本地 XY 厘米，末段闭合。三次贝塞尔段用 `kind="bezier"` 与 `c1/c2/to`。省略另一端时给 `height_cm`；有另一端时改用 `end`，给已命名且定位的 `{"kind":"profile","profile":"top"}`、局部顶点 `{"kind":"point","point_cm":[0,0,180]}`，或双端脊线 `{"kind":"ridge","points_cm":[[-30,0,180],[30,0,180]]}`。需竖立截面时设置截面的 `pose` 或结果的 `placement`。后续只改有变的段，例如 `/profiles/outline/segments/arch/via`。

**保留母体与刀体。** 用有序的 `union/difference/intersection` 步骤表达加、减、交。下例的门洞宽度可以缩小，原墙会在两侧恢复。

```python
wall = solid("create_solid", "CourtyardWall", recipe={
    "kind": "boolean", "collision": "walkable",
    "base": {"kind": "box", "size_cm": [400, 40, 300]},
    "steps": [{"id": "door", "operation": "difference", "operand": {
        "kind": "box", "size_cm": [200, 40, 200], "pose": {"translation_cm": [0, 0, -50]}}}]})
source = wall["actor_ref"]
current = solid("read_solid", source)
solid("edit_solid", source, expected_revision=current["recipe_revision"], changes=[
    {"op": "set", "path": "/steps/door/operand/size_cm", "value": [120, 40, 200]}])
```

路径用稳定的段或步骤 ID。`set` 改值，`append/remove` 增删，`order` 用完整 ID 顺序重排，`changes=[]` 从所存母体重算。操作数可为盒、半球、放样体或闭网格快照 `{"kind":"mesh","source_ref":exact_path}`。引用场景对象且省略 `pose` 时，其当时的世界位姿冻结到结果局部空间，原场景对象仍保留自己的用途。配方中的私有操作数和中间体没有独立场景碰撞或重面样本。

齐平刀具按设计尺寸求差，读回洞口内壁和通路。两实体仅面贴面时，其并集应接成连续实体，交集没有体积；空结果也应没有碰撞。按体积关系选择运算，避免靠移动几毫米改写设计边界。

用 `read_solid` 联读配方、几何和碰撞；按所属关卡或外部 Actor 包定向保存。明确要放弃配方且保留原 Actor 上的最终网格时用 `solid("bake_solid", source)`。需要留源另存独立 StaticMesh 时，使用 `client.mesh.modeling_session("create_static_mesh_asset", target=source, input={"destination_ref": "/Game/Blockout/SM_CourtyardWall"})`，读取 `result.payload["observation"]["created_asset_path"]`。放置新资产时沿用源组件世界变换，避免在同一位置让源与副本重复绘制或阻挡。参数与返回实例见项目 `UeAgentInterfaceCMD/docs/active/t38_modeling_geometry_operation.md`。

**核最终结果的碰撞。** 配方的 `collision` 默认 `preview`，仅展示。带通道、踏面或凹口的静止场景件用 `walkable`，凸形静物可用 `convex`，可动件用 `movable` 并检查实际生成的简单凸碰撞。让 Pawn 胶囊在角色使用的通道内通过落面、洞口及其两侧，同时从脚下和应当挡人的实体侧壁取得命中；单次无阻挡也可能是组件根本没有碰撞。运动件核关键姿态的进出。按[空间查询](scene-spatial.md#有需要时使用空间查询)读取目标组件、通道和实际覆盖的几何表示，区分体积布尔与跨件同向重面。

能力缺口或反复失败出现时，先核对现有公开入口、实际输入和结果语义；能用已支持的方法完成当前内容时沿用。确需修工具则按现有授权和项目维护流程处理，明确工具改动与地图实际变化，不能把普通场景任务自动扩成命令开发或无界排障。工具准备、选型及恢复记录不算新增场景进度。
