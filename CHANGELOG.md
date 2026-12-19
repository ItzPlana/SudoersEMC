# Changelog

本文件记录 SudoersEMC 的发布变更。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循语义化版本。

## 0.2.1

### 修正

- 移除了 `TierPricing` 默认规则表里硬编码的生物蛋排除项（`PATH_CONTAINS "spawn_egg"`，对所有命名空间生效）。这条规则完全独立于 0.2.0 关闭的 `[safety]` 创造专属物品保护，配置文件里没有任何开关能控制它，即使在 0.2.0 把 `protectCreativeOnlyItems`/`autoDetectCreativeOnlyItems` 默认改为 `false` 后，所有生物蛋仍会被这条写死的规则无条件拦截，扫描永远不会为其生成 EMC 值。现在生物蛋会正常进入标签/稀有度/兜底定价链；如果管理员仍想拦截特定生物蛋，可通过 `[safety] creativeItemExclusions` 或 `creativeItemSpecialValues` 显式配置。
- 相应更新了 `TierPricingTest`、`FallbackPricingTest`、`ScanPipelineTest`、`Phase25ExternalBaselinePipelineTest` 中依赖该硬编码排除规则的测试用例，改用 `debug_stick` 作为示例排除物品，并新增断言验证生物蛋默认不再被引擎排除。

## 0.2.0

### 变更

- `[safety]` 创造专属物品保护默认改为关闭，不再自带内置规则：`protectCreativeOnlyItems`、`autoDetectCreativeOnlyItems` 默认值从 `true` 改为 `false`，`creativeOnlyItemPatterns` 的默认值从内置的原版命令/结构类正则改为空列表。实测发现很多重度魔改整合包中看似"创造专属"的物品其实存在合法的生存获取途径，生物蛋尤为典型，继续默认拦截会误伤正常游玩；管理员如需这套保护，现在必须显式开启总开关并自行配置排除项、命名空间或正则（可通过 `CreativeItemProtection.defaultAutoDetectPatterns()` 取回旧的原版正则）。
- 仅影响新生成的配置文件；已存在的 `config/sudoersemc-common.toml` 不受影响，其中已写入的值（包括旧版默认值 `true`）继续按原样读取。

## 0.1.0（未发布）

### 新增

- Phase 0–10 组件：物品/配方扫描、递归求解、兜底定价、NBT 变体、批处理、安全保护、诊断与 `/sudoemc` 命令。
- Phase 11 入口接线：命令树注册、服务器 tick 驱动、`ScanCollectionPipeline` 分片扫描/后台求解/持久化、`scan_state.json` 加载/保存、ProjectE 可选集成。
- Phase 12 扫描管线集成：`ScanPipeline` 统一完成分片采集、后台求解、所有权分离、统一排除、TagPricing 锚点、降价/溢出保护、审计落盘与诊断报告；启动缓存按完整输入指纹复用。
- Phase 13 自动扫描与兜底定价真实化：`AutoScanPolicy` 按 owned 条目/上次扫描时刻判定启动扫描，配置读取失败关闭；扫描器支持注入标签/稀有度元数据，兜底定价与审批动作接入运行时。
- Phase 14 归属审计：扫描管线执行所有权分离与外部修改检测，释放被外部改写的条目；自有叶子条目预置兜底价以贯通多级配方链；每轮扫描原子刷新溢出审计并输出归属/陈旧条目统计。
- Phase 15 溢出作用域：`entire_custom_emc` 与 `allowProjectEFileRewrite` 同时从已校验配置快照接线；仅重置 ProjectE `custom_emc.json` 中归 SudoersEMC 所有的超限条目，管理员手动条目永不改写，写盘后立即刷新审计。
- `[general] enabled` 主开关：关闭时不再创建或驱动扫描调度器。
- `[general] alwaysRescan`：开启时在服务器启动后自动请求一次扫描。
- 停服时重置扫描调度器，避免下一个世界继续推进旧扫描。

### 已知限制

- 扫描管线已接线，但尚未在专用服务器与大型整合包完成端到端实机验证；`KnownItemsStore` 尚未接入生产管线；`QuarantinedDropsStore` 与 `last_report.txt` 已由 Phase 12 接线。
- `ENTIRE_CUSTOM_EMC` 的 ProjectE 文件改写已实现，但仅限 SudoersEMC 自有超限条目，且必须同时开启 `allowProjectEFileRewrite`；管理员手动条目永不改写。
- Goety 真实环境与大型模组包性能未验证。

### 修正

- 修正 README 中与实现不符的发布声明：`entire_custom_emc` 文件改写、`custom_emc.json` 可写例外、ProjectE Integration 映射优先级、`/sudoemc explain` 覆盖范围、「不阻塞主线程」的预算语义、数据文件表与配置键接线状态。
- 修正 CHANGELOG 中已过期的「配置校验/迁移未接入」条目。
- 配置校验、schema 迁移与重载失败回退已在 Phase 8 修复中接入 `SudoersemcConfig` 的加载/重载流程，原「尚未接入」的限制条目已移除。

### 许可

- CC BY-NC-SA 4.0（与 `LICENSE`、`mods.toml` 的 `mod_license` 一致）。
