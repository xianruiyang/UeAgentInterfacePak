# 录制与同屏对照

- 对比前后保持取景、曝光和播放条件可比。先按原速看、听原始片段，按可辨事件一次对齐参考与结果。需要复刻时覆盖所要求的完整时段和交接，快速过程或遮挡再按实际时间密看、放大或换角度。帧表用于找位置，不能代替播放或原图细节。
- 支持直接音视频读取时复用同一媒体引用。先确定时长、音轨与实际帧时刻，按问题选择时段和模态，长片分段保留交界。概览采样不能证明没有短暂异常。没有相应能力或材料不能上传时，使用本地解码的带时刻图像和声音片段，说明实际覆盖。字幕、教学文字和转写可校对口令与术语，不能证明动作或听感。

## 录制 MP4 和同步对照

项目 SDK 的 `uai.video` 用 FFmpeg、FFprobe，输出用新项目相对路径。`capture` 录视口或资产预览，`encode` 复用多帧收据或 [PIE 截图集](pie.md#截图与结果)。两者可传 `on_frame=函数`，按实际时刻调用 `函数(秒,原图字节)`，变速和重复不重复取帧。`compare`、`probe` 可离线读绝对路径。
分析像素时用现有 FFmpeg 一次解码全段，`ffmpeg -v error -i 输入 -fps_mode passthrough -f rawvideo -pix_fmt rgb24 -` 每帧连续读取宽×高×3 字节，按实际时刻对齐。需额外库时先在同一脚本用 `importlib.util.find_spec` 查可用性，SDK 不依赖 OpenCV 或 Pillow。

```python
import uai

with uai.connect_project() as client:
    shot = uai.video.capture(client, "tmp/uai/video/review/view.mp4",
        parameters={"frame_count": 12, "interval_frames": 1, "max_size": 960})
    # 资产预览用 subject_ref="capture-subject:asset:" + asset_path
    # 已有收据可用 uai.video.encode(receipt, "tmp/uai/video/review/take.mp4")
    # 无声循环慢放可用 uai.video.encode(receipt, "tmp/uai/video/review/slow.mp4", speed=0.5, repeat=6)
```

无声循环预览用同一收据分别编码原速和慢放，只采一圈，省去重复渲染。采集区间含首帧、不含与首帧重复的终点，首尾机位和构图也要能衔接。`repeat` 是总播放次数。检查跨圈根位移、接触或引擎实际播放接缝时，另外读取骨轨或采集真实跨圈时段。

场景相机和预览配置仍走各自入口，先设好机位、骨骼显示、曝光和采样。独立 Level Sequence 用下方相机策略和有序 `frames`。采集不会提交草稿、启动 PIE 或代替播放指令。结果返回 `path`、`clock`、`first/last`、`max_gap` 和重复时刻数，按最大采样空档判断能否看清关键变化。合并同一时刻，保留其余间隔。末帧展示时长按间隔中位数估计，不表示额外采到一帧。

需要同期声音时，在实时视口、Realtime 或实际连续播放采集加 `audio_seconds=5`，按准备、预热和实际观察时长选择录音秒数。默认录 Editor 主混音，也可指定 `submix`。使用同一 UE 实例的回调和画面采样时间，复核 `audio_offset_samples`、`sample_rate_hz`、`max_callback_error_seconds` 和音轨实况。不能把回调时刻解释为扬声器或屏幕呈现时刻。时间轴跳转与逐帧渲染不能配同期声。音轨缺失、静音、采样不足分别说明。

```python
pair = uai.video.compare([reference_path, shot["path"]], output_path,
    starts=[reference_start, shot_start], duration=span, speed=1, audio=0)
```

输入顺序即从左到右。起点与时长按各源的视频秒数填写，速度一起改变，`audio` 是唯一保留的音轨来源序号，默认静音。用同一事件算起点，保留后续相位偏差。原速优先，局部慢放可传 `speed=0.5`。多角度、前后版本、骨骼开关对照需先分别取得对应素材。单路输入可剪短片，`crops=[(x,y,w,h), None]` 可只放大第一路的局部。裁切不能补回遮挡或漏采。临时编码文件自动清理，原始采集仍遵守各自保留策略。

## 序列与镜头

场景动态多帧走 `policy:image-capture:viewport-sequence/v1`，取景与调用见[场景视口](scene-view.md#形成目标画面)。
`level-sequence/v1` 是另一个独立场景相机渲染入口，即使 fallback 到 viewport 也只借用相机几何，
不复制视口的曝光历史和显示状态。不要为提高普通截图分辨率而把空序列当成等价替代；
正式序列出片时，每个机位设好取景后，用该 policy 的一次 operation 提交有序 `frames`。需要原图编码时设置 `create_frame_sheet=False, write_individual_frames=True`，终态按每帧的 `uses_primary_artifact` 或 `raw_artifact_index` 取图。
按帧核对 `actual_display_frame`、`actual_time_seconds`、尺寸和相机来源，保留同一 final-color 渲染路径。需完整示例时查 CMD 的 `docs/active/t44_capture_media_operation.md`。
单角色动画可以直接按[逐骨动作的短路径](motion-review.md#读回与成片)调用 `motion.movies`。它在同一 policy 用 `saved_animation` 指向已有绑定和已保存 AnimSequence，用 `view` 传入机位与匀速跟拍，检查回执中的动画和相机来源。多角度分别采集，同一角度的多个速度复用一次采集。该功能不会提交动作草稿。

要取资产逐帧图或核实播放时刻，见[采集](preview-capture.md#触发采集)。
