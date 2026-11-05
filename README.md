# monotask-pstack

monotask 的 pstack 模式实验仓库。需求按 Feature Map 形态重写，作为验证技能的上游与 agent 的验收依据。

## 这是什么

对照实验的镜像侧：从 [mono-task](../mono-task) 的需求文档出发，不复制任何代码，以 pstack 的方式（验证技能 + playbook + 原则）重新实现。本仓库当前只承载重写后的需求（features/）与共享契约（contracts/），实现代码后续按实验计划加入。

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
│   └── schema.md      # 数据模型与状态机（重写自原仓库 schema v1.0 + 同步方案 v0.3）
├── DECISIONS.md       # 决策日志（追加式；引用原仓库 决#N 时不复制内容，只记差异）
└── README.md
```

## 写法约定

- **Feature Map 形态**：每个模块四要素——子功能（Sub-features）、用户路径（怎么到达）、行为语义（做什么）、完成判据（observable end state，验证技能逐条对照取证）。
- **现状快照**：需求按 2026-11-05 的原仓库现状书写，不带演变史。需要溯源某条需求的来龙去脉时查 `../mono-task/docs/requirements/change-log.md`（原仓库决策日志）。
- **平台中立**：只写交互语义。各端怎么按，实现侧的交互规格文档承载，不在 features/。
- **需求即验收**：每条完成判据必须是可截图、可断言、可复跑的。agent 声称完成时，验证技能对照本文件取证，INCONCLUSIVE 不是 PASS。

## 实验计划

对照实验的设计、判据与进度见 `docs/experiment.md`（待建）。
