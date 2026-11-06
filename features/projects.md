# 项目

行动的容器（PARA）：预估完成时间 + 原子化行动项。底栏独立 Tab。

## Sub-features

- 项目列表（project-list）：全部 kind = project 且 status 非 archived / trashed 的项目。
- 项目详情（project-detail）：子行动管理，原子行动挂载（parentID 指向项目）。
- 项目标签（project-tags）：项目可打标签、按标签筛选（GTD 情境）。
- 项目降级回收件箱（demote-to-inbox）：toInbox 回炉——kind / status 回 inbox、脱离原挂载。
- 项目内新增子行动（add-child-action）：项目页发起创建行动并挂载到本项目。
- 恢复到收集（restore-to-inbox）：项目作为活跃条目同样支持 toInbox 回炉。

## 用户怎么到达

底栏第二个 Tab。项目详情从项目列表进入；降级回收件箱经项目详情页或列表项操作；新增子行动在项目页内发起。

## 行为语义

**项目定义**：项目 = 行动的容器。字段含预估完成时间。子行动是原子行动挂载（parentID 指向项目）。同一行动可独立存在，也可挂载到项目下。

**新增子行动**：项目页发起创建行动并挂载到本项目（与行动编辑页的补挂互为入口）。

**标签**：项目可打标签、按标签筛选（GTD 情境，见 [tags.md](tags.md)）。

**降级回收件箱**（toInbox 回炉）：项目退回未判断态——kind/status 回 inbox、脱离原挂载。入口 = 项目详情页或项目列表项操作。

**恢复到收集**：项目作为活跃条目同样支持 toInbox（与盒子内条目一致的回炉路径）。

## 完成判据

1. 项目列表展示全部 kind = project 且 status 非 archived/trashed 的项目。
2. 项目详情内新增一条子行动，行动列表与项目详情内均可见，parentID 指向该项目。
3. 从行动编辑页把该行动改挂另一项目，原项目详情不再列出。
4. 项目降级回收件箱后：项目出现在收件箱，kind/status = inbox，原子行动的挂载脱离（parentID 置空）。
5. 项目打标签 `#工作` 后，按该标签筛选项目列表能命中。

## Gotchas

- 项目的数据定义属于统一事务模型（见 [contracts/schema.md](../contracts/schema.md)），沉淀页不列出项目。
- 项目可定义为一个标签并挂入标签组（见 [tags.md](tags.md)），用于按组归集。
