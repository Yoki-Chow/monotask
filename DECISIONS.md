# DECISIONS

追加式决策日志，只记本仓库的新决策。演变历史由 git 承担，本文件只记「现在是什么结论、为什么」。

## 2026-12-04 完成反馈改版（文档先行）：完成圈 success 色、完成态无删除线、渐隐时长补 token

**问题**：行为规格改版（等待中改内置清单视图、显示已完成开关、完成后延迟离场）落文档时，完成圈配色与完成态字色同页稿冲突：01-行动-今日清空 页稿画 primary 实底白勾，13-交互状态 写完成态 textFaint 加删除线。

**决策**：完成圈完成后底 success（浅 #22803C / 深 #4CB782）、勾白；完成态标题与说明 textFaint、不加删除线；渐隐时长补动效 token durationFast = 200ms（无页稿，新建）。drawio 页稿不再改，以 design-system.md 为准。规格由用户定稿（2026-12-04），代码实现随行为变更另行落地。

**理由**：完成是「成功」语义，success token 已有（今日清空横幅同色系）；删除线与「完成态不加删除线」的新规格冲突；仓库现有过渡动画均为 200ms，无独立的动效 token，补 token 后四处共用。

**一手来源**：features/actions.md（complete-hold）、features/filters.md、design/design-system.md（复选框和完成圈 / 任务行 / 多选面板 / 动效）。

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

## 2026-12-02 Windows UI 重构收集页与判断页：面板常驻 + 判断改路由，普通模式两步确认，草稿挂壳层

**问题**：收集页按 02-收集 重构时，收集面板是常驻卡还是弹层，「收起」与 collect.md「常规启动不自动打开面板」怎么共存，进判断页再回来草稿怎么保留；判断从收集页内嵌改为路由 judge 后队列怎么冻结、普通模式要不要「确认过卡」这一步、队列顺序怎么持久化；设计稿没画或与契约不一致的地方（收集页搜索框、快速入口、行首圆点 / 文件图标、减压出口、空态卡）怎么落。

**决策**：
1. 收集面板是页面内的常驻卡（02-收集 316,184 1132x148 surfaceLow 底 + accentBorder 描边）。默认展开；点「收起」收成 44 高的提示条，收起状态持久化到 `local_meta.capturePanelCollapsed`（02-收集-面板收起 批注「收起状态跨会话保留」）；收件箱为空时不显示「收起」（02-收集-收件箱空 页稿）。collect.md「常规启动不自动打开面板」在新形态下对应「上次没收起就展开」，不再有独立的弹层打开动作。
2. 草稿（标题 / 描述）挂在壳层的 `CaptureDraft` 上，收集页只持有控制器并双向同步；收起、进判断页再回来（收集页随路由重建）草稿都在。草稿只在内存，不跨进程。
3. 「快速入口 Ctrl+Alt+Space」：顶栏按钮与壳层快捷键（经 `PageHotkeys.onQuickCapture`，只有收集页登记）都展开面板并聚焦标题。应用失焦时的系统级全局热键要注册 Windows 热键插件，未做。
4. 判断改路由：收集页「开始判断 N」push `AppRoute.judge`，`JudgePage` 进入时用 `inboxSnapshot()` 冻结队列（判断中的新收集不插队）；关闭 / Esc / 减压出口 / 「回到收集页」都是 `router.back()`。无壳层（安卓原型）时收集页内嵌 `JudgePage`。
5. 普通模式按 judge.md「确认与跳过」做成两步：点归类行只是选中（左缘 3px accent 竖条、图标与文字 accent），「确认过卡」才落库；未选确认 = 跳过。引导模式仍是终点选择即提交，不显示「确认过卡」。
6. 队列顺序：LIFO / FIFO 由 `local_meta.queueOrder` 持久化；进入时 FIFO = 快照整体反转，切换时当前卡不动、剩余卡片按 updatedAt 重排。
7. 卡片标题 / 描述是内联输入框（03-判断 340,188 光标）：回车或失焦即写库（`updateItemFields`）并回写快照；确认 / 跳过前先提交编辑，保证「新建项目」取到改后标题（judge.md 判据 12）。
8. 全部过卡后停在「判断完成」页（03-判断-收件箱已清空）：successSoft 方块 + 「N 张卡片已全部归类 3 条行动 · 1 个项目」统计 + 「回到收集页」；完成页仍可撤回。旧实现「队列耗尽自动退回收集页」取消。
9. 设计稿留白处：收集页稿没画搜索框，按 13-交互状态「浏览管理页统一 260px 页内检索框」与 search.md 判据 5 在顶栏加 `SearchBox`（`inboxSearch`，归档页随 feat/ui-archive 换同一组件）；行首 6px accent 圆点用于所有行（稿上 2 行画的是文件图标，没有可依据的规则，数据层也没有来源字段）；「同步失败」页无同步通道不落（PR2 决策 4）；减压出口按设置 `reliefExit` 显示，≤900 隐藏；判断卡上的标签 chip 是判断中选的标签（收件条目本身不挂标签，tags.md）；`watchTagsByItem` 加 `ORDER BY tags.name`（无序 join 让行尾 chip 顺序随库实例变化，actions golden 比对失败过）。
10. 判断页加载失败态按 03-判断-加载失败 落了 ErrorState + 重试，触发注入随 PR12。

