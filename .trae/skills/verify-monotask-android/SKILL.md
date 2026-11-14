---
name: verify-monotask-android
description: Drive the monotask Flutter Android app (app/flutter → APK on emulator/device) the way a user does and prove behavior on the Android platform. Use when claiming Android-side behavior complete, when a change touches app/flutter platform wiring (sqlite3 vendored .so, path_provider, gradle), or when Android-specific regression is needed. Harness = integration_test driving the real main() on device; adb = evidence supplement. Host-side logic/DB regression belongs to verify-monotask (widget tests) instead.
---

# verify-monotask-android

monotask 的安卓端验证技能。回答四件事：怎么把真实 APK 起在安卓上、怎么像用户一样驱动、怎么留证、怎么收尾。验收语义永远是仓库根 [features/](../../../features/README.md)；本目录 [features/](features/README.md) 是安卓侧「怎么驱动」的操作地图。主机侧（widget 测试）回归归 [verify-monotask](../verify-monotask/SKILL.md) 管，两边共用同一套稳定 Key。

## Surface

- **主面（agent 可编程驱动）**：`flutter test integration_test/ -d <device>`——在真实安卓设备/模拟器上跑真实 `main()` 起的完整 App：真实文件库（`getApplicationSupportDirectory()` → `/data/data/dev.monotask.monotask/files/monotask.sqlite`）、真实空库自动种子、真实 vendored sqlite3 .so、真实安卓平台链路（Impeller 渲染、path_provider、gradle 打包）。变更级取证走这条路。
- **辅面（视觉/黑盒补充）**：adb——`screencap` 截图、`am start` 冷启/重开、`logcat` 崩溃检查、`run-as` 只读检查 DB 文件（仅无 integration_test 依赖的 debug 包可行）。
- 未实现面（Apple 侧、同步、快速入口、分享接收）：驱动时跳过并点名阻塞层，不用 mock 冒充。

## 本机环境事实（访谈实测，2026-11）

| 项 | 值 |
|---|---|
| adb | `C:\Users\YokiChow\AppData\Local\Android\Sdk\platform-tools\adb.exe`（不在 PATH，必须全路径或先 `$adb = "<路径>"`） |
| 设备 | `emulator-5556`（API 36, x86_64, Impeller/OpenGLES）可用；`emulator-5554` 常年 offline——**绝不驱动 offline 设备**，选设备前先 `adb devices` |
| JDK | 全机无 Android Studio/JDK；Temurin 21 zip 解压在 `C:\Users\YokiChow\.cache\jdk-21.0.13+9`，已用 `flutter config --jdk-dir` 持久化。换机器时先跑一次 `flutter config --jdk-dir <路径>`，否则 gradle 报 JAVA_HOME 未设 |
| 视口 | 当前已提交壳层（Windows 侧栏工作台）按宽画布设计；手机默认竖屏 411dp 下 `app_shell.dart` 顶栏 Row 溢出约 111px，头部按钮被顶出屏幕、tap 不可命中。验证运行须先设桌面级视口（见 Launch），安卓壳层选型落地后此约束随 `/maintain-verification-skill` 撤销 |
| app id | `dev.monotask.monotask`，Activity `dev.monotask.monotask/.MainActivity` |
| 已知坑 | ① debug APK（含 integration_test 依赖）经 am start 普通启动在 path_provider 上挂死——手动实例一律走 release APK；② 本机外部清理进程会删 build 目录增量缓存——gradle「拒绝访问 / Could not close incremental caches」时删 `build\.cxx` 重试（`kotlin.incremental=false` 已固化），设备端 `DELETE_FAILED_INTERNAL_ERROR` 用 `adb kill-server; adb start-server` 恢复 |

## Launch

### 前置：设备与视口（每次验证运行前）

```powershell
$adb = "C:\Users\YokiChow\AppData\Local\Android\Sdk\platform-tools\adb.exe"
& $adb devices                      # 目标设备状态必须是 device（不是 offline/unauthorized）
& $adb -s emulator-5556 shell wm size 1280x800      # 物理分辨率
& $adb -s emulator-5556 shell wm density 200         # → 640x400dp 桌面级视口，壳层不溢出
& $adb -s emulator-5556 shell pm clear dev.monotask.monotask   # 空库基线；App 未装时报 Failed 属预期，忽略
```

