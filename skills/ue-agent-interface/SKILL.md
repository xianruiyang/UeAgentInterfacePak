---
name: ue-agent-interface
description: 用 UAI 的 ueagentinterfacecmd 或 uai Python SDK 操作 Unreal Editor。适用于 HJSON 资产编辑、Niagara 特效制作与返修、逐骨动画、关卡建模、Fab、预览录制和 PIE 调试。
---
# UE Agent Interface

## 先选择工作路径

连续制作用 [SDK](references/sdk-and-runners.md)，单次查询用 [CLI](references/cli.md)。已有写法直接用，缺哪一步只读该节。下列文件在 `references/`，用 `srcq rg -n '^#{2,3} ' 文件` 定位。

- 关卡搭建、基础体、改摆、取景先看 `level-edit.md` 地图与摆放。独立网格看 `scene-modeling.md`，布尔看 `scene-solids.md`。
- 资产查改看 `hjson-workspace.md`。新建、蓝图、控件、材质实例分节在 `hjson-create.md`，材质图、Niagara、PCG、行为树、动画图分节在 `hjson-graphs.md`。
- 资产预览和录制看 `asset-preview.md`，运行验证看 `pie.md`，逐骨制作看 `motion-authoring.md`。[其他入口](references/sdk-and-runners.md#按需查阅)

**一次调用做到下一处需要判断的结果**。独立查询合批，脚本内提交、读回、取景，宿主同次续读并打开产物。只展示差异、警告和待选项，完整结果留本地。迭代看等比例小图，最终和细节看原图。动态用宿主 `get_metadata → video_view` 看实录，声音听原段。

## 共用边界

只用公开 SDK、CLI、项目 runner 和返回的句柄。未知能力先搜再查用法。禁直连 HTTP、旧 uai_core、私有状态、凭据及 Python 替代 UE 业务。保留 Editor，插件禁用 Live Coding。保存、关闭、删除、外部操作限授权内。仅明确要求运行验证且确需 PIE，或获授权才启动。“资产 PIE”用资产预览。写入不明先核实，勿重放。
