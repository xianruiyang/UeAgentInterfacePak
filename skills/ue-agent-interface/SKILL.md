---
name: ue-agent-interface
description: 用 UAI 的 ueagentinterfacecmd 或 uai Python SDK 操作 Unreal Editor。适用于 HJSON 资产编辑、逐骨动画、关卡建模、Fab、预览录制和 PIE 调试。
---
# UE Agent Interface

## 先选择工作路径

只读当前步骤需要的章节，按下方链接或 `srcq rg -n '^## ' 文件…` 定位。连续制作优先用 [SDK 共用写法](references/sdk-and-runners.md#连续-sdk-操作与环境)。切换资产类型或恢复工作时先复用当前任务已有脚本、具名回执和已读章节，只补查新语义。

**连续工作的默认做法**
- `w=c.work("tmp/本次目录")`，`o=w.open(包名)`，新建再传类型和输入。`rows=w.addable(o,键路径,名称列表,file=文件名)` → `d=c.draft(o,row)` → `d.add(row,实例键)` → `d.save()` → `w.check(c.asset.apply([o]))`。同一文件合写。只显示决策需要的 `uai.brief(rows)` 或字段。已有资产用 `c.asset.find(at={"folder":目录},where={"kind":类名},text=词)`，取 `items[].at.root`。
- 只在需要模型判断时分步。一个脚本内查齐独立对象，套用确定的模板、填值连线、提交并核对回读。能据回执判断的分支用代码处理，跨多类资产也一样。录制与分段查看可在同次调用衔接。只返回未决项、警告、错误和验收证据。
- 预计长时的 Codex 调用首行加 `// @exec: {"yield_time_ms":120000}`，普通调用默认等待。[同次续读](references/sdk-and-runners.md#连续-sdk-操作与环境)
- [PIE](references/pie.md) 已含录制与收尾。多组静态结果用 `uai.video.encode(r,"tmp/check.png")` 合看。动态用 `uai.video.encode(r,"tmp/motion.mp4")` 看原速，复用媒体引用，按需密看关键区间。

- **资产**　[资产编辑](references/hjson-workspace.md#资产编辑) · [新建与定位](references/hjson-create.md#新建与定位) · [蓝图](references/hjson-create.md#蓝图声明和连线) · [UMG](references/hjson-create.md#控件与布局) · [材质、Niagara、动画图](references/hjson-graphs.md) · [行为树与 EQS](references/hjson-graphs.md#行为树与-eqs) · [StateTree](references/hjson-graphs.md#statetree) · [PCG](references/hjson-graphs.md#pcg-图与生成) · [导入、项目设置](references/project-and-import.md) · [Fab](references/fab.md)
- **动画**　[逐骨制作](references/motion-authoring.md) · [逐骨 HJSON、换手](references/motion-hjson.md) · [查穿插](references/motion-checks.md#骨骼动画网格自穿插)
- **关卡**　当前地图用 `c.world.summary()` · [地图与摆放](references/level-edit.md#地图与摆放) · [重面检查](references/level-edit.md#重面检查) · [白盒基础体](references/scene-modeling.md#基础体) · [布尔与另存网格](references/scene-solids.md) · [跨阶段替换与分组](references/scene-creation.md#从空间设计到ue搭建)
- **观察**　[缩略图](references/asset-browser.md) · [单资产与录制](references/asset-preview.md#打开与收尾) · [截图与取景](references/scene-view.md#形成目标画面) · [原帧与时间轴](references/preview-capture.md) · [视频对照与编码](references/video.md) · [PIE 调试](references/pie.md)
- **调用**　[单次 CLI](references/cli.md) · [连续 SDK](references/sdk-and-runners.md) · [安装与环境](references/sdk-environment.md) · [Editor 生命周期](references/editor-lifecycle.md)

## 共用边界

- 用公开 CLI、SDK 和项目 runner。仅对未知能力用 `client.query.command_search(intent)`，把选中的原名合传 `client.query.command_usage(names)`，参数结构按需看 CLI `describe`。不直连 HTTP，不用旧 `uai_core`，不读凭据或私有状态，不在 Python 重写 UE 业务。
- 复用并保留 Editor，插件开发禁用 Live Coding。写入、保存、删除、关闭和外部操作限于授权。仅在用户明确要求运行验证且确需 PIE，或已授权本次 PIE 时启动。“资产 PIE”用资产预览。
- 逐项核对业务结果和警告，只输出决策所需字段。写入状态不明先核实，勿重放。视觉看成品，动态看原速，声音听实录。缺证据或 UE 知识时见[验证与知识](references/verification-and-knowledge.md)。
