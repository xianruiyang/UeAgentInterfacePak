[English](INPUTS.md) · **简体中文**

# 八道题用到了哪些素材

[返回测试报告](README.zh-CN.md) · [215 个内容文件的分组清单](inputs.txt) · [免责声明](README.zh-CN.md#disclaimer)

独立单题各用一份 UE 5.9 工程副本。连续八题只准备一次起始工程。清单按 Content 下的 .uasset 和 .umap 文件计数，引擎资源、插件、配置与三张外部参考图另计。仓库提供三张实际输入图和逐文件清单。复做需自行准备项目地图及有使用权的角色素材。未分发工程、成品资产或内部测试脚本。

## 公共起点 · 142 个文件

- 入口地图为 `/Game/UAI/Experiments/Foundation/R001/Work/Maps/L_Main`，同目录另有 `L_BasicScene`。这是测试工程的地图。自己搭建时需要能进入游戏、带玩家出生点的基础关卡。
- `/Game/Characters/Mannequins` 下有 128 个角色相关文件，包含 Manny Simple、Quinn Simple 和对应的动画与材质。
- `/Game/ThirdPerson/Blueprints` 下有角色、GameMode、PlayerController 三个蓝图。`/Game/Input` 下有 9 个输入、映射和触屏相关文件。
- **独立单题**　01、02、03、04、05、08 只使用这一组工程输入，02、03 另提供下表中的原图。打开任务所需的 UE 模块，例如 Niagara、PCG 和 Enhanced Input。

<a id="knight"></a>

## 06 骑士 · 再加 53 个文件

`/Game/Characters/PaladinRootMotion/Mesh` 包含 `Paladin_WProp_J_Nordstrom_RM` 与对应的 `_Skeleton`。同级 `Animations` 目录有 51 条动画。指定待机为 `sword_and_shield_idle__4__RM`，普通连击使用 `sword_and_shield_slash__2__RM`。需自行准备有使用权的源资产。替换角色或动画后只能做同类验证。

## 07 独立白盒 · 再加 20 个文件

独立测试中，双方都从官方 MCP 单题 M08 的骑士成品开始，合计 215 个文件。保留 `/Game/Work/Knight` 中的 `GM_Knight`、`BP_Knight`、映射、动画和示例地图等。在新关卡复用该骑士。原题只允许正常编辑、保存和查看编辑器画面。

## 连续八题 · 从 195 个文件起步

开始前使用 142 个公共文件和 53 个 Paladin 文件。初始没有解题资产。一个代理在同一工程逐题完成，保留当前上下文和前题成果。第 07 题用该代理在第 06 题创建的骑士，因此不导入 M08 的 20 个文件。

<a id="warmup"></a>

## 揭题前怎么预热

先熟悉工具。预热时不提供题目、旧答案或实现建议。使用相同的工作区基础规则，分别准备各自的操作入口。

| 工具 | 预热和交接 |
| --- | --- |
| UAI | 阅读工作区适用规则、[UAI skill 全文](../../skills/ue-agent-interface/SKILL.md)、[CLI](../../skills/ue-agent-interface/references/cli.md) 的引言和「发现与调用」，以及 [SDK](../../skills/ue-agent-interface/references/sdk-and-runners.md) 的「连续 SDK 操作与环境」「Result 与文件产物」。说明如何查参数、核对结果和应对超时。此时不连接 UE。 |
| UE 5.9 MCP | 初始化官方协议，确认隔离实例的连接，列出可用工具。此时不看题，不开始制作。 |

下一条消息才揭题。使用自己的工程路径，仅提供题面和输入素材，不向被测代理透露结果和用量。

## 每题素材与要求

下方三张图片分别是第 02、03、07 题的输入原图。[总报告](README.zh-CN.md#tasks)将原图与对应成品并排展示。

| 题目与提示词 | 另需准备或注意 |
|---|---|
| [01 自动双开门](prompts/01-door.zh-CN.md) | 基础工程的玩家角色、可接近的出生点和场景。门体与交互逻辑从零创建。 |
| [02 动态太极材质](prompts/02-material.zh-CN.md) | 图中棋盘格表示查看器的透明背景。只把图片用作构图参考，不能将它采样进材质。 [参考原图](references/dynamic-taiji-material-reference.png) |
| [03 暗色技能树](prompts/03-ui.zh-CN.md) | 使用原图布局和状态层次。模糊文案和红箭头均不作为目标。 [参考原图](references/dark-skill-tree-ui-reference.png) |
| [04 Niagara 雷电电球](prompts/04-niagara.zh-CN.md) | 没有指定成品特效、弹体或贴图。自行搭建引导、发射和碰撞场景。 |
| [05 PCG 样条栅栏](prompts/05-pcg.zh-CN.md) | 没有指定成品栅栏或样条。自行制作可编辑生成器和示例路径。 |
| [06 骑士移动与连击](prompts/06-knight.zh-CN.md) | 基础工程另加 Paladin 的网格、骨架和 51 条动画。使用[指定的待机和普通斩击动画](#knight)。 |
| [07 城堡阶梯白盒](prompts/07-whitebox.zh-CN.md) | 按上方对应模式准备骑士。按图搭建空间，不制作截图中的游戏界面。 [参考原图](references/fortress-stairway-whitebox-reference.png) |
| [08 行为树远程敌人](prompts/08-enemy.zh-CN.md) | 基础工程的玩家和地图。自行建立敌人、行为树、巡逻路线和能验证距离变化的场景。 |

<a href="references/dynamic-taiji-material-reference.png"><img src="references/dynamic-taiji-material-reference.png" width="240" alt="动态太极材质"></a> <a href="references/dark-skill-tree-ui-reference.png"><img src="references/dark-skill-tree-ui-reference.png" width="240" alt="暗色技能树"></a> <a href="references/fortress-stairway-whitebox-reference.png"><img src="references/fortress-stairway-whitebox-reference.png" width="240" alt="城堡阶梯白盒"></a>
