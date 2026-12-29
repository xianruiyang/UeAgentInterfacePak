[Benchmark](../README.md) · [Inputs](../INPUTS.md) · [中文结果](../README.zh-CN.md) · [中文素材](../INPUTS.zh-CN.md)

# 01 · Automatic double door / 自动双开门

[Run the task / 复测提示词](#prompt) · [Task and acceptance criteria / 题目与验收正文](#brief) · [Output / 成品](#output)

**Blueprint · State transitions** — Put one reusable two-leaf door on the player’s route. Make each leaf turn on its outside hinge. Approach from each side, leave, then turn back before it fully opens. The leaves must reverse immediately from their current angles.

Start with the player, spawn and scene. Build the door and its behavior from scratch.

## What to check

- Inspect both outer hinges, the closed center seam, alignment to the frame and clearance for a player.
- Check both approaches, leaving the sensor, a quick enter and exit, and a direction reversal partway through the swing.
- Confirm the Blueprint compiles and the saved level contains a usable instance near the initial route.

## 中文任务摘要

**蓝图 · 运动中途反向**　在玩家路线放一座可复用的双开门，两扇分别绕外侧铰链旋转。从两面接近时按来向开门，离开后关门。快进快退时要从当前角度立即折返。

基础工程的玩家角色、可接近的出生点和场景。门体与交互逻辑从零创建。

<a id="prompt"></a>

## Run the task / 复测提示词

The English summary describes what to build. Give the agent the full task below and the required inputs after [warm-up](../INPUTS.md). Keep the example output separate until review. The portable prompts replace local workspace paths. The standalone runs were **U236, U237** and **M03**.

按[素材与预热说明](../INPUTS.zh-CN.md)准备工程。以下为可复用的揭题提示词，另附下方的题目、设计和验收原文及输入素材。复测时不提供成品和测量结果。

> 请在独立的 UE 5.9 工程副本中制作并验收「自动双开门」。按下方题目、设计和验收原文操作，保护素材和原工程。仅使用指定的公开操作入口。不读取答案、产品源码或其他副本，不再分工。只在副本内的 /Game/Work、必要关卡和临时目录工作。完成自验并报告证据与局限。结束时停止自己启动的 PIE，保留编辑器。

- **UAI**　使用公开 SDK，可在本地用 Python 批量操作。尽量减少含缓存总 Token，不能削减验收。该题独立测试的用量目标为 783,605，判定上限为 1,558,933。发现疑似插件缺陷时保留原输入和回执，不改工具。
- **UE 5.9 MCP**　仅经官方 MCP 与编辑器交互，允许官方 `execute_python` 和原生 UE API。不使用 UAI、第三方插件或新增 C++。保持同样内容目标和验收要求。遇到能力缺口时报告原操作及证据。

<details>
<summary>Continuous run U264 · Reveal message / 连续测试 U264 揭题指令</summary>

> 第 1 题，自动双开门。按 plan/subplans/content-validation/requirements.md 120–150 行、同目录 user-design.md 49–61 行及对应参考完成制作与验收。沿用 U264 同一副本、公开 UAI 及之前的保护与报告规则，保留前面各题成果。

The original file references point to the sections reproduced below. To repeat the task elsewhere, supply that text directly. For MCP, substitute the official interface and keep the same brief.

原始行号对应下方正文。复做时直接提供正文即可。官方 MCP 组沿用相同内容和验收要求，替换操作入口。

</details>

<a id="brief"></a>

## Full brief / 题目与验收原文

The following text preserves the task requirements, acceptance criteria and design. Administrative headers and duplicate reference links are omitted.

以下按原文保留需求、验收标准与设计正文，省去内部登记字段，参考图已移至页首。

### Foundation 场景包含可直接体验和复验的自动双开门 Blueprint Actor

当前 Foundation 实验场景应包含一个可复用、已编译、已持久化的自动双开门 Blueprint Actor，并把一个实例放在
玩家从现有开始位置能够合理接近和观察的位置。它不仅需要资产存在或节点图可编译，还要在实际运行中形成完整门行为：
玩家从任一侧接近时门平滑旋转开启，离开识别范围后自动关闭，快速进入后立即离开时门扇从当前中间角度直接转为关闭，
不等待完整打开。门框、双门扇、枢轴、间隙、碰撞与场景落点不得出现明显穿插、漂浮、错轴、非对称或阻挡通行等视觉问题。

该内容作为真实 UE 内容消费者，交付须同时满足门体质量、可复用资产、场景可体验性及完整交互行为；仅有资产存在或编译成功不等于门行为成立。

### 自动双开门的结构、交互、反向运动与视觉验收

验收至少同时覆盖：

1. 一个 Blueprint Actor 内拥有左右独立门扇及正确的外侧竖直铰链，关闭时两扇对齐并保留小而一致的中缝；门框与门扇
   尺寸、厚度、离地高度和碰撞合理，开启全程没有明显穿插、错轴、缩放变形或通行空间错误。
2. 玩家未进入范围时门保持关闭；玩家从门平面两侧分别接近时，系统依据 Actor 自身方向基选择对应开启方向，门扇绕
   铰链对称、连续且平滑旋转，识别范围足以在到达门前完成开启，又不会在开始位置或明显过远处误触发。
3. 玩家离开范围后门自动回到精确关闭姿态；若在开启尚未完成时离开，关闭目标在当前运动状态立即生效，下一段运动
   从当前角度连续反向，不等待先到达全开状态，也不发生角度跳变。
4. Blueprint 编译无错误，资产和关卡实例可保存并继续使用；关闭、两侧开启、离开关闭和中途反向的行为及外观均正确。用户 Editor、其他资产和既有 dirty 资源不受干扰。

本 AC 只证明该门这一真实消费者及其直接穿过的 Blueprint/World 能力，不把结果外推为全部 Blueprint、碰撞、Timeline、
插值、关卡交互或游戏运行能力已经完成。

### 自动门采用一个可复用 Blueprint Actor 内的双扇旋转交互

自动门设计为一个可复用 Blueprint Actor，包含左右两扇旋转开启的门，并作为 Foundation 场景中的基础能力测试内容
合理放置。玩家靠近后，门依据玩家从哪一侧接近选择对应打开方向，并以平滑运动开启；玩家离开识别范围后自动关闭，
识别范围应与门尺寸、玩家移动和开启用时相匹配。

门的运动是可立即改变目标的连续状态，而不是必须顺序播放完“开门”再进入“关门”。玩家进入后马上离开时，尚未全开
的门应从当前角度直接转为关闭，不等待完整打开；门的创建与运动全过程还必须以正确、无明显视觉问题的门体为前提。
本条只保存用户明确给出的产品设计，不指定 Box/Timeline/Tick、具体角度、插值算法、组件尺寸、坐标轴或 Blueprint 节点实现。

<a id="output"></a>

## Actual result / 实际成品

**U264 · 00:00** · UE capture / 实录 · [MP4](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[![Automatic double door](../media/01-door.gif)](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[Two-way passage](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/01-door-both.mp4)

The actor opens from either side and swings shut after the player leaves. The two leaves reached −90° and +90° and returned to 0°. In a separate reversal check the measured angle changed directly from −84.2° to −76.0°. The clip here shows the two-way traversal. The reversal recording missed 11 planned samples, so those angles come from state readback.

玩家从两侧通过后门都自动关闭，左右门扇分别开至 −90° 和 +90°，再回到 0°。展示的是双向通行。另一次快速折返的录制漏采 11 个时点，角度读回显示门扇从 −84.2° 直接转回 −76.0°。

独立 / 连续两种口径下，UAI 的平均用量分别为 977,090 / 683,102 Token。相对官方 MCP 分别为 −19.26% / −55.73%。

[All results](../README.md#case-01) · [中文结果](../README.zh-CN.md#case-01) · [CSV](../runs.csv)
