# HJSON 资产编辑

<a id="导出"></a>

## 资产编辑

`o=w.open(包名)` 返回草稿目录。已知目标和原值时，一次脚本定位、改值、提交、核对。类型与来源不明再定向查。

```python
items = w.check(c.asset.find(at={"root":o}, text=name))
[hit] = items["items"]  # 先确认没有续页或未查范围
d = c.draft(o, hit)
assert d.value["value"] == old
d.value["value"] = new
d.save()  # 本地文件
s = w.check(c.asset.apply([o]))
print(uai.brief(s))  # 核实下列读回和编译状态
```

- `d.key / d.value / d.root` 是路径、当前值、当前文件内容。不熟悉文件时用 `uai.brief(d)` 看当前层键与数量，`d.matches(*关键词)` 定位键和值。入口中指向 .hjson 的字符串用 `c.draft(o,文件名)` 再取。按文件分组改，同文件最后保存一次。跨脚本可传工程相对目录，即 `asset.open` 的 `payload["draft"]`。
- 续查用 `at=hit` 或 `at={"root":o,"file":文件名,"key":键列表}`，入口或归属唯一的集合可省 file，文件根用空列表。重名看 `at.file/key` 与 `via`（输入→上游），可限 `where={"kind":"pin"}` 或 actor、node、field。空页看 miss，unexamined 表示未查明。写法查 rules，保留键与布局，结构值沿用 value 内实际键。支持删除的具名集合用 `{"$delete":true}` 替换整项。省略保留。null、空列表、恢复继承和断线按字段规则处理。
- 手编路径用 `c.draft_file(o,hit)`。预检用 `mode="check"`，仅预览 `scope="preview"`，两者一起提交用 `scope="both"`。逐包看 readback，both 看 content。编译 `result.compile_status` 应为 up_to_date 或 up_to_date_with_warnings，缺失不能证明成功。
- observed 最多三项，条件值看 effects，图看 `graphs[文件名]` 的 nodes/links 数量。same_ids 仅比原键与 GUID。有 `key_changes` 就按其中的键继续。需补证据时重开核对键、类型、引脚和连线。失败看 `uai.brief(r)`，保留 saved，按 issues 改，重交修正的 restored 和未写的 not_started。状态不明先[核实](hjson-recovery.md#提交与恢复)。

<a id="新增内容"></a>
<a id="导入"></a>

[新建与定位](hjson-create.md#新建与定位) · [原生诊断](verification-and-knowledge.md) · [查值、冲突或部分提交](hjson-recovery.md)

## 逐骨制作

[动作源与原生骨轨](motion-hjson.md)