**理由**：
1. 页面稿里面板是页面的一部分而不是弹层，「收起状态跨会话保留」只有常驻卡才成立。
2. 草稿挂壳层比挂页面 State 多一个 10 行的类，换来进判断再回来不丢字；写库存草稿每键一次 IO，不取。
3. 两步确认来自 judge.md 判据 7 / 10 / 11 的「并确认」与页面稿的「确认过卡」按钮；旧实现的即点即过卡与契约不符。
4. 顺序切换只重排剩余卡片：当前卡已在审，重排它会丢用户已选的归类与标签。

**未采用的候选**：收集面板做成弹层 + 启动不打开（与页面稿的常驻卡不符）；草稿每键写 local_meta（IO 频繁且无跨进程需求）；判断仍在收集页内嵌渲染（路由 key 要换回 route-judge，页面会重建，与路由可达测试冲突）；普通模式保留即点即过卡（与 judge.md「并确认」不符）。

**一手来源**：分支 `feat/ui-collect-judge`；`app/flutter/lib/ui/collect/`（collect_page.dart、inbox_row.dart、capture_draft.dart、judge_page.dart、judge_guide.dart）、`app/flutter/lib/ui/shared/controls.dart`（TopBarButton）、`app/flutter/lib/ui/shared/page_header.dart`（titleWidth / afterSubtitle）、`app/flutter/lib/ui/shell/shell_scope.dart`（onQuickCapture）、`app/flutter/lib/db/app_database.dart`（inboxSnapshot、watchTagsByItem ORDER BY）、`test/collect_test.dart`（9 项）、`test/judge_test.dart`（10 项）、`test/golden/collect_page_golden_test.dart`、`test/golden/judge_page_golden_test.dart`。

## 2026-12-02 Windows UI 重构判断引导页：按 07-判断引导 重做样式，副标题与跳过随模式切换

**问题**：判断引导 7 页（07-判断引导）是整页重画还是只换选项区；引导的副标题「第 N 问 · 共 M 问」在第一问时链长未知怎么取值；07-p06 完成摘要页与 judge.md「终点选择即提交过卡」冲突听谁的；设计稿各页没画撤回、不需要行动页没画返回，但 judge.md 要求两者都在；选项卡的蓝色高亮、引导模式的路由归属怎么落。

