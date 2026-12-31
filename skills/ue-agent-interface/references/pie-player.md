# 看玩家画面决定下一步

只用本局玩家画面、HUD 和启用的游戏声。在 Windows 的 `functions.exec` 中一次加载并开局。此入口每轮用 `py` 调用已安装 UAI 的 Python 3.11+。若环境独立或使用 3.10，直接走 [SDK](pie.md#sdk存档与正式录像)。名称、目录、采样率仅开局指定。需要听声才加 `audio:true`。

```js
const b=await tools.exec_command({cmd:"py -P -X utf8 -m uai.pie_player --bridge"})
if(b.exit_code!==0){text(b.output);exit()}
store("play",b.output)
await eval(load("play"))("start",{name:"visit",archive:"tmp/visit",audio:true})
```

每次看听结果再决定。已确定的连续操作合在一次，推进到下一个选择处。以下 K 换成实际按键。

- 时长已定用 `await eval(load("play"))(["K",120],["",350])`。每组为键或组合、游戏毫秒、可选相对视角 `[dx,dy]`。组合如 `"K+L"`，段尾自动松开所列键。空键只推进时间或视角。
- 何时松开取决于反馈，用 `await eval(load("play"))({type:"input_key",key:"K",event:"pressed"},{watch:3000})`。成功暂停保留按键，下次只发变化。继续用 `await eval(load("play"))({watch:2500})` 或 `await eval(load("play"))(["",600])`。结束发 `{type:"input_key",key:"K",event:"released"}` 并留观察时间。别在定时组合里重发持续键。
- 等待时机不定可在末尾加 `{watch:上限毫秒}`。前面操作照常完成，之后遇到画面突变、运动平息或新声响可提前返回。信号不判含义，普通变化也可能触发。要精确时长用定时段。
- 默认 12 fps，返回时序选帧和末帧，`s` 为秒，`missed/failed` 为漏采和失败数。启用声音时听整段。`preview_hz` 仅指试听采样率。细节用 `await eval(load("play"))("review",{last:true})` 取原末帧，或 `{crop:[x,y,w,h]}` 取原像素区域。动态存疑回看 `{dense:true,from:0.3,to:1}`，可加 `full:true`、`original:true` 听原声或 `sound:false` 免重听。回看不推进。
- 结束 `await eval(load("play"))("close")` 确认清理。中断有待领操作用 `"resume"`，不要重放。仅其他宿主、正式录像或恢复问题查 [PIE](pie.md)。
