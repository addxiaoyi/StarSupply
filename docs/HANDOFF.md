# StarSupply 开发进度与换设备交接

更新日期为 2026-12-02。接续分支为 `codex/strategic-logistics`，仓库为 <https://github.com/addxiaoyi/StarSupply>。

换设备从 StarSupply 的 `codex/strategic-logistics` 克隆。可移植 T25 检查点提交为 `185222eabc9be7ce4878e9a402b17bd8642671df`。T26 StarCore 源码快照现已推到 StarCore 的独立 WIP 分支 `codex/t26-wip-handoff-20261202`，提交 `ce4052837d1582ade3d3853d5425482cb09e9ee5`。该快照基于 StarCore `main` 的 `f769e62799e769a18fe51305b545869a17f80cd1`，不是已验证的 T25 后继，也未完成 T26 全阶段验收。先克隆 T25 交接资料与 StarCore WIP 工作树，按 [T26 局部回归交接](upstream/development/T26-PARTIAL-HANDOFF-20261202.md) 核对后续方向。已核实的局部回归机器摘要见[这里](../verification/t26-partial-validation-20261202.json)。

新设备的 PowerShell 操作：

```powershell
git clone --branch codex/strategic-logistics https://github.com/addxiaoyi/StarSupply.git StarSupply
Set-Location StarSupply
Get-Content -Encoding UTF8 docs/HANDOFF.md
```

克隆 StarCore WIP 快照到另一个工作目录：

```powershell
git clone --branch codex/t26-wip-handoff-20261202 https://github.com/addxiaoyi/StarCore.git StarCore-T26-WIP
Set-Location StarCore-T26-WIP
git log -1 --oneline
```

不要将 T25 累计补丁直接叠加到这个 WIP 分支。两者的 Git 基点不同，继续开发前需要逐项核对和整合阶段源码。若要独立恢复 T25，使用其文档登记的固定基点和累计补丁，并放在另一个工作树。

2026-12-01 最新开发检查点为 [War 持久安装与来源连续性 T25](upstream/development/WAR-INSTALLATION.md)。War 独立持久见证绑定真实安装路径、后端、实际数据库与来源 UUID/正 revision/checksum，selection 先发布，每次借用 SQL 连接复验，已绑定 SQL 预检早于 generic bootstrap。读取验证或 authority 发布/确认故障须成功显式 load 才清除锁存，旧 draft 四元 token 与未来 authority/witness revision 预留共同保留。最终 69 批 1,433 项、68 个套件通过，8 个生产源与 19 个测试源空目录编译，470 文件累计补丁独立正反应用与全部 3,934 个 src 核对一致。[验证证据](verification/workspace-war-installation-development-20261130.json)

见证没有 write-ahead 保证，authority 与全部 witness 同步回退无法检测，跨后端迁移仍待认证。旧军限 REVIEW 人工处置、权限化旧限制解除与其余资金/玩法/模块/归档继续开发。全部阶段继续进行，新成品、全仓构建、最终组合回归、SQL 多进程/MySQL 及用户暂缓的实服/客户端验收仍待完成。

以下 T24 及更早内容记录历史检查点，已包含在 T25 累计补丁中。

2026-11-30 最新开发检查点为 [Army 旧军限持久观察与扩军准入 T24](upstream/development/ARMY-LEGACY-MILITARY.md)。schema10 持久保留完整来源和首次原证据，核验旧上限及原生精确证明，接通新扣款与承诺增长准入、原号已付款结清、旧构造器和 War 启动尾部恢复。最终 29 批 1,869 项、82 个套件通过，17 个生产源与 18 个测试源空目录编译，461 文件累计补丁独立正反应用与全部 3,926 个 src 核对一致。[验证证据](verification/workspace-army-legacy-development-20261130.json)

旧军限 `REVIEW` 人工处置、权限化旧限制解除、历史完整性、安装见证和后端迁移连续性仍开放。全部阶段继续进行，新成品、全仓构建、最终组合回归及用户暂缓的实服/客户端验收仍待完成。

以下 T23 及更早内容记录历史检查点，已包含在 T24 累计补丁中。

2026-11-29 最新开发检查点为 [旧军限来源身份与完整清单 T23](upstream/development/LEGACY-MILITARY-SOURCE.md)。通过原权威 CAS 建立来源 UUID，完整读取当前与归档军事证据，保留原计划和历史精度；War 模块注册、停用和实例复验已接通。最终六批 359 项、22 个套件通过，5 个生产源、4 个测试源空目录编译；451 文件累计补丁独立正反应用与全部 3,916 个 src 核对一致。[验证证据](verification/workspace-military-source-development-20261129.json)

旧军限仍待接入 Army 持久迁移、启动准入和已付款义务；来源历史完整性、安装见证与后端迁移连续性边界详见检查点。全部阶段继续进行，新成品、全仓构建和最终组合验证仍待完成。

以下 T22 及更早内容记录历史检查点，已包含在 T23 累计补丁中。

2026-11-29 最新开发检查点为 [条约完整重载与查询恢复 T22](upstream/development/TREATY-RELOAD.md)。完整校验后发布记录，重载失败期间查询及修改报告不可用，交错查询复验代次，管理员可用 `/war treatyrecovery reload` 恢复。最终六批 461 项、23 个测试套件通过，3 个生产源及 3 个测试源空目录编译，447 文件累计补丁正反应用与全部 3,912 个源文件核对一致。[验证证据](verification/workspace-treaty-reload-development-20261129.json)

全部阶段继续进行中。旧军限持久迁移与 Army 启动准入、攻城、资金与玩法等剩余实现仍见下方清单。新成品、全仓构建和最终组合验证仍待完成。

以下 T21 及更早内容记录历史检查点，已包含在 T22 累计补丁中。

2026-11-29 最新开发检查点为 [旧军事限制记录保留 T21](upstream/development/LEGACY-MILITARY-RECORDS.md)：按原限制UUID保留同一国家全部旧记录和已解除历史，稳定查询最严格有效限制；校验原归属、重复/冲突ID、原JSON字段和nation键侧记录，损坏或孤立旧军限拒绝加载。最终五批320项/22个suite通过，5个生产源和3个测试源空目录编译；447文件累计补丁正反应用后3,912个src及API/pom一致，见[证据](verification/workspace-legacy-military-records-development-20261129.json)。本阶段不等于旧军限迁移或Army执行。**全部阶段尚未完成。** 下一步完整旧军限迁移、攻城及其余资金/玩法/模块/归档。未构建新JAR或启动服务器；累计补丁替代旧补丁，不能叠加。

以下 T20 及更早记录为历史检查点，已包含在 T21 累计补丁中。

2026-11-29 最新开发检查点为 [军事和约权限化解除 T20](upstream/development/MILITARY-TREATY-LIFTING.md)：管理员完整UUID查询/解除入口接通，来源完整APPLIED/RELEASED向量及接收器复读后保存稳定解除回执，重试保留原编号/时间、原效果与裁军墓碑，其他军限继续生效；旧军限查询返回独立副本。最终六批1969项/133个suite通过，7个生产源和3个测试源空目录编译；444文件累计补丁正反应用后3,909个src及API/pom一致，见[证据](verification/workspace-military-treaty-lifting-development-20261129.json)。**全部阶段尚未完成。** 下一步旧军限迁移、攻城及其余资金/玩法/模块/归档。未构建新JAR或启动服务器；累计补丁替代旧补丁，不能叠加。

以下 T19 及更早记录为历史检查点，已包含在 T20 累计补丁中。

2026-11-29 最新开发检查点为 [Foundation 持久安装绑定 T19](upstream/development/FOUNDATION-CHUNK-INSTALLATION.md)：原目录/后端/实际数据库/权威UUID与最后确认版本摘要持久保存，生产host和公开持久化构造器接通；保留见证时拒绝旧库恢复、替换和同版改写，已绑定缺失不重建。最终六批945项/71个suite通过，8个生产源和22个测试源空目录编译；443文件累计补丁正反应用后3,908个src及API/pom一致，见[证据](verification/workspace-foundation-chunk-installation-development-20261129.json)。底层提交至见证确认之间无write-ahead保证，同时恢复全部见证无法检测。**全部阶段尚未完成。** 下一步权限化军限解除、攻城及其余资金/玩法/模块/归档。未构建新JAR或启动服务器；累计补丁替代旧补丁，不能叠加。

以下 T18 及更早记录为历史检查点，已包含在 T19 累计补丁中。

2026-11-28 最新开发检查点为 [Foundation、Cuboid 与军事混合和约 T18](upstream/development/FOUNDATION-CHUNK-MIXED.md)：实际协调器和命令支持三类效果全部组合及可选政治，完整原计划/共同binding先持久化，所有终态一致后确认并释放；中央精确receiver/scope校验、schema9降级拒绝、四端取消恢复和未来证明容量已接通。最终十批1922项/133个suite通过，9个生产源和40个测试源空目录编译；435文件累计补丁独立正反应用后3,902个src及API/pom一致，见[证据](verification/workspace-foundation-chunk-mixed-development-20261128.json)。**全部阶段尚未完成。** 下一步持久安装绑定、攻城及其余资金/玩法/模块/归档。未构建新JAR或启动服务器；累计补丁替代旧补丁，不能叠加。

以下 T17 及更早记录为历史检查点，已包含在 T18 累计补丁中。

2026-11-28 最新开发检查点为 [Foundation Chunk 生产和约 T17](upstream/development/FOUNDATION-CHUNK-PRODUCTION.md)：纯区块割让及区块＋政治已接通实际协调器、schema8持久批次、固定owner facade、模块注册和玩家命令；原计划/共同binding/完整终态持久保存，部分提交及取消沿原编号恢复。最终六批1036项/65个suite通过，11个生产源与40个测试源空目录编译；434文件累计补丁独立正反应用后3,901个src及API/pom一致，见[证据](verification/workspace-foundation-chunk-production-development-20261128.json)。**全部阶段尚未完成。** 下一步军事/Cuboid/Foundation混合、攻城及其余资金/玩法/模块/归档。未构建新JAR或启动服务器；累计补丁替代旧补丁，不能叠加。

以下 T16 及更早记录为历史检查点，已包含在 T17 累计补丁中。

