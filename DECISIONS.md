# DECISIONS

追加式决策日志，只记本仓库的新决策。演变历史由 git 承担，本文件只记「现在是什么结论、为什么」。

## 2026-11-14 Apple 侧部署目标从 iOS 17 提升到 iOS 27

**问题**：UI 实现开工前，原「iOS 17 钉子」（为 Windows 无 Xcode 环境下 Xcode 15 可构建而设）是否仍成立？

**决策**：`project.yml` deploymentTarget 与 MonotaskCore platforms 的 iOS 全部提升到 27.0（macOS 14 维持不动，Mac 侧另行决策）。原型与正式 UI 以 iOS 27 的 Liquid Glass 观感为基线。

**理由**：原钉子的动因（Windows 纯文本维护 + Xcode 15 构建校验）已被 Mac 工具链就绪取代（Xcode 27.1 实机验证链路全通）；产品判断取最新系统观感优先，Liquid Glass 为基线，不为老系统兼容而降级观感与新 API。

**未采用的候选**：维持 iOS 17 兼容老设备（观感降级、新 SwiftUI API 受限、双外观维护成本）。

**一手来源**：分支 `feat/apple-app-foundation`（project.yml + core/Package.swift 本次变更）。

## 2026-11-10 Apple 侧 P0+P1：XcodeGen 生成工程 + 纯 SPM core 包，写路径编译期密封

**问题**：iOS 端（Swift + SwiftUI + GRDB）在无 Xcode 的 Windows 开发机上落盘、Mac 上少量命令重建验证；契约要求的「迁移单点收敛」如何在 Swift 类型层结构性成立。

**决策**：
1. 工程生成 = XcodeGen（`app/apple/project.yml` 生成 `Monotask.xcodeproj`，工程生成物全部不入库）。业务全部在纯 SPM 包 MonotaskCore（`app/apple/core`），行为测试即 core 包内 `swift test`（宿主 macOS，不依赖模拟器）；app target 只是薄壳，验证为 xcodebuild build。
2. 写路径收敛 = 编译期密封：`dbQueue`/`hlcClock` 全 internal，app target 不依赖 GRDB（类型不可见），公共写面（capture/createItem/editFields）参数表无 kind/status，kind/status 变更唯一入口 TransitionService。
3. 技术钉子：iOS 17、GRDB 钉 `from: "6.29.0"`（Xcode 15 即可构建）、@Observable + `.environment` 注入、读侧公共面为 ItemsFeed（AsyncSequence，密封 GRDB ValueObservation）。
4. 与 Flutter 端语义对齐以兄弟实现实际代码为准：classify→toProjectAction 仅校验目标 kind=project（不查 status）；purgeExpiredTrash 到期判断为严格 `<`；项目回炉时子行动整批共用一次新 tick 打标。

**理由**：pbxproj 是 UUID 机器格式，手写必坏；Tuist 对五 Tab 壳过重；纯 SPM 无法产出 iOS app target。XcodeGen + 本地包让 Windows 只维护纯文本、Mac 一条 `xcodegen generate` 重建。转发式单门（MonotaskStore）与 repository 层在评审中被判为无策略增益的层（pass-through），直接暴露 AppDatabase+TransitionService 两个 public 类型即可达同等密封。

**未采用的候选**：单 public 门 MonotaskStore 转发层；repository 层拆分；per-screen view model；Combine Publisher 公共面；手写/提交 pbxproj；GRDB 7.x（需 Xcode 16）。

**一手来源**：分支 `feat/apple-app-foundation`；Mac 重建与验证命令在 [app/apple/README.md](app/apple/README.md)。验证状态：开发机无 Swift 编译环境，本批代码未经编译与运行（INCONCLUSIVE），Mac 首验重点：GRDB `AsyncValueObservation` 迭代器是否非抛错、`StatementArguments` 数组构造器、`pragma_table_info` 参数绑定。

## 2026-11-09 Windows 全 App 壳层采用「侧栏工作台」

**问题**：monotask 全 App（底栏五 Tab：行动 / 项目 / 收集 / 沉淀 / 设置）在 Windows 桌面上的壳层应该长什么样？

**决策**：采用侧栏工作台布局——左导航栏（项目 / 沉淀分组可展开，带实时计数与全局搜索入口）｜ 中列表 ｜ 右详情的三栏结构。判断、回顾等沉浸流程占用中列；条目详情常驻右栏。

**理由**：用户评审结论——三个候选变体中，侧栏工作台最符合操作习惯与预期；桌面场景下常驻导航 + 列表 + 详情并行的信息密度，最契合批量翻盒子等管理型操作。

**未采用的候选**：
- A 底栏 Tab 移植——移动端形态原样上桌面（居中画布 + 底部五 Tab）。
- C 聚焦驾驶舱——无常驻导航，顶部收集条 + 「现在做什么」主卡 + 模块卡片组。

**一手来源**：丢弃分支 `chore/archive-prototype-app-shell`（commit `7381187`）存有完整原型——三变体 + 浮动切换器 + 内存 AppState（kind × status 统一事务模型）+ 共享组件（判断卡组 / 回顾卡流 / 日程网格 / 归档 / 回收站 / 全局搜索 / 设置 / 详情）+ 三变体截图 + 变体切换 widget test。原型按丢弃式约束编写（无持久化、无测试覆盖），正式实现须按 [features/](features/README.md) 完成判据重写，不得直接搬运。

