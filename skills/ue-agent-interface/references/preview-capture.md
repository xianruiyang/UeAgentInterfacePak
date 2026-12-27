# 预览截图与时间轴

先在资产 workspace 的 `preview/` 中应用配置，见[资产预览](asset-preview.md)。
截图只触发已应用配置，不再次传相机、环境或采样参数。
策略与结果字段的正式合同见项目 `Plugins/UeAgentInterface/docs/active/t44_capture_media_operation.md` 的 Asset preview workspace capture 节；
SDK 调用与 operation 示例见 `UeAgentInterfaceCMD/docs/active/t44_capture_media_operation.md`。

资产截图和原帧见本页。已有片段或只需 MP4 见[录制与对照](video.md)，当前关卡画面见[视口截图](viewport-capture.md)。

## 按观察目标采样

- 静态构图看单帧。先确认载体、取景和重点细节，再按变化速度采足完整时段，读回实际帧时刻。看原片和成片，帧表与指标只辅助定位。细则见[录制与对照](video.md)。
- 已确定的机位、采集和分析可在一个脚本循环完成，等待覆盖整批时长，避免反复回到模型查进度。用 `uai.video.capture(c, "tmp/view.mp4", subject_ref="capture-subject:asset:"+asset_path)`，还需逐帧分析时可同步传 `on_frame=处理函数`。无需分别录制和落盘每一帧。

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
SDK 省略策略时默认 `parameters={}`。显式 `policy_id` 时仍传 `parameters`，原三位置参数调用仍有效，空值/空白不是默认。Actor取景、图/窗口、独立序列相机等不同观察职责仍显式选择策略。地图资产引用不代表切图，当前Level画面使用上方 viewport subject。

多图用 `mode="sequence"`，帧数和间隔从目标的 `capture.hjson` 读取；多目标时传 index 中的
`target` 名称。按[非 PIE 长任务](sdk-operations.md#非-pie-长任务与恢复)用 `started.operation.finish()`
取得终态收据并释放，消费业务状态、清理结果和 `artifacts`；失败时也保留已取得产物，释放后仍可 materialize。
实际查看编码的片段或判断所需的 `primary_artifact` 和 `additional_artifacts`，不把路径、收据或成功状态当作看过画面。

主图用 `result.primary_artifact`，逐帧 `raw_artifact_index` 对应 `result.additional_artifacts`；
`result.artifacts` 仍可枚举全部产物，但不要将其第一项猜成主图。

按[实际路径落盘](sdk-artifacts.md)。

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

材质预览采集会先按当前机位预绘，收据 `capture.material_ready_delay_seconds` 给出超出 `WarmupSeconds` 的准备时间。无需另加固定等待，核对首尾和中间帧时保留实际时间与异常画面。

请求时间和实际时间分别报告，不能把请求间隔当作达到的帧率。连续播放优先保留原生求值区间，
可能晚于请求帧；查看 `actual_asset_frame`/`frame_deviation`，Niagara 再看真实 `simulation_age_seconds`。
请求帧或 desired age 不能代替实际结果。

多张图若落在相同实际时间，不能当作多个运动阶段；采样间隙跨过关键变化时，该过程尚无图像证据。
需要动画或视频回放时，按实际采样时间组织逐帧原图，处理重复时刻并保留时间间隔；
不要直接用请求帧率编码成等速回放，或插帧补成未观察到的过程。只有影响当前判断的缺口才需要补采。

单图的采样时刻记录在 `capture.sample`，多图在逐帧结果中；`end_preview_state` 是恢复播放后的结束状态，
不能代替截图时刻。采集负责后台所需的原生视口更新，报告配置边界、结束状态，恢复临时播放状态/速率并保留实际推进后位置。
同一资产的导入会排在当前采集之后；共享 profile 被其他资产窗口改变时，收据记录变化而不回写覆盖。
