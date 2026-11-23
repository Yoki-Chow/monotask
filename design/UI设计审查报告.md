# Mono Task Windows 端 UI 设计稿审查报告

- 审查对象（最终版）：`design/pages/` 下 13 个拆分文件，共 52 页（13 个基础页 + 39 个状态变体页）
- 排除对象（旧版，不纳入审查）：`design/monotask-ui-v1.2.drawio`（24 页，2026-11-21 19:36）及 `design/archive/` 下 v1 / v1.1 / v2 / v3 四个历史稿
- 审查日期：2026-11-22（同日完成首轮审查与针对最终版的复核重审）
- 审查方法：
  1. 通过 draw.io CLI 将全部 52 页导出为 2x PNG，逐页视觉核对；
  2. 解析各 `.drawio` XML，对全部图形元素做兄弟节点几何相交计算（共发现 257 处部分重叠，筛除良性包含后确认 11 类真实问题）；
  3. 统计设计稿中实际使用的字号 / 圆角 / 填色 token，并与规范数值逐项比对；
  4. 按 WCAG 2.1 AA 公式计算主要前景/背景色组合的对比度。

---

## 〇、版本范围声明与重审记录

版本判定依据（文件系统时间戳 + 页面清单比对）：

| 版本 | 位置 | 页数 | 最后修改 | 结论 |
|---|---|---|---|---|
| 最终版（本次审查对象） | `design/pages/`（13 文件） | 52（13 基础 + 39 变体） | 2026-11-22 0:07 | 最新 |
| 旧版 | `design/monotask-ui-v1.2.drawio` | 24（13 基础 + 11 行动变体） | 2026-11-21 19:36 | 排除 |
| 历史稿 | `design/archive/`（v1 / v1.1 / v2 / v3） | — | 2026-11-21 及更早 | 排除 |

pages/ 相对旧版 v1.2 的增量：新增 28 个状态变体页（收集 ×4、判断 ×4、项目 ×3、沉淀 ×4、设置-保存失败 ×1、编辑详情 ×2、判断引导 ×2、回收站 ×2、回顾 ×2、搜索 ×2、归档 ×2），v1.2 中已有的 11 个行动变体全部保留。pages/ 为 v1.2 的超集。

重审记录（2026-11-22 第二轮）：
1. 废弃首轮全部导出缓存，按当前磁盘文件重新导出 52 页 PNG；
2. 重跑几何重叠计算（257 处部分重叠）、字号/圆角/填色 token 统计、对比度计算，结果与首轮逐项一致，确认首轮审查对象即为最终版，无旧版混入；
3. 对三处 P1 缺陷（00-总览叠印、02-收集占位符穿透、08-第二问选项状态歧义）从全新导出图重新放大目视复核，三处均仍存在；
4. 修正首轮报告中的页数口径错误：实际为 52 页（首轮误记 48 页），其余结论不受影响。

---

## 一、审查依据：现代 UI 设计规范要点

综合 Apple HIG、Microsoft Fluent 2 / Windows 11、Material Design 3 与 NN/g 可用性研究，本次审查采用以下可量化检查基线（适用于 Windows Flutter 桌面端）。所有引用链接已于 2026-11-23 逐一验证可访问。

