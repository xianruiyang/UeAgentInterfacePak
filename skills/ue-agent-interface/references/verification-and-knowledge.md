# 验证与知识

## 按实际缺口补证据

按目标核对实际对象、版本和结果。入口已完成的编译、持久化和独立读回直接用。缺字段才定向查，确需完整状态才重新导出。失败先核实阶段及合同，停止依赖该结果的操作。重开前后按稳定身份对应，标识、计数与拓扑精确比。位姿、范围等浮点量报告最大差和单位，按任务精度及数据精度判断。别用路径相同推断不同时刻内容相同。

- [资产提交](hjson-workspace.md#资产编辑)看 `readback[].result.compile_status`。单独执行 `niagara.compile_refresh_settle` 看 `payload["compile_status"]`。保存成功、validation.is_valid 或定义资产有效不能证明使用者编译已通过。
- 原生问题用 `c.content_graph.diagnostics(target=资产路径)`。kind=diagnostic 才是问题，coverage.sources 看 owner/context/status。observed 只证明读到原生状态。查询不触发编译或运行。保留日志不证明当前图已执行。不可用、未完成、过期或不适用不当成功。
- 材质 pending 看 material_compile。UE 5.9 editor_preview 若为 unapplied_editor_changes_preserved 或 refresh_unconfirmed，保留编辑器改动，另核实预览。Niagara 原生修复以诊断中的发射器名、消息及 fix 描述唯一匹配 `stack_issue_fix` 的 emitter_handle_id/issue_id/fix_id。
- 运行验证遵守 [PIE 启动边界](../SKILL.md#共用边界)。

## 运行与视觉任务

按交付物选择[资产预览](asset-preview.md)、[场景取景](scene-view.md)或[运行时 PIE](pie.md)。场景按[成品验收](../../ue-essential-knowledge/references/07-world-level-rendering/scene-visual-design.md#成品验收)亲自看最终画面，复刻需同原图对照。
视觉结论必须来自实际打开并查看的目标画面。capture完成、文件存在或结果中的`verified`等状态，
只证明对应工具合同，不证明模型看过或判断过画面；导入、编译成功也只说明相应处理完成。
无法辨认目标的黑图、遮挡、尺度不足、镜头在实体内或近墙裁切等画面，不能计为所问关系通过。
只为未看清的关系补合适视角或读回；异常黑面本身仍须区分几何、法线、遮挡与照明，不能直接用补光掩盖。
动态目标优先用宿主视频理解 `get_metadata → video_view` 看原速成片，涉及声音时听实际对应音轨。对照同一事件前后，异常处再加密或取原图。覆盖不足时说明缺口，单张静帧、播放状态或对象可见不能证明运动与连续性。
采样选择和实际时间判读见[预览截图与时间轴](preview-capture.md)。动画交付必须按[动画成品验收](../../ue-essential-knowledge/references/06-animation-controlrig/index.md#动画成品验收)亲自原速看完最终版本。数值达标不能推翻可见的动作错误。
画面无法区分目标资源与原生默认回退时，只补关键绑定的公开读回；对象可见不证明指定资源已正确生效。
验收对应最终交付版本；后续修改只补受影响证据：几何变化可能影响通行，单纯照明变化只补视觉。
旧画面和旧报告可证明历史状态，未变的关系可复用；不能凭旧状态为当前已变化的关系签发通过。
运行调试的修正与复验仍限于用户已明确的范围；已有结果满足目标时不为假想余量继续调参。
按本轮声明范围收尾，将必要读回、会话关闭、展示与有证据边界的摘要连续完成；
本轮不执行的验证明确保留，不以“少测”推导全通过。不影响交付的相邻问题另列，不扩成新的验收步骤。

动画按当前问题选[全骨运动](motion-readback.md#保存后的全骨运动检查)、[网格自交](motion-checks.md)或[抓握接触](motion-interaction.md#抓握接触的读回)。

## 知识来源

只有缺少会影响当前判断的知识时才补读：

- [ue-essential-knowledge](../../ue-essential-knowledge/SKILL.md) 提供 UE 关键基础知识、关卡设计原理与跨系统关系，不维护 UAI 操作流程。
- 选装 `ue-kb` 后，可用[版本资料与来源检索](https://github.com/xianruiyang/UeAgentInterfacePak/blob/v2026.12.31/skills/ue-kb/SKILL.md)。按所加载的知识包定位 manifest，检索运行时交给当前有效的 `kbcli-knowledge-base`，重要结论由 fetch 原文支撑。历史教程的固定轮次、制作顺序、阈值和检查清单是参考方法，不自动成为当前任务要求。
- Niagara 需要[效果拆解与选材原则](../../ue-essential-knowledge/references/05-niagara-vfx/index.md#通用原则)、[可选专题与版本来源](https://github.com/xianruiyang/UeAgentInterfacePak/blob/v2026.12.31/skills/ue-kb/references/Supplemental/Niagara/niagara.md)或 [B+ 教程拆解](../knowledge/niagara-bplus/SKILL.md)时按缺口选读。当前工程的[选材、改值和观察](hjson-graphs.md#niagara-选材与返修)以实际对象为准。
- 当前命令、字段和工作区操作由本 skill 及 Plugin/CMD 的正式合同说明；当前项目状态由公开 UAI 结果说明。

不因是 UE 任务就默认读取全部索引或教程。知识资料不能替代当前 UAI readback，UAI 结果也不替代版本事实查证。
具体任务的预热、计时与验收范围由该任务合同决定，本 skill 不另定测试时限或准备清单。
