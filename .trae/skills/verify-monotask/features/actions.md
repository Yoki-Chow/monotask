# 行动（actions）

原子行动列表与等待分段：完成即出列并按归档方式处理（默认自动归档），恢复走原路回盒。上游判据：[features/actions.md](../../../../features/actions.md)。既有范本：`test/full_ui_test.dart`「行动完成」用例。

## Sub-features

- `action-list` 行动列表（`actionList`）：有日程在前、无日程在后。
- `waiting-segment` 等待分段（`waitingList`）：`find.text('等待中')` 切换，等待项不显示完成点。
- `complete-autoarchive` 完成点（`completeDot`，重复句柄用 `.first`）：完成即出列；`archiveMode != 'manual'` 时直达归档。
- `restore` 归档页「恢复」按钮：回原 kind 的 active（见 boxes.md 归档段）。
- `search-entry` 全局搜索入口在本页头部（`globalSearch`，语义属 search，建图前用 full_ui_test 搜索用例覆盖）。
- `search-filters` 搜索态筛选：输入查询后出现类型 chips `searchKind-all|inbox|action|project|someday|waiting|reference` 与标签条 `searchTag-<tagId>`；非搜索态列表上方有 `tagFilter-<tagId>`（TagFilterRow 无标签时整体不渲染）。

## How to get to it (user POV)

- 侧栏「行动」（nav-item-0）。头部「行动 / 等待中」分段切换。

## Driving it with widget-test harness

Preconditions: 内存库。独立行动用 `db.createItem(kind: Kind.action, title: '买猫粮')`；等待项走判断归类（judge.md）或 `TransitionService.classify(id, ToWaiting())`。

- **列表可见。** pump 起后 nav-item-0。可观察：`actionList` 存在且 `find.text('买猫粮')` 命中。
- **完成即出列。** 点 `find.byKey(Key('completeDot')).first`，`pump(200ms)` + `pump`。可观察：标题从行动列表消失。
- **自动归档。** 上一步后去沉淀页点 `boxArchive`。可观察：归档列表出现该标题（默认 archiveMode=auto，completed → archived）。
- **恢复原路。** 点归档项的 `find.text('恢复')`。可观察：归档消失；回行动页标题重现；`db.taskItemById(id)` 的 status == active、kind 仍 action。
- **等待分段。** 造一条 waiting 项，nav-item-0 后点 `find.text('等待中')`。可观察：`waitingList` 中命中标题，条目无 `completeDot`（等待不可完成，只可详情删除/回炉）。
- **类型与标签筛选。** `globalSearch` 输入关键词 → `searchResults` 出现 → 逐个点 `searchKind-*`（selected chip 是空操作，点其余切换）→ 点 `searchTag-all`；清空查询退出搜索态后点 `tagFilter-<tagId>`（需已有标签）再点 `tagFilter-all` 还原。

## Gotchas

- `completeDot` 每行一个，必须 `.first`（或按父级范围查找）。
- 完成后的去向取决于 `local_meta.archiveMode`（默认自动归档；'manual' 时停在 completed 待手动归档）——验证手动模式前先 `db.metaSet('archiveMode', 'manual')`。
- 等待项的完成路径是「等待结束确认」而非勾选：列表层无完成点，属语义约束不是 UI 缺陷。
- 行动排序：scheduledAt 升序、无日程靠后（updatedAt 降序）——多行动断言顺序时按此预期。
