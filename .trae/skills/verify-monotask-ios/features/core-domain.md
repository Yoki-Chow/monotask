# core-domain 领域行为（MonotaskCore）

苹果端的行为级主面：收集写入、判断五选归类、盒子投影、完成/归档/回炉、回收站清理、迁移、HLC 时钟。判据出处 = 仓库根 [features/](../../../../features/README.md) 各模块「完成判据」（与 Flutter 端共用同一份契约，语义对齐以两侧实际实现互为参照，见 [DECISIONS.md](../../../DECISIONS.md) 2026-11-10 第 4 条）。

## Sub-features

- 收集写入（capture）：`AppDatabase.capture` 落 inbox 全字段；deviceId 生成与持久。
- 判断归类（classify）：`TransitionService.classify` 五选（行动/项目/等待/沉淀/垃圾箱），状态机校验 + 回滚 + hlc 前进。
- 完成/归档/回炉（transitions）：complete → archive 往返、project 降级整批打标、循环行动派生新例。
- 盒子投影（projections）：`Projections.watch*` 各 kind × status 切片互不混盒、排序契约。
- 回收站清理（purge）：`purgeExpiredTrash` 周期语义（严格 `<`、0 = 永不）+ tombstone 先行。
- 全局搜索（search）：标题/备注大小写不敏感、归档参与、垃圾箱排除。
- 迁移（migration）：v1 文件升 v2 补 parentID 不丢行；重开不重跑。
- HLC（hlc）：单调、毫秒内序、格式往返、拒绝坏值。

## How to get to it (user POV)

不可直达——这是 UI 之下的领域层；用户经由收集/判断/各盒子间接触达。行为变更的证据以本层测试为权威。

## Driving it with swift test

Preconditions: `app/apple` 下执行；指纹文件陷阱已解（SKILL.md 环境硬约束 3）；单批次运行。

```sh
cd app/apple
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer swift test --package-path core 2>&1 | tail -3
# 期望: Executed 38 tests, with 0 failures
```

测试文件 ↔ 判据映射（改某模块后至少跑对应 Suite）：

| Suite（文件） | 覆盖 | 上游判据 |
|---|---|---|
| `AppDatabaseTests` | capture 全字段落库、deviceId、外键、七契约表、文件库持久、项目硬删子行动 parentID 置空、tags.parentID 列 | collect / data-sync / projects / tags |
| `TransitionTests` | classify 五选 + 校验 + 回滚、complete/archive/trash/restore、循环行动派生、项目降级整批 | judge / actions / boxes / projects |
| `ProjectionTests` | watch* 盒子切片、日程优先排序、标签归集（直挂/父项目）、搜索、editFields keep/set/显式清空、purge 周期 | actions / boxes / tags / search / settings |
| `MigrationTests` | v1→v2 升级、重开不重跑 | data-sync |
| `HlcTests` | 单调、序、格式、坏值 | data-sync |
| `AppTabTests` | Tab 顺序与默认落点（壳层契约） | 壳层 |

只跑一个 Suite：`swift test --package-path core --filter <Suite名>`；单例加 `--filter <Suite>/<test>`。

## Gotchas

- 造数只走正式写入面（`capture` / `createItem` / `TransitionService` / `TestHelpers.seedItem`）；`seedItem` 直插是测试基建特权，业务测试别模仿绕状态机。
- `ItemsFeed` 首值即当前快照（ValueObservation 立即发射）；断言前变更 DB 后需重新迭代新 feed，旧迭代器不自动续发。
- 文件库测试一律用 `TestHelpers.tempDatabasePath()`（helper 自建临时目录；2026-11-14 修过目录缺失 → SQLITE_CANTOPEN 的潜伏 bug）。
- `purgeExpiredTrash` 到期是严格小于 cutoff；`cycleDays: 0` 恒 0 条（永不清理）。
- `classify → toProjectAction` 只校验目标 kind=project（不查 status），与 Flutter 端语义一致，别按理想契约断言。
- 同毫秒多条的排序平局：需要确定顺序时用 `seedItem` 回写 `updatedAt` 固定序。
