---
name: ue-agent-interface
description: 用 UAI 的 ueagentinterfacecmd 或 uai Python SDK 操作 Unreal Editor。适用于 HJSON 资产编辑、逐骨动画、关卡建模、Fab、预览录制和 PIE 调试。
---
# UE Agent Interface

## 先选择工作路径

按标题选读。用 `srcq rg -n '^## ' 文件…` 合查目录，`srcq read` 合读所需章节到下一标题前。已定位或读过的直接复用。

- **资产**　[资产编辑](references/hjson-workspace.md#资产编辑) · [新建与定位](references/hjson-create.md#新建与定位)（同页选蓝图、材质图、Niagara、动画蓝图或有序数组） · [导入、项目设置](references/project-and-import.md) · [Fab](references/fab.md)
- **动画**　[逐骨制作](references/motion-authoring.md) · [逐骨 HJSON、换手](references/motion-hjson.md) · [查穿插](references/motion-checks.md#骨骼动画网格自穿插)
- **关卡**　[地图与摆放](references/level-edit.md#地图与摆放) · [重面检查](references/level-edit.md#重面检查) · [场景搭建](references/scene-creation.md) · [白盒建模](references/scene-modeling.md)
- **观察**　[缩略图](references/asset-browser.md) · [单资产](references/asset-preview.md) · [视口](references/scene-view.md) · [资产截图](references/preview-capture.md) · [录制与对照](references/video.md) · [PIE 调试](references/pie.md)
- **调用**　[单次 CLI](references/cli.md) · [连续 SDK](references/sdk-and-runners.md) · [安装与环境](references/sdk-environment.md) · [Editor 生命周期](references/editor-lifecycle.md)

## 共用边界

- 用公开 CLI、SDK 和项目 runner。未知命令用 `client.query.command_search(intent)`，把选中的原名传给 `client.query.command_usage(name)`，参数结构看 CLI `describe`。不直连 HTTP，不用旧 `uai_core`，不读凭据或私有状态，不在 Python 重写 UE 业务。
- 复用并保留 Editor，插件开发禁用 Live Coding。写入、保存、删除、关闭和外部操作限于授权。仅在用户明确要求运行验证且确需 PIE，或已授权本次 PIE 时启动。“资产 PIE”用资产预览。
- 逐项核对业务结果和警告，只输出决策所需字段。写入状态不明先核实，勿重放。视觉看成品，动态看原速，声音听实录。缺证据或 UE 知识时见[验证与知识](references/verification-and-knowledge.md)。
