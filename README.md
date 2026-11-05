# monotask-pstack

GTD 个人事务管理 App（多端：iOS SwiftUI + Flutter Windows/Android）。本仓库从需求出发全新实现，需求按 Feature Map 形态书写，作为验证技能的上游与 agent 的验收依据。

## 这是什么

一个做到一半后完全推倒重来的仓库：只保留想清楚的产品需求（features/）与数据契约（contracts/），实现代码从零开始。开发方式采用 pstack 式工作流——验证技能 + playbook + 原则，每个功能以可观察的完成判据收口。

## 结构

```text
mono-task-pstack/
├── features/          # Feature Map：每文件一个模块，需求 = 用户可观察的行为 + 完成判据
│   ├── README.md      # 地图索引：全模块导航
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
├── DECISIONS.md       # 决策日志（追加式，只记本仓库的新决策）
└── README.md
```

## 写法约定

- **Feature Map 形态**：每个模块四要素——子功能（Sub-features）、用户路径（怎么到达）、行为语义（做什么）、完成判据（observable end state，验证技能逐条对照取证）。
- **现状快照**：需求只写「现在是什么」，不带演变史；历史由 git 承担。
- **平台中立**：只写交互语义。各端怎么按，实现侧的交互规格文档承载，不在 features/。
- **需求即验收**：每条完成判据必须是可截图、可断言、可复跑的。agent 声称完成时，验证技能对照本文件取证，INCONCLUSIVE 不是 PASS。
