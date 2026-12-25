# 逐骨 HJSON 的主动、随动与交接

在[逐骨绑定](motion-hjson.md)上选通道。

**按实际作用部位和独立时段安排动作。** 用 `asset.find` 的 `where={"kind":"bone","binding":绑定名}` 找真实骨，打开返回的 `at`，按目标 `rules` 给出的 `into`、`entry` 建目标。用 `where.frame` 在实际参照下取姿，按[关键姿势验证](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#关键姿势验证)摆准两端及决定轨迹的过点。完整刚体轨迹选 `select={"channel":"transform"}`，目标 `frame` 写相对骨骼的固定平移与旋转，每个 `keys[].value` 都用 `translation_cm` 和 `rotation_xyzw` 表示同一控制架在目标参照下的姿势。共用一份 `timing`，过点省略 `at` 即自动排时。详见[刚性附件](motion-attachment.md#刚性附件先和骨链一起摆)。独立分量用 `position`、`orientation` 或 `scale`。在各通道 `active.<时段>.actions.<动作>` 填范围、目标 `keys`、速度 `timing` 和动势 `handoff`。一个主动时段内的动作首尾相接，随动空档拆开。

**按[起终点、过点与经过时间](../../ue-essential-knowledge/references/06-animation-controlrig/speed-time-model.md#起终点过点与经过时间)精简 `keys`。** `range` 定这次发力的起止，`keys` 按行进顺序给路径，`timing` 决定沿路径的进度。随动期间留给骨链和刚性求解。重新接管时按本次参照取实际起姿，避免直接跳到下一目标。

| 需要表达的内容 | 在同一个动作里怎么写 |
| --- | --- |
| 保持或直接移动 | 保持只写一个带 `value` 的键，从动作起点生效。移动先写起终两键，省略首末键的 `at`，默认取动作两端。位置用三分量，朝向用单位四元数。 |
| 必须走特定路线 | 在两端之间插入必要的过点，只写 `value`。插件按路径累计行程和速度曲线反求经过时刻。无需给过点均分帧号或另拆发力段。 |
| 必须在段内某一时刻经过 | 只给该事件键填 `at`，使用 Sequence 显示帧。其余过点保留 `value`，省略 `at`。显式时刻在动作内依次递增。事件已落在 `range` 边界就沿用边界。 |

例如位置动作 `range:[20,44]`，先写 `keys:[{value:[0,0,0]},{value:[20,0,0]}]`。若中途要抬高绕行，在两键之间插入 `{value:[8,0,5]}`。仅当必须在第 31 帧经过该位置时，才将它改成 `{at:31,value:[8,0,5]}`。此处 `at` 指定目标经过时间，能否实际到达还要读回骨轨。

**快慢用曲线调。** 常规平滑运动可沿用默认 `hermite`。需要明确升速、持速、制动时，在动作填 `timing:{profile:"beta",accel_frames:6,brake_frames:9}`。数值按实际行程和可用时长选，要有持速段就让升速与制动帧数之和小于动作时长。调整节奏前先清掉模板或旧稿中无事件依据的中间键 `at`。

**相接、保持、释放分开写。** 同一主动通道中连续两次发力各填自己的 `range`，交界两端表达同一姿势。公式求解在交接处只取后段起点，缺省或前段 `handoff:"carry"` 会将实际运动换到下一段参照，延续相容的动势。确实停稳时给前段 `handoff:"stop"`。若提前到位，给末键写较早的 `at`，或让最后一个动作提前结束。末值在原参照中自动保持到主动区间末尾，之后无接管才转随动。例如主动区间 `[0,60]` 内最后一个动作 `range:[20,45]` 的末值会保持至 60，不必另写 60 的重复键。

保存重开后，按通道分别核对动作数、源目标键总数和显式定时的中间键数。提前到位的末键单列，烘焙采样另计。用实际骨轨对照事件、绕行净空、交接前后的线速度与角速度、保持段的相对误差。移动参照下要扣除参照本身运动。若目标正确而骨链没到位，先查参照、可达性、限位和其他目标的影响。

**按控制目的选参照。** `target.frame` 是骨上的安装偏移，省略时用骨原点及骨轴。`target.reference` 独立指定路径参照，世界用 `{space: "sequence_world"}`，省略时用组件空间。同绑定根骨参照会随根骨运动。先按[作用点与参照](motion-authoring.md#先选作用点和运动参照)设计独立路线，仅规定关节自身转动时用父骨局部目标。移动道具先确定物体轨迹，再按物体或同刻已知的参照表达相对目标。目标不自动驱动物品。无相互同步要求的分量各自排时。

先选能表达意图的最少自由度。在骨的 `at` 上用 `asset.find(want="rules",source="draft",text=模式名)` 取 `into` 和 `entry`。只约束朝向用 `direction`，可自由绕轴。只管两点间距用 `distance`，只守轴向边界用 `axis_range` 的 `min/max`，不填界才追踪单轴值。镜头证据用 `camera_projection`，换成实测的 `reference.frame`、水平视场角和画宽高比。键写左上原点的 `[x,y,0]`，遮挡段单列 `occluded:true`。投影对齐只能证明该视角。草稿截图先看 `camera_source` 和实际构图。`viewport_fallback` 用的是当前视口，不能把它当作原片机位。 同机位复核且 `camera_projection_supported` 为真时，把该帧的 `camera_reference` 填到目标的 `reference`，将 `camera_hfov_deg`、`camera_aspect` 填到 `position`。换机位、变焦或裁切后重新标定。

**按时间把控制交给随动。** 各通道分别安排接近、转正、收拢、保持和松开。用实际关键姿势验证路径、主动幅度和入出速度。只给需要保持的轴加锁。未主动、未固定的通道沿链继承并保留可传递的速度，在 `bones.<骨>.<分量>.follow` 的实际时段按需覆盖刚性。使用 `base:{source:"sequence"}` 时，先核对[已有骨轨](motion-readback.md#保存后的全骨运动检查)，只在确实要保留的分量与范围设置 `keep_native`。按公式求姿时，承重、失衡、退让与滑动要体现在动作和物体轨迹里。

逐骨定义和输出见[逐骨制作](motion-hjson.md#逐骨制作)。