2026-11-28 最新开发检查点为 [Foundation Chunk 条约来源证明 T16](upstream/development/FOUNDATION-CHUNK-TREATY.md)：包内接收器保存完整原 envelope、不可变 binding 与来源终态，独立 chunk 条款保留原始世界/x/z及最低剩余量；War 准入、结束和 release 接入 foundation 证明检查。文件/SQL schema5 后继与未来容量验证已完成。最终七批1994项/146个suite通过，8个生产源与19个测试源空目录编译；429文件累计补丁独立正反应用后3,898个src及API/pom一致，见[证据](verification/workspace-foundation-chunk-treaty-development-20261128.json)。**全部阶段尚未完成。** 下一步接通实际 Foundation 和约协调器、持久批次及模块/命令，再继续混合条款与其他阶段。未构建新JAR或启动服务器；累计补丁替代旧补丁，不能叠加。

以下 T15 及更早记录为历史检查点，已包含在 T16 累计补丁中。

2026-11-28 最新开发检查点为 [Foundation Chunk 原生预留 T15](upstream/development/FOUNDATION-CHUNK-RESERVATION.md)：内部原编号预留、稳定权威身份、坐标冻结、聚合最低保留量、两端退役阻塞及永久终态已实现；文件schema4与SQL同事务保存，并保留旧回执迁移和未来容量/版本空间。最终三批609项/63个suite通过，6个生产源与15个测试源空目录编译；424文件累计补丁独立正反应用后3,893个src及API/pom一致，见[证据](verification/workspace-foundation-chunk-reservation-development-20261128.json)。**全部阶段尚未完成。** 原生预留保持包内可见，下一步来源证明、实际foundation和约与攻城receiver，再继续资金/玩法/模块/归档。未构建新JAR或启动服务器；累计补丁替代旧补丁，不能叠加。

以下 T14 及更早记录为历史检查点，已包含在 T15 累计补丁中。

2026-11-28 最新开发检查点为 [军事与 Cuboid 混合和约 T14](upstream/development/MIXED-TERRITORY-TREATY.md)：生产和约及玩家入口支持军事＋割让＋可选政治条款，三份原计划/统一binding/完整终态持久保存，部分提交与取消沿原编号恢复，三端一致后才接受并释放。Army未绑定阶段增加未来证明、裁军和解除容量预留。最终八批1448项/111个suite通过，11个生产源与73个测试源空目录编译；417文件累计补丁独立正反应用后3,889个src及API/pom一致，见[证据](verification/workspace-mixed-territory-treaty-development-20261128.json)。**全部阶段尚未完成。** 接下来foundation割让、攻城receiver及其余资金/玩法/模块/归档；未构建新JAR或启动服务器。累计补丁替代旧补丁，不能叠加。

以下 T13 及更早记录为历史检查点，已包含在 T14 累计补丁中。

2026-11-28 最新开发检查点为 [Cuboid 领土割让生产接入 T13](upstream/development/CUBOID-TERRITORY-CESSION.md)：实际和约支持纯割让及割让＋政治，原计划引用、不可变binding和双终态持久保存，取消与丢回复沿原编号恢复，完整一致后接受并释放；host注册/关闭和原cuboid UUID命令已接通，保存绑定前校验未来证明容量。最终六组1305项/103个suite通过，11个生产源与66个测试源串行空目录编译；415文件累计补丁独立正反应用后3,887个src及API/pom一致，见[证据](verification/workspace-cuboid-territory-cession-development-20261128.json)。**全部阶段尚未完成。** 接下来foundation割让、攻城接收器、军事＋领土混合及其余资金/玩法/模块/归档。未构建新JAR或启动服务器。累计补丁替代旧补丁，不能叠加。

以下 T12 及更早记录为历史检查点，已包含在 T13 累计补丁中。

2026-11-28 最新开发检查点为 [Cuboid 三方真实权威联合协议 T12](upstream/development/CUBOID-TERRITORY-AUTHORITIES.md)：全局manifest与War原生步骤支持割让＋政治双接收器，完整证明复读和身份检查后准入/结束，双方一致终态后释放。真实文件/SQLite三权威覆盖十处丢回复重启、否决/取消/取代及生命周期变化。最终四批1063项/93个suite通过，3个生产源与55个测试源串行空目录编译；412文件累计补丁独立正反应用后3,884个src及API/pom一致，见[证据](verification/workspace-cuboid-territory-authorities-development-20261128.json)。**全部阶段尚未完成。** 原生协议已验证，生产批次编排、host注册及玩家割让入口尚待接线。未构建新JAR或启动服务器。累计补丁替代旧补丁，不能叠加。

以下 T11 及更早记录为历史检查点，已包含在 T12 累计补丁中。

2026-11-28 最新开发检查点为 [Cuboid 条约来源证明与绑定 T11](upstream/development/CUBOID-TERRITORY-TREATY.md)：保存完整原条款与不可变binding，复读War/外交原决定和服务身份后才同次提交来源证明与领土效果；未绑定取消封存原envelope，绑定前验证所有未来证明容量。最终三批747项/83个suite通过，7个生产源与45个测试源串行空目录编译；411文件累计补丁独立正反应用后3,883个src及API/pom一致，见[证据](verification/workspace-cuboid-territory-treaty-development-20261128.json)。**全部阶段尚未完成。** 新接收器尚未注册生产，专项War/外交来源为测试替身；下一步全局manifest、真实联合权威与生产编排。未构建新JAR或启动服务器。累计补丁替代旧补丁，不能叠加。

以下 T10 及更早记录为历史检查点，已包含在 T11 累计补丁中。

2026-11-28 最新开发检查点为 [Cuboid 批量转移与永久回执 T10](upstream/development/CUBOID-TERRITORY-TRANSFER.md)：原编号、冻结父子计划、整批所有权效果和永久终态同权威保存；预留冻结目标写入，提前取消永久封存，旧请求不复活再次转手/删除的领土；保留国家归属含义、全部未来决定和退役容量。最终三批734项/82个suite通过，8个生产源与44个测试源串行空目录编译；408文件累计补丁独立正反应用后3,880个src及API/pom一致，见[证据](verification/workspace-cuboid-territory-transfer-development-20261128.json)。**全部阶段尚未完成。** 本阶段是内部基础能力，条约/攻城来源证明与生产接收器尚未开放；继续绑定、全向量编排及foundation接收器。未构建新JAR或启动服务器。累计补丁替代全部旧补丁，不能叠加。

以下 T9 及更早记录为历史检查点，已包含在 T10 累计补丁中。

2026-11-28 最新开发检查点为 [Cuboid 间接变化与持续容器鉴权 T9](upstream/development/CUBOID-TERRITORY-INDIRECT.md)：已打开箱子的点击/拖放重新鉴权，自然生长/海绵检查完整范围，发射器与掉落方块按实际目标和原始来源检查；补实体改方块、传送门、讲台/宝库、环境破坏及无主箭保护。最终三批717项/81个suite通过，1个生产源与43个测试源串行空目录编译；405文件累计补丁独立索引正反应用后3,877个src及API/pom一致，见[证据](verification/workspace-cuboid-territory-indirect-development-20261128.json)。**全部阶段尚未完成。** 下一步领土割让/攻城接收器和资金回执；实服来源时序及未知事件变体待验，未构建新JAR或启动服务器。新累计补丁替代旧补丁，不能叠加。

以下 T8 及更早记录为历史检查点，已包含在 T9 累计补丁中。

2026-11-28 最新开发检查点为 [Cuboid 游戏事件保护与区域显示 T8](upstream/development/CUBOID-TERRITORY-GAMEPLAY.md)：生产注册坐标领土监听器，整次事件的全部位置使用同一父子快照；方块/容器/传送/实体交互/投射物/药水/爆炸等接入判权，漏斗/活塞/流体/火势跨域拒绝，Folia远程玩家不跨线程读取。区域显示使用一致父子结果，不可用不回退荒野；临时授权包含子区域generation与删除记录。最终三批706项/80个suite通过，10个生产源、42个领土/区域测试源空目录编译；404文件累计补丁独立索引正反应用后3,876个src、API/pom一致，见[证据](verification/workspace-cuboid-territory-gameplay-development-20261128.json)。**全部阶段尚未完成。** 尚需间接世界变化覆盖、领土业务receiver、资金回执和其他业务；未构建新JAR或启动实服。累计补丁替代全部旧开发补丁，不能叠加。

以下 T7 及更早段落为历史检查点，已包含在 T8 累计补丁中。

2026-11-28 最新开发检查点为 [Cuboid 生产工厂与写入入口 T7](upstream/development/CUBOID-TERRITORY-PRODUCTION.md)：稳定 host 接入父子服务与绑定模板，显式 files/sqlite 配置、管理员控制台 status/recover、不可用状态和关闭流程已接通；命令/GUI 使用前快照提交并在最终确认时重新鉴权，临时授权绑定父领土 generation。最终两批 630 项 / 59 个 suite 通过，11 个生产源及全部 34 个领土测试源空目录编译；395 文件累计补丁独立索引正反应用后 3,872 个 src、API/pom 一致，见[证据](verification/workspace-cuboid-territory-production-development-20261128.json)。**源码已接入生产工厂，但全部阶段尚未完成。** 下一步接实际 cuboid 游戏事件保护和区域显示一致读取；现有保护监听器是另一套 chunk 服务。两套领土 receiver、租赁资金和其他业务仍开放。成品仍第二十份，全仓干净构建、新 JAR 和实服待验。累计补丁替代全部旧开发补丁，不能叠加。

以下 T6 及更早段落为历史检查点，已包含在 T7 累计补丁中。

2026-11-27 最新开发检查点为 [Cuboid 固定来源与初始化绑定 T6](upstream/development/CUBOID-TERRITORY-INSTALLATION.md)：显式旧文件/SQLite来源与新文件/SQLite目标选择先保存，再绑定已确认权威 UUID；导入与提交共用已核实数据库身份的连接，禁止 SQL 空表/异常回退。文件目标可在旧库离线时恢复绑定，目标丢失/被替换不得重新导入。最终两批 615 项 / 57 个 suite 通过，3 个生产源及全部 32 个领土测试源空目录编译；386 文件累计补丁独立索引正反应用后 3,867 个 src、API/pom 一致，见[证据](verification/workspace-cuboid-territory-installation-development-20261127.json)。**组件仍未接入生产工厂，全部阶段尚未完成。** 下一步统一命令/GUI writer、模板绑定、公开配置、恢复和启停；调用者须先停止旧 writer，租赁资金及领土 receiver 仍开放。成品仍第二十份，全仓干净构建、新 JAR 和实服待验。累计补丁替代旧开发补丁，不能叠加。

以下 T5 及更早段落为历史检查点，已包含在 T6 累计补丁中。

