# 数据与同步

本地优先：数据全部本地、离线完全可用；同步是「一次数据对齐」，不是依赖。无服务器、无账号。

## Sub-features

- 本地化存储（local-store）：各端本地 SQLite（iOS = GRDB，Flutter = drift），统一事务模型。
- iCloud 同步（icloud-sync）：苹果生态内，文件层同步 + per-device journal，用户开关启停。
- 跨生态局域网点对点同步（lan-sync）：iOS ↔ Windows / Android，HLC + 行级 LWW 无冲突同步。
- Markdown / YAML 导出格式（markdown-export）：frontmatter 存状态、截止日、关联项目、全路径标签。
- git 托管友好（git-friendly）：导出可放入 git 仓库版本化托管。

## 用户怎么到达

对用户不可见的基础设施；可感知面 = 同步状态标记与手动触发。

## 行为语义

**存储**：各端本地 SQLite（iOS = GRDB，Flutter = drift）。统一事务模型见 [contracts/schema.md](../contracts/schema.md)。

**三条通道**：

| 通道 | 范围 | 机制 |
|---|---|---|
| iCloud | 苹果生态内设备 | 文件层同步；per-device journal（追加式 oplog）与局域网契约并存，用户开关启停 |
| 局域网点对点 | iOS ↔ Windows / Android | HLC + 行级 LWW 无冲突同步；协议细节见契约文档 sync-protocol.md（待建） |
| （无第三通道） | Windows / Android 数据仅经局域网通道获得 | 首次配对全量拉取 |

**同步原则**：离线优先；幂等（重复同步不产生重复数据）；记录级合并（单位是一条事务 JSON，不是数据库文件）；留痕可回溯（本端被覆盖前存快照、全程写同步日志，绝不静默丢数据）。

**冲突解决**：每实体一个 hlc 字段为唯一排序键，字典序比较，整条覆盖（LWW），不做字段级合并。增量交换按配对设备维护游标（lastSyncHLC）。

**purge 门控**：垃圾箱到期物理删除前，必须确认该记录的变更已被所有配对设备接收（hlc ≤ 各设备 lastSyncHLC）才可真删；未确认的保留或转 tombstone。

**触发**：iOS 冷启动 / 回前台自动发起（局域网内且配对设备在线时）+ 手动保留；Windows 作为常驻服务端监听。自动同步静默执行，失败仅以状态标记提示，不打扰。

**数据格式**：Markdown 导出（YAML frontmatter 存状态、截止日、关联项目、全路径标签）为一期数据模型设计约束——存储结构先定，实现可后置；支持放入 git 仓库版本化托管。

## 完成判据

1. 断网状态完成收集 / 判断 / 完成 / 归档全流程，无任何功能不可用。
2. 两台设备同一局域网配对后，一端新增条目自动出现在另一端（增量游标生效）。
3. 两端同时改同一条目的标题，同步后只剩 hlc 大的那次修改，另一端被覆盖前的值在快照中可查。
4. 删除一条已同步条目后，另一端同步后该条进入垃圾箱而非凭空消失；未达 purge 门控前不物理删除。
5. 导出的 Markdown 放入 git 仓库，diff 显示变更可读（frontmatter 字段级变化）。
6. 同一设备重复触发同步两次，数据无重复、无变化（幂等）。

## Gotchas

- iOS 端本地不建 UNIQUE 约束，UUID 唯一性由代码层保证；Windows 端 SQLite 可建。
- isDeleted 是派生只读字段（由 status = trashed 生成），status 是唯一事实源。
- 契约细节（报文结构、四步握手、HLC 推演）由 sync-protocol.md 承载（待建），本文不复制。
