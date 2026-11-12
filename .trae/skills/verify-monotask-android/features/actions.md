# 行动（actions）· 安卓端

原子行动的执行清单：行动/等待中两分段，点完成即自动归档，恢复回原盒。上游判据：[features/actions.md](../../../../features/actions.md)。配方就绪，integration test 待按本配方落地。

## Sub-features

- `action-list` 行动列表：kind = action 的活跃条目。
- `waiting-seg` 等待中分段：kind = waiting 的条目独立成段。
- `complete-archive` 点完成圆点即完成 + 自动归档（离开行动列表）。
- `restore-box` 归档详情恢复：回原盒（行动回行动、等待回等待）。

## How to get to it (user POV)

- 侧栏 `行动`（nav-item-0）；列表上方分段切换「行动 / 等待中」。

## Driving it with integration-test harness

Preconditions: 真实 App 已起（`app.main([])`）；用种子条目（「买猫粮」为 action、「回复张老师关于家长会的事」为 waiting）或经判断卡组归类自造条目。

- **看行动列表。** 默认「行动」分段。可观察：`actionList` descendant 出现种子行动标题。
- **切等待分段。** 点 `find.text('等待中')`，`pump(100ms)` + `pump()` 两拍（流驱动视图首帧空态）。可观察：`waitingList` 出现等待条目标题。
- **完成即归档。** 点 `completeDot`（列表内重复，`.first`），`pump(300ms)`。可观察：该条从 `actionList` 消失（断言限定 descendant，右栏详情仍显示标题不算）；沉淀页 → `boxArchive` 归档列表出现该标题。副作用：二开文件库该条 status = completed（归档视图投影）。
- **恢复回原盒。** 归档列表点该条进详情 → 恢复操作。可观察：回到行动列表原分段；二开查询 status = active。

## Gotchas

- 「消失」断言必须限定在对应列表 Key 的 descendant 内——右栏/详情会继续显示该标题。
- 完成与归档是一次操作两态投影：不要断言「完成后仍在列表但打勾」，语义就是离开列表。
- 切分段是流驱动视图：断言前 `pump(100ms)` + `pump()` 两拍（集成测试真时钟下同样需要）。
