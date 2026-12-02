# monotask-pstack

monotask 是本地优先的 GTD 个人事务客户端（多端：苹果生态用 Swift + SwiftUI，Windows / Android 端用 Flutter）。本仓库按规格驱动开发（Spec-Driven Development）从零实现：features/ 是行为级规格，完成判据即验收判据（acceptance criteria），验证技能对照规格逐条取证后才算完成。

## 技术栈

- 苹果生态：Swift + SwiftUI
- Windows / Android：Flutter
- 存储层：各端本地 SQLite（各端访问层与同步语义见 [features/data-sync.md](features/data-sync.md) 与 [contracts/schema.md](contracts/schema.md)）

## 结构

```text
mono-task-pstack/
├── features/          # Feature Map：每文件一个模块，规格 = 用户可观察的行为 + 完成判据
│   ├── README.md      # 地图索引：基线前置、取证约定、全量回归顺序、模块导航
│   ├── journeys.md    # 跨模块旅程：多模块变更加跑，全量回归收尾
│   ├── collect.md     # 收集
│   ├── judge.md       # 判断
│   ├── actions.md     # 行动
│   ├── projects.md    # 项目
│   ├── boxes.md       # 沉淀（含回顾入口、回收站）
│   ├── archive.md     # 归档
│   ├── review.md      # 回顾
│   ├── search.md      # 全局搜索
│   ├── tags.md        # 标签系统
│   ├── settings.md    # 设置
│   └── data-sync.md   # 数据与同步
├── contracts/         # 多端共享契约（多消费方，readme 驱动）
│   └── schema.md      # 数据模型与状态机
├── app/               # 各端客户端实现
│   └── flutter/       # Windows / Android 端（Flutter，project monotask）
├── DECISIONS.md       # 决策日志（追加式，只记本仓库的新决策）
└── README.md
```

## 写法约定

- **Feature Map 形态（行为级规格）**：每个模块五段，即子功能（Sub-features，`中文名（english-id）：一行行为描述`）、用户路径（怎么到达）、行为语义（做什么）、完成判据（observable end state，验证技能逐条对照取证）、Gotchas。入口契约见 [features/README.md](features/README.md)。
- **跨模块旅程**：串联多模块的路径与全局不变量在 [features/journeys.md](features/journeys.md)，模块文件不重复。
- **现状快照**：需求只写「现在是什么」，不带演变史；历史由 git 承担。
- **仅功能语义**：只写功能行为（状态、数据、规则）。控件、动效、布局、平台入口形态等 UI 描述由各端交互文档承载，不在 features/。
- **需求即验收**：每条完成判据必须可截图、可断言、可复跑。agent 声称完成时，验证技能对照本文件取证，INCONCLUSIVE 不是 PASS。
