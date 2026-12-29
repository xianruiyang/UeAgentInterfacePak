# 场景视口与取景

## 形成目标画面

临时机位、画幅和截图见[看场景](level-edit.md#看场景)。世界坐标为厘米。`game_view`、`view_mode` 放在 `view` 内，输出尺寸放在 `parameters` 内。评价照明时用正式 Lit、曝光与后期。静态构图不查时序时可给 parameters 加 `temporal_check="off"`。动态录 [MP4](video.md#录制-mp4-和同步对照)，用宿主视频理解 `get_metadata → video_view` 按实际时间看成片。

- 指定其他视口或控制显示标志时，按 `c.viewport.instance_list().payload["instances"]` 选择 `viewport_ref` 和类型。手动状态读写及完整恢复见 CMD `docs/active/t45_viewport_graph_control.md`。截图主体 `capture-subject:viewport:active` 只拍当前选中的采集视口。
- 需要完整回执用 `r=c.capture.image_execute(subject_ref="capture-subject:viewport:active").raise_for_error()`，有 operation 时取 `r=r.operation.finish().raise_for_error()`。取主图 `r.primary_artifact.materialize(destination).path`。尺寸、冷初始化、时序与恢复见[成像诊断](viewport-capture.md)。

### 核对画面

- 先看主体是否入画、被遮挡或裁切。场景视口看尺度、遮挡和受光，[资产预览](asset-preview.md)隔离网格、材质槽或动画，能复用同一张图就复用。`viewport.ray_trace` 可辅助定位，碰撞面可能不同于可见表面。最小化时依 T45 指定冷尺寸并以截图回执为准。
- 用正式地图实例、玩家来向和正式灯光。角色只在运行时出现，区分预览与[场景取证](../../ue-essential-knowledge/references/07-world-level-rendering/lighting-and-exposure.md#给人物实际活动的空间布光)范围。注明辅助显示用途，不为截图补光。仅输入、交互或游戏逻辑等需要运行证据且已获授权时进入 [PIE](pie.md)。

### 对照前台和恢复

明暗不一致先核对机位、显示和捕获条件。保持 Game View 原值，切换会改变整组显示标志与控件。手动切换需保存恢复完整 `state_read.payload`。旧快照缺失 `show_widget` 或 `selection_outline` 表示未知。检查回执的 realtime、预热及恢复结果。配置恢复不会回退曝光或渲染历史，单张 backbuffer 无法证明与先前屏幕一致。
