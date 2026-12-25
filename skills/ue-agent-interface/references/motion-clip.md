# 建片、演员与采样

在[逐骨制作](motion-authoring.md)中，`r` 是 Rig，`a` 是 Clip。

- `definition` 为骨架定义包路径。`r.summary(bones)` 给出全骨覆盖、缺失、网格尺寸与中心、所选骨的父骨、参考组件位置和旋转类型。`r.joints(drivers)` 给出参考坐标、关节零位正轴在参考组件中的方向、轴限与联合范围。动态边界见 `r.data["bones"][b]["limits"]`，跨骨规则见 `r.data.get("couplings", {})`。核实整副定义、实际网格及可动轴，缺失时回到[定义核对](motion-definition.md)。`r.xyz[b]`、`r.q[b]` 分别是参考组件位置和 SciPy Rotation。
- 接触别凭骨原点猜厚度。用 `marks=r.surface(bones,[0,0,-1])` 按组件方向取各骨主导的参考 LOD0 极点，方向按任务换。先看 `marks[b]["component_cm"]` 是否落在需要的接触区。合适时用 `anchor=marks[b]["offset_cm"]` 控制骨上刚性点。骨无主导顶点时字典无该项。重开后 `p.skin_point(marks[b])` 用全部权重测这个顶点的整帧轨迹，和刚性点、整块接触面分别判断。滚动时支点会换。
- `stem="/Game/Work/Take"` 自动建 LS_Take 和 AS_Take。未知演员时省略 `actor`，用 `a.scene()` 查当前关卡唯一的原生 SkeletalMeshActor 并核实网格与世界变换。多个候选、蓝图或多组件时，传实际演员的唯一名或对应组件的 object_ref。`world.actor_candidates` 只查可新建类型。
- **重开后找不到原演员**，先对照 `c.world.summary()` 和原 LS 的 `movie_scene.hjson → movie_scene.bindings[绑定名].object_ref`。场景绑定依赖原关卡。若误开别的地图，先查 `c.editor.dirty_resources()`，在允许切换时回原关卡，用原绑定新建 Clip 操作对象并通过 `a.scene()` 复核。保留原演员、序列和轨迹。只读已烘焙骨轨可直接用 `r.read(a.animation)`。
- `N` 为帧间隔数。同帧率逐帧对照时，非循环原片范围 `[i,j)` 有 `j-i` 个样本，传 `frames=j-i-1`，原帧 `k` 对应本镜 `k-i`。默认录制含真实终点 0…N，不复制倒数第二帧。循环片传整周期的间隔数，录制自动省掉重复终点。普通动作省略 `loop_delta`，原地循环为 [0,0,0]，位移循环传每圈组件位移三元组。若传完整变换字典，使用 Sequence 世界空间。另给移动基准写真实轨迹，循环差量只规定接缝。
- 分开原片时间和 UE 采样网格。出现 `The native controller did not retain the requested sample grid` 先看保存的帧率、间隔数和实际留下的 Sequence、动画，检查帧率能否被当前资产保留。若允许改采样率，按时间换算 `t=(k-i)*hz/source_fps`，总间隔取临近整数，复核累计时差、事件和末样本。逐帧保留则注明实际播放时长变化。

需要建片分支示例见[逐骨脚本](motion-example.md)。
