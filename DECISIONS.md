# DECISIONS

追加式决策日志，只记本仓库的新决策。演变历史由 git 承担，本文件只记「现在是什么结论、为什么」。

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

## 2026-12-02 Windows UI 重构：保留 shadcn_ui 做基础控件层，设计 token 从 drawio XML 单一来源生成

**问题**：按 `design/pages/` 的 62 页设计稿重构 Windows 端 UI 时，基础控件层是继续用 shadcn_ui 换主题，还是退回 Material / 自绘；颜色、字号、圆角、几何常量从哪里来。

**决策**：
1. 保留 shadcn_ui（0.58.0）做基础控件层（按钮、输入框、对话框、开关、toast、popover），用设计 token 重写 `ShadThemeData` 浅深两套；侧栏、任务行、chip、分段控件、筛选行等设计稿特有的组件自绘。
2. 设计 token 的唯一事实源是 `design/pages/*.drawio` 的未压缩 mxGraph XML：色板取 00-总览，字阶 / 圆角 / 开关 / 几何取 13-交互状态与各基础页坐标。token 落在 `app/flutter/lib/ui/tokens.dart`，`test/theme_test.dart` 逐项断言。
3. 页面 XML 里的半像素字号（10.5 / 11.5 / 12.5 / 13.5）按封闭字阶归档：≤ 11.5 → 12，12.5 / 13.5 → 14。字重按 XML 的 fontStyle=1 落位：28 标题 / 18 分区 / 14 分组头 / 12 侧栏分区说明为 600，20 卡片标题为 500。
4. 详情侧栏宽取 240：行动-已选中 页列表右缘 1182、详情文字起点 1272、右缘 1448，按 32 内边距反推；13-交互状态 写的 192 与页面稿不符，以页面稿为准。

**理由**：
1. 现有 UI 11 个文件全部 import shadcn_ui，Shad 控件用法 200 余处（ShadTheme.of 39、ShadButton 各变体 80、ShadInput 9、ShadDialog 4、ShadSwitch 3、ShadCard 10），安卓壳层原型 `ui/prototype/android_shell_prototype.dart` 同样基于 shadcn。换主题只改 `theme.dart` + 新增 `tokens.dart`；退回 Material 要重写全部页面与原型。
2. 审查报告 `design/UI设计审查报告.md` 基于旧版 52 页，之后已有 12 个 fix(design) 提交落地；以 XML 为准可以避免把过期结论写进代码。
3. 用测试锁 token 值，后续任何 PR 改色改字号都必须同时改断言，偏离设计稿会被 CI 拦下。

**未采用的候选**：退回 Material + 自绘（重写量大，且设计稿的侧栏 / 任务行本就要自绘，基础控件层得不到收益）；照审查报告写 token（报告口径过期，且其中字阶建议与 13-交互状态 的 5 档封闭字阶不一致）；照页面半像素字号原样写（Flutter 落到 11.5 / 12.5 会与 Windows 12px 最小可读值冲突，且违反封闭字阶）。

**一手来源**：分支 `feat/ui-tokens`；`app/flutter/lib/ui/tokens.dart`、`app/flutter/lib/ui/theme.dart`、`app/flutter/test/theme_test.dart`（17 项断言）；解析脚本与元素表在本地 `.audit/ui-refactor/`（parse-drawio.ps1、elements.tsv 6169 个元素、tokens.tsv）。

## 2026-12-02 Windows UI 重构壳层：类型化路由枚举 + 路由栈，详情改内容区内联面板

**问题**：壳层按设计稿重构时，导航用什么模型（索引 switch / Navigator / go_router）；详情面板沿用右侧 ShadSheet 还是按设计稿做内容区内联面板；设计稿没画全的两处（折叠开关位置、同步状态文案）怎么落。

**决策**：
1. 导航 = `enum AppRoute`（11 个路由对应设计稿可达页面）+ `AppRouter extends ChangeNotifier` 的路由栈。侧栏入口走 `enter`（栈底重置），流程页走 `push` / `back`。页面根节点挂 `Key('route-<name>')`，路由可达测试按 key 断言。不引入 go_router，不用 Navigator 1.0 push。
2. 详情 = 内容区右侧内联面板 240 宽（`shell/detail_panel.dart`），点行后滑出、列表收窄，Esc 或关闭键收起；≤1200 宽按 14-响应式 收起。ShadSheet 不再用于 Windows 壳层，安卓原型保留 sheet 承载。
3. 折叠开关放侧栏左下角（设置项下方）。设计稿「行动-折叠边栏」页批注写「点击侧栏左下角折叠按钮」，但展开态与折叠态两页都没有画出该按钮，位置按批注落。
4. 侧栏底部同步状态显示「仅本地」+ 绿点。设计稿写「已同步 · 刚刚」，但当前没有同步通道（data-sync.md 只是契约，DECISIONS 2026-11-09 已点名通知通道未决策），不能在 UI 上声称已同步。

