# 运行时 PIE 调试

先看 [PIE 启动边界](../SKILL.md#共用边界)。单个资产用[预览](asset-preview.md)，静态配置用[场景制作](scene-creation.md)。

## 默认只用输入、等待和截图

先设计能连续验收的输入序列。在同一个 `run` 里串行推进，中途操作用 [wait.until](#确有缺口时使用属性) 跟随状态，原机位持续录制，切机位才分组。需观察后决策再分段。输入已发出不能证明行为正确。

## 开始、运行、查看、继续

```python
s = c.pie.start("current-test")  # 初始化后暂停
r = s.run([
    dict(type="capture_start", name="motion", interval=0.15, source="pie_output_surface"),
    dict(type="input_key", key="W", event="pressed"),
    dict(type="wait", duration_ms=650),
    dict(type="input_key", key="W", event="released"),
    dict(type="capture_stop", name="motion")])
print(r.ok, uai.brief(r))
if r.ok:
    # 动态片段，至少两个不同时间的原帧
    print(uai.video.encode(r,"tmp/motion.mp4"))
# 需要交互判断才分段。否则在脚本内依下节关闭。
```

静态对照把各状态的 capture_start / wait / capture_stop 放在一次 `run`。先看 PNG 总览，再放大需要判断的文字或边缘。保留原图，避免把每张全尺寸图片反复带入上下文。

```python
# 传单个 r，或同一脚本中按顺序收集的多次 run 结果 [r1, r2, ...]
sheet = uai.video.encode(r, "tmp/compare.png")
print(sheet["pages"], sheet["collections"], sheet["issues"])
# 细看其中一次，保留原始像素
# print(uai.video.encode(r1, "tmp/detail.png", crop=(x,y,w,h))["pages"])
```

- `start` 的 `viewport_width/viewport_height` 默认 1280×720 物理像素。多尺寸先验一档，其余在同一脚本串行启动、运行、关闭并合图。按顺序逐项核对，`collections_per_receipt` 给出各次组数。长脚本用[同次等待](sdk-and-runners.md#连续-sdk-操作与环境)，保留 Play 偏好。
- `wait` 从实际执行起计游戏毫秒。绝对游戏秒用 `at_seconds`，同刻按声明顺序。点击先 `dict(type="input_pointer",position=[x,y])`，再用上例的 `input_key` 按下、释放 `LeftMouseButton`，位置是 PIE 左上起的物理像素。键盘、拖动、文本和 Action 详见 CMD `docs/active/pie_flows.md`。

## 截图与结果

- UI 用 `pie_output_surface`。固定机位用 `source="scene_camera", fov_degrees=65, view_transform=dict(frame="ue_world",dimension=3,unit="centimeter",rotation_format="pitch_yaw_roll_degrees",location=xyz,rotation=pyr)`。比较时保持来源、机位和曝光一致。
- 按游戏秒 `interval` 从首帧采到 stop 或段末。用视频理解工具直接读 encode 返回路径，多组指定 `collection=组名`。合批按原速看全过程，再精看疑点。按实际 `game_seconds` 编码，不补帧，核对 `status/missed_frames/failed_frames/max_gap`。变帧率视频按实际动作选查看帧率，勿把时间基当帧率。
- 静态 PNG 按 `collections` 顺序逐项核对，每页至多 12 帧，查 `issues`。裁区从左上起，须落在每张所选图内。同尺寸全成功时，组 `g["size"]` 是宽高。要原件时，取 `r.payload["results"]` 中 `type=="capture_collection"` 的 g，用 `r.artifacts[g["frames"][i]["artifact_index"]].materialize(项目相对路径).path`。无 FFmpeg 用 `g["overview_index"]` 取总览，保存失败复用 r。

## 确有缺口时使用属性

暂停时用 `s.refs("别名片段","字段A","字段B")`，按完整别名再按字段名取 `ref`。用 `[root]=s.refs("player.pawn.root_component","RelativeLocation").values()` 定位玩家实际根组件，`x=dict(root["RelativeLocation"],path=[dict(field="X")])`。任意 Actor 片段也能加 `.root_component`，多实例先消歧。相对位置受挂接影响，不改快照。
在 `run` 中用 `dict(type="wait", duration_ms=1500, until=dict(ref=x, op="changed", value=30))` 等相对开始的变化量达到 30。逐帧取样，命中或到时继续，检查结果 `matched/actual`。`changed` 省略值表示任意变化，阈值用 `gt/ge/lt/le`，数值和布尔均可 `eq/ne`。
`run` 列表中用 `*s.sample(ref1, ref2)` 读一次，或 `*s.sample(ref1, ref2, count=5, interval_ms=80)` 先读再等，末次读完结束，勿重复等待。`uai.brief(r)` 已按时间汇总连续标量为 `[游戏秒,起始操作号,值1,值2,…]`。原值可查 `r.payload["results"]`。
只采相关时段与字段。引用更新只报结构变化。需改运行属性且普通输入做不到时才用 `property_set`，不能替代真实操作。读回失败不代表回滚，集合成员修改后用新 `set_value`。

## 结束与恢复

- 暂停保留输入，下一段显式释放。跨进程同 Editor 用 `s=c.pie.recover("current-test")`，未完成 run 先 `s.resume()`。SDK 管理恢复记录，不手工删改、换名或重放。
- 结束或叫停时 `z=s.close(); print(z.ok,z.payload.get("cleanup_complete"),z.diagnostics)`。与开始前的 `c.editor.open_assets()`、`c.editor.dirty_resources()` 对照。仅处理自己的变动，保留原有 dirty、窗口和 Editor override。 首次运行可能出现 `config` 标记，单独记录前后差异。保留未授权保存或丢弃的设置。
