# 网格穿插定位

## 骨骼动画网格自穿插

已有[逐骨 SDK](motion-authoring.md) 的 Clip 实例 `a` 时，用 `stats,raw=motion.intersections(a)` 检查成品。默认 LOD0 全段半帧。先看 `stats["review"]`，仅列前十项且不含普通未定和轻微观察。`stats["more"]` 是未在这十项展示的条数。查 `raw["local_crossing_review"]["events"]` 复核具体事件。非空 `stats["omitted"]` 表示原始事件也有截断，需要时缩小局部窗口或调 `limit`。交线长度不代表穿入深度。`brief=True` 的骨对摘要供定位，不能把列表顺序当严重程度。预览附件未计入自交，另查与其真实表面的位置关系。

## 直接检查成品

按保存后的原生骨轨做独立检查。用 `animation.sequence.surface_intersections`，传 `sequence`、实际 `skeletal_mesh` 与渲染 `lod`。`start_frame`、`end_frame`、`step_frames` 用动画的原生帧，和 Sequence 显示帧按时间原点与采样率换算。先覆盖完整动作，再按需要细查接触和快速变化段，步长 `0.5` 覆盖整帧及半帧。单帧令起止相同。长片分批时保留跨段接缝并核对实际覆盖。检测与生成分开计时，不会自动分离或重写动画。

查看 `local_crossing_review` 下的 `events`、`omitted_locators` 和 `omitted_counts`。榜外定位提供代表帧、相关骨骼和见证三角，省略计数提示还有多少事件未展开。`above_light_extent_unresolved` 表示已证超过轻微，是否达到高优先级仍待核。需要完整证据时，用相同网格体和 LOD 缩到 `peak_frame`，增大 `event_limit`，按见证三角找到对应事件。

穿插位置要转为局部让位时，读 `crossings.events[].peak_witness.material_hint`。按见证点的主导蒙皮骨 `from_bone`、`target_bone` 选双方局部帧，在同一绑定、同一 LOD 的 `patch` 中用这两个骨和 `from_cm`、`target_cm`。这里是从两个变形三角形各自反推的参考点。不要把交线在组件空间的位置直接当成骨局部位置。检查两侧 `*_skin_share` 及读回的实际命中。可选 `direction` 指向目标侧外方的候选让位方向，使用前核对运动来向。没有可信方向就检查相邻帧。点恰好重合时，零间隙的单点让位没有分离力，按真实接触范围设 `support_cm`。`face_radius_cm` 只描述这两个三角形的尺度，长条面尤其要核实范围。保留需要的贴合关系，连同相邻时刻和其他受影响的分支一起复核。

道具交线在正式提交回执的 `motion[].native_mesh_reviews[]`。先看对象、LOD、时间和 `complete == measured == scheduled > 0`。缺测查 `unobserved_reason`。交线、包含、共面、接触分别计时刻数，同一时刻可能重计。看首末次与交线总长峰值，再用 `peak_by_bone` 里各主导骨的代表线段查具体时刻、两侧面号和局部点。不同骨的峰值可能发生在不同时刻。线长不代表穿入深度。封闭体的内外判断不能外推到开口面。没有交线也可能悬空，`avoid`、`outside` 的残差为零也可能相隔很远。保持区间同时看每个应贴合区域实际距离、相对朝向和滑移。只在保留点之外增加保护时，检查对应区域的骨轨和真实表面有没有另起穿插。

读取已保存的动画时，表面检查先收尾该序列已有的压缩任务，再按原采样顺序归并。首读和复读不同时，核对同一资产版本、网格、LOD、帧区间、步长和 `coverage.compression_ready_at_load`、`compression_ready_at_scan`。这两个字段表示压缩数据是否有效。排查耗时用 `coverage.timing_seconds.total`、`geometry_wall` 和 `coverage.geometry_lanes`。并行度受可用内存、网格规模和线程数影响，各阶段工时可能重叠。

判断画面是否受影响时，结合对应姿态和机位的[资产预览](asset-preview.md)。指令参数和判定规则见项目内 `Plugins/UeAgentInterface/docs/active/t56_animation_curve_command_migration.md`。

`adjacent_skin_folds` 分开记录原始交线和被归为接合褶皱的部分。核对 `reference_index_available`、`accepted_pair_samples` 和 `effective_length_cm`，结合局部闭合区域判断剩余事件。`overlap_volume` 有上下界，先看闭壳、可测样本与 `samples_within_error`。事件数不是穿模帧数。只查单个骨骼网格无法证明道具或另一网格无穿插。动作、物品同步和受力成立是不同结论。

涉及[抓握接触](motion-interaction.md#抓握接触的读回)或[预览附件](motion-attachment-checks.md#附件与蒙皮的间隙)时，补查实际接触面。