| 检查维度 | 基线要求 | 来源 | 原文链接 |
|---|---|---|---|
| 间距网格 | 4px 基准，ramp：2/4/8/12/16/20/24/32/48 | Fluent 2 · Layout | [fluent2.microsoft.design/layout](https://fluent2.microsoft.design/layout) · [Windows 11 Geometry](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/geometry) |
| 圆角 | 控件 4px、容器/浮层 8px、大浮层 12px，全应用 ≤ 3 档 | Windows 11 · Geometry；Fluent 2 · Shapes | [Geometry](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/geometry) · [Shapes](https://fluent2.microsoft.design/shapes) |
| 字号 ramp | Caption 12 · Body 14 · Body Strong 14/600 · Body Large 18 · Subtitle 20 · Title 28；最小可读 12px | Windows 11 · Typography；Apple HIG · Typography | [Windows 11 Typography](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/typography) · [Fluent 2 Typography](https://fluent2.microsoft.design/typography) · [HIG Typography](https://developer.apple.com/design/human-interface-guidelines/typography) |
| 文本对比度 | 正文 ≥ 4.5:1；大文本（≥24px）≥ 3:1；UI 图形 ≥ 3:1 | WCAG 2.1 SC 1.4.3 / 1.4.11 | [SC 1.4.3](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html) · [SC 1.4.11](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html) |
| 桌面命中区 | 鼠标最小 20×20、默认 28×28；触屏 44×48 | macOS HIG · Layout（legacy）；M3 · Accessible design | [macOS HIG Layout](http://leopard-adc.pepas.com/documentation/UserExperience/Conceptual/AppleHIGuidelines/XHIGLayout/XHIGLayout.html) · [M3 Accessible design](https://m3.material.io/foundations/accessible-design/overview) |
| 列表行高 | 紧凑 ≥ 40px、舒适 56px，全局一致 | M3 · Lists specs | [Lists specs](https://m3.material.io/components/lists/specs) |
| 侧边导航 | 展开宽 ≤ 320px、紧凑图标态 48-64px、内容区边距 24px | Windows · NavigationView | [NavigationView](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/navigationview) |
| 状态完备性 | 每个视图需定义：默认/hover/focus/disabled/空/加载/错误/批量 | M3 · State layers；NN/g | [State layers](https://m3.material.io/foundations/interaction/states/state-layers) · [NN/g Empty States](https://www.nngroup.com/articles/empty-state-interface-design/) |
| 空状态三要素 | 说明状态 + 学习线索 + 下一步 CTA | NN/g · Empty State UI | [Empty State Interface Design](https://www.nngroup.com/articles/empty-state-interface-design/) |
| 色彩语义 | 语义 token 而非裸色值；红=危险、绿=成功、琥珀=等待，不得挪用 | Apple HIG · Color；M3 · Color roles | [HIG Color](https://developer.apple.com/design/human-interface-guidelines/color) · [M3 Color roles](https://m3.material.io/styles/color/roles) |
| 主题 | 深浅双主题成对提供，深色不直接反转 | Apple HIG · Color（Dark Mode 章节）；M3 · Color roles | [HIG Color](https://developer.apple.com/design/human-interface-guidelines/color) · [M3 Color roles](https://m3.material.io/styles/color/roles) |

---

## 二、总体评价

### 保持项

1. 状态覆盖完整：每个基础页均配套空态、加载骨架、加载失败、同步失败、保存失败变体；错误态统一提供「重试 + 打开日志目录」两条路径；toast 统一「标题 + 重试 + 补充说明 + 关闭」。这套状态矩阵可直接当验收清单用。
2. 三栏布局比例合理：侧栏 244px（上限 320px）、列表栏约 716px、详情栏约 428px；折叠态 64px 图标栏带计数徽章，与展开态信息连续。
3. 空状态符合 NN/g 三要素（图标、状态说明、下一步指引），多数配主 CTA：行动-空列表「+ 新建行动」、项目-无项目「+ 新建项目」、判断完成「回到收集页」。
4. 快捷键在 UI 中可见标注：Ctrl+F 搜索、Ctrl+Alt+Space 快速收集、Ctrl+A/Esc 多选、Ctrl+6 折叠边栏、Enter 搜索；多选模式给出退出路径提示。
5. 危险操作有二次确认：回收站清空用行内确认横幅（说明同步门控 + 确认清空/取消），批删红色按钮独立分区。
6. 语义色一致：蓝=主操作/选中、绿=成功、琥珀=等待、红=危险/回收站，52 页未发现串色。

待修问题见第三节。P1 共 5 项，其中 3 项是设计稿本身的可见缺陷（文字叠印、占位符穿透、选项状态歧义），会误导实现者。

---

## 三、问题清单

严重度定义：P1 = 可见缺陷或会导致实现错误，必须修；P2 = 规范偏离或潜在风险，应修；P3 = 打磨项，可选。

### P1-1｜00-总览：页脚版权文字与页面卡片说明文字叠印

- 位置：00-总览底部第二行卡片 15-18（行动-今日清空 / 全部完成 / 加载中 / 多选模式）的描述文字区域。
- 证据：几何计算显示页脚文本框 `SF Symbols 版权归 Apple…`（1120×22 @ x400,y944）与第 15-18 号卡片的描述框（156×34 @ y944）重叠，最大覆盖单框面积 65%；导出 PNG 中可见两行文字互相穿透。
- 规范依据：Apple HIG · Layout（内容清晰呈现、元素不得相互遮挡）：<https://developer.apple.com/design/human-interface-guidelines/layout>；Windows 11 · Typography（截断只允许省略号/换行，不允许元素重叠）：<https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/typography>
- 建议：将页脚 credit 行移出卡片网格区域（下移至 y≥1000 或缩短至 ≤360px 宽），并将每张页面卡的描述框限宽为卡片内边距内（156px 内换行）。

### P1-2｜02-收集：输入框占位符与已输入文字同时渲染

- 位置：02-收集基础页，快速收集面板标题输入框与描述输入框。
- 证据：几何计算显示标题值框 `周末去宜家看看书架`（400×40 @x342）与占位框 `标题 *`（300×40 @x484）重叠 258px；描述框中 `预算 800 以内…` 与另一段灰色文字叠印，PNG 中「标题 *」占位文字叠在已输入文字上方。
- 规范依据：Apple HIG · Text fields（占位文本仅在字段为空且未获焦点语义下展示）：<https://developer.apple.com/design/human-interface-guidelines/text-fields>；WinUI · Text box（placeholder 语义与输入态切换）：<https://learn.microsoft.com/en-us/windows/apps/design/controls/text-box>
- 建议：拆成两个状态，空态只显示占位符，有值态只显示值和光标；当前页应删去占位框。`收集-收件箱空` 变体已正确展示纯占位符态，可作为修正参照。

### P1-3｜08-判断引导-第二问：两个选项卡均为强调色边框，选中态不可辨

- 位置：08-判断引导 → 变体「判断引导-第二问」。
- 证据：放大核对显示「多步骤」（白底+蓝边框）与「单步骤」（浅蓝底+蓝边框+蓝标题）两卡边框均为强调蓝。对照第一问页的既定模式（选中=浅蓝底+蓝框，未选=白底+灰框），左卡边框用色错误，视觉上像两项同时选中。
- 规范依据：WCAG 2.1 · SC 1.4.1 Use of Color（选中态不得仅靠颜色承载，且状态样式语言须一致）：<https://www.w3.org/WAI/WCAG21/Understanding/use-of-color.html>；M3 · State layers（selected/hover/focus 状态样式成体系、同一时刻状态唯一）：<https://m3.material.io/foundations/interaction/states/state-layers>；Apple HIG · Color（同一颜色不得承担两种含义）：<https://developer.apple.com/design/human-interface-guidelines/color>
- 建议：未选中的「多步骤」卡边框改回中性灰（与第一问未选项一致），仅保留当前答案卡使用蓝框+浅蓝底。

### P1-4｜全局：字号体系碎片化，且大量字号低于 Windows 最小可读值

- 证据：全部 52 页共出现 17 种字号：9px×3、10px×99、11px×776、12px×1033、13px×458、14px×87、15px×54、16~21px 零星、22px×39、23px×50、26px×39、30px×1。其中 9/10/11px 共 878 处越线。
- 规范依据：Windows 11 · Typography（type ramp 封闭集合，最小 12px Regular / 14px Semibold）：<https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/typography>；Fluent 2 · Typography（同 ramp）：<https://fluent2.microsoft.design/typography>；Apple HIG · Typography（字号层级与最小字号）：<https://developer.apple.com/design/human-interface-guidelines/typography>；Apple HIG · Accessibility（支持用户加大字号且不破版）：<https://developer.apple.com/design/human-interface-guidelines/accessibility>
- 影响：Flutter 实现若照抄 10-11px，在 100% 缩放的 1080p 屏上难以阅读，且无法通过动态字号放大测试。
- 建议：建立 5 档封闭 ramp（`caption 12 / body 14 / bodyStrong 14/600 / subtitle 20 / title 28`）；将现有 10-11px 的辅助信息（时间戳、计数徽章、清单视图小标题）统一升到 12px；26px 页面标题升到 28px；删除 9/13/15/17/19/21/23 等非栅格值。

### P1-5｜全局：小字号彩色文本对比度低于 WCAG AA

- 证据（实测计算，AA 正文要求 4.5:1）：

| 用途 | 色值组合 | 实测 | 结论 |
|---|---|---|---|
| 次要文本（时间/说明） | #8A8D96 / #FFF | 3.32:1 | 不达标（大量 11-12px 使用） |
| 占位/提示文本 | #AEAEB4 / #FFF | 2.21:1 | 不达标 |
| 主按钮白字 | #FFF / #3E7BFA | 3.88:1 | 不达标（12-13px 按钮字） |
| 危险按钮白字（清空回收站） | #FFF / #E5484D | 3.91:1 | 不达标 |
| 浅红横幅红字（同步失败） | #E5484D / #FDECEC | 3.43:1 | 不达标 |
| 成功绿计数/图标 | #30A46C / #FFF | 3.16:1 | 文本不达标（图形勉强 3:1） |
| 琥珀「已等 3 天」 | #C28A00 / #FFF | 3.03:1 | 不达标 |
| 主文本 | #1C1C1E / #FFF | 17.0:1 | 达标 |

- 规范依据：WCAG 2.1 · SC 1.4.3 Contrast (Minimum)（正文 ≥4.5:1、大字 ≥3:1）：<https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html>；WCAG 2.1 · SC 1.4.11 Non-text Contrast（UI 组件/图形 ≥3:1）：<https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html>；Apple HIG · Color（自定义色彩须保证足够对比度）：<https://developer.apple.com/design/human-interface-guidelines/color>
- 建议：① 次要文本加深至 #6B6F76 一档（约 4.6:1），占位符至 #8A8D96；② 强调蓝加深到 #2B63D9 或类似（白字 ≥4.5:1），浅色 chip 内蓝字同理；③ 危险红用 #D93036 级别；④ 绿/琥珀仅用于 ≥3:1 的图形与徽章，文字信息配深一档文字色。

### P2 类（几何重叠与截断风险，均经 XML 坐标证实）

| # | 位置 | 问题（实测重叠） | 建议 | 规范依据 |
|---|---|---|---|---|
| P2-1 | 01/00 任务行 | 标签 chip `#工作` 框宽 148px，与项目 chip `装修书房` 框重叠 12px（00 总览组件演示区同源问题） | chip 宽度改为按内容收缩，行内 chip 间保证 ≥8px 间距 | [Fluent 2 · Layout](https://fluent2.microsoft.design/layout)（4px 间距 ramp）；[HIG · Layout](https://developer.apple.com/design/human-interface-guidelines/layout)（相邻可点元素间距） |
| P2-2 | 01 侧栏子标签 | `深排`/`复盘` 文本框（130px）与右侧计数徽章框重叠 10px | 文本框收窄至 110px 或计数右移 | [Fluent 2 · Layout](https://fluent2.microsoft.design/layout)；[HIG · Layout](https://developer.apple.com/design/human-interface-guidelines/layout)（缩进与层级） |
| P2-3 | 01 行元信息 | 循环 `180 天` 框与时间 `17:30` 框重叠 4px | 元信息组间距 ≥8px | [Fluent 2 · Layout](https://fluent2.microsoft.design/layout) |
| P2-4 | 02 头部 | `快速入口 Ctrl+Alt+Space`（216px）与 `开始判断`（118px）按钮框重叠 4px | 按钮间距 ≥12px | [macOS HIG · Layout (legacy)](http://leopard-adc.pepas.com/documentation/UserExperience/Conceptual/AppleHIGuidelines/XHIGLayout/XHIGLayout.html)（控件组间距 12px）；[Fluent 2 · Layout](https://fluent2.microsoft.design/layout) |
| P2-5 | 03 判断页头 | 标题 `判断` 框（120px）与 `第 3 张·共 6 张` 框重叠 30px；进度文本框与进度条起点重叠 22px | 收窄标题框；文本与进度条左对齐栅格化 | [Fluent 2 · Layout](https://fluent2.microsoft.design/layout)（栅格与对齐） |
| P2-6 | 03/08 判断卡 | 卡片标题框固定 592px，与右上角 `09:58 采集` chip（固定 @x1098）框交叠 76px。mock 文字短未暴露，长标题必然截断或重叠 | 标题设 maxLines+ellipsis，时间 chip 改为 flex 尾随 | [Windows 11 · Typography](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/typography)（截断策略：省略号+换行）；[HIG · Layout](https://developer.apple.com/design/human-interface-guidelines/layout)（内容不相互遮挡） |
| P2-7 | 04-项目-搜索无结果 | 输入框内 `Ctrl F` 键位提示 chip 与清除按钮 `×` 重叠 32px | 有查询词时隐藏键位 chip 或右移 × | [WinUI · Text box](https://learn.microsoft.com/en-us/windows/apps/design/controls/text-box)（输入态元素互斥）；[HIG · Text fields](https://developer.apple.com/design/human-interface-guidelines/text-fields) |
| P2-8 | 05-沉淀 分区卡 | 卡名框与计数框各重叠 6px；详情行 `回炉` 与 `升级为行动` 按钮框重叠 16px | 同 P2-1，按内容收缩 | [Fluent 2 · Layout](https://fluent2.microsoft.design/layout) |
| P2-9 | 05-沉淀-列表视图 | 表头 `条数`/`最近条目` 框重叠 40px；`入口` 列表头框（@x1364+160）超出窗口右缘 44px | 表头列宽栅格化（4 的倍数），右缘留 24px 边距 | [NavigationView](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/navigationview)（内容区边距 24px）；[Fluent 2 · Layout](https://fluent2.microsoft.design/layout) |
| P2-10 | 全局窗口框 | `win_w`(y36) 与 `win_win`(y42) 两个 1440×900 矩形存在 6px 垂直错位，标题栏叠压窗口框 13-15px | 统一窗口外框坐标；此为底稿模板问题，会复制到每页 | [Windows 11 · Geometry](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/geometry)（窗口几何与描边） |

### P2 类（规范与系统性问题）

| # | 问题 | 证据 | 建议 | 规范依据 |
|---|---|---|---|---|
| P2-11 | 灰阶表面色碎片化 | 填色统计出现 11 种近似浅灰：#ECECF0/#F2F2F6/#F7F7F9/#F6F6F8/#EFEFF3/#F4F4F7/#F2F2F5/#FBFBFD/#F7F8FA/#FAFAFC/#E9EAEE | 收敛为 4 个语义 surface token：`surface`(#FFF)/`surfaceLow`(#F7F7F9)/`surfaceHigh`(#F2F2F6)/`border`(#E9EAEE)，其余全部替换 | [M3 · Color roles](https://m3.material.io/styles/color/roles)（surface/surfaceContainer 色阶体系）；[Windows 11 · Layering](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/layering)（用有限表面色阶表达层级）；[HIG · Color](https://developer.apple.com/design/human-interface-guidelines/color)（语义色而非裸色值） |
| P2-12 | 圆角值碎片化 | arcSize 出现 2/4/5/6/7/8/9/10/11/12/14/15/16/17/18/20/22 共 17 档 | 收敛为 4px（控件）/8px（容器）/12px（浮层）三档 + 圆形 | [Windows 11 · Geometry](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/geometry)（控件 4px / 窗口 8px / 最大 12px）；[Fluent 2 · Shapes](https://fluent2.microsoft.design/shapes)（圆角 token） |
| P2-13 | 缺深色主题稿 | 设置页提供 跟随系统/浅色/深色 切换，但 52 页全部为浅色稿 | 深色主题至少覆盖 5 个基础页；深色下降低大面积饱和色亮度、用表面色阶替代阴影 | [HIG · Color](https://developer.apple.com/design/human-interface-guidelines/color)（Dark Mode：成对提供浅/深变体、不直接反转）；[M3 · Color roles](https://m3.material.io/styles/color/roles)（每个角色提供浅/深两套值） |
| P2-14 | 缺 hover / focus-visible / pressed 状态 | 全部 52 页未描绘任何指针悬停与键盘焦点态 | 桌面端必备；focus 指示 2px 描边、hover 8% 状态层，建议补 1 页状态规范页 | [M3 · State layers](https://m3.material.io/foundations/interaction/states/state-layers)（hover 8%/focus 10%/press 10%）；[WCAG SC 2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG21/Understanding/focus-visible.html)（焦点态不可移除）；[Windows 11 · Keyboard interactions](https://learn.microsoft.com/en-us/windows/apps/develop/input/keyboard-interactions) |
| P2-15 | 缺窄窗口响应式稿 | 「折叠边栏」是手动折叠（Ctrl+6），无窗口 <1008px 的自动降级稿 | 补 1024px / 800px 两档窗口稿 | [NavigationView](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/navigationview)（≤640 Minimal / 641-1007 Compact / ≥1008 Left 自适应断点）；[Fluent 2 · Layout](https://fluent2.microsoft.design/layout)（响应式断点） |
| P2-16 | 09-回收站-空：空态下「清空回收站」红色按钮仍可点 | 空态页头部按钮未隐藏/禁用 | 空态隐藏该按钮（防呆） | [HIG · Buttons](https://developer.apple.com/design/human-interface-guidelines/buttons)（控件仅在可执行时呈现/启用）；[NN/g · Preventing User Errors](https://www.nngroup.com/articles/slips/)（约束不可用操作） |
| P2-17 | mock 数据自相矛盾（多页） | ① 01-空列表：头部 tab 行动 0 但侧栏仍显示 12；② 04-无项目：侧栏项目仍 3；③ 05-回收站选中：计数 5 但列表仅 2 行；④ 09-清空确认：确认条 5 条 vs 2 行；⑤ 12-归档-空：搜索占位 `搜索` 与基础页 `归档内检索` 不一致；⑥ 02-同步失败：`开始判断 6` 但收件箱（示意）为空 | 统一每页侧栏/tab 计数与列表内容；变体页数据应与所描绘状态一致 | [NN/g · Empty State UI](https://www.nngroup.com/articles/empty-state-interface-design/)（空态页面各区域内容须自洽）。注：本条属设计交付一致性要求，无单一直接规范条款 |
| P2-18 | 列表/内容卡填充策略不统一（多页） | 实测各页高度策略不一致：01-行动列表卡撑满内容区（内容底边距卡底仅 39px 内边距，为正确范式）；09-回收站列表卡仅 372px 高（内容区约 860px，下方约 320px 灰底空白）、12-归档列表卡下方约 380px 空白、11-搜索分组卡仅 164px 高、05-沉淀详情卡仅 232px 高，均随内容收缩悬在灰底上；04-项目子行动清单卡固定 680px 高但内容仅至 73%（卡内底部留白 192px，已目视确认） | 在设计规范中明确统一策略：a) 主列表视图 = 卡片撑满内容区剩余高度 + 列表内部滚动（与 01-行动一致）；b) 次要内容卡 = 高度自适应内容；并在设计稿标注各列表的滚动行为与空余区域的处理方式 | [HIG · Layout](https://developer.apple.com/design/human-interface-guidelines/layout)（内容区利用与滚动边界）；[Fluent 2 · Layout](https://fluent2.microsoft.design/layout)（内容区填充）；[M3 · Lists specs](https://m3.material.io/components/lists/specs)（列表容器行为） |
| P2-19 | 顶栏结构跨页不统一（11 个基础页实测） | ① 页面标题两制：9 页 28px @y100，03-判断与 07-编辑详情 18px @y98；② 主操作按钮右缘基准 1444px（01/02/04/10/12），但 09-回收站「清空回收站」右缘 1304px（偏左 140px）、05-沉淀 segmented 右缘 1439px、07 的 × 孤悬于 1146px；③ 顶栏控件高度三档混用：32px（多数页）/ 30px（05/10 segmented）/ 28px（03 整行）；④ 搜索入口三种模式并存：04 页内框（宽 260）、12 页内框（宽 240）、11 独立首行（宽 640）、其余页依赖全局 Ctrl+F；⑤ 同类筛选 chips 行 y 不一致：01 筛选行 y=224，11 筛选行 y=235，且 11 的「类型」与「标签」chips 混排一行 | 建立顶栏规范：标题统一 28px @y100、x=314（与内容左缘 312 对齐）；右侧控件右缘统一 1444px、高统一 32px、垂直中心与标题中心对齐；03/07 聚焦流页若刻意降级标题需在设计规范中注明例外；页内搜索二选一（统一 260px 框，或全部走全局搜索页）；筛选行起始 y 与 chips 规格统一 token 化 | [HIG · Layout](https://developer.apple.com/design/human-interface-guidelines/layout)（一致性与对齐）；[Windows 11 · Typography](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/typography)（Title 28 字阶）；[Fluent 2 · Layout](https://fluent2.microsoft.design/layout)（栅格与控件尺寸一致） |

### P3 类（打磨项）

| # | 位置 | 建议 | 规范依据 |
|---|---|---|---|
| P3-1 | 07-编辑详情 | 关闭 × 位于窗口右上角而卡片居中，距离过远；建议 × 移至卡片右上角，并标注 Esc=收起、Ctrl+Enter=保存 | [WinUI · Dialogs](https://learn.microsoft.com/en-us/windows/apps/design/controls/dialogs-and-flyouts/dialogs)（关闭按钮位置与 Esc 语义）；[HIG · Text fields](https://developer.apple.com/design/human-interface-guidelines/text-fields)（编辑流快捷键） |
| P3-2 | 06-设置 | 三栏瀑布布局卡片高度参差、页面下半 40% 空白；建议限宽 960-1200px 单列或双列栅格，分区标题左对齐（落地方案详见第七节） | [HIG · Settings](https://developer.apple.com/design/human-interface-guidelines/settings)（设置页分组与对齐方式）；[HIG · Layout](https://developer.apple.com/design/human-interface-guidelines/layout)（对齐与分组） |
| P3-3 | 05-沉淀基础页 | 同帧同时渲染「卡片视图」与「列表视图」，与 segmented 互斥语义矛盾（列表视图已有独立变体页）；基础页应只保留一种，另一态注明见变体页 | [HIG · Layout](https://developer.apple.com/design/human-interface-guidelines/layout)（渐进式披露、互斥视图状态唯一） |
| P3-4 | 03/08 判断卡 | 卡片高度约 370px 但内容集中在上半部，选项与底部按钮之间约 100px 空洞；建议卡片高度自适应内容 | [HIG · Layout](https://developer.apple.com/design/human-interface-guidelines/layout)（就近分组与留白节奏）；[Fluent 2 · Layout](https://fluent2.microsoft.design/layout)（组内间距 < 组间间距） |
| P3-5 | 04 检查器 | 「检查器」为开发工具术语（Xcode Inspector），面向终端用户建议改「项目详情」 | [HIG · Writing](https://developer.apple.com/design/human-interface-guidelines/writing)（面向用户的措辞）；[Windows · Writing style](https://learn.microsoft.com/en-us/windows/apps/design/style/writing-style)（术语用户化） |
| P3-6 | 10-回顾 | 回顾完成后头部「完成回顾」仍为可用主按钮态，应转为禁用或隐藏；`（循环 180 天)` 出现全角（+半角）混用，建议统一全角括号 | [HIG · Buttons](https://developer.apple.com/design/human-interface-guidelines/buttons)（已完成操作后按钮态）；[HIG · Writing](https://developer.apple.com/design/human-interface-guidelines/writing)（标点一致性）；[Windows · Writing style](https://learn.microsoft.com/en-us/windows/apps/design/style/writing-style) |
| P3-7 | 04-项目-搜索无结果 | 输入框未展示查询词（占位符态），与「无结果」叙事不符；行动页同状态已正确展示 xyz!abc，可对齐 | [HIG · Text fields](https://developer.apple.com/design/human-interface-guidelines/text-fields)（保持查询上下文）；[NN/g · Empty State UI](https://www.nngroup.com/articles/empty-state-interface-design/)（状态说明与界面内容呼应） |
| P3-8 | 01/02 侧栏 | 子标签 `深排` 为非常用词，建议确认是否为「深度排期」缩写并在文档中注明，避免实现者误认为错字 | [HIG · Writing](https://developer.apple.com/design/human-interface-guidelines/writing)（术语一致性） |
| P3-9 | 01-多选模式 | 「已选择 3 项」横幅与被替换的 tab chips 同坐标叠放（bbox 完全重叠），实现语义是替换而非覆盖；建议设计稿中将原 tab 行删除以免误读 | [Windows 11 · Keyboard interactions](https://learn.microsoft.com/en-us/windows/apps/develop/input/keyboard-interactions)（多选进入/退出语义）。注：本条属交付一致性要求 |
| P3-10 | 全局 | 主按钮高度 32px 达桌面标准，但若规划触屏（Surface）场景，高频操作命中区建议拉伸至 ≥40px | [M3 · Accessible design](https://m3.material.io/foundations/accessible-design/overview)（触控目标尺寸）；[HIG · Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility)（目标尺寸） |
| P3-11 | 01-行动 / 11-搜索 标签筛选区 | 建议部分折叠而非全部折叠：① 状态/类型 tab 行保留常驻（高频导航入口）；② 标签 chips 折叠为「标签筛选」按钮，按钮上显示已激活数（如「标签 ×2」），点击弹出 popover 按分组多选，激活时按钮转强调态；或混合式，默认露出最常用 3 个标签 +「+N 更多」展开。理由：应用共 28 个标签 / 4 组，现行平铺 5 个 chips 的布局在标签增长后必然溢出；渐进披露可省一行垂直空间并降低视觉噪音，但标签同时是高频过滤入口，全折叠会抬高常用过滤的操作成本，故保留 tab、只折叠标签。11-搜索页的「类型」chips 与「标签」chips 应拆为两段（同 P2-19） | [NN/g · Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/)（高频选项常驻、大量低频选项按需展开）；[M3 · Filter chips](https://m3.material.io/components/filter-chips/overview)（筛选 chips 组件语义、激活态与收起形态） |

---

## 四、逐页速评

| 页面 | 视觉核对结论 | 主要问题 |
|---|---|---|
| 00 总览 | 组件与色板齐全 | P1-1 底部叠印；P2-10 窗口框错位 |
| 01 行动 | 三栏骨架、分组列表、详情栏结构完整 | P2-1/2/3 chip 重叠；P2-19 顶栏规范待套用；P2-17 计数不一致（空列表变体）；P3-11 标签筛选建议折叠 |
| 01×11 状态变体 | 空态/骨架/错误/多选覆盖完整 | P2-17；多选横幅叠放语义（P3-9） |
| 02 收集 | 快速收集+收件箱清晰 | P1-2 占位符穿透；P2-4 头部按钮 4px 重叠 |
| 03 判断 | 卡片流+五分区出口清晰 | P2-5/6 页头与标题框重叠；P2-19 标题 18px/控件 28px 与全局 28px/32px 不一致（若为聚焦态特例需注明）；卡片下部空洞（P3-4） |
| 04 项目 | 三栏+项目详情+进度条结构完整 | P2-7 键位提示与 × 重叠；P2-18 子行动卡内部留白 192px；P3-5 术语；P2-17 |
| 05 沉淀 | 分区卡+详情+回顾入口结构完整 | P2-8/9 表头越界；P2-18 详情卡随内容收缩；P3-3 双视图同帧 |
| 06 设置 | 卡片分区清楚 | P3-2 布局松散（方案 B 单列行式已采纳，见第七节）；保存失败变体内容过度简化（仅剩外观卡） |
| 07 编辑详情 | 表单结构、错误校验态正确 | P3-1 关闭位置（另见 P2-19 孤悬 ×）；P2-19 标题降级需注明；变体-保存失败仅保留标题（过简） |
| 08 判断引导 | 两问引导流完整 | P1-3 选项状态歧义 |
| 09 回收站 | 同步门控说明+行内确认完整 | P2-16 空态按钮；P2-19 主按钮右缘偏左 140px；P2-17 计数；P2-18 列表卡未撑满内容区（下方约 320px 空白） |
| 10 回顾 | 四节回顾+升级操作清晰 | P3-6 完成后按钮态；括号混用 |
| 11 搜索 | 最近搜索+热门标签落地页完整 | P2-18 分组卡随内容收缩；P2-19 筛选行 y 偏移且类型/标签 chips 混排；P3-11 标签筛选建议折叠；无结果缺「清除搜索」CTA（轻） |
| 12 归档 | 月份分组+批量恢复+统计完整 | P2-17 占位符不一致；P2-18 列表卡未撑满内容区（下方约 380px 空白） |

---

## 五、附录：设计 token 实测统计

### 字号分布（52 页合计）

```
 9px ×3   10px ×99   11px ×776   12px ×1033   13px ×458
14px ×87   15px ×54   16px ×1     17px ×3      18px ×16
19px ×10   20px ×5    21px ×3     22px ×39     23px ×50
26px ×39   30px ×1
低于 12px 最小值合计：878 处
```

### 圆角分布（arcSize 档位）

```
2,4,5,6,7,8,9,10,11,12,14,15,16,17,18,20,22，共 17 档
高频：0(直角)×1193、12×334、1(rounded标记)×1024、16×96、15×54、14×75、9×76、10×62
```

### 高频填色（Top 15）

```
#FFFFFF ×245   #EAF1FF ×155(选中浅蓝底)   #ECECF0 ×148   #F2F2F6 ×146
#F7F7F9 ×125   #3E7BFA ×102(强调蓝)      #30A46C ×53(成功绿)
#8A8D96 ×51(次要文本)   #F6F6F8 ×51   #EFEFF3 ×23
#FDECEC ×16(浅红底)     #E5484D ×12(危险红)    #D5E4FF ×12
#1C1C1E ×11(主文本)     #E7F6F4 ×11(浅绿底)
```

### 主要几何常量（抽取自 XML）

```
窗口基准 1440×900；侧栏展开 244px；折叠栏 64px；列表栏 716px；详情栏 ~428px
导航行高 42px；任务行高 ~58px；按钮高 30-32px；顶栏高 40px；头部内容边距 ~24px
```

---

## 六、修复优先级路线

1. 先修 P1-1 / P1-2 / P1-3（三处可见缺陷，改动量小）；
2. 建立设计 token 页：封闭字号 ramp（12/14/20/28）、3 档圆角、4 个表面色，以及修正后的强调蓝/危险红/次要文本色（同时解决 P1-4、P1-5、P2-11、P2-12），作为 00-总览的新增分区；
3. 批量替换各页非栅格字号与灰阶（建议用脚本对 XML 做 fontSize / fillColor 映射替换后人工校对）；
4. 补状态规范页：hover / focus-visible / pressed / disabled 四态控件样例 + 深色主题 5 基础页 + 1024/800px 窄窗口稿（P2-13/14/15）；
5. 清理 P2-17 mock 数据一致性，统一 P2-18 列表填充策略（在设计规范页明确「主列表撑满内容区+内部滚动」规则），随后按第四节逐页表复核 P3 项；
6. 统一顶栏规范（P2-19）：按 P2-19 建议重绘 11 个基础页顶栏（标题 28px、右侧控件右缘 1444px、高 32px、搜索入口统一），并按 P3-11 将标签筛选改为「保留 tab + 标签折叠按钮」形态；
7. 按第七节方案 B 重绘设置页：去卡片化单列行式，8 组合并为 5 组，限宽 640-720px 满高滚动。

---

## 七、设置页（06）改进方案（P3-2 落地）

> 决策记录（2026-11-23）：采纳方案 B（单列行式）作为设置页最终方案；方案 C 仅作为未来设置项增长后的演进路径，当前不实施。

问题回顾：现行三栏瀑布卡片将仅有的 8 组 / 约 12 个设置项铺满 1440px 画布，卡片高度参差、下半约 40% 空白，信息密度过低且无增长结构。

### 三方案对比

| 维度 | A · 三栏瀑布卡片（现状，废弃） | B · 单列行式（已采纳） | C · 左导航 + 右行式（未来演进） |
|---|---|---|---|
| 空间利用 | 差（约 40% 空白） | 高（限宽 + 满高滚动） | 高 |
| 平台契合 | 低 | 中高 | 高（Win11 设置范式） |
| 扩展性 | 低 | 中（≤20 项舒适） | 高（分组导航） |
| 改动成本 | 零 | 低 | 中 |
| 适用场景 | 基线参考 | 当前 12 项设置首选 | 设置超 20 项后演进 |

### 已采纳方案 B 落地规格

1. 去卡片化：设置项以「行」呈现（名称+说明居左，控件居右），行高 40-44px，行间距 4-8px，分组间距 24-32px，组间 1px 分隔线，即 Fluent/Win11 设置的行式范式，也与本应用其余页面的列表密度一致；
2. 限宽：内容区 640-720px，居中或与列表页头左对齐，剩余宽度留白，不再用卡片填空；
3. 分组合并：8 组收敛为 4-5 组，即外观 / 收集与减压（收集偏好+快捷入口）/ 整理（回顾+归档+垃圾箱）/ 数据与导出（导出+同步）/ 关于（版本+标签管理入口）；
4. 分区标题：13-14px semibold 左对齐，替代卡片盒标题；
5. 满高滚动：设置内容区随窗口满高、内部滚动。

### 演进触发条件（按需转方案 C）

设置项超过 20 项，或出现账户/同步/备份/自动化规则这类需要二级分区的配置时，再演进为 Windows 11 设置范式：左侧二级 NavigationView 分类导航（240px）+ 右侧行式内容区，与主侧栏 244px 视觉语言保持一致。当前不实施。

规范依据：[HIG · Settings](https://developer.apple.com/design/human-interface-guidelines/settings)（设置页分组、行式布局与措辞）；[HIG · Layout](https://developer.apple.com/design/human-interface-guidelines/layout)（对齐与分组）；[NavigationView](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/navigationview)（二级导航范式与 240px 面板宽）；[Fluent 2 · Layout](https://fluent2.microsoft.design/layout)（间距 ramp）。
