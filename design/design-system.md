# Mono Task 设计系统（Windows 端）

这份文档定义 Windows 端所有界面的颜色、字号、间距、圆角、控件尺寸和状态。它和代码里的 `app/flutter/lib/ui/tokens.dart` 一一对应。改设计先改这里和 tokens，再改页面。

## 事实源的顺序

四处记录同一件事时，按下面的顺序取值：

1. 这份文档。
2. `app/flutter/lib/ui/tokens.dart` 和 `theme.dart`。
3. `DECISIONS.md` 里记录的有意偏离。
4. `design/pages/*.drawio` 原型页。

drawio 页是画图时的坐标，不再单独改。现有偏离在 DECISIONS.md 里逐条记录，没有记录的偏离按本文档修。

已知一处三方不一致：13-交互状态 页写详情侧栏宽 192，DECISIONS.md 定 240，实现是 240。本文档取 240。

## 怎么读代码

| 内容 | 位置 |
|---|---|
| 字号、行高、圆角、间距、布局常量、控件尺寸 | `AppTokens.*`（tokens.dart） |
| 浅色色板 | `AppColorsLight.*` |
| 深色色板 | `AppColorsDark.*` |
| 主色族以外的扩展色 | `ShadTheme.of(context).colorScheme.custom['<key>']`，key 见 `appCustomColorKeys` |
| shadcn 主题映射（文字、按钮尺寸、开关、圆角） | `theme.dart` 的 `_buildTheme` |

页面代码不写颜色、字号、圆角的字面值。间距用 `AppTokens.spaceN`，不在 4px 栅格上的微调加 `// optical <原因>` 注释。

## 色板

### 浅色

| 名称 | 值 | 用途 |
|---|---|---|
| background / card / popover | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23FFFFFF' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #FFFFFF | 内容区、卡片、浮层底 |
| foreground | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%231C1C1E' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #1C1C1E | 正文 |
| primary | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%232B63D9' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #2B63D9 | 主按钮底、选中态文字、链接、焦点环 |
| primaryForeground | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23FFFFFF' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #FFFFFF | 主按钮文字 |
| secondary / muted | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23F2F2F6' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #F2F2F6 | 次级按钮底、chip 底 |
| secondaryForeground | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%231C1C1E' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #1C1C1E | 次级按钮文字 |
| mutedForeground | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%236B6F76' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #6B6F76 | 说明文字、占位符、图标 |
| accent / accentSoft | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23EAF1FF' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #EAF1FF | 选中项底 |
| accentForeground | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%232B63D9' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #2B63D9 | 选中项文字 |
| accentBorder | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23C7D8FF' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #C7D8FF | 选中 tab 边框 |
| destructive | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23D93036' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #D93036 | 危险按钮底 |
| destructiveForeground | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23FFFFFF' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #FFFFFF | 危险按钮文字 |
| dangerSoft | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23FDECEC' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #FDECEC | 「即将清除」chip 底 |
| dangerText | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23B3261E' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #B3261E | 「N 天后清除」红字 |
| success / successSoft | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%2322803C' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #22803C / <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23E7F6F4' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #E7F6F4 | 成功图标、「今天全部完成」横幅 |
| warning | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%239A6D00' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #9A6D00 | 「已等 3 天」 |
| someday / somedaySoft | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%237A5AF8' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #7A5AF8 / <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23F1EDFE' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #F1EDFE | 未来可能会分区 |
| reference | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%230F8A7D' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #0F8A7D | 参考资料分区 |
| border | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23E9EAEE' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #E9EAEE | 边框、分隔线 |
| borderStrong | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23D9DAE0' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #D9DAE0 | 需要比普通边框深一档的描边 |
| input | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23E3E3E9' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #E3E3E9 | 输入框边框 |
| divider | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23F2F2F6' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #F2F2F6 | 列表行分隔线 |
| surfaceLow | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23F7F7F9' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #F7F7F9 | 标题栏、侧栏底 |
| surfaceHigh | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23F2F2F6' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #F2F2F6 | 输入框底、悬停底 |
| textFaint | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%238A8D96' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #8A8D96 | 时间戳、分区说明、计数 |
| selection | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%232B63D9' fill-opacity%3D'0.2' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #332B63D9 | 文本选区 |
| brandNavy / brandCream / brandOrange | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%231A3446' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #1A3446 / <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23EFECE1' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #EFECE1 / <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23B64B29' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #B64B29 | 仅图标和启动画面 |