2026-11-27 最新开发检查点为 [Cuboid 一致权限、模板与租赁边界 T5](upstream/development/CUBOID-TERRITORY-ACCESS.md)：新 cuboid 服务使用一致父子快照判权，拒绝过期/混合/不可用状态；模板可绑定持久服务，旧直接 helper 拒绝持久视图。旧租赁接受/释放不再改变永久成员，缺失经济服务不再模拟成功，终止/租客/金额准入已修复。最终两批 596 项 / 56 个 suite 通过，6 个生产源及全部 31 个领土测试源空目录编译；384 文件累计补丁独立索引正反应用后 3,865 个 src、API/pom 一致，见[证据](verification/workspace-cuboid-territory-access-development-20261127.json)。**工厂与命令/GUI尚未整体切换，全部阶段尚未完成。** 租赁普通资金操作仍缺持久回执，模板生产绑定、来源选择、恢复和启停继续接线。成品仍第二十份，全仓干净构建、新 JAR 和实服待验。累计补丁替代旧开发补丁，不能叠加。

以下 T4 及更早段落为历史检查点，已包含在 T5 累计补丁中。

2026-11-27 最新开发检查点为 [Cuboid 共享运行时与服务适配 T4](upstream/development/CUBOID-TERRITORY-RUNTIME.md)：共享完整快照实现父子区域一次提交、过期请求拒绝、成员/模板/继承/优先级持久操作；新父子服务全部公开旧 API 已适配，查询返回独立视图，save 不重建存档，clearAll 仅暂停访问。旧对象几何溢出同步修复。最终两批 578 项 / 54 个 suite 通过，9 个生产源及全部 29 个领土测试源空目录编译，378 文件累计补丁独立索引正反应用后 3,862 个 src、API/pom 一致，见[证据](verification/workspace-cuboid-territory-runtime-development-20261127.json)。**工厂尚未切换新服务，全部阶段尚未完成。** 命令/GUI/模板/租赁 writer、一致权限读取、原后端选择、恢复和启停继续接线；新运行时不自行授权玩家，兼容转移不等于和约回执。成品仍第二十份，全仓干净构建、新 JAR 和实服待验。累计补丁替代旧开发补丁，不能叠加。

以下 T3 及更早段落为历史检查点，已包含在 T4 累计补丁中。

2026-11-27 最新开发检查点为 [旧 cuboid 文件初始化与确认发布 T3](upstream/development/CUBOID-TERRITORY-BOOTSTRAP.md)：两份原文件加锁检查、活动恢复残留拒绝、被动备份摘要和明确缺失证据已接入首次初始化；新读写入口仅发布完整确认状态，失败后暂停至刷新成功，拒绝存储回调重入并永久关闭。最终两批 542 项 / 52 个 suite 通过，2 个生产源及全部 27 个领土测试源空目录编译；371 文件累计补丁独立索引正反应用后 3,857 个 src、API/pom 一致，见[证据](verification/workspace-cuboid-territory-bootstrap-development-20261127.json)。**新组件仍未注册到旧运行时，全部阶段尚未完成。** 下一步原后端选择、恢复状态、服务/命令/GUI/租赁/模板全部 writer 与启停统一迁移；旧覆盖/删除/回退问题仍待消除。成品仍第二十份，全仓干净构建、新 JAR 和实服待验。累计补丁只用于第二十份固定基点并替代旧开发补丁，不能叠加。

以下 T2 及更早段落为历史检查点，已包含在 T3 累计补丁中。

2026-11-27 最新开发检查点为 [旧 cuboid SQL 导入与脱离视图 T2](upstream/development/CUBOID-TERRITORY-MIGRATION.md)：五张旧 SQLite 表在同一事务严格导入，原 schema/行与明确出生点世界对应关系保留摘要；旧 Territory/SubRegion 视图完整保留字段和创建时间，修改视图不改变权威，世界未加载不丢原坐标。最终两批 511 项 / 50 个 suite 通过，5 个生产源及全部 25 个领土测试源空目录编译；367 文件累计补丁独立索引正反应用，3,853 个 src、API/pom 一致，见[证据](verification/workspace-cuboid-territory-migration-development-20261127.json)。**新领土权威和迁移工具仍未自动激活，全部阶段尚未完成。** 下一步原后端 bootstrap、文件恢复残留检查、恢复状态与全部 writer 迁移；旧服务覆盖/删除/回退问题仍待统一切换。成品仍第二十份，全仓干净构建、新 JAR 和实服待验。累计补丁只用于第二十份固定基点并替代旧开发补丁，不能叠加。

以下 T1 及更早段落为历史检查点，已包含在 T2 累计补丁中。

2026-11-27 最新开发检查点为 [旧 cuboid 领土权威 T1](upstream/development/CUBOID-TERRITORY-AUTHORITY.md)：新增不可变父子区域完整存档、永久删除记录、严格两文件导入及固定文件/SQLite CAS，保留出生点和原始证据；现有 NONE、子区域租客与传送权限绕过及预设空值已修复。最终两批 481 项 / 48 个 suite 通过，6 个生产源与全部 23 个领土测试源空目录编译，361 文件累计补丁独立索引正反应用后 3,849 个 src、API/pom 一致，见[证据](verification/workspace-cuboid-territory-authority-development-20261127.json)。**新权威尚未激活，全部阶段尚未完成。** 下一步严格旧 SQL 导入、原后端 bootstrap、脱离视图和全部 writer 迁移；旧服务的覆盖/删除/回退问题仍待统一切换解决。A14 军事和约仍包含在累计补丁中。成品仍第二十份，全仓干净构建、新 JAR 和实服待验。累计补丁仅用于第二十份固定基点并替代旧开发补丁，不能叠加。

以下 A14 及更早段落为历史检查点，已包含在 T1 累计补丁中。

2026-11-27 最新开发检查点为 [军事与混合和约生产接入 A14](upstream/development/ARMY-MILITARY-TREATY-PRODUCTION.md)：实际 PeaceTreatyService 与 Army/War 模块已支持空、纯政治、纯军事及政治＋军事和约；完整军事计划引用、共同 binding 决定和双接收器终态持久保存，取消竞争与丢回复沿原编号恢复，双端一致后才接受并释放。玩家命令已支持 military 条款，限制查询读取真实 Army 权威。最终四批 426 项 / 21 个 suite 通过；10 个生产源、7 个测试源空目录编译，348 文件累计补丁以独立 Git 索引正反实际应用，3,839 个 src、API 与 pom 全部一致，见[证据](verification/workspace-army-military-treaty-production-development-20261127.json)。**全部阶段尚未完成。** 接下来修复旧 cuboid 领土持久权威，再推进割让及其他 receiver；旧军限迁移和权限化解除仍待完成。成品仍第二十份，全仓干净构建、新 JAR 和实服待验。累计补丁仅用于第二十份固定基点并替代旧开发补丁，不能叠加。

以下 A13 及更早段落为历史检查点，已包含在 A14 累计补丁中。

2026-11-27 最新开发检查点为 [和约绑定前取消 A13](upstream/development/ARMY-PREBINDING-CANCELLATION.md)：Diplomacy/Army 可永久封存尚未预留或尚未绑定的原请求，迟到预留不能恢复效果，已绑定仍须原 War 来源证明；生产纯政治和约已接入取消意图、封存、ACK/释放和竞争绑定恢复。接收器与 War 源均保留未来终态容量。最终四批 373 项 / 20 个 suite 通过；10 个生产源、6 个测试源空目录编译，346 文件累计补丁独立正反重放后 3,837 个 src、API 与 pom 一致，见[证据](verification/workspace-army-prebinding-cancellation-development-20261127.json)。**全部阶段尚未完成。** 下一步持久化生产军事计划/终态向量、接通模块启停，再启用军事/混合条款。累计补丁仅用于第二十份固定基点并替代旧开发补丁；成品仍第二十份，全仓干净构建、新 JAR 和实服待验。

以下 A12 及更早段落为历史检查点，已包含在 A13 累计补丁中。

2026-11-27 最新开发检查点为 [军事条约真实权威联合协议 A12](upstream/development/ARMY-MILITARY-TREATY-AUTHORITIES.md)：War/Diplomacy 原生协议支持政治＋军事 manifest，逐 receiver 检查能力与 BOUND 证明；复读完整向量后准入/结束，完整一致终态后释放。真实文件/SQLite 的三权威覆盖十处丢回复重启、仅军事缴械、外交否决/取消/取代与生命周期变化。最终六批 607 项 / 36 个 suite 通过，见[证据](verification/workspace-army-military-treaty-authorities-development-20261127.json)。**全部阶段尚未完成。** 联合测试直接驱动原生步骤，生产批次编排及模块注册仍待接线，玩家接受入口仍拒绝军事/混合条款。接下来完成批次计划/终态、取消恢复与模块启停后启用军事条款。成品仍第二十份；全仓干净构建、新 JAR 和实服待验。

以下 A11 及更早段落为历史检查点，已包含在 A12 累计补丁中。

2026-11-27 最新开发检查点为 [Army 军事条约接收器 A11](upstream/development/ARMY-MILITARY-TREATY-RECEIVER.md)：完整原条款、冻结计划、不可变 binding 和外交来源证明持久保存；核对 War 原结束/取消与外交终态后原子提交军事效果。未绑定可永久 abandon，绑定后按来源完成；预留先校验计划哈希容量，schema9 / row13 保留旧格式读取。最终五批 1,514 项 / 115 个 suite 通过，见[证据](verification/workspace-army-military-treaty-receiver-development-20261127.json)。**全部阶段尚未完成。** Army 使用真实文件/SQLite，War 与外交来源在专项测试中为接口替身；生产尚未注册军事 receiver，和约仍拒绝军事/混合条款。接下来完成真实联合接线与全向量释放。生产 Army 仍为文件后端，成品仍第二十份；全仓干净构建、新 JAR 和实服待验。

以下 A10 及更早段落为历史检查点，已包含在 A11 累计补丁中。

2026-11-27 最新开发检查点为 [Army 持久军限与裁军 A10](upstream/development/ARMY-MILITARY-RESTRICTIONS.md)：完整本国军队预留、确定性整军裁撤与永久结果同 authority 提交，多个生效限制取最严格值；所有 writer 校验现有兵力和建军预留，解除使用独立原号且不复活军队。待决国家暂停普通业务/维护，旧付款与战斗必须先结清；schema8 / row12 保留旧格式读取，未来决定/解除容量与代数先预留。最终五批 1,492 项 / 113 个 suite 通过，见[证据](verification/workspace-army-military-restrictions-development-20261127.json)。**全部阶段尚未完成。** 本阶段为 Army 权威原语，军事 receiver 的完整条款、manifest binding、War 来源证明和全向量释放仍待接线；生产和约仍拒绝军事/混合条款。生产 Army 仍为文件后端，成品仍第二十份；全仓干净构建、新 JAR 和实服待验。

