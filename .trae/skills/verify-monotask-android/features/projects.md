# 项目（projects）· 安卓端

行动的容器（PARA）：项目列表、新建（prompt 输入）、子行动挂载、项目降级回炉为普通行动。上游判据：[features/projects.md](../../../../features/projects.md)。配方就绪，integration test 待按本配方落地。

## Sub-features

- `project-create` 新建项目（`newProject` → `promptInput` → `promptConfirm`）。
- `child-mount` 项目详情挂子行动（`addChild` / `newChildInput`），子行动随项目状态降级。
- `demote` 项目降级回炉：项目变普通行动回行动列表。

## How to get to it (user POV)

- 侧栏 `项目`（nav-item-1）→ 项目列表 → 点项目进详情（`projectChildren` 子行动区）。

## Driving it with integration-test harness

Preconditions: 真实 App 已起；种子含项目「换新笔记本电脑」「五一家庭旅行」（含子行动）可直接断言。

- **看项目列表。** nav-item-1。可观察：`projectList` descendant 出现种子项目标题。
- **新建项目。** 点 `newProject`、`enterText(promptInput, '<项目名>')`、点 `promptConfirm`，`pump(400ms)`。可观察：`projectList` 出现新项目。副作用：二开文件库 `searchItems('<项目名>')` kind = project。
- **挂子行动。** 点项目进详情 → `enterText(newChildInput, '<子行动>')` → 点 `addChild`，`pump(300ms)`。可观察：`projectChildren` 出现该子行动。
- **降级回炉。** 项目详情点 `demoteProject`，`pump(400ms)`。可观察：`projectList` 该项目消失；行动页 `actionList` 出现该标题。副作用：二开查询 kind = action。
- **返回。** `backToProjects` 回列表。

## Gotchas

- 新建项目走 prompt 弹层：动画路径 `pump(400ms)`；prompt 未消就断言会假失败。
- 种子项目自带子行动（列出候选机型与评测等）：断言挂载用自定义唯一标题。
- 降级后项目子行动跟随降级语义（子行动变普通行动）：以行动列表 + 二开查询双重断言。
