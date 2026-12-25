# 作用端走线、附件间隙与发力方向

沿用[登记挂点](motion-attachment.md) `g` 和保存读回 `p`。示例用 `import numpy as np`。

## 工作端轨迹复核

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

## 附件与蒙皮的间隙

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

## 扫掠残差

需要自动比较一组发力姿势时，先指定[作用点、主驱动和预期走向](../../ue-essential-knowledge/references/06-animation-controlrig/bone-chain-contact-follow.md#扫掠方向与关节贡献)。将 `motion.sweep_residual(point, guide, (xyz, q), parent=(parent_xyz, parent_q))` 与轨迹、朝向误差一起交给选姿优化。前两项是同一参照下的候选作用点和独立设计路线，位置数组均为 N×3，旋转为 N 个组件空间 SciPy Rotation。传入父级可扣除其带动。每段返回一行逆向和横向位移误差，按需用 `lateral` 缩放横向、用 `min_share` 表达驱动应承担的最低行程比例。按各段时长换算速度，排除反摆与制动。只把选出的主动目标送进 Clip。这是 SDK 可选代价项，直接保存不会自动猜测发力分工。
