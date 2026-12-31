# PIE 验证、游玩与调试

[启动边界](../SKILL.md#共用边界) · [资产预览](asset-preview.md) · [静态场景](scene-creation.md)

## 按验证目的选择

- 操作和状态已足够时，用 `s=c.pie.start("check",snapshot="player")`，`r=s.run(steps)`。只按脚本执行，默认不采图、不录像、不录音。`snapshot` 选择返回的状态范围，不是截图。需字段时查[调试](#调试-pie-世界)。
- 视觉结果才按需取[截图](#截图与结果)，静止画面用 `s.play()` 或在 `run` 中安排 `capture`。需要检查动态过程再录相应区间。听觉是验收内容时才在启动加 `audio=True`。仅查看资产用[预览](asset-preview.md)。
- 需要根据玩家视听反馈连续决定操作时，读[玩家实玩](pie-player.md)。不要为定点验证自动切换到这个流程。已有机位和世界调试各自按需使用。任何入口均须[结束并确认清理](#结束与恢复)。

## SDK、存档与正式录像

```python
import uai
c = uai.connect_project()
s = c.pie.start("visit", snapshot="player")  # 需要游戏声时加 audio=True
first = s.play()                         # 已暂停的玩家画面，含 HUD
# 看清后执行。换脚本用 s = c.pie.recover("visit")
turn = s.play(s.part("K", 120), s.part(ms=350))
print(turn.summary)
# 按时间查看 turn.images() 的 (秒, 图像句柄)。有 turn.audio 时听整段。句柄用 read_bytes()
# 需要正式文件时用 s.play(..., view="tmp/visit/next.mp4") 或暂停图 view="tmp/visit/now.png"
```

- 需要根据反馈决定等待多久时，在玩家观察末尾加 `watch_ms=上限毫秒`。输入照常完成，再等待可见突变、运动平息或新声响。`turn.summary` 的 `feedback` 为 `visual/audio/settled/limit`。具体意义看原画面和声音。固定时长用 `s.part(ms=...)`。
- `turn.save("tmp/visit/one")` 保留完整采集。可用 `from uai.pie_observation import Observation` 后 `turn=Observation.open(c,"tmp/visit/one")`。同一段录制用 `uai.video.encode(turn.receipt,"tmp/visit/one.mp4",collection="play")`，按[视频检查](video.md)打开。文件用新项目相对路径。
- `part` 返回普通步骤列表。跨段用 `input_key` 的 `pressed` 和 `released`，暂停不消耗游戏时间，恢复推进后才看得到输入效果。绝对点击先传 `dict(type="input_pointer",position=[x,y])` 再传 `s.part("LeftMouseButton",80)`，坐标从视口左上起。用游戏时间推进，避免按墙钟空等。

## 观察已有摄像机

玩家视野外的运动需要另一机位时，用 `cams=s.cameras()` 取现有相机和组件，按返回的 owner、name、active 选 alias，`s.play(view="tmp/visit/side.png",camera=alias)`。也可在输入段录视频。离屏观察不接管玩家视角，不含 HUD。不得将这些信息用作玩家已经看懂引导的证据。

## 截图与结果

- `s.play` 的定时观察默认 12 fps。录声音在启动时加 `audio=True`，该局录像默认带 PIE 独立游戏混音。单段静音传 `audio=False`。不开桌面录制、不切窗口、不操作系统键鼠。检查 status、missed_frames、failed_frames 和实际音画。silent_mix 表示采到了全零，不能据此判音效通过。
- 同一段多机位用 `r=s.run([*starts,*actions])`，每个 start 为 `dict(type="capture_start",name=组名,source="scene_camera",camera=alias,interval=.1,overview=False)`。玩家含 UI 换 `source="pie_output_surface"` 并去掉 camera；纯玩家镜头用 `"pie_player_camera"`。每组用 `uai.video.encode(r,新路径,collection=组名)`。段末自动停录。只需一条音轨时给其余组传 `audio=False`。
- `interval` 为游戏秒，按实测时间编码。`s.play` 默认在长帧时限制本局单步，需按原负载运行用 `paced=False`。`s.run` 的采集组按需加 `paced=True`。查看 `max_gap` 和 `gaps`。`sampling_delayed` 表示跨过时隙，`capture_in_flight` 的 `stage` 区分读回和处理积压。不要自行降低要求的采样率。视口默认 1280×720，启动时可传 viewport_width 和 viewport_height。
- 批量看静态结果用 `a=uai.video.encode(r或收据列表,"tmp/visit/all.png")`。按 pages、issues、collections_per_receipt 核对。细看可加 crop=(x,y,w,h)。无 FFmpeg 用默认拼版 overview_index。按 `r.payload["results"]` 的组 g 取原帧 `r.artifacts[g["frames"][i]["artifact_index"]].materialize(新路径)`。只重试本地保存。

## 调试 PIE 世界

只在定位问题、设置实验或确需核实时使用。定点读写用 `s.ref` 和 `s.run(steps)`。需要导出全部属性时才用 `s.run([],snapshot="world")`。经调试改过的位置、状态或输入不能作为正常游玩证据。区分观察机位与人为摆放视角。

```python
root = s.ref("player.pawn.root_component", "RelativeLocation")
x = dict(root, path=[dict(field="X")])
until = dict(type="wait",duration_ms=1500,until=dict(ref=x,op="changed",value=30))
r = s.run([*s.sample(x), *actions, until, *s.sample(x,count=5,interval_ms=80)])
print(uai.brief(r))
```

- `ref` 按需取字段索引。多候选用 `s.refs(别名片段,属性名)`，按实际引用选，不猜名。相对位置受挂接影响。until 逐帧检测，超时仍继续，看 matched/actual。可用 changed、gt/ge/lt/le 和数值或布尔 eq/ne。
- `sample` 立即读再按间隔采样。读回行的 `v=row["value"]` 含类型。`property_set` 用 `value=v["value"]`（例如 `{"literal":70.0}`）。保留完整类型写回时用 `property_write` 和 `value=v`。集合修改后重新取引用。写后读回失败不代表回滚。输入注入、Actor 变换、自定义机位和流程内定时 at_seconds 见 CMD `docs/active/pie_flows.md` 及其插件契约链接。

## 结束与恢复

- 桥接器可用 `await eval(load("play"))("resume")` 领取待结算操作。重新加载桥接器后传原 `{name:"visit"}`。查看指定存档用 `"review",{folder:"tmp/visit/实际目录"}`。已结算的输入不要重发。
- Python 中断先 `s=c.pie.recover("visit")`，未完成的流程用 `r=s.resume()` 领取，勿重放。确认已执行但编码失败时用保留的收据重新编码。
- 结束或叫停 `z=s.close(); print(z.ok,z.payload.get("cleanup_complete"),z.diagnostics)`。对比前后的 `c.editor.open_assets()` 和 `c.editor.dirty_resources()`。只处理自己产生的改动，保留用户窗口、偏好和原有未保存项。
