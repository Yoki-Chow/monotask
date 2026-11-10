# 判断（judge）

收件箱逐张过卡五选归类：行动 / 项目 / 等待 / 未来可能会 / 垃圾箱；确认即落库，跳过不动状态，可撤回上一张。上游判据：[features/judge.md](../../../../features/judge.md)。既有范本：`test/full_ui_test.dart`「判断主环」用例。

## Sub-features

- `deck-open` 判断入口（收集页 `openJudge`），空收件箱禁用。
- `classify-five` 五选归类：`judgeToAction` / `judgePickProject`→`judgeProjectOption-<projectId>` / `judgeToWaiting` / `judgeToSomeday` / `judgeToTrash`（删除路径一）。
- `deck-tags` 卡内标签：`judgeTagsToggle` 开选择器（`tagPickerSearch` / `tagOption-<tagId>` / `pickedTag-<tagId>` / `tagPickerConfirm`），选中的标签仅随行动/项目归类落库，跳过即清空。
- `skip` 跳过：只移指针不改状态，跳过项留在收件箱。
- `undo` 撤回上一张：已归类项回队首并回炉 inbox。
- `queue-snapshot` 队列是进入判断时的快照（LIFO，新收集在前），判断中新收集不插队。
- `auto-exit` 最后一张处理完自动退出回收集列表；`judgeExit` 手动退出。

## How to get to it (user POV)

- 收集页（nav-item-2）→「判断」按钮 → 卡组占中列，顶部显示 `n / total`。

## Driving it with widget-test harness

Preconditions: 内存库收集 ≥3 条（`db.captureInboxItem`），pump 起 App。队列顺序 = 收件箱列表序（最新在前）。

- **进卡组。** 点 `openJudge`，`pump`。可观察：`judgeCard` 出现，卡面标题 = 最新一条。
- **跳过。** 点 `judgeSkip`。可观察：卡面切到下一条（`find.text` 命中第二新的标题）。
- **归类行动。** 点 `judgeToAction`。可观察：推进下一张；行动页（nav-item-0）出现该标题。
- **撤回。** 点 `judgeUndo`。可观察：上一张回队首（当前卡面变回它）；DB 侧该项 kind/status 回 inbox。
- **归类等待。** 点 `judgeToWaiting`。可观察：行动页切「等待中」分段（`find.text('等待中')` 点按）后出现该标题。
- **归项目。** 先在项目页造一个项目，进卡组点 `judgePickProject` → 点 `judgeProjectOption-<projectId>`。可观察：该条成为项目子行动（`db.taskItemById(item.id)` 的 parentID == projectId，一次性查询）。
- **卡内标签。** 点 `judgeTagsToggle`（pump 300ms 等动画）→ 选择器内 `tagPickerSearch` / `tagOption-<tagId>`（选中回显 `pickedTag-<tagId>`）→ `tagPickerConfirm` → 卡面按钮显示「标签 · n」。
- **垃圾箱（删除路径一）。** 点 `judgeToTrash`，`pump(300ms)` + `pump`。可观察：沉淀页（nav-item-3）→ `boxTrash` 回收站列表出现该条。
- **自动退出。** 队列耗尽。可观察：`judgeCard` findsNothing，回到收集列表；被跳过的条目仍在收件箱。

## Gotchas

- 队列是进入瞬间的快照：判断中再收集的新条目不进本轮，退出后列表可见——验证这点要在进卡组后再 `captureInboxItem` 一条。
- `judgeUndo` 只回退最近一次归类（无历史时禁用）；跳过不可撤回。中间夹跳过时，撤回后卡面不等于被撤回项（`_undoLast` 只回炉+回退指针）。
- 跳过会清空当前卡已选标签（`_advance` 重置 `_selectedTags`）。
- `judgeToTrash` 后要给动画两拍（300ms + 再 pump），否则断言「消失」会假失败。
- 侧栏收集徽标 = `watchInbox` 实时计数，可作跨页副证。
