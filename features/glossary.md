# 术语约定

本文固定 features/ 与 contracts/ 的用词。原则：一个概念一个词；撞车的词让位给已有出处的词；产品词保留，首次出现时标注对应的专业词。各模块文档不重述本文，直接使用。

## 全局约定

1. **条目**：一条 task_item。文档里不再用「事务」指一条记录，「事务」只指数据库事务（「同事务一次过卡」「同事务物化后继实例」）。「事项」「事件实例」也不用：「事件」已指系统日历事件，「实例」已指循环序列的实例。
2. **四个反向词各管一件事**：
   - 撤销：操作级反向，有窗口或限模式内（判断归类、完成、批量完成）。
   - 恢复：archived 或 trashed 条目回 active，不限时，后面必须跟来源或目标（原路恢复、从回收站恢复）。
   - 恢复到收集：活跃或已完成条目回 inbox（toInbox），清日程、脱离挂载。旧词「回炉」作废。
   - 系统回滚：循环序列撤销时软删后继实例，不经用户确认。
3. **已完成 / 已结清**：文档里「已完成」只指 status = completed。开关名「显示已完成」与列表底部的「已完成」组是 UI 用语，覆盖的集合叫已结清 = completed ∪ archived。
4. **今天 / 明天**：设备本地日历日，不是滚动 24 小时。
5. **批量操作**：多选里的一次提交叫批量操作，「事务」不给界面层用。多选状态对应 Android 的关联操作模式（contextual action mode）。
6. **判断 / 归类**：判断是步骤（GTD 的 clarify），归类是判断里的一次迁移（代码 classify）。「分类」「澄清」不作为同义词出现。
7. **撤销窗口 / 提交点 / 补偿**：撤销窗口 = 完成后只改界面、数据库未写的 3 秒；提交点 = 写库那一刻（渐隐开始、离开页面、关闭应用先到者）；补偿 = 提交点之后用反向迁移抵消完成。提交点之前的撤销是丢弃，不是补偿。
8. **循环词汇**：一条循环行动是一个序列，每次到期是一个实例，完成时物化出的下一个是后继实例，spawnedFromID 是前驱指针。「物化」指后继实例是写进表的一行，不是从规则算出来的；旧词「派生」「链路」作废（「派生只读字段」里的派生是另一义，保留）。循环规则是 every! 型：按完成日期重复，scheduledAt = 完成时刻 + N 天。
9. **删除词汇**：软删除 = status 置 trashed 进回收站；保留期 = 清除周期；墓碑（tombstone）= 随同步传播的删除标记；zombie = 已删数据复活，本项目里指从回收站恢复被软删的后继实例后同一序列出现两条活跃实例。
10. **产品词保留、专业词标注**：行动 = next action；判断 = clarify；标签 = context；清单视图 = smart list；多选状态 = contextual action mode；盒子与日程 = 视图投影（projection）。

## 术语表

| 产品词 | 专业词 | 一句话 | 用在 |
|---|---|---|---|
| 行动 | next action | GTD 里可立即执行的物理动作，项目由多个行动组成 | [actions.md](actions.md)、[judge.md](judge.md) |
| 判断 / 归类 | clarify / classify | 判断是 GTD 第二步「这是否可行动、下一步是什么」，归类是判断里的一次迁移 | [judge.md](judge.md) |
| 标签 | context | GTD 情境，用来筛选子清单 | [tags.md](tags.md) |
| 清单视图、内置「等待中」 | smart list | 按条件自动收条目的列表，条目本身不搬家；「等待中」是系统内置的一张 | [filters.md](filters.md) |
| 多选状态 | contextual action mode | 选中条目后进入的临时模式，带批量操作，退出即结束；整批撤销入口挂在这个模式内 | [actions.md](actions.md) |
| 已结清 | settled | 对活跃列表已结束的条目：completed ∪ archived；开关「显示已完成」覆盖的集合 | [filters.md](filters.md)、`watchActionsSettledToday` |
| 撤销窗口 | undo window | 完成后只改界面、数据库未写的 3 秒，窗口内可丢弃 | [actions.md](actions.md) |
| 乐观完成态 | optimistic UI | 先显示预计的完成态，写库结果回来再对齐；开关开时跳过这层直接写库 | [actions.md](actions.md) |
| 提交点 | commit point | 写库那一刻；之前可撤销，之后只能补偿 | [actions.md](actions.md)、[contracts/schema.md](../contracts/schema.md) |
| 补偿 | compensating action | 对已提交的完成做反向迁移抵消 | [actions.md](actions.md) |
| 序列 / 实例 / 后继 / 前驱指针 | series / occurrence / successor | 循环行动的层级：序列、每次到期的实例、完成时物化的下一个、spawnedFromID | [actions.md](actions.md)、[archive.md](archive.md) |
| 物化 | materialize | 后继实例写进表成为一行，不从规则重算 | [actions.md](actions.md) |
| 软删除 / 保留期 / 墓碑 / zombie | soft delete / retention / tombstone / zombie | 删除打标记进回收站、保留期内可恢复、墓碑随同步传播、恢复后继实例会造出重复序列 | [boxes.md](boxes.md)、[data-sync.md](data-sync.md)、[actions.md](actions.md) |
| 盒子 / 日程 / 迁移 | projection / state transition | 同一实体在 kind × status 下的投影；kind / status / 挂载的单点状态变更 | [README.md](README.md) 共享概念 |

