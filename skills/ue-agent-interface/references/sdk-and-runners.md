# 连续 SDK 调用

## 连续 SDK 操作与环境

工程内脚本用 `py -P tmp/job.py`（3.11+，3.10 或同目录导入省 -P）。现场按需查 `c.world.summary()`、`c.editor.open_assets()`、`c.editor.dirty_resources()`。已有业务调用无需探活。外部制图脚本按其依赖选择环境，SDK 不自带 Pillow。

```python
import uai
with uai.connect_project() as c:
    w = c.work("tmp/session")
    o = w.open(package, save="asset")  # 新建传 package, 类名, 输入字典
    d = c.draft(o)                    # 可再传文件名或命中行
    # 编辑 d.root，同文件合并修改
    d.save()                          # 仅本地
    print(uai.brief(w.check(c.asset.apply([o]))))
```

**取结构直接 `print(uai.brief(d))`，不要先打印整份文件**。同处新增用 `rows=w.addable(o,集合,名称列表,file=文件名)`。按序核对 entry、needs、choose。用 `d=c.draft(o,row)`，同文件复用，`d.add(row,键,properties={组:{字段:值}},values={引脚:值},links={输入:(源键,输出)})`。唯一归属可省 file。字段不明只查 `w.rules(o,键路径或路径列表,file=文件名)`。候选和规则直接传 `uai.brief`。

用 Codex 时把执行、收尾、打开产物放在同一个 `functions.exec`。首次保存下面的 run，后续复用。末步运行目标脚本，images 只传本次要看的新图绝对路径。

```js
// @exec: {"yield_time_ms":120000}
async function run(cmd, images=[]) {
  let r=await tools.exec_command({cmd,yield_time_ms:30000})
  while(r.session_id){
    if(r.output) text([r.session_id,r.output])
    r=await tools.write_stdin({session_id:r.session_id,chars:"",yield_time_ms:90000})
  }
  text([r.exit_code,r.output])
  if(r.exit_code===0) for(const path of images) image((await tools.view_image({path})).image_url)
  return r
}
store("uai.run", "("+run.toString()+")")
```

## Result 与文件产物

`p=w.check(result,save="名")` 返回 payload，失败抛错。逐项看业务状态及 `w.notices`，原值在 Result 的 `ok/payload/error`。跨脚本用 `w.read("asset")["draft"]` 取目录，`w.save(名,值)` 存 JSON。按返回句柄[保存文件](sdk-artifacts.md)或[等待完成](sdk-operations.md)。超时、断连、报告落盘失败先查实际结果，复用回执恢复，勿重放写入。

## 同次续读

回合执行用 `const r=await eval(load("uai.run"))(cmd,images)`。录制、构建等仍用首行 `// @exec: {"yield_time_ms":120000}`，成功后原地接[视频查看](asset-preview.md#打开与收尾)。外层返回 cell_id 用 `functions.wait` 接原调用。进程的 session_id 由 run 收到退出。等待间隔按下一次有效判断安排，不用毫秒级提前返回、另发查询或再启动脚本。

## 按需查阅

- [环境与 runner](sdk-environment.md) · [Editor 启停](editor-lifecycle.md) · [验证与知识](verification-and-knowledge.md) · [冲突或部分提交](hjson-recovery.md)
- [导入与设置](project-and-import.md) · [Fab](fab.md) · [缩略图](asset-browser.md) · [骨轨与换手](motion-hjson.md) · [穿插](motion-checks.md#骨骼动画网格自穿插)
- [场景制作](scene-creation.md) · [阶段切换](scene-stages.md) · [视口](scene-view.md#形成目标画面) · [模拟时间与原帧](preview-capture.md) · [多片对照与离线测量](video.md)
- 多份原始结果或草稿可用 `uai.brief({"标签":r, "另一项":d})` 合看。摘要用于定位，实际检查用原结果。`c.probe()` 只返回 bool。`io_timeout_seconds` 控制通信等待。