**决策**：
1. 引导模式整页换装：标题「判断 · 引导模式」（titleWidth 220），副标题 = 当前步骤的「第 N 问 · 共 M 问」（`GuideStep.stageLabel`，经 `onStageChanged` 从 GuideFlow 回传）；右侧按钮换成 撤回 / 退出引导（`judgeGuideExit`）/ 跳过（`judgeSkip` 从底部行移到顶栏，07 各页 1328,104）/ 关闭，普通模式的 顺序 / 引导开关 / 减压出口在引导下隐藏。卡内是 步骤点 + 面包屑 + 问题 + 选项卡，卡底固定行 = 返回上一级 +（执行 / 延迟页）完成说明与主按钮「完成」。普通模式布局不变。
2. 副标题问数逐页对齐设计稿：第一问「共 2 问」（链长在第一问时未知，取最小链）、不需要行动 / 多步骤「第 2 问 · 共 2 问」、第三问「第 3 问 · 共 3 问」、执行 / 延迟「第 3 问 · 立即执行 / 延迟执行」。
3. 07-p06 完成摘要页（已归类为行动 + 判断下一张）不落：它与 judge.md「终点的选择即提交过卡」和判据 10「选择即过卡，直接进下一张」冲突，按契约保持提交后自动进下一张；「判断下一张」按钮也去掉。
4. 契约优先于页稿的两处：撤回（judgeUndo）保留在引导顶栏（judge.md 判据 14 要求引导内可撤回，07 各页未画）；不需要行动页保留返回上一级（judge.md「除第一问外可返回上一级」，p02 未画）。第一问的返回按钮照 p00 的 jg_dis 覆层落成置灰不可点。
5. 步骤点按页稿：走过的绿实底、当前的蓝实底带序号、第一问补一个描边未来点；执行 / 延迟算第 4 站（p04/p05 四点）。选项卡的蓝色高亮卡（p00 需要行动 / p01 单步骤 / p05 不关联）落成 hover 态（accentSoft 底 + accentBorder 描边），静态保持白底描边，避免暗示默认选择；延迟页「不关联」按 p05 的 pt0 高亮落成默认选中态。
6. 引导仍是判断页内的一种模式（judge.md guide-mode「判断的两种模式之一」，判据 9 要求退出再进默认普通），不开独立路由 judgeGuide；HANDOFF 的 PR6 表格里「路由 judgeGuide」按契约不改。
7. 第二问问题文案按设计拆开：面包屑保留完整句「需要行动 → 需要多步骤完成吗？」，问题行用页稿的「它需要多个步骤吗？」（原实现的全句问题取消）。延迟页快捷日期第三项按 p05 用「下周一」（key `guideDelayNextMonday`）替换原「后天」。
8. 引导卡保留标题 / 描述内联输入与标签行：judge.md guide-mode「每一步展示卡片（标题 / 描述随时可改）」，07 页稿未画描述与标签；留白按契约补。进度条沿用队列进度（与普通模式同一条 judge-progress），07 页稿的填充比例（25% / 50% / 62% / 75%）不对应任何可计算量。
9. q2 多步骤落点、q1b 三分支、执行 / 延迟语义与 key 全部不变（guideQ1Action 等沿用），测试只改文案断言与第一问返回键的判据（从「不存在」改为「置灰不可点」）。

**理由**：
1. 07 页稿的头部 / 卡底与普通模式差异是整页级的：副标题文案、按钮组、卡底行都不同，只在选项区做条件渲染会让 judge_page 布满 if。
2. 副标题取「逐页对齐」而不是动态链长：设计稿自己在 p00（共 2 问）与 p03（共 3 问）之间就不一致，动态计算无据可依。
3. p06 与契约冲突时按既定规则走 judge.md：判据是验收标准，页稿是视觉参考。

**一手来源**：分支 `feat/ui-judge-guide`；`app/flutter/lib/ui/collect/judge_guide.dart`（重写：步骤点 / 面包屑 / 大选项卡 / 行选项 / tile 卡 / 延迟页日期与项目区 / 卡底固定行）、`app/flutter/lib/ui/collect/judge_page.dart`（头部引导分支、卡底行普通模式限定）、`test/judge_guide_test.dart`（10 项）、`test/golden/judge_guide_golden_test.dart`、`test/golden/goldens/judge_guide.light.png`。

## 2026-12-02 Windows UI 重构项目页：三栏重建，侧栏高亮随路由，子行动完成圈

**问题**：项目页按 04-项目 重建时，页稿的第三栏「项目详情」（名称 / 类型 / 标签 / 预估完成 / 创建于 / 归档）复用壳层右栏还是页面自己画；子行动计数与「预计」字段用哪些列；页稿没画的标签筛选怎么保留；页稿把已完成子行动排在活跃前面要不要跟；列表行的 N/M 计数怎么一次拿到。

