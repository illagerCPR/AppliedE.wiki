# 配置说明（Configuration）

配置文件为 **`config/appliede-common.toml`**（服务端配置，首次启动自动生成；多人生效以服务端为准）。

## 配置项一览

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `moduleEnergyUsage` | `25.0` | 每个 ME 转置换模块每 tick 消耗的 AE 能量 |
| `transmutationPowerMultiplier` | `1.0` | 转置物品时的 AE 能耗系数（每 2000 EMC） |
| `emcPerByte` | `1000000` | 自动合成中每字节（byte）对应的 EMC 数量 |
| `transmutationBatchSize` | `1` | **单个转置换样板在一次合成操作中的产出数量**（1.0.9-NA 新增，见下文） |
| `terminalExtractFromOwnEmcOnly` | `false` | 从转置换终端提取物品时，只扣除使用者本人的 EMC（不影响回收/转换） |
| `syncThrottleInterval` | `20` | 玩家 EMC 同步的间隔（tick） |

## transmutationBatchSize 详解（1.0.9-NA）

### 背景

任何合成系统每 tick 能派发的**样板操作（pattern push）次数**都有上限——这个数字与转置换单次产出量共同决定转置吞吐：

```
转置吞吐上限（物品/tick） = 每 tick 派发操作次数 × transmutationBatchSize
```

### 调参建议

| 环境 | 每 tick 派发次数 | 建议 |
| --- | --- | --- |
| 装有 NeoECO AE | 64（普通回退路径，每 CPU，硬上限，见 [[Compat-Notes|兼容性笔记]]） | `transmutationBatchSize` 是**唯一有效的吞吐调节手段** |
| 装有 Data Energistics（三位一体核心） | 以批次粒度执行（实测每批 1 操作） | 同样有效，实测同步受益 |
| 仅原版 AE2 | (并行处理单元数 + 1) / 4 | 也可直接增加并行处理单元 |

**注意**：

- 每次操作的 EMC 消耗与合成存储字节占用随 batch 同比例放大；`emcPerByte` 过小 + batch 过大可能导致大单据占用过多 CPU 字节。
- 默认值 `1` 与 1.0.8-beta-fix1 行为完全一致，不修改即无任何变化。
- 修改后无需重启，新合成任务即刻按新值拆分。

### 实测数据

实测环境：Nameless_Area 整合包（AE2 19.2.17 + NeoECO AE 21.2.0 + neoecoprototype 1.2.9 + Data Energistics 3.3.1）。

| `transmutationBatchSize` | AE2 合成 CPU（NeoECO 调度）转置吞吐 | Data Energistics 三位一体核心 |
| --- | --- | --- |
| 1（默认） | 64 物品/tick（多物品任务均分，如两物品各 32） | 1 物品/tick |
| 2 | 128 物品/tick | 2 物品/tick |