注意 `wm size` 是物理像素，dp = 物理 ÷ 密度；单独调 size 不够（420dpi 下 1280px 只有 488dp，仍溢出 34px），size + density 要一起设。

### 驱动：integration test（无服务器，逐次驱动）

```powershell
# 一次性（或依赖变更后）：在 app/flutter 下
flutter pub get

# 每次驱动：构建测试 APK → 安装 → 在设备上跑 → 卸载（工具收尾自动卸载）
flutter test integration_test\<feature>_test.dart -d emulator-5556 --reporter expanded
```

- 就绪/结果信号：输出行 `+N: <测试名>`，收尾行 `All tests passed!`（exit 0）或失败摘要。
- 每次运行自动重装最新构建（取证永远在新鲜构建上，不查过期构建）。
- **运行结束工具会自动 uninstall App（数据随之销毁）**——持久化取证要么在测试进程内做副作用断言，要么走下面的手动实例路径。
- 一次只跑一个批次；两个 `flutter test` 并行会争用 gradle/设备产生假失败。

### 手动实例（视觉/持久化补充，走 release APK）

⚠️ **必须用 release 构建**：integration_test 在 dev_dependencies 里时，`flutter build apk --debug` 产物经 `am start` 普通启动会在第一个平台通道调用（path_provider）上挂死——App 进程活着但 `run-as` 看不到 monotask.sqlite、界面停在背景色（API 36 模拟器实测；对照实验：移除该依赖的 debug APK 正常）。release 构建不含 dev 依赖，不受影响。

```powershell
flutter build apk --release      # 在 app/flutter 下；产物 build\app\outputs\flutter-apk\app-release.apk
& $adb -s emulator-5556 uninstall dev.monotask.monotask          # 清场（install -r 覆盖不同签名位时用）
& $adb -s emulator-5556 install "build\app\outputs\flutter-apk\app-release.apk"
& $adb -s emulator-5556 shell am start -n dev.monotask.monotask/.MainActivity   # 就绪信号：返回 Starting
& $adb -s emulator-5556 exec-out screencap -p > "<证据目录>\shot.png"           # ≥50KB 才是渲染了内容，纯背景色约 23KB
# 持久化：force-stop → am start → 再截一张，两次一致即跨冷启存活
```

- release 包不可 `run-as`（not debuggable）——DB 文件级检查只在 debug 构建可行，且需要临时移除 integration_test 依赖；落库断言优先走集成测试进程内二开查询。

## Doctor

任何一步看起来不对劲时，先跑这组只读检查（全部在 `app/flutter` 下，除非另注明）：

```powershell
& $adb devices                       # 至少一台状态为 device；offline 的不算
& $adb -s emulator-5556 shell getprop ro.product.cpu.abi    # x86_64 → 需要 third_party\sqlite3\libsqlite3.x64.android.so 存在
Test-Path .\third_party\sqlite3\libsqlite3.x64.android.so   # True；arm/arm64 同理对应真机 ABI
flutter --version                    # 3.44.x / Dart 3.12.x
flutter analyze                      # 0 error / 0 warning；仅既知基线 info（deprecated_member_use 等）不算阻塞
flutter test test\sqlite_smoke_test.dart   # 主机侧证明 vendored sqlite3 hook 链路可用
flutter config --list | Select-String jdk   # jdk-dir 已指向存在的 JDK；gradle 报 JAVA_HOME 未设时先补
& $adb -s emulator-5556 shell wm size; & $adb -s emulator-5556 shell wm density   # 应显示 1280x800 / 200（驱动前要设）
```

全过才值得继续。gradle 构建报 `拒绝访问`/`Could not close incremental caches` 时是本机外部清理进程删了 build 产物所致：删 `build\.cxx` 重试；`kotlin.incremental=false` 已在 `android/gradle.properties` 固化规避。设备端 `DELETE_FAILED_INTERNAL_ERROR` = 包管理器卡死：`adb kill-server; adb start-server` 后重试。

## Drive

harness 句柄 = widget 树稳定 `Key`，与 verify-monotask 主机侧地图**同一套**（同一棵树）。完整句柄表在 [features/README.md](features/README.md)。

驱动一次功能验证的标准循环：

