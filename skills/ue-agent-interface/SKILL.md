---
name: ue-agent-interface
description: 通过 ueagentinterfacecmd CLI、uai Python SDK 和项目生命周期入口操作 Unreal Editor。用于逐骨分段制作骨骼动画、公开查询、HJSON 资产编辑、场景制作与复核、资产预览、PIE 和真实读回。只使用公开接口与结果，不直接调用 HTTP 或处理机器身份。
---
# UE Agent Interface

通过公开 UAI 操作 UE。单次查询或命令用 `ueagentinterfacecmd`；需要连续处理结果、workspace 或会话 handle 时用 Python SDK。
实际状态以公开调用结果为准；本 skill 不复制完整命令手册或领域 schema。
UE 基础概念与内容设计原理由 [ue-essential-knowledge](../ue-essential-knowledge/SKILL.md) 维护；
具体版本、API 行为和来源查证进入 [ue-kb](../ue-kb/SKILL.md)。按当前知识缺口选读，已知操作不要求先读知识库。

## 必要边界

- 使用公开 CLI、`uai` SDK 或项目正式 runner，不直接 HTTP、不恢复旧 `uai_core`，不在 Python 复制 UE/HJSON 业务。
- 只消费公开 Result 和 handle；不读取 SDK 私有成员、隐藏 `.uai`、raw wire、机器身份或认证凭据。
- 默认复用并保持用户 Editor；UAI 插件开发不使用 Live Coding，不以强杀替代正常退出。
- 写入、删除、保存、关闭和外部影响以当前用户授权为准，skill 不创建授权。

## 先选择工作路径

