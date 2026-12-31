# SDK 异步操作

## 非 PIE 长任务与恢复

让 SDK 等到下一项可判断的结果。回调只处理新信息。就绪信号会立即返回，轮询周期含上次请求和回调耗时。宿主等待见[同次续读](sdk-and-runners.md#同次续读)。

常规 `asset.apply`、`world.scene_context` 直接读业务结果。新建或切换地图后，同一客户端首次依赖该地图的操作自动等待完成，单次 CLI 直接返回终态。仅单独提交地图切换且无后续读取时，用 `result.operation.finish()` 收尾。
其他返回句柄的有限操作用 `handle = result.operation`。终态信号为 `uai.command.result.v1` 用 `handle.finish_result().raise_for_error()` 取业务结果，其余用 `handle.finish(timeout=...)` 取领域收据。两者都负责释放。
持久 Editor 会话用 `handle.wait(until=...)` 等 policy 就绪信号；`asset_editor/open` 的就绪是
`payload.latest_signal.payload.phase == "active"`。检查返回结果仍未终止且已就绪，再保留 handle 交互，结束时 `handle.close()`。
`wait(until=...)` 可返回满足条件的非终态观察，也可在条件满足前返回终态收据；顶层成功不保证已就绪。
不传 `until` 时等待终态，超时或未完成停止仍按返回/异常处理。`finish()` 取得终态收据后完成释放；
`close()` 先请求取消再收尾。无需另写 `resume/release` 循环。
`receipt.ok` 只表示读取成功；业务成功看 `payload.lifecycle_status/error_code` 和领域报告，
原生收尾看 `cleanup_complete`；主动关闭持久会话的取消终态应按关闭语义判断，不要求它变成业务成功终态。
已发布 artifacts 在 operation 释放后仍可 materialize，不要求先保存文件再释放。

SDK 在发送可产生 Operation 的请求前自动保存恢复记录，响应丢失也保留原请求。
需要可读名称时，在启动调用外使用 `with client.operation.named("short-name"):`；
否则读 `handle.recovery_name`。`client.operation.pending()` 返回记录列表，核对命令后取目标记录的 `row["name"]`。
跨进程用 `client.operation.recover(name)` 恢复原操作；本地记录缺失时用 `discover()`，
确认目标后显式 `takeover(name)` 接管，旧句柄随即失效。发现本身不接管，也不重放业务。
名称对应同一项目中当前认证主体的操作，不代表不同代理之间的身份隔离。
`checkpoint(name)` 仅是可选别名；收据已保存后 `forget_checkpoint(name)` 只清理本地记录。
服务端会自行观察已启动操作并完成原生收尾，保留收据待领取；持久会话仍需显式关闭。
等待超时或断连不代表完成，保留原记录恢复。Editor 退出使用专用 runner 的外部见证。
公共 API 与失败边界见 CMD `docs/active/t32_long_running.md`。
不手工读写 continuation identity，也不把 Python 对象或终端 ID 当作恢复凭据。
公共事务错误中的事务状态、回滚结果与 `retry_safe` 决定可重试范围，不自行推断。
AssetDurable 恢复使用 `result.durable_journals` 返回的 handle 的 `inspect/reconcile`。

PIE 专用 SDK 使用同一公共生命周期，并维护父会话与流程快照。
