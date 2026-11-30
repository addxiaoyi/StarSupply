# Army 旧军限持久观察与扩军准入 T24

更新日期为 2026-11-30，时区为 Asia/Shanghai。

Army schema10 的单例 `armyLegacyMilitary` 与 binary kind14 持久保存完整、已确认的 `LegacyMilitarySource.Inventory`、含纳秒的观察时间，以及每份条约首次观察到的原始证据 `origins`。首次观察独立提交，保留原 Army、付款、战斗、技能、国家关闭和原生军事记录。来源 UUID 不得替换，版本不得倒退，同版内容必须一致。后继观察保留既见条约、原条款、计划、侧记录、限制和已退役国家，首次原证据跨解除、归档和重启保留。codec 严格检查规范顺序、布尔值、数量、尾部字节、逐行及总容量。

旧军限自动采纳要求原条约同时为 `ACCEPTED` 和 `COMPLETED`。每条原军事条款均须找到确定性的原限制 UUID，国家、上限、裁军标记和 `APPLIED` 状态匹配。version1 原计划须保留原时间与 armies，纳秒计划时间按旧限制的毫秒精度核对。完整且目标集合为空的计划可采纳上限。多条军事条款缺少任一限制、额外或孤立记录、冲突、执行中断及其他不完整证据均进入 `REVIEW`。仅有历史军队 UUID 的退役目标也进入 `REVIEW`，该身份不足以确认当前 incarnation。未开始且保持空计划、无任何限制的 proposed/rejected/expired 条约不产生义务。

原生军事批次另行解码原 STATE，核对原条约 envelope 和来源状态，要求本地耐久 request、plan hash、binding 与 outcome 全部精确对应。缺失、中断或不匹配进入 `REVIEW`，原生解除仍保留原永久效果证明。配置、原生军限和采纳旧军限共同取最严格有效上限，裁军限制为零。`REVIEW` 关闭受影响国家的新承诺增长。已有超限军队完整保留，新增加的承诺数量受准入约束，历史 UUID-only 裁军未执行。

新付款在建立意图前和首次扣款前刷新完整实时来源，原已准备但未扣款的创建也须按当前上限复验。已有原编号 `APPLIED` 扣款回执继续结清精确原 Army 效果，即使来源不可用或上限已降低。原取消入口在来源故障期间仍可释放预留。创建和增援在扣款或消耗冷却前检查，观察后底层提交也验证创建、替换、技能及预留带来的承诺增长。准备前来源拒绝保留实际错误，避免返回不存在的付款恢复编号。

旧公开 `ArmyService` 构造器每次从当前 host context 和注册表取得来源，缺失时保持暂停。War 在来源注册、启用标记、同步条约恢复和最后 mirror 定时器设置均成功后，于启动尾部对待恢复 Army 尝试一次恢复。Army 恢复异常保留 War 与实时来源，管理员可显式执行 `/army recovery resume`。尾部之前的 War 设置失败不恢复 Army。`/army recovery list` 展示来源绑定、上限、现存与预留数量及 `REVIEW` 原因。

最终 **29 批、1,869 项、82 个套件** 通过，失败、错误和跳过均为零。17 个生产源空目录编译为 27 个 class，18 个测试源编译为 26 个 class。格式检查通过，API 基线未更新。javac 堆为 96 MiB，测试堆为 96 MiB，SerialGC、1 个处理器，JVM 串行运行。[机器证据](../../verification/workspace-army-legacy-development-20261130.json)