以下 A9 及更早段落为历史检查点，已包含在 A10 累计补丁中。

2026-11-27 最新开发检查点为 [Army 国家总兵数配置 A9](upstream/development/ARMY-SOLDIER-CAPACITY.md)：创建和指挥官增援计算现有兵力与待完成建军预留，原操作上限纳入持久请求和存储复验；降低配置仍结清原付款，额度不足不扣款、不消费冷却。schema7 / row10、row11 保留旧行及摘要读取；列表显示现有/上限/预留人数，文件和 SQLite 的冲突、丢确认、战斗及退役边界已有验证。最终五批 1,466 项 / 110 个 suite 通过，见[证据](verification/workspace-army-soldier-capacity-development-20261127.json)。**全部阶段尚未完成。** 配置额度不等于永久军事条约限制；下一阶段为持久军限、裁军及军事 receiver。生产 Army 仍为文件后端，成品仍第二十份；全仓干净构建、新 JAR 和实服待验。

以下 A8 及更早段落为历史检查点，已包含在 A9 累计补丁中。

2026-11-27 最新开发检查点为 [Army 运行时切换 A8](upstream/development/ARMY-RUNTIME-ACTIVATION.md)：ArmyService / Commander、玩家命令和 GUI、战争集成与 Nation 解散已经接通持久权威；付款、技能/冷却、战斗与国家退役均使用原编号或同次提交，getter 返回脱离视图。资金策略固定直接国库，失败准入不消费冷却。启动恢复失败保留管理员命令并暂停普通业务，完整恢复后开放。最终六批 1,651 项 / 122 个 suite 全部通过，见[证据](verification/workspace-army-runtime-activation-development-20261127.json)。**源码运行时已激活，全部阶段尚未完成。** 下一阶段为真实总兵数增长限制与军事 receiver，随后继续领土、混合条约及其他模块。生产 Army 当前固定文件后端；SQLite 通过注入验证。成品仍为第二十份，尚未全仓干净构建或生成新 JAR；实服待验。

以下 A7 及更早段落为历史检查点，已包含在 A8 累计补丁中；后续工作以上段及当前清单为准。

最新源码检查点为 [Army 战斗技能干预 A7](upstream/development/ARMY-BATTLE-INTERVENTION.md)：技能、完整目标集合与所有命中战斗同一次 CAS 提交，支援与非致命冲锋保留未选中方；正常结算和取消使用最新快照。战术撤退及致命冲锋明确终止战斗，不重复加代，技能阵亡保持原号永久墓碑。schema6 / row9 保存完整干预前缀并保留旧格式；满额历史、16 种双战斗生存结果、关闭对手退出、未来容量及真实文件/SQLite 重启恢复已有回归。最终四批共 1,351 项通过，详见[证据](verification/workspace-army-battle-intervention-development-20261127.json)。**A7 尚未激活 ArmyService / Commander，全部阶段仍未完成。** 后续接 Nation 解散关闭/结清、旧失败冷却策略、真实准入和全部 writer，完成预算资金策略、军限与军事 receiver。累计补丁只用于固定第二十份基点并替代旧开发补丁；成品与实服边界不变。

以下 A6 段落为此前检查点，已包含在 A7 累计补丁中，其后续计划以上段为准。

最新源码检查点为 [Army 国家关闭与退役 A6](upstream/development/ARMY-NATION-CLOSURE.md)：schema5 永久保存原操作编号的 CLOSING / RETIRED，关闭阻止新写入，先结清已接受的付费与战斗，再原子退役完整本国集合；保留全部历史证明及精确墓碑。观察跳步、历史时间边界、未来 token / revision 和保守字节预留已覆盖。最终 1,309 项、100 个套件通过；9 个生产源与 7 个测试源空目录编译为 17、7 个 class。299 文件累计补丁独立正反重放后 3,811 个 src、API、pom 一致，见[证据](verification/workspace-army-nation-closure-development-20261127.json)。**A6 尚未激活 ArmyService / Commander，也未接入 Nation 解散协调器，全部阶段仍未完成。** 下一步完成战斗技能干预与战术撤退、旧失败冷却策略、目录删除前的 Army 关闭屏障与 Treasury 退役前 drain，再统一迁移 writer、明确预算策略、实现真实军限和军事 receiver。当前仅直接国库策略；成品、安装与 review ZIP 仍第二十份。累计补丁只用于固定第二十份基点，替代全部旧开发补丁，不能叠加。未启动实服或修改世界、玩家存档。

以下 A5 段落为此前检查点，已包含在 A6 累计补丁中，其后续计划以上段为准。

最新源码检查点为 [Army 技能效果与冷却 A5](upstream/development/ARMY-SKILL-LEDGER.md)：schema4 在同一 CAS 中保存完整原请求、固定 v1 效果、永久施法证明和以完整玩家 UUID / 技能为键的冷却链；重放不重复施效或延长冷却。完整选择、精确纳秒截止、阵亡墓碑、跨账本同 token 快照一致性及旧 draft 保留已覆盖。最终 1,216 项、95 个套件通过；9 个生产源和 7 个测试源空目录编译为 17、8 个 class。292 文件累计补丁独立正反向重放后 3,804 个 src、API 与 pom 一致，见[证据](verification/workspace-army-skill-ledger-development-20261127.json)。**A5 尚未激活 ArmyService / Commander，全部阶段仍未完成。** 战斗干预与战术撤退、旧正常失败冷却策略、国家 closing / retired 与解散协调、预算策略仍是激活门槛，随后统一迁移全部 writer、实现真实军限与军事 receiver。当前仅直接国库策略；成品、安装与 review ZIP 仍第二十份。累计补丁只用于固定第二十份基点并替代旧开发补丁，不能叠加。未启动实服或修改世界、玩家存档。

以下 A4 段落为此前检查点，已包含在 A5 累计补丁中，其后续计划以上段为准。

最新源码检查点为 [Army 战斗会话 A4](upstream/development/ARMY-BATTLE-SESSIONS.md)：schema3 同 authority 保存原请求、双方完整快照围栏和永久终态；开始 / 完成均原子推进双方 token，取消只结束为 STATIONARY 并保持数值，阵亡必须永久保留精确墓碑。ACTIVE 明确冻结全部参与者字段，后勤、付费及普通维护不能穿透；同代付费 / 战斗证明必须与完整效果相等。混合 pending 操作联合预留未来 revision 与完整 envelope，真实文件 / SQLite 的恰好容量、重启及全部生死结果已覆盖。最终 998 项、90 个套件通过；9 个生产源和 4 个测试源空目录编译为 19、4 个 class。284 文件累计补丁独立重放后 3,796 个 src、API 与 pom 一致，见[证据](verification/workspace-army-battle-sessions-development-20261127.json)。**A4 尚未激活 ArmyService / Commander，全部阶段仍未完成。** 下一步以真实技能与战斗调用核对冻结策略，补技能效果 / 冷却、国家 closing / retired 与解散协调及预算策略，再统一迁移 writer、实现真实军限和军事 receiver。当前资金仍为直接国库；成品、安装与 review ZIP 仍第二十份。累计补丁只用于固定第二十份基点并替代旧开发补丁，不能叠加。未启动实服或修改世界、玩家存档。

以下 A3 段落为此前检查点，已包含在 A4 累计补丁中，其后续计划以上段为准。

最新源码检查点为 [Army 付费操作恢复 A3](upstream/development/ARMY-PAID-RECOVERY.md)：同 authority schema2 保存原请求、创建容量/补给目标预留、持久取消意图和完整国库永久回执；APPLIED 证明与精确军队效果原子提交。固定 proof 槽与未来 revision/字节预留在扣款前检查，补充 canonical 金额与极端 scale 拒绝。最终 880 项测试、87 个套件通过，0 失败/错误/跳过；9 个生产源和 3 个测试源空目录编译为 17、4 个 class。278 文件累计补丁独立重放后全部 3,790 个 src、API 与 pom 一致，见[机器证据](verification/workspace-army-paid-recovery-development-20261127.json)。**A3 尚未激活 ArmyService/Commander，全部阶段仍未完成。** 下一步完成战斗 session/技能冷却、国家 closing/retired 准入与解散协调及明确预算策略，再统一迁移全部 writer。当前资金策略为直接国库，不能冒充 Budget pool 消费。累计补丁只应用于第二十份基点 `9e380d62fd94cdc54f6f703ea09e14f575660f18`，替代全部旧开发补丁，不能叠加；JAR、安装序列与 review ZIP 仍第二十份。未启动实服或修改世界、玩家存档。

以下 A2 段落为此前检查点，已包含在 A3 累计补丁中，其后续计划以上段为准。

最新源码检查点为 [Army 权威接线边界 A2](upstream/development/ARMY-AUTHORITY-BOUNDARY.md)：在 A1 模型与 file/SQLite CAS 之上新增私有 owner、显式 readiness/永久关闭、完整确认后发布、原子多军队更新/退役、精确后勤回执重放、原始字节 bootstrap 和 detached runtime adapter。正常保存留下的被动 `.bak` 仅记录摘要，不参与导入；活动恢复文件和主文件缺失但备份存在时拒绝迁移。最终 706 项测试、83 个套件通过，0 失败/错误/跳过；3 个生产源与 4 个测试源空目录编译为 9、7 个 class。271 文件累计补丁独立重放后全部 3,783 个 src、API 与 pom 一致，见[机器证据](verification/workspace-army-authority-boundary-development-20261127.json)。**A2 尚未激活 ArmyService/Commander，全部阶段仍未完成。** 下一步先实现同一权威中的版本化付费操作、战斗 session 和技能/冷却证明，付费恢复复用现有 `NationDebitService`；明确国家生命周期准入和预算策略，再在同一检查点迁移全部直接 writer 与快照读取。真实军限和军事 receiver 仍待实现。新累计补丁只应用于第二十份基点 `9e380d62fd94cdc54f6f703ea09e14f575660f18`，替代全部旧开发补丁，不能叠加；JAR、安装序列与 review ZIP 仍第二十份。实服按用户要求待验，未启动服务器或修改世界、玩家存档。

