# 由投影反推姿势

## 参考画面和三维目标

原片与成片用同一有效画幅。单点 `observe` 只给投影。成对输入中 `near,far` 是同一刚体两端绝对像素 [x,y]，向右、向下为正。它会同时写位置投影和三维主轴，远端只给方向，不保留像素长度或绕轴转角。`h0,h1,h2` 是各自时刻的组件方向提示，只取沿视线的分量。省略提示会假设轴平行画面。若只知投影，请改用单点。中间时刻为 `None` 表示不定时过点。

沿一处可认的外形从展开跟到缩短，再从另一边追回来。若原点和两侧标记共线、全部在相机前，投影顺序不会颠倒。**只见反侧标记时，将像素差取反才是主轴的投影方向。** 两端接近重合时方向不稳。遮挡只说明看不见，不能把露出的长度代作标记间距。

用 `v=v.align(xyz,pixels)` 校正取景中心和尺度。至少配对两个组件位置和对应像素，覆盖不同高度和横向。留其他位置复核。取景有疑问时先 `motion.movies(a, test_prefix, v, frames=[0,mid,N], attachments=parts)` 试录至少两个不同的有效样本，单帧不能编码成视频。遇墙先用较短距离重建 View 并重校透视。整镜保持方向、距离和画幅一致，不按帧挪镜头补动作。

**可见标记在固定主轴上时求候选方向。** 试摆原点 `pivot_cm`，先把它投回原画幅，确认与原片原点对齐。用标记的像素射线与球求交。球心是试摆原点，半径是标记距离。沿局部主轴为正，另一侧取负。

```python
import numpy as np
from scipy.spatial.transform import Rotation as R

def axes_from_view(v, pivot_cm, marker_px, signed_cm):
    # 标记在附件轴上距原点 signed_cm，沿 +X 为正，反侧为负
    if signed_cm == 0:
        raise ValueError("Choose a mark distinct from the pivot")
    w,h = v.size
    u,t = marker_px
    f = w / (2 * np.tan(np.deg2rad(v.hfov) / 2))
    ray = R.from_quat(v.frame["rotation_xyzw"]).apply([f,u-w/2,h/2-t])
    ray /= np.linalg.norm(ray)
    a = np.asarray(pivot_cm) - v.frame["translation_cm"]
    b = a @ ray
    disc = signed_cm**2 - np.sum((a-b*ray)**2)
    if disc < 0:
        return []
    return [(z*ray-a)/signed_cm for z in np.unique(b + np.array([-1,1])*np.sqrt(disc)) if z > 0]
```

将候选方向代入 `v.project(pivot_cm + signed_cm*d)`。正反两端各自投回。同一标记的深浅两解投到同一处，用进入和离开时的转向、遮挡、附着骨和上游弯向选择连续的一支。无交点先查画幅、物长和近端位置，不缩放附件凑数。若长度不确定，用同镜清楚时的投影长度作基准，比缩短比例和重现顺序。遮挡或模糊时保留不确定的分量。

**先验证转动的符号和参照。** 用可见的两条方向直接构造组件朝向。设 `u0` 是参考姿势里能辨认的主轴，`s0` 为横向。用 `f=r.mount(b,r.xyz[b],u0,s0)`，随后 `a.orient(b, [(t, f.aim(u,s)) for t,u,s in events])`。只知道主轴时用 `a.direction`。若自行算出绝对旋转 `q`，先看 `q.apply(f.axis())` 指向哪边，再与同一时刻相邻点的位置核对。局部旋转要沿父链合成后再比。起点想向一侧倾、末端却往另一侧走时，先辨清反向补偿是否有意，别直接加权。

**位置和方向需要独立排时时**，用 `a.observe(b, points, v, offset=g.offset())` 与 `a.direction(b, axes, axis=g.axis())` 分写。方向事件用 `v.bearing(near, [dx,dy], hint)`，近端可填同一时刻的像素 XY 或组件位置 XYZ。`[dx,dy]` 是近到远的有向像素差，向右、向下为正。近端三维位置已有确切依据时可用 `a.move`。一段轴线被遮挡时用前后运动和第二机位判断，勿将不同物体上的点连成刚性轴。

同机位把两端都投回原画幅。试摆看 `v.project(origin_cm + length*d) - v.project(origin_cm)`，保存后看 `v.project(p.point(g, tip_cm)) - v.project(p.point(g))`。逐段对照这条向量的方向、长度和转折顺序。画面里近端重合，远端却长时间展开或跳到另一侧，先查认错端点、纵深和整链转向，再用 `a.key_errors()` 查实际偏离。

```python
v = motion.View(direction, center, height_cm, (width, height), distance)  # 组件空间，中心指向相机
a.observe(b, [(t0, xy0), (t1, xy1)], v, offset=local_point)  # 左上为原点，像素
p = a.save()
print(v.project(p.point(b, local_point))[[t0, t1]], a.key_errors())
take = motion.movies(a, prefix, v, attachments=parts)[0]["path"]
from uai import video
video.compare([reference, take], output, starts=[start_seconds, 0], duration=seconds, height=540)
```

上述固定机位以组件 Z 为竖直方向。相机距离、拍摄中心与画面中心处可见高度用厘米。保持同一机位、画面比例和时间轴，循环末帧或下一镜首帧不重复。视角不明先比主体内的相对高低、弯向和支撑。镜头跟随或缩放时不能把像素位移直接当角色位移。

检查位置与方向冲突时，用 `p.reach(base, b, t, point, offset=g.offset(), axis=g.axis(), direction=d)`。输入这一时刻原本想要的组件空间点与指向。`excess_cm>0` 表示按当前链根、段长和安装方式，即使绕轴自由也够不到。向上换链根再测，判断哪里需要移动。`0` 仅表示距离一项未排除，仍须查弯向、限位和接触。没有方向目标时省略 `axis,direction`。

观察目标用 `p.reach(base, b, t, near_xy, view=v, offset=g.offset(), axis=g.axis(), direction=d)`。这里允许沿视线任意前后移动，仍有正差就不能靠改纵深或拧末端解决。`a.brief()` 中的 `screen_chain_gap_cm` 指出某一时刻固定哪一级上游仍然够不着。`a.key_errors()` 可查各组峰值。只有同骨同事件的唯一组件方向才一起计入。先看标定和挂点，再核对这一级在原片中的移动、转身和支撑是否遗漏。若是猜测的纵深提示造成冲突，去掉方向重测，别给所有目标一起加权。它只描述当前草稿和保存姿态的关系。

**复核每条运动的首个分歧。** 同屏前后各留可对照的支点和主体。检查主链先带动还是末节补拧、同一标记从哪侧经过、谁先减速。若某分支一直追不上，不急着提前整条轨道。先在受影响时段核实目标是否可达、主链是否同向、通过姿势是否误作停点。改后重录两机位，看完实际交付文件。
