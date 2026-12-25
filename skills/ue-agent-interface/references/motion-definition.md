# 建立或核对骨架定义

## 定义与参考姿势

**开工先读参考尺寸和逐骨位置。** 以实际绑定使用的 Skeletal Mesh 为准。在 `asset.open` 返回的该网格工作区读取 `mesh.hjson`，原始导入包围盒位于 `mesh.bounds.BoxSphereBounds`。`Origin.value` 给中心，`BoxExtent.value` 给各轴半尺寸，单位为厘米。每轴完整尺寸为半尺寸的两倍，范围为中心减、加半尺寸。`asset.sample` 的 `bounds` 返回含自定义扩展的包围盒，适合查使用中的资产边界。

批量读取用 `bones` 集合地址查 `asset.find(want="rules", text="frames", source="ue", select={"mesh": mesh_object_path})`，从 `rule.frames` 取结果。

在 `SkeletonDefinition` 的 `bones.<骨>` 地址用 `asset.find(want="rules", select={"mesh": mesh_object_path})` 按实际网格读骨。核对 `frame.reference_source`，用 `frame.reference_component` 的位置、旋转和缩放与上述尺寸在同一网格组件空间定位目标。`frame.reference_local` 是直接父骨空间，`frame.zero_local` 是定义的求解零位。已有逐骨父级和参考变换时可沿父链合成，复用同一网格的参考数据。根据这套基线确定关键姿势、目标幅度和骨链达距后，再安排主动目标及关键帧。

**先完成整副骨架的可复用定义。** 重开适配实际骨架与网格的 `SkeletonDefinition`，或用 `asset.find(want="addable")` 取候选并交给 `asset.open`。用真实骨表和 `bones.<骨>` 的 `rules`、`relations` 核对每根骨的骨轴、可动分量、`limits`、耦合和派生，包括本次不动的骨。按真实用途补齐缺测的限位，确实需要自由的分量记录依据。现有动作只证明它经过的姿势可用，不能把见过的最小屈角当成伸直的极限。沿连续枢轴和末端实际网格检查中立姿势、轴向及零位。确有标定偏差时，在独立定义中校准并复测受影响的两端，别扩大角域来消除接触误差。将保存重开验证过的定义填入 `bone_animation.<绑定>.skeleton_definition`。

**只准备本次要用的运动学输入。** 选 `base.source` 的参考姿态或既有序列起姿，只保留明确要沿用的分量。无需制作完整底轨、配置重量或搭物理场景。已有定义含物理数据可以直接复用。检查复用稿里的 `physics_scene`（空对象也算）、`effort`、`drive_group`、物理专属目标及显式自动避碰。要沿用其中的动作，另存一份保留原稿，抽取变换目标、姿态、时段、必要的锁和实际道具轨。不要把旧场景整块抄到普通动作里。