### 深色

| 名称 | 值 |
|---|---|
| background | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23232529' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #232529 |
| foreground | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23E8E9EC' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #E8E9EC |
| card | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%2326282D' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #26282D |
| secondary / muted / surfaceHigh / popover | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%232A2D33' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #2A2D33 |
| primary / ring / accentForeground | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%234C8DFF' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #4C8DFF |
| primaryForeground | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23FFFFFF' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #FFFFFF |
| accent / accentSoft | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%231E2F4D' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #1E2F4D |
| destructive / dangerText | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23E5646A' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #E5646A |
| border / input | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%233A3D44' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #3A3D44 |
| borderStrong | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%2345484F' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #45484F |
| divider | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%232E3136' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #2E3136 |
| surfaceLow | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%231F2126' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #1F2126 |
| textFaint | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%237C7F86' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #7C7F86 |
| mutedForeground | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23A6A9AF' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #A6A9AF |
| accentBorder | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%232F4A7A' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #2F4A7A |
| dangerSoft | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%233A2426' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #3A2426 |
| success / successSoft | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%234CB782' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #4CB782 / <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%231E3634' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #1E3634 |
| warning | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23E0A63D' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #E0A63D |
| someday / somedaySoft | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%23A58BFF' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #A58BFF / <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%232C2440' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #2C2440 |
| reference | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%233DBDAF' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #3DBDAF |
| selection | <img src="data:image/svg+xml,%3Csvg xmlns%3D'http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg' width%3D'14' height%3D'14'%3E%3Crect width%3D'14' height%3D'14' rx%3D'3' fill%3D'%234C8DFF' fill-opacity%3D'0.25' stroke%3D'%23D9DAE0' stroke-width%3D'1'%2F%3E%3C%2Fsvg%3E" width="14" height="14"> #404C8DFF |

### 对比度（WCAG 2.x，按公式计算）

| 色对 | 浅色 | 深色 | 12px 文字 AA 4.5:1 |
|---|---|---|---|
| textFaint on surfaceLow | 3.10 | 4.02 | 否 |
| textFaint on background | 3.32 | | 否 |
| mutedForeground on background | 5.05 | | 是 |
| mutedForeground on surfaceLow | 4.72 | | 是 |
| accentForeground on accentSoft | 4.76 | | 是 |
| warning on background | 4.60 | | 是 |
| dangerText on dangerSoft | 5.72 | | 是 |
| surfaceHigh on surfaceLow（悬停底） | 1.04 | | 否，见待决项 |

## 字体

字体 Noto Sans SC，打包 Regular / Medium / Bold 三个字重。拉丁字母和中文用同一字体，不另设西文字体。

| 名称 | 字号 | 行高 | 字重 | 用途 |
|---|---|---|---|---|
| h1 | 28 | 34 | 600 | 页面标题 |
| h2 | 20 | 28 | 500 | 卡片标题 |
| h3 | 18 | 26 | 600 | 分区标题、分区计数 |
| h4 | 14 | 20 | 600 | 列表分组头 |
| p | 14 | 20 | 400 | 正文、任务标题 |
| small | 14 | 20 | 500 | 按钮文字 |
| muted | 14 | 20 | 400 | 说明 |
| caption | 12 | 16 | 400 | 时间戳、标签 chip、占位符 |
| captionStrong | 12 | 16 | 600 | 侧栏分区说明 |

页稿里的 10.5 / 11.5 / 12.5 / 13.5 是画布半像素值，归档规则：≤ 11.5 记 12，12.5 / 13.5 记 14。引导模式倒计时用 44 号字，只在那一处用。

