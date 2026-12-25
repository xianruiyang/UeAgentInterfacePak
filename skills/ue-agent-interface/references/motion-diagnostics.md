# 逐骨草稿预览与分步诊断

**先找出误差从哪一步开始。** 用 `asset.find(at=绑定或具体骨的位置,want="rules",text="motion_analysis",source="draft")` 查原键突变、折返、静止段与刚性、保留轨覆盖。局部可加 `where={"frame":显示帧}`。先把原片帧号换成当前 Sequence 显示帧。`roles.active_actions` 是该骨锚点的目标，`component_spans` 是局部关节分量的随动或保留规则，两者可同时生效。沿返回的源键定位，先纠正错误的过点与时刻。静态链长估计、关节余量和未捕获的 `keep` 均不能单独证明不可达。 `where={"view":"intent","frame":显示帧}` 可直接在目标位置读取分组后每个成员的所求值、单位、源键和授权。此时尚未模拟。

**先查实际求值路径。** 草稿预览读 `bone_preview_coverage` 各绑定的 `motion_solver`，提交读 `readback[].result.motion[].motion_solver`。普通逐骨稿应为 `formula`。`surface_relations` 是独立的表面关系路径，`archived_physics` 表示请求进入已封存的整段动力学。遇到后两者先核对本批次参与的所有绑定、场景和关系。单看 `auto_avoidance:false` 不能推断路径。

改动后用指定草稿与帧做 Sequence capture。`asset.apply(mode="check")` 可能实际求解整窗，确认需要整窗校验时再用，日常查键与局部预览无需先跑它。在回执的 `bone_preview_coverage` 对比 `support_start_s`、`support_end_s` 和原始窗，再核 `native_keys`、`witnesses`、`compressed_times`、`unmeasured_surfaces`。改变关键姿势后同看相邻切线、支撑切换和受影响的参照链。`reused_playback_pairs` 指已验证可复用的播放观测对，不能当作删掉的求解帧。`formal:false` 的局部预览仅供编辑。`bone_preview.clips[].solve_ms` 只计该片段求解，另计整次预览和提交至保存重开的时间。控制、随动和接触共用骨链时，一起复核交接前后。若预览与目标偏离，按骨、时刻和参照调整相应目标或接触，保留原草稿与诊断以区分求解、写入和重开问题。 对同一草稿使用返回的绝对路径。`capture.image_execute` 返回异步操作时按 `operation.finish()` 读取生命周期，校验 `native_exited_success` 与 `cleanup_complete`。提交和重开分开计时。独立碰撞检查另计时间。

用独立草稿缩短求解范围时，按合并后的数据检查每条主动时段、动作、接触和随动区间是否落在对应的上级范围内。短窗保留的旧条目裁到有效交集，短窗不用的旧条目显式删除。省略旧条目会继续继承其范围。

## 定位首次偏差

预览读 `bone_motion_analysis`，提交后读 `readback[].result.motion[]`。先看 `motion_analysis` 中相应单位下的 `matched_loss`。核对 `native_points / points` 和键覆盖，按 `worst_native` 找实测最差采样，按 `worst_author_key` 找最差主动键。二者重合时看 `worst_author_key_at_native_peak`。沿同份回执的 `source_id` 定位动作，统一骨、时刻、参照及轴。不要拿不同峰值相减。

在同一行依次看 `key_to_plan`（键到计划）、`sequence_error`（已有底轨偏离计划）、`candidate_error` 和 `native_error`（求解候选和实际播放各自偏离计划）、`candidate_to_native`（回写前后直接差）。候选已经偏了就查求解和意图之间的取舍。只有回写后才偏时查插值、压缩和合并。两侧 `*_chord_per_s` 用来定位反向或急停。`largest_retained_increase` 给出同目标在哪两次保留版本之间退步。`context` 内的刚性、接触、限位和表面观测只能提示排查方向。缺测项保留未知。

对每个动作事件核对 `marker_groups.<组名>` 的范围是否涵盖实际建立、保持和释放。先看 `missing_s` 和 `members[].first_missing_reason`，再看 `satisfied_sides / measured_sides`、`satisfied_s`、`interrupted_s` 和 `longest_interruption`。`max_ratio` 取已观测成员的最大误差与容差之比，缺测时比值小于 1 仍不能认定整组达标。用 `worst_observed_term` 和 `at_s` 查共同失败时刻。短促事件还须核对采样实际落点和相邻半帧。未同时满足要回到失败时刻处理，不能只凭写入成功、最小间距或个别成员达标就沿用该段。诊断保持软反馈，制作验收按用户要求和实际画面判断。

组内有同一参照下的直接父子骨位置目标时，读 `fixed_links[]` 的 `parent`、`child` 目标名。在 `worst_length` 及另列的 `worst_midpoint` 内对齐 `at_s`、`side`。用 `plan_length_cm` 对照同刻实播 `native_length_cm`。按该长度保持不变时，`max_ratio_floor` 大于 1 表示两个目标的容差无法同时满足，先回到目标角色重摆两端。长度误差很小而 `midpoint_error_cm` 大时，查共同参照、上游位姿和目标跟踪。两项峰值重合可只列前者。偏轴点、局部滑移等情况可能没有该项，不能据缺项判断目标可达。

在局部编辑后先对照底轨与输出的根、支撑和末端，尤其是首帧相对下一原生键的倾斜、高度和位移。出现整身突变时，定位首个变化的祖先及对应时刻。按读回的实际覆盖范围核对结果，关节越界、接触锁偏差和避碰残余分别查看。局部修正后复查相邻时刻。若目标值正确而候选已严重偏离，保留草稿、源片段和读回定位求解问题，勿仅换回根轨隐藏偏差。

两个原生键都合规时，插值和压缩仍可能偏出锁定平面。分开比较目标求值、限位内的姿势、写出的局部键和重开后的格间播放。记录时基、关节、限位、误差与对应帧，不靠放宽限位或直接改成品键处理。

## 接触诊断

用 `soft_contact_readback` 核对各指定标记的间隙、切速与释放速度。点位贴合后仍须独立检查真实网格、接触覆盖与原视角。沿用已有骨轨前和最终合片、补轨后都要查实际版本的[全骨运动](motion-readback.md#保存后的全骨运动检查)，先前的发布回执只描述当时的版本。

对 `patch` 查 `soft_contact_readback[].native.engaged` 的采样覆盖、向内或向外距离与保持期间漂移。再看 `native_engaged_patches.<组名>`。先核对 `complete` 和 `scheduled`，再核对 `worst_point_cm`、`correspondence_normal_deg`、`reversed_samples`。同一时刻各点都观测到只证明覆盖完整。缺少朝向读数不能当作零偏差。结合整帧和半帧的接触面两侧、物体运动、真实网格交线判断接近与释放，不能用一个点碰到、无遮挡单视角或一次没有交线代替整个接触。

`auto_avoidance` 省略或填 `false`。在[独立网格自穿插检测](motion-checks.md#骨骼动画网格自穿插)里选择实际保存的序列、网格与 LOD。覆盖整个交付动作，接触、极值、交接和疑似片段查相邻帧与半帧。长片可按原生帧号分批，保留边界覆盖。未测时段不能报无穿插。用见证面定位后先微调有余量的随动分量，必要时重摆主动姿势和参照；再对照原幅度、里外次序和接缝。检测只报告，不会改姿、自动贴合或阻止保存。道具和另一网格分开查。