**实现备忘**（原型过程中踩过并验证的坑）：
- MSVC 编译含中文的窗口标题，需在 runner 的 CMakeLists 加 `/utf-8`，否则按 GBK 误解码出乱码。
- Noto Sans SC 四字重全量 TTF 约 40MB，正式实现考虑 fonttools 子集化或可变字体单文件。
- 底栏五 Tab 的导航契约（判断并入收集、回顾并入沉淀、回收站唯一入口在沉淀）对壳层是行为约束：侧栏形态下这些入口成为导航分组的展开项，入口语义不变。

## 2026-11-09 Flutter（Windows/Android）正式实现落位 app/，sqlite3 原生库随仓 vendored

**问题**：Windows 端正式实现代码放哪、宿主测试环境的 sqlite3 原生库怎么来？

**决策**：正式 Flutter 客户端位于 `app/`（project `monotask`、org `dev.monotask`、platforms windows+android）。测试与应用构建统一走 sqlite3 3.x build hook，dll vendored 在 `app/third_party/sqlite3/`（`hooks.user_defines.sqlite3.source: test-sqlite3`），hook 仍做 sha256 校验；不依赖 sqlite3_flutter_libs 插件。

**理由**：本机与 CI 环境无系统 sqlite3.dll，hook 默认从 GitHub Releases 实时下载在本网络超时；vendored + 校验是唯一可复跑方案。native-assets hook 同时覆盖 `flutter test` 与 `flutter build windows`，无需双机制。

**未采用的候选**：sqlite3_native_assets（与 drift 所需 sqlite3 3.x 版本冲突）；sqlite3_flutter_libs 插件（与 hook 双机制冗余）。

**一手来源**：分支 `feat/windows-app-foundation`（aa50cf0 → 9b2231d）；冒烟证据 `app/flutter/test/sqlite_smoke_test.dart`（路径随 2026-11-09 目录整理更新）。

## 2026-11-09 app/ 改为多端客户端容器：Flutter 落位 app/flutter/

**问题**：app/ 目录未来还要放 Apple 侧（Swift + SwiftUI）代码，Flutter 工程直接占住 app/ 根会让两端代码混在同一层。

**决策**：`app/` 是各端客户端的容器目录。Flutter（Windows / Android）整体移入 `app/flutter/`（git mv 保留历史）；Apple 侧未来落 `app/apple/`（占位目录与 README 已建，名就此定下）。取代同日早前「Flutter 落位 app/ 根」的决策，其余不变（project `monotask`、vendored sqlite3 路径随迁、生成文件 ignore 路径同步更新）。

**理由**：一端一子目录，端与端平级不混淆；移动后全量构建验证通过（`app/flutter` 下 `flutter build windows` 成功）。

**未采用的候选**：Flutter 留 app/ 根只清缓存（端间混层）；Apple 代码放仓库根独立目录（与「实现统一在 app/ 下」的意图不符）。

**一手来源**：本次移动提交（62 项 git mv 重命名）；验证构建 `app/flutter/build/windows/x64/runner/Release/monotask.exe`。

## 2026-11-09 P3 横向支撑的三个规格留白定夺

**问题**：tags.md / settings.md 三处规格留白在实现前必须定形。

**决策**：
1. 两级分组存储 = tags 表补 `parentID` 列（子标签指向组），`#组/标签` 记法是派生显示不入名。schema v1 → v2 迁移 ALTER 即达。
2. 「项目定义为标签」（tags.md 判据 4）= 项目条目自身挂标签即成立；按标签 / 组筛选行动列表时，父项目挂该标签的子行动一并归集（组 = 挂组 ∪ 挂子标签 ∪ 挂标签项目的子行动）。
3. 回顾提醒（settings.md review-cycle）本期只落开关与周期持久化；通知送达阻塞——Windows 通知通道未决策，且回顾模块本身 MVP 后才成型（boxes 页现为占位）。送达随回顾模块一并落地。

**理由**：
1. schema.md 的 tag 段无字段表，`#组/标签` 全路径记法（重命名组不改子标签、frontmatter 导出需派生路径）要求父子边是真实数据而非名字编码；名字编码在组重命名时要批量改写子标签并打 hlc，破坏「组也是标签」的独立性。
2. 项目与标签之间需要形式链接「按组归集该项目下条目」才可机械成立；复用 item_tags（项目挂标签）零新增结构，不引入 tag ↔ project 新关联表。
3. settings.md 判据 3 要求到达时间收到通知，但通知的接收端（回顾形态）尚不存在，先造通道是无消费者的复杂度；按 features/README 取证约定点名阻塞层留痕。

**未采用的候选**：组名前缀编码进子标签名（组重命名需批量改写）；tag 表加 projectID 反向链接列（同一语义多一处结构）；引入 local_notifier / windows 通知插件（无消费者）。

**一手来源**：分支 `feat/p3-horizontal-support`；迁移测试 `app/flutter/test/app_database_test.dart`（v1 库文件迁移到 v2）。
