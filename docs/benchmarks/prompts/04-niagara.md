[Benchmark](../README.md) · [Inputs](../INPUTS.md) · [中文结果](../README.zh-CN.md) · [中文素材](../INPUTS.zh-CN.md)

# 04 · Lightning orb / Niagara 雷电电球

[Run the task / 复测提示词](#prompt) · [Task and acceptance criteria / 题目与验收正文](#brief) · [Output / 成品](#output)

**Niagara · Event timing** — Charge a magic circle and launch an electric orb. Trigger the burst at the actual collision, with lightning and fragments that move under physical forces. Verify that contact triggers the burst and a timer alone cannot fire it.

No finished effect, projectile or texture was specified. Build the cast, flight and impact setup.

## What to check

- Check the charging center, origin of the launch, visible energy in flight, first contact, impact peak and decay in that order.
- Watch the flash, lightning and fragments start at the actual collision. Check that particles spread and physically respond after impact.
- Keep the effect editable and triggerable as one sequence. Verify parameters, compile status and Niagara stack issues.

## 中文任务摘要

**Niagara · 事件时序**　法阵先蓄力，再发射带电光的球。让碰撞在实际命中位置触发爆炸、电弧和受力运动的碎粒。确认爆炸跟随实际接触，不能只按固定时间播放。

没有指定成品特效、弹体或贴图。自行搭建引导、发射和碰撞场景。

<a id="prompt"></a>

## Run the task / 复测提示词

The English summary describes what to build. Give the agent the full task below and the required inputs after [warm-up](../INPUTS.md). Keep the example output separate until review. The portable prompts replace local workspace paths. The standalone runs were **U246, U247** and **M06**.

按[素材与预热说明](../INPUTS.zh-CN.md)准备工程。以下为可复用的揭题提示词，另附下方的题目、设计和验收原文及输入素材。复测时不提供成品和测量结果。

> 请在独立的 UE 5.9 工程副本中制作并验收「Niagara 雷电电球」。按下方题目、设计和验收原文操作，保护素材和原工程。仅使用指定的公开操作入口。不读取答案、产品源码或其他副本，不再分工。只在副本内的 /Game/Work、必要关卡和临时目录工作。完成自验并报告证据与局限。结束时停止自己启动的 PIE，保留编辑器。

- **UAI**　使用公开 SDK，可在本地用 Python 批量操作。尽量减少含缓存总 Token，不能削减验收。该题独立测试的用量目标为 2,929,188，判定上限为 4,022,284。发现疑似插件缺陷时保留原输入和回执，不改工具。
- **UE 5.9 MCP**　仅经官方 MCP 与编辑器交互，允许官方 `execute_python` 和原生 UE API。不使用 UAI、第三方插件或新增 C++。保持同样内容目标和验收要求。遇到能力缺口时报告原操作及证据。

<details>
<summary>Continuous run U264 · Reveal message / 连续测试 U264 揭题指令</summary>

> 第 4 题，Niagara 雷电电球。按 plan/subplans/content-validation/requirements.md 343–389 行、同目录 user-design.md 148–164 行及对应参考完成制作与验收。沿用 U264 同一副本、公开 UAI 及之前的保护与报告规则，保留前面各题成果。

The original file references point to the sections reproduced below. To repeat the task elsewhere, supply that text directly. For MCP, substitute the official interface and keep the same brief.

原始行号对应下方正文。复做时直接提供正文即可。官方 MCP 组沿用相同内容和验收要求，替换操作入口。

</details>

<a id="brief"></a>

## Full brief / 题目与验收原文

The following text preserves the task requirements, acceptance criteria and design. Administrative headers and duplicate reference links are omitted.

以下按原文保留需求、验收标准与设计正文，省去内部登记字段，参考图已移至页首。

### 法阵引导、雷电电球发射与碰撞爆炸组成完整 Niagara 特效

未来实际内容验证应制作一套可复用的 Niagara 特效内容，形成“法阵引导蓄势—发射雷电电球—电球连续
飞行—与目标或场景碰撞—在接触位置爆炸”的完整时序。爆炸阶段同时包含具有可观察物理运动反馈的
爆炸粒子和雷电表现；不能用彼此无时序、空间或触发关系的几个独立预览效果拼成完成声明，也不能让
爆炸仅按固定延时在预定位置播放来冒充真实碰撞结果。

用户说的“一个 Niagara”定义一个完整、可复用的最终特效内容，不在需求层强制所有阶段必须塞入单个
Niagara System、单个 Emitter 或完全不使用承载触发/碰撞职责的其他 UE 内容。System/Emitter 分层、
Renderer、事件、碰撞 owner、参数接口和触发载体由后续模型设计在真实能力与维护成本下裁决，但最终
消费者必须能够作为一个整体被触发、编辑、保存和复验。

“有物理效果的爆炸粒子”当前最低可验证解释是爆炸粒子自身表现出与爆发方向、惯性、重力和场景碰撞
一致的运动，并产生可观察的反弹、滑落或停留等响应，而不是只在屏幕空间匀速散开。是否还要求爆炸向
场景中的 Physics Body 施加径向冲量、造成角色受力或伤害，用户尚未指定，不属于本轮已确认目标。

### 引导、飞行、碰撞与物理爆炸可连续观察和独立验证

验收至少同时覆盖：

1. 单次触发后先出现具有明确中心、边界、层次和能量变化的法阵引导阶段；引导完成才从一致的发射原点
   产生电球。法阵所在平面、发射点和方向使用同一套已声明空间参照，不发生明显漂浮、穿插、错轴或
   特效与承载对象脱离。用户未指定法阵必须位于地面、角色前方或其他位置，具体布置由后续方案确定。
2. 雷电电球具有可辨认的主体、能量层次和持续雷电特征，并沿连续轨迹从发射点运动至接触点；速度、
   尺度和生命周期足以观察但不拖沓。轨迹、朝向与电球运动方向一致，不出现断裂、异常长连线、明显
   billboard 错向、跳帧瞬移或发射后停在原点。
3. 电球与指定碰撞表面或目标发生真实接触后，爆炸在实际接触位置触发；碰撞前不提前爆炸，接触后不
   继续穿透飞行或在错误坐标生成；发射、运动、接触与爆炸之间的空间关系正确。
4. 爆炸至少包含清晰的爆发主体、向外运动的粒子层和雷电放电层。爆炸粒子从碰撞点附近取得合理初始
   速度，在后续帧中表现可观察的惯性、重力及场景碰撞响应；不得用只改透明度、缩放或屏幕空间位置的
   粒子冒充物理运动。雷电层与爆炸中心及持续时间有因果联系，而不是无关的常驻背景闪烁。
5. 引导、发射、飞行、首次接触、爆炸峰值和物理粒子衰减顺序正确，阶段衔接连续，局部细节和整体轨迹均清楚可辨。
6. 最终内容编译无适用错误和 Stack issue，参数修改真实生效，资产可保存、继续编辑和复用；不污染用户其他资产或 dirty 现场。

本 AC 只证明这一法阵雷电电球消费者以及它实际穿过的 Niagara、碰撞、时序采集和视觉能力；不外推为
全部 Niagara 模块、Renderer、碰撞后端、GPU/CPU Simulation、游戏伤害或物理交互均已完成。

### 雷电电球特效按法阵引导、发射、碰撞和爆炸的因果时序组织

用户设计的主体不是一组并列粒子，而是一条有前后因果的特效流程：法阵先承担引导和蓄势，随后发射
带有雷电表现的电球；电球飞行至碰撞，碰撞事件再产生爆炸；爆炸同时释放具有物理运动表现的粒子和
雷电效果。各阶段应共享正确的发射点、轨迹、接触点和爆炸中心，使观众能够从画面直接理解能量由法阵
聚集、随电球传递并在碰撞处释放。

用户没有指定法阵的精确位置与朝向、电球速度和轨迹、碰撞对象、视觉风格、配色、持续时间、粒子数量，
也没有指定 Niagara System/Emitter 数量、Renderer、Simulation Target、事件机制或外部承载 Blueprint。
这些属于后续模型设计；“一个 Niagara”只要求最终作为一套完整可复用特效被使用，不能反推成单一资产
或单一 Emitter 的实现限制。“物理效果”当前只确认爆炸粒子自身具有可观察的物理运动，是否对其他游戏
对象施加冲量、受力或伤害仍待用户另行确认。

<a id="output"></a>

## Actual result / 实际成品

**U264 · 00:18** · UE capture / 实录 · [MP4](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[![Lightning orb](../media/04-niagara.gif)](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[Impact view](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/04-niagara-second.mp4)

The second camera captured the charge, flight, wall impact and falling sparks without missed samples. With an 18 cm sweep radius the last sampled center was near X = 732 cm and the discharge was at the wall near X = 750 cm. The impact uses the hit location. The other camera missed 18 planned samples.

第二机位完整拍到蓄力、飞行、撞墙放电和火花落地。球体扫掠半径 18 cm，球心最后一次读数约为 X = 732 cm，放电使用墙上约 X = 750 cm 的命中点。另一机位漏采 18 个预定时点。

独立 / 连续两种口径下，UAI 的平均用量分别为 1,751,954 / 2,194,999 Token。相对官方 MCP 分别为 −28.92% / −54.83%。

[All results](../README.md#case-04) · [中文结果](../README.zh-CN.md#case-04) · [CSV](../runs.csv)
