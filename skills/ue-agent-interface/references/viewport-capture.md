# 视口截图与成像诊断

日常场景、场景中材质和照明评价使用 `subject_ref="capture-subject:viewport:active"`；省略 `policy_id` 默认走 `viewport/v1`，取得目标 Editor 视口 backbuffer。`max_size` 只控制输出缩放。
需要指定RHI/输出尺寸时，在该策略的`parameters`同时传`render_width`和`render_height`（各1..4096）；它临时改变同一原生视口RHI尺寸，不改窗口布局或抢焦点，不对已读小截图做后置放大。结束恢复原RHI尺寸与自动/固定模式；`max_size`仍仅下采样。相机FOV保留，宽高比随渲染尺寸；内部屏幕比例/AA仍由原生渲染器决定，内部View可能小于输出，不能据输出像素宣称100%内部渲染。
该策略在后台零尺寸时自动按窗口所属单显示器工作区初始化同一原生视口；无需模型手设尺寸、重试或打开最小化窗口。显示器信息不可用时有有界降级。初始渲染尺寸来源和固定约束恢复读
`capture.viewport_initialization`；参数及默认值以 Plugin 正式合同为准，不把策略尺寸当成原窗口测量值。

## 闪烁、重面与阴影

普通原生Lit Level截图默认附带短窗闪烁测量，新增只读`capture_receipt.flicker`的强度/面积两个百分比；
“未测/无法比较”不是0，0/0也不能证明没有共面或Z-fight。需要旧单图行为用`temporal_check="off"`；
参数仅属`viewport/v1`，资产预览/显式sequence默认行为不变。详细采样条件、真实View元数据和ROI/热图留在
operation的additional artifacts，明确需要时才materialize，不默认把详细报告或额外图塞入上下文；指标不是TSR归因。
需检查静止也可能漏检的重复面时，显式用同一`viewport/v1`的`depth_probe="on"`；默认off不动相机。
它结合实际局部网格三角与约1px固定眼点往返微旋转，只多回短`depth_probe`结论/覆盖；零闪烁、未证实或局部未覆盖都不代表没有Z-fight。
几何确认不等于像素原因，像素`witness_area_pct`不等于几何面积或原闪烁面积。LOD/Nanite/材质变形与采样限制读按需附加JSON；不自动修物体或改AA/曝光。
`regions`是逐对象对的连通面区域，不是用户缺陷个数；`coverage`是已准备几何行/局部component或instance候选行，`部分未证`不能解释为完整覆盖或通过。
阴影软硬对照可显式用同一`viewport/v1`的`shadow_onepass="off"`，默认`preserve`不写渲染参数；它只临时关闭现有OnePass全局控制，按原operation生命周期撤销自有Preview-tag，不覆盖用户新写入。较高优先级非0设置准确拒绝。附加JSON的`primary_view.shadow_runtime`/`frames[]`保实际View绑定的RT全局VSM/SMRT/OnePass值，不代表逐像素灯列表或最终pass已观测；主图/默认两数不变，不据一次无差异宣称动态问题已解决。
普通Level截图的同一附加JSON还提供`primary_view.lighting_runtime`/`frames[].lighting_runtime`：真实View的最终PP/GI/曝光条件、RT-safe Lumen Allow与同Family GT质量分列。质量getter与live sg在临时覆盖下可不同；这些条件不等于私有最终GI pass或逐像素贡献，不控制质量/配置，默认模型两数不增字段。准确字段与线程/时点边界见T44。
保完整Result及recovery_name；已finish释放且SDK保存终态时，`client.operation.recover(name).receipt()`取原收据，再用`result.additional_artifacts` materialize详情，别只存payload投影而丢附件导航、也别重拍或重领旧操作。
尺寸不足或原生捕获失败时说明实际限制，不将另一渲染路径当作同一画面的替代；此策略本身不会自动转到 SceneCapture。

选择目标视口或连续取景见[场景视口](scene-view.md)，只查看资产本体见[单资产预览](asset-preview.md)。