| 当前目标 | 操作路径 |
| --- | --- |
| 查询命令、候选或资产状态；执行单次命令 | [CLI](references/cli.md)：内联参数，直接读取公开结果 |
| 查找 Fab 用户库或免费资源、下载并导入 | [Fab 资源](references/fab.md)：原生分类、格式选择、下载缓存和导入恢复 |
| 学习已导入包、比较文件夹内资产形制与名称 | [文件夹资产总览](references/asset-preview.md#文件夹资产总览)：批量原生缩略图、名称与资产定位，按页比较后再做单资产或场景预览 |
| 新建资产或在图中添加内容 | 在内容目录、图、引脚或父组件上用 `asset.find(want="addable", template=True)`。新资产把选中的 `create` 交给 `asset.open`，新成员把 `entry` 填入 `into`。用 `asset.apply` 保存。原生模板复制及独立包构造见[新建与定位](references/hjson-workspace.md#新建与定位) |
| 新做、复刻或局部重做骨骼动画、物品交互 | 先核实全骨限位、参考尺寸及位置。单角色含刚性附件从[逐骨动作的短路径](references/motion-authoring.md)开始，先按[运动参照](references/motion-authoring.md#先选作用点和运动参照)给作用端设目标。局部挂点与轨迹参照分开选，链中段先交给 IK 和随动。多绑定、换手或独立运动见[原生 HJSON](references/hjson-workspace.md#逐骨制作)。只有明确要求物理实验时才启用动力学。必须亲自原速看完[最终成品](../ue-essential-knowledge/references/06-animation-controlrig/index.md#动画成品验收)的正面和侧面，禁止单机位或只凭调试点、读回数值和检测报告验收。 |
| 按视频复刻骨骼动画 | 先认清独立动作。**附件起初只露一截，先找两端都清楚的时刻，跟同一处外形倒追回起势。** 将[实际可见端和连接点](references/motion-authoring.md#有参考时先看目标投影)用在试摆和读回，不能直接假定可见的就是工作端。每个目标按[一次发力](references/motion-authoring.md)单独选起终和少量过点，必要同步事件才标时。刚性扫掠直接设计[作用处的位姿曲线](references/motion-authoring.md#刚性附件先和骨链一起摆)。看原速、慢放和副机位，查[工作端折返](references/motion-authoring.md#工作端轨迹复核)、[附件间隙](references/motion-authoring.md#附件与蒙皮的间隙)及[网格自交](references/motion-authoring.md#读回与成片)。 |
| 编辑已有资产的图、属性、曲线或预览配置 | 用 `asset.open` 打开本地草稿，用文件工具编辑 HJSON，再用 `asset.apply` 提交选定范围。见[资产编辑](references/hjson-workspace.md#资产编辑) |
| 编辑项目设置或从外部文件导入 | 按[项目设置与外部来源](references/hjson-workspace.md#项目设置与外部来源)使用所选目标的公开合同 |
| 按关卡放样制作或改尺寸的白盒网格 | [用 UAI 建模白盒](references/scene-creation.md#用-uai-建模白盒)，选择原生建模入口，保留可改来源，核对成品碰撞 |
| 查重导或关卡草稿改动影响范围内的重面 | [已放置静态网格的 FBX 重导](references/scene-creation.md#重导关卡引用的静态网格)；[Level HJSON 第二步检测](references/hjson-workspace.md#level-hjson-第二步检测) |
| 观察或复核材质、动画、Niagara、场景和音效 | [资产预览](references/asset-preview.md)可隔离本体。已有有效片段可复用。录制 MP4、音画对齐、同步对照和精查原帧见[预览截图与时间轴](references/preview-capture.md) |
| 定位骨骼动画中的疑似穿模 | [骨骼动画网格自穿插](references/verification-and-knowledge.md#骨骼动画网格自穿插) |
| 关卡 / 场景制作、修复或复核 | 关卡摆放可用 `asset.open(at=地图包, profile_id="scene_editing")` 限定草稿字段。按[场景制作](references/scene-creation.md)把已定功能空间及其与邻区的接面分批落到关卡、部件和功能蓝图，落实阶段归属与旧内容退场，按实际用途读回 |
| 已明确需要的运行时 PIE 调试：验证输入、交互及游戏运行逻辑 | [PIE 流程](references/pie.md)：输入、等待、截图；必要时才操作属性 |

这里的“资产预览”也包括用户所称的“资产 PIE”，实际使用各资产编辑器的原生预览，不启动关卡 PIE。
视觉制作主动查看实际结果。静态外观用原图，时间变化优先原速观看连续片段，声音相关任务听实际音轨。
按疑点选原生资产预览或场景视口：本体形态、材质或动画可在资产编辑器隔离观察，实际受光、遮挡、尺度与组合关系看场景。已有画面能回答当前问题就复用，不固定执行两轮预览；
动态效果按同一事件对齐参考与成片。快速变化、局部细节或采样疑点再查对应短窗和原帧，按实际覆盖判断。
PIE 调试是高成本操作。只有用户明确提出运行调试/验证需求且该需求确实需要 PIE，
或已经明确授权当前范围的 PIE，才启动；没有明确需求时不自行开启。
普通资产、场景或 Blueprint 编辑、一般修复、静态检查及“顺手验证”不自动构成 PIE 需求。
复用当前会话仍有效的授权，不要求用户说出“PIE”术语，也不重复确认。

## 公共做法

1. 明确目标和所需变化。已有有效状态与接口信息直接复用，只补影响当前动作的未知。
2. 不知道命令时用公开 `command_search`，只对选中的命令取得 `command_usage`。
   已知命令和参数直接执行；usage 是 SDK 示例。参数名或嵌套形状不明确时用 CLI 的 `describe` 按需读取，领域语义再查所属合同。
3. 普通 HJSON 增删改使用文件搜索和补丁工具。新增记录时在所在位置查询 `asset.find(want="addable", template=True)`，沿用原生返回的 `into` 和 `entry`。填值规则和关系分别用 `want="rules"` 和 `want="relations"`。
   编辑文件后用 `asset.apply(drafts=[draft])`，只检查时传 `mode="check"`。大量重复生成或计算变换才按需用脚本。
4. 已确定的操作按依赖连续执行并逐项检查结果；已有 SDK 会话中可直接查询，不机械切换入口。
   成功结果只输出下一判断需要的字段；需要留证的完整公开结果存任务文件。
5. 复用入口已经完成的编译、保存和独立读回，不机械追加验证；运行与视觉目标用对应真实证据。

参数或调用方式错误按公开诊断纠正，不直接判为插件故障。写入超时、崩溃或返回与实际状态冲突时，
先保留证据并核对受影响状态，不盲目重放；已确认公共能力缺陷交所属 owner 处理。

## 需要时补读

| 当前需要 | 参考 |
| --- | --- |
| CLI 连接、安装与卸载、命令发现和参数 | [CLI](references/cli.md) |
| 连续 SDK 操作、文件产物、非 PIE 长任务、项目机器收据 | [SDK 与 runner](references/sdk-and-runners.md) |
| 启动、关闭或恢复 Editor | [Editor 生命周期](references/editor-lifecycle.md) |
| 判断已有结果是否足够、选择补充证据或 UE 知识来源 | [验证与知识](references/verification-and-knowledge.md) |

只读当前动作所需的参考，复用预安装环境。启动、安全关闭等生命周期继续使用项目正式 runner；
领域字段从当前生成签名和正式合同定位，不从其他资产类推。
