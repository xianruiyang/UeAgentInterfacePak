# 逐骨目标与速度曲线

沿用[逐骨制作](motion-authoring.md)中的 Rig 实例 `r` 与 Clip 实例 `a`。

## 目标的坐标

| 调用 | 键值 | 参照 |
| --- | --- | --- |
| `a.turn(b,keys)` | 三轴旋转向量，度，或 SciPy Rotation | 绕参考组件轴的增量，自动换成父骨局部目标。零增量保持参考局部姿势 |
| `a.joint(b,keys)` | 铰链角度标量，球关节 [twist,swing_y,swing_z]，旋转向量三轴度数，orientation 为 xyzw | 资产标定关节坐标。参考姿势不一定为零 |
| `a.move(b,keys)` | 位置 [x,y,z] cm | 世界用 `ref={"space":"sequence_world"}`，省略为组件，`ref=骨名` 随指定骨运动。默认控骨原点，偏心点加 `offset=r.offset(b,参考组件点)` |
| `a.transform(control,keys)` | 每键 `motion.frame(位置,xyzw或Rotation)` 或 `motion.frame(位置,主轴,侧向)` | 控制架为骨名或 `Mount`。默认组件，世界用 `ref={"space":"sequence_world"}`，相对路径用骨名或另一 `Mount`。刚体控制只含平移和旋转 |
| `a.observe(b,keys,v)` | 可见点 [x,y] 像素 | 固定视角 `v`，可给骨局部 `offset`。只约束投影，遮挡段不虚构观测 |
| `a.observe(g,rows,v)` | 每行 `(帧,近端像素,远端像素[,方向提示])` | 刚性挂点的投影与主轴，同样可传骨名并指定局部 `offset`、`axis`。两通道共用时间，`axis_weight` 可单独调方向权重 |
| `a.direction(b,keys,axis=轴)` | 指向向量，自动归一 | `axis` 为骨局部轴，默认 +X。键值在组件或 `ref` 中。若只有参考组件方向 d，局部轴为 `r.q[b].inv().apply(d)`。相反方向之间给出决定绕行侧的非共线过点 |
| `a.orient(b,keys)` | 绝对 xyzw 或 SciPy Rotation | 默认组件，也可指定 `ref`。不能把父骨局部旋转当组件值 |

以上调用都返回动作字典。共同参数为 `(bone, keys, span=None, *, weight=None, timing=None, handoff=None, hold_until=None, name=None)`。`transform`、`move`、`direction` 和 `orient` 均按[运动参照表](motion-authoring.md#先选作用点和运动参照)选 `ref`，位置偏移用 `move(...,offset=...)`。直接向实例 `a.intent` 读写额外 HJSON 字段。

- 每条通道独立。先写起终点，绕行才加过点，只有动作事件用 `(显示帧,值)`。周期写 `a.cycle([(0,v0),via,(t,v1),back],shift=0)`，省掉不需要的过点。返回 `[v0,via,(t,v1),back,v0]`，可直接传给上述目标。只含事件时可写 `a.cycle({0:v0,t:v1},shift)`。帧号在 [0,N)，按 `(帧+shift)%N` 排序，过点跟随前一事件，移位后 0 帧须有事件。单向根位移另写起终两键。
- 默认全段。按发力段依次给 `span=(t0,t1)`、`span=(t1,t2)`，交接继承动势，停稳才填 `handoff="stop"`。单值保持，提前到位用 `hold_until=主动末帧`，空档交给随动。可设 `timing=dict(profile="beta",accel_frames=升速帧数,brake_frames=制动帧数)`。同一骨、同一分量的参照、偏移或权重不同时自动分通道。相同配置的相邻段自动相接。要给特定通道稳定命名时再填 `name`。需要专门的随动设置时写 `a.intent`。
- 先查相对谁设计、到达哪一侧、是否可达，再用 `weight` 调取舍。弯向异常时先撤掉重复目标。若路线仍错，分清是作用端路径、近端独立走线还是关节多解。分别修该路径、给必要的空间过点或在短窗内提示弯向。
- 只有同一点需静止才用 `a.pin(b,point,(i,k),offset=anchor,axes="xyz",ref=None)`，默认固定组件坐标下的骨原点。若用同一局部偏移，接触起点与固定点应从同一位置换算。错相只改时间，换侧还要核对方向。查看 `brief` 的 `pin [x,y,z]` 是否落在目标一侧，先查落点再查滑移。滚动换点分段，过渡检查可达性。固定窗内无须再叠相同的大权重位置目标。

需要自动比较发力方向时查[扫掠残差](motion-attachment-checks.md#扫掠残差)。

## 同步与绕行示例

**同步快动作有两种需求。** 需要同一时刻到达，就定这一个事件。需要从正确的一侧绕过，只取形状，去掉帧号。示意中第 12 帧有外部同步，10 只是决定绕行，其他观测留作对照。各分量按实际事件选帧，别照抄示意帧号。

```python
world = {"space": "sequence_world"}
control = g.at(work_point_cm)  # g 固定在骨上，点以 g 的局部轴表示
trial = dict(rows)  # 每个值是作用点预期的世界 motion.frame，整链试摆用于检查能否做到
a.transform(control, [trial[0], trial[6]], (0, 6), ref=world, timing=prepare)
a.transform(control, [trial[6], trial[10], (12, trial[12]), trial[15]], (6, 15), ref=world, timing=drive)
a.transform(control, [trial[15], trial[23]], (15, 23), ref=world, timing=recovery)
```

若直接传 `a.transform(control, rows, ref=world)`，整镜会共用一套起停，每个取样时刻又都被指定。首次提交前看 `a.intent["targets"]` 中每项的 `bone`、`frame`、`reference`、通道下的 `active` 及动作的 `range`、`keys`。同一骨点改变参照、偏移或权重时，SDK 默认分出独立目标。显式指定了同一个 `name` 则会提示冲突。希望相接的发力段交接动势时，保留同一通道，检查相邻段是否仍在同一主动区间。中段各关节不照抄作用端的过点和定时，只有必须卡时的过点才给 `at`。节奏有偏差，先对照读回后的 `transform_passages` 和实际画面，纠正错位的分段或同步事件。
