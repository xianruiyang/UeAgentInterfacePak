# 导出和截图的文件产物

截图在操作完成后用 `result.primary_artifact`，附件按回执顺序在 `result.additional_artifacts`。其他导出若没有声明主产物，按回执从 `result.artifacts` 选择。不要用下标或大小猜主图。`destination` 是项目相对文件名。

```python
file = result.primary_artifact.materialize(destination)
print(file.path)
```

默认复用内容一致的已有文件，不同内容自动选择带数字后缀的文件名。返回的 `file.path` 是实际落点的项目相对路径。从其他工作目录交给本机文件工具时使用 `Path(project_root) / file.path`。
确需精确路径时传 `on_conflict="error"`。保存失败只重试同一 artifact 的 `materialize`，不恢复或重跑已成功的 UE 操作。
不要提取原 locator、hash、artifact identity 或机器信封。
PIE 的操作与截图结果见 [PIE 流程](pie.md)。