下段为此前条约 v2 检查点记录，其实现已包含在上述 Army A1 累计补丁中。

当前是可继续开发的阶段检查点，**全部阶段尚未完成**。最新[和约 effect manifest v2](upstream/development/TREATY-EFFECT-MANIFEST.md)在原编号恢复上分离完整 requestDigest、receiver localPlanHash 与 globalManifestHash，增加不可变 bind、原生 prepare/end 的 BOUND proof 验证和 release 完整终态向量。schema4 明确读取旧 schema1–3 为 v1，不升级旧 hash/receipt；新 v2 仅支持空/已知纯政治条款与单一 diplomacy receiver。文件和经连接元数据确认的 SQLite 支持新 proof；其他 SQL 后端失败关闭。未来终态容量及数值余量在提交前验证，source quota 保留至 source RELEASED。最终回归、改动源空目录编译及累计重放见[机器证据](verification/workspace-treaty-effect-manifest-development-20261127.json)。新累计补丁只应用于第二十份基点 `9e380d62fd94cdc54f6f703ea09e14f575660f18`，替代全部旧开发补丁，不能叠加；JAR、安装序列与 review ZIP 仍第二十份。管理命令 `/war treatyrecovery` 和 GUI 增加协议/三层 hash 展示，原取消、审查和权限约束保留。下一 P1 是 Army 独立耐久权威、真实增长限制与军事 receiver，其后分别接 foundation chunk 和旧 cuboid 领土；不能以现有可变 ArmyUnit/rollback 或替换旧割让 ID 冒充闭环。其余付款、模块权限/线程/启停和玩法按[代码清单](CODE-CLOSURE.md)推进。全仓干净构建、新成品与配套回归、SQL 多进程/MySQL 仍待完成，实服按用户要求待验，未启动服务器或修改世界、玩家存档。

此前[战争—外交镜像](upstream/development/war-diplomacy-mirror-20261126.patch)和[宣战费用恢复](upstream/development/WAR-DECLARATION-RECOVERY.md)已包含在上述新累计补丁中。前者文件/SQLite 18 项镜像测试、后者 986 项累计回归及各自源码重放证据仅描述当时版本，不重复累计为本轮通过数。完整解散进程强杀、SQL 多进程/MySQL、全仓干净构建、配套新成品和剩余实现仍见[代码清单](CODE-CLOSURE.md)。

2026-11-26 最新第二十份[双边联盟与军事联盟退役补丁](upstream/ALLIANCE-RETIREMENT.md)把关系、邀请、冷却与原编号永久回执同次保存，现有解散按原事务号恢复；普通修改和存储均拒绝退役国家迟到写入。文件/SQL 后端固定、严格校验、同步确认，启停与启用失败清理已接通。2,210 项 Core 定向回归（14 批、316 套件，其中新退役专项 27 项）及实际最终 Core 下 StarSupply 177 项全部通过，0 失败、错误或跳过。13 个生产源空目录编译，19 个 class 与成品一致；29 文件补丁重放后全部 3,653 个 src 文件及 API 基线一致，API 新增 18 条、删除 0 条。详见[证据](verification/workspace-alliance-retirement-20261126.json)。 共享解散、实际战争/赔款、多国联盟及普通结盟一致性仍未完成，其他开发项见[代码清单](CODE-CLOSURE.md)。

此前外交退役检查点：2026-11-26 第十九份[外交持久退役补丁](upstream/DIPLOMACY-RETIREMENT.md)为现有国家解散清理接入原编号永久回执：外交关系、战争记录、邀请、冷却与旧停战请求同次保存，重复恢复返回原结果；普通修改和存储均拒绝退役国家迟到写入。文件/SQL 增加严格校验与版本保护，修复当前邀请/冷却数组缩短后的残留字段，后端固定并同步确认。2,075 项 Core 定向回归（12 批、280 套件，其中外交退役专项 28 项）及实际最终 Core 下 StarSupply 177 项全部通过，0 失败、错误或跳过。10 个生产源空目录编译，13 个 class 与成品一致；19 文件补丁重放后全部 3,642 个 src 文件及 API 基线一致，API 新增 14 条、删除 0 条。详见[证据](verification/workspace-diplomacy-retirement-20261126.json)。 共享解散及联盟/军事联盟/战争退役、其他模块输入和剩余工作见[代码清单](CODE-CLOSURE.md)。

此前城市输入检查点：2026-11-26 第十八份[城市文本输入补丁](upstream/CITY-INPUT-RECOVERY.md)将城市名称、公告和金额输入改为 Paper 1.21.11 原生文本窗口，保留预览和显式确认，取消真实背包物品替换。输入绑定原连接和原国家/城市，发布和响应使用玩家实体调度；断线、停用、过期、退役和替换会使待处理回调失效。1,938 项 Core 定向回归（11 批、259 套件，其中输入专项 29 项）及实际最终 Core 下 StarSupply 177 项全部通过，0 失败、错误或跳过。6 个生产源空目录编译，15 个 class 与成品一致；12 文件补丁重放后全部 3,635 个 src 文件与 API 基线一致。详见[证据](verification/workspace-city-input-recovery-20261126.json)。 共享解散、其他模块书本输入及其余未闭环项见[代码清单](CODE-CLOSURE.md)；全仓干净 Core、最新 MySQL 和实服待验。

此前城市资金检查点：2026-11-26 第十七份[城市资金恢复补丁](upstream/CITY-MONEY-RECOVERY.md)已将命令和确认菜单接入真实玩家资金：先持久化原请求及城市预留，再凭同号玩家回执提交城市终态，支持查询/重试和启动恢复；重复、丢响应、扩展拒绝和跨实例竞争不换号付款。城市余额改为精确十进制。1,911 项 Core 定向回归（10 批、256 套件，其中城市资金专项 59 项）及实际最终 Core 下 StarSupply 177 项全部通过，0 失败、错误或跳过。16 个生产源空目录编译，29 个 class 与成品一致；27 文件补丁重放后全部 3,629 个 src 文件及 API 基线一致。详见[证据](verification/workspace-city-money-recovery-20261126.json)。 共享国家解散和其他外部退役、城市临时输入物品恢复及其他交互仍待处理，详见[代码清单](CODE-CLOSURE.md)。

此前城市退役检查点：2026-11-26 第十六份[城市退役与恢复补丁](upstream/CITY-RECOVERY.md)已接入现有解散清理：城市快照、永久删除/国家退役回执、旧对象与服务版本保护、保存失败后索引恢复、文件迁移及 SQL 同事务提交；投票和原始时间完整保存，启用失败清理与锁顺序已验证。1,852 项 Core 定向回归（9 批，250 套件，城市恢复专项 54 项）及实际最终 Core 下 StarSupply 177 项全部通过，0 失败、错误或跳过。15 个生产源空目录编译，26 个 class 与成品一致；21 文件补丁重放后全部 3,617 个 src 文件及 API 基线一致。详见[证据](verification/workspace-city-recovery-20261126.json)。 当前 P1：共享解散意图/终态及外交/联盟/军事联盟/战争退役；另确认城市存取款命令未接玩家余额、GUI 两账缺耐久恢复，详见[代码清单](CODE-CLOSURE.md)。

此前领土与国库检查点：2026-11-26 第十五份[领土与国库退役补丁](upstream/RETIREMENT-RECOVERY.md)已接入现有解散清理：原编号退役、原余额/实际领土数量、永久拒绝迟到圈地/入账/退款，并保留历史回执；国库文件严格同步确认，SQL 退役表与快照同事务，后端固定。1,754 项 Core 定向回归（其中退役专项 42 项）及实际最终 Core 下 StarSupply 177 项全部通过，0 失败、错误或跳过。16 个生产源空目录编译，37 个 class 与成品一致；20 文件补丁重放后全部 3,606 个 src 文件及 API 基线一致。详见[证据](verification/workspace-retirement-recovery-20261126.json)。 当前完整国家解散 P1 尚未完成，下一步是共享目录意图/终态和其余外部权威退役。

此前分裂检查点：2026-11-26 第十四份[国家分裂恢复补丁](upstream/SPLIT-RECOVERY.md)实现共享目录意图、原编号领土转移回执、取消封存和目录终态；目录提交失败不再反向转地。新增 `/nation splitrecovery`，保留创建/圈地/经验历史，并补普通修改的权威预检和目录发布重入屏障。1,712 项 Core 定向回归（7 个独立批次）与实际最终 Core 下 StarSupply 177 项通过，均无失败、错误、跳过。16 个改动生产源空目录编译、28 个 class 一致，22 文件补丁重放后全部 3,601 个 src 文件及 API 基线一致。详见[证据](verification/workspace-split-recovery-20261126.json)。 当时下一 P1 是解散共享协议及各外部退役；当前剩余范围以顶部和[代码清单](CODE-CLOSURE.md)为准。

此前圈地检查点：2026-11-26 第十三份[圈地恢复补丁](upstream/CLAIM-RECOVERY.md)已实现原报价/选区意图、原编号资金、原子领土批次回执、取消/退款及管理恢复；普通领土存储改为同步确认并使用文件/SQL 并发版本。1,666 项 Core 定向回归与实际最终 Core 下 StarSupply 177 项通过，20 个生产源空目录编译、30 个 class 校验，32 文件补丁重放后全部 3,595 个 src 文件一致。详见[证据](verification/workspace-claim-recovery-20261126.json)。当时下一 P1 是完整分裂/解散跨实例协调；当前剩余范围以[清单](CODE-CLOSURE.md)为准。

第十四份补丁实施前，按“代码层面还有什么没有闭环”复核了 10 组已知缺口、17 个源码文件及相关调用点；源码与十三份补丁检查点一致。当时分裂仍有保存失败反向转地，解散外部清理缺持久退役保护，海军真实运兵、伤兵回补与学说实效尚未接通。详见[历史源码证据](verification/code-closure-source-audit-20261126.json)及[当前清单](CODE-CLOSURE.md)。该次仅审计记录未改变生产代码、构建或行为测试；分裂实现与新测试以本页顶部第十四份补丁为准。

