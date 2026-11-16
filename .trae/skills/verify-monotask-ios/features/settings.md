# settings 设置页（deviceId 展示）

设置页当前形态 = ContentUnavailableView 占位 + `deviceId: <设备ID>` 一行（`AppModel.deviceId` → `AppDatabase.deviceId`）。deviceId 是设备身份，同步契约的 peer 标识来源；判据出处：[app/apple/README.md](../../../app/apple/README.md) 手动验收第 3 条。

## Sub-features

- deviceId 行（device-id-row）：设置页存在 `deviceId: ` 前缀的非空文本；值持久（重装 app 前不变，见 Gotchas）。
- 其余设置面（外观 / 清理周期 / 导出 / 标签管理）：上游 [settings.md](../../../../features/settings.md) 已有判据，苹果端未实现——驱动时点名跳过，不建断言。

## How to get to it (user POV)

启动 app → 点底栏「设置」。

## Driving it with XCUITest smoke

Preconditions: 同 shell.md；范本 `MonotaskUITests/ShellSmokeUITests.swift::test_settingsShowsDeviceIdRow`。**本宿主机 UI 自动化阻塞（service hub bless 失败，见 shell.md Gotchas）**：本例当前不可执行，deviceId 的行为级证据走 core 测试 + 视觉链路（手动点开设置页截图）。

```sh
cd app/apple
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild test \
  -project Monotask.xcodeproj -scheme Monotask \
  -destination 'platform=iOS Simulator,name=iPhone 17' \
  -derivedDataPath .build/dd CODE_SIGNING_ALLOWED=NO \
  COMPILER_INDEX_STORE_ENABLE=NO OTHER_SWIFT_FLAGS='-disable-sandbox' \
  -only-testing:MonotaskUITests/ShellSmokeUITests/test_settingsShowsDeviceIdRow \
  > /tmp/mono-uitest.log 2>&1     # 后台执行
tail -3 /tmp/mono-uitest.log      # 期望: Executed 1 test, with 0 failures
```

断言两层：文本以 `deviceId: ` 开头存在 + 长度大于前缀（值非空）。deviceId 格式的行为级验证在 core：`AppDatabaseTests::test_memoryDatabaseDeviceIdIsLowercaseUuidAndDrivesNodeId`（小写 UUID + 派生 nodeId），行为面以 `swift test` 为准：

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer swift test --package-path core --filter AppDatabaseTests
```

## Gotchas

- deviceId 持久在模拟器容器里：同一台模拟器重复安装 app 不会重置。需要全新 deviceId 验证首启生成，先 `xcrun simctl uninstall booted dev.monotask.app`。
- deviceId 格式是小写 UUID（`local_meta` 表），不要断言大写或带连字符以外的形状。
- 设置页其余判据（外观/导出/标签管理）未实现：跑到这里逐条点名跳过，覆盖仅 deviceId 一行。
