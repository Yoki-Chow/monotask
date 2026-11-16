# 判断（judge）

收件箱逐张过卡五选归类：行动 / 项目 / 等待 / 未来可能会 / 垃圾箱；确认即落库，跳过不动状态，可撤回上一张。引导模式为 GTD 分支问题链，终点选择即提交。上游判据：[features/judge.md](../../../../features/judge.md)。既有范本：`test/full_ui_test.dart`「判断主环」用例、`test/judge_guide_test.dart` 判据 9-17 全量。

## Sub-features

- `deck-open` 判断入口（收集页 `openJudge`），空收件箱禁用。
- `classify-five` 五选归类：`judgeToAction` / `judgePickProject`→`judgeProjectOption-<projectId>` 或 `judgeNewProject`（即点即过卡）/ `judgeToWaiting` / `judgeToSomeday` / `judgeToTrash`（删除路径一）。
- `card-editing` 卡片编辑：`judgeEdit` → `judgeTitleField` / `judgeNoteField` → `judgeEditSave`（空标题禁用）/ `judgeEditCancel`；保存即写库并回写快照。
- `card-tags` 卡片打标签：`judgeTagsToggle` 开标签选择器；仅归类为行动/项目时 tagIds 落库，其余去向丢弃。
- `guide-mode` 模式切换：`choice-judgeMode-normal` / `choice-judgeMode-guide`，进入默认普通、切换即时生效、不跨会话保留。
- `guide-chain` 问题链：Q1 `guideQ1Action`/`guideQ1NoAction` → Q1b `guideQ1bSomeday`/`guideQ1bReference`/`guideQ1bTrash`；Q2 `guideQ2Multi`（= 新建项目）/`guideQ2Single`；Q3 `guideQ3Now`/`guideQ3Delay`/`guideQ3Delegate`（= 等待）。
- `guide-exec` 执行页：`guideExecTimer`（02:00 → 时间到）、`guideExecProject-<projectId>`（可再点取消，不能新建）、`guideExecDone`。
- `guide-delay` 延迟页：`guideDelayToday`/`guideDelayTomorrow`/`guideDelayDayAfter`/`guideDelayClearDate`、`guideDelayProject-<projectId>`、`guideDelayNewProject`、`guideDelayDone`。
- `guide-back` 返回上一级：`guideBack`（第一问 `qAction` 无上一级）。
- `skip` 跳过：只移指针不改状态（两模式任意步共享 `judgeSkip`），跳过项留在收件箱。
- `undo` 撤回上一张：已归类项回队首并回炉 inbox；立即执行的卡从 completed 直达 inbox；新建项目走项目回炉。
- `queue-snapshot` 队列是进入判断时的快照（LIFO，新收集在前），判断中新收集不插队。
- `auto-exit` 最后一张处理完自动退出回收集列表；`judgeExit` 手动退出。

## How to get to it (user POV)

- 收集页（nav-item-2）→「判断」按钮 → 卡组占中列，顶部显示 `n / total` 与 普通/引导 模式切换。
- 引导链：这是什么？需要采取行动吗？→ 需要归入什么 / 多步骤 / 立即·延迟·指派 → 执行页 / 延迟页。

## Driving it with widget-test harness

Preconditions: 内存库收集 ≥3 条（`db.captureInboxItem`），pump 起 App。队列顺序 = 收件箱列表序（最新在前）。引导测试范本：`test/judge_guide_test.dart`（`enterGuide` helper = `openJudge` → `choice-judgeMode-guide` → settle）。

