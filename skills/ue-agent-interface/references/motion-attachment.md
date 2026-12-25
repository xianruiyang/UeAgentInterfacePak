# 刚性附件

**刚性附件随整链一起做。** 同一次固定安装只标定一次，各镜共用同一个挂点和附件。先查[装配与接触](motion-attachment-checks.md#附件与蒙皮的间隙)，首稿和终稿都按[实际工作端查折返](motion-attachment-checks.md#工作端轨迹复核)。要求位置与指向沿同一条弧线通过时，起稿直接用下方的 `a.transform`。把同一组姿势拆成 `move` 与 `direction`，即便起止相同，也会按不同行程给自由过点排时。只要求单个分量时才省掉另一分量。

## 刚性附件先和骨链一起摆

工具、爪尖或接触面刚性连接在某根骨上时，先标定骨局部控制坐标架。已知局部量就用 `g=motion.Mount(b,offset_cm,q_xyzw)`。从参考姿势标定则用 `g=r.mount(b,origin_cm,axis,side)`，三个参数都用参考组件坐标，主轴给 +X，非共线侧向给 +Y 所在半平面。验证附件的长轴和正反面。用 `g.at(局部点,局部旋转)` 移到实际作用部位，两个量都相对 g，可省略旋转。换镜头、重置起势或换控制点时仍复用同一 `g`。对比 `g.frame()` 和附件几何，只有真实改变安装关系才重新标定。

**先画作用处的路径，再用整链试摆查可达性。** 直接给作用点位置和朝向，控制架在各时刻相对骨的安装关系不变。下面用世界坐标描述一条扫掠。方向和侧向都是同一控制架的世界轴，侧向用来区分翻面。

```python
control = g.at(work_point_cm)
parts = [g.mesh(path, center_cm, scale=scale)]  # 也可用 g.box(center_cm, size_cm)
world = {"space": "sequence_world"}
poses = [motion.frame(point, axis, side) for point, axis, side in path_poses]
a.transform(control, poses, (t0,t1), ref=world,
            timing=dict(profile="beta", accel_frames=up, brake_frames=down))
p = a.save()
xyz, rotation = p.transform(control)  # 组件空间
tip = p.point(g, tip_cm)
out = motion.movies(a, new_prefix, cameras, attachments=parts, component_space=True)
```

**读回要回到任务空间。** 组件变换固定时，取 `cw = a.scene()["component_to_world"]`、`q = Rotation.from_quat(cw["rotation_xyzw"])`（SciPy）。世界点为 `q.apply(xyz * cw["scale"]) + cw["translation_cm"]`，朝向为 `q * rotation`。正向换算的逆操作是先减平移、反转旋转，再逐轴除缩放。组件会动时须取得各时刻实际变换，单次场景快照不足以证明全段世界轨迹。若任务相对基骨或安装架运动，给出其局部键并用 `ref=base` 写，`p.transform(control, relative=base)` 读。独立检查上游运动带来的世界路线。

**整链试摆只挑可行走向。** 直接试作用端与支撑，检查能否沿同一弯向从起势经过到收势。确需试局部角时可用 `r.joints` 核轴、`r.local_rotation(b, angles)` 换算，后者不投影限位。区分基骨带动与主动相对运动，别从一套局部角反推出全部目标，再用同一套角证明路线正确。若末端位置和朝向改变，重查链的可达性和前后过渡。

从试摆选末端和必要的弯向提示。主轴能看清、横轴看不清时，从前一个可行姿势延续横轴，按整链余量选择转向。若确实允许自由滚转，可只控主轴。试摆角度不用逐节再写一遍。若中段仍绕错侧，给控制弯向的关节补来自同一姿势的轻量引导。位姿路径要区分绕行或翻面的方向时，补足以判断转向的不定时过点，相邻旋转小于 180°。

平移与旋转共用一条速度曲线。只有确切事件才写 `(帧, motion.frame(...))`，会同时约束两者的时刻。`radius_cm` 用于把角行程折算成长度，默认取控制架距骨原点的厘米数，最小 1。控制架靠近转轴而远端扫幅很大时，可填实际工作半径。先给 `weight`。公式 IK 默认把朝向权重设为 `weight × max(1, (d/L)²)`，`d` 为骨局部偏移长度，`L` 为本组参考骨长中位数。长附件会自动补足朝向权重。若确需改变位置和朝向的取舍，用 `orientation_weight` 直接指定角权重。仅知一点用 `a.move(b,positions,offset=g.offset(point_cm))`。只知主轴时用 `a.direction(b,directions,axis=g.axis())` 留出绕轴自由度。位置、朝向确需不同节奏时才分写，完整定向用 `a.orient(b,[g.aim(x,y) for x,y in directions],(t0,t1))`。

独立动作间默认 `carry`，真实停稳才用 `handoff="stop"`。相邻两段切向相反时，先查是否把经过处当成终点，`carry` 无法补出遗漏的弧线。内置路径按综合弧长应用 `speed_max`、`accel_max`、`brake_max`。单独的三维交接速度或法向加速度上限只适用于分开的通道。

保存后 `a.motion.get("transform_passages", [])` 给出目标通过各姿势的显示帧，可能是小数。`arc_peak_cm_s` 是综合弧长的峰速。看 `a.motion["segments"]` 里同一动作的 `cm`、`deg` 两行，分别读 `sampled_plan_peak_speed` 和 `plan_to_native`，判断实际偏差出在位置还是转向。`a.key_errors()` 只比较已定时整数帧，不能覆盖未定时过点。同绑定骨参照用 `relative=base`，世界轨迹按上文换算。回看成片的过点前后、作用面朝向、近端发力与末端扫掠，特别留意速度突变、回翻或持续偏离。计划经过时刻只描述目标曲线，实际骨链会受限位和其他目标影响。

首稿和成片都核实[实际末端走线](motion-attachment-checks.md#工作端轨迹复核)和[附件间隙](motion-attachment-checks.md#附件与蒙皮的间隙)。
