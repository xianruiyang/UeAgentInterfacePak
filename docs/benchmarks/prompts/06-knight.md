[Benchmark](../README.md) · [Inputs](../INPUTS.md) · [中文结果](../README.zh-CN.md) · [中文素材](../INPUTS.zh-CN.md)

# 06 · Playable knight / 骑士移动与连击

[Run the task / 复测提示词](#prompt) · [Task and acceptance criteria / 题目与验收正文](#brief) · [Output / 成品](#output)

**Enhanced Input · Animation** — Build a playable Paladin with locomotion, sprint, jump, foot IK and buffered input. Use the supplied idle and slash clips. Demonstrate the normal three-hit sequence, two spinning strikes and recovery to movement through Enhanced Input.

Add the Paladin mesh, skeleton and 51 clips. See the [input manifest](../INPUTS.md) for the required idle and slash.

## What to check

- Verify possession and Enhanced Input mappings on the same character. Check idle, speed changes, jumping, landing and foot adaptation to the ground.
- Use the specified clips. Test buffered input, three normal attacks, two spinning attacks and movement after the last attack.
- Check pose transitions, displacement and recovery. A folder named RootMotion cannot establish how root motion was applied.

## 中文任务摘要

**增强输入 · 动画衔接**　基于指定 Paladin 资产做可操作的骑士。使用指定待机和斩击片段，通过增强输入展示移动、疾跑、跳跃、普通三连击、二连旋转斩、预输入和足部 IK，并能恢复移动。

基础工程另加 Paladin 的网格、骨架和 51 条动画。指定待机和普通斩击见[素材清单](../INPUTS.zh-CN.md)。

<a id="prompt"></a>

## Run the task / 复测提示词

The English summary describes what to build. Give the agent the full task below and the required inputs after [warm-up](../INPUTS.md). Keep the example output separate until review. The portable prompts replace local workspace paths. The standalone runs were **U255, U256** and **M08**.

按[素材与预热说明](../INPUTS.zh-CN.md)准备工程。以下为可复用的揭题提示词，另附下方的题目、设计和验收原文及输入素材。复测时不提供成品和测量结果。

> 请在独立的 UE 5.9 工程副本中制作并验收「骑士移动与连击」。按下方题目、设计和验收原文操作，保护素材和原工程。仅使用指定的公开操作入口。不读取答案、产品源码或其他副本，不再分工。只在副本内的 /Game/Work、必要关卡和临时目录工作。完成自验并报告证据与局限。结束时停止自己启动的 PIE，保留编辑器。

- **UAI**　使用公开 SDK，可在本地用 Python 批量操作。尽量减少含缓存总 Token，不能削减验收。该题独立测试的用量目标为 3,820,230，判定上限为 6,022,298。发现疑似插件缺陷时保留原输入和回执，不改工具。
- **UE 5.9 MCP**　仅经官方 MCP 与编辑器交互，允许官方 `execute_python` 和原生 UE API。不使用 UAI、第三方插件或新增 C++。保持同样内容目标和验收要求。遇到能力缺口时报告原操作及证据。

<details>
<summary>Continuous run U264 · Reveal message / 连续测试 U264 揭题指令</summary>

> 第 6 题，骑士移动与连击。按 plan/subplans/content-validation/requirements.md 282–342 行、同目录 user-design.md 122–147 行及对应参考完成制作与验收。沿用 U264 同一副本、公开 UAI 及之前的保护与报告规则，保留前面各题成果。

The original file references point to the sections reproduced below. To repeat the task elsewhere, supply that text directly. For MCP, substitute the official interface and keep the same brief.

原始行号对应下方正文。复做时直接提供正文即可。官方 MCP 组沿用相同内容和验收要求，替换操作入口。

</details>

<a id="brief"></a>

## Full brief / 题目与验收原文

The following text preserves the task requirements, acceptance criteria and design. Administrative headers and duplicate reference links are omitted.

以下按原文保留需求、验收标准与设计正文，省去内部登记字段，参考图已移至页首。

### Paladin 资产组成可由玩家控制的基础移动与多段攻击角色

- 用户指定资产来源: `Characters/PaladinRootMotion/Animations`, `Characters/PaladinRootMotion/Mesh`

未来实际内容验证应使用用户指定目录中的 Mesh 与动画资产，组成一个可在真实 PIE 中由玩家控制的角色，
并闭合基础移动、疾跑、跳跃和多段攻击 Montage。移动、疾跑、跳跃和攻击必须来自同一个可体验的角色
控制链，而不是分别存在但没有输入、状态切换或运行时消费的孤立动画资产；角色、动画和输入相关资产
须可继续编辑、正常编译、保存并继续使用。

角色须提供衔接流畅的二连旋转斩，以及正常三段攻击；三段攻击使用用户指定的
`sword_and_shield_slash_2_RM`，静止使用 `idle4`。项目文件对应名称分别为
`sword_and_shield_slash__2__RM`、`sword_and_shield_idle__4__RM`；实际使用对象须与用户指定动作对应。
攻击支持预输入，玩家可提前表达下一段意图，不要求精确卡时。修正起停、走跑与攻击进出时的速度/姿态
衔接，消除可见闪跳；完成足部IK，使脚部贴合地面且不妨碍跳跃和攻击动作。

这里登记的是用户指定的资产来源意图，不把文件夹措辞当作已经验证的 `/Game/...` package 路径，也不
从 `PaladinRootMotion` 名称推断每个动画都包含 Root Motion、必须启用 Root Motion，或必然与目标 Mesh
兼容。所用资产及动画须真实兼容，缺失或不兼容项须如实说明，不得静默替换成无关资产。

### 玩家控制、移动状态、跳跃和多段攻击形成一个运行时闭环

验收至少同时覆盖：

1. 角色实际使用指定 `Mesh` 来源中的资产，并实际消费指定 `Animations` 来源中与其兼容的动画；Mesh、
   Skeleton、Animation Blueprint/Montage 等关系正确，角色的胶囊、网格相对位置、比例、朝向和地面
   接触没有明显错位、悬空、陷地、姿态扭曲或材质丢失。
2. 玩家控制必须通过 UE `Enhanced Input` 的 Input Action 与 Input Mapping Context 正式接入；运行时
   Mapping Context 对正确的本地玩家生效，移动、疾跑、跳跃和攻击均由相应 Action 驱动，不能改用旧式
   Action/Axis Mapping、直接键盘事件或测试脚本调用角色函数来冒充玩家输入。输入可驱动同一角色完成
   停止与基础移动、普通移动与疾跑之间的平滑往返切换，并能停止后稳定回到指定idle4；控制参照系、
   角色朝向策略和移动驱动方式由后续方案明确。不得出现明显脚滑、速度和
   动画不匹配、状态抖动、姿态跳变、重复位移或瞬移。
3. 玩家可在合适地面状态触发跳跃，运行时能经过起跳、空中和落地并返回移动状态；实际资产只有部分
   跳跃阶段时，后续方案须显式说明如何组合或降级并接受验收，不能用“输入已绑定”代替跳跃行为成立。
4. 二连旋转斩两段之间流畅连接，不出现不合理停顿、待机插入或姿态/位移跳变；另提供使用指定
   sword_and_shield_slash_2_RM的正常三段攻击。三段须为可辨认且衔接自然的动作链，不能把该指定
   擅自缩为仅第三段使用，也不能以同一单段机械重播三次或按键重启Montage冒充。
   攻击中的提前按键可缓存，并在允许续段时消费一次；有效预输入范围应足够宽容，不要求卡某个瞬间。
   单次输入不自动打完整套；未续按、重复快速按键、缓存过期、中断及连段结束均有稳定结果，
   取消/结束后的旧缓存不得意外触发下一次攻击。具体缓存时长和段间混合按真实动作确定。
5. 普通移动、跳跃和攻击的位移及 Root Motion 配合一致，没有双重位移、
   攻击锁死、碰撞穿透、滑移或结束后无法恢复控制。文件夹名称本身不作为 Root Motion 正确性的证据。
   足部IK须在站立和移动的适用地面上处理双脚落点和必要的身体高度补偿，避免明显悬空、陷地或腿部拉伸；
   空中及攻击动作中的权重切换须自然，不得把脚锁在地面阻碍动作或引入新的闪跳。
6. 角色可被正确生成和占有，上述移动、跳跃、连击、预输入与足部 IK 在同一可体验角色中协同工作。
   资产正常编译、保存和使用，无影响这些行为的错误；操作不干扰用户其他资产或系统输入。

本 AC 只证明该 Paladin 单角色消费者及其实际穿过的输入、角色移动、动画状态和 Montage 能力，不外推为
全部角色、动画重定向、Root Motion 模式、AI、联网同步或战斗系统已经完成。

### Paladin 角色统一使用指定 Mesh 与 Animations 资产组成玩家控制内容

用户选择 `Characters/PaladinRootMotion/Animations` 与 `Characters/PaladinRootMotion/Mesh` 作为本实际内容
项的资产来源，并要求把基础移动、疾跑、跳跃、多段攻击 Montage 和玩家控制组成同一套可实际运行和
体验的角色内容。指定来源中的资产应被真实消费，不能由已经做好的无关角色、占位动画或只在验证脚本
中伪造的状态替代。

玩家控制架构明确使用 UE `Enhanced Input`：以 Input Action 表达移动、疾跑、跳跃和攻击意图，以 Input
Mapping Context 组织并向正确的本地玩家启用映射。具体 Action/Mapping Context 资产名称、键鼠或手柄
绑定、Trigger、Modifier 与优先级由后续方案决定，但旧式输入映射和角色蓝图中的直接按键事件不是本项
用户设计的等价替代。

静止指定idle4，正常三段攻击指定sword_and_shield_slash_2_RM；当前项目文件名分别为
`sword_and_shield_idle__4__RM`和`sword_and_shield_slash__2__RM`。保留并改善二连旋转斩衔接，
增加正常三段攻击及宽容的预输入，完成足部IK，修正速度衔接闪跳；控制继续使用Enhanced Input。
用户尚未指定三段动作的具体片段编排、Skeleton、Animation Blueprint图结构、状态机布局、
Notify、缓存时长、IK解算方式、Enhanced Input资产名称与具体键位、移动参照系或Root Motion应用范围；这些属于后续
基于真实资产形成的模型设计。尤其目录名中的 `RootMotion` 只标识用户指定的资产集合，
不能被反推为用户已经确认整套角色必须采用某一种位移架构。

<a id="output"></a>

## Actual result / 实际成品

**U264 · 00:33** · UE capture / 实录 · [MP4](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[![Knight movement and combat](../media/06-knight.gif)](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[Movement](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/06-knight-stride.mp4) · [Combo](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/06-knight-chain.mp4) · [Slope](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/06-knight-slope.mp4)

The clips show movement, the three-part attack and slope IK. The run also checked the spin, input buffering and recovery after a jump interrupted an attack. In the last slope sample the feet were at 52.91 and 38.22 cm, with −10.26 cm of pelvis offset. The mesh had empty material slots, so the component supplies the armor material.

片段展示移动、三段普通攻击和坡面 IK。另验证了旋转攻击、预输入、跳跃中断及恢复。坡面末次采样左右脚高度为 52.91 和 38.22 cm，骨盆补偿 −10.26 cm。原网格材质槽为空，钢甲材质由组件提供。

独立 / 连续两种口径下，UAI 的平均用量分别为 3,185,217.5 / 6,620,682 Token。相对官方 MCP 分别为 −37.98% / −31.71%。

[All results](../README.md#case-06) · [中文结果](../README.zh-CN.md#case-06) · [CSV](../runs.csv)
