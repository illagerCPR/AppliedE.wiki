# AppliedE 分支版（illagerCPR fork）

[[Home|简介]] · [[Changelog|版本变更]] · [[Configuration|配置说明]] · [[Compat-Notes|兼容性与机制笔记]]

## 这是什么

本仓库是 [AppliedE](https://github.com/62832/AppliedE)（上游，作者 62832）的维护分支，由 **illagerCPR** 维护。

AppliedE 的作用是把 ProjectE 的 **EMC** 接入 AE2 的 ME 网络：EMC 成为一种独立的"键类型"，可以被网络显示、存储与操作，并通过 AE2 自动合成系统按需转换为物品（转置换合成）。

上游最后一次发布为 **1.0.8-beta**（2025-05-05）后停更。本分支在其基础上继续修复问题并按需扩展功能，重点适配 **1.21.1 / NeoForge** 的现代模组环境（含 NeoECO AE、Data Energistics 等合成扩展模组共存的场景）。

## 环境要求

| 项 | 版本 |
| --- | --- |
| Minecraft | 1.21.1 |
| NeoForge | 21.1.x（21.1.169+） |
| Applied Energistics 2 | 19.2.x（构建于 19.2.5-beta，与 19.2.17 运行时兼容） |
| ProjectE | 1.21.1 对应版本 |

## 版本列表

| 版本 | 状态 | 说明 |
| --- | --- | --- |
| [1.0.9-NA](https://github.com/illagerCPR/AppliedE/releases/tag/1.0.9-NA) | **最新** | 新增 `transmutationBatchSize` 配置项，可调 EMC 转置合成吞吐 |
| [1.0.8-beta-fix1](https://github.com/illagerCPR/AppliedE/releases/tag/1.0.8-beta-fix1) | 存档 | 修复层级样板 `NullPointerException` 崩溃 |

详见 [[Changelog|版本变更]]。

## 快速开始

1. 从 [Releases](https://github.com/illagerCPR/AppliedE/releases) 下载 jar 放入 `mods/`
2. 同时安装 AE2 与 ProjectE
3. 游戏内制作 **ME 转置换模块**（EMC Module）接入 ME 网络，即可上报 EMC 并解锁转置换合成
4. 需要调吞吐时看 [[Configuration|配置说明]]；与 NeoECO AE / Data Energistics 同装时强烈建议读 [[Compat-Notes|兼容性与机制笔记]]

## 与上游的差异

所有改动均列于 [[Changelog|版本变更]]，核心两类：

- **崩溃修复**：层级样板在合成 CPU tick 中触发 `NullPointerException`（上游未修）
- **吞吐配置**：`transmutationBatchSize` 允许调高单次转置合成操作的产出量，突破合成调度器每 tick 操作次数上限带来的吞吐瓶颈