此前第十二份检查点：2026-11-26 已完成第十二份 [建国/城邦创建恢复补丁](upstream/CREATION-RECOVERY.md)：原意图与目录同存、原编号扣款/退款、终态重放、管理员恢复/取消、重入和待恢复日志保护；另修复 SQL 资金旧快照覆盖其他实例普通收入，并保护重载后的旧异步队列。1,322 项 Core 定向回归及实际最终 Core 下 StarSupply 177 项通过；14 个生产源空目录编译，21 文件补丁重放后全源码一致。详见[验证记录](verification/workspace-creation-recovery-20261126.json)。圈地付款、完整跨实例国家生命周期、全仓 Core、最新 MySQL 与实服仍待完成。

此前（第十二份补丁实施前）2026-11-26 第十一份补丁后的源码复核补充了三个国家侧风险：圈地扣款/退款只有进程内补偿，分裂旧快照可能覆盖后续写入，创建及解散可覆盖未完成的单一日志。建国资金恢复仍在分析设计，尚未提交第十二份实现补丁。详见[当前代码闭环清单](CODE-CLOSURE.md)和[源码复核证据](verification/nation-lifecycle-source-audit-20261126.json)。此次只更新审计记录，生产代码、JAR 和上一轮测试结论未变。

此前续接已同步检查 GitHub，恢复构建并修复生存验收脚本的熔炉断点和方块放置确认。该轮 124 项 Java、47 项 Node、7 项 PowerShell 恢复检查全部通过，复现当时的 87487098 生产 JAR，玩家存档也与交接哈希一致。本机初查约 325 MiB 可用物理内存，用户明确选择“先完成能运行的开发和测试，保留实服待验项”，此约束继续生效。新代码的实服结果仍待验证，见 [续接验证记录](verification/workspace-survival-resume-20261125.json)。

后续已补齐 `logistics` 验收阶段，将六类现有背包物资通过正常采购、运输接入至少三个连续完整消费周期，再核对唯一付款、实物批次、原生补给 outbox 与停服 NBT。新增 11 项真实 SQLite 夹具测试，总计 58 项 Node 测试通过。旧库的混合库存被正确拒绝，原库和玩家存档未变；该阶段仍待实服运行，不能替代生产来源或 Core 重启回执证据。见 [物流阶段记录](verification/workspace-survival-logistics-20261125.json)。

继续开发已将物流日志升级为先刷盘临时文件再替换的 v2 格式，按既有订单恢复，避免重发已记录的经济命令；原始背包基线跨尝试保留。新增生产记录与存档哈希串联，以及 `logistics-replay` 独立重启阶段：按关联 UUID 和探针启动 ID 核验原生补给回执、既有结算/消费与玩家存档。初始已有物资不自动获得生存来源证明，旧 v1 日志也不自动升级。代码与自动化测试范围见[恢复和证据串联记录](verification/workspace-survival-recovery-evidence-20261125.json)；这些新路径尚未在 Folia 实服执行。

最新开发增加 `supply-plan`：由探针读取实际军队与军需快照，使用已部署的生产规则计算冬季/围城需求上限及交货缓冲，正常停服后生成数量计划。六个生产阶段接受该计划，按配方批量与已有库存补产，NBT 也检查同一目标；每次预算生产/交付前重新读取需求，增加兵力或需求上限时停止并要求重新计划。91 项 Node 回归、7 项恢复检查及 Java 探针构建通过；未启动实服。详见[数量计划记录](verification/workspace-survival-demand-planning-20261125.json)。

## 阶段进度

2026-11-26 最新检查点追加第十一份[演习恢复补丁](upstream/EXERCISE-RECOVERY.md)：演习持久保存、唯一终态、国家经验耐久回执、双向冷却、权限与实体线程/启停接线已完成，加入实验 Folia 后勤 profile。1,238 项 Core 定向回归（演习/经验 87 项）和实际最终 Core JAR 下 StarSupply 177 项全部通过，见[证据](verification/workspace-exercise-recovery-20261126.json)。45 文件补丁可在前十份之后重放；Core SHA-256 为 `B2B19F1F5EEDA9FC81A4085CC026A45C6A563427F42121282FB9E2DFA1BE48EA`。实服及全仓干净构建仍待验。

本轮额外核实建国/城邦创建收费仍依赖普通扣款/退款与余额推断，已列为下一 P1；不能因演习经验安全而认定国家全部资金路径闭环。演习失效收件国奖励处置、单进程存储/归档，以及海军真实运兵、伤兵、学说、其他模块和预算运维仍见[当前清单](CODE-CLOSURE.md)。以下段落保留各历史检查点状态。

2026-11-26 已追加第十份[预算恢复补丁](upstream/BUDGET-RECOVERY.md)：预拨、国库补差和退款先保存原编号意图，再凭耐久资金回执完成；跨保存中断、SQLite 多实例竞争、丢响应和旧退款迁移已有测试。876 项 Core 定向回归通过（预算 81 项）；最新成品哈希与配套测试见[预算记录](verification/workspace-budget-recovery-20261126.json)。待恢复付款的安全撤销/管理入口、旧月份余款结转和归档仍待开发。下一优先项是演习保存和唯一结算，全部阶段尚未完成。

2026-11-26 已追加第九份[海军可靠性补丁](upstream/NAVY-RELIABILITY.md)：完整/短 UUID 授权、直接国库原编号回执恢复、舰队串行保存、分钟补给余量、海战冷却与启停已修复。718 项 Core 定向回归通过。真实军队运输、港口补给仍未接通，海军仍不进入实验 profile。该海军检查点曾用真实文件复现预算服务的中断重复扣款；后来由第十份修复新协议，海军仍保持原直接国库来源。总目标仍未完成，当前优先级见[代码清单](CODE-CLOSURE.md)。

2026-11-26 已追加第七份 [Religion 闭环补丁](upstream/RELIGION-CLOSURE.md)：SQLite 串行事务、耐久命令反馈、离线排行榜、完整圣地范围索引、实体线程和启停接线已完成。466 项 Core 定向测试（Religion 新增 37 项）与实际最终 Core 成品下 StarSupply 全套 177 项通过。未启动实服；独立国家 Faith、其他未适配模块、回执归档、全量 Core 与 MySQL 验证仍未闭环，见[代码清单](CODE-CLOSURE.md)和[本轮证据](verification/workspace-religion-closure-20261126.json)。

2026-11-26 已追加第六份 [Clan 闭环补丁](upstream/CLAN-CLOSURE.md)：存取款接入真实玩家资金与耐久回执，氏族元数据先于转账落盘，损坏存档冻结写入；修复聊天状态、成员并发、权限、命令结果和实体线程回调，并接入启动/停用及实验后勤 profile。370 项 Core 定向测试（新增 48 项 Clan）与该实际 Core 成品下 StarSupply 全套 177 项通过。该检查点未启动实服，当时 Religion 尚未适配；其缺口已由后续第七份补丁修复。见[本轮验证](verification/workspace-clan-closure-20261126.json)。

2026-11-26 已继续补齐 HUD 的实际设置与菜单行为，追加第五份 [HUD 设置补丁](upstream/HUD-SETTINGS.md)：个人样式、粒子与呼吸开关持久化，权限控制下真实重载，彩色主题和实体线程背景动画，以及禁用模块入口和设置导航。Core 定向 154 项与新 Core 成品下 StarSupply 全套 177 项通过。没有启动实服；完整 Folia 模块和当前组合验收仍待完成。见[本轮验证](verification/workspace-hud-settings-20261126.json)。

此前第四份反馈补丁已完成音效、客户端震动和 HUD 线程/会话适配；该轮 132 项 Core 与 177 项配套测试的历史证据仍见[反馈验证](verification/workspace-folia-feedback-20261126.json)。

2026-11-25 最新代码已接通按来源补产：示例计划启用 `traceProduction`，六阶段按已记录来源的库存计算缺口，正常停服后由独立读取器重算配方与存档链。生产日志保存跨阶段余额与待完成运行，支持结果已落盘而日志尚未推进时的恢复；旧库存不自动获得证明，旧熔炉内容先正常收回再补产。顺带修正打开箱子/熔炉时读取滞后背包副本的问题。107 项 Node、39 项语法检查及 7 项 PowerShell 恢复检查通过，生产 Java 未变，未启动实服。详见[来源补产验证](verification/workspace-survival-traced-production-20261125.json)。

随后新保费入国库已接入原固定 StarCore 的 `NationCreditService`，按保单原键和持久协议标记恢复；旧普通入账不自动换协议。新增 13 项回执测试使用真实国库、SQLite 与 TransactionFabric，验证响应丢失、各层结果写回失败、同进程/重启恢复和冲突隔离；全量 137 项 Java 测试通过。该检查点当时尚无玩家业务回执；税收认领也不等于国库到账。本轮未启动实服，详见[保费回执记录](verification/workspace-premium-credit-receipts-20261125.json)。

最新补齐玩家资金耐久回执：Core 将余额与业务 UUID 一起提交，StarSupply 新采购款、运费、理赔、保费扣款/返还按原编号恢复。148 项完整 Java verify、最终 Core 兼容包下的 159 项回归及上游 77 项定向测试通过；旧无标记交易和税款不明仍保守冻结，当前组合未实服验证。见[玩家资金回执记录](verification/workspace-player-money-receipts-20261125.json)及[上游接口与构建说明](upstream/PLAYER-MONEY.md)。

2026-11-26 又完成新税款的权威回执恢复：税务意图与国库凭证绑定完整原报价，丢失响应、事务文件或 SQL 写回失败可沿原编号推进；人工 funded/unfunded 不能覆盖权威结果。国库不明状态及新格式损坏快照均拒绝被旧内存覆盖。157 项完整 verify、最终兼容 Core 下 177 项回归通过；上游 116 项定向测试中 114 项执行通过、2 项 MySQL 环境测试跳过。旧无协议税款仍 REVIEW。见[税款回执记录](verification/workspace-tax-funding-receipts-20261126.json)。