## 圆角

| 名称 | 值 | 用途 |
|---|---|---|
| radiusControl | 4 | 按钮、输入框、chip、开关以外的控件 |
| radiusContainer | 8 | 卡片、toast、计数药丸 |
| radiusOverlay | 12 | 对话框、下拉、气泡、折叠侧栏选中块 |
| 全圆 | 高度的一半 | 开关轨道、进度条、状态点 |

圆角只有这四档。需要 2 或 6 这类值时先问是不是「全圆」写成了数字。

## 间距

4px 栅格。可用值：

| 名称 | 值 |
|---|---|
| space1 | 4 |
| space2 | 8 |
| space3 | 12 |
| space4 | 16 |
| space6 | 24 |
| space8 | 32 |

规则：

1. 控件内边距、控件间距、分组间距只用上表的值。
2. 分区卡片内边距统一 `fromLTRB(24, 16, 24, 8)`。
3. 筛选 tab 和 chip 的横向内边距用 space2。
4. 图标光学对齐允许 1 / 2 / 3，必须带 `// optical <原因>` 注释，不算间距。

## 布局常量

| 名称 | 值 | 说明 |
|---|---|---|
| titleBarHeight | 40 | 自绘标题栏高 |
| sidebarWidth | 244 | 侧栏展开宽 |
| sidebarCollapsedWidth | 64 | 侧栏折叠宽 |
| sidebarInset | 12 | 侧栏项内缩 |
| sidebarItemHeight / Pitch | 38 / 42 | 一级项高、节距 |
| sidebarSubItemHeight / Pitch | 32 / 34 | 二级项高、节距 |
| windowButtonWidth / Height | 32 / 28 | 窗口三键，命中区拉满 40 |
| pagePaddingHorizontal | 32 | 内容区左右留白 |
| pagePaddingTop | 24 | 标题栏底到页标题 |
| topBarControlHeight | 32 | 顶栏控件统一高 |
| searchFieldWidth | 260 | 页内搜索框 |
| filterRowHeight | 28 | 筛选行 |
| taskRowHeight | 58 | 任务行，54 到 58 之间 |
| detailPanelWidth | 240 | 详情侧栏 |
| detailPanelGap | 32 | 列表与详情侧栏间距 |
| batchPanelWidth | 118 | 多选批量面板 |
| switchTrackWidth / Height / Thumb | 38 / 22 / 18 | 开关 |
| checkboxHitSize | 32 | 复选框命中区 |
| rowLeadingSize | 18 | 行首完成圈、多选方框可视尺寸 |

断点：内容区宽 ≥ 1200 为宽布局（侧栏展开、显示详情侧栏），900 到 1200 折叠侧栏、不显示详情侧栏，< 900 为最窄布局。

窗口：`window_manager` 的 size 和 minimumSize 作用在外框上。DPI 96 时客户区比外框左右各少 8，底部少 8。1440x900 的外框得到 1424x892 的内容区，800x560 的最小外框得到 784x552。

## 组件规格

### 按钮

shadcn `ShadButton`。高度：regular 32、sm 28、lg 36、icon 32。圆角 radiusControl。文字用 `small`（14 / 500）。

| 变体 | 默认 | 悬停 | 按下 | 禁用 | 用途 |
|---|---|---|---|---|---|
| primary | 底 primary，字白 | 底 primary，边框加深 | 底比 primary 深 8% | 字 textFaint，无底 | 每页最多一个，页面主操作 |
| outline | 底透明，边框 border，字 foreground | 边框 borderStrong | 底 surfaceHigh | 字 textFaint，边框 border | 次级操作 |
| ghost | 无底无边，字 mutedForeground | 底 surfaceHigh | 底 surfaceHigh | 字 textFaint | 行内轻操作 |
| destructive | 底 destructive，字白 | 边框加深 | 底深 8% | 字 textFaint | 不可撤销的操作 |
| secondary | 底 secondary，字 foreground | 边框 borderStrong | 底 surfaceHigh | 字 textFaint | 和 outline 二选一，同一页不混用 |

