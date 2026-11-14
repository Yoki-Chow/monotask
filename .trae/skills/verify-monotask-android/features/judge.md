# 判断（judge）· 安卓端

收件箱逐张过卡五选归类：行动 / 项目 / 等待 / 未来可能会 / 垃圾箱；确认即落库，跳过不动状态，可撤回上一张。上游判据：[features/judge.md](../../../../features/judge.md)。配方就绪，integration test 待按本配方落地。

## Sub-features

- `deck-open` 判断入口（收集页 `openJudge`），空收件箱禁用。
- `classify-five` 五选归类：`judgeToAction` / `judgePickProject`→`judgeProjectOption-<projectId>` / `judgeToWaiting` / `judgeToSomeday` / `judgeToTrash`（删除路径一）。
- `skip` 跳过：只移指针不改状态，跳过项留在收件箱。
- `undo` 撤回上一张：已归类项回队首并回炉 inbox。
- `queue-snapshot` 队列是进入判断时的快照（LIFO，新收集在前），判断中新收集不插队。
- `auto-exit` 最后一张处理完自动退出回收集列表；`judgeExit` 手动退出。

## How to get to it (user POV)

- 收集页（nav-item-2）→「判断」按钮 → 卡组占中列，顶部显示 `n / total`。

## Driving it with integration-test harness

Preconditions: 空库基线上先经 UI 收集 ≥3 条（走 collect.md 配方，或依赖种子 3 条演示条目——标题已知可直接断言）；`app.main([])` 起真实 App。队列顺序 = 收件箱列表序（最新在前）。

- **进卡组。** 点 `openJudge`，`pump(300ms)`。可观察：`judgeCard` 出现，卡面标题 = 最新一条。
- **跳过。** 点 `judgeSkip`。可观察：卡面切到下一条（`find.text` 命中第二新的标题）。
- **归类行动。** 点 `judgeToAction`。可观察：推进下一张；行动页（nav-item-0）`actionList` descendant 出现该标题。副作用：进程内二开文件库 `searchItems('<标题>')` kind = action。
- **撤回。** 点 `judgeUndo`。可观察：上一张回队首（当前卡面变回它）；二开查询该条 kind/status 回 inbox。
- **归类等待。** 点 `judgeToWaiting`。可观察：行动页切「等待中」分段（`find.text('等待中')` 点按）后出现该标题。
- **归项目。** 先在项目页造一个项目，进卡组点 `judgePickProject` → 点 `judgeProjectOption-<projectId>`（id 可从二开查询 `searchItems` 拿到）。可观察：该条成为项目子行动（`db.watchChildren` 语义 → 一次性查询子行动命中）。
- **垃圾箱（删除路径一）。** 点 `judgeToTrash`，`pump(300ms)` + `pump` 一拍。可观察：沉淀页（nav-item-3）→ `boxTrash` 回收站列表出现该条。
- **自动退出。** 队列耗尽。可观察：`judgeCard` findsNothing，回到收集列表；被跳过的条目仍在收件箱。

## Gotchas

- 队列是进入瞬间的快照：判断中再收集的新条目不进本轮，退出后列表可见——验证要在进卡组后再提交一条。
- `judgeUndo` 只回退已归类动作（无历史时禁用）；跳过不可撤回。
- `judgeToTrash` 后要给动画两拍（300ms + 再 pump），否则断言「消失」假失败。
- 判断入队前提收件箱非空：用种子条目时注意 `pm clear` 后首启才有种子，重复启动不清库。