**决策**：
1. 项目页 = 项目卡列表（264 卡，行内 5/9 进度条 + 预计 / 标签元信息，选中行 accentSoft）+ 子行动卡（完成圈 16、日程 chip「今天 20:00」、新增输入 + 添加、降级到收件箱）；第三栏复用壳层详情面板：点项目行 = 选中 + `onOpenDetail(project.id)`，面板内是 DetailPane 通用字段与操作。DetailPane 为项目新增「归档」按钮（`detailArchiveProject`）：archive 只收 completed，活跃项目走 complete → archive 两步，子行动挂载不动，列表按状态过滤自然隐藏。
2. 「预计」= `scheduledAt`（projects.md「字段含预估完成时间」，schema 无独立 dueAt）；列表行元信息 `预计 MM-dd · #首个标签`，无日程显示「无期限」。行内 N/M 计数走新查询 `watchProjectChildCounts()`（一次监听全项目，避免每行一个 stream）；详情卡子行动列表走新查询 `watchProjectChildren`（active + completed，活跃在前），旧 `watchChildren`（仅 active）保留给既有测试与调用方。
3. 筛选行（全部 / 标签）保留：页稿基础页没画，但 projects.md 判据 5 要求按标签筛选命中，放在页稿头部与卡片之间留白区（58px 空档），入口与行动页同款 TagFilterRow。页内搜索（SearchBox `projectSearch`，Ctrl F 提示）按页稿落在头部，空查询不影响列表。
4. 子行动完成圈沿用行动页归档策略：完成后按 `archiveMode` 自动 / 手动归档；自动模式下完成子行动转 archived 后从列表消失（watchProjectChildren 只收 active + completed），这是既有归档策略的自然结果，不为列表保完成态。
5. 状态页：无项目 / 搜索无结果 / 加载失败落在整片描边卡（`projects-state-card`），与收集页状态页同构；加载失败重试 = 递增 nonce 重建 stream；触发注入随 PR12。≤900 详情整页替换列表（壳层详情面板收起，返回键回列表）。
6. 侧栏高亮修为随路由：Sidebar 自己 `AnimatedBuilder(router)` 重算高亮。这是 PR2 以来的旧 bug——侧栏不在壳层 `_content()` 的 ListenableBuilder 子树里，跨分区导航后高亮停在旧分区（项目页 golden 三栏取证时发现）；此前未被测到是因为行动 / 收集同属一个高亮分区。
7. 与页稿的其他偏差：已完成子行动页稿排在活跃前面，实现活跃在前、已完成灰显跟后（批量完成时的可操作性）；「新增子行动」页稿是一个按钮，实现为常驻输入框 + 添加按钮（沿用 full_ui_test 的 newChildInput / addChild 判据路径）；详情面板字段名与页稿不同（日程 vs 预估完成，无「创建于」——schema 无 createdAt）。

**理由**：
1. 第三栏如果页面自己画，壳层详情面板与它会在 240px 右栏上互相遮挡；复用后行为与「行动-已选中」一致（Esc 收起、点子行动换内容）。
2. 行内计数每行一个 `watchChildren` stream 会在项目多时炸监听数；一次查询分组是既有 `watchTagsByItem` 的同款做法。

**一手来源**：分支 `feat/ui-projects`；`app/flutter/lib/ui/projects/projects_page.dart`（重写）、`app/flutter/lib/ui/shell/sidebar.dart`（高亮随路由）、`app/flutter/lib/ui/detail/detail_pane.dart`（项目归档按钮）、`app/flutter/lib/ui/app_shell.dart`（projects 接线 onOpenLogs）、`app/flutter/lib/db/app_database.dart`（watchProjectChildren、watchProjectChildCounts）、`test/projects_page_test.dart`（6 项）、`test/golden/projects_page_golden_test.dart`、`test/golden/goldens/projects_page.light.png`、`test/full_ui_test.dart`（项目两测适配）。

## 2026-12-02 Windows UI 重构沉淀页与回收站：分段视图持久化、分区卡选中内联详情、回收站两步清空

**问题**：沉淀页按 05-沉淀 重建时，页稿「回收站选中」态把回收站详情画在分区卡下方，回收站要不要还有独立整页（08-回收站 3 页、路由 trash）；清空回收站的确认交互落在哪里；someday 行的标签 chip 与 tags.md「只有行动与项目可挂标签」冲突听谁的；「N 天后清除」的红灰档怎么划；页稿没画的统计入口怎么保住判据 7。

