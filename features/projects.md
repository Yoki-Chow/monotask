# 项目

行动的容器（PARA）：预估完成时间 + 原子化行动项。底栏独立 Tab。

## Sub-features

- 项目列表（project-list）：全部 kind = project 且 status 非 archived / trashed 的项目。
- 项目详情（project-detail）：子行动管理，原子行动挂载（parentID 指向项目）。
- 项目标签（project-tags）：项目可打标签、按标签筛选（语义见 [tags.md](tags.md)，筛选行为见 [filters.md](filters.md)）。
- 显示已完成（show-completed）：与行动页共用的开关，开关关时隐藏已完成子行动（见 [filters.md](filters.md)）。
- 项目恢复到收集（demote-to-inbox）：项目走恢复到收集（toInbox），kind / status 回 inbox、脱离原挂载，子行动一并脱离。
- 项目内新增子行动（add-child-action）：项目页发起创建行动并挂载到本项目。
- 恢复到收集（restore-to-inbox）：项目作为活跃条目与盒子内条目走同一规则（见 [boxes.md](boxes.md)）。

## 用户怎么到达

底栏第二个 Tab。项目详情从项目列表进入；恢复到收集经项目详情页或列表项操作；新增子行动在项目页内发起。

## 行为语义

**项目定义**：项目 = 行动的容器。字段含预估完成时间。子行动是原子行动挂载（parentID 指向项目）。同一行动可独立存在，也可挂载到项目下。

**新增子行动**：项目页发起创建行动并挂载到本项目（与行动编辑页的补挂互为入口）。

**标签**：项目可打标签、按标签筛选（GTD 情境，语义见 [tags.md](tags.md)，筛选行为见 [filters.md](filters.md)）。

**显示已完成**：行动页与项目页共用一个开关（定义与默认值见 [filters.md](filters.md)）。开关关（默认）：子行动列表只显示未完成条目。开关开：已完成子行动显示在子行动列表。开关不影响子行动计数（done 只数 completed，total 含 archived）。

**子行动完成**：与行动页同规则（见 [actions.md](actions.md) 的 complete-hold）：开关关时撤销窗口 3 秒、渐隐开始时到提交点；开关开时立即写库、完成态常驻，撤销不限时。

**恢复到收集**（toInbox）：项目退回未判断态，kind/status 回 inbox、脱离原挂载，子行动一并脱离。入口 = 项目详情页或项目列表项操作。

**通用性**：项目作为活跃条目与盒子内条目走同一规则。

## 完成判据

1. 项目列表展示全部 kind = project 且 status 非 archived/trashed 的项目。
2. 项目详情内新增一条子行动，行动列表与项目详情内均可见，parentID 指向该项目。
3. 从行动编辑页把该行动改挂另一项目，原项目详情不再列出。
4. 项目恢复到收集后：项目出现在收件箱，kind/status = inbox，原子行动的挂载脱离（parentID 置空）。
5. 项目打标签 `#工作` 后，按该标签筛选项目列表能命中。
6. 显示已完成开关关时，项目详情只列出未完成子行动；打开开关后已完成子行动出现在子行动列表。
7. 开关关时完成一条子行动：子行动进入完成态，撤销窗口 3 秒内点完成圈撤销回未完成；不撤销则渐隐结束后离场（自动归档下进归档）。

## Gotchas

- 项目的数据定义属于统一条目模型（见 [contracts/schema.md](../contracts/schema.md)），沉淀页不列出项目。
- 项目可定义为一个标签并挂入标签组（见 [tags.md](tags.md)），用于按组归集。
