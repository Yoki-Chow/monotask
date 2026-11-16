# 收集（capture）· 安卓端

用户把杂念最快记下来：打开收集面板，标题必填、描述可选，提交后进入收件箱列表；连续收集开关控制提交后面板去留。上游判据：[features/collect.md](../../../../features/collect.md)「完成判据」1–5（判据 6 分享接收为安卓平台级跳过）。已落地 `integration_test/collect_flow_test.dart`，覆盖判据 1+5 全链路（真 APK、真文件库、真种子）。

## Sub-features

- `capture-panel` 打开/收起面板，标题必填、描述可选多行。
- `draft-keep` 收起再打开，未提交草稿仍在。
- `continuous-capture` 开关（默认关）控制提交后收起或继续录入，选择持久化。
- `inbox-list` 收件箱列表，新收集在前，点击条目开详情。
- `judge-gate` 收件箱为空时判断入口禁用（judge.md 的前置）。

## How to get to it (user POV)

- 启动 App 默认落在「收集」；侧栏 `收集`（nav-item-2）随时回到。
- 「收集一条」按钮打开面板；面板内提交/收起/连续收集开关。

## Driving it with integration-test harness

Preconditions: 视口已设桌面级、`pm clear` 空库基线（首启自动种子 3 条收件箱演示条目）；`integration_test/collect_flow_test.dart` 为范本（binding `fullyLive`，`app.main([])` 起真实 App，`pump(3s)`+`pump(300ms)` 等库开+种子）。

- **开面板。** 点 `openCapture`，`pump(300ms)`。可观察：`submitCapture` 出现。
- **提交并落列表（判据1+5，已取证）。** `enterText(titleField, '<标题>')`、点 `submitCapture`、`pump(300ms)`。可观察：面板收起（`submitCapture` findsNothing）；`find.descendant(of: find.byKey(Key('inboxList')), matching: find.text('<标题>'))` 命中一条（标题唯一，种子不含）。副作用：进程内 `AppDatabase.file(File('/data/data/dev.monotask.monotask/files/monotask.sqlite'))` 二开 → `searchItems('<标题>')` 命中且 kind/status 均 inbox → `close()`。
- **标题必填（判据2）。** 输入空白标题后取 `tester.widget<ShadButton>(find.byKey(Key('submitCapture')))`，断言 `onPressed == null`。
- **草稿保留（判据3）。** 填标题 → 点 `collapseCapture` → 再点 `openCapture`，从 `ShadInput.controller` 断言草稿仍在。
- **连续收集（判据4）。** 点 `continuousSwitch` → 提交一条 → `pump(300ms)`。可观察：面板不收起、可再提交第二条且两条都在列表。
- **跨进程持久化。** 走手动实例路径（release APK，debug 包带 integration_test 依赖普通启动挂死）：`flutter build apk --release` → install → `am start` → 黑盒驱动（adb input 按截图坐标点 `收集一条`/输入/提交）→ force-stop → `am start` → 截图比对条目仍在。种子库本身的冷启存活即最小持久化证据（两次截图一致）。

## Gotchas

- 种子预置 3 条收件箱条目（给妈妈挑生日礼物/整理旧照片硬盘/研究家庭保险方案）：断言用自定义唯一标题，别断言列表条数等于 1。
- 「收集」是 UI 名，内部概念 inbox；契约字段、迁移名都是 inbox。
- 读输入框内容走 `ShadInput.controller`（widget cast），占位符会干扰 `find.text`。
- 判据 6（系统分享接收）与快速入口：安卓端评估中，平台级跳过——点名报告，不造 mock 入口。
- `flutter test integration_test` 结束自动卸载 App 并销毁数据；需要留数据的取证改走手动实例路径。