**决策**：
1. 沉淀页 = 头部（搜索 `boxesSearch` + 分段控件 卡片/列表，keyPrefix `boxesView`）+ 四张分区卡（未来可能会 / 参考资料 / 归档 / 回收站，大数字计数用各自分区色，选中 accentSoft + accentBorder）+ 选中盒内联详情 + 底部 回顾 / 统计 入口条。分区卡常驻可见，点卡即切换详情，不再有「进盒子 → 返回」的导航层（full_ui_test / judge_guide_test 的 backToBoxes 步骤删除）。默认选中未来可能会（05 p00）。
2. 视图切换持久化 `local_meta.boxesView`（boxes.md 判据 3）。列表视图 = 分区 | 条数 | 最近条目 | 入口 表格，「查看」切回卡片视图并选中该盒。
3. 回收站两层：沉淀页内联详情（恢复 + 「N 天后清除」chip + 「打开回收站」按钮）与独立整页 TrashPage（route trash，08 三页：门控说明 + 待清除 + 清空回收站）。清空是两步确认：点「清空回收站」出确认条（确认清空全部 N 条？），确认前行 chip 转「即将清除」白字红底；确认走 `purgeAllTrashed`，空态清空按钮置灰。入口链：沉淀详情 → 整页；整页返回走 PageHeader onBack（页稿没画返回键）。
4. someday 行不显示标签 chip：设计稿 05 p00 画了 #工作 / #周末 chip，但 tags.md「标签只随行动与项目落库」与 `TagService.attachTags` 的 kind 校验都排除 someday，数据层永远为空；行组件保留 chip 渲染位，golden 种子按契约造（不挂标签）。理由：设计稿留白 / 矛盾处契约优先（同 judge p06 先例）。
5. 「N 天后清除」chip：剩余天数 = 清理周期 − 已过整天；≤7 天红（dangerSoft 底 + dangerText 字，08 各页 2/5 天红、8/20/26 天灰的分界）；已到期「待清除」；周期未设置（meta 无 trashCycleDays）不显示 chip。
6. 统计入口保留为底部入口条（页稿只画回顾）：boxes.md 判据 7「统计入口存在且点击有响应」，点按展开占位说明卡（`boxes-stats`）。回顾条「开始回顾」push route review（PR9 填充）。周期文案沿用设置值（默认 30 天）。
7. 同步失败页（05 p04）不落：无同步通道（PR2 决策 4 延续）。归档仍走沉淀页内联详情（月分组 + 旧 SearchField，search.md 判据 5 保留），PR9 归档独立页落地时迁移。

**理由**：
1. 页稿分区卡与详情同屏（p02 回收站选中）说明卡片是「选中态」而非「导航入口」，分层导航会让分区卡消失、与页稿不符。
2. 清空确认放在回收站整页而非内联：物理清除是高危操作，整页的门控说明 + 两步确认与 08-p02 页稿一致。

**未采用的候选**：回收站只做内联不做整页（08 三页无着落）；someday 行硬造标签数据（违反 attachTags 校验）；清空用 ShadDialog（页稿画的是页内确认条）。

**一手来源**：分支 `feat/ui-boxes`；`app/flutter/lib/ui/boxes/boxes_page.dart`（重写：分区卡 / 卡片视图详情 / 列表视图表格 / 回顾统计条 / TrashRow 公开）、`app/flutter/lib/ui/boxes/trash_page.dart`（新，route trash）、`app/flutter/lib/ui/app_shell.dart`（trash 接线）、`test/boxes_page_test.dart`（5 项）、`test/golden/boxes_page_golden_test.dart`、`test/golden/trash_page_golden_test.dart`、`test/golden/goldens/boxes_page.light.png`、`test/golden/goldens/trash_page.light.png`、`test/full_ui_test.dart` 与 `test/judge_guide_test.dart`（backToBoxes 步骤删除）。

## 2026-12-02 Windows UI 重构回顾页与归档页：四节翻阅、完成回顾摘要、月度时间线独立页

**问题**：回顾（09）按页稿是整页流程还是卡片、「本次已翻阅 N / 4 节」怎么计数、周期与上次时间从哪来、完成摘要里「完成 1 条今日行动」的入口在哪；归档（11）从沉淀页内联迁到独立页后，排序 / 批量恢复 / 懒加载怎么落、完成日期用哪列、检索结果的分组方式。