悬停和按下的具体色值在 `theme.dart` 的 `ShadButtonTheme` 里配置，不写在调用处。当前只配了尺寸，状态色走 shadcn 默认（悬停和按下同为 0.9 透明度），见待决项。

### 图标按钮

`ShadIconButton`，32x32，图标 14 到 16。每个图标按钮必须带 `tooltip`，tooltip 文字进语义树。

### 输入框

`ShadInput`，高 32，底 surfaceHigh，边框 input，聚焦时边框 primary。占位符用 caption 色 mutedForeground。错误态边框 destructive，错误文字 12 号 dangerText。

### 分段控件

列表 / 日程、卡片 / 列表这类互斥切换。高 28，圆角 radiusControl，选中项底 background、边框 accentBorder、字 foreground，未选中字 mutedForeground。用 shadcn `ShadTabs` 或 `ShadToggleGroup`，现有 `SegmentedControl` 待替换。

### chip 和状态 tab

高 28，横向内边距 space2，圆角 radiusControl，字 caption。选中态底 accentSoft、字 accentForeground。计数跟在文字后，用 caption 色。

### 标签

侧栏和行尾的标签是纯文字加 `#`，字 caption，色 mutedForeground。标签下拉和选择对话框用 shadcn `ShadSelect`，列表项单行省略，长名不换行。

### 开关

轨道 38x22 全圆，滑块 18，四周内缩 2。开：轨道 primary，滑块 background。关：轨道 input。

### 复选框和完成圈

命中区 32x32。多选方框可视 18。任务行首的完成圈可视 18，描边 borderStrong，悬停描边 primary，完成后底 success（绿色，见色板 success）、勾白。

### 进度条

高 4，全圆。轨道 border，填充 primary。

### 任务行

高 54 到 58。横向内边距 16。行首完成圈，标题 p，说明 caption 色 mutedForeground，行尾元信息 caption 色 mutedForeground，时间用 accentForeground。悬停底 surfaceLow。分隔线 divider。完成态标题与说明 textFaint，不加删除线。

### 多选面板

118 宽卡片（batchPanelWidth），底 background、边框 border、圆角 radiusContainer。操作条目高 30，ghost 变体描边样式（见行动页现实现）。整批撤销条固定在面板底部：「上一次：已完成 N 项 · 撤销」，撤销可用时字 accentForeground，不可用时字 textFaint；只在多选状态内存在，新的批量操作提交后消失。

### 动效

| 名称 | 值 | 用途 |
|---|---|---|
| durationFast | 200ms | 完成条目渐隐离场；侧栏折叠宽度过渡、详情面板滑出的现有实现同为 200ms，改值时一并跟 |

完成后延迟离场的 3 秒保持时长是业务参数，见 [features/actions.md](../features/actions.md) 的 complete-hold，不在本表。

### 侧栏

展开宽 244，项高 38、内缩 12、圆角 radiusControl，节距 42。二级项高 32、节距 34。选中项底 accentSoft、字 accentForeground、计数 accentForeground。悬停底 surfaceHigh（对比度问题见待决项）。分区说明用 captionStrong。

折叠宽 64。页稿 `01-行动-p01` 的值：选中块 44x44、内缩 10、圆角 radiusOverlay、节距 54，计数 22x16 药丸（底 surfaceHigh、边框 border、圆角 radiusContainer；选中态底 primary、字白），图标 20x20 居中，每个图标带 tooltip。这几项在施工文档 WP1 落地前，实现仍是 40x40、圆角 4、节距 44、纯文本计数。

### 标题栏

高 40，底 surfaceLow。左：品牌图标 20、「Mono Task」small。右：最小化 / 最大化 / 关闭，各宽 32，图标 14，悬停底 surfaceHigh。关闭键悬停底 #E81123、图标白。最大化时图标切换为还原图标。

### 对话框、下拉、气泡

