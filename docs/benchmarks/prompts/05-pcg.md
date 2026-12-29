[Benchmark](../README.md) · [Inputs](../INPUTS.md) · [中文结果](../README.zh-CN.md) · [中文素材](../INPUTS.zh-CN.md)

# 05 · Spline fence / PCG 样条栅栏

[Run the task / 复测提示词](#prompt) · [Task and acceptance criteria / 题目与验收正文](#brief) · [Output / 成品](#output)

**PCG · Regeneration** — Drive a fence from an editable spline. Check straight, angular and curved paths, then move, insert and remove points and edit tangents. Regenerate twice and look for stale segments, duplicates and incorrect end posts.

No fence or path was supplied. Author the editable generator and example splines.

## What to check

- Generate tangent-aligned sections along straight segments, bends and smooth curves. Check spacing, upright posts, corners and endpoints.
- Move the actor and rotate it away from the origin. Edit control points, tangents and length, then regenerate without stale or duplicate pieces.
- Keep the spline as the input to the graph. Save and keep editing without hand-placing individual segments.

## 中文任务摘要

**PCG · 路径重建**　用可编辑样条驱动栅栏，检查直线、折线和曲线。移动、增删控制点并调整切线，重复生成后查看旧段残留、重复实例和端点排布。

没有指定成品栅栏或样条。自行制作可编辑生成器和示例路径。

<a id="prompt"></a>

## Run the task / 复测提示词

The English summary describes what to build. Give the agent the full task below and the required inputs after [warm-up](../INPUTS.md). Keep the example output separate until review. The portable prompts replace local workspace paths. The standalone runs were **U248, U249** and **M07**.

按[素材与预热说明](../INPUTS.zh-CN.md)准备工程。以下为可复用的揭题提示词，另附下方的题目、设计和验收原文及输入素材。复测时不提供成品和测量结果。

> 请在独立的 UE 5.9 工程副本中制作并验收「PCG 样条栅栏」。按下方题目、设计和验收原文操作，保护素材和原工程。仅使用指定的公开操作入口。不读取答案、产品源码或其他副本，不再分工。只在副本内的 /Game/Work、必要关卡和临时目录工作。完成自验并报告证据与局限。结束时停止自己启动的 PIE，保留编辑器。

- **UAI**　使用公开 SDK，可在本地用 Python 批量操作。尽量减少含缓存总 Token，不能削减验收。该题独立测试的用量目标为 1,858,462，判定上限为 2,950,041。发现疑似插件缺陷时保留原输入和回执，不改工具。
- **UE 5.9 MCP**　仅经官方 MCP 与编辑器交互，允许官方 `execute_python` 和原生 UE API。不使用 UAI、第三方插件或新增 C++。保持同样内容目标和验收要求。遇到能力缺口时报告原操作及证据。

<details>
<summary>Continuous run U264 · Reveal message / 连续测试 U264 揭题指令</summary>

> 第 5 题，PCG 样条栅栏。按 plan/subplans/content-validation/requirements.md 435–477 行、同目录 user-design.md 181–195 行及对应参考完成制作与验收。沿用 U264 同一副本、公开 UAI 及之前的保护与报告规则，保留前面各题成果。

The original file references point to the sections reproduced below. To repeat the task elsewhere, supply that text directly. For MCP, substitute the official interface and keep the same brief.

原始行号对应下方正文。复做时直接提供正文即可。官方 MCP 组沿用相同内容和验收要求，替换操作入口。

</details>

<a id="brief"></a>

## Full brief / 题目与验收原文

The following text preserves the task requirements, acceptance criteria and design. Administrative headers and duplicate reference links are omitted.

以下按原文保留需求、验收标准与设计正文，省去内部登记字段，参考图已移至页首。

### PCG 栅栏生成器可由用户编辑样条曲线直接生成栅栏

未来实际内容验证应制作一套可复用的 PCG 栅栏生成器。用户在编辑器中创建或编辑一条样条曲线，即可
沿样条生成连续、方向正确且可继续调整的栅栏；改变样条长度、控制点或曲率后，输出自动更新，不要求
用户逐段摆放、旋转或清理旧栅栏，也不能先手工完成栅栏再让样条仅作为无效装饰。

本项确认的是“PCG 生成器 + 样条作为形状输入 + 编辑器内可直接使用”的产品结果，不预先指定必须由
哪个 Actor、Component、PCG Data 输入或节点组合实现。用户也尚未指定栅栏 Mesh、美术风格、地形贴合、
封闭样条、门洞、随机破损、碰撞阻挡或运行时生成；这些不能反推为当前验收要求，但后续架构不得妨碍
在真实需求出现时扩展。

### 样条编辑、栅栏排布与确定性重建形成可用闭环

验收至少同时覆盖：

1. 最终内容具有一个明确、可编辑的样条输入和一个消费该输入的 PCG 生成职责。用户只需在编辑器中
   操作样条控制点，即可取得栅栏输出；PCG Graph、承载对象、Spline 和生成结果真实关联，
   不依赖隐藏脚本、手工复制的同类结果或只在一次测试中存在的临时状态。
2. 支持直线、多段折线路径和平滑曲线路径。栅栏段沿样条路径连续排布，朝向跟随局部切线，竖直
   方向和横截面保持稳定；端点、折点和曲率变化处不存在明显反转、扭转、漂浮、穿插、过大间隙、严重
   重叠或整体偏离样条。样条弧长、栅栏单元有效长度和端点处理关系由后续方案明确。
3. 样条是权威形状来源：移动控制点、调整切线、延长/缩短路径以及增加或删除控制点后，PCG 输出在一次
   正常重生成中与新曲线一致。旧输出被替换或回收，不累积重复实例、孤立残片、过期端柱或仍占用引用
   的隐藏对象；对相同输入重复生成得到等价结果。
4. 样条、承载对象与生成结果的空间关系正确；承载对象平移、旋转后，栅栏仍正确跟随样条，不限于世界原点和默认朝向。
5. 代表性栅栏具有一致比例、合理段间距和清晰端点，在编辑器视口中可直接查看和继续编辑；生成结果
   不因视口刷新、PCG 重算、保存重载或重新打开 Level 而随机漂移。用户未要求的地形贴合、封闭回路、
   门洞、破损变化、运行时生成与 Gameplay 碰撞不作为本轮通过条件。
6. PCG Graph 与相关资产无影响使用的编译或生成错误，结果可保存并继续编辑、复用；不污染用户其他资产或 dirty 现场。

本 AC 只证明该样条栅栏生成器及其实际穿过的 PCG 资产创建、Graph authoring、样条读取、实例生成和
Editor 重算能力，不外推为全部 PCG 节点、数据类型、Partition、Runtime Generation 或官方插件面完成。

### PCG 栅栏以用户编辑的样条曲线作为直接形状输入

用户选择样条曲线作为栅栏生成器的直接交互面：用户通过放置和拖动样条控制点定义栅栏路径，PCG 根据
当前曲线生成并更新栅栏。样条而不是既有栅栏实例持有路径真相，PCG 输出是可重建结果；修改路径后不
需要用户逐段修正栅栏，也不应保留与新路径无关的旧生成物。

用户没有指定承载样条的具体 Actor/Component、PCG Graph 节点、采样算法、栅栏 Mesh、柱与横栏的资产
分解、端点策略或参数集合，也未要求地形贴合、封闭环、门洞、随机变化、碰撞和运行时生成。这些属于
后续模型设计或扩展范围；无论采用何种实现，编辑器中“拉样条—看到正确栅栏—继续调整”的体验必须
保持为唯一直接使用路径。

<a id="output"></a>

## Actual result / 实际成品

**U264 · 00:24** · Screenshots in sequence / 截图轮播 · [MP4](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[![Spline fence](../media/05-pcg.gif)](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[Straight](../media/05-pcg-long.png) · [Bent](../media/05-pcg-bend.png) · [Short](../media/05-pcg-capshort.png) · [Reopened](../media/05-pcg-reloaded.png)

Editing spline data produced straight, bent and curved runs. The 125 cm segment retained both end posts after correction. Rebuilding and reopening the placed example preserved the six posts and six rail meshes. The spline was edited through data, without dragging viewport handles.

修改样条数据可生成直线、折线和曲线。修正后 125 cm 短段也有两端立柱。重算和重新打开后，摆放实例中的 6 根立柱和 6 段横栏网格保持一致。验证使用样条数据，没有直接拖动视口手柄。

独立 / 连续两种口径下，UAI 的平均用量分别为 1,841,485 / 4,603,400.5 Token。相对官方 MCP 分别为 −36.22% / −33.03%。

[All results](../README.md#case-05) · [中文结果](../README.zh-CN.md#case-05) · [CSV](../runs.csv)