**决策**：
1. 回顾是沉淀入口 push 的整页（route review）：标题下周期行（`reviewCycleDays` 缺省 7 → 「每周五 09:00」；1 / 3 / 30 分别渲染 每天 / 每 3 天 / 每月 09:00）+「上次 N 天前」（`reviewLastAt`）；头部 全部盒子 / 自定义 分段（自定义范围 review.md 留待 MVP 后，选中只显示占位说明，仍翻全部盒子）+ 完成回顾（primary）。四节 = 今日行动 / 等待中 / 项目进度 / 未来可能会 · 一键升级；点节头标记「翻阅」，计数「本次已翻阅 N / 4 节」。完成回顾写 `reviewLastAt`，摘要「升级 X 条未来可能会 · 完成 Y 条今日行动 · 下次回顾 <日期> 周五 09:00」（下次 = lastReview + 周期，9:00）。
2. 「完成 1 条今日行动」页稿没画完成圈但摘要要计数：今日行动行给完成圈（`review-complete-<id>`），完成走行动页同款自动归档策略并计数。someday 行三出口 = 升级为行动（ToAction）/ 升级为项目（ToNewProject）/ 回炉（toInbox），回炉不计入升级数。someday 行不显示标签 chip（同沉淀页：tags.md 契约只有行动与项目可挂标签，05/09 页稿的 #工作 chip 不落）。
3. 无内容态（09 p02）：四节全空 → EmptyState「各盒子暂无内容可回顾」+ 完成回顾置灰；完成页（09 p01）：success 方块 + 摘要 + 关闭（router.back）+ 底部「所有盒子都已翻阅 / 回顾周期到点后会再次提醒」。
4. 归档迁独立页（route archive）：沉淀页归档卡详情降为计数摘要 + 「打开归档」入口（与回收站详情同构）。月度时间线按 updatedAt 分月（月标签 = 年 + 月；归档 / 完成 / 创建三时间在 schema 里只有 updatedAt 一列，用它）；行 = 多选圈 + 类型（行动 accent / 项目 reference 色）+ 标题 + 完成了 MM-dd + 原路恢复（ts.restore，原路含原项目挂载）。
5. 排序循环切换 时间倒序 → 时间正序 → 名称倒序 → 名称正序（`archiveSort` 一键循环，持久化，判据 3）；检索时结果按事务类型分组（判据 2），检索框换 SearchBox（`archiveSearch`，search.md 判据 5 从「归档仍用旧 SearchField」升级为统一组件）。批量恢复 = 选中行集合一次 restore，成功 toast（AppToast 非危险样式，3 秒自动消失）。
6. 懒加载：每屏 50 条，滚动到 90% 增量 +50（archive.md 判据 5 要求不内存全量渲染；过滤 / 排序仍在内存做，1000 条级别可接受）。归档统计卡（本月 / 上月 / 全部）按 updatedAt 月界统计。空态（11 p01）+ 加载失败态（重试 / 打开日志目录，注入随 PR12）。
7. 「完成回顾」入口链：沉淀页底部回顾条「开始回顾」push route review；review / archive 页返回走 PageHeader onBack（页稿未画返回键）。

**理由**：
1. 翻阅计数取「点节头」而不是滚动检测：滚动可见性判定依赖 viewport 时序，FakeAsync 测试不稳定；点节头语义是用户显式确认该节看过。
2. 归档留在内存排序 + 分页渲染，而不是数据库分页：drift 的 limit/offset 分页要为每种排序写查询，当前量级（判据 5 的 1000 条）内存排序 + 50 条增量渲染已满足「不一次性渲染全量」。

**未采用的候选**：回顾做成沉淀页内嵌卡片（09 页稿是整页标题「回顾」+ 独立完成流程）；归档详情保留在沉淀页（两处月分组实现漂移）；完成日期用独立 archivedAt 列（schema 无此列，迁移表加列超出本 MR 范围）。

**一手来源**：分支 `feat/ui-review-archive`；`app/flutter/lib/ui/boxes/review_page.dart`（新，route review）、`app/flutter/lib/ui/boxes/archive_page.dart`（新，route archive）、`app/flutter/lib/ui/boxes/boxes_page.dart`（归档详情降为入口卡，删旧月分组实现）、`app/flutter/lib/ui/app_shell.dart`（review / archive 接线）、`test/review_archive_test.dart`（5 项）、`test/golden/review_page_golden_test.dart`、`test/golden/archive_page_golden_test.dart`、`test/golden/goldens/review_page.light.png`、`test/golden/goldens/archive_page.light.png`、`test/full_ui_test.dart`（归档两测适配独立页与 SearchBox）。

## 2026-12-02 Windows UI 重构搜索页：独立 route search，类型分组结果 + 最近搜索持久化

**问题**：全局搜索从行动页页内搜索升级为独立页（10-搜索 3 页 / Ctrl+F）后，类型筛选的「沉淀 / 归档」不是 kind 而是投影组合怎么分组；最近搜索存哪、什么时机写入；输入框在结果视图要不要保留；「退出再进」的测试路径怎么走稳。

