# HJSON 资产编辑

<a id="导出"></a>

## 资产编辑

已知目标和原值时，用一次 `py` 定位、核对、改值、提交并重读。仅在歧义或结构不明时分步，输出有关的键、类型、值和来源，沿用草稿目录。避免整段打印、截断大对象或反复 `open/find`。

```python
import uai
with uai.connect_project() as c:
    o = c.asset.open(at=asset).raise_for_error()
    r = c.asset.find(at=o, text=name).raise_for_error().payload
    [hit] = r["items"]   # 确认无下一页。重名时先按来源和所属范围筛选
    d = c.draft(o, hit)
    assert d.value["value"] == old
    d.value["value"] = new
    d.save()
    s = c.asset.apply([o]).raise_for_error().payload
    print(s["status"], s.get("warnings"), s.get("readback"))
    again = c.asset.open(at=asset).raise_for_error()
    after = c.draft(again, hit)
    print(after.value, after.root == d.root)
```

- `d.key` 是键路径，`d.value` 是所选值，`d.root` 是文件内容。首次定位就用 `d.matches(*相关名称)` 同看来源、绑定等键或字符串的路径和值。多文件按入口清单取 `{f:c.draft(o,f) for f in files}`，同文件一起改。`d.save()` 只写本地。重开按新清单对照各文件预期，保留文件归属。
- 重名看 `at.file/key` 和 `via`（输入名 → 上游节点键），再核对实际连线。限定类型用 `where={"kind":"pin"}` 或 actor、node、field 等。空页看 `miss`，`unexamined` 表示未查明。
- 继续查用 `at=hit`，自选用 `at={"root":o.payload["draft"],"file":file,"key":keys}`。空数组指文件根。类型不清才查 `want="rules"`。保留原键和已有布局，删除写 `{$delete:true}`。省略、null、空列表、恢复继承含义不同。
- 跨脚本用 `c.draft(目录,hit)` 和 `c.asset.apply([目录])`，目录可相对工程。省略 hit 读入口，传文件名则相对草稿。手工编辑用 `c.draft_file(o,hit)`。只检查用 `mode="check"`。预览用 `scope="preview"`，两者用 `scope="both"`。
- 按包看 `readback`，both 看 `content`。原生 `observed` 最多三项。图看 `graphs[文件名]` 的 `nodes/links` 数量及 `same_ids`（全图节点键与 GUID 是否保持），端点核对重读内容。条件值看 `effects`。编译看 `result.compile_status` 为 `up_to_date` 或 `up_to_date_with_warnings`。缺字段不能当通过。

<a id="新增内容"></a>
<a id="导入"></a>

[新建与定位](hjson-create.md#新建与定位) · [原生诊断](verification-and-knowledge.md) · [查值、冲突或部分提交](hjson-recovery.md)

## 逐骨制作

[动作源与原生骨轨](motion-hjson.md)
