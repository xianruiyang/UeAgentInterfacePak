# 场景视口与取景

## 形成目标画面

临时机位、画幅和截图见[看场景](level-edit.md#看场景)。世界坐标为厘米。`game_view`、`view_mode` 放在 `view` 内，输出尺寸放在 `parameters` 内。评价照明时用正式 Lit、曝光与后期。静态构图不查时序时可给 parameters 加 `temporal_check="off"`。动态录 [MP4](video.md#录制-mp4-和同步对照)，用宿主视频理解 `get_metadata → video_view` 按实际时间看成片。

- 指定其他视口或控制显示标志时，按 `c.viewport.instance_list().payload["instances"]` 选择 `viewport_ref` 和类型。手动状态读写及完整恢复见 CMD `docs/active/t45_viewport_graph_control.md`。截图主体 `capture-subject:viewport:active` 只拍当前选中的采集视口。
- 需要完整回执用 `r=c.capture.image_execute(subject_ref="capture-subject:viewport:active").raise_for_error()`，有 operation 时取 `r=r.operation.finish().raise_for_error()`。取主图 `r.primary_artifact.materialize(destination).path`。尺寸、冷初始化、时序与恢复见[成像诊断](viewport-capture.md)。

### 核对画面

打开最后一次修改后的实际交付画面，按[成品验收](../../ue-essential-knowledge/references/07-world-level-rendering/scene-visual-design.md#成品验收)判断。保持目标画幅、视点、显示、曝光和后期。还原时与原图并看，移动镜头看原速实录。用诊断视图定位后回到交付视图确认。

需要辨认遮挡、接面或其他来向时换角度。[单资产预览](asset-preview.md)辨认网格和槽位，`viewport.ray_trace` 辅助定位碰撞面。最终观感看地图中的组合。对仅在运行中出现的内容，按[授权](../SKILL.md#共用边界)取证并说明观察范围。

### 对照前台和恢复

明暗不一致先核对机位、显示和捕获条件。保持 Game View 原值，切换会改变整组显示标志与控件。手动切换需保存恢复完整 `state_read.payload`。旧快照缺失 `show_widget` 或 `selection_outline` 表示未知。检查回执的 realtime、预热及恢复结果。配置恢复不会回退曝光或渲染历史，单张 backbuffer 无法证明与先前屏幕一致。