**决策**：
1. 搜索页 = route search（Ctrl+F push，PageHeader 返回 + 关闭按钮）：顶部 SearchBox（初始态与结果视图共享，p00 356,180 带当前关键词），下方结果区。分组 = 收件（kind=inbox）/ 行动（kind=action 非归档）/ 项目（kind=project 非归档）/ 沉淀（someday ∪ reference）/ 归档（status=archived）——类型筛选按「组名」过滤而不是 kind（searchItems 的 kind 参数不够用，取全量后在内存分组 / 过滤；查询本身仍是 SQL LIKE title+note）。垃圾箱排除由 `searchItems` 的 status 过滤保证（search.md 判据 1）。
2. 类型筛选行 = 全部 / 收件 / 行动 / 项目 / 沉淀 / 归档 文字 chip（选中 accent）；标签筛选复用 TagFilterRow（组展开 filterTagIDs，组 ∪ 子标签 ∪ 经项目继承，search.md 判据 3）。筛选行放横向滚动容器防溢出。
3. 最近搜索持久化 `local_meta.recentSearches`（JSON 数组，上限 5，提交时去重插首）；初始态（未提交查询）显示 最近搜索 + 热门标签（前 6 个非组标签 chip，点击挂上标签筛选）。
4. 结果行 = 标题 + 元信息（行动 = 日程时间 chip；归档 = 完成了 MM-dd · 可原路恢复；项目 / 收件 / 沉淀 = 说明文字），点击经 `onOpenDetail` 进壳层右栏详情，行上无完成 / 删除等直接操作（search.md open-detail / 判据 4）。
5. 测试路径：输入框获焦后 Esc / Ctrl+F 会被文本编辑快捷键链吞掉，「退出再进」改用页面「关闭」按钮（router.back）；清空关键词提交回到初始态，最近搜索来自持久化 meta（同会话渲染 + meta 断言双证）。全量重挂 App 后 autofocus 在测试下恢复不稳定，不作为验证路径。

**理由**：
1. searchItems 已排除垃圾箱并支持 tagIDs（直挂 ∪ 经项目），分组与类型过滤在内存做即可承载「沉淀 = 两种 kind、归档 = 一种 status」的投影语义，不为筛选扩 SQL。
2. 最近搜索只在提交时写入：输入过程不落库，Esc 放弃的草稿不污染记录。

**一手来源**：分支 `feat/ui-search`；`app/flutter/lib/ui/search/search_page.dart`（新，route search）、`app/flutter/lib/ui/app_shell.dart`（search 接线，_RouteStub 全部清空）、`test/search_page_test.dart`（6 项）、`test/golden/search_page_golden_test.dart`、`test/golden/goldens/search_page.light.png`、`test/app_shell_test.dart`（Ctrl+F 入口既有用例保持通过）。

## 2026-12-02 Windows UI 重构设置页：方案 B 单列行布局，写入失败 toast 可重试

**问题**：设置页按 06-设置 方案 B（分区标题在卡外、行 = 标签左控件右）重排时，旧卡片布局的键位（choice-* / settings-* / 标签管理 / 导出注入点）怎么保；保存失败态（p01）的「写入失败 → 修改暂存在内存中 → 重试」落在哪一层；回顾周期键 reviewCycle（weekly）与回顾页 reviewCycleDays（数字）分裂怎么合。

**决策**：
1. 方案 B 布局：分区标题（captionStrong muted）在描边卡外，卡内行 = 标签（+弱说明）左、控件右（TopBarButton 选项组 / ShadSwitch / 目录行）。全部既有键位保留（choice-themeMode-dark、settings-reliefExit / reviewNotify / continuousCapture / autoExport、newTag / newTagGroup / renameTag / deleteTag / addChildTag、pickExportDir / exportNow / exportDirPath / lastExportAt、settingsScroll、promptInput / promptConfirm），full_ui 设置用例零改动通过。
2. 保存失败态（06 p01）：设置写入收敛到单点 `_saveMeta`（可注入 `writeMeta` 假件，生产走 db.metaSet）；失败把待写值暂存内存并出右下角 AppToast（「设置保存失败 · 配置文件被占用」/「修改暂存在内存中」/ 重试 + 关闭）；重试走同一单点，成功落库并撤 toast。写入注入沿 MonotaskApp → AppShell → SettingsPage 穿透（与 pickDirectory / runExport 同款）。
3. 回顾周期统一到 `reviewCycleDays`（1 / 3 / 7 / 30，标签 每天 / 每 3 天 / 每周 / 每月）：回顾页（route review）读的就是这个键，旧 reviewCycle（weekly）键作废。选项控件从 ghost/secondary 按钮换 TopBarButton（选中 soft 底），禁用态 = 当前值不可再点。
4. 版本行按页稿落「0.9.0」静态值；设备 ID 行保留。减压出口的键名沿用 settings-reliefExit（collect.md / judge.md 语义不变）。
5. 测试：settings_save_test 1 项（注入前一次写入失败的假件：toast 三要素、未落库、重试成功落库并撤 toast）。

