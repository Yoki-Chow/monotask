---
name: verify-monotask-ios
description: Drive the monotask iOS app (app/apple, SwiftUI shell + MonotaskCore SPM) the way a user does and prove behavior against features/*.md acceptance criteria (判据). Use when claiming Apple-side features complete, when a change touches app/apple sources, or when running Apple-side GTD regression. Harness = swift test (行为级主面) + XCUITest smoke (UI 壳层) + simctl screenshots (视觉).
---

# verify-monotask-ios

monotask 的 Apple 侧客户端 = `app/apple/`：iOS SwiftUI 薄壳（`MonotaskApp/`，五 Tab）+ 纯 SPM 包 `MonotaskCore`（DB/领域/同步核心，GRDB）。工程生成物不入库（[DECISIONS.md](../../../DECISIONS.md) 2026-11-10），由 XcodeGen 重建。验收依据永远是仓库根 [features/](../../../features/README.md)，本目录 [features/](features/README.md) 是「怎么驱动」的操作地图。

> 本技能按 2026-11-14 这台 Mac 的环境写死（Xcode 27.1 / iPhone 17 模拟器 / 代理 7890 / 指纹文件配方）。换机器先跑一遍 Doctor 段，按实际情况替换设备名、代理端口与版本号。

## Surface

- **主面（行为级验收）**：`swift test --package-path core`——宿主 macOS 直跑 MonotaskCore 测试（XCTest 38 例），覆盖收集写入、判断五选归类、盒子投影、迁移、HLC。不依赖模拟器。所有领域/DB 变更级取证走这条路。
- **辅面（视觉，可用）**：simctl install/launch/screenshot——真实 app 在模拟器运行（启动返回 PID 即未崩），截图留证。
- **辅面（UI 自动化，本环境阻塞）**：XCUITest 冒烟（`MonotaskUITests/ShellSmokeUITests.swift`，四例）已落库且编译通过，但本宿主机 instruments 通道损坏：`DTServiceHubClient failed to bless service hub`（重置 CoreSimulatorService / erase 设备均无效，基本 simctl 不受影响）。跑 UI 冒烟前先试跑一例；仍报 bless 即按阻塞点名，回退视觉链路 + core 测试。健康环境（CI / 重启宿主机后）可直接用。
- 未实现面（收集录入 UI、判断卡片流、日程视图、同步）：驱动时跳过并点名阻塞层，不用 mock 冒充。

## 环境硬约束（先读，违反必然卡死）

1. **必须带 `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`**。默认 toolchain 是 CommandLineTools，没有 `xcodebuild`/`simctl`（`swift` 可用，但仅够跑 core 测试）。
2. **GitHub 访问走本地代理**：`export https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890 all_proxy=socks5://127.0.0.1:7890`（首次拉 GRDB、xcodegen 已装在 `~/.local/bin/xcodegen`，无 brew）。
3. **SwiftPM 指纹文件陷阱**（macOS 26 溯源强制 + 嵌套沙箱）：报错 `You don't have permission to save the file "grdb.swift-89dbcda4.json" in the folder "fingerprints"` 时，SwiftPM 无法覆写外来溯源的指纹缓存。解法 = 用 shell **预写**指纹文件（shell 可在该目录新建，swift 进程不行）：
   ```sh
   cd core/.build/repositories/GRDB.swift-* 2>/dev/null || (swift package resolve --package-path core 2>/dev/null; cd core/.build/repositories/GRDB.swift-*)
   REV=$(git rev-parse v6.29.3^{})
   printf '{\n  "version" : 2,\n  "versionFingerprints" : {\n    "6.29.3" : {\n      "sourceControl" : {\n        "sourceCode" : {\n          "contentType" : {\n            "sourceCode" : {}\n          },\n          "fingerprint" : "%s",\n          "origin" : "https://github.com/groue/GRDB.swift"\n        }\n      }\n    }\n  }\n}\n' "$REV" > ~/Library/org.swift.swiftpm/security/fingerprints/grdb.swift-89dbcda4.json
   ```
   GRDB 版本升级时同步替换 tag 与文件名 hash 部分。
4. **xcodebuild 必带三件套**：`CODE_SIGNING_ALLOWED=NO`（模拟器无需签名）、`COMPILER_INDEX_STORE_ENABLE=NO`、`OTHER_SWIFT_FLAGS='-disable-sandbox'`。缺最后一个，`@Observable` 宏编译必炸（`sandbox-exec: execvp() of swift-plugin-server failed`，嵌套沙箱被系统拒绝）。注意：`-disable-sandbox` 是对本宿主机嵌套沙箱症状的绕行，仅在出现该报错的机器上使用；正常 Mac / CI 不带它。
5. **xcodebuild 一律后台跑 + 重定向日志文件**（`> /tmp/mono-*.log 2>&1` 前台直跑会拖垮工具沙箱后端），`-derivedDataPath .build/dd` 固定在仓库内。
6. 一次只跑一个 `swift test` 批次（SPM `.build` 锁会假挂起）。

## Launch

### core 行为测试（无服务器，逐次驱动）

```sh
cd app/apple
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer swift test --package-path core 2>&1 | tail -5
```

就绪信号：`Build complete!` 后输出 `Executed 38 tests, with 0 failures`。首跑需联网拉 GRDB（走代理），指纹文件已预写则秒过。

### iOS 模拟器 + XCUITest 冒烟（本环境阻塞，健康环境可用）

```sh
cd app/apple
~/.local/bin/xcodegen generate                      # 期望 "Created project"，工程生成物不入库
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun simctl boot "iPhone 17" 2>/dev/null
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun simctl list devices | grep Booted   # 就绪信号：iPhone 17 (Booted)

DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild test \
  -project Monotask.xcodeproj -scheme Monotask \
  -destination 'platform=iOS Simulator,name=iPhone 17' \
  -derivedDataPath .build/dd CODE_SIGNING_ALLOWED=NO \
  COMPILER_INDEX_STORE_ENABLE=NO OTHER_SWIFT_FLAGS='-disable-sandbox' \
  > /tmp/mono-uitest.log 2>&1      # 后台执行，见环境硬约束第 5 条
tail -5 /tmp/mono-uitest.log        # 就绪信号：Executed 4 tests, with 0 failures
```

本宿主机已知阻塞：构建与安装全通，测试执行阶段反复报 `DTServiceHubClient failed to bless service hub`（instruments 无法连接模拟器）。判阻塞后：先试 `simctl install/launch`（不经 instruments），视觉链路可用；Tab 点击类断言点名跳过，等健康环境补跑。

模拟器里的 app 自己在沙盒容器内建库（`AppDatabase.live()` → Application Support），启动即可用，无需种子。

### 视觉截图（可选补充）

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun simctl install booted .build/dd/Build/Products/Debug-iphonesimulator/Monotask.app
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun simctl launch booted dev.monotask.app   # 就绪信号：输出 PID
sleep 3
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun simctl io booted screenshot <证据目录>/collect-default.png
```

## Doctor

任何一步看起来不对劲时，先跑这组只读检查：

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild -version   # 预期 Xcode 27.x
~/.local/bin/xcodegen --version                                                # 预期 2.46.x
ls ~/Library/org.swift.swiftpm/security/fingerprints/grdb.swift-89dbcda4.json  # 必须存在（存在 = 指纹陷阱已解）
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcrun simctl list devices | grep Booted   # XCUITest 前必须有一台已启动
git -C . status --short                                                        # 工程生成物不应出现在暂存区
```

`swift test` 的最小冒烟（不到 5 秒）：`swift test --package-path core --filter AppTabTests`。

## Drive

### 行为级（主面）

1. 读上游判据：`features/<module>.md` 的「完成判据」逐条编号（苹果端领域逻辑与 Flutter 端共用同一份判据）。
2. 写/改 `core/Tests/MonotaskCoreTests/<Module>Tests.swift`：测试名与 `reason` 引用「判据N」；造数走正式写入面（`db.capture` / `db.createItem` + `TransitionService`），不绕过状态机。
3. 现有覆盖地图：[features/core-domain.md](features/core-domain.md)。
4. 文件库测试用 `TestHelpers.tempDatabasePath()`（helper 已自建临时目录——2026-11-14 修复过「目录不存在 → SQLITE_CANTOPEN」的潜伏 bug，勿回退）。

### UI 壳层（辅面）

句柄 = 中文标签（`tabBar.buttons["收集"]`、`staticTexts["收集箱是空的"]`、`deviceId: ` 前缀谓词）。冒烟范本 `MonotaskUITests/ShellSmokeUITests.swift`（四例：五 Tab 存在且顺序固定 / 默认落在收集空态 / 设置页 deviceId 行 / 各 Tab 占位空态）。改壳层后至少重跑该文件全部四例。

### 跳过报告

路径不可达时逐条点名：什么路径、被什么阻塞（OS 能力 / 平台待定 / 未实现），已覆盖的最近真实路径。INCONCLUSIVE 不是 PASS。

## Evidence

证据目录：仓库根 `.audit/evidence/<feature-id>/<时间戳>-<短标签>/`（`.audit/` 已 gitignore，本地留档、收尾不删）。

- **测试取证**：`/tmp/mono-*.log` 拷贝为 `transcript.txt` 留档；`swift test` 用 `tee` 或重定向全量保存。记录：跑了哪个 feature 文件、从哪个入口进、每条判据的结论。
- **视觉补充**：simctl 截图放同一证据目录，文件名含 feature-id 与判据号。
- **标准**：沿真实用户路径（启动 → 点击 → 可见终态），断言可见状态与副作用（`db.item(id)` 一次性查询）；截图不能替代断言。

## Cleanup

- 模拟器 app：`DEVELOPER_DIR=... xcrun simctl uninstall booted dev.monotask.app`——连容器数据一起清，下次跑是全新空库。只卸载自己装的；模拟器本身（Booted 状态）不关，除非自己启动的。
- core 测试：内存库随进程消亡；临时探针测试文件删掉，按范本落地的回归测试保留。
- 证据目录收尾后必须仍然存在——cleanup 清实例与草稿，永不清证据。

## Isolation

- core 测试：每测试独立内存库（`TestHelpers.makeDatabase()`）或独享临时目录文件库，可重跑。
- 模拟器 app：数据在模拟器沙盒容器内，与本机用户数据隔离；但同一台模拟器上多次安装复用同一容器（deviceId 持久）。需要全新 deviceId 先 uninstall。
- 不并行跑两个 `swift test` 或两个 `xcodebuild`（各自锁会假挂起）。

## Helpers

本技能不携带脚本；所有命令即上文内联片段，可直接执行。feature 驱动配方在 [features/](features/README.md)，新增/修订走 `/maintain-verification-skill`。
