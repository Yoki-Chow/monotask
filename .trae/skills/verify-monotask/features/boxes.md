# 沉淀（boxes）

不活跃事务容器页：盒子汇总卡 + 归档 + 全局唯一回收站 + 回顾/统计入口；条目详情删除（删除路径二）也在此取证。上游判据：[features/boxes.md](../../../../features/boxes.md)、[features/archive.md](../../../../features/archive.md)。既有范本：`test/full_ui_test.dart`「详情页删除」用例。

## Sub-features

- `summary-cards` 四张汇总卡 `boxSomeday` / `boxReference` / `boxArchive` / `boxTrash`，实时计数（`n 条`）。
- `box-lists` `somedayList` / `referenceList`，someday 项有「升级为行动」。
- `archive-view` `archiveList` 按 updatedAt 月份分组，每项「恢复」回原盒；`archiveSearch` 局部检索（标题+正文，大小写不敏感）。
- `trash-view` `trashList`（全局唯一回收站入口），每项「恢复」回收件箱（回炉），`emptyTrash` 清空。
- `detail-delete` 条目详情页 `detailDelete`（删除路径二）：详情是右侧 Sheet（非常驻右栏），`shad_sheet_close_icon` 关闭；archived 项禁直删。
- `review-stats-entry` `boxReview` / `boxStats` 占位入口（内容形态 MVP 后制定，只验可达与占位文案）。

## How to get to it (user POV)

- 侧栏「沉淀」（nav-item-3）→ 汇总卡进入各盒；盒内「返回沉淀」（`backToBoxes`）。

## Driving it with widget-test harness

Preconditions: 内存库；someday/trash 项用 `db.createItem(kind: Kind.someday, ...)` + `TransitionService.trash(id)` 等正式路径造。

- **汇总计数。** pump 起 nav-item-3。可观察：`boxSomeday` 卡内文本 `1 条`（按实际造数断言）。
- **进 someday 盒。** 点 `boxSomeday`。可观察：`somedayList` 命中标题；点「升级为行动」后该条进 `actionList` 且 kind == action。
- **归档分组与恢复。** 点 `boxArchive`。可观察：`archiveList` 出现月份分组标题（`monthLabel(updatedAt)`）；点「恢复」后条目回原盒（见 actions.md restore 步）。
- **回收站恢复（回炉）。** 点 `boxTrash`。可观察：`trashList` 命中；点「恢复」后条目消失并出现在收件箱（`db.searchItems('<标题>')` 命中，kind/status 回 inbox，一次性查询）。
- **清空回收站。** 点 `emptyTrash`，`pump`。可观察：`trashList` findsNothing 或空态文案；DB 侧被清条目 `db.taskItemById(id)` 为 null（物理删除，一次性查询）。
- **详情删除（删除路径二）。** 盒列表点条目标题开右栏详情 → 点 `detailDelete`，`pump(200ms)`。可观察：条目从当前盒消失、`boxTrash` 中出现。
- **占位入口。** 点 `boxReview` / `boxStats`。可观察：占位卡片文案出现（「回顾的具体形态…」/「统计为占位入口…」），`backToBoxes` 可返回。

## Gotchas

- 回收站入口全局唯一在沉淀页；删除全局只有两条路径（判断选垃圾箱、详情页删除）——别在列表上找滑删/右键删除，不存在。
- **`emptyTrash` 无确认弹窗**，点击即物理清除（`purgeAllTrashed` 写 tombstone，不可逆）：live exe 上绝对不可点；harness 里也只在内存库上点。
- 回收站「恢复」语义 = 回炉收件箱（重新判断），归档「恢复」= 回原盒 active：两处按钮同文案不同语义，断言别搞混。
- 归档分组键是 updatedAt 的月份标签，不是完成时间；造跨月数据要回写 updatedAt（seed.dart 有先例）。上游归档判据中的排序切换、批量恢复、懒加载**源码未实现**（仅 updatedAt 分组 + 单项恢复 + 全量加载），验证时按未实现点名跳过。
- `boxReview` / `boxStats` 是占位入口：点击有响应、显示占位卡，`backToBoxes` 可返回；不要把「入口可达」报成回顾/统计功能通过。
- 启动时 `purgeExpiredTrash(trashCycleDays)` 会清过期项：涉及回收站的 live exe 截图注意默认 30 天周期。
- **B1（产品缺陷，2026-11-10 审计在案）**：归档检索无匹配时整页被空态替换，搜索框随之消失且过滤词粘滞在页面 State（返回沉淀重进不复位，唯一复位是切走导航页）——驱动检索用例结束务必切导航复位，别在检索态里继续找 archiveSearch。
- **B2（产品缺陷，在案）**：`emptyTrash` 无确认弹窗，一键物理清空全部回收站——只在内存库驱动，live exe 严禁点击。
