# 动画成片验收

## 读回与成片

**采集后必须亲自原速看完同一版无标记成片的正面和侧面。** 按[动画成品验收](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#动画成品验收)判断。先看画面实际发生了什么，再用调试点、读回和检测结果定位问题。单机位只够局部排查。任一面仍有偏差都不能通过。

- `motion.movies(a,prefix,directions,speeds=(1,.5),repeat=4,component_space=True,size=(640,640))`。方向列表从目标指向相机。`component_space=True` 时方向、中心及速度用组件坐标，否则用世界坐标。可选 `height_cm`、`distance`（厘米）、`center`、`velocity`（cm/s）。默认按网格取景，直线循环自动跟拍。一次采集多个机位并同屏输出 `-1x.mp4`、`-0.5x.mp4`，循环不重复末帧，不修改用户视口。
- 打开输出 `path` 对应的最终文件，原速连续看完整交付范围，完全重复的循环取完整一圈并跨缝。复刻与原片同步对照，疑点慢放加密，逐项复看用户指出的问题和前后过渡。有视频理解工具时用 `get_metadata(path)` 得到 `source_ref`，再用 `video_view` 连续覆盖所需时段。离线要求或工具不可用时用本地 FFmpeg 连续解码并查看画面。只完成解码或抽看几帧不能判断整段运动。

## 调试画面

- 原序列有镜头调色或曝光时，在正侧成片和调试导出中都可传 `sequence_post_process=True`，只沿用当前镜头的后处理。逐帧回执 `sequence_post_process_applied` 可确认有没有生效。
- 调试时沿用相同机位、时间和附件，另用 `motion.movies(a, f"{prefix}-debug", directions, component_space=True, debug=True, attachments=parts)`。黄点表示世界或网格组件空间的主动控制，蓝点表示相对骨骼或其他绑定的局部控制。同像素重合时蓝心黄环。黄点不能区分世界和组件，须看 `reference`。相机参数 `component_space` 不改变控制空间。
- 点跟随当前实际播放的骨骼及其控制偏移。主动区间末尾保持时仍显示，转入随动后消失。点不代表期望目标、键帧或接触成功。控制点密集时传 `debug=[bone_a, bone_b]` 仅看指定骨骼。`motion.capture` 也支持这些选项。查看回执 `frames[].active_control_counts` 区分画面中的两类点和画外点。保存版要用含动作源的原序列及其对应动画。

## 保存与诊断

- `save()` 求解、保存并重开。同一实例再次保存，或新进程 `save(edit=True)`，会**替换该绑定的整份动作源**，漏写的旧目标会删除。只对专用序列使用。显示率和输出率已同时指定，手写 HJSON 则需另指定 `output.sample_rate`。未变更的提交不能计作求解。

查[重开偏差与支点](motion-readback.md)、[整段穿插](motion-checks.md)、[工作端折返](motion-attachment-checks.md#工作端轨迹复核)或[抓握接触](motion-interaction.md#抓握接触的读回)时再看相应读回。
