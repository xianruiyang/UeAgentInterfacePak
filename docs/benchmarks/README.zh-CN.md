[English](README.md) · **简体中文**

# UE 5.9 八题实测 · UAI 与官方 MCP

[首页](../../README.zh-CN.md) · [80 秒成品合集](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4) · [基础资源](INPUTS.zh-CN.md) · [文件清单](inputs.txt) · [48 条测量记录](runs.csv) · [统计与预热](results.json)

这八道题分别考察不同的编辑能力。双开门要能在开启途中反向，材质要靠自身节点持续旋转，行为树要根据玩家移动及时切换决策。每道题单独验收。点题名可查看提示词、素材、完整验收要求及实际成品。

本次每种模式取两轮 UAI 均值，与一轮官方 MCP 实测对比。独立单题合计**少用 32.24% Token**，连续八题**少用 35.64%**。UAI 两种模式的总耗时均较长，单题白盒多用 **0.97% Token**。

![按题拆分的 Token 用量，单位为百万](tokens.zh-CN.svg)

## 如何读这些数字

每行的工具调用与秒数按 **UAI / MCP** 排列。用量变化按 (UAI ÷ MCP − 1) × 100% 计算，合计用未舍入数据。一次模型工具调用可包含多次编辑器请求，小数来自两次测量的平均值。

### 每道题各用新代理和独立工程

每道题取连续两次通过的 UAI 结果，官方 MCP 取 M03 至 M10 各一次。白盒单题统一使用 M08 保存的骑士。

| 题目 | UAI Token | MCP Token | 变化 | 工具调用 | 耗时（秒） |
|---|---:|---:|---:|---:|---:|
| [01 自动双开门](prompts/01-door.md) | 977,090 | 1,210,116 | −19.26% | 20.5 / 29 | 345.1 / 254.2 |
| [02 动态太极材质](prompts/02-material.md) | 632,543.5 | 888,093 | −28.78% | 13 / 25 | 269.2 / 207.6 |
| [03 暗色技能树](prompts/03-ui.md) | 1,856,660 | 3,151,468 | −41.09% | 33 / 59 | 570.4 / 552.5 |
| [04 Niagara 雷电电球](prompts/04-niagara.md) | 1,751,954 | 2,464,646 | −28.92% | 28.5 / 52 | 469.6 / 516.9 |
| [05 PCG 样条栅栏](prompts/05-pcg.md) | 1,841,485 | 2,887,442 | −36.22% | 34 / 71 | 384.2 / 456.9 |
| [06 骑士移动与连击](prompts/06-knight.md) | 3,185,217.5 | 5,136,088 | −37.98% | 44.5 / 89 | 714.6 / 707.7 |
| [07 城堡阶梯白盒](prompts/07-whitebox.md) | 1,096,345 | 1,085,781 | +0.97% | 24 / 32 | 516.6 / 331.0 |
| [08 行为树远程敌人](prompts/08-enemy.md) | 2,450,303 | 3,530,496 | −30.60% | 40.5 / 71 | 654.5 / 503.2 |
| **八题合计** | 13,791,598 | 20,354,130 | −32.24% | 238 / 428 | 3924.1 / 3530.0 |

### 同一代理连续完成八题

每轮从 195 个内容文件起步，逐题揭题，同一代理保留工程、对话和前题成果。UAI 两轮 U263、U264 分别使用 25,686,045 和 24,110,823 Token，官方 MCP 的 M11 使用 38,687,204。

