# 验证与知识

## 按实际缺口补证据

成功返回只证明该入口的公开合同。入口已经完成的 compile/settle、save/reload 和独立读回可直接消费，
不为了另取报告重复这些操作。HJSON 导入后的基线与完成语义见 [HJSON workspace](hjson-workspace.md)。

仅当目标要求且现有结果没有覆盖时补相应证据：缺目标字段就定向 Query，缺持久化证据才补保存/重载，
需要运行或视觉结果才执行对应观察；运行时 PIE 还须满足 [PIE 启动边界](../SKILL.md#先选择工作路径)。
现有读回不足且确需完整独立状态时才重新 export。
这不是固定检查清单；静态文件、authoring 输入或生成签名不能替代实际结果。

失败时停止依赖该结果的动作，先核对阶段、对象和实际合同；不要为通过改变目标。
证据只消费其对象、状态/版本和关系范围，不把单个消费者通过表述为全部能力完成。
场景设计约束、对象与阶段归属及公开操作由[从空间设计到UE搭建](scene-creation.md#从空间设计到ue搭建)组织；
场景专属的视口与空间查询按该页选择，本页维护通用证据边界，不另建场景检查清单。

需要原生错误/警告时用 `content_graph.diagnostics`：`kind=coverage` 说明实际读取的来源和状态，
`kind=diagnostic` 才是问题。查询不触发编译或运行；无问题条目不能消除 pending/stale/unavailable，
也不能证明尚未执行的内容已通过。按 coverage.sources 的 `owner/context/status` 判断来源：`observed` 只说明读到了该原生状态，PCG 保留的执行日志不证明当前图已执行；`not_applicable` 不代表已编译。
本次原生 compile/rebuild/refresh 完成由操作结果证明，当前快照诊断另属观察证据；不要要求定义资产具有使用者或预览实例的编译状态。已完成的操作结果可直接消费，无需另行编译或查源码确认。
Niagara emitter 的原生修复使用诊断中的 emitter 名、问题消息及 fix 描述，分别传入 `stack_issue_fix`
的 `emitter_handle_id/issue_id/fix_id`；只接受唯一匹配，不需要找隐藏身份。

## 运行与视觉任务

观察路径在入口选择；具体操作分别见[资产预览](asset-preview.md)、[场景制作](scene-creation.md)和[运行时 PIE](pie.md)。
视觉结论必须来自实际打开并查看的目标画面。capture完成、文件存在或结果中的`verified`等状态，
只证明对应工具合同，不证明模型看过或判断过画面；导入、编译成功也只说明相应处理完成。
无法辨认目标的黑图、遮挡、尺度不足、镜头在实体内或近墙裁切等画面，不能计为所问关系通过。
只为未看清的关系补合适视角或读回；异常黑面本身仍须区分几何、法线、遮挡与照明，不能直接用补光掩盖。
动态目标先原速查看相关时段，涉及声音时听实际对应音轨。对照同一事件前后，异常处再看加密时段和逐帧原图。单张静帧、播放状态或对象可见不能证明运动与连续性；
采样选择和实际时间判读见[预览截图与时间轴](preview-capture.md)。动画交付必须按[动画成品验收](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#动画成品验收)亲自原速看完最终版本。数值达标不能推翻可见的动作错误。
画面无法区分目标资源与原生默认回退时，只补关键绑定的公开读回；对象可见不证明指定资源已正确生效。
验收对应最终交付版本；后续修改只补受影响证据：几何变化可能影响通行，单纯照明变化只补视觉。
旧画面和旧报告可证明历史状态，未变的关系可复用；不能凭旧状态为当前已变化的关系签发通过。
运行调试的修正与复验仍限于用户已明确的范围；已有结果满足目标时不为假想余量继续调参。
按本轮声明范围收尾，将必要读回、会话关闭、展示与有证据边界的摘要连续完成；
本轮不执行的验证明确保留，不以“少测”推导全通过。不影响交付的相邻问题另列，不扩成新的验收步骤。

## 保存后的全骨运动检查

从实际播放的 Animation Sequence 开始。用资产包路径查 UE 上的当前版本，不传制作草稿。先看全段，再按实际骨名和秒数下钻。下面的 `sequence`、`mesh`、`bone` 取自目标资产，`begin_s` 与 `end_s` 是该序列的局部秒数。

```python
def read_motion(sequence, **options):
    args = {"where": {"motion": options}} if options else {}
    reply = client.asset.find(at=sequence, want="rules", text="motion_analysis",
                              source="ue", **args)
    reply.raise_for_error()
    return reply.payload["rule"]["motion_analysis"]

report = read_motion(sequence, skeletal_mesh=mesh)
focus = read_motion(sequence, skeletal_mesh=mesh, bones=[bone],
                    range_s=[begin_s, end_s], raw=True)
```

- 先读 `playback`、`native_hz`、`playback_bones`、`selected_bones`、缺测及实测样本。省略网格时按序列骨架检查。核对 `whole`（原生整帧）和 `half`（含半帧和窗边）。`frame` 用原生帧率，跨时钟定位用 `s`。一个显示帧可以对应多个原生键。
- `local_deg_s` 看关节相对父骨的旋转，`component_cm_s` 看网格组件空间骨原点的运动。查 `short_reversal`、`consecutive_changes`、`abrupt_slowdown`，结合 `peak_speed` 和原片事件判断是否异常。同一时刻许多下游骨一起跳时，沿父链查局部转角最先变化的骨。默认合并邻近峰，`top` 取每项 1–32 个，`raw=True` 看未合并的排名。单骨 `detail` 最多给 32 个采样，后续缩窗继续。
- 只在实际支撑窗加 `support={"bone": bone, "offset_cm": offset, "reference_s": begin_s, "normal": normal}`。按需给 `reference_bone`。锚定测得的平面原点时用 `origin_cm` 替换 `reference_s`。相对首次姿势的漂移不能证明最初已经贴合。物体轨迹不在该骨架时，另取同步道具位姿核对。
- 循环显式传 `loop_delta={}` 表示原地循环，位移循环填每轮实际的 `translation_cm`、`rotation_xyzw`。核对接缝两侧的姿态和速度。扫描反映已采样的运动，意图与视觉判断按[成品骨轨连续性](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#成品骨轨连续性)复核。穿插另查实际网格。

## 骨骼动画网格自穿插

已经用[逐骨动作 SDK](motion-authoring.md)创建本次动作时，`summary, raw = motion.intersections(a)` 直接执行同一个检测，先看摘要，按需从原始结果取见证面。

按保存后的原生骨轨做独立检查。用 `animation.sequence.surface_intersections`，传 `sequence`、实际 `skeletal_mesh` 与渲染 `lod`。`start_frame`、`end_frame`、`step_frames` 用动画的原生帧，和 Sequence 显示帧按时间原点与采样率换算。先覆盖完整动作，再按需要细查接触和快速变化段，步长 `0.5` 覆盖整帧及半帧。单帧令起止相同。长片分批时保留跨段接缝并核对实际覆盖。检测与生成分开计时，不会自动分离或重写动画。

查看 `local_crossing_review` 下的 `events`、`omitted_locators` 和 `omitted_counts`。榜外定位提供代表帧、相关骨骼和见证三角，省略计数提示还有多少事件未展开。`above_light_extent_unresolved` 表示已证超过轻微，是否达到高优先级仍待核。需要完整证据时，用相同网格体和 LOD 缩到 `peak_frame`，增大 `event_limit`，按见证三角找到对应事件。

穿插位置要转为局部让位时，读 `crossings.events[].peak_witness.material_hint`。按见证点的主导蒙皮骨 `from_bone`、`target_bone` 选双方局部帧，在同一绑定、同一 LOD 的 `patch` 中用这两个骨和 `from_cm`、`target_cm`。这里是从两个变形三角形各自反推的参考点。不要把交线在组件空间的位置直接当成骨局部位置。检查两侧 `*_skin_share` 及读回的实际命中。可选 `direction` 指向目标侧外方的候选让位方向，使用前核对运动来向。没有可信方向就检查相邻帧。点恰好重合时，零间隙的单点让位没有分离力，按真实接触范围设 `support_cm`。`face_radius_cm` 只描述这两个三角形的尺度，长条面尤其要核实范围。保留需要的贴合关系，连同相邻时刻和其他受影响的分支一起复核。

道具交线在正式提交回执的 `motion[].native_mesh_reviews[]`。先看对象、LOD、时间和 `complete == measured == scheduled > 0`。缺测查 `unobserved_reason`。交线、包含、共面、接触分别计时刻数，同一时刻可能重计。看首末次与交线总长峰值，再用 `peak_by_bone` 里各主导骨的代表线段查具体时刻、两侧面号和局部点。不同骨的峰值可能发生在不同时刻。线长不代表穿入深度。封闭体的内外判断不能外推到开口面。没有交线也可能悬空，`avoid`、`outside` 的残差为零也可能相隔很远。保持区间同时看每个应贴合区域实际距离、相对朝向和滑移。只在保留点之外增加保护时，检查对应区域的骨轨和真实表面有没有另起穿插。

读取已保存的动画时，表面检查先收尾该序列已有的压缩任务，再按原采样顺序归并。首读和复读不同时，核对同一资产版本、网格、LOD、帧区间、步长和 `coverage.compression_ready_at_load`、`compression_ready_at_scan`。这两个字段表示压缩数据是否有效。排查耗时用 `coverage.timing_seconds.total`、`geometry_wall` 和 `coverage.geometry_lanes`。并行度受可用内存、网格规模和线程数影响，各阶段工时可能重叠。

判断画面是否受影响时，结合对应姿态和机位的[资产预览](asset-preview.md)。指令参数和判定规则见项目内 `Plugins/UeAgentInterface/docs/active/t56_animation_curve_command_migration.md`。

### 抓握接触的读回

抓放动作按[逐骨制作](hjson-workspace.md#逐骨制作)保存源 Sequence 的目标、时段、相对参照、物品轨和实际需要的接触条件。提交后重开 `Animation Sequence` 的骨轨，核对变化的骨骼及要保留的分量。用实际 `skeletal_mesh` 与 `lod` 在接近、闭合、保持、释放窗口取样。`step_frames=0.5` 覆盖整帧和半帧，变化快的位置按需加密。结合骨骼分区和见证三角定位交线。按读回骨轨和目标网格测接触区间隙，同机位比较弯曲、包覆和指缝。带道具时同时核对它在同一时刻的位姿和实际表面。需要调整动作时回到对应的目标段或接触条件。

**判断服帖的顺序。** 先逐段对比双方的相对位置、朝向、哪侧先接触、是否沿来向让位和如何退出或交接。再在保存后相同的物品时刻与重建蒙皮上按参考材料区划分基部、中心、两缘和独立分支。分开报告绝对间隙带内的面积、悬空区域及过行程的点。基部只在边缘或分支先顶住而中央仍悬空时，先校准材料锚、落点和让位，加密采样只能进一步描述偏差。持稳后再比较相对漂移、物品朝向和原速片段。人形近景可从 ±1 mm 观察带开始，注明实际尺寸、覆盖区域和峰值压入。累计漂移另算。算法的防退化常数不用于画面验收。

`adjacent_skin_folds` 分开记录原始交线和被归为接合褶皱的部分。核对 `reference_index_available`、`accepted_pair_samples` 和 `effective_length_cm`，结合局部闭合区域判断剩余事件。`overlap_volume` 有上下界，先看闭壳、可测样本与 `samples_within_error`。事件数不是穿模帧数。只查单个骨骼网格无法证明道具或另一网格无穿插。动作、物品同步和受力成立是不同结论。

## 知识来源

只有缺少会影响当前判断的知识时才补读：

- [ue-essential-knowledge](../../ue-essential-knowledge/SKILL.md) 提供 UE 关键基础知识、关卡设计原理与跨系统关系，不维护 UAI 操作流程。
- [ue-kb](../../ue-kb/SKILL.md) 提供版本敏感、source-backed 资料与来源检索：按所加载的知识包定位 manifest，检索运行时交给当前有效的 `kbcli-knowledge-base`，重要结论由 fetch 原文支撑。历史教程的固定轮次、制作顺序、阈值和检查清单是参考方法，不自动成为当前任务要求。
- 当前命令、字段和工作区操作由本 skill 及 Plugin/CMD 的正式合同说明；当前项目状态由公开 UAI 结果说明。

不因是 UE 任务就默认读取全部索引或教程。知识资料不能替代当前 UAI readback，UAI 结果也不替代版本事实查证。
具体任务的预热、计时与验收范围由该任务合同决定，本 skill 不另定测试时限或准备清单。