| 最终批次 | 测试项 | 套件 |
| --- | --- | --- |
| 旧军限与启动恢复 | 61 | 7 |
| Army 权威与导入 | 183 | 9 |
| 付款与战斗 | 309 | 8 |
| 技能与国家关闭 | 311 | 10 |
| 运行时与增长准入 | 133 | 11 |
| 原生军事协议 | 46 | 5 |
| 跨模块联合权威 | 120 | 4 |
| mixed-foundation-method-01 | 12 | 1 |
| mixed-foundation-method-02 | 44 | 1 |
| mixed-foundation-method-03 | 26 | 1 |
| mixed-foundation-method-04 | 8 | 1 |
| mixed-foundation-method-05 | 8 | 1 |
| mixed-foundation-method-06 | 8 | 1 |
| mixed-foundation-method-07 | 2 | 1 |
| mixed-foundation-method-08 | 8 | 1 |
| mixed-foundation-method-09 | 6 | 1 |
| mixed-foundation-method-10 | 3 | 1 |
| mixed-foundation-method-11 | 1 | 1 |
| mixed-foundation-method-12 | 2 | 1 |
| Cuboid 混合和约 | 80 | 1 |
| 军事和约协调器 | 64 | 1 |
| 军事和约解除 | 24 | 1 |
| 军事和约接收器 | 27 | 1 |
| Cuboid 生产和约 | 69 | 1 |
| Foundation 生产和约 | 77 | 1 |
| 旧军限来源与存储 | 55 | 5 |
| War 模块生命周期 | 37 | 8 |
| 和约持久恢复 | 144 | 7 |
| 公开 API | 1 | 1 |

测试覆盖真实文件与 SQLite 权威的重启、失败写入读回、首次原证据保留、来源演进与退出、原生精确证明、旧上限、超限存量、已付和未付操作、旧构造器延迟注册，以及 War 启动尾部次序和失败恢复。Bukkit、scheduler 和模块生命周期依赖使用替身。来源并发初始化为同一 JVM 中的两个实例。

新增 fixture 首轮出现 4 项失败，分别由 Mockito stubbing 中嵌套调用和启动 fixture 缺少既有 cuboid `TerritoryService` 注册引起。修正 fixture 后完成最终重跑，失败报告隔离保存在 `target/army-legacy-initial-reports/army-legacy-focused-02`。运行时与联合权威首轮合计另有 14 项旧提交计数断言失败，首次来源观察新增独立持久提交后，改为从实际操作前基线验证提交增量，继续检查失败恢复、精确重放与无补偿写入。相应失败报告隔离保存在 `target/army-legacy-initial-reports/army-legacy-runtime-01`、`target/army-legacy-initial-reports/army-legacy-joint-01`。更早成功的 `army-legacy-focused-01` 已由最终覆盖替代，其日志保留，旧 XML 已被后轮替代。上述轮次均未计入最终通过数量。

生产军事组合首轮进程在五个套件完成后、运行 `MixedFoundationTreatyProductionTest` 期间以 `-1` 退出，独立运行该套件也以 `-1` 退出，均无最终汇总。Windows 同期事件 2004 记录虚拟内存不足，Storage Service 使用约 5.6 GB 提交内存，退出原因尚未确认。原日志与首轮已完成 XML 保留。最终生产回归使用独立串行 96 MiB JVM，其中 MixedFoundation 按全部十二个测试方法拆分并分别保留 XML，跨批次按 class 和 case name 去重。同一 class 的方法批次计为一个唯一套件。两个中断轮次均未计入最终数量。

累计补丁 `army-legacy-20261130.patch` 为 5,423,194 字节、461 个文件 diff，SHA256 为 `d5d679f48c65bd119ceb0a10df19c3b1c92730c2cd3b7c2d4b9069251fbb5c81`。固定基点为 `9e380d62fd94cdc54f6f703ea09e14f575660f18`。独立索引正反应用通过，全部 3,926 个 src、API 基线与 pom.xml 的规范字节一致。本累计补丁替换此前累计补丁，使用时不得叠加。

首次持久观察只能绑定当时来源并保留此后的连续证据，此前已丢失历史的完整性仍无法证明。War 尚无独立安装见证，整体恢复 War、Army 观察及全部外部接收证据可能绕过连续性检查。现有文件转 SQL 导入可能重置共享来源版本，后端迁移连续性尚待认证。不完整或冲突旧证据的人工 `REVIEW` 处置、权限化旧军限解除和历史 UUID-only 裁军仍待完成。

全部阶段继续进行。攻城来源与接收器、租赁/赔款/贡纳/贷款资金、海军运输与港口、伤兵返还、学说、预算结转与取消、其他模块权限/线程/启停审计及归档仍待完成。全仓干净 Core 构建、最终完整 Core＋Supply 回归、SQL 多进程、真实 MySQL 和新 JAR/review ZIP 均待完成。Paper/Folia 启动、游戏内及客户端验收继续按用户选择保留待验。