| 题目 | UAI Token | MCP Token | 变化 | 工具调用 | 耗时（秒） |
|---|---:|---:|---:|---:|---:|
| [01 自动双开门](prompts/01-door.md) | 683,102 | 1,543,128 | −55.73% | 17.5 / 35 | 234.2 / 256.6 |
| [02 动态太极材质](prompts/02-material.md) | 600,391.5 | 737,047 | −18.54% | 10 / 12 | 162.9 / 124.0 |
| [03 暗色技能树](prompts/03-ui.md) | 2,006,106.5 | 2,787,504 | −28.03% | 26 / 37 | 507.4 / 342.7 |
| [04 Niagara 雷电电球](prompts/04-niagara.md) | 2,194,999 | 4,859,376 | −54.83% | 20 / 46 | 403.0 / 465.1 |
| [05 PCG 样条栅栏](prompts/05-pcg.md) | 4,603,400.5 | 6,873,460 | −33.03% | 33 / 52 | 438.1 / 469.1 |
| [06 骑士移动与连击](prompts/06-knight.md) | 6,620,682 | 9,695,625 | −31.71% | 37 / 57 | 657.8 / 654.9 |
| [07 城堡阶梯白盒](prompts/07-whitebox.md) | 4,097,947.5 | 4,568,592 | −10.30% | 18.5 / 22 | 383.7 / 313.4 |
| [08 行为树远程敌人](prompts/08-enemy.md) | 4,091,805 | 7,622,472 | −46.32% | 22 / 33 | 425.9 / 426.9 |
| **八题合计** | 24,898,434 | 38,687,204 | −35.64% | 184 / 294 | 3212.9 / 3052.6 |

## 差异来自哪些 Token

| 模式 | 工具 | 缓存输入 | 非缓存输入 | 输出 | 合计 |
|---|---|---:|---:|---:|---:|
| 独立 | UAI | 13,284,844.5 | 423,731 | 83,022.5 | 13,791,598 |
| 独立 | MCP | 19,935,514 | 337,485 | 81,131 | 20,354,130 |
| 连续 | UAI | 24,574,799 | 252,597.5 | 71,037.5 | 24,898,434 |
| 连续 | MCP | 38,380,488 | 228,900 | 77,816 | 38,687,204 |

两种模式的主要差额都来自缓存输入，UAI 的**非缓存输入都更多**。重复上下文进入下一次请求仍计入总量。这里衡量的是处理的 Token 数，不能按同一百分比推断账单、插件速度或节省的人工时间。

## 测试方法与边界

1. **环境**　Windows，UE 5.9.0，GPT-6.3 Astra medium。每个新代理都不继承上游对话。UAI 使用公开 Python SDK 和 HJSON。官方组通过 UE 5.9 MCP 操作，允许使用官方 `execute_python`。两边均可编写本地辅助脚本。启动步骤和 3 张输入原图见[素材页](INPUTS.zh-CN.md)。
2. **起止点**　先做与题目无关的预热，之后才揭题。揭题后计入工具结果、自验、返工、失败尝试、报告和预热内容在后续上下文里的再次输入。预热本身另列于 JSON。耗时累加正式制作回合，不含环境准备、启动、预热、外部审核和题间等待。
3. **计量**　总 Token = 缓存输入 + 非缓存输入 + 输出。推理已包含在输出内。连续第 08 题中两次 UAI 会话各压缩上下文一次，压缩请求的 246,242 和 246,111 Token 已计入。M11 没有压缩。连续测试越往后，前题上下文影响越大，不能把它和独立测试合并或将差额全部归功于插件。
4. **取样**　UAI 使用发布前 Development 构建，独立测试中第 06 题为 160，第 08 题为 163，其他为 158。连续测试两轮都是 163。构建编号仅供定位。官方 MCP 复用 2026 年 12 月 28 日的独立和连续实测，未与 UAI 同步重跑。两边的操作路径、预热方式和选样次数不同。
5. **结果边界**　独立 UAI 组采用用量上限和连续两次通过的规则，开发迭代与未入选尝试不计入交付样本。上限见每题提示词。正式样本内的返工和试错全部保留。每个领域只选一题，不能由这组小样本推断长期均值或美术质量等同。

## 同一轮连续制作的八项成品

下面八项均来自 U264。点击标题查看题面，原尺寸录制和截图分别链接。[无声合集](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)用 PLAY 标注实录，用 STILL 标注截图轮播。GIF 为缩小预览，骑士和敌人选取了片段。

<a id="case-01"></a>

### [01 · 自动双开门](prompts/01-door.md)

**00:00 · UE 实录**　[双向通行](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/01-door-both.mp4)

