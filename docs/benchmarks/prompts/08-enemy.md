[Benchmark](../README.md) · [Inputs](../INPUTS.md) · [中文结果](../README.zh-CN.md) · [中文素材](../INPUTS.zh-CN.md)

# 08 · Ranged enemy / 行为树远程敌人

[Run the task / 复测提示词](#prompt) · [Task and acceptance criteria / 题目与验收正文](#brief) · [Output / 成品](#output)

**AI · Behavior Tree** — Make a Behavior Tree patrol, acquire the player, close distance, attack from range, back away when crowded and resume patrol on target loss. Verify transitions during play and show that the tree owns those decisions.

Use the player and map in the base project. Create the enemy, tree, patrol and range test scene.

## What to check

- Observe patrol between distinct positions. Introduce the player, then test approach, fire and retreat across a stable range band.
- Verify target, cooldown, direction and actual attacks. After loss of perception, check target clearing, no further shots and return to patrol.
- Confirm decisions come from the running Behavior Tree. Exercise the transitions in one continuous play session without manually selecting states.

## 中文任务摘要

**AI · 行为树决策**　用行为树组织巡逻、发现玩家、追踪、进入射程后攻击、过近时后撤、丢失目标后重返巡逻。运行中核对状态转换和实际决策归属。

基础工程的玩家和地图。自行建立敌人、行为树、巡逻路线和能验证距离变化的场景。

<a id="prompt"></a>

## Run the task / 复测提示词

The English summary describes what to build. Give the agent the full task below and the required inputs after [warm-up](../INPUTS.md). Keep the example output separate until review. The portable prompts replace local workspace paths. The standalone runs were **U258, U259** and **M10**.

按[素材与预热说明](../INPUTS.zh-CN.md)准备工程。以下为可复用的揭题提示词，另附下方的题目、设计和验收原文及输入素材。复测时不提供成品和测量结果。

> 请在独立的 UE 5.9 工程副本中制作并验收「行为树远程敌人」。按下方题目、设计和验收原文操作，保护素材和原工程。仅使用指定的公开操作入口。不读取答案、产品源码或其他副本，不再分工。只在副本内的 /Game/Work、必要关卡和临时目录工作。完成自验并报告证据与局限。结束时停止自己启动的 PIE，保留编辑器。

- **UAI**　使用公开 SDK，可在本地用 Python 批量操作。尽量减少含缓存总 Token，不能削减验收。该题独立测试的用量目标为 2,524,712，判定上限为 2,777,183。发现疑似插件缺陷时保留原输入和回执，不改工具。
- **UE 5.9 MCP**　仅经官方 MCP 与编辑器交互，允许官方 `execute_python` 和原生 UE API。不使用 UAI、第三方插件或新增 C++。保持同样内容目标和验收要求。遇到能力缺口时报告原操作及证据。

<details>
<summary>Continuous run U264 · Reveal message / 连续测试 U264 揭题指令</summary>

> 第 8 题，行为树远程敌人。按 plan/subplans/content-validation/requirements.md 478–526 行、同目录 user-design.md 196–208 行及对应参考完成制作与验收。沿用 U264 同一副本、公开 UAI 及之前的保护与报告规则，保留前面各题成果。这是本轮最后一题，结束保留 Editor，交回现场。

The original file references point to the sections reproduced below. To repeat the task elsewhere, supply that text directly. For MCP, substitute the official interface and keep the same brief.

原始行号对应下方正文。复做时直接提供正文即可。官方 MCP 组沿用相同内容和验收要求，替换操作入口。

</details>

<a id="brief"></a>

## Full brief / 题目与验收原文

The following text preserves the task requirements, acceptance criteria and design. Administrative headers and duplicate reference links are omitted.

以下按原文保留需求、验收标准与设计正文，省去内部登记字段，参考图已移至页首。

### 行为树驱动远程敌人的巡逻、追踪、距离攻击与返回闭环

未来实际内容验证应制作一个可复用且由行为树实际驱动决策的远程敌人。没有有效玩家目标时，敌人持续
执行巡逻；发现玩家后进入追踪，根据与玩家的距离接近、保持或拉开，并在适合远程攻击的距离内攻击；
玩家丢失后停止追踪和攻击，返回巡逻职责并继续正常巡逻。不能把这些行为分别做成只能手工触发的演示，
也不能让行为树保持空闲而由一个单体 Tick/Event Graph 暗中承担全部状态决策。

用户尚未指定玩家感知方式、巡逻路径来源、远程攻击使用投射物或射线、距离数值、攻击节奏、丢失判据、
动画、美术和伤害系统。后续方案须从真实任务所需的最小组合中选择并明确这些合同；“保持一定距离”应
落实为稳定的距离区间与进退行为，而不是在一个精确阈值上频繁切换。未确认的战斗扩展不能反推为需求。

### 行为树状态、目标感知、距离控制与远程攻击可连续复验

验收至少同时覆盖：

1. Enemy、AIController/等价控制职责、Behavior Tree 及其运行时状态真实关联；行为树实际承担巡逻、
   目标追踪、距离调节和攻击的选择/切换职责。行为树运行、目标身份、当前分支与关键距离状态可观察，
   不能只用资产存在、节点数量或一个外部脚本直接控制移动来证明行为树已经工作。
2. 在玩家尚未满足感知条件时，敌人在至少两个可区分位置之间持续巡逻，移动路径可达、到点和换点稳定，
   不原地空转、卡在障碍、持续重选同一点或越出导航区域。巡逻点、样条或区域等具体来源由后续方案
   决定，测试只证明所选合同的真实行为。
3. 玩家进入已声明的感知条件后，敌人取得正确玩家目标并从巡逻切换到追踪；玩家仍可感知但超出攻击
   区间时，敌人通过导航接近。感知范围、视野/遮挡规则、目标记忆和确认延时须在方案中明确，不能用
   测试脚本直接填写目标来冒充发现玩家。
4. 攻击距离使用一个包含内外边界和必要滞回的稳定区间。距离大于外边界时敌人追近，位于区间内时保持
   可攻击位置，距离小于内边界时敌人后退、侧移或重新选位以拉开；不得只在一个阈值附近频繁切换造成
   前后抖动，也不得为了保持距离而停止面对或持续丢失有效目标。距离度量、空间参照和目标点选择由
   后续方案声明，并与实际进退行为一致。
5. 位于有效攻击条件时，敌人以有节制的频率朝当前玩家实施可辨认的远程攻击；投射物、射线或其他方式
   均须具有可观察的发射、命中/未命中结果和冷却，不以近身接触、无限高频调用或只播放攻击动画替代。
   是否引入完整生命值与伤害数值尚未由用户指定，但攻击的目标、方向、触发和结果事件必须可验证。
6. 玩家离开已声明的感知范围、满足遮挡/记忆超时或以方案规定的其他方式真正丢失后，敌人清除或失效化
   目标，停止攻击与追踪，导航回到巡逻职责并恢复持续巡逻。短暂边界波动不应导致追踪/巡逻高速振荡，
   丢失后也不能继续朝陈旧玩家位置永久攻击。
7. 巡逻、发现、追踪、距离调节、攻击、丢失目标和恢复巡逻形成连续可重复的行为闭环，各阶段自然切换，不依赖手工逐段触发。
8. 相关资产正常编译、保存和使用，运行期间无影响行为的导航、行为树、运行时或资产错误；不污染用户其他资产或 dirty 现场。

本 AC 只证明该单个远程敌人及其实际穿过的行为树、感知、导航、距离控制、攻击与 PIE 调试能力，不外推
为多目标选择、群体战术、EQS、复杂掩体、联网 AI、完整伤害系统或全部 Behavior Tree 节点已经完成。

### 远程敌人由行为树组织巡逻、追踪攻击和返回巡逻

用户选择行为树作为敌人高层决策结构。敌人在没有玩家目标时巡逻，发现玩家后切换到追踪和远程攻击，
攻击过程中主动维持与玩家的合适距离；目标丢失后退出战斗并返回巡逻。距离维持包含“过远则接近、合适
则攻击、过近则拉开”的连续行为语义，而不是永远停在首次攻击位置或只用一个精确距离值开关移动。

用户没有指定 Blackboard 键、Service/Task/Decorator 组织、玩家感知实现、巡逻点来源、导航细节、攻击
载体、具体距离、冷却、目标记忆、动画或伤害数值。这些属于后续模型设计；但最终状态选择必须由行为树
真实消费可观察状态来完成，不能把行为树降为外观入口，再由未声明的另一套逻辑持有相同决策真相。

<a id="output"></a>

## Actual result / 实际成品

**U264 · 00:51** · UE capture / 实录 · [MP4](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[![Ranged enemy](../media/08-enemy.gif)](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[Acquire](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/08-enemy-discover.mp4) · [Retreat](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/08-enemy-evade.mp4) · [Return](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/08-enemy-depart.mp4)

Three takes in one play session show patrol, acquisition, fire, retreat and return to patrol. The target was acquired at 944.6 cm and firing began near 546 cm. Five shots hit. The enemy cleared its target and stopped firing after separation. The precise loss instant, occlusion and damage handling were outside the measured evidence.

同一次 PIE 的三段录像展示巡逻、发现、开火、后撤和恢复巡逻。在 944.6 cm 捕获目标，约 546 cm 开火，5 发 5 中。脱离后清空目标并停火。未测得丢失目标的精确瞬间，未另测遮挡和伤害系统。

独立 / 连续两种口径下，UAI 的平均用量分别为 2,450,303 / 4,091,805 Token。相对官方 MCP 分别为 −30.60% / −46.32%。

[All results](../README.md#case-08) · [中文结果](../README.zh-CN.md#case-08) · [CSV](../runs.csv)
