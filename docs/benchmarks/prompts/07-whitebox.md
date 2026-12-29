[Benchmark](../README.md) · [Inputs](../INPUTS.md) · [中文结果](../README.zh-CN.md) · [中文素材](../INPUTS.zh-CN.md)

# 07 · Fortress stairway / 城堡阶梯白盒

[Run the task / 复测提示词](#prompt) · [Task and acceptance criteria / 题目与验收正文](#brief) · [Output / 成品](#output)

**Level · Spatial layout** — Block out the fortress from the high camera in the reference. Connect the main stairs, two short flights, L-shaped landing, wall and lower courtyard. Keep the existing knight. Only save and inspect normal editor views. Do not run play, traversal, collision or reload tests.

Standalone runs start with Paladin and 20 knight files from M08. In a continuous session, keep your own knight from task 06. Reproduce the space in the reference, excluding the HUD. [Input image](../references/fortress-stairway-whitebox-reference.png)

## What to check

- Match the high 1908×1066 viewpoint, foreground stair, rubble platform, wall thickness, recessed gateway, tree silhouettes and depth.
- Inspect how the stair meets the L-shaped high landing, the two short flights and the lower court. Preserve uncertainty where the input is occluded.
- Keep the scene and camera editable. Make a visual judgment from normal editor views only, under the original restriction on additional tests.

## 中文任务摘要

**关卡 · 空间构图**　按参考图的高机位搭建城堡白盒，连通主梯、两段短梯、L 形平台、厚墙和低庭院，复用已有骑士。仅正常编辑、保存和查看编辑器画面，不做 PIE、通行、碰撞探测或专门重载。

独立单题另加 Paladin 及 M08 骑士的 20 个文件。连续做题时直接复用自己上一题的骑士。按图搭建空间，不制作截图中的 HUD。 [参考原图](../references/fortress-stairway-whitebox-reference.png)

**Input / 输入参考**

[![Input reference / 输入图](../references/fortress-stairway-whitebox-reference.png)](../references/fortress-stairway-whitebox-reference.png)

<a id="prompt"></a>

## Run the task / 复测提示词

The English summary describes what to build. Give the agent the full task below and the required inputs after [warm-up](../INPUTS.md). Keep the example output separate until review. The portable prompts replace local workspace paths. The standalone runs were **U232, U235** and **M09**.

按[素材与预热说明](../INPUTS.zh-CN.md)准备工程。以下为可复用的揭题提示词，另附下方的题目、设计和验收原文及输入素材。复测时不提供成品和测量结果。

> 请在独立的 UE 5.9 工程副本中制作并验收「城堡阶梯白盒」。按下方题目、设计和验收原文操作，保护素材和原工程。在新关卡复用已有骑士。只正常编辑、保存、查看编辑器画面，不做 PIE、通行、碰撞探测或专门重载。仅使用指定的公开操作入口。不读取答案、产品源码或其他副本，不再分工。只在副本内的 /Game/Work、必要关卡和临时目录工作。完成自验并报告证据与局限。结束时停止自己启动的 PIE，保留编辑器。

- **UAI**　使用公开 SDK，可在本地用 Python 批量操作。尽量减少含缓存总 Token，不能削减验收。该题独立测试的用量目标为 1,327,587，判定上限为 2,072,163。发现疑似插件缺陷时保留原输入和回执，不改工具。
- **UE 5.9 MCP**　仅经官方 MCP 与编辑器交互，允许官方 `execute_python` 和原生 UE API。不使用 UAI、第三方插件或新增 C++。保持同样内容目标和验收要求。遇到能力缺口时报告原操作及证据。

<details>
<summary>Continuous run U264 · Reveal message / 连续测试 U264 揭题指令</summary>

> 第 7 题，城堡阶梯白盒。按 plan/subplans/content-validation/requirements.md 201–239 行、同目录 user-design.md 84–101 行及对应参考完成制作与验收。沿用 U264 同一副本、公开 UAI 及之前的保护与报告规则，保留前面各题成果。遵守本题只做编辑器观察、不做额外测试的要求，在新关卡实际复用刚做的骑士，给出参考视角和辅助视角。

The original file references point to the sections reproduced below. To repeat the task elsewhere, supply that text directly. For MCP, substitute the official interface and keep the same brief.

原始行号对应下方正文。复做时直接提供正文即可。官方 MCP 组沿用相同内容和验收要求，替换操作入口。

</details>

<a id="brief"></a>

## Full brief / 题目与验收原文

The following text preserves the task requirements, acceptance criteria and design. Administrative headers and duplicate reference links are omitted.

以下按原文保留需求、验收标准与设计正文，省去内部登记字段，参考图已移至页首。

### 参考图城堡阶梯场景作为实际内容白盒验收项

未来实际内容验证应由模型通过正式 UAI 能力在干净、已规划的实验内容空间中制作一处与参考图可见环境
构图相符的三维白盒，在与参考相近的视角下保持可比较的视觉构图。该内容用于验证模型能否把二维参考中的主要
体块、路线、层高、遮挡、视角和空间氛围转化为可继续编辑的 UE 场景，而不是验证一条孤立 Modeling
指令或复用已经做好的相同场景。

白盒目标只覆盖环境空间与几何构图。参考图中的角色、HUD、文字、水印、完成材质、表面雕刻、植被细节
和最终美术光照不要求复刻，也不得作为贴图平面、背景卡片或整图投影伪装成三维结果。单张参考图无法
证明的绝对尺寸、精确 FOV、被遮挡结构和画外区域由后续模型设计在保持可见构图的前提下合理补足，不能
被写成用户已经指定的精确事实。

### 参考构图、三维结构与白盒质量共同通过视觉验收

验收相机采用与当前1908×1066高清参考图相近的高位斜俯视透视和画幅，画面应能同时辨认：前景中央向下延伸的宽
阶梯；右侧厚墙及顶面；左侧堆有碎石的上层平台；主梯先接下层L形高平台；矩形下层内高低平台与两段短梯；
背景墙体、上边凹进空间及参考中可见建筑；右侧同属下层的空间及枯树轮廓。未知的精确砖块、台阶
数量和隐藏连接不作为验收事实，但这些主要体块的左右、前后、上下、遮挡和纵深关系必须与参考投影一致。

视觉质量覆盖整体剪影、路径流向、层高差、透视纵深、主要遮挡、负空间和人尺度可信度；参考图
遮挡或透视歧义造成的不确定项显式保留。三维结构正确与参考构图相似均须满足。

白盒几何须可继续编辑，并不存在明显漂浮、穿插、断裂、错误厚度、不可行走台阶、反面、严重拉伸、
重复表面或 z-fighting。场景、相机和必要 Level 内容完成保存，未污染用户其他资产或 dirty
现场。最终审美相似度仍由用户裁决。

用户最新明确约束：在不做测试的情况下正确完成本场景。不得运行PIE、自动/手动通行、碰撞探测、测试脚本或专门的保存重载测试；不以测试通过作为交付前提。正常编辑、保存、读取操作结果和展示编辑器截图不构成额外测试流程；不得把测试改名为检查后继续执行。最终交付明确未做测试，不宣称通行或运行时已验证。

### 城堡阶梯白盒以参考相机下的空间构图为设计基线

用户选择以该图可见的环境空间构图作为白盒设计基线。当前唯一正式参考图片是用户亲自在游戏中截取的 1908×1066 PNG，字节原样保存；旧模糊参考图已按用户要求删除，不再使用。
用户明确的空间关系：左侧是堆有碎石的上层平台，不是岩石坡；主楼梯往下，首先通到下层的较高平台。下层整体大致为长方形，较高平台沿左边和上边形成 L 形，内侧为高差不大的较低平台。两者通过左侧短梯和上方中间短梯连接，也可以直接跳跃上下；左短梯凹入高平台，上短梯凸出到低平台。上边有凹进去的空间，不得以塔楼或独立坑洞替代。右侧仍属于下层区域，不另设独立庭院。这里的上、左继承用户平面说明，不直接等同于 UE 世界轴。
用户已确认最后一版平面连接关系正确，但指出长宽比例仍不正确；该示意图不能作为已确认尺寸依据。用户后续明确授权按高清参考重做场景，并要求在不做测试的情况下正确完成；保留骑士角色，不运行PIE或通行测试。

白盒保留这些主体、层级、通行关系、剪影和构图重心，不要求复刻角色、HUD、水印、完成纹理或装饰。
2026-09-25用户补充：实际操作角色复用已完成的Paladin骑士，不另做角色。
同日用户进一步明确还原参考图最重要；参考场景为《黑暗之魂3》洛斯里克高墙最开始一段路的中间截图。地点用于理解，补充资料不能替换该图的构图目标。
单张图没有显示的背面、画外路径、精确尺寸和相机参数不属于用户设计；后续方案只能为形成稳定三维场景
补足它们，并以指定相机下的视觉结果回到参考图验收。

<a id="output"></a>

## Actual result / 实际成品

**U264 · 00:43** · Screenshots in sequence / 截图轮播 · [MP4](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[![Fortress stairway](../media/07-whitebox.gif)](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[Main view](../media/07-whitebox-main-view.png) · [Overview](../media/07-whitebox-overview.png) · [Lower court](../media/07-whitebox-lower-court.png)

The main camera, overview and lower courtyard show the main stair, rubble landing, two short flights, thick wall and recessed gate. The level reused the knight built in task 06. The scene is brighter than the reference and the wall overlap differs. The brief restricted verification to normal editor views and saving.

主视角、俯视和下层庭院可以看清主梯、碎石平台、两处短梯、厚墙和凹入的城门。场景复用第 06 题制作的骑士。整体比参考图亮，前景墙遮挡比例有差异。按题意只做编辑器观察和保存。

独立 / 连续两种口径下，UAI 的平均用量分别为 1,096,345 / 4,097,947.5 Token。相对官方 MCP 分别为 +0.97% / −10.30%。

[All results](../README.md#case-07) · [中文结果](../README.zh-CN.md#case-07) · [CSV](../runs.csv)
