# HJSON 资产编辑

<a id="导出"></a>

## 资产编辑

已知目标和原值时，用一次 `py` 定位、核对、改值、提交并重读。仅在歧义或结构不明时分步，输出有关的键、类型、值和来源。跨脚本传 `w.open` 返回的目录，即 `asset.open` 结果的 `payload["draft"]`，勿猜路径后缀。单项读 `rule`，列表读 `items`，结构值沿用 `value` 内的实际键。

```python
import uai
with uai.connect_project() as c:
    w = c.work()
    o = w.open(asset)
    r = w.check(c.asset.find(at={"root":o}, text=name))
    [hit] = r["items"]   # 确认无下一页。重名时先按来源和所属范围筛选
    d = c.draft(o, hit)
    assert d.value["value"] == old
    d.value["value"] = new
    d.save()
    s = w.check(c.asset.apply([o]))
    print(uai.brief(s))  # 状态、编译和警告。需要核对的值从 s 或重开结果取
    again = w.open(asset)
    after = c.draft(again, hit)
    print(after.value, after.root == d.root)
```

- `d.key`、`d.value`、`d.root` 分别是路径、所选值、文件内容。`d.matches(*相关名称)` 同查键和字符串。按文件分组改，`d.save()` 只写本地，重开按清单比对。
- 重名看 `at.file/key` 和 `via`（输入名 → 上游键）。用 `where={"kind":"pin"}` 或 actor、node、field。空页看 `miss`，`unexamined` 表示未查明。
- 继续查用 `at=hit` 或 `at={"root":o,"key":keys}`，子文件加 `file`，空数组指文件根。跨脚本可用草稿目录或包名查入口。类型不明查 `want="rules"`。保留原键和布局。删除用 `{$delete:true}`，区分省略、null、空列表和恢复继承。
- `c.draft(目录,hit)` 和 `c.asset.apply([目录])` 接受工程相对目录。省略 hit 读入口，文件名相对草稿。手工编辑用 `c.draft_file(o,hit)`。预检用 `mode="check"`，预览用 `scope="preview"`，两者用 `scope="both"`。
- 逐包看 `readback`，both 看 `content`。`observed` 最多三项，`graphs[文件名]` 看 `nodes/links` 数量。`same_ids` 只比原图键和 GUID。新增节点重开后按类型、引脚或连线确认实际键，临时键可能已指向别的节点。条件值看 `effects`。`result.compile_status` 应为 `up_to_date` 或 `up_to_date_with_warnings`，缺字段不算通过。

批量写入报错时先看 `uai.brief(r)`。保留 `saved`，按 `issues` 改现有草稿，重交修正过的 `restored` 和待写的 `not_started`。未知状态先[核实](hjson-recovery.md#提交与恢复)。不要重跑新增步骤。

<a id="新增内容"></a>
<a id="导入"></a>

[新建与定位](hjson-create.md#新建与定位) · [原生诊断](verification-and-knowledge.md) · [查值、冲突或部分提交](hjson-recovery.md)

## 逐骨制作

[动作源与原生骨轨](motion-hjson.md)