| 阶段 | 当前结果 | 后续工作 |
| --- | --- | --- |
| 核心后勤与经济 | 六类资源、国家仓库/前线、采购托管、运输护送、道路风险、区域市场、协定/禁运/关税、战时出口控制、保险、GUI/API 已实现；有 Paper 和指定 Folia 构建的真实闭环记录 | 新设备恢复构建，按需求表回归当前组合 |
| 战役与原生补给 | 冬季/围城需求、临时战力/士气、实际 FOOD 消费结转 StarCore 耐久回执、重启重放已实现；既有 Folia 记录覆盖六个消费周期和士气恢复 | 继续以六类生存自产物资完成持续作战验收 |
| 一致性与中断恢复 | 主库 v11、酒馆 v1、保险 v2；库存指纹兼容、SQL 不确定提交隔离、停用/重启屏障、实体回调退役、保险结果写回中断、调用方取消 future 的库存锁清理均已加固；新保费、玩家资金及税款回执恢复；157 项 Java verify 和 177 项兼容回归通过 | 旧无协议标记的玩家资金、保费和税款不明仍需复核；当前 JAR 未实服复测 |
| Folia 区域恢复 | 此前 124 项测试构建实际验证实体 scheduler 退役、未执行回调清理、区块卸载/区域消失、重连新区域；未扣物撤销和已保存回执恰好一次结算均通过 | 夹具固定了故障边界，尚不代表当前新 JAR、整个售货入口随机中断、世界整体卸载 API 或完整插件组合 |
| 六类生存生产 | 六阶段脚本入口已实现；实际存档有 6 煤、6 粗铁、146 圆石、铁镐，生命/饥饿各 20；之前真实 Cookery 军粮生产只验证 1 FOOD/1 周期 | 完成烧炼/瓶子、地表工具、种植面包、采蜜、脚手架、烟花；再采购、运输、持续消费。六阶段目前未通过整体验收 |
| 完整组合与交付 | 旧九插件 Folia 组合已启动，Music 键盘/MIDI/停止/断线清理有记录；可移植 StarCore 补丁、构建和验收工具在仓库 | 当前完整可选插件组合、相关 Core 路径的生产 Folia 认证、图形客户端资源包渲染仍未完成；生产 `plugin.yml` 仍不声明 Folia 支持 |

## 最新构建与验证

- 最新联盟退役 Core：`281776212FD1A8653ABC4FFB94E05047174332F48A5EA5D742C12D22EC0FD2D5`（19,979,674 字节）；2,210 项 Core 和配套 177 项通过。全仓干净 Core、最新 MySQL 和实服待验。以下为历史检查点。
- 第十九份外交退役 Core：`665A5F1E1DE3AB11C87992CA49C372D27A718BD0D1998CA27C88F36843CA1877`（19,964,133 字节）；2,075 项 Core 和配套 177 项通过。全仓干净 Core、最新 MySQL 和实服待验。以下为历史检查点。
- 第十八份城市文本输入 Core：`C36A6F372057D440D7C7E701B796E0599A9A3F70FD6CDE7E0E63C5BA01DFF85F`（19,949,086 字节）；1,938 项 Core 和配套 177 项通过。全仓干净 Core、最新 MySQL 和实服待验。以下为历史检查点。
- 第十七份城市资金 Core：`FC9563E75515AB4FC3C0696BA50B57E819D293894ECECC266B5E813FDAF5B5B8`（19,937,612 字节）；1,911 项 Core 和配套 177 项通过。全仓干净 Core、最新 MySQL 和实服未完成。以下为历史检查点。

- 第十六份城市退役 Core：`F75C63505CF9D686C7732C88E6BA1B462F3DCFA5E0733C4343825F79C254D5C2`（19,912,524 字节）；1,852 项 Core 与配套 177 项通过，实服未启动。以下为历史检查点。

- 第十五份退役保护 Core：`0EDA73241CFDD372295680DE13051C8AE745839BF8ED01FCBE9C30419E5BB1B1`（19,876,853 字节）；1,754 项 Core 与配套 177 项通过，实服未启动。以下为历史检查点。

- 第十四份分裂恢复 Core：`210F1DE4187CBD9D91BA7B2E2B90BFB65E3EB5025733399DE810C68465515C11`（19,859,103 字节）；1,712 项 Core 与配套 177 项通过。生产 Folia 声明关闭，未启动实服。以下为历史检查点。

- 第十三份圈地恢复 Core：`D5CBFE11C94883C098F1E768608DF0C41C8FA7B12CD99F8093CFDD22301A4DB0`（19,835,048 字节）；1,666 项 Core 与配套 177 项通过。生产 Folia 声明关闭，未启动实服。以下创建恢复及更早记录属于历史检查点。

- 第十二份创建恢复 Core：`F6B5BCF965CD2279B096A55D9961DDF00E3D1A5F5E428698293D8C12077DC91B`（19,796,345 字节）；1,322 项定向测试及配套 177 项通过。21 个 class 与空目录编译一致，其余旧 JAR 条目未变；生产 Folia 声明关闭，实服未启动。下方是各历史检查点。

- 最新预算恢复检查点 Core：`E934CF6E84C8DC08B71910A9B2192F4FFDA4B623F10852133ABC209A30EE95DC`（19,729,727 字节），876 项定向回归通过，预算专项 81 项。13 文件补丁重放后全部 3,562 个 src 文件匹配；13 个预算 class 与空目录编译结果一致，移除旧 SpendingMutation class，其他既有 JAR 内容不变。不是全仓干净 verify，MySQL 和实服待验。详见[本轮记录](verification/workspace-budget-recovery-20261126.json)。
- 此前海军可靠性检查点 Core：`7CBBF81FB402E3B888D097D7213DC15585B68FEE39A36640C978FC6EBDB55AB4`（19,713,101 字节），718 项定向回归通过。22 文件补丁重放后全部 3,557 个 src 文件匹配；25 个海军 class 与空目录编译结果一致，其他既有 JAR 内容保持一致（除本次三份资源）。不是当前全仓干净 verify，未启动实服。最终兼容测试及详细证据见[本轮记录](verification/workspace-navy-reliability-20261126.json)。下方 Faith 构建是历史检查点。

- 最新国家 Faith 检查点：StarSupply 生产源码和 157 项 verify 的 JAR 未变；Core `E3CCA19A08A602197FB9C816BE85D405BA0FDB6286455D1B3BDD43F4654895B7`（19,684,304 字节）通过 629 项定向测试，配套 StarSupply 177 项通过。26 个改动生产源在空输出目录重新编译，9 个改动测试源编译、35 个 Java 格式检查通过。第八份 38 文件补丁重放后全部 3,551 个 src 文件匹配；46 个编译 class 与 JAR 字节一致，仅移除已删除的匿名 Faith 退出监听 class。实服未运行，原玩家存档哈希不变。见 [Faith 证据](verification/workspace-faith-closure-20261126.json)；之前 Religion 证据仍独立保留。

- Java 21；Maven Wrapper 3.9.16；Paper API 1.21.11。当前生产 JAR 大小 14,695,959 字节，SHA-256 `267DC0BB068714DFFB70D26C65B5AD4F09C7FF8E878489BD211D2A837C99C38C`。
- 完整 `mvnw.cmd -o -B -ntp -DforkCount=0 verify`：157 项测试，0 失败/错误/跳过；最终实际兼容 Core 下 177 项通过，包含 11 个真实玩家资金场景与 9 个真实税款场景。Core 财政定向测试 116 项：114 项执行通过，2 项 MySQL 环境测试跳过。未改写 Maven 依赖、未启动 Paper/Folia。详见[税款记录](verification/workspace-tax-funding-receipts-20261126.json)；此前玩家接口证据仍见[玩家资金记录](verification/workspace-player-money-receipts-20261125.json)。
- 验收器：当前 107 项 Node 测试通过；39 个 Node 脚本语法检查通过，7 项 PowerShell 恢复检查复跑通过。最新来源补产、容器库存读取和日志恢复见[来源补产验证](verification/workspace-survival-traced-production-20261125.json)。需求探针已用 Java 21 编译；此前数量计划见 [数量计划记录](verification/workspace-survival-demand-planning-20261125.json)，恢复和证据串联见 [恢复记录](verification/workspace-survival-recovery-evidence-20261125.json)。
- 此前 87487098 构建的独立 Folia 区域恢复：两种库存边界、实际退役异常栈、唯一付款、重复恢复不变、停服玩家 NBT 和六库完整性均通过。见 [区域恢复记录](verification/folia-region-retirement-20261125.json)。
- 最后实服运行 `2026-11-25T07-52-02-144Z`：Core/Supply/服务器均启用；Mineflayer 进程因内存分配失败退出 134，阶段未通过。服务器随后经 RCON 正常保存退出，两个端口关闭，全部插件按哈希恢复。玩家存档仍保留前述材料。

本机可用物理内存和 Windows 提交余量波动较大，曾在启动前预检通过后又耗尽原生内存。`vanilla` 默认堆 384 MiB，`full` 默认 1024 MiB，另保留 512 MiB 给客户端和原生分配。新设备应留足余量，勿通过降低验收标准绕过 OOM。

## 代码闭环与剩余范围

第九份已修复海军授权、付款恢复和分钟补给；第十份已修复预算新协议的跨保存重复扣款。下一优先项是演习空存档与唯一结算，其后继续真实运兵/港口、伤兵回补、学说实效、雇佣兵和社交线程/生命周期、预算运维/结转及回执归档。当前完整 Core 干净构建与 MySQL 验证也仍待完成；详见 [代码闭环清单](CODE-CLOSURE.md)。

| 缺口 | 当前处理 | 完成条件 |
| --- | --- | --- |
| 玩家资金恢复的部署与旧账处理 | 新回执协议代码与自动化故障测试已完成；旧无标记交易不迁移，已有 REVIEW 不自动解冻 | 部署兼容 Core 后进行实服验收；旧账继续按独立证据核对。MySQL 存储与大规模历史回执性能仍未验证 |
| 税款自动恢复 | 新协议已通过完整报价绑定的国库耐久回执恢复，意图不作为到账凭证；SQL/事务记录写回失败保持原编号重试，人工标志不能制造到账 | 当前新组合待实服、MySQL 与规模验收；旧无协议税款继续独立核对 |
| 完整 Folia 支持范围 | 后勤 profile 已接回音效、客户端震动、HUD、Clan 和 Religion；国家 Faith 已加入，其他未适配模块仍限制；生产描述符未声明支持 | 完成目标模块/可选插件的线程归属与生命周期适配，并对明确组合验收；不能只改描述符 |
| Religion 宗教与圣地 | 已完成耐久命令反馈、SQLite 串行保存与失败恢复、离线排行榜、范围索引和实体/启停接线；新增 37 项行为测试 | 当前公开功能的代码与定向自动化已闭环；实服效果仍待验；独立国家 Faith 后由第八份补丁完成 |
| 国家 Faith | 原子保存、失败处理、持久冷却/每日奖励/祝福、权限与实际四类加成、owner 回调和启停重载已完成，93 项 Faith 测试通过 | 同步快照写入的规模/延迟、跨区域联机及效果待验 |
| Clan 功能与资金 | 已完成真实存取款、耐久恢复、存档屏障、聊天/权限/并发和生命周期接线；新增 48 项行为测试 | 代码与定向自动化已闭环；当前组合的现场迁移、跨区域操作和重启仍待验 |
| 历史流水规模与存储 | 玩家/国库/Clan 新回执保证原编号恢复；Clan 使用完整文件快照，没有历史归档/压缩协议 | 补 MySQL 与大规模历史数据验证，再完成有界存储方案；归档不能删除重放保护 |
| HUD 偏好命令与动画 | 已接通个人设置持久化、默认配置重载、管理员权限、彩色背景动画、禁用模块入口及实际导航；关闭/重连/停用回调与保存失败有行为测试，详见 [HUD 设置](upstream/HUD-SETTINGS.md) | 本轮代码与自动化闭环完成；当前新 JAR 的实服界面/效果仍待验 |

