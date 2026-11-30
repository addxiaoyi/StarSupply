# War 持久安装与来源连续性 T25

更新日期为 2026-12-01，时区为 Asia/Shanghai。

War 在真实安装目录保存独立的 `war-installation.properties`。见证绑定规范真实路径、FILES/SQL 后端和实际数据库身份，再保留当前来源 UUID、正 authority revision 与 sealed checksum。来源不可替换，版本不可倒退，同版内容必须一致。缺失 authority、失去 witness 主文件、来源变化、同版重封内容、移动安装目录、切换后端或实际数据库均拒绝普通访问。尚未绑定的 selection 先独立发布并读回，之后才允许 bootstrap、格式升级或来源初始化。

SQL 使用受检 DataSource，首次验证并固定实际对象和数据库身份，每次借用连接均重新核对。数据库身份包含产品、metadata URL，并结合 SQLite `PRAGMA database_list` 的实际持久 main 路径或 MySQL catalog。连接身份或提供者变化时关闭未通过验证的连接，错误保留异常类别并清理可能含连接凭据的 JDBC 消息。现有 settlement-v2 的 SQLite 能力限制继续生效。

已绑定 SQL 的只读预检在 generic `DurablePropertiesStore` bootstrap 之前执行，核对 authority 表、metadata、正 revision 和非空权威内容，防止删表后被静默重新创建。文件路径同时检查主文件及既有耐久痕迹。source-bearing 文件拒绝通过可能重置来源 revision 的旧 SQL bootstrap 导入，跨后端迁移需要后续经过认证的版本保留协议。

首次正常读取在返回前建立完整来源。旧 source-less 权威的 schema 升级与 UUID 初始化合并在同一次独立初始化提交，保留原有领域内容及退役证据。提交在安装真实路径锁内依次完成预检、业务验证、authority 写入、精确读回与 witness 确认。读取验证或 authority 发布/确认阶段故障后普通 snapshot/save 关闭，只有显式 `load()` 成功重新读取并确认现有耐久图像后才清除故障锁存。若 authority 已提交而确认回复丢失，恢复只能确认该合法后继，业务效果沿原编号保留。

可变 draft 保留其原 `source.identity`、`state.revision`、`authority.version`、`authority.sha256` 四元 predecessor token。save 即使已为诊断刷新当前权威，也须核对调用者持有的原 token，防止把旧 draft 当作新版本授权。已有来源禁止替换或删除，原领域 CAS、永久回执和结算约束继续执行。

战场积分回调读取真实耐久后继。只有同一来源、精确的积分与原事件回执变化、对应 War 行 generation 递增及其余权威内容一致时，才允许清除待恢复积分；幂等回执要求原行与 generation 不变。另一战场写入、其他 War 内容变化或异常版本变化继续拒绝。待恢复标记与已持久积分在重启后沿原事件编号收敛。

未来结算需要的 authority commits 由 `WarSettlementFileCapacity.requiredRevisions(image)` 计算，witness 同时预留每次未来 authority 提交对应的一次 publication。当前 mutation 还须额外支付本次 witness advance，在写 authority 前拒绝耗尽该预算的 unrelated mutation。source 初始化、SQL bootstrap、升级和普通提交也先检查各自所需容量。重复读取及同版确认不会消耗 witness revision。

最终 **69 批、1,433 项、68 个套件** 通过，失败、错误和跳过均为零。最终批次以计划登记的串行分组为准。8 个生产源空目录编译为 22 个 class，19 个测试源编译为 33 个 class。全部变化源、fresh class 与最终测试 classpath 字节、累计补丁及源码清单均已核对。格式检查通过，API 基线未更新。javac 堆为 96 MiB，测试堆为 96 MiB，SerialGC、1 个处理器，本任务最终验证批次串行运行。[机器证据](../../verification/workspace-war-installation-development-20261130.json)

重型原始范围与 e2e 方法使用独立 JUnit Platform 运行器，保持完整参数及断言，堆仍为 96 MiB。其余批次使用 Maven Surefire 进程内运行，并显式加载 Mockito -javaagent。独立运行器使用 Mockito 动态自附加，相关警告保留在运行日志中。独立运行器的源、class、classpath、依赖 JAR、参数、日志与 XML 均记录字节数和 SHA256。

