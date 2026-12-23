# UeAgentInterfacePak

本仓库统一分发 UAI 插件、Python SDK/CLI 的匹配 Git 引用、Codex skills 和 UE 知识内容。
当前基线是 **Windows + 带配套原生补丁的 UE 5.6.1**，需要源码构建插件及相关引擎模块。
从旧版升级请先阅读 [升级与旧版恢复](docs/UPGRADING.md)。
**[v2026.12.23](https://github.com/xianruiyang/UeAgentInterfacePak/releases/tag/v2026.12.23)** 配套 Plugin 0.5.0 和 SDK / CLI 0.6.0，支持用 HJSON 草稿编辑资产、用逐骨目标制作动画，以及在本地录制和对照视频。
查看 [本版更新说明](docs/releases/2026-12-23.md)、[动画展示](#效果一览) 或 [上版记录](docs/releases/2026-11-15.md)。

## 快速导航

| 要做的事 | 入口 | 边界 |
| --- | --- | --- |
| 了解 Pak 与安装方式 | 本 README、[升级说明](docs/UPGRADING.md) | 以所选 Pak 提交的子模块版本为准 |
| 修改 UE 插件或正式命令文档 | `UeAgentInterface/` submodule | 进入插件 owner 仓库单独开发、测试和提交 |
| 修改公开 Python SDK、薄 CLI 或发布工具 | `UeAgentInterfaceCMD/` submodule | 进入 CMD owner 仓库单独开发、测试和提交 |
| 维护 Pak 直接分发 skill | [`skills/README.md`](skills/README.md) | 区分 Pak-owned、submodule、external owner 与 installed |
| 查询 UE 本地知识 | `skills/ue-kb/SKILL.md`、`skills/ue-kb/kb-manifest.json` | 大体积 payload 通过知识入口消费，不参加父仓库普通搜索 |
| 审计重构前证据 | [`retired/strict_v2/README.md`](retired/strict_v2/README.md) | history-only；no-import、no-runtime、no-authority |

## 项目目标与当前证据边界

UAI 的根本目标是让 LLM 能操作 Unreal Engine，并完成符合用户意图的高质量 UE 内容。长期覆盖目标包括
UE 基础创作面以及 PCG、Paper2D 等适用官方插件能力；这是目标，不是当前完成声明。当前能力是否成立，
必须回到对应 Plugin/CMD commit、正式文档、真实 mechanics、持久化、独立读回和实际内容验收，不能由
README、command 数量、binding、示例图或旧测试外推。

当前还需遵守这些现实边界：

- 质量优先；质量同等充分时再降低 Token 与操作压力，两者不退化时再提高速度。
- 可以录制、回看和对照指定时段。采样间隔与模型响应时间会影响判断，不能保证实时操作或捕捉到每一个瞬间。
- 截图与结构读回仍可能遗漏或误判，视觉结果需要多证据校验。
- 默认不弹出或抢占 UE 窗口，不进行全屏调试；需要前台交互时应先取得用户授权。
- 当前验证基线是 Windows 与配套补丁的 UE 5.6.1；其他引擎版本和平台需要单独适配与验证，
  不限制调用模型品牌，也不把某个模型的一次成功视为所有组合均已验证。

## 效果一览

这里按展示内容编号。Pak 使用日期标签，插件和 SDK 各自维护版本号。

### V0.0.3 · 骨骼动画

#### 左轮逐颗装填

同一段动作从两个机位录制。六颗子弹逐颗装入，转轮合回后再旋转。点击预览可打开对应的原速有声视频。

| [外部视角 · 8 秒](docs/showcase/v0.0.3/aurora-six.mp4) | [第一人称 · 8 秒](docs/showcase/v0.0.3/aurora-six-fp.mp4) |
| --- | --- |
| [![左轮装填的外部视角](docs/showcase/v0.0.3/aurora-six.webp)](docs/showcase/v0.0.3/aurora-six.mp4) | [![左轮装填的第一人称视角](docs/showcase/v0.0.3/aurora-six-fp.webp)](docs/showcase/v0.0.3/aurora-six-fp.mp4) |

#### 高速双刀连段

左侧为[原片](https://b23.tv/aFXBFlj)，右侧为 UE 中的角色、双刀、特效与目标。可以对照抽刀斩、连续突刺、转身交叉斩和最后的穿越突刺。

[![高速双刀连段，左侧原片，右侧 UE 动画，原速预览](docs/showcase/v0.0.3/dual-blades.webp)](docs/showcase/v0.0.3/dual-blades.mp4)

[原片与 UE 同屏 · 原速有声 MP4](docs/showcase/v0.0.3/dual-blades.mp4) · 3 秒连播三遍 · 60 fps

### V0.0.2 · 简易地编测试

以新制作的场景进行简易地编测试，录像展示建筑、室内与楼梯等空间的游览片段。

https://github.com/user-attachments/assets/491e91bc-ac50-4a95-aefd-33d6c977eb98

### V0.0.1 · 简单全流程测试

以小型灰盒内容进行简单全流程测试，录像展示角色在测试场景中的运行片段。

https://github.com/user-attachments/assets/2cb24660-7e34-4d27-a46e-383c59d5cac0

[完整视频（B站）](https://www.bilibili.com/video/BV1RDxC67EXB)

## 仓库内容与生命周期

| 路径 | 当前职责 | 安装或维护边界 |
| --- | --- | --- |
| `UeAgentInterface/` | UE Editor 插件的发布 gitlink | 普通使用需要插件；修改进入 nested owner，Pak 只更新已验证提交的 gitlink |
| `UeAgentInterfaceCMD/` | 公开 `uai` SDK、薄 CLI 与发布工具的发布 gitlink | Agent 使用 SDK 时需要可定位；修改进入 nested owner |
| `skills/ue-agent-interface/` | Pak-owned UAI 最小冷启动 skill，路由当前公开 SDK、项目 runner、HJSON、生命周期与验证 | 使用 UAI workflow 时安装；不镜像完整命令文档或内置旧 CLI，需要时显式同步 installed |
| `skills/ue-essential-knowledge/` | Pak-owned UE 关键基础知识与设计原理，包含关卡设计、白盒、游戏框架及主题导航 | 按知识需要选用；不承载 UAI 操作流程或任务级复盘 |
| `skills/ue-kb/` | Pak-owned UE 本地知识内容与索引分发候选 | 离线知识工作流使用；从 manifest/skill 进入 |
| `skills/kbcli-knowledge-base/` | kbCli runtime submodule 发布引用 | 由其外部仓库和 gitlink 管理，不做 installed-to-Pak 复制 |
| `understand-space`（外部） | AgentBase-owned 通用空间能力 | Pak 不保留同名副本；installed deployment 只跟随 AgentBase owner |
| `docs/images/` | 菜单图片与历史展示图片 | 随包分发 |
| `docs/showcase/v0.0.3/` | 双刀同屏对比与左轮双视角 | 原速 MP4 与无声预览，使用插件无需导入 |
| `retired/strict_v2/` | 重构前历史证据 | 不安装、不运行、不作为当前规范；逐消费者审计后才退出 |

版本组合由 Pak 提交的 gitlink 固定；更新和恢复步骤见 [升级说明](docs/UPGRADING.md)。

## 获取包内容

首次获取：

```powershell
git clone --recurse-submodules https://github.com/xianruiyang/UeAgentInterfacePak.git
```

如果只需要插件，可以直接使用插件 owner 仓库，并放到目标项目的 `Plugins/UeAgentInterface/`。使用
整个 Pak 时，子模块保持 Pak 固定的提交，不分别切到各仓库最新 main。已有 checkout 更新时遵循升级说明，
先保护本地改动，再更新子模块；本地未提交变化不会自动成为发布内容。

## 插件安装

1. 关闭使用目标引擎安装的 Editor，保存需要保留的修改。
2. 按 [引擎补丁说明](https://github.com/xianruiyang/UeAgentInterface/blob/v2026.12.23/EnginePatches/README.md) 为 UE 5.6.1 应用匹配补丁并重编对应模块。
   编译和链接依赖 PropertyEditor、UMGEditor、AudioEditor、MetasoundEditor 和 UnrealEd 的配套接口。
3. 在目标项目根目录创建 `Plugins`，将选定版本的 `UeAgentInterface/` 放到 `Plugins/UeAgentInterface/`。
4. 重新生成 C++ 工程文件并执行非 Live Coding 的 Editor target 构建。
5. 打开 `.uproject`，确认插件及其声明的依赖启用，再安装配套 SDK。

插件依赖以对应提交的 `UeAgentInterface.uplugin` 为准，不在 Pak README 复制一份容易失效的插件列表。
引擎版本或内置插件不匹配时，应先解决加载/编译问题，再使用 UAI 自动化。

普通项目 Editor target 构建不会自动重编 Installed Build 的引擎模块；只放入 Plugin 或更新公共头文件
不能完成安装。补丁源码随 Plugin 分发，引擎二进制需要在目标安装中构建，不由 Pak 携带。

## Skill 安装

完整工作流通常使用 `ue-agent-interface`；离线 UE 知识检索还会使用 `ue-kb` 和
`kbcli-knowledge-base`；`ue-essential-knowledge` 提供关键基础知识、关卡设计原理和主题导航，UAI skill 按需引用。具体 owner 与同步边界见
[`skills/README.md`](skills/README.md)。

`C:/Users/<User>/.codex/skills/` 是机器 installed deployment，不是本仓库的另一份可随意反向覆盖真源。
Pak-owned skill 应从 Pak 向 installed 做显式同步；同步入口只接受已登记的 Pak publication owner。
`understand-space` 由 AgentBase 提供，不参加 Pak 同步，也不得从任意 Pak 同名路径
覆盖 installed。

`ue-agent-interface` 只教当前公开实现。`UeAgentInterfaceCMD/tools/sdk_environment.py install` 一起安装
公开 `ueagentinterfacecmd` 命令和 Python SDK，`uninstall` 一起移除。SDK 源码位于：

```text
<UaiCmdRoot>/cli/uai
```

动画脚本需要 NumPy 或 SciPy 时，使用支持该选项的 CMD 执行
`python.exe UeAgentInterfaceCMD/tools/sdk_environment.py install --with-animation`，将数值库装到同一个 `.venv-sdk`。
用 `status` 查看版本或缺项，继续用 `run` 执行脚本。详见 [Python SDK 与 CLI](https://github.com/xianruiyang/UeAgentInterfaceCMD/blob/v2026.12.23/docs/PYTHON_SDK_AND_CLI.md)。

使用支持 `uai.video` 的 SDK 做本地 MP4 录制与同屏对照时，另将带 libx264 和 AAC 的 FFmpeg 及 FFprobe 放入当前进程的 PATH。普通 SDK、截图和 WAV 采集不依赖这两个程序。音画对齐需要配套插件提供同一实例的采样时间。用法见 [预览、录制与同屏对照](skills/ue-agent-interface/references/preview-capture.md)。

单次查询使用 `ueagentinterfacecmd exec ...`，连续操作使用 SDK。在 GptProjectTest 开发工作区中还可使用
`scripts/ue/InvokeUaiCommand.py` 保存机器收据；该项目脚本不随 Pak 分发，其他项目使用 CLI 的 `--report`。
这些入口共用 CMD 的项目连接实现；入口缺失时使用上述正式安装入口。

## 启动服务与连接

安装并启用插件后，从 Unreal Editor 菜单打开：

`Window` → `UeAgentInterface` → `Start UeAgentInterface Server`

![UE 菜单中的 UeAgentInterface 服务入口](docs/images/ue-agent-interface-menu.png)

连续操作使用公开 `uai` SDK；本地项目连接由 CMD 共用实现持有：

```python
import uai

with uai.connect_project() as ue:
    result = ue.query.command_search(
        "inspect the current editor runtime",
    )
```

Python 只调用公开 SDK，不直接 HTTP，也不在客户端复制 UE 业务实现。每条 named method 或
`Client.execute()` 只应转发正式 manifest 中的一条真实 command；最终成功仍由该 command 的业务错误、
必要持久化和独立读回判断。

## 推荐工作流

1. 使用明确版本的插件、CMD 和 Pak skills，并确认它们的版本关系。
2. 启动 UE 项目，通过菜单开启 UAI Server；默认最小化或不抢焦点。
3. 安装配套 CMD，使用公开 `uai` SDK 或 `ueagentinterfacecmd`；项目 runner 仅在所属项目提供时使用。
4. [编辑资产](skills/ue-agent-interface/references/hjson-workspace.md)时，用 `asset.find` 查候选和字段规则，用 `asset.open` 打开草稿。编辑返回的 HJSON 文件后，用 `asset.apply` 预检或提交。
5. [制作骨骼动画](skills/ue-agent-interface/references/motion-authoring.md)时，可用 `uai.motion` 读取参考姿态、编写逐骨目标并生成动画。保存重开后，从正面、侧面核对实际动作与接触。
6. 专项操作按需查询对应指令。应用后核对错误、警告、编译、保存和读回结果。临时参数、回执与截图放在项目的任务目录，避免写入 Pak 或 skill 目录。
7. 真实任务暴露基础能力缺口时，在正确 Plugin/CMD/knowledge owner 修复，再回到原内容复验。

## 知识库使用

`ue-kb` 是 portable knowledge content，`kbcli-knowledge-base` 提供查询 runtime。Hybrid 查询需要对应
vector service 与 embedding 环境；环境不完整时可降级到 keyword 或直接阅读 Markdown，但必须说明
降级状态，不能把 keyword-only 结果描述成 Hybrid。

最低限度的只读入口是：

- `skills/ue-kb/SKILL.md`
- `skills/ue-kb/kb-manifest.json`
- `skills/ue-kb/references/guides/standalone.md`
- `skills/ue-kb/references/maps/topic-map.md`
- `skills/ue-kb/references/maps/source-layout.md`

`ue-kb` 以及 `ue-agent-interface/knowledge/niagara-bplus` 内的大体积 `content/`、`chunks/`、
`references/`、`data/`、`indexes/` 和 `state/` 是有意分发 payload；Pak parent 的 `.ignore` 只让它们
退出普通发现，不改变 tracking 或知识职责。

## 普通发现合同

从 Pak parent 做普通 `rg`、`fd` 或 `srcq` 发现时，根 `.ignore` 默认跳过：

- 三个 nested repository；
- `retired/strict_v2/` 历史面；
- `ue-kb` 与 UAI skill 内嵌 Niagara knowledge 的大体积 packaged payload。

需要维护某个 owner 时，进入对应 nested repository 或使用明确路径；需要审计被排除对象时显式使用
`--no-ignore`。不要删除 `.ignore` 来做日常浏览，也不要把它当作内容不可达或可以删除的证据。

根 `.gitignore` 只排除 runtime、cache、临时、虚拟环境、package metadata 和 skill-local report 等
可重建本地输出。Knowledge indexes 是有 owner 的分发内容；是否保留不由“generated”或二进制形态
单独决定。

## 开发与发布维护

- Plugin、CMD 与 kbcli 是独立仓库；先在正确 owner 形成提交和证据，再由 Pak 更新 gitlink。
- `ue-agent-interface`、`ue-essential-knowledge` 与 `ue-kb` 是 Pak 直接分发候选；当前机器需要消费改动时
  直接同步 installed。
- `ue-agent-interface` 只维护从当前公开实现与已验证实践形成的最小 bootstrap 和按需 references；Plugin/CMD
  完整文档、通用 UE 教程、历史 schema、任务复盘和机器协议不进入活动 skill。
- 当前项目使用源码 SDK 与正式 runner。未来 packaged CLI 只有在出现独立真实消费者后，才作为单独发布
  能力从当前 CMD 构建、验证和登记；不把旧可执行文件或静态连接模板留作 skill fallback。
- `release dev-mirror` 只用于本地镜像或排查，不是正式发布。
- 开发工作区和已发布的 Pak 可能指向不同提交。核对某版能力时，以该版说明、实际子模块和对应构建为准。
- 正式发布按当前项目政策直接核对分支、HEAD、拟提交 diff 与 submodule gitlink，只纳入本次发布范围。
- GitHub push、tag 和 Release 需要用户明确授权；开发提交不会自动进入用户主线或远端。

## 参考

- [Epic：Plugins in Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/plugins-in-unreal-engine)
- [Epic：Working with Plugins](https://dev.epicgames.com/documentation/unreal-engine/working-with-plugins-in-unreal-engine)
- [Git：git-submodule](https://git-scm.com/docs/git-submodule)
