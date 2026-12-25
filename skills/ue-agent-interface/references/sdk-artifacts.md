# 导出和截图的文件产物

截图按回执选主图或逐帧产物，不能按下标猜主图。下例假定已确认第一个是所需产物。导出或截图返回 artifact 时，给 `materialize(destination)` 传入本次任务选定的项目相对输出名。

```python
file = result.artifacts[0].materialize(destination)
print(file.path)
```

默认复用内容一致的已有文件，不同内容自动选择带数字后缀的文件名。返回的 `file.path` 是实际落点的项目相对路径。从其他工作目录交给本机文件工具时使用 `Path(project_root) / file.path`。
确需精确路径时传 `on_conflict="error"`。保存失败只重试同一 artifact 的 `materialize`，不恢复或重跑已成功的 UE 操作。
不要提取原 locator、hash、artifact identity 或机器信封。
PIE 的操作与截图结果见 [PIE 流程](pie.md)。
