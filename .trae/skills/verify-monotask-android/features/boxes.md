# 沉淀（boxes）· 安卓端

不活跃事务容器：未来可能会 / 参考资料 / 归档 / 回顾 / 统计入口 + 全局唯一回收站。上游判据：[features/boxes.md](../../../../features/boxes.md)。配方就绪，integration test 待按本配方落地。

## Sub-features

- `box-grid` 盒子入口页（nav-item-3）与各盒子列表。
- `archive-monthly` 归档按月份分组。
- `trash-unique` 全局唯一回收站（入口只在沉淀页）；清空回收站。
- `detail-delete` 详情页删除操作（删除路径二）。
- `trash-cleanup` 回收站过期自动清理（启动时按周期执行）。

## How to get to it (user POV)

- 侧栏 `沉淀`（nav-item-3）→ 盒子网格 → 点盒子进列表 → `backToBoxes` 返回。

## Driving it with integration-test harness

Preconditions: 真实 App 已起；回收站/归档内容经真实路径造（判断卡组 `judgeToTrash`、行动完成归档）。

- **盒子可达。** nav-item-3 后依次断言 `boxSomeday` / `boxReference` / `boxArchive` / `boxTrash` / `boxReview` / `boxStats` 各 findsOneWidget（回顾/统计 MVP 仅验入口可达）。
- **进回收站。** 点 `boxTrash`，`pump(100ms)` + `pump()`。可观察：`trashList` 出现此前 `judgeToTrash` 的条目标题。
- **清空回收站。** 点 `emptyTrash`，`pump(400ms)` + `pump()`。可观察：`trashList` 空态文案出现；二开文件库查询该条 status 仍 trashed 但 deletedAt 触发硬删语义——以列表空态+重启后不复现为准（清理语义走启动路径）。
- **详情删除（路径二）。** 收集一条 → 条目进详情 → `detailDelete`，`pump(400ms)`。可观察：条目进回收站（`boxTrash` 列表出现）。
- **归档月份分组。** 完成 ≥1 条行动后进 `boxArchive`。可观察：分组标题为月份文案，条目挂其下。

## Gotchas

- 回收站入口全局唯一在沉淀页：别在行动/项目页找删除入口。
- 删除/清空都是动画路径：`pump(400ms)` + 再 pump 一拍，否则「消失」断言假失败。
- 启动自动清理（`purgeExpiredTrash`）在真实 App 每次启动执行：`pm clear` 后首启周期默认 30 天，过期清理行为要靠改系统时间/周期设置驱动，MVP 验证以设置页改周期 + 重启（手动实例 force-stop → am start）取证。
