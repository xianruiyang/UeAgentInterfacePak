# 预览截图与时间轴

先在资产 workspace 的 `preview/` 中应用配置，见[资产预览](asset-preview.md)。
截图只触发已应用配置，不再次传相机、环境或采样参数。
策略与结果字段的正式合同见项目 `Plugins/UeAgentInterface/docs/active/t44_capture_media_operation.md` 的 Asset preview workspace capture 节；
SDK 调用与 operation 示例见 `UeAgentInterfaceCMD/docs/active/t44_capture_media_operation.md`。

## 按观察目标采样

- 静态颜色、形状或构图可用单图；运动方向、速度、扰动、消隐、循环与衔接使用 `mode="sequence"`。
- 帧间隔要能辨认相邻变化，采样时段要覆盖当前要判断的过程；持续效果观察生命周期交替，
  阶段效果按需覆盖开始、过渡或结束。不固定帧数、时长或每次必查的阶段，也不只挑一张好看的静帧。
- 对比前后保持取景、曝光和播放条件可比。先按原速看、听原始片段，按可辨事件一次对齐参考与结果。需要复刻时覆盖所要求的完整时段和交接，快速过程或遮挡再按实际时间密看、放大或换角度。帧表用于找位置，不能代替播放或原图细节。
- 支持直接音视频读取时复用同一媒体引用。先确定时长、音轨与实际帧时刻，按问题选择时段和模态，长片分段保留交界。概览采样不能证明没有短暂异常。没有相应能力或材料不能上传时，使用本地解码的带时刻图像和声音片段，说明实际覆盖。字幕、教学文字和转写可校对口令与术语，不能证明动作或听感。

## 录制 MP4 和同步对照

项目 SDK 的 `uai.video` 在本机调用 PATH 中的 FFmpeg、FFprobe。录制目的地使用新项目相对路径。用 `capture` 取当前真实视口或已配置好的资产预览，用 `encode` 复用已有多帧终态收据。纯本地 `compare`、`probe` 可直接用绝对路径，不需要启动 UE。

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

