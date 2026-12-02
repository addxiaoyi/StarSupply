# T26 局部回归交接

日期：2026-12-02，Asia/Shanghai。

## 可移植检查点

StarCore WIP 源码快照已推到分支 `codex/t26-wip-handoff-20261202`，提交 `ce4052837d1582ade3d3853d5425482cb09e9ee5`。快照提交了 838 个文件，包含多阶段累积的生产源码和测试。

该分支是便于设备迁移的源码快照，不是完成的 T26 补丁或发布候选。它以浅克隆的 StarCore `main` 提交 `f769e62799e769a18fe51305b545869a17f80cd1` 为基线，而 T25 固定基点 `9e380d62fd94cdc54f6f703ea09e14f575660f18` 不是该 HEAD 的祖先。因此不要把 T25 补丁直接应用到 WIP 分支，也不要将此快照描述为 T25 的已验证后继。`target/t26-proposed` 与 `target/t26-validation` 被 `.gitignore` 排除，没有随 WIP 推送。

原设备的 `C:\Users\Administrator\Documents\starsupply-deps\starcore-folia` 工作树以浅克隆的 StarCore `main` 提交 `f769e62799e769a18fe51305b545869a17f80cd1` 为基线，T25 固定基点 `9e380d62fd94cdc54f6f703ea09e14f575660f18` 不是该 HEAD 的祖先。该工作树有 372 个已修改跟踪文件和 457 个未跟踪项，覆盖多阶段源码与测试。它不能直接作为 T25 后的已验证累计补丁，也没有被加入本次 StarSupply 推送。

原设备上的 `target/t26-proposed` 与 `target/t26-validation` 未纳入 GitHub。验证目录中有 72 个阶段目录，发布记录包含编译 class 和备份，不是可移植源码增量。不能仅凭这些日志重建完整 T26。

## 已核对的局部回归

下列五组最终结果的 `manifest.json` 标记为 `passed`，每组使用 96 MiB 堆、SerialGC、单处理器，退出码为 0。机器摘要保存计数、套件名以及结果、日志和 XML 报告的 SHA256。

| 验证批次 | 测试项 | 套件 |
| --- | ---: | ---: |
| `t26-peace-contracts-03` | 45 | 2 |
| `t26-command-legacy-02` | 37 | 1 |
| `t26-retirement-01` | 23 | 1 |
| `t26-runtime-regression-01` | 15 | 2 |
| `t26-army-adapter-regression-01` | 18 | 1 |
| 合计 | 138 | 7 |

这只是有限的回归记录，不覆盖所有阶段、完整构建或最终验收。原设备报告和完整日志未复制到 StarSupply，因为现有工作树无法证明这些验证对应一个可导出的 T26 源码快照。

## 下一步

新设备可按 [开发交接文档](../../HANDOFF.md) 中的 PowerShell 步骤分别克隆 StarSupply 和 StarCore WIP 分支。StarCore 后续整理需要完整历史下核对 T25 到 WIP 的差异，确认基线、恢复遗漏证据，再逐阶段审查和验证。所有验证继续采用串行和低堆配置，避免同时运行多个 JVM。