[![自动双开门](media/01-door.gif)](prompts/01-door.md#output)

玩家从两侧通过后门都自动关闭，左右门扇分别开至 −90° 和 +90°，再回到 0°。展示的是双向通行。另一次快速折返的录制漏采 11 个时点，角度读回显示门扇从 −84.2° 直接转回 −76.0°。

<a id="case-02"></a>

### [02 · 动态太极材质](prompts/02-material.md)

**00:04 · UE 实录**　[正常循环](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/02-material-near.mp4) · [调整后反转](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/02-material-reverse.mp4)

[![动态太极材质](media/02-material.gif)](prompts/02-material.md#output)

材质内部生成图案，约 4 秒转回起始相位。第二段调大圆点并反转方向。另检查了缩小与斜视画面。

<a id="case-03"></a>

### [03 · 暗色技能树](prompts/03-ui.md)

**00:10 · 多状态截图**　[选择一](media/03-ui-state-0.png) · [选择二](media/03-ui-state-1.png) · [选择三](media/03-ui-state-2.png)

[![暗色技能树](media/03-ui.gif)](prompts/03-ui.md#output)

在五档视口尺寸下用指针切换，选中项、路径、详情和页签随之变化。三张图取自 1920 × 1080 下的不同选择。六个招式可选，其余节点展示路径或锁定状态。

<a id="case-04"></a>

### [04 · Niagara 雷电电球](prompts/04-niagara.md)

**00:18 · UE 实录**　[撞墙放电](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/04-niagara-second.mp4)

[![Niagara 雷电电球](media/04-niagara.gif)](prompts/04-niagara.md#output)

第二机位完整拍到蓄力、飞行、撞墙放电和火花落地。球体扫掠半径 18 cm，球心最后一次读数约为 X = 732 cm，放电使用墙上约 X = 750 cm 的命中点。另一机位漏采 18 个预定时点。

<a id="case-05"></a>

### [05 · PCG 样条栅栏](prompts/05-pcg.md)

**00:24 · 多状态截图**　[直线](media/05-pcg-long.png) · [折线](media/05-pcg-bend.png) · [短段](media/05-pcg-capshort.png) · [重开后](media/05-pcg-reloaded.png)

[![PCG 样条栅栏](media/05-pcg.gif)](prompts/05-pcg.md#output)

修改样条数据可生成直线、折线和曲线。修正后 125 cm 短段也有两端立柱。重算和重新打开后，摆放实例中的 6 根立柱和 6 段横栏网格保持一致。验证使用样条数据，没有直接拖动视口手柄。

<a id="case-06"></a>

### [06 · 骑士移动与连击](prompts/06-knight.md)

**00:33 · UE 实录**　[移动](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/06-knight-stride.mp4) · [连击](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/06-knight-chain.mp4) · [坡面](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/06-knight-slope.mp4)

[![骑士移动与连击](media/06-knight.gif)](prompts/06-knight.md#output)

片段展示移动、三段普通攻击和坡面 IK。另验证了旋转攻击、预输入、跳跃中断及恢复。坡面末次采样左右脚高度为 52.91 和 38.22 cm，骨盆补偿 −10.26 cm。原网格材质槽为空，钢甲材质由组件提供。

<a id="case-07"></a>

### [07 · 城堡阶梯白盒](prompts/07-whitebox.md)

**00:43 · 多状态截图**　[主机位](media/07-whitebox-main-view.png) · [俯视](media/07-whitebox-overview.png) · [下层庭院](media/07-whitebox-lower-court.png)

[![城堡阶梯白盒](media/07-whitebox.gif)](prompts/07-whitebox.md#output)

主视角、俯视和下层庭院可以看清主梯、碎石平台、两处短梯、厚墙和凹入的城门。场景复用第 06 题制作的骑士。整体比参考图亮，前景墙遮挡比例有差异。按题意只做编辑器观察和保存。

<a id="case-08"></a>

### [08 · 行为树远程敌人](prompts/08-enemy.md)

**00:51 · UE 实录**　[发现](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/08-enemy-discover.mp4) · [后撤](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/08-enemy-evade.mp4) · [返回](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/08-enemy-depart.mp4)

[![行为树远程敌人](media/08-enemy.gif)](prompts/08-enemy.md#output)

同一次 PIE 的三段录像展示巡逻、发现、开火、后撤和恢复巡逻。在 944.6 cm 捕获目标，约 546 cm 开火，5 发 5 中。脱离后清空目标并停火。未测得丢失目标的精确瞬间，未另测遮挡和伤害系统。