| 最终批次 | 日志标识 | 测试项 | 套件 |
| --- | --- | --- | --- |
| 安装记录、实际数据库及故障边界 | `war-installation-focused-02` | 208 | 5 |
| storage-suite-01 | `war-installation-storage-suite-01-01` | 10 | 1 |
| storage-suite-02 | `war-installation-storage-suite-02-01` | 7 | 1 |
| storage-suite-03 | `war-installation-storage-suite-03-01` | 2 | 1 |
| storage-suite-04 | `war-installation-storage-suite-04-01` | 2 | 1 |
| storage-suite-05 | `war-installation-storage-suite-05-01` | 2 | 1 |
| storage-suite-06 | `war-installation-storage-suite-06-01` | 2 | 1 |
| storage-suite-07 | `war-installation-storage-suite-07-01` | 10 | 1 |
| War 权威、退役及结算容量 | `war-installation-authority-02` | 194 | 7 |
| 赔款权威 | `war-installation-reparations-02` | 21 | 2 |
| 旧军限来源与持久清单 | `war-installation-source-02` | 57 | 5 |
| War 模块生命周期 | `war-installation-war-module-01` | 40 | 9 |
| mixed-foundation-method-01 | `war-installation-mixed-foundation-method-01-01` | 12 | 1 |
| mixed-foundation-method-02 | `war-installation-mixed-foundation-method-02-01` | 44 | 1 |
| mixed-foundation-method-03 | `war-installation-mixed-foundation-method-03-01` | 26 | 1 |
| mixed-foundation-method-04 | `war-installation-mixed-foundation-method-04-01` | 8 | 1 |
| mixed-foundation-method-05 | `war-installation-mixed-foundation-method-05-01` | 8 | 1 |
| mixed-foundation-method-06 | `war-installation-mixed-foundation-method-06-01` | 8 | 1 |
| mixed-foundation-method-07 | `war-installation-mixed-foundation-method-07-01` | 2 | 1 |
| mixed-foundation-method-08 | `war-installation-mixed-foundation-method-08-01` | 8 | 1 |
| mixed-foundation-method-09 | `war-installation-mixed-foundation-method-09-01` | 6 | 1 |
| mixed-foundation-method-10 | `war-installation-mixed-foundation-method-10-01` | 3 | 1 |
| mixed-foundation-method-11 | `war-installation-mixed-foundation-method-11-01` | 1 | 1 |
| mixed-foundation-method-12 | `war-installation-method12-standalone-01` | 2 | 1 |
| mixed-territory | `war-installation-mixed-territory-01` | 80 | 1 |
| military-coordinator | `war-installation-military-coordinator-01` | 64 | 1 |
| military-lift | `war-installation-military-lift-01` | 24 | 1 |
| military-receivers | `war-installation-military-receivers-01` | 27 | 1 |
| cuboid-production | `war-installation-cuboid-production-01` | 69 | 1 |
| foundation-production | `war-installation-foundation-production-01` | 77 | 1 |
| treaty-suite-01 | `war-installation-treaty-suite-01-01` | 24 | 1 |
| treaty-suite-02 | `war-installation-treaty-suite-02-01` | 17 | 1 |
| treaty-suite-03 | `war-installation-treaty-suite-03-01` | 16 | 1 |
| treaty-suite-04 | `war-installation-treaty-suite-04-01` | 28 | 1 |
| treaty-suite-05 | `war-installation-treaty-suite-05-01` | 3 | 1 |
| treaty-suite-06 | `war-installation-treaty-suite-06-01` | 14 | 1 |
| treaty-suite-07 | `war-installation-treaty-suite-07-01` | 42 | 1 |
| treaty-e2e-method-01 | `war-installation-treaty-e2e-method-01-standalone-01` | 2 | 1 |
| treaty-e2e-method-02 | `war-installation-treaty-e2e-method-02-standalone-01` | 24 | 1 |
| treaty-e2e-method-03 | `war-installation-treaty-e2e-method-03-standalone-01` | 2 | 1 |
| treaty-e2e-method-04 | `war-installation-treaty-e2e-method-04-standalone-01` | 2 | 1 |
| treaty-e2e-method-05 | `war-installation-treaty-e2e-method-05-standalone-01` | 2 | 1 |
| treaty-e2e-method-06 | `war-installation-treaty-e2e-method-06-standalone-01` | 6 | 1 |
| treaty-e2e-method-07 | `war-installation-treaty-e2e-method-07-standalone-01` | 2 | 1 |
| treaty-e2e-method-08 | `war-installation-treaty-e2e-method-08-standalone-01` | 4 | 1 |
| treaty-e2e-method-09 | `war-installation-treaty-e2e-method-09-standalone-01` | 2 | 1 |
| treaty-e2e-method-10 | `war-installation-treaty-e2e-method-10-standalone-01` | 2 | 1 |
| treaty-e2e-method-11 | `war-installation-treaty-e2e-method-11-standalone-01` | 2 | 1 |
| treaty-e2e-method-12 | `war-installation-treaty-e2e-method-12-standalone-01` | 4 | 1 |
| treaty-e2e-method-13 | `war-installation-treaty-e2e-method-13-standalone-01` | 4 | 1 |
| treaty-e2e-method-14 | `war-installation-treaty-e2e-method-14-standalone-01` | 4 | 1 |
| war-runtime-suite-01 | `war-installation-war-runtime-suite-01-01` | 2 | 1 |
| war-runtime-suite-03 | `war-installation-war-runtime-suite-03-01` | 7 | 1 |
| war-runtime-suite-04 | `war-installation-war-runtime-suite-04-01` | 2 | 1 |
| war-runtime-suite-05 | `war-installation-war-runtime-suite-05-01` | 6 | 1 |
| war-runtime-suite-06 | `war-installation-war-runtime-suite-06-01` | 3 | 1 |
| war-runtime-suite-07 | `war-installation-war-runtime-suite-07-01` | 5 | 1 |
| war-runtime-suite-08 | `war-installation-war-runtime-suite-08-01` | 1 | 1 |
| army-legacy-suite-01 | `war-installation-army-legacy-suite-01-01` | 14 | 1 |
| army-legacy-suite-02 | `war-installation-army-legacy-suite-02-01` | 9 | 1 |
| army-legacy-suite-03 | `war-installation-army-legacy-suite-03-01` | 16 | 1 |
| army-legacy-suite-04 | `war-installation-army-legacy-suite-04-01` | 14 | 1 |
| army-legacy-suite-05 | `war-installation-army-legacy-suite-05-01` | 1 | 1 |
| joint-suite-01 | `war-installation-joint-suite-01-01` | 2 | 1 |
| joint-suite-02 | `war-installation-joint-suite-02-01` | 2 | 1 |
| joint-suite-03 | `war-installation-joint-suite-03-01` | 20 | 1 |
| joint-suite-04 | `war-installation-joint-suite-04-01` | 96 | 1 |
| joint-suite-05 | `war-installation-joint-suite-05-01` | 2 | 1 |
| 公开 API | `war-installation-api-01` | 1 | 1 |

