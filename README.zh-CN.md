[English](README.md) · **简体中文**

# ![UAI · 用 HJSON 编辑 Unreal Engine 资产](docs/images/uai.zh-CN.svg)

<p align="center">
  <a href="https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.31/UAI-UE5.9.0-Win64-Source.zip"><strong>下载 UE 5.9 源码</strong></a>　<a href="docs/INSTALL.zh-CN.md">安装</a>　<a href="#playtesting">PIE 试玩</a>　<a href="#animation">骨骼动画</a>　<a href="#by-task">八题实测</a>　<a href="docs/releases/2026-12-31.zh-CN.md">更新</a>
</p>

AI 助手用[同一套 HJSON 操作](#workflow)编辑蓝图、材质、Niagara 特效和关卡，按需读取，批量提交。

<a id="by-task"></a>

## 与 UE 5.9 官方 MCP 相比，UAI 省了多少 Token？

每题使用新代理和独立工程时，UAI 合计少用 **32.24%** 的 Token。同一代理在同一工程连续完成八题时，合计少用 **35.64%**。

**[查看八题素材与成品动图 →](docs/benchmarks/README.zh-CN.md#demos)** · [用量与耗时](docs/benchmarks/README.zh-CN.md#costs) · [查看大图](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/main/docs/benchmarks/tokens.zh-CN.svg) · [测试方法](docs/benchmarks/README.zh-CN.md#method) · [免责声明](docs/benchmarks/README.zh-CN.md#disclaimer)

[![UAI 与 UE 5.9 官方 MCP 逐题 Token 用量，含缓存输入。独立八题少用 32.24%，连续八题少用 35.64%。](docs/benchmarks/tokens.zh-CN.svg)](docs/benchmarks/README.zh-CN.md#costs)

下表中，点题名看要求、素材和成品，点百分比看该题的用量、调用次数和耗时。

| 题目 | 独立测试 | 连续测试 |
|:---|:---:|:---:|
| [**01 自动双开门**](docs/benchmarks/prompts/01-door.zh-CN.md) | [![](docs/benchmarks/savings/01-independent.svg) **↓19.26%**](docs/benchmarks/prompts/01-door.zh-CN.md#numbers) | [![](docs/benchmarks/savings/01-continuous.svg) **↓55.73%**](docs/benchmarks/prompts/01-door.zh-CN.md#numbers) |
| [**02 动态太极材质**](docs/benchmarks/prompts/02-material.zh-CN.md) | [![](docs/benchmarks/savings/02-independent.svg) **↓28.78%**](docs/benchmarks/prompts/02-material.zh-CN.md#numbers) | [![](docs/benchmarks/savings/02-continuous.svg) **↓18.54%**](docs/benchmarks/prompts/02-material.zh-CN.md#numbers) |
| [**03 技能树界面**](docs/benchmarks/prompts/03-ui.zh-CN.md) | [![](docs/benchmarks/savings/03-independent.svg) **↓41.09%**](docs/benchmarks/prompts/03-ui.zh-CN.md#numbers) | [![](docs/benchmarks/savings/03-continuous.svg) **↓28.03%**](docs/benchmarks/prompts/03-ui.zh-CN.md#numbers) |
| [**04 Niagara 雷电球**](docs/benchmarks/prompts/04-niagara.zh-CN.md) | [![](docs/benchmarks/savings/04-independent.svg) **↓28.92%**](docs/benchmarks/prompts/04-niagara.zh-CN.md#numbers) | [![](docs/benchmarks/savings/04-continuous.svg) **↓54.83%**](docs/benchmarks/prompts/04-niagara.zh-CN.md#numbers) |
| [**05 PCG 样条栅栏**](docs/benchmarks/prompts/05-pcg.zh-CN.md) | [![](docs/benchmarks/savings/05-independent.svg) **↓36.22%**](docs/benchmarks/prompts/05-pcg.zh-CN.md#numbers) | [![](docs/benchmarks/savings/05-continuous.svg) **↓33.03%**](docs/benchmarks/prompts/05-pcg.zh-CN.md#numbers) |
| [**06 骑士移动与连击**](docs/benchmarks/prompts/06-knight.zh-CN.md) | [![](docs/benchmarks/savings/06-independent.svg) **↓37.98%**](docs/benchmarks/prompts/06-knight.zh-CN.md#numbers) | [![](docs/benchmarks/savings/06-continuous.svg) **↓31.71%**](docs/benchmarks/prompts/06-knight.zh-CN.md#numbers) |
| [**07 城堡阶梯白盒**](docs/benchmarks/prompts/07-whitebox.zh-CN.md) | [![](docs/benchmarks/savings/07-independent.svg) **↑0.97%**](docs/benchmarks/prompts/07-whitebox.zh-CN.md#numbers) | [![](docs/benchmarks/savings/07-continuous.svg) **↓10.30%**](docs/benchmarks/prompts/07-whitebox.zh-CN.md#numbers) |
| [**08 行为树远程敌人**](docs/benchmarks/prompts/08-enemy.zh-CN.md) | [![](docs/benchmarks/savings/08-independent.svg) **↓30.60%**](docs/benchmarks/prompts/08-enemy.zh-CN.md#numbers) | [![](docs/benchmarks/savings/08-continuous.svg) **↓46.32%**](docs/benchmarks/prompts/08-enemy.zh-CN.md#numbers) |

*百分比相对官方 MCP 计算。↓ 少用，↑ 多用。表内灰条全长代表 60% 的变化。*

<details>
<summary>两组分别节省约 656 万和 1,379 万 Token。展开查看统计口径、样本和耗时。</summary>

| UE 5.9 八题测试 | 官方 MCP | UAI | 节省的 Token | 降幅 |
|---|---:|---:|---:|---:|
| 每题使用新代理和独立工程 | 20,354,130 | 13,791,598 | **6,562,532** | **32.24%** |
| 同一代理在同一工程连续完成八题 | 38,687,204 | 24,898,434 | **13,788,770** | **35.64%** |

两组均使用 GPT-6.3 Astra medium 完成八个领域的任务，涵盖蓝图交互、程序化材质、界面、Niagara、PCG、角色动画、关卡白盒和 AI。独立测试中 UAI 有 **7 题**用量更低，关卡白盒多用 0.97%。连续测试中 **8 题**用量都更低。

预热后开始计量，每组用 UAI 两次通过的均值与官方 MCP 一次实测对比。UAI 两组总耗时均较长。节省的主要是缓存输入，实际费用降幅取决于计费方式。

[两种模式的合计图](docs/benchmarks/token-savings.zh-CN.svg) · [基础资源与三张原图](docs/benchmarks/INPUTS.zh-CN.md) · [48 条测量记录](docs/benchmarks/runs.csv)

</details>

<a id="showcase"></a>
<a id="效果一览"></a>

## UAI 还能做什么？

<a id="playtesting"></a>

### 从玩家视角试玩关卡

**裂谷学院**　·　关卡搭建与试玩 **GPT-6.3 Astra**　·　2026-12-31

关掉引导线，模型能找到并击败第一个敌人吗？这次编辑器内试玩（PIE）只根据玩家画面、界面提示和游戏声音决定下一步。看画面下方的按键记录，可以跟着它冲上楼梯、进入公共讲堂，挨了一击后近身反击。

[![裂谷学院试玩，角色进入公共讲堂并击败首敌，画面下方显示实际按键和时长](docs/showcase/pie/rift-academy.webp)](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.31/UAI-PIE-Rift-Academy.mp4)

**[53 秒有声试玩短片 ↗](https://github.com/xianruiyang/UeAgentInterfacePak/releases/download/v2026.12.31/UAI-PIE-Rift-Academy.mp4)**（MP4，33.4 MiB）　·　**[B 站完整版 · 关卡设计、搭建与全程试玩 ↗](https://www.bilibili.com/video/BV14E2Uz7E7T/)**

每次操作结束后，游戏会暂停，模型可以保持按键、回看刚才的细节，或等画面和声音有变化再做决定。需要调试时，还可以查看已有摄像机或读取运行中的世界状态。[了解 PIE 用法](skills/ue-agent-interface/references/pie.md)

<a id="animation"></a>

### 制作骨骼动画

选择骨骼或所持道具上的作用点，用少量目标描出轨迹，再给每段动作安排发力节奏。UAI 在关节限位内解算骨链，其余骨骼自然随动。模型可以从多个角度检查实际成片。[了解逐骨制作方法](skills/ue-agent-interface/references/motion-authoring.md)

**以下两段作品首次收录于 2026-12-23 的 V0.0.3 阶段展示。**

**左轮逐颗装填**　·　制作模型 **GPT-6.3 Astra**

| [外部视角](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six.mp4) | [第一人称](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six-fp.mp4) |
| --- | --- |
| [![外部视角下逐颗装填](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six.webp)](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six.mp4) | [![第一人称下逐颗装填](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six-fp.webp)](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/aurora-six-fp.mp4) |

同一段 8 秒骨骼动画的两个机位。六发子弹逐颗装入，合上转轮后再拨转。点击画面查看原速视频。

**高速双刀连段**　·　制作模型 **GPT-6.3 Astra**

[![抽刀、连刺和交叉斩的原速同屏对照](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/dual-blades.webp)](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/dual-blades.mp4)

左侧为[参考视频](https://b23.tv/aFXBFlj)，右侧为 UE 中的双刀、角色和特效。[原速同屏视频](https://raw.githubusercontent.com/xianruiyang/UeAgentInterfacePak/v2026.12.23/docs/showcase/v0.0.3/dual-blades.mp4)连续播放三遍，方便对照。

<details>
<summary><strong>往期展示</strong>　·　V0.0.2 建筑漫游和 V0.0.1 灰盒试玩</summary>

### V0.0.2　·　首次收录 2026-10-31

**建筑内外漫游**　·　制作模型 **GPT-6.2 Sol**

跟随镜头穿过入口，查看房间、过道与楼梯如何衔接。

https://github.com/user-attachments/assets/491e91bc-ac50-4a95-aefd-33d6c977eb98

### V0.0.1　·　首次收录 2026-10-31

**灰盒关卡试玩**　·　制作模型 **GPT-6.2 Sol**

角色在灰盒关卡中运行。[查看完整视频](https://www.bilibili.com/video/BV1RDxC67EXB)

https://github.com/user-attachments/assets/2cb24660-7e34-4d27-a46e-383c59d5cac0

</details>

展示编号记录开发阶段，源码包不含演示工程。

<a id="workflow"></a>

## 模型实际怎么编辑 HJSON？

> 把走廊里的点光源都调暗 20%，保持各自的颜色和照明范围。应用前先给我看改动。

1. **打开并定位。** 用 `asset.open` 生成关卡的本地 HJSON 草稿。用 `asset.find` 定位各盏灯，需要时再查对应字段的填写规则。
2. **在草稿里修改。** 每盏灯的强度都乘以 0.8。以原强度为 1800 的灯为例，属性组里只改这一项。

   ```diff
   - Intensity: { value: 1800 }
   + Intensity: { value: 1440 }
   ```

3. **应用并核对。** 模型可以先展示差异，此时关卡还没变。确认后用 `asset.apply` 一次提交多处修改，UAI 在 UE 中校验并反馈问题。最后读回保存值，查看实际效果。

改图节点和发射器参数也用这套操作。完整草稿留在本地，模型只需读相关条目，遇到陌生字段再查，多处改动可以一起提交。八题实测中，模型调用工具的次数从 428 次降至 238 次（独立），从 294 次降至 184 次（连续）。

## 第一次使用

**UE 5.9.0 · Windows x64 · 插件 0.9.0 · SDK 与 CLI 0.10.0**

请使用上方的完整源码包，内含插件、SDK、CLI 和两套 Codex 技能。GitHub 自动生成的源码压缩包缺少子模块。

1. [把插件装进项目](docs/INSTALL.zh-CN.md)，编译后在 UE 的 **Window → UeAgentInterface** 下启动服务。
2. 安装 SDK，在 `.uproject` 所在目录运行 `ueagentinterfacecmd exec project.summary`，确认返回 `ok: true` 和 `GeneralProjectSettings`。
3. 使用 Codex 时，按[技能安装指南](skills/README.zh-CN.md) 配置操作指引。也可以直接通过 [Python SDK 或命令行](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/main/README.zh-CN.md) 调用，无需配置 MCP。

## 相关文档

[UE 插件与编译](https://github.com/xianruiyang/UeAgentInterface/blob/v2026.12.31/README.zh-CN.md) · [Python SDK 和 CLI](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/v2026.12.31/docs/PYTHON_SDK_AND_CLI.md) · [其他版本](docs/UPGRADING.zh-CN.md) · [历次发行](https://github.com/xianruiyang/UeAgentInterfacePak/releases) · [许可证](LICENSE)
