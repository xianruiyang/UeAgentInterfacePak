[Benchmark](../README.md) · [Inputs](../INPUTS.md) · [中文结果](../README.zh-CN.md) · [中文素材](../INPUTS.zh-CN.md)

# 02 · Animated Taiji / 动态太极材质

[Run the task / 复测提示词](#prompt) · [Task and acceptance criteria / 题目与验收正文](#brief) · [Output / 成品](#output)

**Material · Procedural motion** — Recreate the two lobes and their contrasting dots from the reference with material math. Rotate the complete pattern about a fixed center inside the material. Check a full turn, reduced size, oblique view and a live parameter change. No sampled image, stored frames or rotating mesh.

The checkerboard represents transparency in an image viewer. The image is a visual reference only. [Input image](../references/dynamic-taiji-material-reference.png)

## What to check

- Check the circular silhouette, continuous S-shaped boundary and two dots of opposite polarity against the input.
- Follow both dots past the loop boundary. Look for drift, discontinuities, shimmering and color bleed on the reduced and tilted views.
- Inspect the material graph for all image sources, recompile, save and verify a real parameter change.

## 中文任务摘要

**材质 · 程序化运动**　只用材质计算生成黑白阴阳鱼和反色圆点，绕稳定中心连续旋转。查看完整一周、缩小和斜视效果并修改参数。禁止采样图案贴图、预烘帧和转动网格。

图中棋盘格表示查看器的透明背景。只把图片用作构图参考，不能将它采样进材质。 [参考原图](../references/dynamic-taiji-material-reference.png)

**Input / 输入参考**

[![Input reference / 输入图](../references/dynamic-taiji-material-reference.png)](../references/dynamic-taiji-material-reference.png)

<a id="prompt"></a>

## Run the task / 复测提示词

The English summary describes what to build. Give the agent the full task below and the required inputs after [warm-up](../INPUTS.md). Keep the example output separate until review. The portable prompts replace local workspace paths. The standalone runs were **U242, U243** and **M04**.

按[素材与预热说明](../INPUTS.zh-CN.md)准备工程。以下为可复用的揭题提示词，另附下方的题目、设计和验收原文及输入素材。复测时不提供成品和测量结果。

> 请在独立的 UE 5.9 工程副本中制作并验收「动态太极材质」。按下方题目、设计和验收原文操作，保护素材和原工程。仅使用指定的公开操作入口。不读取答案、产品源码或其他副本，不再分工。只在副本内的 /Game/Work、必要关卡和临时目录工作。完成自验并报告证据与局限。结束时停止自己启动的 PIE，保留编辑器。

- **UAI**　使用公开 SDK，可在本地用 Python 批量操作。尽量减少含缓存总 Token，不能削减验收。该题独立测试的用量目标为 1,381,351，判定上限为 1,810,004。发现疑似插件缺陷时保留原输入和回执，不改工具。
- **UE 5.9 MCP**　仅经官方 MCP 与编辑器交互，允许官方 `execute_python` 和原生 UE API。不使用 UAI、第三方插件或新增 C++。保持同样内容目标和验收要求。遇到能力缺口时报告原操作及证据。

<details>
<summary>Continuous run U264 · Reveal message / 连续测试 U264 揭题指令</summary>

> 第 2 题，动态太极材质。按 plan/subplans/content-validation/requirements.md 390–434 行、同目录 user-design.md 165–180 行及对应参考完成制作与验收。沿用 U264 同一副本、公开 UAI 及之前的保护与报告规则，保留前面各题成果。

The original file references point to the sections reproduced below. To repeat the task elsewhere, supply that text directly. For MCP, substitute the official interface and keep the same brief.

原始行号对应下方正文。复做时直接提供正文即可。官方 MCP 组沿用相同内容和验收要求，替换操作入口。

</details>

<a id="brief"></a>

## Full brief / 题目与验收原文

The following text preserves the task requirements, acceptance criteria and design. Administrative headers and duplicate reference links are omitted.

以下按原文保留需求、验收标准与设计正文，省去内部登记字段，参考图已移至页首。

### 参考图太极图案由无贴图纯材质程序生成并持续旋转

未来实际内容验证应制作一个完全由 UE 材质表达式和参数程序生成的动态太极材质。图案应呈现参考图中
可辨认的圆形太极轮廓、黑白相抱的双鱼/S 形分界和位于相反色域内的两个反色圆点，并由材质自身连续
驱动整个图案围绕稳定中心旋转。不得使用 Texture Sample、贴图资产、Media/Flipbook、预烘焙帧序列、
Render Target 中预存图案或旋转承载 Actor/网格来替代程序化图案与材质动画。

参考图提供形态和黑白关系，不提供精确解析公式、旋转速度、方向、材质尺寸、承载表面或最终 Blend
Mode。图中棋盘格视为图片查看器对透明区域的表示，不是待生成纹理；圆外区域是否透明/Masked、显示
承载表面或使用可配置背景，由后续方案结合实际使用载体确定，但不得破坏清晰圆形轮廓和太极辨识度。
参考图低分辨率造成的毛边不作为目标缺陷；其略带墨迹感的外缘可以程序化表达，但不能以高频噪声牺牲
旋转时的稳定性和抗锯齿质量。

### 程序化形态、材质内旋转和多尺度视觉质量共同通过验收

验收至少同时覆盖：

1. 图案只由材质表达式和必要参数程序化生成，不含外部图案贴图、预烘焙动画或隐藏的第二图案来源；
   从零制作，不复制一个已经做好的同类材质。
2. 静态代表帧具有居中且近似圆形的外轮廓、清楚连续的 S 形黑白分界、面积关系合理的两块相抱区域，
   以及位置、尺度和颜色关系正确的两个反色圆点。整体第一眼可识别为参考图所示太极，而不是简单黑白
   半圆、旋涡、两张圆形遮罩或只有符号轮廓但内部关系错误的近似物。
3. 旋转由材质自身驱动，不依赖承载对象运动。图案围绕稳定中心旋转，
   所有组成部分同步，不发生圆心漂移、黑白层分离、圆点绕错
   中心、缩放呼吸、剪切、方向突变或循环接缝。速度足以观察且连续，具体速度与方向可参数化。
4. 旋转角度随时间单调连续变化，完整周期后回到等价图案；不通过对象旋转或人工逐帧改值伪造材质动画。
5. 近景、缩小显示和斜视角下，黑白边界、外圆和小圆点保持清晰；
   动态播放时没有明显锯齿爬动、摩尔纹、闪烁、断边、颜色渗漏或因分辨率变化而消失；
   若采用墨迹感外缘，其扰动随图案稳定旋转且不会产生高频时域噪声。
6. Material 正常编译、保存和使用，参数修改真实生效，资产可继续编辑与复用；不污染用户其他资产或 dirty 现场。

本 AC 只证明该程序化动态太极材质及其实际穿过的材质节点搜索、HJSON authoring、编译、时间动画和
视觉采集能力，不外推为全部 Material Domain、Blend Mode、Substrate 或任意程序化图案已经完成。

### 太极形态和旋转均由无贴图材质内部程序化生成

用户选择参考图中的圆形太极视觉作为形态基线：黑白区域以连续 S 形边界相抱，每个区域包含一个反色
圆点，整体围绕图案中心持续旋转。图案和动画都由材质内部程序生成，不读取外部图案贴图或预烘焙动画，
也不依靠旋转 Actor、组件或承载网格造成“材质在旋转”的表象。

用户没有指定生成太极的具体数学构造、材质节点、参数名称、旋转方向/速度、承载几何、Blend Mode 或
透明策略；这些属于后续模型设计。参考图的棋盘格不属于太极图案，低分辨率毛边也不是要求复刻的缺陷；
可见的墨迹感外缘只作为视觉方向，必须通过程序化方法实现，并服从动态稳定性和抗锯齿质量。

<a id="output"></a>

## Actual result / 实际成品

**U264 · 00:04** · UE capture / 实录 · [MP4](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[![Animated Taiji](../media/02-material.gif)](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.29/UAI-UE5.9-Eight-Tasks.mp4)

[Normal loop](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/02-material-near.mp4) · [Reversed](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.29/docs/benchmarks/media/02-material-reverse.mp4)

The pattern is generated inside the material. At about four seconds it returns to its original phase. A second capture shows larger dots and the opposite direction of rotation. Smaller and oblique views were also inspected.

材质内部生成图案，约 4 秒转回起始相位。第二段调大圆点并反转方向。另检查了缩小与斜视画面。

独立 / 连续两种口径下，UAI 的平均用量分别为 632,543.5 / 600,391.5 Token。相对官方 MCP 分别为 −28.78% / −18.54%。

[All results](../README.md#case-02) · [中文结果](../README.zh-CN.md#case-02) · [CSV](../runs.csv)
