# monotask verification map

本目录是「怎么驱动 monotask」的操作地图，验收语义（做什么、判据是什么）在仓库根 [features/](../../../../features/README.md)。验证一个功能前：先读对应上游 feature 文件的「完成判据」，再按本目录同名文件的配方驱动。上游改判据时，本文件同步改（`/maintain-verification-skill`）。

## Baseline preconditions

- 在 `app/flutter` 下工作；`flutter pub get` 已跑过。
- Doctor 四项通过（见 [../SKILL.md](../SKILL.md) Doctor 段）。
- 每个测试从全新内存库出发（`AppDatabase.memory()`）；需要的初始内容在测试体内用正式写入路径造（`captureInboxItem` / `createItem` / `TransitionService`），不直接 INSERT。
- 证据落在 `.audit/evidence/<feature-id>/<时间戳>-<短标签>/`；INCONCLUSIVE 不是 PASS。

## Driving conventions

- 句柄一律用稳定 `Key`（下表），不点文案坐标；列表内重复句柄加 `.first`。分段切换（行动/等待中）与恢复按钮等少数控件没有 Key，按文案 `find.text('等待中')` 定位——文案即契约的一部分，改文案必须同步本地图。
- 条目详情是右侧 ShadSheet（`app_shell.dart`），不是常驻右栏：点击条目开 Sheet，用 `shad_sheet_close_icon` 关闭。断言「条目消失」要限定列表范围（`find.descendant(of: find.byKey(Key('<list>')), ...)`）——详情 Sheet 会继续显示该条标题，全局 findsNothing 必假失败。
- tap 后 `pump(100ms)`；流驱动视图（切分段 / 进盒子 / 开详情）在断言前 `pump(100ms)` + `pump()` 两拍（首帧 data 为 null 渲染成空态）；删除、新建项目 prompt 等动画路径 `pump(300–400ms)`。
- **DB 侧断言只用一次性查询**（`db.taskItemById(id)` / `db.searchItems('关键词')`）。禁止 `await db.watchX().first`——取消订阅后任何 pump 永久卡死（实测教训）。
- 测试收尾先 `pump(1 天)` 推过 drift stream 缓存 grace-period，再 `await db.close()`；范本 `test/full_ui_test.dart` 的 `closeDb()`。
- 列表顺序断言前用 `pinOrder()`（回写 updatedAt，seed.dart 先例）固定顺序：同毫秒平局会落到随机 UUID 排序。
- 断言「条目消失」要限定范围（`find.descendant(of: find.byKey(Key('<list>')), ...)`）：右栏详情会继续显示该条标题，全局 findsNothing 必假失败。
- 导航句柄：`nav-item-0` 行动 ｜ `nav-item-1` 项目 ｜ `nav-item-2` 收集（默认落点，带收件箱计数徽标）｜ `nav-item-3` 沉淀 ｜ `nav-item-4` 设置。
- 每条驱动步骤断言两层：可见终态（列表出现/消失/分段命中）+ 副作用（DB 行的 status/kind/parentID）。

### 稳定句柄表

