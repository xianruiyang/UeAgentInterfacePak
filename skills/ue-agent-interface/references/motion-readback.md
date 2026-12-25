# 保存后的运动与时序

## 重开偏差与支点

使用[逐骨 SDK](motion-authoring.md)时，`r` 是 Rig，`a` 是 Clip，`p` 是保存读回。只有原生成品时直接查[全骨运动](#保存后的全骨运动检查)。

- `a.brief()` 的 `model key peak` 按量纲报告重开后模型轨迹偏差最大的通道。全表 `a.key_errors()` 按通道给出 `(偏差,帧)`。只比较[常规目标](motion-targets.md)能定位到整帧的起终点和定时键。投影的 `screen_uv_pct` 为横纵偏差分别除以宽高后取向量长度再乘 100，`behind_camera` 给出相机背后事件数及首帧。无定时过点、特殊参照、未观察到的通道与压缩后半帧要另看。偏差小也需确认目标设计与成片符合参考。
- 改稿优先打印 `a.brief({b:"yz", other:"x"}, relative=base, supports="pins")`，只取任务关心的轴。传骨名列表取全部轴，省略位移或支撑选项可单看求解耗时、源键、定时过点、采样和接缝。求解已计入提交到重开。数值后的 @ 是帧号。需要字典时用同参数的 `a.report()` 代替，三轴按 [最小,最大,最小帧,最大帧]。半帧变速或反向峰值用于定位，不直接判错。
- `supports="pins"` 直接读回组件空间、整帧区间、三轴位置固定的支点。已用 `marks=r.surface(...)` 时传 `supports=marks`，同一偏移另报蒙皮点整帧 XY 滑移和 Z 高度。两种都在压缩播放整帧与半帧查该骨主导的 LOD0 顶点，`LOD0 low vs pin Z` 是每次取最低点后，相对固定高度的最小和最大差值。负值表示穿过该水平面。点稳而边缘下沉时先看该帧朝向、支点选择和滚动换点。它只测这一骨的范围。斜面改用 `a.support(b,i,j,offset,normal,surface_plane=面上一点)`。移动参照、部分锁和小数帧另测。
- `supports` 每项为 (骨名,始,末,可选骨局部偏移)，测压缩播放的滑移与相对初始面的起落。固定窗通常为 [i,k)，整帧在 i…k−1，末窗右端含片尾。测量含两端，松开另看 k−1…k。同一接触复用同一标记，不能混报骨原点和表面点。只复查成品用 `p=r.read(a.animation)`、`p.point(b,offset,relative=base)`、`a.support(b,i,j,offset)`。循环还要看跨缝连续多帧的局部走向，根位移和首尾速度相等时局部仍可能折返。
- 少量过渡用 `print(p.trace({tip:"yz"},[i,j,k],relative=base))`，可跨缝列帧。省略 `relative` 看组件坐标，传 `markers=marks` 看蒙皮点。核对两端相对走向用 `d=p.point(u,relative=base)-p.point(v,relative=base)`，查有关轴的极值和帧号。分量过零只说明投影换序，结合动作意图与实网判断。整帧数据 `p.xyz[b]`、`p.q[b]`、`p.skin_point(marks[b])` 分别为组件位置、SciPy 旋转和顶点位置。
- 验证协同时取保存后同一帧的值。设 `n` 是组件空间的单位任务方向，`y = lambda b: (p.xyz[b] - p.xyz[base]) @ n`。若任务要求一端前伸时另一端领先，取 `i = y(lead).argmax()`，比较 `y(mate)[i]` 和 `y(other)[i]`，再用 `p.trace` 看前后运动方向。触发事件已知就直接取该帧。交替时交换角色复核，避免把分别出现在不同时刻的峰值当成配合证据。

## 保存后的全骨运动检查

从实际播放的 Animation Sequence 开始。用资产包路径查 UE 上的当前版本，不传制作草稿。先看全段，再按实际骨名和秒数下钻。下面的 `sequence`、`mesh`、`bone` 取自目标资产，`begin_s` 与 `end_s` 是该序列的局部秒数。

```python
def read_motion(sequence, **options):
    args = {"where": {"motion": options}} if options else {}
    reply = client.asset.find(at=sequence, want="rules", text="motion_analysis",
                              source="ue", **args)
    reply.raise_for_error()
    return reply.payload["rule"]["motion_analysis"]

report = read_motion(sequence, skeletal_mesh=mesh)
focus = read_motion(sequence, skeletal_mesh=mesh, bones=[bone],
                    range_s=[begin_s, end_s], raw=True)
```

- 先读 `playback`、`native_hz`、`playback_bones`、`selected_bones`、缺测及实测样本。省略网格时按序列骨架检查。核对 `whole`（原生整帧）和 `half`（含半帧和窗边）。`frame` 用原生帧率，跨时钟定位用 `s`。一个显示帧可以对应多个原生键。
- `local_deg_s` 看关节相对父骨的旋转，`component_cm_s` 看网格组件空间骨原点的运动。查 `short_reversal`、`consecutive_changes`、`abrupt_slowdown`，结合 `peak_speed` 和原片事件判断是否异常。同一时刻许多下游骨一起跳时，沿父链查局部转角最先变化的骨。默认合并邻近峰，`top` 取每项 1–32 个，`raw=True` 看未合并的排名。单骨 `detail` 最多给 32 个采样，后续缩窗继续。
- 只在实际支撑窗加 `support={"bone": bone, "offset_cm": offset, "reference_s": begin_s, "normal": normal}`。按需给 `reference_bone`。锚定测得的平面原点时用 `origin_cm` 替换 `reference_s`。相对首次姿势的漂移不能证明最初已经贴合。物体轨迹不在该骨架时，另取同步道具位姿核对。
- 循环显式传 `loop_delta={}` 表示原地循环，位移循环填每轮实际的 `translation_cm`、`rotation_xyzw`。核对接缝两侧的姿态和速度。扫描反映已采样的运动，意图与视觉判断按[成品骨轨连续性](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#成品骨轨连续性)复核。穿插另查实际网格。
