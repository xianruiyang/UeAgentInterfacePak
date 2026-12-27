# 连续 SDK 调用

## 连续 SDK 操作与环境

项目根或子目录用 `py <脚本>`，缺少绑定查[环境](sdk-environment.md)。同一次制作共用简短入口，按任务切换目录。临时脚本宜用 `make_用途.py`，避免遮蔽 Python 模块。

```python
import uai
with uai.connect_project() as c:
    w = c.work("tmp/my_task")  # 不留回执可用 c.work()
    o = w.open(target, save="asset")  # 已有资产，返回实际草稿目录
    rows = w.addable(o, key, names, file=filename, save="parts")
    pending = [r for r in rows if "entry" not in r or r.get("needs") or r.get("choose")]
    if pending:
        print(uai.brief(pending))
    # 已确认的行在此继续 d.add、填值和连线。引脚未知时只看对应行的 uai.brief。
```

新建用 `o=w.open(新包名,类名或显示名,输入字典)`，无输入省略第三项。成员用 `w.addable(o,key,names)` 自动翻页，子文件加 `file=`。按[新建与定位](hjson-create.md#新建与定位)处理未决项。预览、特殊工厂和原始查询仍用 `c.asset`。

`p=w.check(result,save="名")` 返回公开 payload，失败抛原异常。`open/check/addable` 自动提示冲突、警告和未查范围，详见本次 `w.notices`。运行句柄与产物取原 Result。跨脚本或留证才传 `save`，同目录用 `w.read("asset")["draft"]`、`w.read("parts")`，其他 JSON 用 `w.save(名,值)`。遗忘时只定位当前目录的 `uai.<名>.json` 和入口脚本。验证看实际读回。

先列这次要决定的值。需要几种新对象时，同一脚本循环 `w.open`，各取代表项和所需字段。已知组或字段名时直接查到该层。多个对象有相同定义时复用模板，各自核实目标、可编辑性和结果。不要在查到每一层键、每个对象或每条连线后都返回。修改后只重跑受影响步骤。仅验证连接用 `c.probe()`，`connection_state` 是本地状态。

Codex 调用时，外层 cell 与里面的进程分别计时。复用下面的函数时，长任务每次调用首行都带同一 pragma。默认等待，已有独立工作才考虑提前返回。提前返回用一次长 `functions.wait`，完成前新写的 store 不可用。SDK 的 `io_timeout_seconds` 只控制通信。

```js
// @exec: {"yield_time_ms":120000}
store('ueRun', `async cmd=>{
 let r=await tools.exec_command({cmd,yield_time_ms:30000})
 while(r.session_id){
   text([r.session_id,r.output])
   r=await tools.write_stdin({session_id:r.session_id,chars:'',yield_time_ms:90000})
 }
 text([r.exit_code,r.output])
}`)
await eval(load('ueRun'))(cmd)
```

优先调 SDK 方法。`client.execute(name, params)` 用精确指令名，如 `query.command.search`。名称取自 `client.query.command_search(intent).raise_for_error().payload["commands"]`。

## Result 与文件产物

消费 `result.ok/payload/error`；失败时保留具体诊断，停止依赖失败结果的步骤。
`raise_for_error()` 只检查顶层 `ok`，不替代领域完成或清理判断。
直接用 Result 时，`ok=True` 也看 `uai.brief(result)` 中的冲突和警告。
警告不等于操作失败，不因此自动重试已经成功的写入。
完整公开 payload 按需存任务文件，在执行脚本内一次输出下一判断需要的状态、诊断和产物路径。
摘要已覆盖判断时直接消费；缺字段或出现异常再定向读原结果，不反复用全文搜索重建同一份摘要。

返回文件用[落盘](sdk-artifacts.md)，返回 `result.operation` 用[等待、关闭和恢复](sdk-operations.md)，需要项目机器收据才用[单命令 runner](sdk-environment.md#项目单命令-runner)。