六类来源补产、采购运输、连续消费及重启核对入口已经实现并有自动化测试，剩余是实服证明。当前无法将其标为六类完整生存闭环；图形资源包也属于待验项。

## 新设备获取与构建

本节后续命令说明 StarSupply 插件的历史构建和运行环境。继续 T26 时，应从上面的 `codex/t26-wip-handoff-20261202` 分支开始，不要用本节的 StarCore 固定提交和历史补丁流程覆盖 WIP 工作树。

```powershell
git clone --branch codex/strategic-logistics https://github.com/addxiaoyi/StarSupply.git
Set-Location StarSupply
```

已克隆的设备先提交或妥善保存自身改动，再执行 `git fetch origin`、切换该分支并 `git pull --ff-only`。

编译依赖使用原始 StarCore 固定提交 `f769e62799e769a18fe51305b545869a17f80cd1`。先单独检出并安装此版本，再构建 StarSupply：

```powershell
git clone https://github.com/addxiaoyi/starcore.git ..\starsupply-starcore-api
git -C ..\starsupply-starcore-api checkout --detach f769e62799e769a18fe51305b545869a17f80cd1
$env:JAVA_HOME = 'C:\path\to\jdk-21'
.\tools\build.ps1 -StarCoreRoot ..\starsupply-starcore-api -JavaHome $env:JAVA_HOME
```

运行时则需要兼容 Core。另开原始固定提交的干净工作树，按 [上游补丁说明](upstream/README.md) 依次应用 `starcore-folia-logistics.patch`、`starcore-player-money-receipts.patch`、`starcore-tax-funding-receipts.patch`、`starcore-folia-feedback.patch`、`starcore-hud-settings.patch`、`starcore-clan-closure.patch`、`starcore-religion-closure.patch`、`starcore-faith-closure.patch`、`starcore-navy-reliability.patch`、`starcore-budget-recovery.patch`、`starcore-exercise-recovery.patch`、`starcore-creation-recovery.patch`、`starcore-claim-recovery.patch`、`starcore-split-recovery.patch`、`starcore-retirement-recovery.patch`、`starcore-city-recovery.patch`、`starcore-city-money-recovery.patch`、`starcore-city-input-recovery.patch`、`starcore-diplomacy-retirement.patch`、`starcore-alliance-retirement.patch`。后勤组合已包含攻城补丁，不能重复叠加旧攻城补丁。生产仍以 Paper 为目标，实验 Folia 使用后勤 profile；描述符覆盖只用于隔离测试。当前兼容 Core SHA-256 为 `281776212FD1A8653ABC4FFB94E05047174332F48A5EA5D742C12D22EC0FD2D5`。

依赖已安装时，低内存构建命令为：

```powershell
$env:MAVEN_OPTS = '-Xms32m -Xmx256m -XX:ActiveProcessorCount=2 -XX:+UseSerialGC'
.\mvnw.cmd -B -ntp '-DforkCount=0' verify
$tests = Get-ChildItem tools/acceptance/survival-progression -Filter '*.test.cjs'
node --max-old-space-size=64 --test --test-concurrency=1 @($tests.FullName)
.\tools\acceptance\survival-progression\restore-stage.test.ps1
```

仓库不包含 `target`、依赖缓存、验收插件编译输出、崩溃转储或测试世界。需要 JAR 时在新设备构建；审查 ZIP 可用 `tools/package-review.ps1 -StarCoreJar <兼容Core.jar>` 生成。

## 接续生存流程

接续检查点仍从 `mining` 开始。完整军需验收应先按正常权限准备专用空仓库/前线、道路和军队，安装当前隔离探针并运行 `supply-plan`；将生成的同一计划依次传给 `mining`、`surface`、`farming`、`honey`、`scaffolding`、`fireworks` 和 `logistics`。不传计划时保留旧数量默认值。入口、数量预算及存档条件见 [生存运行说明](../tools/acceptance/survival-progression/README.md)。

严格自产验收保留示例计划的 `traceProduction: true`，通过运行器启动；来源日志由运行器自动维护，不再手工追加 `productionEvidence`。旧存档的 6 粗铁、146 圆石等不作新来源证明，客户端会另补可追溯数量；旧物资不通过管理员命令清空。失败后正常保存且有有效记录时可续跑，存档变化而证据缺失时停下核查。进物流前先验证六阶段来源数量；不足不会创建物流基线，仍可继续生产。新流程尚未在实服执行。

需要重点继续实测的代码是 `six-resources.cjs` 的工作台/熔炉放置、垫方块上升、地表分段寻路和天然地牢取火药。旧路径会从 y=49 直接找沙而失败，现已改为先烧炼再上升；改后尚未成功跑通。服务器挖掘确认包装必须在 Mineflayer 登录后安装，避免被其异步插件覆盖；这项最终时点修正只有单元测试，尚无成功的后续实服确认。饲养/种植和正常掉落不能用免费物品代替。

最新续接将放置操作也接入单方块/批量方块协议确认，不再仅凭客户端缓存判断成功。熔炉续跑会先计入炉内原料、成品和打开窗口中的玩家库存，再补足材料；途中燃料耗尽时从真实煤/木炭补充，异类物品不改动，缺料和超时会停止。新增测试覆盖了这些边界，但仍需从 `mining` 开始现场验证。

运行器会记录脚本哈希，在正常停服后保存失败阶段的权威背包检查点，但只有目标产物在生存模式 NBT 中持久存在才允许阶段通过。已完成的物品可以断点续用；纸、瓶子、煤和工作台也会被后续配方消耗，需检查真实背包。现有世界为 peaceful，烟花脚本计划从自然生成地牢箱取得火药；这是待验收路线。

完成六类生产后，用正常权限建立专用空仓库、前线和道路，填写 `logistics-plan.example.json`，再运行 `-ClientArguments @('logistics', '<计划JSON绝对路径>')`。旧 `alpha-depot` / `morale-front` 有历史物资，当前不能直接用于这条严格归因验收。客户端只走已有通道；测试玩家需拥有正常采购管理权限。数量须覆盖真实季节/围城需求和交货期间可能发生的部分周期。v2 中断日志支持使用相同计划继续观察、完成后续动作；无法确定是否受理的命令不会重发，旧 v1 日志仍须核查。可在开始前配置 `productionEvidence` 和 `nativeReplay`，完成正常停服后再执行 `logistics-replay`。完整命令和证据边界见[运行说明](../tools/acceptance/survival-progression/README.md)。

## 旧设备的本地状态

GitHub 提供源码和验证摘要，**不会同步世界、玩家存档或运行数据库**。要接着同一个玩家的进度跑，应在停服状态下私下整体复制下面的测试服目录；必须一起迁移世界/玩家、StarSupply 与 StarCore 数据库、配置和匹配的插件，不能只搬单个 `.dat` 或某一个数据库。

| 用途 | 旧设备路径 |
| --- | --- |
| 当前生存隔离服（首要迁移） | `C:\tmp\starsupply-folia-sqlite-retry-runtime-20261122` |
| 当前构建区域恢复隔离服 | `C:\tmp\starsupply-folia-region-retirement-20261125` |
| 九插件历史完整组合 | `C:\tmp\starsupply-folia-music-full-stack-20261122` |
| 兼容 Core 源码/成品 | `C:\Users\Administrator\Documents\starsupply-deps\starcore-folia` |
| Mineflayer 依赖 | `C:\Users\Administrator\Documents\starsupply-deps\minecraft-client-1.21.11\node_modules\mineflayer` |
| Pathfinder 依赖 | `C:\tmp\starsupply-survival-progression-client\node_modules\mineflayer-pathfinder` |

当前玩家 `SupplyCook`，离线 UUID `904364cc-bf39-35a0-b688-6cc8a6d846c8`，位置 `[5.499105686866461,49,58.4309376655394]`。保存文件 `starsupply-stage1-world/playerdata/<UUID>.dat` 的 SHA-256 为 `747194DCF7BBF6FAA52996FA9DA2A59939227354612FC69A0F05AC92D0BD24D0`。测试游戏/RCON 端口为 `25729/25739`，仅绑定 loopback；在新设备保持隔离。没有迁移世界时，可继续代码开发和测试，但不能宣称沿用这个生存检查点。

原始日志、测试 JAR 和插件恢复清单在各测试服 `folia-proof/`。结构化证据已加入 `docs/verification/`。旧设备退出前确认无测试 Folia JVM、两个端口关闭、无 pending 插件恢复清单。

## 给下一次 Codex 的接续说明

> 读取 docs/HANDOFF.md、docs/CODE-CLOSURE.md、docs/REQUIREMENTS.md、docs/FOLIA.md 和 docs/verification/workspace-diplomacy-retirement-20261126.json，继续全部剩余阶段。用户选择先完成可运行开发测试、保留实服待验，不自行启动测试服。当前十九份补丁已有 2,075 项 Core 定向回归（12 批、280 套件，其中外交退役专项 28 项）及实际最终 Core 下 177 项 StarSupply 回归通过，均无失败、错误或跳过。第三、六批的内存失败尝试已保留，未计入通过数。领土、国库、城市和外交关系的持久退役已接线，优先完成国家解散共享流程及联盟、军事联盟、实际战争/赔款退役；其他模块公共书本输入的物品恢复也为 P1。其后处理圈地派生通知、真实运兵/港口、伤兵回补、学说实效、雇佣兵/社交/邮件线程和生命周期，以及预算/演习运维、旧账、归档容量和离线世界。演习保存与唯一结算已在第十一份补丁完成。当前 Core 全仓干净 verify、最新 MySQL 和实服门槛继续待验。保留本地 Core 改动和历史证据，只同步 StarSupply codex/strategic-logistics，不推 Core、不合并 main。
