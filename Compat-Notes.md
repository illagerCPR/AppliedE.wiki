# 兼容性与机制笔记（Compat-Notes）

本页记录 AppliedE 分支版在现代合成扩展模组（NeoECO AE、Data Energistics）环境下的**实测机制结论**，是 `transmutationBatchSize` 调参的依据。以下内容基于 19.2.5-beta 源码核对 + 字节码分析 + 整合包实测（2026-10-04），适用于 AE2 19.2.5-beta / 19.2.17（两者合成链路一致）。

## NeoECO AE（neoecoae）

NeoECO AE 通过 mixin **接管 AE2 合成系统的两大环节**：

### 1. 计划：DAG 规划器替代原生树模拟

`CraftingCalculationMixin.runEcoDagAttempt` 用自研 DAG 规划器完全替代 AE2 的 `CraftingTreeNode` 树模拟。**这意味着所有注入 AE2 计划树的第三方 mixin（包括 AppliedE 1.0.8 时代的临时样板放大逻辑）都不会被执行**，实际参与执行的是各 provider 注册表中的原始样板。AppliedE 1.0.9-NA 起改为直接把产出量做进注册样板，两条规划路径均兼容。

### 2. 执行：FastPath 接管 executeCrafting

`Ae2CraftingCpuFastPathMixin` 接管 AE2 `CraftingCpuLogic.executeCrafting`：

- **FastPath 批量发配**：仅对实现 NeoECO `ECOFastPathDispatchProvider` 接口的 provider 生效，不消耗派发额度。
- **普通回退路径**：其他 provider（包括 AppliedE 的 ME 转置换模块）走此路径，**每 CPU 每 tick 硬上限 64 次样板推送**。
  - NeoECO 配置项 `ecoCpuPushTickLimit`（fastPath 分节）**只能调低、不能调高**（其注释原文："普通回退路径每 CPU 每 tick 最多 64 次；可配置更低额度，不受协处理器数和历史 tick 限制"）。
  - AE2 原生预算（并行处理单元数 + 1，3-tick 滑动窗口，稳态速率 = (N+1)/4 次/tick）被覆盖，**堆并行处理单元无效**。

### 转置换吞吐公式（NeoECO 环境）

```
转置吞吐上限 = 64 × transmutationBatchSize（物品/tick，每 CPU）
```

多物品任务的额度按样板轮转均分（如两物品各得一半，对应 GUI"正在合成"列各占一半）。

## Data Energistics（数据能源学 / 三位一体数位化核心）

三位一体核心是 **Data Energistics 自研的多方块合成系统**（自有样板目录、批次队列与调度调速器），**不经过 AE2 合成 CPU**——NeoECO 的接管对它无效，64 次上限也与它无关。

- 三位一体以**批次**为执行粒度：批次入队后次 tick 起可执行，调速器（`CraftingDispatchGovernor`）按运行时开销动态调节。
- 它读取网络 provider 注册的样板——因此 **AppliedE 的 `transmutationBatchSize` 同样作用于三位一体**：每批转置量同步放大。
- 实测：`transmutationBatchSize=1` 时 1 物品/tick；`=2` 时 2 物品/tick。

## 排查方法（供参考）

以上结论的得出方式，可用于排查其他模组交互问题：

1. **解包 suspect jar**：`unzip` 后查看 `*.mixins.json`，确认目标类（如 `CraftingCpuLogic`）是否被接管；
2. **javap 反编译**：`javap -p -c` 查接管方法的签名与硬编码常量（如 64）；
3. **以实测现象约束假设**：如"正在合成数量恒为 64 且多任务均分"直接排除了所有"单次大产出"类假设。
