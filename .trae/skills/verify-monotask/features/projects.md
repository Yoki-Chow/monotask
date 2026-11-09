# 项目（projects）

行动的容器：新建项目（prompt）、进入项目挂子行动、降级回炉脱离挂载。上游判据：[features/projects.md](../../../../features/projects.md)。既有范本：`test/full_ui_test.dart`「项目」用例。

## Sub-features

- `create-project` `newProject` → prompt（`promptInput` + `promptConfirm`）。
- `project-list` `projectList` 列出 kind=project 的 active 项。
- `children` 项目内 `projectChildren` + `newChildInput` + `addChild` 挂子行动（parentID 指向项目）。
- `demote` `demoteProject` 项目回炉收件箱，子行动脱离挂载（parentID 置空）。
- `back` `backToProjects` 返回项目列表。

## How to get to it (user POV)

- 侧栏「项目」（nav-item-1）→「新建项目」→ 输入名称确认；点项目进入子行动列表。

## Driving it with widget-test harness

Preconditions: 内存库，pump 起 App 后 nav-item-1。

- **新建项目。** 点 `newProject`，`pump(300ms)`；`enterText(promptInput, '装修')`；点 `promptConfirm`，`pump(400ms)`。可观察：`projectList` 中 `find.text('装修')` 命中。
- **进入项目。** 点项目标题，`pump(100ms)`。可观察：`projectChildren` 出现。
- **挂子行动。** `enterText(newChildInput, '量尺寸')` → 点 `addChild`。可观察：`find.text('量尺寸')` 命中；DB 侧 `(await db.watchChildren(project.id).first).single` 的 parentID == project.id。
- **降级回炉。** 点 `demoteProject`。可观察：回 `projectList`；`db.taskItemById(child.id)` 的 parentID 为 null；`(await db.watchInbox().first)` 含项目标题（项目 kind 回 inbox）。

## Gotchas

- prompt 是动画层：`newProject` 后 `pump(300ms)`、确认后 `pump(400ms)`，拍数不足会假失败。
- 子行动挂载的判据在 DB 侧（parentID），列表命中只是可见性副证——两层都要断言。
- 降级语义是「项目变成收件箱一条 + 子行动脱离」，不是删除：项目标题应出现在收件箱。
- 判断卡组的项目归类（`judgePickProject`）产生的也是子行动，归属 judge.md 驱动配方。
