# 运行时 PIE 调试

[PIE 启动边界](../SKILL.md#共用边界) · [单资产预览](asset-preview.md) · [静态场景](scene-creation.md)

## 默认只用输入、等待和截图

按要观察的行为组织序列。一起写启动、定位、执行、编码和恢复。多条路径复用同一会话和步骤函数，逐条核对起点与结果。需要观察后决策才分脚本。连续动作一次录完，切机位再分组。

## 开始、运行、查看、继续

```python
s = c.pie.start("current-test")             # 初始化后暂停
def record(name, steps, **camera):          # 用不同文件名
    r = s.run([dict(type="capture_start",name=name,interval=.12,**camera),
               *steps, dict(type="capture_stop",name=name)])
    print(uai.brief(r))
    w.check(r,save=name)                    # w=c.work("tmp/session")
    print(uai.video.encode(r,"tmp/"+name+".mp4"))
    return r

r = record("motion", [dict(type="input_key",key="W",event="pressed"),
    dict(type="wait",duration_ms=650), dict(type="input_key",key="W",event="released")],
    source="pie_output_surface")
```

- `wait` 用游戏毫秒，绝对游戏秒用 `at_seconds`，同刻按声明顺序。按状态推进用下方 until。点击先 `dict(type="input_pointer",position=[x,y])`，再按下、释放 LeftMouseButton。位置从 PIE 左上起，单位物理像素。其他输入见 CMD `docs/active/pie_flows.md`。
- 动态先在宿主看原速 MP4。用同一次 `functions.exec` 等脚本完成后按成片绝对路径接续 `get_metadata → video_view`，独立片段可一起看。[批量查看示例](asset-preview.md#打开与收尾)。录制与查看首行用 `// @exec: {"yield_time_ms":120000}`。
- 至少核对两个不同实际采样时刻，覆盖起止与转折。正常播放已看清的变化不用重复导图。疑点先放大或加密对应时段，需无损原帧时用下节方法。确需像素量化时用 `uai.video.review(成片路径,on_rgb=回调)`，回调接收影片秒和原尺寸 RGB 数组，无需另装 OpenCV。[帧时间与测量](video.md#离线查看与测量)

## 截图与结果

- UI 用上例来源。固定机位传 `source="scene_camera",fov_degrees=65,view_transform=dict(frame="ue_world",dimension=3,unit="centimeter",rotation_format="pitch_yaw_roll_degrees",location=xyz,rotation=pyr)`，对照时固定机位和曝光。
- `interval` 为游戏秒，采到 stop 或段末。按 game_seconds 编码，不补帧。看 status、missed_frames、failed_frames、max_gap。capture_in_flight 表示读回积压，可调小尺寸或加长间隔。快速转折同步采属性。选组用 `collection=组名`。
- 静态用 `r=s.run(步骤)`，各状态 capture_start / wait / capture_stop 同次执行。`a=uai.video.encode(r,"tmp/all.png")` 查 pages、collections、issues，每页最多 12 帧。多尺寸首档确认后，其余循环 start、run、close，`start` 的 viewport_width / viewport_height 默认 1280×720。循环内收集 `runs.append(r)`，结束后 `a=uai.video.encode(runs,"tmp/sizes.png")`，按 collections_per_receipt 核对，看 pages，细节有疑问再取原图。
- 细看加 `crop=(x,y,w,h)`，从左上起且在所选图内。同尺寸全成功时组有 size。取原图用 `r.payload["results"]` 中 type 为 capture_collection 的 g，`r.artifacts[g["frames"][i]["artifact_index"]].materialize(项目相对路径).path`。无 FFmpeg 用 overview_index。落盘失败复用 r。

## 确有缺口时使用属性

暂停时批取 `s.refs("别名片段","属性A","属性B")`，按完整别名和字段取 ref，多实例消歧。已知单一对象时直接在首段脚本中使用。

```python
[root] = s.refs("player.pawn.root_component","RelativeLocation").values()
x = dict(root["RelativeLocation"],path=[dict(field="X")])
until = dict(type="wait",duration_ms=1500,until=dict(ref=x,op="changed",value=30))
steps = [*s.sample(x), *actions, until, *s.sample(x,count=5,interval_ms=80)]
```

- Actor 也可加 .root_component，相对变换受挂接影响。until 逐帧检测，超时仍继续，查 matched/actual。changed 省值看任意变化。可用 gt/ge/lt/le 或数值、布尔 eq/ne。
- `s.sample(*refs)` 先读，重复时读间等待。`uai.brief(r)` 汇总连续标量为 [游戏秒,起始操作号,值…]。需要精算时从 `r.payload["results"]` 取成功的 property_get 标量 `row["value"]["value"]["literal"]` 和 game_seconds。引用更新只报结构变化。不改快照。普通输入做不到且确需改运行属性才用 property_set，集合成员修改后用新 set_value，读回失败不代表回滚。

## 结束与恢复

- 暂停保留输入，显式释放。跨脚本用 `s=c.pie.recover("current-test")`，未完成的 run 先 `s.resume()`。不重放、不改恢复文件。
- 结束或叫停 `z=s.close(); print(z.ok,z.payload.get("cleanup_complete"),z.diagnostics)`。对比开工前的 `c.editor.open_assets()` 和 `c.editor.dirty_resources()`。仅处理自己的改动，保留原 dirty、窗口及 Editor override。首次出现 config 标记单列，不擅自保存或丢弃。
