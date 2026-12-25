# 资产目录浏览

## 文件夹资产总览

用 `client.asset.folder_preview(folder=content_folder)` 对所需UE内容目录取得带名称的原生缩略图总览，无需逐个打开资产窗口。按当前空间用途和视觉方向选择目录、类型及候选，不为“学完整个包”默认查看所有资产。它返回普通Operation：命名后提交，`finish()`取得回执，再materialize图片artifacts；结果未知时恢复该命名Operation。

默认递归、每页 24 项，优先原生缓存，仅为当页缺图资产逐项生成；需要筛选类型、调整页大小、仅查缓存或续页时，读取 `asset.folder.preview` 的公开 usage/`describe --parameter options`。回执的 `asset_catalog` 把名称、完整路径、类型、缩略图状态与图上位置对应起来；用 `next_after` 继续同一目录和筛选条件。按 `primary_artifact` 后接 `additional_artifacts` 的显式顺序查看各张图，不以 `artifacts` 遍历顺序推断页序。失败或不支持项仍保留定位，不能把占位项算作已经看过的形态；对选中或缺图且影响判断的资产，再打开[单资产预览](asset-preview.md)。

拟定场景缩放前，需要实际尺寸时用公开 `asset.sample` 的 `bounds` 采样。StaticMesh/SkeletalMesh 返回资产本地厘米空间的中心与半尺寸；它不同于要求场景组件身份的 `world.mesh.closest_vertex`，无需先落图取顶点来猜资产大小。

网格材质路径正确但画面仍疑似缺材质时，`asset.sample` 的 `section` 采样可核对实际 LOD0 面段引用和材质槽索引；参数和返回字段从公开 usage/describe 读取，不能只凭槽列表推断所有面段绑定正确。

总览和原生预览用于判断资产本体与选型，不证明实际场景的照明、邻接、通路或组合完成。选型可在场景替换前进行；新场景组合审阅仍遵守[场景制作](scene-creation.md)中对应旧内容先退出的顺序。
