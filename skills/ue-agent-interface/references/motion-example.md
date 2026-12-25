# 逐骨提交与回看示例

**连接要用 `with`。** `connect_project()` 返回上下文管理器，进入后才有客户端。准备时只要 `r` 即可，不用建片。明确动作后把已知资产、演员和本轮路径填入同一个脚本。

下面是按需选用的片段。变量由当前动作提供。刚性附件且固定镜头时，`screen_pair` 和 `compare_pair` 取自[参考投影](motion-reference.md#有参考时先看目标投影)。

```python
import sys
import numpy as np
import uai
from uai import motion, video

def drive_path(write, control, poses, keep, *, events=(), **options):
    # poses[i] 是此控制架在所选 ref 中的目标。每项独立选 keep 和 events
    keys = [(i, poses[i]) if i in events else poses[i] for i in keep]
    return write(control, keys, span=(keep[0], keep[-1]), **options)

with uai.connect_project(io_timeout_seconds=120) as c:
    r = motion.Rig(c, definition)
    a = motion.Clip(r, stem, actor, frames=N, fps=hz, loop_delta=delta)
    if "info" in sys.argv:
        print(r.summary(bones), r.joints(drivers), a.scene())
        sys.exit()
    if fixed_shot:
        v = motion.View(camera_side, center, height_cm, (width, height), distance)  # 向量从中心指向相机
        if anchors:
            v = v.align(*zip(*anchors))
    g = r.mount(tip, origin_cm, axis, side)  # 在分镜循环外标定，切镜不改这三个参数
    world = {"space": "sequence_world"}  # 本例的作用端、主体朝向和落点都按场景给值
    if rigid_sweep:
        control = g.at(work_point_cm)
        if fixed_shot:
            for i, local_marks, pixels in observations:
                # 画面投影使用组件量。若键是世界量，先按同一时刻的组件变换取回组件位姿
                compare_pair(i, pixels, screen_pair(v, component_trial[i], local_marks))
        # 这里按场景路线制作。i1 只给形状，确有同步事件才加 events={i1}
        drive_path(a.transform, control, world_poses, [t0, i1, t2], ref=world, timing=drive)
        drive_path(a.transform, control, world_poses, [t2, t3], ref=world, timing=recovery)
        if proximal_has_own_path:
            a.move(proximal, [p0, p1], (p_start, p_end), ref=world)
    elif fixed_shot and axis_known:
        a.observe(g, [(t0,near0,far0,h0), (None,near1,far1,h1), (t2,near2,far2,h2)],
                  v, span=(t0,t2))
    elif fixed_shot:
        a.observe(tip, [(t0,xy0), (None,xy1), (t2,xy2)], v, span=(t0,t2), offset=g.offset())
    else:
        a.move(tip, [begin, via, finish], span=(t0,t2), ref=path_ref, offset=g.offset())
    a.orient(base, [start_turn, end_turn], span=(b0,b1), ref=world)  # 主体、支撑各自排时
    marks = r.surface(support_bones, -np.asarray(outward))  # 指向支撑面，先核实落点
    anchor = marks[support]["offset_cm"]  # 仅当该点实际承重
    a.move(support, [lift, clear, land], span=(s0,s1), ref=world, offset=anchor)
    if "finish" in sys.argv:
        stats, raw = motion.intersections(a)
        print(stats["counts"], stats["review"], stats["more"], stats["omitted"])
        directions = [front_direction, side_direction]  # 按该网格实际正向取正面和侧面
        outputs = motion.movies(a, prefix, directions, component_space=True, speeds=(1,.5), attachments=parts)
        if fixed_shot:  # 另有约定的参考机位时补录，已覆盖的机位直接复用
            outputs += motion.movies(a, f"{prefix}-reference", v, attachments=parts)
        print([item["path"] for item in outputs])
    else:
        p = a.save(edit="edit" in sys.argv)
        print(a.brief({tip:"xyz"}, supports="pins"))  # 组件空间范围。世界路径还要核对控制架与组件变换
        for b, mark in marks.items():  # outward 为支撑平面的外向单位法线，on_plane 是面上一点
            gap = (p.skin_point(mark) - on_plane) @ outward
            print(b, gap.min(), gap.argmin())
        if fixed_shot and rigid_sweep:
            print(a.key_errors())
            for i, local_marks, pixels in observations:
                compare_pair(i, pixels, [v.project(p.point(control, z)[i]) for z in local_marks])
```

只留需要的分支。无支撑跳过 `marks`，无附件用骨点和 `parts=[]`。独立回收才写第二次调用。`drive`、`recovery` 按行程和时间选升速与制动，例如 `dict(profile="beta", accel_frames=up, brake_frames=down)`。先保存，再用 `finish` 看成片。重录用新前缀。

- 准备阶段用 `r` 核实定义和参照，保留要用的轴与坐标。按[目标与曲线](motion-targets.md)选实际需要的调用，`info` 只查缺项。需要确认当前安装版本时用 `inspect.signature(函数)` 或文档字符串。只在行为与约定不符时追实现。首次直接运行建片，`edit` 改同一片，`finish` 检测并采集成品。视频用未占用的项目相对前缀。
- `a.brief` 查时序和支点。保存后先看 `motion.intersections(a,window=(i,j))[0]["review"]` 中的分类、起止、峰值帧、骨对和长度。对照副机位，按[全段碰撞检查](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#全段碰撞检查)区分固定姿势与经过时穿入。先处理会贯穿整段的局部握持，再处理运动中整链绕行，别只比较总数。最终检测覆盖当前整段。同版同网格同采样可复用，换机位不用重跑。

重存同一绑定会整体覆盖其动作源。`finish` 的验收方法见[读回与成片](motion-review.md)。