**理由**：
1. 桌面应用没有 URL / 深链需求；11 个路由、侧栏高亮按分区归并（judge → collect，trash / review / archive → boxes）用一个枚举 + 栈就能表达，`AppRouter` 约 70 行、零依赖。go_router 要加依赖并重写测试装配；Navigator 1.0 的 push 语义与「侧栏入口替换栈底」冲突。
2. 设计稿「行动-已选中」页明确：列表收窄、详情自右侧滑出、行内编辑；sheet 是覆盖层，会挡住列表，与「点空白处收起」也不一致。
3. 断点自动折叠与手动折叠分开记：`_userCollapsed` 为 null 时跟随断点，用户点过开关后以用户为准，断点切换时重置。

**未采用的候选**：go_router（依赖 + 路由树 + ShellRoute，收益只有深链）；Navigator 1.0 push（无法表达入口替换栈底，侧栏高亮要另算）；沿用 ShadSheet（与设计稿的列表收窄 / 行内编辑不符）。

**一手来源**：分支 `feat/ui-shell`；`app/flutter/lib/ui/shell/`（app_router.dart、shell_scope.dart、sidebar.dart、title_bar.dart、detail_panel.dart、saved_views.dart）、`app/flutter/lib/ui/app_shell.dart`、`test/app_shell_test.dart`（8 项：标题栏几何、侧栏几何与折叠、路由可达、快捷键、详情面板、断点）。

## 2026-12-02 Windows UI 重构行动页：筛选以路由参数为唯一事实源，页面级快捷键登记，设计稿留白处的落法

**问题**：行动页（01-行动 13 个状态页）重构时，页内标签下拉、侧栏标签项、清单视图三处入口怎么共用一个筛选状态；多选模式的 Esc / Ctrl+A 怎么接进壳层的 CallbackShortcuts（按键只从获焦节点向上冒泡，页面在没有控件获焦时收不到）；设计稿没画或画得不一致的地方（日程视图、下拉样式、「打开日志目录」、今日清空的判据、筛选中的按钮行、收起键）怎么落。

**决策**：
1. 筛选的唯一事实源是 `AppRouter.arg`（`TagFilterArg` / `SavedViewArg`）。页内下拉选标签走 `router.enter(AppRoute.actions, arg:)`，侧栏标签项与清单视图也走同一入口；页面在 `didUpdateWidget` 里按 arg 解析（组展开仍用 `TagService.filterTagIDs`），解析期间列表走骨架。清单视图只存 `tagID` 一种条件（`SavedViewsStore`），「保存为清单视图」保存当前标签筛选。
2. 壳层新增 `PageHotkeys`（经 `ShellScope.hotkeys` 暴露）：页面在 `didChangeDependencies` 登记 `onEscape`（返回 true = 已处理）与 `onSelectAll`，`dispose` 时只清自己登记的闭包。壳层 Esc 顺序：收详情 → 问页面 → 退栈；Ctrl+A 默认无动作，交给页面。
3. 多选：「多选」按钮或 Ctrl+A 进入（Ctrl+A 进入即全选当前列表），Esc 退出；批量面板 118 宽在列表右侧，五个操作全部可达。新增 `TransitionService.moveToProject`（只改 parentID，目标须为存活项目），contracts/schema.md 迁移表补「补挂项目」一行。
4. 「今日清空」横幅的判据：`watchActionsSettledToday`（今天 updatedAt 的 completed / archived 行动，且日程在今天之前）。今天组为空且有已结条目时显示灰字完成行 + 横幅；全部活跃行动为空时文案换成「全部完成，干得漂亮」。
5. 设计稿留白处：日程视图无页面稿，按 actions.md 做「月网格 7×6 + 下方当天列表」，色值沿用行动页 token；标签下拉用 shadcn `ShadPopover` 默认样式（13-交互状态 没有 popover 规格）；「打开日志目录」接 `openDataDir`（当前没有日志文件，打开 sqlite 所在的应用数据目录，测试可注入）；筛选行右端 ⌄ 实现为「收起筛选行」，收起后按钮移到 tab 行右端；p08「筛选无结果」页没画「保存为清单视图 / 多选」两个按钮，但判据 7 要求筛选中能保存视图，所以筛选中保留整行。
6. 页内搜索只查 kind = action（含归档、不含垃圾箱，与 search.md 一致），结果行无完成圈；跨盒子全局搜索随 `feat/ui-search` 落到 route-search，其判据 2/3/4 的测试届时恢复。

**理由**：
1. 侧栏高亮按 `router.arg` 判断，页面如果自己另存一份筛选状态，两处会在重命名 / 切视图时漂移；走同一路由参数后只有一份。
2. 按键事件只沿焦点链冒泡，页面内的 `CallbackShortcuts` 在没有控件获焦时收不到 Esc；把登记处放在壳层是改动最小且不引入 Focus 争抢的做法。
3. `pickOption` 取消与「脱离项目」都返回 null，用字符串哨兵区分取消和清空。

**一手来源**：分支 `feat/ui-actions`；`app/flutter/lib/ui/actions/`（actions_page.dart、action_row.dart、schedule_view.dart）、`app/flutter/lib/ui/shared/dialogs.dart`、`app/flutter/lib/ui/shell/shell_scope.dart`、`app/flutter/lib/db/app_database.dart`（`watchTagsByItem`、`watchActionsSettledToday`）、`app/flutter/lib/domain/transition.dart`、`test/actions_page_test.dart`（12 项）、`test/golden/actions_page_golden_test.dart`。