专项使用真实文件与 SQLite，覆盖 selection 先发布、首次来源绑定、重启、路径与后端更换、同一 DataSource 指向其他数据库、每次借用连接复验、绑定 SQL 丢表及损坏 marker、同版不同 checksum、authority 或 witness 缺失、提交后丢回复、显式 load 恢复、旧 draft 与 revision 容量边界。Bukkit、scheduler 和模块生命周期依赖使用替身。并发实例测试发生在同一 JVM 中。

既有 `WarStateStorageTreatySnapshotTest` 与 `WarOutcomeCommitFailureTest` 均是标注 `@Disabled` 的空类，没有执行用例和 XML，已从本轮最终选择器移除，两者均未提供本轮执行覆盖，其旧接口覆盖仍待补齐。

计划中被替代、失败或中断的测试及编译轮次均保留，以下轮次全部排除在最终通过数量之外。失败轮次的隔离 XML 与原日志路径、字节数和 SHA256 见机器证据。没有完整最终汇总的进程不计为通过。

| 排除轮次 | 原因 | 保留证据 |
| --- | --- | --- |
| `war-installation-focused-01` | Windows short TEMP path did not match canonical witness mock; canonical fixtures and exactly-once injection verification added. | 5 份 XML，失败 6、错误 0、跳过 0，该轮没有完整最终汇总 |
| `war-installation-storage-01` | Existing explicit-load recovery fixtures adapted; Battlefield score callback exposed a legitimate successor self-conflict requiring a production fix. Empty disabled WarStateStorageTreatySnapshotTest supplied no executed coverage. | 7 份 XML，失败 1、错误 6、跳过 0，该轮没有完整最终汇总 |
| `war-installation-authority-01` | Existing explicit-load recovery, earlier preflight diagnostics and stale-object assertions adapted; legacy bootstrap fixture changed to an independently source-less sealed authority. | 7 份 XML，失败 5、错误 3、跳过 0，该轮没有完整最终汇总 |
| `war-installation-reparations-01` | Missing-authority protection now rejects in preflight before generic snapshot loading; outer diagnostic assertions updated without changing rejection. | 2 份 XML，失败 2、错误 0、跳过 0，该轮没有完整最终汇总 |
| `war-installation-storage-02` | JVM native commit exhaustion failed to map 65536 bytes of metaspace before the remaining storage suites. Partial XMLs retained, no passing credit. A separate StarChronicle-audit JVM was concurrently present and is outside this task. Rerun each storage suite in its own serial JVM. | 5 份 XML，失败 0、错误 0、跳过 0，该轮没有完整最终汇总 |
| `war-installation-source-01` | LegacyMilitaryInventory recovery fixture still expected automatic recovery after invalid backend selection. T25 requires persistent failure latch until successful explicit reload; one fixture error, no test credit. | 5 份 XML，失败 0、错误 1、跳过 0，该轮没有完整最终汇总 |
| `war-installation-mixed-foundation-method-12-01` | Maven in-process JVM exhausted its 96 MiB Java heap during durable Properties readback. No completed test XML was produced. The unchanged maximum 256-coordinate method and both FILES/SQLite invocations are rerun in a separately recorded standalone JUnit JVM with the same 96 MiB heap. | 原日志，最终 XML 由后轮报告替代或该轮未形成完整报告 |
| `war-installation-treaty-01` | Three pre-existing database-failure fixtures expected diagnostics from before installation identity preflight. Later the combined suite JVM exhausted its 96 MiB heap in Mockito/ByteBuddy. All partial results are excluded. Preserve explicit-reload latch assertions and rerun each suite in a separate serial 96 MiB JVM. | 7 份 XML，失败 3、错误 0、跳过 0，该轮没有完整最终汇总 |
| `war-installation-treaty-suite-08-01` | A single-suite Maven in-process JVM exhausted its 96 MiB Java heap in the parameterized-test provider. No complete suite XML was produced. All 14 unchanged methods and all original backend/boundary arguments are rerun in separately recorded serial 96 MiB standalone JUnit JVMs. | 原日志，最终 XML 由后轮报告替代或该轮未形成完整报告 |
| `war-installation-war-runtime-suite-02-01` | WarOutcomeCommitFailureTest is an existing @Disabled empty class. Maven reported zero tests and produced no XML. This attempt supplies no executed coverage and is removed from the final selectors. | 原日志，最终 XML 由后轮报告替代或该轮未形成完整报告 |
| `war-installation-main-01` | Superseded by final production fixes and fresh full changed-source compilation. | 编译日志保留 |
| `war-installation-test-01` | Superseded by recovery and canonical-path fixture fixes plus new successor regressions. | 编译日志保留 |
| `war-installation-main-02` | Superseded while closing battlefield compare/save concurrency and legacy zero-generation replay edge cases found in independent static review. | 编译日志保留 |
| `war-installation-main-03` | Superseded while closing post-commit and constructor/reload observation windows found by continued battlefield concurrency review. | 编译日志保留 |
| `war-installation-test-02` | Superseded by explicit-load latch assertions in the remaining legacy inventory recovery fixture. | 编译日志保留 |
| `war-installation-test-03` | Superseded by the remaining three treaty database-failure fixtures, using real SQLite identity metadata and exact DDL/read faults. | 编译日志保留 |
| `war-installation-format-05` | JVM native startup EXCEPTION_ACCESS_VIOLATION in jimage.dll before Maven/format execution. No passing formatting or test credit. | 格式日志及 JVM 原生崩溃诊断保留 |

