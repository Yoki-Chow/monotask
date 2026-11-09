---
description: pstack per-role model choices (overrides skill defaults)
alwaysApply: true
---

# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# 本文件即本地技能文本中提到的 "pstack-models.mdc rule"（.mdc 为 Cursor 命名，此处是 TraeCode 等价物）。
# `inherit-parent` / `auto` = 该角色跑在父会话模型上（spawn 时不传 model 参数）。
# 本 harness 的 Agent 工具没有 model 参数，子代理一律继承父会话模型，
# 因此全角色固定 inherit-parent——这是本环境唯一真实有效的配置，不是省事的默认。
# panel 行保留两个条目以维持双份 fan-out（如 architect 双 runner：设计必须出两个候选再综合）。
# 若在 Cursor / Claude Code 打开本仓库：删除本文件并重跑 /setup-pstack 获取有效的模型与预算。
# budget: n/a —— 本环境无独立推理档位可控；budget 标签仅在多模型 harness 下有意义。
feature, refactoring: inherit-parent
bug-fix: inherit-parent
perf-issue: inherit-parent
hillclimb: inherit-parent
judgment and prose: inherit-parent
hardest tasks: inherit-parent
how explorer: inherit-parent
how explainer: inherit-parent
why investigators: inherit-parent
why synthesizer: inherit-parent
reflect tooling: inherit-parent
reflect judgment, divergent, synthesizer: inherit-parent
arena runners: inherit-parent, inherit-parent
arena cross-judge pool: inherit-parent, inherit-parent
swarm workers: inherit-parent
architect runners: inherit-parent, inherit-parent
interrogate reviewers: inherit-parent, inherit-parent
