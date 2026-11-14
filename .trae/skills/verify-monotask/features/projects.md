# 项目（projects）

行动的容器：新建项目（prompt）、进入项目挂子行动、降级回炉脱离挂载。上游判据：[features/projects.md](../../../../features/projects.md)。既有范本：`test/full_ui_test.dart`「项目」用例。

## Sub-features

- `create-project` `newProject` → prompt（`promptInput` + `promptConfirm`）。
- `project-list` `projectList` 列出 kind=project 且 status ∉ {archived, trashed} 的项（completed 项理论上也会列出，UI 无路径置 completed）；整卡可点进详情（`project-card-<id>`），标签筛选条已实现。
- `children` 项目内 `projectChildren` + `newChildInput` + `addChild` 挂子行动（parentID 指向项目）。
- `demote` `demoteProject` 项目回炉收件箱，子行动脱离挂载（parentID 置空）。
- `back` `backToProjects` 返回项目列表。

## How to get to it (user POV)

- 侧栏「项目」（nav-item-1）→「新建项目」→ 输入名称确认；点项目进入子行动列表。

## Driving it with widget-test harness

Preconditions: 内存库，pump 起 App 后 nav-item-1。

- **新建项目。** 点 `newProject`，`pump(300ms)`；`enterText(promptInput, '装修')`；点 `promptConfirm`，`pump(400ms)`。可观察：`projectList` 中 `find.text('装修')` 命中。
- **进入项目。** 点项目标题，`pump(100ms)`。可观察：`projectChildren` 出现。
- **挂子行动。** `enterText(newChildInput, '量尺寸')` → 点 `addChild`。可观察：`find.text('量尺寸')` 命中；DB 侧 `db.taskItemById(child.id)` 的 parentID == project.id（一次性查询）。
- **降级回炉。** 点 `demoteProject`。可观察：回到项目列表（若为唯一项目则空态只有「还没有项目」文案，`projectList` Key 不存在）；`db.taskItemById(child.id)` 的 parentID 为 null；项目标题出现在收件箱（kind/status 回 inbox）。

## Gotchas

- prompt 是动画层：`newProject` 后 `pump(300ms)`、确认后 `pump(400ms)`，拍数不足会假失败。
- 空态无 Key：`projectList`（无项目）与 `projectChildren`（无子行动）只在非空时存在，空态断言用「还没有项目」/「还没有子行动」文案。
- 点项目进入详情优先用 `project-card-<id>`（整卡可点）；有标签时列表上方出现 `projTagFilter-*` 筛选条。
- 子行动挂载的判据在 DB 侧（parentID），列表命中只是可见性副证——两层都要断言。
- 降级语义是「项目变成收件箱一条 + 子行动脱离」，不是删除：项目标题应出现在收件箱。
- 判断卡组的项目归类（`judgePickProject`）产生的也是子行动，归属 judge.md 驱动配方。
- **项目打标签入口不在项目页**：上游判据 5 的 TagPicker 只在右侧 Sheet 详情（`detail_pane.dart`），harness 造数走 `tagSvc.attachTags` 预置（full_ui_test 先例）；上游「底栏第二个 Tab」措辞已过期（现为侧栏，同序）。
- `watchChildren` 只列 **active** 子行动：子行动完成后从项目详情消失但 parentID 仍在——「列表不见 ≠ 脱离挂载」，挂载断言永远以 DB parentID 为准。
- `promptInput`/`promptConfirm` 同键也用于设置页标签弹窗：同屏只开一个弹窗时不冲突，断言时限定作用域防误命中。
