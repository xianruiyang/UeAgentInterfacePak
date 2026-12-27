# 场景视口与取景

## 形成目标画面

当前机位直接用 `uai.video.capture(c,"tmp/view.png")`。要临时取景，可在同一次调用给位置和看向点。SDK 按 `capture_active` 自动选视口、转换方向、完成采集并在退出时恢复。使用项目相对的新路径。

```python
shot = uai.video.capture(c, "tmp/detail.png",
    view=dict(location_cm=[-600,200,360], look_at_cm=[0,0,120], fov_degrees=65),
    parameters=dict(render_width=960, render_height=540))
print(shot["path"], shot["size"])
```

- 世界坐标为厘米。看向点可换成 `rotation_degrees=[pitch,yaw,roll]`。按需传 `game_view`、`view_mode`。评价照明时用正式 Lit、曝光与后期。静态构图不查时序时可给 parameters 加 `temporal_check="off"`。动态画面改用 [MP4](video.md)，按真实时间检查。
- 指定其他视口或控制显示标志时，按 `c.viewport.instance_list().payload["instances"]` 选择 `viewport_ref` 和类型。手动状态读写及完整恢复见 CMD `docs/active/t45_viewport_graph_control.md`。截图主体 `capture-subject:viewport:active` 只拍当前选中的采集视口。
- 需要完整回执用 `r=c.capture.image_execute(subject_ref="capture-subject:viewport:active").raise_for_error()`，有 operation 时取 `r=r.operation.finish().raise_for_error()`。取主图 `r.primary_artifact.materialize(destination).path`。尺寸、冷初始化、时序与恢复见[成像诊断](viewport-capture.md)。

本体形态、材质或动画疑点可用[资产预览](asset-preview.md)隔离观察；实际受光、遮挡、尺度和组合关系用场景视口。按问题选择，不固定先后双轮；一幅有效画面已回答本体与组合问题时直接复用。不能确定可见表面归属时，先结合 `viewport.ray_trace` 的命中主体定位；最小化视口的显式冷尺寸用法见上述 T45 文档，采用截图回执尺寸，并区分碰撞命中与可见面的差异。目标被遮挡或裁切时先修正取景；为辨认暗部形体使用的辅助显示应说明用途。评价照明时呈现当前正式方案，不用仅为取图设置的曝光或补光掩盖问题；截图与用户画面明暗不一致时先核对同机位显示与捕获条件，不以这种差异为依据修改正式灯光。取景回执正确不等于目标可见。

角色本体预览可核实际网格、材质槽与外观。角色在场景中的受光用正式地图上出现的实例和玩家来向判断；同一场景视口的对位图能够把材质和灯位改动与遮挡区分开。玩家角色只有运行时出现时，如实保留资产预览与现场受光各自的覆盖，按[人物活动空间布光](../../ue-essential-knowledge/references/07-world-level-rendering/lighting-and-exposure.md#给人物实际活动的空间布光)选择足够的可编辑代表来向。

玩家输入、碰撞交互或游戏逻辑确需运行证据，且满足入口的授权边界时，才进入[运行时 PIE](pie.md)。
无需为静态场景制作额外建立运行时测试。

与用户前台画面对比时保留同一机位及显示状态，不为截图默认切换 Game View；它会切换 UE 的 Editor/Game 显示标志和独立widget状态，不能只当作隐藏图标。需临时切换时保存/恢复完整`state_read.payload`；旧snapshot缺失的`show_widget`/`selection_outline`表示未知，不能补false。
原生捕获可临时启用 realtime 并执行 warmup；读取回执中的实际状态与恢复结果。恢复配置不回退已经推进的曝光或渲染历史，单张 backbuffer 也不能单独证明与用户当时屏幕显示一致。
