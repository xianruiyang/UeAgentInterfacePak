# 外部来源与项目设置

## 项目设置与外部来源

项目设置使用设置索引及原生设置更新。用 `project.settings` 的 `project_settings.index` 和 `project_settings.page` 定位真实 section 和字段。设置效果区分已保存、实时生效与需重启。

导入一组图片可在同一脚本循环用 `client.external.texture_import(source_ref=client.external_source.from_project(项目相对路径),destination_ref=目标包名)`，逐项检查并用实际资源路径。SDK 的 `client.external_source.from_project("fixtures/Walk.fbx")` 按连接项目的根目录定位本机源文件。FBX 动画导入的目标包可为 `/Game/Animations/Walk`，骨架则取已有 UE 资产的引用。后续使用导入结果中确认的目标。Fab 下载和导入的实际资源路径见 [Fab 资源](fab.md)。项目设置与外部导入合同分别见 Plugin 的 `docs/active/t06_non_hjson_query_migration.md` 和 CMD 的 `docs/active/t28_external_factory_import.md`、`docs/active/t60_hjson_external_input_domain.md`。

## 特殊创建

创建 IK Rig 时可在首次提交前填写 `rig.hjson` 的 `preview_mesh`。创建 IK Retargeter 时可在同一文件设置 `rigs.source` 和 `rigs.target`。需要从骨架导入 Control Rig 骨层级、创建默认网格为空的 Shape Library，或创建动画层接口时，查询相应原生操作。

需要从已有 Niagara 模板保留内容并重新编译时，用 `niagara.asset.duplicate`。目录模板查询返回 `pending` 时，省略 `template` 查看含未接入工厂的原生菜单。需要直接构造包时，用 `asset.factory.candidates("asset.object.create")` 确认该构造器实际可用，再调用 `asset.object.create`。原生放置菜单、未放置候选的字段说明、绑定事件、求值、生成和烘焙可按目标查询专用操作。

网格生成、资产包删除和播放各用所属公开入口。Control Rig 烘焙和 Sequencer 采样见[预览截图与时间轴](preview-capture.md)。