验证期间发现 `PaidWarDeclaration.java` 意外变为零字节，写入原因尚未确定。原零字节文件及其记录的文件修改时间已留存，从 T24 已确认 replay tree 精确恢复 12,125 字节，SHA256 为 `1b33055a0b1e0740b02c2ecc64aef72dddb0f377fa5bef26f59c5a71784136f2`，与前一检查点源码清单一致。恢复后重新核对全部生产源，T25 预期变化之外没有其他差异。最终补丁、源码清单及格式检查使用恢复后的内容。


累计补丁 `war-installation-20261130.patch` 为 5,623,988 字节、470 个文件 diff，SHA256 为 `02918e42ae1abb97cee2307715928d3014e7e4461ca1c2e6c77330b1da6e7209`。固定基点为 `9e380d62fd94cdc54f6f703ea09e14f575660f18`。独立索引正反应用通过，全部 3,934 个 src、API 基线与 pom.xml 的规范字节一致。本累计补丁替换此前累计补丁，使用时不得叠加。

见证在 authority 耐久读回之后确认，没有 write-ahead 保证。authority 与全部 witness 主文件及其耐久旁文件同步回退仍无法检测。第一次绑定前已经丢失的历史无法重建，独立外部防回退锚点及经过认证的跨后端迁移仍待完成。MySQL 身份分支未经过真实 MySQL 服务器验收，SQL 多进程行为也未验证。

全部阶段继续进行。不完整旧军限证据的人工 REVIEW、权限化旧军限解除、历史 UUID-only 裁军、攻城来源与接收器、租赁/赔款/贡纳/贷款资金、海军运输与港口、伤兵返还、学说、预算结转与取消、其他模块权限/线程/启停审计及归档仍待完成。全仓干净 Core 构建、最终完整 Core＋Supply 回归与新 JAR/review ZIP 仍待完成。Paper/Folia 启动、游戏内及客户端验收继续按用户选择保留待验。本轮未启动服务器，未修改世界或玩家存档。
