# monotask 安卓端 verification map

本目录是「在安卓上怎么驱动 monotask」的操作地图，验收语义（做什么、判据是什么）在仓库根 [features/](../../../../features/README.md)。验证前：先读上游 feature 文件的「完成判据」，再按本目录同名文件的配方驱动。上游改判据或安卓壳层选型落地时，本文件同步改（`/maintain-verification-skill`）。

## Baseline preconditions

- 在 `app/flutter` 下工作；`flutter pub get` 已跑过。
- Doctor 全过（见 [../SKILL.md](../SKILL.md) Doctor 段）：设备在线、ABI 对应 .so 在、JDK 已配、sqlite 冒烟通过。
- 视口已设桌面级（`wm size 1280x800` + `wm density 200` → 640x400dp）；竖屏默认密度下当前壳层顶栏溢出、头部按钮不可命中（见 Gotchas）。
- 每次驱动前 `pm clear dev.monotask.monotask`（空库基线；App 未装时该命令 Failed 属预期，跳过即可）。
- 证据落在 `.audit/evidence/<feature-id>/<时间戳>-<短标签>/`；INCONCLUSIVE 不是 PASS。

## Driving conventions

- 句柄一律用稳定 `Key`（下表），与 verify-monotask 主机侧地图同源——改 Key 必须两边同步改。
- 起真实 App：binding 置 `fullyLive` → `await app.main([])` → `pump(3s)` + `pump(300ms)`（**禁 pumpAndSettle**，模拟器实测会死等永不 settle 的帧调度）；面板/动画后 `pump(300ms)`。
- 列表条目定位用「列表 Key descendant + 标题文案」（新条目 UUID 事先不可知）；`inbox-item-<id>` 适合造数后回查。
- 断言两层：可见终态（列表出现/消失/分段命中）+ 副作用（进程内二次打开文件库一次性查询，见 [../SKILL.md](../SKILL.md) Drive 段）。
- 禁止 watch 流式断言；禁止并行跑两个 `flutter test` 批次。
- `flutter test integration_test` 结束自动卸载 App——跨进程持久化取证走手动实例路径（**release** APK：build apk --release → install → am start → 黑盒驱动/截图 → force-stop → am start → 再截图比对；debug 包带 integration_test 依赖普通启动会挂死，见 [../SKILL.md](../SKILL.md)）。

### 稳定句柄表（与主机侧同源，改 Key 双边同步）

| 页面 | 句柄（Key） |
|---|---|
| 壳/导航 | `nav-item-0..4`（行动｜项目｜收集（默认落点）｜沉淀｜设置） |
| 收集 | `openJudge`、`openCapture`、`titleField`、`noteField`、`continuousSwitch`、`collapseCapture`、`submitCapture`、`inboxList`、`inbox-item-<id>` |
| 判断 | `judgeCard`、`judgeToAction`、`judgePickProject`、`judgeProjectOption-<projectId>`、`judgeToWaiting`、`judgeToSomeday`、`judgeToTrash`、`judgeSkip`、`judgeUndo`、`judgeExit` |
| 行动 | `actionList`、`waitingList`、`globalSearch`、`searchResults`、`completeDot`（列表内重复，用 `.first`） |
| 项目 | `newProject`、`promptInput`、`promptConfirm`、`projectList`、`projectChildren`、`newChildInput`、`addChild`、`demoteProject`、`backToProjects` |
| 沉淀 | `boxSomeday`、`boxReference`、`boxArchive`、`boxTrash`、`boxReview`、`boxStats`、`backToBoxes`、`somedayList`、`referenceList`、`archiveList`、`trashList`、`emptyTrash`、`detailDelete` |
| 设置 | `choice-themeMode-dark`（及同前缀其他选项） |

## Proof and skip reporting

- 每条判据留「做了什么动作 + 最终可观察状态」：transcript（`*>` 重定向进证据目录）+ 判据→测试名映射 + 设备截图（adb screencap）+ logcat 无异常摘录。
- 跳过的路径逐条点名：什么路径、被什么阻塞、覆盖了哪条最近真实路径。已知安卓侧平台级跳过：快速入口与分享接收（安卓端评估中）、日历镜像（系统日历授权待定）、同步旅程（需两台配对设备）。
- 不用 mock 冒充用户路径；不把单一入口的通过报成整个 feature 的通过。

## Feature entry contract

每个 feature 文件：H1 标题 + 一段用户可见行为描述，然后固定四个 H2：`Sub-features`、`How to get to it (user POV)`、`Driving it with integration-test harness`（以 `Preconditions:` 开头，动作=命令=可观察结果成对列出）、`Gotchas`。

## Features

- [collect.md](collect.md) 收集面板、连续收集、收件箱列表（judge 入口的前置）。**已落地 integration test（`integration_test/collect_flow_test.dart`）并有全链路取证。**
- [judge.md](judge.md) 判断卡组：五选归类、跳过、撤回、队列快照、删除路径一。配方就绪，integration test 待落地。
- [actions.md](actions.md) 行动列表与等待分段、完成即自动归档、恢复回原盒。配方就绪，integration test 待落地。
- [boxes.md](boxes.md) 沉淀盒子、归档月份分组、全局唯一回收站、详情删除路径二。配方就绪，integration test 待落地。
- [projects.md](projects.md) 项目新建、子行动挂载、降级回炉。配方就绪，integration test 待落地。

全量回归顺序按上游 [features/README.md](../../../../features/README.md)「模块导航」自上而下，收尾跑上游 journeys；主机侧逻辑回归并行归 verify-monotask。