日常场景、场景中材质和照明评价使用 `subject_ref="capture-subject:viewport:active"`；省略 `policy_id` 默认走 `viewport/v1`，取得目标 Editor 视口 backbuffer。`max_size` 只控制输出缩放。
需要指定RHI/输出尺寸时，在该策略的`parameters`同时传`render_width`和`render_height`（各1..4096）；它临时改变同一原生视口RHI尺寸，不改窗口布局或抢焦点，不对已读小截图做后置放大。结束恢复原RHI尺寸与自动/固定模式；`max_size`仍仅下采样。相机FOV保留，宽高比随渲染尺寸；内部屏幕比例/AA仍由原生渲染器决定，内部View可能小于输出，不能据输出像素宣称100%内部渲染。
该策略在后台零尺寸时自动按窗口所属单显示器工作区初始化同一原生视口；无需模型手设尺寸、重试或打开最小化窗口。显示器信息不可用时有有界降级。初始渲染尺寸来源和固定约束恢复读
`capture.viewport_initialization`；参数及默认值以 Plugin 正式合同为准，不把策略尺寸当成原窗口测量值。
普通原生Lit Level截图默认附带短窗闪烁测量，新增只读`capture_receipt.flicker`的强度/面积两个百分比；
“未测/无法比较”不是0，0/0也不能证明没有共面或Z-fight。需要旧单图行为用`temporal_check="off"`；
参数仅属`viewport/v1`，资产预览/显式sequence默认行为不变。详细采样条件、真实View元数据和ROI/热图留在
operation的additional artifacts，明确需要时才materialize，不默认把详细报告或额外图塞入上下文；指标不是TSR归因。
需检查静止也可能漏检的重复面时，显式用同一`viewport/v1`的`depth_probe="on"`；默认off不动相机。
它结合实际局部网格三角与约1px固定眼点往返微旋转，只多回短`depth_probe`结论/覆盖；零闪烁、未证实或局部未覆盖都不代表没有Z-fight。
几何确认不等于像素原因，像素`witness_area_pct`不等于几何面积或原闪烁面积。LOD/Nanite/材质变形与采样限制读按需附加JSON；不自动修物体或改AA/曝光。
`regions`是逐对象对的连通面区域，不是用户缺陷个数；`coverage`是已准备几何行/局部component或instance候选行，`部分未证`不能解释为完整覆盖或通过。
阴影软硬对照可显式用同一`viewport/v1`的`shadow_onepass="off"`，默认`preserve`不写渲染参数；它只临时关闭现有OnePass全局控制，按原operation生命周期撤销自有Preview-tag，不覆盖用户新写入。较高优先级非0设置准确拒绝。附加JSON的`primary_view.shadow_runtime`/`frames[]`保实际View绑定的RT全局VSM/SMRT/OnePass值，不代表逐像素灯列表或最终pass已观测；主图/默认两数不变，不据一次无差异宣称动态问题已解决。
普通Level截图的同一附加JSON还提供`primary_view.lighting_runtime`/`frames[].lighting_runtime`：真实View的最终PP/GI/曝光条件、RT-safe Lumen Allow与同Family GT质量分列。质量getter与live sg在临时覆盖下可不同；这些条件不等于私有最终GI pass或逐像素贡献，不控制质量/配置，默认模型两数不增字段。准确字段与线程/时点边界见T44。
保完整Result及recovery_name；已finish释放且SDK保存终态时，`client.operation.recover(name).receipt()`取原收据，再用`result.additional_artifacts` materialize详情，别只存payload投影而丢附件导航、也别重拍或重领旧操作。
尺寸不足或原生捕获失败时说明实际限制，不将另一渲染路径当作同一画面的替代；此策略本身不会自动转到 SceneCapture。
场景动态多帧走 `policy:image-capture:viewport-sequence/v1`，取景与调用见[场景制作](scene-creation.md#形成目标画面)。
`level-sequence/v1` 是另一个独立场景相机渲染入口，即使 fallback 到 viewport 也只借用相机几何，
不复制视口的曝光历史和显示状态。不要为提高普通截图分辨率而把空序列当成等价替代；
正式序列出片时，每个机位设好取景后，用该 policy 的一次 operation 提交有序 `frames`。需要原图编码时设置 `create_frame_sheet=False, write_individual_frames=True`，终态按每帧的 `uses_primary_artifact` 或 `raw_artifact_index` 取图。
按帧核对 `actual_display_frame`、`actual_time_seconds`、尺寸和相机来源，保留同一 final-color 渲染路径。完整 SDK 示例见前述 T44 文档。
单角色动画可以直接按[逐骨动作的短路径](motion-authoring.md#读回与成片)调用 `motion.movies`。它在同一 policy 用 `saved_animation` 指向已有绑定和已保存 AnimSequence，用 `view` 传入机位与匀速跟拍，检查回执中的动画和相机来源。多角度分别采集，同一角度的多个速度复用一次采集。该功能不会提交动作草稿。
与用户前台画面对比时保留同一机位及显示状态，不为截图默认切换 Game View；它会切换 UE 的 Editor/Game 显示标志和独立widget状态，不能只当作隐藏图标。需临时切换时保存/恢复完整`state_read.payload`；旧snapshot缺失的`show_widget`/`selection_outline`表示未知，不能补false。
原生捕获可临时启用 realtime 并执行 warmup；读取回执中的实际状态与恢复结果。恢复配置不回退已经推进的曝光或渲染历史，单张 backbuffer 也不能单独证明与用户当时屏幕显示一致。
主图用 `result.primary_artifact`，逐帧 `raw_artifact_index` 对应 `result.additional_artifacts`；
`result.artifacts` 仍可枚举全部产物，但不要将其第一项猜成主图。

## 触发采集

需要逐帧原图、帧表或完整回执时使用下面的多帧入口；静态单图将 `mode` 改为 `single`。

```python
started = client.capture.image_execute(
    subject_ref="capture-subject:asset:" + asset_path,
    parameters={"mode": "sequence"},
)
started.raise_for_error()
```

资产 subject 省略策略时由现有 `asset-preview/v1` 按实际类与 target 取图；不支持的资产或目标明确报错，不切换渲染器。
省略策略使用 `parameters=`；显式 `policy_id` 优先，原三位置参数调用仍有效，空值/空白不是默认。Actor取景、图/窗口、独立序列相机等不同观察职责仍显式选择策略。地图资产引用不代表切图，当前Level画面使用上方 viewport subject。

多图用 `mode="sequence"`，帧数和间隔从目标的 `capture.hjson` 读取；多目标时传 index 中的
`target` 名称。按[非 PIE 长任务](sdk-and-runners.md#非-pie-长任务与恢复)用 `started.operation.finish()`
取得终态收据并释放，消费业务状态、清理结果和 `artifacts`；失败时也保留已取得产物，释放后仍可 materialize。
实际查看编码的片段或判断所需的 `primary_artifact` 和 `additional_artifacts`，不把路径、收据或成功状态当作看过画面。
需要真实渲染尺寸时编辑已导出的
`RenderWidth/RenderHeight`；两者为0沿用正尺寸视口，后台零尺寸则自动按单显示器工作区初始化同一视口；单个为0按原生或显示器比例补足。`Width/Height`只缩放输出。
检查实际图像和收据的`native_width/height`，不把插值放大当作细节增加；显式渲染尺寸覆盖在采集结束后恢复。

## 选择时间推进方式

只使用当前目标实际导出的选项：

| Sampling | 适用目标与行为 |
| --- | --- |
| `Realtime` | 按间隔观察实际预览；`ResetBeforeCapture`/`WarmupSeconds` 用于准备 |
| `Timeline` | 直接求值姿态或数值；不用于依赖沿途事件的模拟，Niagara 不支持这种采集 |
| `Continuous` | Niagara System/Emitter、LevelSequence 从原生播放范围起点（通常 0）正常播放到请求位置，多图沿同一轨迹继续，不逐点跳转 |

需要保留粒子模拟和沿途事件时使用适用的 `Continuous`，而不是先 seek 再截图。
观察实时播放使用 `Realtime`；只比较可独立求值的姿态或数值才选择 `Timeline`。
这里的事件范围是原生资产预览，不能据此声称 PIE 游戏事件已验证。

`TimeUnit=Frames` 使用 `StartFrame`/`StepFrames`，帧率以原生预览为准（status 返回分子/分母）；
`Seconds` 使用 `StartTimeSeconds`/`StepTimeSeconds`。Sequencer 起点是 focused sequence 的绝对本地时间，可为该原生范围内的负值；步长与等待时长仍非负。起点设置对单图同样生效；没有原生帧率时使用 Seconds。
Continuous 必然从起点重建过程。

## 读取实际结果

请求时间和实际时间分别报告，不能把请求间隔当作达到的帧率。连续播放优先保留原生求值区间，
可能晚于请求帧；查看 `actual_asset_frame`/`frame_deviation`，Niagara 再看真实 `simulation_age_seconds`。
请求帧或 desired age 不能代替实际结果。

多张图若落在相同实际时间，不能当作多个运动阶段；采样间隙跨过关键变化时，该过程尚无图像证据。
需要动画或视频回放时，按实际采样时间组织逐帧原图，处理重复时刻并保留时间间隔；
不要直接用请求帧率编码成等速回放，或插帧补成未观察到的过程。只有影响当前判断的缺口才需要补采。

单图的采样时刻记录在 `capture.sample`，多图在逐帧结果中；`end_preview_state` 是恢复播放后的结束状态，
不能代替截图时刻。采集负责后台所需的原生视口更新，报告配置边界、结束状态，恢复临时播放状态/速率并保留实际推进后位置。
同一资产的导入会排在当前采集之后；共享 profile 被其他资产窗口改变时，收据记录变化而不回写覆盖。
