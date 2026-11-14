# 收集（capture）

用户把杂念最快记下来：打开收集面板，标题必填、描述可选，提交后进入收件箱列表；连续收集开关控制提交后面板去留。上游判据：[features/collect.md](../../../../features/collect.md)「完成判据」1–5（判据 6 分享接收为平台级跳过）。

## Sub-features

- `capture-panel` 打开/收起面板，标题必填、描述可选多行。
- `draft-keep` 收起再打开，未提交草稿仍在。
- `continuous-capture` 开关（默认关）控制提交后收起或继续录入，选择持久化。
- `inbox-list` 收件箱列表，新收集在前，点击条目开右侧详情 Sheet（`shad_sheet_close_icon` 关闭）。
- `inbox-search` 局部搜索（`inboxSearch`，`matchesQuery` 过滤当前收件箱列表）。
- `judge-gate` 收件箱为空时判断入口禁用（judge.md 的前置）。

## How to get to it (user POV)

- 启动 App 默认落在「收集」；侧栏 `收集`（nav-item-2）随时回到。
- 「收集一条」按钮打开面板；面板内提交/收起/连续收集开关。

## Driving it with widget-test harness

Preconditions: 全新内存库；`pumpWidget(MonotaskApp(db, themeMode))`；默认页即收集。既有范本 `test/collect_test.dart` 直接覆盖判据 1–5。

- **开面板。** 点 `openCapture`，`pump`。可观察：`submitCapture` 出现。
- **标题必填（判据2）。** `enterText(titleField, '  ')` + `enterText(noteField, '只有描述')`，取 `tester.widget<ShadButton>(find.byKey(Key('submitCapture')))`，断言 `onPressed == null`。
- **提交并落列表（判据1+5）。** `enterText(titleField, '买牛奶')`、`enterText(noteField, '下班顺路')`、点 `submitCapture`、`pump(100ms)`。可观察：面板收起（`submitCapture` findsNothing）、`find.text('买牛奶')` 与 `find.text('下班顺路')` 各一；DB 侧 `db.searchItems('买牛奶')`（一次性查询）命中的条目 kind/status 均 inbox。
- **草稿保留（判据3）。** 填 `草稿标题/草稿描述` → 点 `collapseCapture` → 再点 `openCapture`。可观察：从 `tester.widget<ShadInput>(find.byKey(Key('titleField')))` 取 `controller!.text` 断言草稿仍在。
- **连续收集（判据4）。** 点 `continuousSwitch` → 提交一条 → settle 两拍（`pump(100ms)` + `pump()`，必要时再一拍）。可观察：面板不收起、titleField 文本为空、可再提交第二条且两条都在列表。
- **开关持久化。** 切开关后重新 `pumpWidget(MonotaskApp(db, ...))`（同库）再开面板，断言 `ShadSwitch.value`；DB 侧 `db.metaGet('continuousCapture')` 为 `'1'`/`'0'`。
- **判断门。** 空收件箱时取 `tester.widget<ShadButton>(find.byKey(Key('openJudge')))` 断言 `onPressed == null`；收集一条后恢复可用。

## Gotchas

- 「收集」是 UI 名，内部概念 inbox；契约字段、迁移名都是 inbox。
- 读输入框内容要走 `ShadInput.controller`（widget cast），不是 `find.text`（占位符会干扰）。
- drift Timer 坑：测试结束前 `closeDb()`（范本已有）。
- 判据 6（系统分享接收）与快速入口：Windows 端待定，属平台级跳过——报告里点名「分享/快速入口 → 平台待定」，不要造 mock 入口充数。