| 页面 | 句柄（Key） |
|---|---|
| 壳/导航 | `nav-item-0..4`（左 collapsible 侧栏，同序：行动/项目/收集/沉淀/设置；默认落点收集）；详情 Sheet 关闭 `shad_sheet_close_icon`。⚠️ 侧栏折叠开关与自绘标题栏窗口控制按钮**没有稳定 Key**（UI 打磨 272cd74 引入，harness 无法驱动；真实点击校验走坐标，见 SKILL.md 环境事实） |
| 收集 | `openJudge`、`openCapture`、`titleField`、`noteField`、`continuousSwitch`、`collapseCapture`、`submitCapture`、`inboxList`、`inbox-item-<id>`、局部搜索 `inboxSearch` |
| 判断 | `judgeCard`、`judgeToAction`、`judgePickProject`、`judgeProjectOption-<projectId>`、`judgeNewProject`、`judgeToWaiting`、`judgeToSomeday`、`judgeToTrash`、`judgeEdit`、`judgeTitleField`、`judgeNoteField`、`judgeEditSave`、`judgeEditCancel`、`choice-judgeMode-normal`、`choice-judgeMode-guide`、`guideQ1Action`、`guideQ1NoAction`、`guideQ1bSomeday`、`guideQ1bReference`、`guideQ1bTrash`、`guideQ2Multi`、`guideQ2Single`、`guideQ3Now`、`guideQ3Delay`、`guideQ3Delegate`、`guideBack`、`guideExecTimer`、`guideExecProject-<projectId>`、`guideExecDone`、`guideDelayToday`、`guideDelayTomorrow`、`guideDelayDayAfter`、`guideDelayClearDate`、`guideDelayProject-<projectId>`、`guideDelayNewProject`、`guideDelayDone`、`judgeSkip`、`judgeUndo`、`judgeExit`、卡片标签 `judgeTagsToggle`（仅行动/项目归类落 tagIds） |
| 行动 | `actionList`、`waitingList`、`globalSearch`、`searchResults`、`completeDot`（列表内重复，用 `.first`）、标签筛选 `tagFilter-<id>`、搜索类型 chip `searchKind-<kind>` |
| 项目 | `newProject`、`promptInput`、`promptConfirm`、`projectList`、`projectChildren`、`newChildInput`、`addChild`、`demoteProject`、`backToProjects`、项目卡 `project-card-<id>` |
| 沉淀 | `boxSomeday`、`boxReference`、`boxArchive`、`boxTrash`、`boxReview`、`boxStats`、`backToBoxes`、`somedayList`、`referenceList`、`archiveList`、`trashList`、`emptyTrash`、`detailDelete`、归档搜索 `archiveSearch` |
| 设置 | `choice-themeMode-dark`（及同前缀其他选项）、`settingsScroll`、`settings-*`、`export*` |

## Proof and skip reporting

- 每条判据留「做了什么动作 + 最终可观察状态」：transcript（`Tee-Object` 进证据目录）+ 判据→测试名映射。
- 跳过的路径逐条点名：什么路径、被什么阻塞（OS 能力 / 平台待定 / 设备未配对）、覆盖了哪条最近真实路径。已知平台级跳过：快速入口与分享接收（Windows 端待定）、回顾/统计内容形态（MVP 后制定，仅验入口可达）。
- 不用 mock 冒充用户路径；不把单一入口的通过报成整个 feature 的通过。

## Feature entry contract

每个 feature 文件：H1 标题 + 一段用户可见行为描述，然后固定四个 H2：`Sub-features`、`How to get to it (user POV)`、`Driving it with widget-test harness`（以 `Preconditions:` 开头，动作=命令=可观察结果成对列出）、`Gotchas`。

## Features

- [collect.md](collect.md) 收集面板、草稿保留、连续收集、收件箱列表（judge 入口的前置）。
- [judge.md](judge.md) 判断卡组：五选归类、卡片编辑、新建项目、引导模式问题链、执行页/延迟页、跳过、撤回、队列快照、删除路径一。
- [actions.md](actions.md) 行动列表与等待分段、完成即自动归档、恢复回原盒。
- [boxes.md](boxes.md) 沉淀盒子、归档月份分组、全局唯一回收站、详情删除路径二。
- [projects.md](projects.md) 项目新建、子行动挂载、降级回炉。

尚未建图（有部分既有测试覆盖，地图随实现补齐）：设置页细项（`choice-themeMode-*` / `settingsScroll` / `settings-*` / `export*` 已入句柄表，行为判据未逐条建图）、全局搜索细节（类型 chip `searchKind-<kind>` + 标签筛选，full_ui_test 搜索用例覆盖主路径）、标签（`tagPicker*` / `tagFilter-*` / `detailTags` / `judgeTagsToggle` 已存在）、回顾、数据与同步。全量回归顺序按上游 [features/README.md](../../../../features/README.md)「模块导航」，收尾跑上游 journeys。
