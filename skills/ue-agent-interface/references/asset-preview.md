# 资产预览

复用能回答问题的场景画面。查一批素材看[缩略图](asset-browser.md)，单独观察资产用原生预览，依赖游戏行为才进 [PIE](pie.md)。预览不要求创建展示关卡。

## 打开与收尾

`asset_path` 用完整对象路径。将同资产的预览和取证合并，准备好机位再一次采集，最后按窗口归属收尾。

```python
with c.operation.named("asset-preview"):
    h = c.editor.session("asset_editor", "asset:"+asset_path,
        "policy:asset-editor:open/v1", {"ownership":"managed"}).raise_for_error().operation
try:
    active = lambda r: r.payload.get("latest_signal",{}).get("payload",{}).get("phase")=="active"
    ready = h.wait(until=active, timeout=45).raise_for_error()
    if ready.payload.get("terminal") or not active(ready):
        raise RuntimeError(ready.payload)
    o = c.asset.open(at=package).raise_for_error()
    # 改配置时按组读，改已有字段后保存各组，最后合并提交。只观察可跳过。
    # v = c.draft(o, preview="view")  # 多目标加 target=索引名
    # v.root["Location"]["value"]["components"] = [x,y,z]
    # v.save()
    # c.asset.apply([o],scope="preview").raise_for_error()
    subject = "capture-subject:asset:"+asset_path
    # uai.video.capture(c, "tmp/view.mp4", subject_ref=subject)
finally:
    closed = h.close(timeout=45).raise_for_error()
    print(closed.payload.get("cleanup_complete"), closed.diagnostics)
```

`managed` 接续 UAI 隐式打开或重载的窗口，最后持有者负责关闭。用户窗口只借用。只有明确获准关闭已有窗口才选 `adopt`。释放截图或动作不自动关窗。核对负责的窗口已从 `c.editor.open_assets()` 消失，借用的仍打开。

关闭不代存或丢弃修改。`cleanup_pending` 或超时先核实状态，按诊断处理后用 `c.operation.recover("asset-preview").close(timeout=45)` 继续，勿重放开启。

## 编辑预览配置

`c.draft(o,preview=组名)` 和 `draft_file` 按 `o.payload["preview"]` 索引定位。单目标自动选，多目标用 `target=名`。查看可选项用 `c.draft(o,o.payload["preview"]).root`。部分组须窗口就绪后重新 `open`。仅同时提交内容才用 `scope="both"`。按需读[类型差异](preview-types.md)。

- `view` 相机，`display` 显示，`subject` 载体，`environment/post_process` 场景和后处理，`playback/simulation` 播放及模拟配置。只改已导出且需要变的字段。如改 `Shape` 不回填旧 `Mesh`。配置不启动播放或 PIE。
- `capture` 组的 `FrameCount`、`IntervalSeconds`、`RenderWidth/RenderHeight` 按实际字段改 `["value"]["literal"]`。尺寸为零时复用视口，必要时临时初始化。一次脚本循环多个机位，每组配置合并提交后录制。`uai.video.capture` 等到收尾并返回实测时刻和最大间隔。可传 `on_frame=函数` 在内存分析 `(秒, 原图字节)`，不用展开原帧目录。只需 MP4 读到这里即可。要单图或原始收据见[截图](preview-capture.md)，音画或对照见[视频](video.md)。
- 普通相机用 `OrbitCamera=false` 设置世界位置与角度，环绕模式相对观察中心。固定轴正交方向看 `Projection`。平面看法线，UE 5.9 材质默认 `Shape=Plane` 正面可用位置 `[d,0,0]`（d 为正）、旋转 `[0,180,0]`，沿 Y 轴只见薄边。
- `viewport` 仅当前预览，`shared_profile` 影响共用配置的其他预览，Texture 的 `viewport_and_user_defaults` 还涉及用户默认值。导入不额外执行 SaveConfig，UE 关闭窗口可能持久化设置。

## 执行原生动作

瞬时动作使用 index 的 `actions`，不往配置中反复写入当前时间。入口返回 `Result`，
成功后从 `started.operation` 取得句柄，按 [SDK 长任务流程](sdk-operations.md#非-pie-长任务与恢复)推进和释放：

```python
started = client.editor.session(
    family_id="asset_editor", subject_ref="asset:" + asset_path,
    policy_id="policy:asset-editor:preview-action/v1",
    parameters={"action": "focus"},
)
started.raise_for_error()
handle = started.operation
```

预览动作 `action="status"` 读取当前预览状态；`focus` 按原生当前选择取景，Blueprint 的 `reset_view` 恢复整个预览对象的原生相机；支持播放的目标还可 `play`、`pause`、`reset`、
`seek`（仅 seek 携带 `time_seconds`）。有限动作按同一长任务流程用 `handle.finish()` 取得终态及 details 并释放；
操作释放不关闭预览窗口。Sequencer 的 `time_seconds` 是当前 focused sequence 本地绝对时间，允许其时间轴中的负起点；动画与 Flipbook 仍按自身 `[0, Duration]` 范围。截图在原生取景过渡结束后开始采集。
动作能力以当前 index/status 为准，不把一种资产的播放接口套到另一种资产。
不要关闭用户窗口来绕过能力缺口。打开窗口、`play` 或 `status` 只提供会话与播放状态，
不代替视觉观察。静态用[截图](preview-capture.md)，动态用[视频](video.md)。
动态效果优先看原速片段及实际采样时间，按需听同次采集的音轨。依赖模拟历史时沿同一轨迹连续推进，不逐点 seek 拼成运动证据。已有序列收据可直接编码，避免重采。
