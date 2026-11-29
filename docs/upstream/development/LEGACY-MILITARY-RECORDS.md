# 旧军事限制记录保留 T21

日期：2026-11-29，Asia/Shanghai。

此前STATE加载按国家UUID保存旧军限，旧侧记录加载却按限制UUID保存；同一国家的多份历史和约可能互相覆盖，后续保存会丢失被覆盖的记录。现在统一按原限制UUID保留所有记录，查询遍历该国家的全部历史，稳定选择最严格的有效限制；已解除记录仍保存，返回视图为独立副本。

`LegacyMilitaryRecordCatalog` 校验记录字段及原和约/战败国家归属，拒绝同一快照重复ID或不同和约之间的冲突ID。STATE读取先检查原JSON的布尔、整型和完整UUID字段，避免Gson静默转换损坏字段。旧磁盘键仍是原格式 `MILITARY_<nation UUID>`，正文保留独立restriction ID；损坏侧记录或找不到原和约的孤立记录会拒绝加载，不再警告后丢弃。已有STATE优先于该和约遗留的旧侧记录。

旧记录的v2来源和原裁军证明仍需独立核对。完整旧军限迁移、Army扩军约束、启动准入与历史超限处理继续开发。

最终五批 **320项 / 22个suite** 全部通过：records 44，contracts 201，lifting 24，composition 20，persistence 31；0失败、错误、跳过。5个生产源空目录编译为18个class，3个测试源编译为3个class；8个Java格式通过，API基线未更新。96 MiB heap、SerialGC、单处理器，编译与测试严格串行。见[机器证据](../../verification/workspace-legacy-military-records-development-20261129.json)，日志与XML逐批核对，最终报告独立归档。

首次生产编译及首次测试编译遇到系统原生内存不足，日志已保留在机器证据的 `excluded_compilation_attempts` 中。生产编译缩减为改动实际依赖的类路径，系统提交余量恢复后重试通过。最终通过数只取成功批次。

专项覆盖真实文件/SQLite重复保存和重启、多份有效及已解除记录、加载顺序变化、原nation键侧记录、孤立来源、重复/冲突/外来ID、损坏字段及返回对象隔离。回归覆盖现有和约契约、权限化解除和各组合完整接受方法。Bukkit/调度器采用替身，组合完整故障矩阵、SQL多进程和真实MySQL验收继续待验。

累计补丁 `legacy-military-records-20261129.patch`：**5,228,053字节 / 447个文件diff**，SHA256：`0f1f86a1276ad01ea5734369acef49b46452bc0f1c1cd2755e2cde10c7e9e14f`。固定基点 `9e380d62fd94cdc54f6f703ea09e14f575660f18`；替代旧累计补丁，不能叠加。两个独立索引正反应用后，3,912个src及API/pom规范字节一致。

**全部阶段尚未完成。** 旧军限迁移、攻城来源/接收器、租赁/赔款/贡纳/贷款资金、海军运输/港口、伤兵回补/学说、预算取消/结转、其他模块权限/线程/生命周期及归档继续开发。Foundation见证无write-ahead保证，权威及全部见证同时恢复无法检测。全仓clean build、新JAR/review ZIP、最终Core＋Supply、SQL多进程/MySQL与用户推迟的实服/客户端验收仍开放。未启动服务器或修改世界、玩家存档。
