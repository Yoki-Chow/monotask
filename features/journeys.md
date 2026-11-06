# 跨模块旅程

串联多个模块的用户路径与全局不变量。涉及多模块的变更必须加跑本文；全量回归收尾跑（见 [README.md](README.md)）。单模块回归对照各 feature 文件即可。

## 旅程

- **GTD 主环**（[收集](collect.md) → [判断](judge.md) → [行动](actions.md) / [项目](projects.md) / [沉淀](boxes.md) → [归档](archive.md)）：收集一条杂念 → 判断逐张过卡五选归类 → 各目标盒子各多一条 → 完成后按归档方式设置进归档或停留已完成 → 归档内可检索、可原路恢复。全程 kind / status 迁移符合 [contracts/schema.md](../contracts/schema.md)。

- **循环行动的一生**（[行动](actions.md) → [归档](archive.md)，[设置](settings.md) 的例外）：编辑详情页设循环天数（scheduledAt 必填，循环锚定日程）→ 到期完成 → 旧实例完成即归档（唯一不受归档方式设置影响的例外，直达 archived）→ 新实例派生（新 UUID，复制 title / note / tagIds / parentID / estimatedMinutes / recurrenceDays，scheduledAt = 完成时刻 + N 天）→ 到期未完成静默顺延，完成时才派生。

- **删除到清除**（[判断](judge.md) / 编辑详情页 → [沉淀](boxes.md) → [数据与同步](data-sync.md)）：两条全局唯一删除路径（判断归类选「垃圾箱」、编辑详情页删除操作）进回收站 → 到达用户自选的自动清除周期（7 / 30 / 90 天 / 永不）→ purge 门控确认该记录变更已被所有配对设备接收（hlc ≤ 各设备 lastSyncHLC）才物理清除；未确认的保留或转 tombstone。

- **标签的传播**（[标签](tags.md) → [行动](actions.md) / [项目](projects.md) / [判断](judge.md) → [数据与同步](data-sync.md)）：判断卡片或编辑页打标签（可多选叠加）→ 按标签 / 按组筛选（组 = 挂组条目 ∪ 挂子标签条目）→ 重命名随全部挂载条目生效 → 删除为 tombstone、随同步在配对设备同样消失 → 导出为全路径记法 frontmatter。

- **回炉与恢复**（[沉淀](boxes.md) / [项目](projects.md) → [收集](collect.md)；[归档](archive.md) → 原处）：活跃条目 / 项目 toInbox 回炉——kind / status 回 inbox、清日程时间、脱离项目挂载；归档条目原路恢复——回原盒子 / 原项目挂载、状态回活跃、清归档时间。两种迁移语义不同，入口互不重叠。

- **离线全程**（[数据与同步](data-sync.md) 之上所有模块）：断网完成收集 / 判断 / 完成 / 归档全流程，无功能不可用 → 恢复网络后同步（自动触发或手动）→ 两端数据一致且幂等（重复同步不产生重复数据）。

## 全局不变量

- 删除路径全局只有两条；回收站入口全局唯一（沉淀页）。
- 盒子、日程都是视图投影，不是独立容器 / 实体。
- 搜索范围含归档、不含垃圾箱。
- 循环旧实例完成即归档是归档方式设置的唯一例外。
