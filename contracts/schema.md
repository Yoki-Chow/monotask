# 数据契约：统一条目模型

多端共享的数据模型。iOS（GRDB）与 Flutter（drift）各自实现，本文是共同权威。同步协议细节（报文、握手、HLC 推演）另立契约文档承载（sync-protocol.md，待建），本文不复制。

## 核心设计

一种记录类型覆盖所有盒子。全 App 唯一业务实体是 task_item，五个盒子、日程、归档、垃圾箱全部是它的不同投影。本文把一条 task_item 称为条目；「事务」只指数据库事务（用词约定见 [features/glossary.md](../features/glossary.md)）。

## kind：条目归属（六值）

| 值 | 含义 |
|---|---|
| inbox | 收集箱，刚收集未判断 |
| project | 项目，行动的容器（PARA） |
| action | 原子行动；parentID 空 = 独立，非空 = 项目子行动 |
| someday | 未来可能会，想法 |
| waiting | 等待中，交由他人办理、等结果检验 |
| reference | 参考资料，非行动的资料性内容 |

日程不是 kind：日程 = kind = action 且 scheduledAt 非空的视图投影。

## status：生命周期（五值）

| 值 | 含义 |
|---|---|
| inbox | 未判断 |
| active | 活跃（行动 / 项目 / someday / waiting / reference 在工作集的形态） |
| completed | 已完成未归档 |
| archived | 已归档（月度时间线） |
| trashed | 软删除（垃圾箱；trashedAt 是保留期计算依据） |

无独立 isDeleted 列：垃圾箱 = status 为 trashed，报文中的 isDeleted 是发送端派生的只读字段。

## task_item 字段

| 字段 | 类型 | 说明 |
|---|---|---|
| id | TEXT UUID | 主键，创建时生成、永不改变 |
| kind | TEXT | 六值枚举 |
| title | TEXT | 标题，收集时必填 |
| note | TEXT | 补充说明 |
| parentID | TEXT nullable | 挂载关系；物理清除项目时 ON DELETE SET NULL（子行动不级联删除） |
| status | TEXT | 五值枚举 |
| scheduledAt | INTEGER nullable | 日程时间；周期循环行动设为循环时必填 |
| estimatedMinutes | INTEGER nullable | 预估完成时间（项目用） |
| recurrenceDays | INTEGER nullable | 周期循环天数；完成时按此物化后继实例 |
| spawnedFromID | TEXT nullable | 循环物化的后继实例指向来源实例的 id（前驱指针）；其余条目为空 |
| trashedAt | INTEGER nullable | 进垃圾箱时间，保留期计算依据 |
| ekEventIdentifier | TEXT nullable | 系统日历事件回写标识，双端保留 |
| hlc | TEXT | 混合逻辑时钟，冲突合并唯一依据（LWW）与增量游标依据 |
| updatedAt | INTEGER | 展示与排序用；不是合并依据 |

## tag 实体与挂载

| 项 | 说明 |
|---|---|
| tag 记录 | 独立实体；isGroup 布尔区分组与普通标签；deleted 布尔为 tombstone |
| parentID | 子标签指向所属组（两级分组的父子边）；组自身与未分组标签为空，`#组/标签` 记法为派生显示 |
| item_tags | join 表挂载（条目 id × 标签 id） |
| 两级分组 | 组 → 标签；组本质是 isGroup = true 的 tag；不做第三级 |
| 适用范围 | 仅 action / project 可挂；inbox / someday / reference 不挂 |

## 状态迁移

所有迁移单点收敛（一个 Transition 服务），UI 各处发起的同类迁移走同一入口：

| 迁移 | 语义 |
|---|---|
| 判断归类 | inbox → action（可携日程）/ project 子行动（可携日程）/ waiting / someday / reference / 新建项目（卡片本身转 project，标题即项目名）/ trashed（单条落库，确认即写） |
| 归类并完成 | inbox → action + completed 同事务一次过卡（引导「立即执行→完成」专用；可挂 parentID 为项目已完成子行动） |
| 撤销上一张 | 已归类的单条显式反向迁移；completed 直达 inbox（不经过活跃行动） |
| 恢复到收集（toInbox） | 活跃 / 已完成条目回 inbox：清 scheduledAt、脱离 parentID（项目同规则，子行动一并脱离） |
| 补挂项目 | 活跃非项目条目改 parentID 为存活项目 / 清空；kind / status 不动（actions.md attach-project，批量面板「移动到项目」同入口） |
| 完成 | active → completed；周期循环提交时旧实例直达 archived，同事务物化后继实例（spawnedFromID 指向旧实例） |
| 完成撤销 | completed / archived → active（显示已完成开关开时的反向迁移；自动归档下 archived → active 复用恢复迁移，手动归档下 completed → active 走本迁移）；kind / parentID / scheduledAt / 标签不变 |
| 循环延迟提交 | 渐隐开始时同事务完成「旧实例置 archived」与「物化后继实例」，后继实例 spawnedFromID 记录来源实例 id |
| 归档 | completed → archived（自动或手动） |
| 恢复 | archived → 原盒子原挂载（原路恢复，不回收件箱） |
| 删除 | status → trashed + trashedAt；来源：判断归类选「垃圾箱」、编辑详情页删除、循环撤销回滚后继实例（系统路径，不经用户确认）；物理删除仅发生在回收站到期 + purge 门控通过 |

## 物理删除门控

垃圾箱条目到期后，须满足「该记录 hlc ≤ 所有已配对设备的 lastSyncHLC」才可物理删除；否则保留或转 tombstone。删除前写 tombstones 留痕。

## 本地表（SQLite DDL 蓝本）

task_items（唯一业务实体）、tags、item_tags（join）、tombstones、sync_peers（配对设备与游标）、sync_log（合并留痕）、local_meta（KV）。完整 DDL 蓝本（含全部列注释）待实现期随首个里程碑落地，以本文字段表为准。

约定：时间戳 epoch 毫秒 INTEGER；布尔 0/1；主键 UUID 存 TEXT。

## Gotchas

- 报文 schemaVersion 当前为 3；版本不一致时拒绝同步并提示升级。
- 收集 / 合并按 id 查重，iOS 端无 UNIQUE 约束。
- updatedAt 只管展示；改数据必打 hlc（WillSave 层无感打标）。
