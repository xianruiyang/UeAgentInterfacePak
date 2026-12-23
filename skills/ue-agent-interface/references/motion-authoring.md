# 单角色逐骨动画

在项目内用 `py` 运行一个短脚本。单角色从参考姿势建片，按下表和示例可直接写主动目标、提交及读回。曲线、关节限位、骨链 IK、随动与烘焙由 UE 处理。已有骨架数据直接复用，仅当绑定、时钟、控制类型超出这里或实测与接口不符时再查[原生 HJSON](hjson-workspace.md#逐骨制作)及实现。

## 先选作用点和运动参照

用一句话说明本段哪个点相对谁走哪条路、哪个面要朝哪边、哪里提供支撑。选用满足它们的最少目标。骨上的 `Mount` 或 `offset` 确定控制点及局部轴，`ref` 决定键值及插值所用空间。两者独立。

| 需要保持的关系 | 写法 |
| --- | --- |
| 主体转身或移动时，仍按场景中的路线、落点或方向运动 | 优先 `ref={"space":"sequence_world"}`，键用序列世界坐标 |
| 路线定义在网格组件内 | 省略 `ref`。用 `a.scene()["component_to_world"]` 区分组件和世界。两者固定时可整段换算，组件运动时要按实际时刻换算 |
| 目标本来就应随某骨或安装架一起动 | `ref=骨名` 或 `ref=mount`。`ref="root"` 是同一绑定里的真实根骨，目标跟着它转。移动物体另见[逐骨制作](hjson-workspace.md#逐骨制作) |
| 关节自身开合、扭转或维持局部形状 | `a.joint`。只需解除中段弯向歧义时，先看实际解，在偏离区间单独加轻量提示 |

先设作用端与独立的支撑、主体运动。若上游另有空间路线，用 `a.move` 控制能独立改变该路线的近端骨点。先查[整链相容性](../../ue-essential-knowledge/references/06-animation-controlrig/bone-chain-contact-follow.md#整链目标相容性)，同一刚体可推出的点留作核对。其余中段给 IK，空闲分支给随动。先看首稿中哪一个意图没实现，再决定是否增加控制。

## 选取发力段与过点

**先认清要做哪一段。** `video.transitions(reference)` 只按画面变化列候选，高速运动也会入选。看过候选两侧后，给独立动作登记原速区间和对应重播，再按 `[起帧, 下个切点)` 建 Clip。匀速重播能用两个对应事件做时间换算 `t = t0 + (s-s0)*(t1-t0)/(s1-s0)`，其中 `t` 是原速时间，`s` 是重播时间。用另一处经过验证，变速或重剪后分段核对。每镜记录起势、关键通过和顺势延伸的支撑与朝向。

**附件有遮挡，先别填方向。** 第一行观察从两端都清楚的画面取，记下连接点、两端各自的外形和所在一侧。从这里跟同一处外形回到起势，往后跟到重新展开。把[真正看得见的一端](#有参考时先看目标投影)连同像素写进试摆，保留换边前、后两次观察。改了避让、纵深或支撑，就用它们再查保存后的经过时刻。

**先编发力段，再摆姿势。** 对每个主控分量先写一行分段，标明必须同步的事件。取样表单独留。准备、连续发力含顺势延伸、独立回收有各自的起止。一次动作走过多个方向仍可是一段。切镜、变向、其他骨的关键帧都不自动定义本分量的发力边界。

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

**刚性附件随整链一起做。** 同一次固定安装只标定一次，各镜共用同一个挂点和附件。先查[装配与接触](#附件与蒙皮的间隙)，首稿和终稿都按[实际工作端查折返](#工作端轨迹复核)。要求位置与指向沿同一条弧线通过时，起稿直接用下方的 `a.transform`。把同一组姿势拆成 `move` 与 `direction`，即便起止相同，也会按不同行程给自由过点排时。只要求单个分量时才省掉另一分量。

### 有参考时先看目标投影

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

**避让时保住可见方向。** 标记在局部负轴时，把 `visible_axis(v, pixels, -tail_length, hint, pivot_cm=x)` 返回的正轴用于[整链试摆](#刚性附件先和骨链一起摆)。`x` 是当前连接点的组件位置。`hint` 提供正轴的纵深分量，省略时轴平行画面。每换一个链根姿势或纵深候选都重算，投回同一负轴标记，不能自由改三个方向分量后只查间隙。能量到长度和近端位置时可[直接求两种纵深](#参考画面和三维目标)。

在候选之间比较 `pair_error(pixels, screen_pair(v, pose, local_marks), span_px)`，也可把两个分量加入少数姿势的拟合残差。机位与尺寸可比时取原片两点距离。比例不同时取按已知比例换算的距离，或同一时刻已认可的试摆投影长度。不能每轮拿候选自己的长度作目标，否则标记缩成一点也可能方向正确。长度未知时只判断清楚可见的方向与先后。用 `control=g.at(work_cm)` 时将两点换成 `np.asarray([pivot_cm,mark_cm])-work_cm`。控制架还旋转了，再把偏移转回该架。

`pair_error` 会抵消两点共同的画面平移。另看 `compare_pair` 的原点差。用分散且独立的参照给固定镜头做一次 `v.align`，不要用待查的点校准。将支点、链根、连接点、工作端的同帧组件位置依次排成 `xyz`，原片对应像素排成 `uv`。用 `np.diff(v.project(xyz) - uv, axis=0)` [沿链定位偏差](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#预览与运行证据)。观察可以密，正式键仍按发力段取。

### 提交与回看

**连接要用 `with`。** `connect_project()` 返回上下文管理器，进入后才有客户端。准备时只要 `r` 即可，不用建片。明确动作后把已知资产、演员和本轮路径填入同一个脚本。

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

## 开始制作

- 准备阶段用 `r` 核实定义和参照，保留要用的轴与坐标。开始时直接把下表中的动作写进示例，`info` 只查缺项。常规参数见本页，需要确认当前安装版本时用 `inspect.signature(函数)` 或文档字符串。只在行为与约定不符时追实现。首次直接运行建片，`edit` 改同一片，`finish` 检测并采集成品。视频用未占用的项目相对前缀。
- `a.brief` 查时序和支点。保存后先看 `motion.intersections(a,window=(i,j))[0]["review"]` 中的分类、起止、峰值帧、骨对和长度。对照副机位，按[全段碰撞检查](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#全段碰撞检查)区分固定姿势与经过时穿入。先处理会贯穿整段的局部握持，再处理运动中整链绕行，别只比较总数。最终检测覆盖当前整段。同版同网格同采样可复用，换机位不用重跑。
- `definition` 为骨架定义包路径。`r.summary(bones)` 给出全骨覆盖、缺失、网格尺寸与中心、所选骨的父骨、参考组件位置和旋转类型。`r.joints(drivers)` 给出参考坐标、关节零位正轴在参考组件中的方向、轴限与联合范围。动态边界见 `r.data["bones"][b]["limits"]`，跨骨规则见 `r.data.get("couplings", {})`。核实整副定义、实际网格及可动轴，缺失时回到[定义核对](hjson-workspace.md#逐骨制作)。`r.xyz[b]`、`r.q[b]` 分别是参考组件位置和 SciPy Rotation。
- 接触别凭骨原点猜厚度。用 `marks=r.surface(bones,[0,0,-1])` 按组件方向取各骨主导的参考 LOD0 极点，方向按任务换。先看 `marks[b]["component_cm"]` 是否落在需要的接触区。合适时用 `anchor=marks[b]["offset_cm"]` 控制骨上刚性点。骨无主导顶点时字典无该项。重开后 `p.skin_point(marks[b])` 用全部权重测这个顶点的整帧轨迹，和刚性点、整块接触面分别判断。滚动时支点会换。
- `stem="/Game/Work/Take"` 自动建 LS_Take 和 AS_Take。未知演员时省略 `actor`，用 `a.scene()` 查当前关卡唯一的原生 SkeletalMeshActor 并核实网格与世界变换。多个候选、蓝图或多组件时，传实际演员的唯一名或对应组件的 object_ref。`world.actor_candidates` 只查可新建类型。
- **重开后找不到原演员**，先对照 `c.world.summary()` 和原 LS 的 `movie_scene.hjson → movie_scene.bindings[绑定名].object_ref`。场景绑定依赖原关卡。若误开别的地图，先查 `c.editor.dirty_resources()`，在允许切换时回原关卡，用原绑定新建 Clip 操作对象并通过 `a.scene()` 复核。保留原演员、序列和轨迹。只读已烘焙骨轨可直接用 `r.read(a.animation)`。
- `N` 为帧间隔数。同帧率逐帧对照时，非循环原片范围 `[i,j)` 有 `j-i` 个样本，传 `frames=j-i-1`，原帧 `k` 对应本镜 `k-i`。默认录制含真实终点 0…N，不复制倒数第二帧。循环片传整周期的间隔数，录制自动省掉重复终点。普通动作省略 `loop_delta`，原地循环为 [0,0,0]，位移循环传每圈组件位移三元组。若传完整变换字典，使用 Sequence 世界空间。另给移动基准写真实轨迹，循环差量只规定接缝。
- 分开原片时间和 UE 采样网格。出现 `The native controller did not retain the requested sample grid` 先看保存的帧率、间隔数和实际留下的 Sequence、动画，检查帧率能否被当前资产保留。若允许改采样率，按时间换算 `t=(k-i)*hz/source_fps`，总间隔取临近整数，复核累计时差、事件和末样本。逐帧保留则注明实际播放时长变化。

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

### 工作端轨迹复核

挂点顺畅，远端仍可能因一小段角度修正而突然回弹。首稿就用当前挂点的实际局部标记，分别看连接处、工作端和侧面。用一个有含义的单位方向 `direction` 检查指定的升降或推进，三维换向和单轴折返分开看。

```python
def reversals(x):
    # 均匀采样。x 为 N×3 轨迹，或沿已知任务轴的 N 个投影
    step = np.diff(np.asarray(x).reshape(len(x), -1), axis=0)
    a, b = step[:-1], step[1:]
    scale = np.maximum(np.linalg.norm(a, axis=1), np.linalg.norm(b, axis=1))
    back = np.maximum(0, -(a*b).sum(axis=1)) / np.maximum(scale, 1e-12)
    return [(int(i+1), round(float(back[i]), 2)) for i in np.argsort(-back)[:3] if back[i]>0]

for name, local in marks_on_part.items():
    x = p.point(g, local)
    print(name, reversals(x), reversals(x @ direction))
```

输出是反向分量最大的几个中间样本和对应厘米数。沿指定轴看可发现高速前进中局部先升后降的跳动。确认真实变向时机、回弹和投影缩短，不能以此作通过线。切镜分开，循环需另查首尾。标记若不在 `g` 坐标系，先按实际几何转换。用 `p.point(g, local, relative=base)` 可扣掉上游带动。

**过点前后突变，沿三处定位。** 先在目标位姿上重建同一标记，检查经过顺序、完整相对转角和绕行侧。再按实际通过时刻读回上游、弯向和末节。若给末端位姿的同时把整条链各节的试摆角也写成了主动，先撤掉重复意图，保留有依据的分支引导。最后查显示挂点、作用面和真实画幅。沿最早分歧修正，用前后连续原帧和副机位复看。

### 附件与蒙皮的间隙

预览附件只随保存后的骨或插槽运动，不写道具轨，也不参与自交检测。持久绑定或独立运动另走序列编辑。先在参考姿势定好实际安装关系，按接触区选多个蒙皮标记。固定装配也可能全段穿入或悬空，不要等到挥动结束才看。

单位缩放、用 `g.box` 表示的附件可直接复用显示参数。这里的 `g` 必须是创建盒体时的实际挂点，包括 `at` 给出的偏移。`center`、`size` 是挂点空间内的中心和全尺寸，单位为厘米。

```python
import numpy as np

def box_gap(p, g, mark, center, size):
    x = p.skin_point(mark, relative=g)
    d = np.abs(x - center) - .5 * np.asarray(size)
    return np.linalg.norm(np.maximum(d, 0), axis=-1) + np.minimum(d.max(axis=-1), 0)

parts = [g.box(center, size) for center, size in boxes]
for b, mark in marks.items():
    for j, (center, size) in enumerate(boxes):
        gap = box_gap(p, g, mark, center, size)
        print(b, j, gap.min(), gap.argmin(), gap.max())
```

负值说明该点在盒内，正值是到盒面的距离。先查发生接触的局部、最靠近的其他分支和快速经过处。固定夹持穿入时先在附件局部坐标里调整包覆分配，再核对工作端、尾端和侧面。只改预览挂点会改变所有标记的位置，须以同一份安装参数同步更新试摆和读回。整帧少量点不能排除其他位置和格间穿入。真实形状与盒体不同时，按实际表面另查。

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

以上调用都返回动作字典。共同参数为 `(bone, keys, span=None, *, weight=None, timing=None, handoff=None, hold_until=None, name=None)`。`transform`、`move`、`direction` 和 `orient` 均按[运动参照表](#先选作用点和运动参照)选 `ref`，位置偏移用 `move(...,offset=...)`。直接向实例 `a.intent` 读写额外 HJSON 字段。

- 每条通道独立。先写起终点，绕行才加过点，只有动作事件用 `(显示帧,值)`。周期写 `a.cycle([(0,v0),via,(t,v1),back],shift=0)`，省掉不需要的过点。返回 `[v0,via,(t,v1),back,v0]`，可直接传给上述目标。只含事件时可写 `a.cycle({0:v0,t:v1},shift)`。帧号在 [0,N)，按 `(帧+shift)%N` 排序，过点跟随前一事件，移位后 0 帧须有事件。单向根位移另写起终两键。
- 默认全段。按发力段依次给 `span=(t0,t1)`、`span=(t1,t2)`，交接继承动势，停稳才填 `handoff="stop"`。单值保持，提前到位用 `hold_until=主动末帧`，空档交给随动。可设 `timing=dict(profile="beta",accel_frames=升速帧数,brake_frames=制动帧数)`。同一骨、同一分量的参照、偏移或权重不同时自动分通道。相同配置的相邻段自动相接。要给特定通道稳定命名时再填 `name`。需要专门的随动设置时写 `a.intent`。
- 先查相对谁设计、到达哪一侧、是否可达，再用 `weight` 调取舍。弯向异常时先撤掉重复目标。若路线仍错，分清是作用端路径、近端独立走线还是关节多解。分别修该路径、给必要的空间过点或在短窗内提示弯向。
- 只有同一点需静止才用 `a.pin(b,point,(i,k),offset=anchor,axes="xyz",ref=None)`，默认固定组件坐标下的骨原点。若用同一局部偏移，接触起点与固定点应从同一位置换算。错相只改时间，换侧还要核对方向。查看 `brief` 的 `pin [x,y,z]` 是否落在目标一侧，先查落点再查滑移。滚动换点分段，过渡检查可达性。固定窗内无须再叠相同的大权重位置目标。

需要自动比较一组发力姿势时，先指定[作用点、主驱动和预期走向](../../ue-essential-knowledge/references/06-animation-controlrig/bone-chain-contact-follow.md#扫掠方向与关节贡献)。将 `motion.sweep_residual(point, guide, (xyz, q), parent=(parent_xyz, parent_q))` 与轨迹、朝向误差一起交给选姿优化。前两项是同一参照下的候选作用点和独立设计路线，位置数组均为 N×3，旋转为 N 个组件空间 SciPy Rotation。传入父级可扣除其带动。每段返回一行逆向和横向位移误差，按需用 `lateral` 缩放横向、用 `min_share` 表达驱动应承担的最低行程比例。按各段时长换算速度，排除反摆与制动。只把选出的主动目标送进 Clip。这是 SDK 可选代价项，直接保存不会自动猜测发力分工。

## 读回与成片

**`finish` 后必须亲自原速看完同一版无标记成片的正面和侧面。** 按[动画成品验收](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#动画成品验收)判断。先看画面实际发生了什么，再用调试点、读回和检测结果定位问题。单机位只够局部排查。任一面仍有偏差都不能通过。

- 原序列有镜头调色或曝光时，在正侧成片和调试导出中都可传 `sequence_post_process=True`，只沿用当前镜头的后处理。逐帧回执 `sequence_post_process_applied` 可确认有没有生效。
- 调试时沿用相同机位、时间和附件，另用 `motion.movies(a, f"{prefix}-debug", directions, component_space=True, debug=True, attachments=parts)`。黄点表示世界或网格组件空间的主动控制，蓝点表示相对骨骼或其他绑定的局部控制。同像素重合时蓝心黄环。黄点不能区分世界和组件，须看 `reference`。相机参数 `component_space` 不改变控制空间。
- 点跟随当前实际播放的骨骼及其控制偏移。主动区间末尾保持时仍显示，转入随动后消失。点不代表期望目标、键帧或接触成功。控制点密集时传 `debug=[bone_a, bone_b]` 仅看指定骨骼。`motion.capture` 也支持这些选项。查看回执 `frames[].active_control_counts` 区分画面中的两类点和画外点。保存版要用含动作源的原序列及其对应动画。

- `save()` 求解、保存并重开。同一实例再次保存，或新进程 `save(edit=True)`，会**替换该绑定的整份动作源**，漏写的旧目标会删除。只对专用序列使用。显示率和输出率已同时指定，手写 HJSON 则需另指定 `output.sample_rate`。未变更的提交不能计作求解。
- `a.brief()` 的 `model key peak` 按量纲报告重开后模型轨迹偏差最大的通道。全表 `a.key_errors()` 按通道给出 `(偏差,帧)`。只比较上述常规目标能定位到整帧的起终点和定时键。投影的 `screen_uv_pct` 为横纵偏差分别除以宽高后取向量长度再乘 100，`behind_camera` 给出相机背后事件数及首帧。无定时过点、特殊参照、未观察到的通道与压缩后半帧要另看。偏差小也需确认目标设计与成片符合参考。
- 改稿优先打印 `a.brief({b:"yz", other:"x"}, relative=base, supports="pins")`，只取任务关心的轴。传骨名列表取全部轴，省略位移或支撑选项可单看求解耗时、源键、定时过点、采样和接缝。求解已计入提交到重开。数值后的 @ 是帧号。需要字典时用同参数的 `a.report()` 代替，三轴按 [最小,最大,最小帧,最大帧]。半帧变速或反向峰值用于定位，不直接判错。
- `supports="pins"` 直接读回组件空间、整帧区间、三轴位置固定的支点。已用 `marks=r.surface(...)` 时传 `supports=marks`，同一偏移另报蒙皮点整帧 XY 滑移和 Z 高度。两种都在压缩播放整帧与半帧查该骨主导的 LOD0 顶点，`LOD0 low vs pin Z` 是每次取最低点后，相对固定高度的最小和最大差值。负值表示穿过该水平面。点稳而边缘下沉时先看该帧朝向、支点选择和滚动换点。它只测这一骨的范围。斜面改用 `a.support(b,i,j,offset,normal,surface_plane=面上一点)`。移动参照、部分锁和小数帧另测。
- `supports` 每项为 (骨名,始,末,可选骨局部偏移)，测压缩播放的滑移与相对初始面的起落。固定窗通常为 [i,k)，整帧在 i…k−1，末窗右端含片尾。测量含两端，松开另看 k−1…k。同一接触复用同一标记，不能混报骨原点和表面点。只复查成品用 `p=r.read(a.animation)`、`p.point(b,offset,relative=base)`、`a.support(b,i,j,offset)`。循环还要看跨缝连续多帧的局部走向，根位移和首尾速度相等时局部仍可能折返。
- 少量过渡用 `print(p.trace({tip:"yz"},[i,j,k],relative=base))`，可跨缝列帧。省略 `relative` 看组件坐标，传 `markers=marks` 看蒙皮点。核对两端相对走向用 `d=p.point(u,relative=base)-p.point(v,relative=base)`，查有关轴的极值和帧号。分量过零只说明投影换序，结合动作意图与实网判断。整帧数据 `p.xyz[b]`、`p.q[b]`、`p.skin_point(marks[b])` 分别为组件位置、SciPy 旋转和顶点位置。
- 验证协同时取保存后同一帧的值。设 `n` 是组件空间的单位任务方向，`y = lambda b: (p.xyz[b] - p.xyz[base]) @ n`。若任务要求一端前伸时另一端领先，取 `i = y(lead).argmax()`，比较 `y(mate)[i]` 和 `y(other)[i]`，再用 `p.trace` 看前后运动方向。触发事件已知就直接取该帧。交替时交换角色复核，避免把分别出现在不同时刻的峰值当成配合证据。
- `stats,raw=motion.intersections(a)` 默认 LOD0 全段半帧。先看 `stats["review"]`，仅列前十项且不含普通未定和轻微观察。`stats["more"]` 是未在这十项展示的条数。查 `raw["local_crossing_review"]["events"]` 复核具体事件。非空 `stats["omitted"]` 表示原始事件也有截断，需要时缩小局部窗口或调 `limit`。交线长度不代表穿入深度。`brief=True` 的骨对摘要供定位，不能把列表顺序当严重程度。预览附件未计入自交，另查与其真实表面的位置关系。见[网格检查](verification-and-knowledge.md#骨骼动画网格自穿插)。
- `motion.movies(a,prefix,directions,speeds=(1,.5),repeat=4,component_space=True,size=(640,640))`。方向列表从目标指向相机。`component_space=True` 时方向、中心及速度用组件坐标，否则用世界坐标。可选 `height_cm`、`distance`（厘米）、`center`、`velocity`（cm/s）。默认按网格取景，直线循环自动跟拍。一次采集多个机位并同屏输出 `-1x.mp4`、`-0.5x.mp4`，循环不重复末帧，不修改用户视口。
- 打开输出 `path` 对应的最终文件，原速连续看完整交付范围，完全重复的循环取完整一圈并跨缝。复刻与原片同步对照，疑点慢放加密，逐项复看用户指出的问题和前后过渡。有视频理解工具时用 `get_metadata(path)` 得到 `source_ref`，再用 `video_view` 连续覆盖所需时段。离线要求或工具不可用时用本地 FFmpeg 连续解码并查看画面。只完成解码或抽看几帧不能判断整段运动。