圆角 radiusOverlay，底 popover，阴影 `0x14000000` 模糊 8。对话框标题 h4，按钮右对齐。下拉和列表项单行省略，列表底部留 space2。

### 卡片

圆角 radiusContainer，底 card，边框 border。分区卡片内边距 `fromLTRB(24, 16, 24, 8)`。

### toast

圆角 radiusContainer，底 popover，阴影同对话框。

### kbd 提示

高 20，横向内边距 space1，边框 border，圆角 radiusControl，字 caption 色 mutedForeground。内嵌在搜索框右侧或按钮文字后。

## 组件选型

| 需求 | 用 | 不用 |
|---|---|---|
| 按钮、图标按钮 | `ShadButton`、`ShadIconButton` | 手写 `GestureDetector` 加 `Container` |
| 输入 | `ShadInput` | |
| 对话框 | `ShadDialog` | |
| 下拉选择、标签选择 | `ShadSelect` | `ShadPopover` 里塞 `Column` |
| 互斥切换 | `ShadTabs` / `ShadToggleGroup` | `SegmentedControl`、`StatusTab` |
| 提示 | `ShadTooltip` | 无 |
| 进度 | `ShadProgress` | `AppProgressBar` |
| 轻提示 | `ShadToast` | `AppToast` |
| 标签 chip | `ShadBadge` | `SoftChip` |
| 开关 | `ShadSwitch` | |
| 侧栏、标题栏、任务行、收件箱行、详情侧栏、页头、空态、骨架屏 | 手写，按上面的规格 | |

手写的可点击元素必须包 `Semantics(button: true)`，选中项加 `selected`。

## 文字截断

用户内容一律 `maxLines: 1, overflow: TextOverflow.ellipsis`：任务标题、收件箱标题、项目名、标签名、清单视图名。标题类允许两行，说明类允许两到三行。行尾的项目名和标签给宽度上限，项目名 200。

## 可访问性底线

1. 12px 文字对比度不低于 4.5:1。textFaint 在浅色主题下不达标，见待决项。
2. 悬停、选中这类状态指示和底色的对比度不低于 3:1。
3. 图标按钮有名称，手写可点击元素有 button 角色。
4. 所有操作有键盘路径。Esc 退当前层，Ctrl+B 折叠侧栏，Ctrl+F 全局搜索，Ctrl+A 多选全选。

## Windows 平台约定

1. 窗口尺寸按外框设置，内容区等于外框减边框。设计稿的 1440x900 指内容区。
2. 关闭键悬停红 #E81123 来自 Windows 规范，放 `AppTokens.windowCloseHover`。
3. 最大化时窗口按钮显示还原图标，不用方块。

## 变更流程

1. 新数值先加进 tokens.dart，旁边注出处（页名和坐标，或「无页稿，新建」）。
2. 同一个 PR 里更新本文档对应的表。
3. 页面改用 token，不写字面值。
4. `test/design_tokens_test.dart` 扫描 `lib/ui`，除 tokens.dart、theme.dart、prototype 外出现 `Color(0x`、`fontSize: 数字`、`Radius.circular(数字)` 即失败。该测试在施工文档 WP9 落地后生效。
5. 和 drawio 不一致的改动写进 DECISIONS.md。

## 待决项

| 事项 | 现状 | 选项 |
|---|---|---|
| 悬停底色 | surfaceHigh on surfaceLow 对比度 1.04:1 | 换更深一档，等样张 |
| 主按钮按下色 | 悬停和按下同色 | 在 ShadButtonTheme 配按下深 8% |
| textFaint 对比度 | 3.10:1，不达 AA | 改 token 或接受 |
| 手写组件替换 | 9 个类和 shadcn 重复 | 换库组件，golden 全部重出 |
| 详情侧栏宽 | 192（页稿）/ 240（实现） | 本文档取 240，页稿不再改 |
| 间距裸值 | 67 行，70 个值可直接换 token | 随 design-system 落地按簇收 |
| 中英混排字重 | 拉丁比中文细 | 拉丁另用字体，或接受 |
