# 按视频复刻动作

**先认清要做哪一段。** 用 `from uai import video`。 `video.transitions(reference)` 只按画面变化列候选，高速运动也会入选。看过候选两侧后，给独立动作登记原速区间和对应重播，再按 `[起帧, 下个切点)` 建 Clip。匀速重播能用两个对应事件做时间换算 `t = t0 + (s-s0)*(t1-t0)/(s1-s0)`，其中 `t` 是原速时间，`s` 是重播时间。用另一处经过验证，变速或重剪后分段核对。每镜记录起势、关键通过和顺势延伸的支撑与朝向。

**附件有遮挡，先别填方向。** 第一行观察从两端都清楚的画面取，记下连接点、两端各自的外形和所在一侧。从这里跟同一处外形回到起势，往后跟到重新展开。把[真正看得见的一端](#有参考时先看目标投影)连同像素写进试摆，保留换边前、后两次观察。改了避让、纵深或支撑，就用它们再查保存后的经过时刻。

## 有参考时先看目标投影

试摆、读回和主画面共用一个 `View`。先把原片有效画幅映射到 `v.size`，扣掉字幕条和留边并保持宽高比。取过轴前、过轴附近和重新展开时的像素。先按实物认出标记，再用画面方向生成试摆，不能把自己猜的方向投回屏幕当作原片依据。

```python
import numpy as np
from scipy.spatial.transform import Rotation as R

def visible_axis(v, pixels, signed_cm, hint=None, *, pivot_cm=None):
    # pixels 为连接点和已认出的轴上标记。signed_cm 是标记到连接点的带符号局部 X
    origin, mark = np.asarray(pixels, float)
    # 试摆连接点与原片不完全重合时，绕当前连接点的视线调整纵深
    return v.bearing(origin if pivot_cm is None else pivot_cm, np.sign(signed_cm) * (mark-origin), hint)

def screen_pair(v, pose, local_marks):
    # pose 是控制架的组件目标。local_marks 是该架中两个或多个标记的实际厘米坐标
    x = np.asarray(pose["translation_cm"])
    q = R.from_quat(pose["rotation_xyzw"])
    return v.project(x + q.apply(local_marks))

# 每条观测 (本镜样本, 控制架内两点, 原片两点像素)。第二点始终跟踪同一物理标记。
# 例如 (i, [pivot, tail], [[u0,v0],[u1,v1]])。点在反侧时 tail 自身取反侧坐标。
def pair_error(observed, projected, span_px):
    # 给试摆选解或拟合用。原片两点清楚可分，span_px 是独立确定的预期投影长度，单位像素，须大于零
    a = np.subtract(observed[1], observed[0])
    b = np.subtract(projected[1], projected[0])
    return b / span_px - a / np.linalg.norm(a)

def compare_pair(i, observed, projected):
    u, w = np.asarray(observed, dtype=float)
    o, m = np.asarray(projected, dtype=float)
    a, b = w-u, m-o
    opposite = [axis for axis,x,y in zip("xy",a,b) if x*y < 0]
    print(i, "原点差", (o-u).round(1), "原片和当前", a.round(1), b.round(1), "异侧", opposite)
    return b-a
```

用 `compare_pair` 看同一标记的分量何时变号，向右、向下为正。模糊、重合或偏差小于辨点误差时看两侧清晰帧。试摆就错侧，先查端点身份、绕行和机位。若读回的顺序正确但换边太晚或太早，对照 `transform_passages`、邻帧的轴向和骨链弯向。路线对而时机错时，先调发力节奏。原片明确要求某次过轴与另一事件同步，才给这次经过定时，保留同一个连续动作。

**避让时保住可见方向。** 标记在局部负轴时，把 `visible_axis(v, pixels, -tail_length, hint, pivot_cm=x)` 返回的正轴用于[整链试摆](motion-attachment.md#刚性附件先和骨链一起摆)。`x` 是当前连接点的组件位置。`hint` 提供正轴的纵深分量，省略时轴平行画面。每换一个链根姿势或纵深候选都重算，投回同一负轴标记，不能自由改三个方向分量后只查间隙。能量到长度和近端位置时可[直接求两种纵深](motion-projection.md#参考画面和三维目标)。

在候选之间比较 `pair_error(pixels, screen_pair(v, pose, local_marks), span_px)`，也可把两个分量加入少数姿势的拟合残差。机位与尺寸可比时取原片两点距离。比例不同时取按已知比例换算的距离，或同一时刻已认可的试摆投影长度。不能每轮拿候选自己的长度作目标，否则标记缩成一点也可能方向正确。长度未知时只判断清楚可见的方向与先后。用 `control=g.at(work_cm)` 时将两点换成 `np.asarray([pivot_cm,mark_cm])-work_cm`。控制架还旋转了，再把偏移转回该架。

`pair_error` 会抵消两点共同的画面平移。另看 `compare_pair` 的原点差。用分散且独立的参照给固定镜头做一次 `v.align`，不要用待查的点校准。将支点、链根、连接点、工作端的同帧组件位置依次排成 `xyz`，原片对应像素排成 `uv`。用 `np.diff(v.project(xyz) - uv, axis=0)` [沿链定位偏差](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#预览与运行证据)。观察可以密，正式键仍按发力段取。

复刻以[完整成片](motion-review.md)为准。只有需要从画面反推空间姿势时才用[三维候选](motion-projection.md)。
