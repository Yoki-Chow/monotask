# Feature Map 索引

monotask 全部功能模块的地图。每文件回答四个问题：这个模块有哪些子功能、用户怎么到达、每个子功能的行为语义是什么、什么可观察的终态证明它工作。

验证技能（verify skill）以此为验收清单：agent 声称完成一个功能时，对照对应文件的完成判据逐条取证。

## 模块导航

按 GTD 闭环排列：收集 → 判断 → 执行（行动 / 项目）→ 沉淀 → 归档 + 回顾；搜索、标签、设置为横向支撑。

| 模块 | 文件 | 一句话职责 |
|---|---|---|
| 收集 | [collect.md](collect.md) | 把一切杂念最快地记下来 |
| 判断 | [judge.md](judge.md) | 收件箱逐张过卡，五选归类 |
| 行动 | [actions.md](actions.md) | 原子行动列表 + 日程视图 + 周期循环 |
| 项目 | [projects.md](projects.md) | 行动的容器（PARA） |
| 沉淀 | [boxes.md](boxes.md) | 不活跃事务容器 + 回顾入口 + 全局唯一回收站 |
| 归档 | [archive.md](archive.md) | 已完成事项的储存与检索 |
| 回顾 | [review.md](review.md) | 定期翻阅各盒子内容 |
| 全局搜索 | [search.md](search.md) | 跨盒子统一查找 |
| 标签 | [tags.md](tags.md) | GTD 情境标签，筛选子清单 |
| 设置 | [settings.md](settings.md) | 外观、收集偏好、清理周期、导出、归档方式、标签管理 |
| 数据与同步 | [data-sync.md](data-sync.md) | 本地优先存储 + iCloud + 局域网契约 |

## 共享概念

以下概念被多个模块引用，定义在 [contracts/schema.md](../contracts/schema.md)，模块文档直接使用不再重述：

- **kind 六值**：inbox / project / action / someday / waiting / reference——事务的归属类别
- **status 五值**：inbox / active / completed / archived / trashed——事务的生命周期状态
- **盒子**：同一实体在不同 kind × status 组合下的视图投影，不是独立容器
- **日程**：kind = action 且 scheduledAt 非空的投影视图，不是独立实体
- **等待**：kind = waiting，交由他人办理、等结果检验的事务
- **迁移**：kind/status/挂载关系的单点状态变更（收集 → 判断 → 盒子 → 完成 → 归档的每次流转）

## Gotchas

- 底栏五 Tab：行动 / 项目 / 收集 / 沉淀 / 设置（判断并入收集，回顾并入沉淀）。
- 删除路径全局只有两条：判断卡片归类选「垃圾箱」、编辑详情页删除按钮。所有列表没有左滑删除。
- 回收站入口全局唯一：沉淀页。
- UI 显示「收集」，内部概念是 inbox。