## 参考资料

每条给出链接与它在本约定里确认的用法。

- [Getting Things Done: What is GTD?](https://gettingthingsdone.com/what-is-gtd/)：五步 Capture / Clarify / Organize / Reflect / Engage；Clarify 一节写明「Is it actionable? If so, decide the next action and project (if more than one action is required)」。确认「下一步行动」「澄清」。
- [CMU 15-440 Lecture 13: Transactions](https://www.cs.cmu.edu/~440/applications/ln/lecture13.html)：「Point 7 is the commit point... only corrective action can be taken. The problems can't be fixed by undoing the transaction」。确认「提交点」与提交前后两种反向。
- [Azure Architecture Center: Compensating Transaction pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction)：「undo work when one or more steps fail in an eventually consistent operation」。确认「补偿」。
- [Apollo Client: Optimistic mutation results](https://www.apollographql.com/docs/react/performance/optimistic-ui)：「Update your UI before your server responds」；出错时「discards the optimistic version... rolls back」；另有「Bailing out of an optimistic update」一节。确认「乐观完成态」与跳过它的说法。
- [Apple HIG: Undo and redo](https://developer.apple.com/design/human-interface-guidelines/undo-and-redo)：「Briefly and precisely describe the operation to be undone」「undo a batch of discrete but related actions」。确认撤销的可访问名称与批量撤销。
- [Microsoft Graph: List instances](https://learn.microsoft.com/en-us/graph/api/event-list-instances?view=graph-rest-1.0)：「Get the instances (occurrences) of an event... seriesMaster... occurrences and exceptions」。确认「序列 / 实例」。
- [RFC 5545 §3.8.5.3 Recurrence Rule](https://icalendar.org/iCalendar-RFC-5545/3-8-5-3-recurrence-rule.html)：「The recurrence set is the complete set of recurrence instances for a calendar component」。确认「实例」。
- [Todoist: 介绍循环日期](https://www.todoist.com/zh-CN/help/articles/introduction-to-recurring-dates-YUYVJJAV)：「每！」按完成日期重复，「每」按计划日期重复。确认 every! 型循环规则。
- [PostgreSQL: CREATE MATERIALIZED VIEW](https://www.postgresql.org/docs/current/sql-creatematerializedview.html)：「The query is executed and used to populate the view... may be refreshed later」。确认「物化」。
- [Azure Blob soft delete](https://learn.microsoft.com/en-us/azure/storage/blobs/soft-delete-blob-overview)：「keeping the deleted data in the system for a specified period of time. During the retention period, you can restore... After the retention period expires, the object is permanently deleted」。确认「软删除」「保留期」。
- [Apache Cassandra: Tombstones](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/compaction/tombstones.html)：「Cassandra treats a deletion as an insertion, and inserts a time-stamped deletion marker called a tombstone」；[Glossary: Zombie](https://cassandra.apache.org/_/glossary.html#zombie) 把已删数据复活叫 zombie。确认「墓碑」「zombie」。
- [Apple Support: Create custom Smart Lists in Reminders](https://support.apple.com/guide/reminders/create-custom-smart-lists-remnfec66479/mac)：「Smart Lists gather reminders from all your lists based on criteria you choose... When you select your custom Smart List in the sidebar, reminders that match its criteria are shown. The reminders themselves remain in their original lists」。确认「智能清单」与内置视图的形态。
- [Android Developers: 添加菜单](https://developer.android.com/develop/ui/views/components/menus?hl=zh-cn)：「批处理关联操作，允许用户选择多个菜单项并针对所有菜单项执行操作」，API 名 ActionMode。确认「关联操作模式」。该页抓取被拦，引文来自搜索引擎索引的页面内容。
- [Things Support: Today, Upcoming, Anytime, Someday, Logbook](https://culturedcode.com/things/support/articles/4001304/)：「A temporary section will appear at its bottom, labeled 'x to-dos were moved out of the Inbox'. It'll disappear once you jump into another list」。确认「随模式消失的批量提示」这一形态。
