# shell 壳层

monotask iOS 的骨架：TabView 底栏五 Tab（行动 / 项目 / 收集 / 沉淀 / 设置），启动默认落在「收集」；收集 Tab 有收件箱计数徽标（`RootView.watchInbox` 驱动）；五个页面在本阶段均为占位空态。判据出处：[app/apple/README.md](../../../app/apple/README.md)「手动验收」三条 + 上游壳层约束（[features/README.md](../../../../features/README.md) Gotchas：底栏五 Tab、判断并入收集、回顾并入沉淀）。

## Sub-features

- 五 Tab 集合与顺序（tab-pinned-order）：行动、项目、收集、沉淀、设置，固定顺序、恒为五个。
- 默认落点（default-tab）：启动落在「收集」，空态文案「收集箱是空的」可见。
- 占位空态（placeholder-empty-states）：行动「暂无行动」、项目「暂无项目」、沉淀「暂无沉淀」。
- 收件箱徽标（inbox-badge）：收件箱非空时收集 Tab 显示计数（UI 录入未实现，当前以 core 测试 + RootView 代码路径覆盖，UI 驱动留待收集录入落地）。

## How to get to it (user POV)

启动 app 即到达；点底栏任意 Tab 切页。

## Driving it with XCUITest smoke

Preconditions: iPhone 17 已 Booted；`xcodegen generate` 已跑（最近改动过 project.yml 时必须）；冒烟范本 `MonotaskUITests/ShellSmokeUITests.swift`。

```sh
cd app/apple
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild test \
  -project Monotask.xcodeproj -scheme Monotask \
  -destination 'platform=iOS Simulator,name=iPhone 17' \
  -derivedDataPath .build/dd CODE_SIGNING_ALLOWED=NO \
  COMPILER_INDEX_STORE_ENABLE=NO OTHER_SWIFT_FLAGS='-disable-sandbox' \
  > /tmp/mono-uitest.log 2>&1     # 后台执行
tail -3 /tmp/mono-uitest.log      # 期望: Executed 4 tests, with 0 failures
```

判据 → 测试映射：

| 判据 | 测试 |
|---|---|
| 五 Tab 集合与顺序 | `test_fiveTabsExistInPinnedOrder`（同时断言 `tabBar.buttons.count == 5`） |
| 默认落在收集 + 空态 | `test_launchLandsOnCollectWithEmptyState` |
| 各页占位空态 | `test_eachTabShowsItsPlaceholderEmptyState`（逐 Tab 点击 → 空态文案出现） |

只跑单例：加 `-only-testing:MonotaskUITests/ShellSmokeUITests/<测试名>`。

## Gotchas

- **UI 自动化本环境阻塞**：`xcodebuild test` 执行阶段报 `DTServiceHubClient failed to bless service hub`（instruments 通道损坏；构建/安装/launch 不受影响）。判据回退覆盖：Tab 集合/顺序/默认落点由 core 的 `AppTabTests` 行为验证 + simctl 实机截图（默认落点视觉可见）；逐 Tab 点击断言点名跳过，健康环境（CI / 宿主机重启后）补跑 `ShellSmokeUITests` 四例。
- 句柄是中文标签文案，改 `AppTab.label` / `ContentUnavailableView` 文案必须同步改冒烟测试与本地图。
- `tabItem` 的 badge 计数为 0 时 badge 不渲染——不要断言 badge 元素恒存在。
- 空态文案同时是 `ContentUnavailableView` 标题，`staticTexts` 定位唯一；导航标题在同页重复出现（如「收集」），别用 Tab 名断言页面内容。
- UI 测试里每次 `app.launch()` 都是新进程但共用同一模拟器沙盒容器；壳层冒烟不依赖库内容，无需先 uninstall。
- 前台直跑 xcodebuild 会拖垮工具沙箱后端（见 SKILL.md 环境硬约束 5），务必后台 + 日志文件。
