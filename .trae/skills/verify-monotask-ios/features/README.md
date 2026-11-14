# monotask iOS verification map

本目录是「怎么驱动 monotask 苹果端」的操作地图，验收语义（做什么、判据是什么）在仓库根 [features/](../../../../features/README.md)。苹果端与 Flutter 端共用同一份判据；验证一个功能前：先读对应上游 feature 文件的「完成判据」，再按本目录文件的配方驱动。上游改判据时，本目录同步改（`/maintain-verification-skill`）。

## Baseline preconditions

- 在 `app/apple` 下工作；全部命令带 `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`。
- 环境硬约束六条先过一遍（见 [../SKILL.md](../SKILL.md)「环境硬约束」：代理、指纹文件预写、xcodebuild 三件套、后台跑、单批次）。
- 工程生成物不入库：动过 `project.yml` 后必须 `~/.local/bin/xcodegen generate` 重建再测。
- 行为级测试从全新内存库出发（`TestHelpers.makeDatabase()`）；初始内容用正式写入路径造（`db.capture` / `db.createItem` + `TransitionService`），不直接 INSERT。
- 证据落在 `.audit/evidence/<feature-id>/<时间戳>-<短标签>/`；INCONCLUSIVE 不是 PASS。

## Driving conventions

- **行为级主面**：领域/DB 变更一律写 MonotaskCore 测试（`core/Tests/MonotaskCoreTests/`），宿主 macOS 直跑，不依赖模拟器。测试名引用「判据N」。
- **UI 壳层辅面**：XCUITest 句柄用中文标签（文案即契约，改文案必须同步本地图）：`app.tabBars.buttons["收集"]`、`app.staticTexts["收集箱是空的"]`、`app.navigationBars["设置"]`、deviceId 用谓词 `label BEGINSWITH 'deviceId: '`。
- UI 测试与 Flutter 端不同：XCUITest 自动等帧，无需 pump/settle 约定；断言「出现」用 `waitForExistence(timeout: 5)`。
- DB 侧断言只用一次性查询（`db.item(id)` / `db.searchItems`）；观察流用 `TestHelpers.firstValue(of:)` 取首值。
- 每条驱动步骤断言两层：可见终态 + 副作用（DB 行的 kind/status/parentID）。

## Proof and skip reporting

- 每条判据留「做了什么动作 + 最终可观察状态」：transcript（`/tmp/mono-*.log` 拷入证据目录）+ 判据→测试名映射。
- 跳过的路径逐条点名：什么路径、被什么阻塞（未实现 / OS 能力）、覆盖了哪条最近真实路径。苹果端已知未实现面：收集录入 UI、判断卡片流、日程视图、回顾内容形态、同步（iCloud / 局域网）、快速入口与分享接收。
- 不用 mock 冒充用户路径；不把单一入口的通过报成整个 feature 的通过。

## Feature entry contract

每个 feature 文件：H1 标题 + 一段用户可见行为描述，然后固定四个 H2：`Sub-features`、`How to get to it (user POV)`、`Driving it with ...`（以 `Preconditions:` 开头，动作=命令=可观察结果成对列出）、`Gotchas`。

## Features

- [shell.md](shell.md) 底栏五 Tab 壳层：Tab 集合与顺序、默认落点收集、各页占位空态、收件箱计数徽标。
- [settings.md](settings.md) 设置页 deviceId 展示（设备身份可见）。
- [core-domain.md](core-domain.md) MonotaskCore 行为测试地图：收集写入、判断五选归类、盒子投影、完成/归档/回炉、迁移、HLC。

尚未建图（上游已有判据、苹果端未实现 UI）：日程视图、全局搜索、标签筛选、回顾、数据与同步。地图随实现补齐。全量回归顺序按上游 [features/README.md](../../../../features/README.md)「模块导航」，收尾跑上游 journeys。