- **进卡组。** 点 `openJudge`，`pump`。可观察：`judgeCard` 出现，卡面标题 = 最新一条；默认普通模式（`judgeToAction` 在）。
- **跳过。** 点 `judgeSkip`。可观察：卡面切到下一条（`find.text` 命中第二新的标题）。
- **归类行动。** 点 `judgeToAction`。可观察：推进下一张；行动页（nav-item-0）出现该标题。
- **撤回。** 点 `judgeUndo`。可观察：上一张回队首（当前卡面变回它）；DB 侧该项 kind/status 回 inbox。
- **归类等待。** 点 `judgeToWaiting`。可观察：行动页切「等待中」分段（`find.text('等待中')` 点按）后出现该标题。
- **归项目。** 先在项目页造一个项目，进卡组点 `judgePickProject` → 点 `judgeProjectOption-<projectId>`。可观察：该条成为项目子行动（`db.watchChildren(projectId)` 命中）。
- **新建项目。** `judgePickProject` → `judgeNewProject`：卡片本身转 kind=project（title 不变、id 不变）；判据 12 需先 `judgeEdit` 改标题再走此链。
- **切引导。** 点 `choice-judgeMode-guide`：当前卡进入第一问文案「这是什么？需要采取行动吗？」；`judgeExit` 后再 `openJudge` 仍默认普通（判据 9）。
- **引导 Q1b 三终点。** `guideQ1NoAction` → `guideQ1bSomeday`/`guideQ1bReference`/`guideQ1bTrash`：选择即过卡无弹窗；reference 是 kind=reference 唯一到达路径（判据 10）。trashed 条目 `searchItems` 查不到，断言用 `db.taskItemById(id)`。
- **执行页。** `guideQ1Action`→`guideQ2Single`→`guideQ3Now`：`guideExecTimer` 显示 `02:00`；`pump(Duration(minutes: 2))` 后 `find.text('时间到')` 且 DB 零变化；关联 `guideExecProject-<id>` 后 `guideExecDone` = action+completed+parentID（判据 14）。
- **延迟页。** `guideQ3Delay`：不选直接 `guideDelayDone` = 无日程行动；`guideDelayToday` = 当天 09:00 落 scheduledAt（日程视图未实现，以字段值断言）；挂 `guideDelayProject-<id>` = 子行动；`guideDelayNewProject` = 卡转项目且日期忽略（判据 15）。
- **返回上一级。** `guideBack` 逐级回退（exec→qNext→qMulti→qAction）；换卡/撤回后 GuideFlow 按 `guide-<item.id>` key 重建，状态归零。
- **垃圾箱（删除路径一）。** 点 `judgeToTrash`，`pump(300ms)` + `pump`。可观察：沉淀页（nav-item-3）→ `boxTrash` 回收站列表出现该条；多盒子巡览经 `backToBoxes` 返回。
- **自动退出。** 队列耗尽。可观察：`judgeCard` findsNothing，回到收集列表；被跳过的条目仍在收件箱。

## Gotchas

- 队列是进入瞬间的快照：判断中再收集的新条目不进本轮，退出后列表可见——验证这点要在进卡组后再 `captureInboxItem` 一条。
- `judgeUndo` 只回退已归类动作（无历史时禁用）；跳过不可撤回；撤回立即执行的卡依赖 toInbox 放行 completed。
- `judgeToTrash` 后要给动画两拍（300ms + 再 pump），否则断言「消失」会假失败。
- 执行页倒计时必须 tick 计数（Timer.periodic）：Stopwatch/DateTime.now() 差值在 fake async 走真实时钟，`pump(2min)` 会假失败。
- 执行/延迟页内容较长，共享 `judgeSkip`/`judgeUndo` 行可能被推出 600px 测试视口：tap 前先 `ensureVisible`。
- 引导/延迟页「新建项目/新建为项目」即点即提交，无确认弹窗；项目不带日程，日期被忽略。
- `searchItems` 不含垃圾箱条目；盒子巡览进二级视图后入口行不在树里，走 `backToBoxes` 返回。
- 侧栏收集徽标 = `watchInbox` 实时计数，可作跨页副证。
- 上游判据 3（归属互斥：已挂项目的卡仍可选未来可能会/垃圾箱）与判据 6（LIFO/FIFO 切换持久化，源码仅 LIFO 快照）**源码未实现**，验证时按未实现点名跳过，不追判据；设置页 `reliefExit`（减压出口）是死开关——collect_page 从不读取，点了没有行为（产品差距，报告里点名）。
