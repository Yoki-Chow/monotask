# 行动（actions）

原子行动列表与等待分段：完成即出列并按归档方式处理（默认自动归档），恢复走原路回盒。上游判据：[features/actions.md](../../../../features/actions.md)。既有范本：`test/full_ui_test.dart`「行动完成」用例。

## Sub-features

- `action-list` 行动列表（`actionList`）：有日程在前、无日程在后。
- `waiting-segment` 等待分段（`waitingList`）：`find.text('等待中')` 切换，等待项不显示完成点。
- `complete-autoarchive` 完成点（`completeDot`，重复句柄用 `.first`）：完成即出列；`archiveMode != 'manual'` 时直达归档。
- `recurrence` 周期循环派生（`transition.dart:196-231`）：完成的循环行动旧实例**绕过 archiveMode** 直达 archived，派生新实例（新 UUID、scheduledAt +N 天、tagIds 复制）。**无 UI 创建/编辑循环的入口**（详情只读展示，全库仅 seed.dart 能造数）——造数用 `db.createItem(recurrenceRule: ...)` 直写或套用 seed。
- `tag-filter` 标签筛选条（`tagFilter-<id>` 前缀）：筛选行动/等待列表，父项目按 `watchActionsTagged` 展开。
- `restore` 归档页「恢复」按钮：回原 kind 的 active（见 boxes.md 归档段）。
- `search-entry` 全局搜索入口在本页头部（`globalSearch`，语义属 search，建图前用 full_ui_test 搜索用例覆盖）：结果页含类型 chip（`searchKind-<kind>`）与标签筛选。

## How to get to it (user POV)

- 侧栏「行动」（nav-item-0）。头部「行动 / 等待中」分段切换。

## Driving it with widget-test harness

Preconditions: 内存库。独立行动用 `db.createItem(kind: Kind.action, title: '买猫粮')`；等待项走判断归类（judge.md）或 `TransitionService.classify(id, ToWaiting())`。

- **列表可见。** pump 起后 nav-item-0。可观察：`actionList` 存在且 `find.text('买猫粮')` 命中。
- **完成即出列。** 点 `find.byKey(Key('completeDot')).first`，`pump(200ms)` + `pump`。可观察：标题从行动列表消失。
- **自动归档。** 上一步后去沉淀页点 `boxArchive`。可观察：归档列表出现该标题（默认 archiveMode=auto，completed → archived）。
- **恢复原路。** 点归档项的 `find.text('恢复')`。可观察：归档消失；回行动页标题重现；`db.taskItemById(id)` 的 status == active、kind 仍 action。
- **等待分段。** 造一条 waiting 项，nav-item-0 后点 `find.text('等待中')`。可观察：`waitingList` 中命中标题，条目无 `completeDot`（等待不可完成，只可详情删除/回炉）。

## Gotchas

- `completeDot` 每行一个，必须 `.first`（或按父级范围查找）。
- 完成后的去向取决于 `local_meta.archiveMode`（默认自动归档；'manual' 时停在 completed 待手动归档）——验证手动模式前先 `db.metaSet('archiveMode', 'manual')`。**循环行动例外**：旧实例无论何种模式都直达 archived，新实例即时派生——验证循环时完成「每周复盘」（seed 自带）后归档里应出现旧实例、行动列表应出现 +7 天的新实例。
- 等待项的完成路径是「等待结束确认」而非勾选：列表层无完成点，属语义约束不是 UI 缺陷。
- 行动排序：scheduledAt 升序、无日程靠后（updatedAt 降序）——多行动断言顺序时按此预期。
- 上游日程月网格视图、系统日历镜像、Saved View、循环天数编辑入口**源码未实现**（详情页只读展示循环字段），验证时按未实现点名跳过。
