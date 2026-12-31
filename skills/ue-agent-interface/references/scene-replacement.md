# 场景重导与替换

## 重导关卡引用的静态网格

先在建模源对照接点、同批改动与单个合并体内部。重导回执里核准拟替换范围的单位、轴、尺度和放置变换。与预期不符时查导出和导入链，再用实物实际覆盖区核对。相邻资产同时换过，需按最终组合查接边。预检未覆盖的部分不能计作零重面。

场景代理重导已放置的 StaticMesh 时，在已授权的 `client.asset.reimport_static_mesh(source, target, options={"surface_overlap": "fragments"})` 调用中显式启用预检，并保留本次已有的导入选项。引擎在写入目标前按原生设置准备待导入 FBX 的源 LOD0，并套用每个已加载有效组件或 ISM/HISM 实例的实际世界变换。只比较有目标放置参与的近邻网格或 Landscape 瓦片；同一网格的两个放置均用新几何，单个放置内部的面不参加。

只需知道有无时用 `"exists"`，首个确认命中即可返回；定位重面用 `"fragments"`。从成功回执的 `result.payload["surface_overlap"]` 读取对象对、世界位置、面积与覆盖范围。区分同向正面积共面与近面候选；有意重叠也照实报告。预算耗尽、管线无法预测或邻居未覆盖时写明限制。此项只提供源几何证据，无需 PIE；检查结果不拦截重导，也不触发自动修面。

## 资产替换与引用承接

先从[选型与组合](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#选型与组合反馈)确定要保留的外观关系与实际接面。区分同实例换表现、改变构件数量和改变行为职责。按工作区定位旧对象、接收者与引用。单值引用指向承担该职责的对象。

同Actor换网格/材质，从 `level.hjson` 定位目标 Actor 分片，在 `actors → Actor 键 → components → 组件键 → properties → 类别` 下改 `StaticMesh` 或 `OverrideMaterials` 的 `value`，保留槽位顺序、类型声明和实例身份，不重建同名Actor、不修改共享资产冒充实例替换。按[替换与衔接](../../ue-essential-knowledge/references/07-world-level-rendering/scene-production-stages.md#替换与衔接)判断材质覆盖的保留范围，再按新网格槽位映射，只清除已失效的覆盖；pivot、尺寸、socket和碰撞差异按实际用途处理。普通静态组件的原引用继续指向同一对象；Blueprint构造可能重建组件，不能据此保证所有组件引用均保留。

一对多替换仍用同一 `actors` 集合。已知摆放且不依赖新对象引用时可合批增删；需要新组件属性或真实引用时，先提交新件，从更新后的 Actor 文件或 `asset.find` 取得实际 `file`、`key`；按目标字段的 `rules` 填引用，再合批配置并转接已知消费者。永久退出只删除明确旧键；可恢复内容按[阶段操作](scene-creation.md#阶段隐藏停用与恢复)保留停用，同时保留恢复所需的被转移引用原值。保留无关行和共享玩法，不把新旧同时存在的中间状态当作完成。

查找和转接碰撞、玩法等引用时，用默认 `asset.open(at=地图包)` 打开完整草稿。摆放用的 `scene_editing` 仅提供已声明的场景字段。精确搜索旧对象路径，按 Actor 分片和实际属性改所属的值。对已知消费者做原生定向读回，可用 `content_graph.compound` 的 `properties` 单节，在 `options` 给出 `containers`、`owners` 和 `fields`。`asset.relations` 查询磁盘资产依赖，Level 的 `relations` 单节查询成员和所属关系。跨地图、图节点、Sequence 绑定、构造逻辑和名字查找依实际消费者核对，记录未查范围。

不要假定新Actor继承旧身份或原生删除会自动重映射。缺少可用转接入口的关系，保留仍承担职责的逻辑对象并仅退出旧表现，或说明该项迁移未完成；不能为删旧件清空引用或复制玩法。Actor 挂接沿 `state.attachment.parent.at` 指向目标 Actor 的实际 `file` 和 `key`；同 Actor 的组件挂接指向该 Actor 下目标组件的实际位置。一般属性引用沿所选字段的原生填写规则处理。

`asset.apply(drafts=[draft])` 后看警告和更新分片，核对实际退出方式与引用接收者。用[原机位](scene-view.md#核对画面)看独立生效的新组合。静态碰撞、运行行为及未覆盖消费者分别说明。不为引用检查自动启动 PIE 或逐件重导全图。
