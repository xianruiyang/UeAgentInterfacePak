# 资产预览

复用能回答问题的场景画面。查一批素材看[缩略图](asset-browser.md)，单独观察资产用原生预览，依赖游戏行为才进 [PIE](pie.md)。预览不要求创建展示关卡。

## 打开与收尾

`w=c.work()`。`w.preview` 管理一个资产窗口，传完整对象路径。仅拍当前画面可直接 `v.capture("tmp/check.png")`。多个机位用同一会话，`apply` 只提交预览，截图和录制都不提交草稿。下面是材质平面取景示例。

```python
with w.preview(object_path) as v:
    v.apply(subject=dict(Shape="Plane"),
            view=dict(OrbitCamera=False, Location=[150,0,0], Rotation=[0,180,0]),
            capture=dict(FrameCount=60, IntervalSeconds=0.05,
                         RenderWidth=512, RenderHeight=512))
    shot = v.capture("tmp/view.mp4")
print(v.closed["cleanup_complete"], shot)
```

同一预览会话串行录各机位，各用新路径。能一起做的提交、读回、录制、收尾放同一脚本。看实测时刻、最大空档与缺帧，文件取 `shot["path"]`，无需轮询目录。

**一次录完并看成片。** 在 Codex 用同一次 `functions.exec`，首行 `// @exec: {"yield_time_ms":120000}`。用[已有执行循环](sdk-and-runners.md#连续-sdk-操作与环境)等脚本退出，成功后直接看这批新片。短间隔提前返回、单独等每段会重复计入上下文。多个独立短片可 `await Promise.all(片单.map(view))`。宿主支持视频理解且允许传文件时可用下例，Python 端无需解码。

```js
async function view({path, fps, resolution, start=0, end, sound=false, cursor}) {
  const k="clip/"+path, api="mcp__codex_apps__video_understanding_"
  let source_ref=load(k)
  if(!source_ref){
    const m=await tools[api+"get_metadata"]({path})
    source_ref=m.structuredContent?.source_ref
    if(!source_ref) return text(m.content)
    store(k,source_ref)
  }
  const v=await tools[api+"video_view"]({source_ref,modalities:sound?["frames","audio"]:["frames"],start,end,fps,resolution,cursor})
  text(path)
  for(const a of v.content) if(a.type==="image") image(a)
    else if(a.type==="audio") audio(a)
    else if(a.type==="text") text(a.text)
}
store("uai.view", "("+view.toString()+")")
```

用原速成片判断运动，按变化选帧率和画幅。复用 `await eval(load("uai.view"))({path,fps,resolution,sound:true})`，path 取绝对路径，静音片省略 sound。疑点用同一引用看更密的局部，分页按 next_cursor 续看，涉及声音还要听[同期音轨](video.md#录制-mp4-和同步对照)。需要数值先取 UE 读值，确需测像素或离线查看见[专节](video.md#离线查看与测量)。

窗口按 `managed` 接续，最后持有者负责关闭，用户窗口只借用。超时或清理异常用 `v.handle.recovery_name` 和[长任务恢复](sdk-operations.md)核实，勿重放。核对 `c.editor.open_assets()`。关窗不保存或丢弃内容修改。

## 编辑预览配置

`v.apply(组名={字段:值},target=可选目标名)` 按实际 `literal/selected/path/components` 包装单值，复合项传完整 value 字典。它会合并提交当前预览草稿，留意已有改动，配置按原生范围生效。仅需手动编辑时，`c.draft(o,preview=组名)` 和 `draft_file` 按 `o.payload["preview"]` 索引定位。单目标自动选，多目标用 `target=名`。查看可选项用 `c.draft(o,o.payload["preview"]).root`。部分组须窗口就绪后重新 `open`。仅同时提交内容才用 `scope="both"`。按需读[类型差异](preview-types.md)。

- `view` 相机，`display` 显示，`subject` 载体，`environment/post_process` 场景和后处理，`playback/simulation` 播放及模拟配置。只改已导出且需要变的字段。如改 `Shape` 不回填旧 `Mesh`。配置不启动播放或 PIE。
- `capture` 组的 `FrameCount`、`IntervalSeconds`、`RenderWidth/RenderHeight` 按实际字段改 `["value"]["literal"]`。尺寸为零时复用视口，必要时临时初始化。每个机位合并提交配置后录制。按上节直接看原速 MP4。另需查原始收据见[采集](preview-capture.md)，音画或同屏见[视频](video.md#录制-mp4-和同步对照)。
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
