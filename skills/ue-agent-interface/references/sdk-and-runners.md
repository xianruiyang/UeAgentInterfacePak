# 连续 SDK 调用

## 连续 SDK 操作与环境

在已绑定的项目根或子目录直接 `py <脚本>`。用 `with uai.connect_project() as client:` 取得客户端，在块内连续调用。`connect_project()` 返回上下文管理器，直接赋值后访问 `.asset` 等会报 `AttributeError`。默认向上发现项目，也可传项目根或 `.uproject`。缺少绑定时查[环境](sdk-environment.md)。

```python
import uai
with uai.connect_project() as client:
    result = client.asset.open(at=target).raise_for_error()
    print(result.payload["draft"], result.payload.get("warnings"))
```

示例中 `target` 为已有资产包名。只验证连接时在 `with` 内用 `print(client.probe())`。`connection_state` 是客户端本地状态，`editor.session` 需要业务参数。分片和跨脚本见[编辑与提交](hjson-workspace.md)。

按依赖连续调用，逐项检查 Result。下一步的名称和参数能从回执确定时继续，换资产或换命令不必返回模型。需要设计或视觉判断时结束本批。
普通 HJSON 修改用文件工具，批量重复生成或计算变换按需用脚本。无需为了保留句柄让脚本常驻。
可按操作时长传 `io_timeout_seconds`；超时不证明写入失败，状态不明时先核对，不能直接重放。

通常直接调 SDK 方法。动态调用 `client.execute(name, params)` 需要精确指令名，如 `query.command.search`。查用法时从 `client.query.command_search(intent).raise_for_error().payload["commands"]` 原样取名，保留点和下划线。

## Result 与文件产物

消费 `result.ok/payload/error`；失败时保留具体诊断，停止依赖失败结果的步骤。
`raise_for_error()` 只检查顶层 `ok`，不替代领域完成或清理判断。
`ok=True` 仍可能有 `payload.warnings`；结果摘要保留并检查这些警告，不能仅输出 `ok/error`。
警告不等于操作失败，不因此自动重试已经成功的写入。
完整公开 payload 按需存任务文件，在执行脚本内一次输出下一判断需要的状态、诊断和产物路径。
摘要已覆盖判断时直接消费；缺字段或出现异常再定向读原结果，不反复用全文搜索重建同一份摘要。

返回文件用[落盘](sdk-artifacts.md)，返回 `result.operation` 用[等待、关闭和恢复](sdk-operations.md)，需要项目机器收据才用[单命令 runner](sdk-environment.md#项目单命令-runner)。
