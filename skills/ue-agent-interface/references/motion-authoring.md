# 单角色逐骨动画

在项目内用 `py`，导入 `import uai` 和 `from uai import motion`。从参考姿势开始，按逐骨目标、曲线、关节限位、骨链 IK 与随动求解并烘焙。多绑定、换手或独立道具轨见[逐骨 HJSON](motion-hjson.md)。仅明确要求物理实验时启用动力学。

## 开始制作

1. 用实际网格的可复用定义。先查全骨限位、轴与耦合，包括本次不用的骨。仅真实用途明确无需限位的骨可留空。先取得参考网格尺寸、中心和骨在组件空间的位置与朝向，再安排目标。
2. `with uai.connect_project() as c:` 内用 `r=motion.Rig(c, definition)`，查 `r.summary(bones)`、`r.joints(drivers)`。已有有效结果直接复用。缺定义查[骨架核对](motion-definition.md)。
3. `a=motion.Clip(r, stem, actor, frames=N, fps=hz)`。`N` 是帧间隔数。`stem` 取专用包前缀，`actor` 指向实际演员。原地循环给 Clip 加 `loop_delta=[0,0,0]`，`N` 取一整圈。位移循环、绑定或接地偏移见[建片参数](motion-clip.md)。有原片先[确认动作和可见端](motion-reference.md)，需反推纵深再查[三维候选](motion-projection.md)。有刚性附件先[标定并试摆](motion-attachment.md)，首稿与终稿核对[末端折返和间隙](motion-attachment-checks.md)。

## 先选作用点和运动参照

用一句话说明本段哪个点相对谁走哪条路、哪个面要朝哪边、哪里提供支撑。选用满足它们的最少目标。骨上的 `Mount` 或 `offset` 确定控制点及局部轴，`ref` 决定键值及插值所用空间。两者独立。

| 需要保持的关系 | 写法 |
| --- | --- |
| 主体转身或移动时，仍按场景中的路线、落点或方向运动 | 优先 `ref={"space":"sequence_world"}`，键用序列世界坐标 |
| 路线定义在网格组件内 | 省略 `ref`。用 `a.scene()["component_to_world"]` 区分组件和世界。两者固定时可整段换算，组件运动时要按实际时刻换算 |
| 目标本来就应随某骨或安装架一起动 | `ref=骨名` 或 `ref=mount`。`ref="root"` 是同一绑定里的真实根骨，目标跟着它转。移动物体另见[逐骨制作](motion-hjson.md#逐骨制作) |
| 关节自身开合、扭转或维持局部形状 | `a.joint`。只需解除中段弯向歧义时，先看实际解，在偏离区间单独加轻量提示 |

先设作用端与独立的支撑、主体运动。若上游另有空间路线，用 `a.move` 控制能独立改变该路线的近端骨点。同一刚体可推出的点留作核对。目标互相牵制时再查[整链相容性](../../ue-essential-knowledge/references/06-animation-controlrig/bone-chain-contact-follow.md#整链目标相容性)。其余中段给 IK，空闲分支给随动。先看首稿中哪一个意图没实现，再决定是否增加控制。

## 选取发力段与过点

**先编发力段，再摆姿势。** 对每个主控分量先写一行分段，标明必须同步的事件。取样表单独留。准备、连续发力含顺势延伸、独立回收有各自的起止。一次动作走过多个方向仍可是一段。切镜、变向、其他骨的关键帧都不自动定义本分量的发力边界。

每次发力先写起终值。绕行才加不带帧号的过点，必须同步才写 `(帧,值)`。相接默认传递动势，真正停稳才用 `handoff="stop"`。提前到位用 `hold_until` 保持，空档交随动。例如世界路线用 `a.move(b,[start,via,end],span=(i,k),ref={"space":"sequence_world"})`，不绕行就去掉 `via`。位置朝向共同扫过用 `a.transform`。周期、支点和速度参数见[目标与曲线](motion-targets.md)。需要组合示例才读[脚本片段](motion-example.md)。

## 保存与验收

`p=a.save()` 求解、保存并重开。重存或 `save(edit=True)` 会替换该绑定的整份动作源，只在专用序列上使用。`a.brief()` 查摘要，偏差或支点异常再查[读回](motion-readback.md)。普通制作关闭自动避碰，保存后用 `stats, raw=motion.intersections(a)` [全段查自交](motion-checks.md#骨骼动画网格自穿插)，接触、极值和交接查相邻帧与半帧。用 `motion.movies(a,prefix,[front,side],component_space=True)` 导出[正、侧成片](motion-review.md)，亲自原速看完同一版无标记结果。方向从目标指向相机。单视角、调试点或数字不能代替成片。仅查参数无需录制。