1. 读上游判据：`features/<module>.md`「完成判据」段逐条编号。
2. 写/改 `integration_test/<module>_test.dart`：`IntegrationTestWidgetsFlutterBinding.ensureInitialized()` → **必须** `binding.framePolicy = LiveTestWidgetsFlutterBindingFramePolicy.fullyLive` → `await app.main([])` 起真实 App → 有界 pump 等启动（见下）→ 按 feature 地图 Key 序列执行用户动作 → `expect` 断言可见终态（`find.descendant(of: find.byKey(...))` 限定范围）+ 副作用（进程内二次打开文件库一次性查询）。测试名与 `reason` 引用「判据N」。
3. 跑测试并留证（见 Evidence）。
4. 跳过的判据逐条点名：什么路径、被什么阻塞、已覆盖的最近真实路径。

integration-test 专属时序约定（真实时钟，与主机 widget 测试的 fake async 不同）：

- **禁止 `pumpAndSettle`**：模拟器上 App 帧调度可能永不 settle，`pumpAndSettle` 会无限等待（实测挂死；配 `fullyLive` 后有界 pump 即可）。启动等待用 `await app.main([])` → `pump(3s)` → `pump(300ms)` 两拍（等库开+种子+首帧）。
- 动画/面板展开后 `pump(300ms)`；断言「消失」前多 pump 一拍。
- 断言列表条目用「列表 Key 的 descendant + 标题文案」：新条目的 UUID id 事先不可知，条目 Key（`inbox-item-<id>`）适合造数后回查，不适合输入前定位。
- 副作用断言（进程内）：`AppDatabase.file(File('/data/data/dev.monotask.monotask/files/monotask.sqlite'))` 二次打开 → `db.searchItems('<标题>')` 一次性查询 → `await db.close()`。禁止 watch 流式断言（主机侧教训同源）。
- 崩溃取证：测试挂掉先看 `adb logcat -d -s flutter:V AndroidRuntime:E`，再怀疑测试本身。

## Evidence

证据目录：`D:\00-Project\mono-task-pstack\.audit\evidence\<feature-id>\<时间戳>-<短标签>\`（`.audit/` 已 gitignore，本地留档、收尾不删）。

```powershell
$ev = "D:\00-Project\mono-task-pstack\.audit\evidence\collect\$(Get-Date -Format 'yyyyMMdd-HHmmss')-android-drive"
New-Item -ItemType Directory -Force -Path $ev | Out-Null
flutter test integration_test\collect_flow_test.dart -d emulator-5556 --reporter expanded *> "$ev\transcript.txt"
"exit=$LASTEXITCODE"
& $adb -s emulator-5556 exec-out screencap -p > "$ev\post-run-device.png"   # 测试后设备屏（如已回桌面则记录之）
```

- **标准**：真实用户路径（面板输入 → 提交 → 列表可见），不用内部 setter / test-only 入口；每条判据要么 PASS 要么点名跳过，INCONCLUSIVE 不是 PASS。
- transcript 用 `*>` 全量重定向（同主机侧：不要 Tee-Object，管道文件锁会拖死挂起的测试）。
- 平台级取证三件套：transcript（判据→测试映射）、设备截图（adb screencap）、logcat 无异常摘录。涉及 DB 落库的判据附进程内二次查询断言（见 Drive）。
- 报告记录：跑了哪个 feature 文件、设备与视口参数、每个判据结论。

## Cleanup

- integration test：工具收尾自动卸载 App；确认无 `flutter_tester`/`gradle` 残进程挂死（有则按自己启动的 PID 清，绝不按进程名杀全机进程）。
- 手动实例：只 `am force-stop dev.monotask.monotask`（我们 am start 起的那个实例）；需要彻底清场再 `pm clear`。
- 视口还原（还给用户默认形态）：`& $adb -s emulator-5556 shell wm size reset; & $adb -s emulator-5556 shell wm density reset`。若后续还要驱动则不还原。
- 证据目录 `.audit/evidence/` 收尾后必须仍然存在——cleanup 清实例与草稿，永不清证据。

## Isolation

- 验证全部跑在**模拟器**上（emulator-5556），pm clear 提供空库基线；同机可与其他模拟器并存，但一次只驱动一台。
- 真机（如有）数据是用户真实库：不在真机上做变更级驱动，只读浏览/截图同主机侧 live exe 约定。
- 两个验证批次不并行（gradle + 设备独占）；offline 设备（emulator-5554）不算可用面。

## Helpers

本技能不携带脚本；所有命令即上文内联 PowerShell 片段。句柄表与各 feature 驱动配方在 [features/](features/README.md)，新增/修订走 `/maintain-verification-skill`。
