# 场景视口与取景

## 形成目标画面

制作或调整目标画面时，主动使用 Editor 场景视口及适用的公开截图入口并查看结果。多个视口并存或投影类型影响判断时，
从 `viewport.instance.list` 选择目标 world 对应的 `viewport_ref` 和 `viewport_type`，后续配置、取景与截图使用同一视口。
材质、照明、曝光和构图的判断回到 UE 基础知识；实际参数以当前对象与公开合同为准。
摆放辅助显示只回答形体、位置或遮挡问题；转入照明评价时，核对当前 Lit、曝光和后期是否仍带有该辅助设置，按任务恢复正式评价状态，不沿用临时提亮来证明场景照明。这里限制临时展示覆盖，不冻结当前授权内的正式灯光、曝光与后处理设计；设计原理由 UE 基础知识维护。无需为此固定重设全部视口参数。
临时调整视口时保留 `viewport.state_read` 的完整 `payload`，恢复时原样交给 `state_restore`，不重建字段白名单。
视口选择、配置与有效状态的区别及支持的显示标志见 CMD `docs/active/t45_viewport_graph_control.md`；参数取当前 `describe`。

静态画面可省略 `policy_id`，对 `capture-subject:viewport:active` 默认使用 `viewport/v1`；观察场景中的动态效果显式使用
`policy:image-capture:viewport-sequence/v1`，同一操作内按真实 Editor engine frame 连续采集。
两者 subject 都是 `capture-subject:viewport:active`；序列的 `frame_count` 与 `interval_frames`
按要观察的变化选择，精确参数查当前 `describe`。普通单图的 `warmup_frames` 不证明 Editor World 已持续推进。
移动取景先看原速视频，再查具体遮挡、曝光过渡和跳变。MP4 和音轨见[录制对照](video.md)。
单张输出不等于即时采集；默认时序采样、显式尺寸和冷初始化的调度以[视口截图](viewport-capture.md)及当前 T44 合同为准。尺寸来源、实际引擎帧和固定尺寸约束恢复信息见原回执，不在此维护第二份采集时序说明。

本体形态、材质或动画疑点可用[资产预览](asset-preview.md)隔离观察；实际受光、遮挡、尺度和组合关系用场景视口。按问题选择，不固定先后双轮；一幅有效画面已回答本体与组合问题时直接复用。不能确定可见表面归属时，先结合 `viewport.ray_trace` 的命中主体定位；最小化视口的显式冷尺寸用法见上述 T45 文档，采用截图回执尺寸，并区分碰撞命中与可见面的差异。目标被遮挡或裁切时先修正取景；为辨认暗部形体使用的辅助显示应说明用途。评价照明时呈现当前正式方案，不用仅为取图设置的曝光或补光掩盖问题；截图与用户画面明暗不一致时先核对同机位显示与捕获条件，不以这种差异为依据修改正式灯光。取景回执正确不等于目标可见。

角色本体预览可核实际网格、材质槽与外观。角色在场景中的受光用正式地图上出现的实例和玩家来向判断；同一场景视口的对位图能够把材质和灯位改动与遮挡区分开。玩家角色只有运行时出现时，如实保留资产预览与现场受光各自的覆盖，按[人物活动空间布光](../../ue-essential-knowledge/references/07-world-level-rendering/lighting-and-exposure.md#给人物实际活动的空间布光)选择足够的可编辑代表来向。

玩家输入、碰撞交互或游戏逻辑确需运行证据，且满足入口的授权边界时，才进入[运行时 PIE](pie.md)。
无需为静态场景制作额外建立运行时测试。

与用户前台画面对比时保留同一机位及显示状态，不为截图默认切换 Game View；它会切换 UE 的 Editor/Game 显示标志和独立widget状态，不能只当作隐藏图标。需临时切换时保存/恢复完整`state_read.payload`；旧snapshot缺失的`show_widget`/`selection_outline`表示未知，不能补false。
原生捕获可临时启用 realtime 并执行 warmup；读取回执中的实际状态与恢复结果。恢复配置不回退已经推进的曝光或渲染历史，单张 backbuffer 也不能单独证明与用户当时屏幕显示一致。