**理由**：
1. 写入单点 + 注入假件：失败态是「写」的行为而非某个控件的，散在各控件的 try/catch 会漏（改键名就漏一处）。

**未采用的候选**：失败后 UI 保持新值等待重试（ShadSwitch 值来自 meta 快照，回显旧值更诚实，toast 说明「暂存在内存中」足矣）；失败弹窗（页稿是右下角 toast）。

**一手来源**：分支 `feat/ui-settings`；`app/flutter/lib/ui/settings/settings_page.dart`（重写：分区卡 + 行布局、_saveMeta 单点、失败 toast）、`app/flutter/lib/ui/app_shell.dart` 与 `app/flutter/lib/main.dart`（writeMeta 穿透）、`test/settings_save_test.dart`（1 项）、`test/golden/settings_page_golden_test.dart`、`test/golden/goldens/settings_page.light.png`。

## 2026-12-02 Windows UI 重构收尾：深色 5 页 golden，加载失败态补注入入口，深浅共用一套几何

**问题**：PR12 收尾时，12-深色主题 5 页（行动 / 收集 / 判断 / 项目 / 沉淀）怎么取证；行动页与判断页的加载失败态 UI（PR2 已落 ErrorState）一直只有渲染没有触发通道；14-响应式 两页（1024 / 800 宽）与 PR2 已落的断点测试是否重复；深色稿与浅色稿的色板差异落在哪一层。

**决策**：
1. 深色取证 = 五个页级 golden 测试参数化为 `shoot(dark)`，同一套种子数据分别出 `.light.png` 与 `.dark.png`（12-深色主题 各页与对应浅色基础页布局完全同构，只有色板反转：正文 #E8E9EC、次级 #A6A9AF、主色 #4C8DFF、警示 #E0A63D）。不新增深色专页测试：色板本身已有 theme_test 锁值，golden 锁的是「页面在深色下整体可用」。项目页深色走 `MonotaskApp(themeMode: dark)`（整窗含壳层），其余四页走 `goldenHarness(dark: true)`（内容区）。
2. 失败态注入入口：行动页加 `watchActionsOverride`（测试注入报错流，生产为 null 走 db 流），判断页加 `inboxSnapshotOverride`（注入抛错假件）。与 settings 的 `writeMeta` 同款参数注入，壳层接线默认 null 不动。`test/states_test.dart` 两项：报错触发 ErrorState（标题 / 描述文案断言）→ 切换假件为好流后点「重试」恢复列表 / 卡片。收集页「同步失败」仍不落（无同步通道，PR2 决策 4）；归档 / 项目页的失败态注入此前已各自落地。
3. 响应式复核结论：14-响应式 p00（1024 宽）/ p01（800 宽）画的行动页裁剪（隐藏搜索框与筛选行、按钮缩「新建」、800 再隐藏分段）与 PR2 `actions_page_test.dart` 既有断点用例逐条对上，不新增代码；壳层断点（1024 折叠侧栏、800 minimal、1440 恢复）在 app_shell_test 既有用例。深色 golden 沿用 1440x900 基准，不为窄宽出图。
4. 深色与浅色共用 tokens.dart 的几何 / 字阶 / 间距，只在 theme.dart 的两套 ShadThemeData 色板分叉；golden 基线各 10 张（5 页 × 2），连跑 3 次字节级一致。

**理由**：
1. 同种子双出图：深色稿与浅色稿同构意味着深色用例的正确性只剩「色板反转且可读」，seed 复用让两图可逐区域对照；若深色另造数据，两图差异会混入数据差异。
2. 参数注入而不是把 db 做成接口：AppDatabase 是 drift 具体类，为两个失败态抽接口是全库改动；页面已有多处注入先例（pickDirectory / runExport / writeMeta），失败注入排齐即可。

**未采用的候选**：深色独立 seed / 独立测试文件（数据差异污染对照）；把 db 抽成接口 mock（全库改动，收益只有两个错误分支）；响应式重写断点测试（与 PR2 既有用例重复）。

**一手来源**：分支 `feat/ui-states`；`app/flutter/lib/ui/actions/actions_page.dart`（watchActionsOverride）、`app/flutter/lib/ui/collect/judge_page.dart`（inboxSnapshotOverride）、`app/flutter/test/states_test.dart`（2 项）、五个页级 golden 测试参数化（actions / collect / judge / projects / boxes）、`test/golden/goldens/*.dark.png` 5 张新基线、`test/golden/settings_page_golden_test.dart`（清未使用 import）。
