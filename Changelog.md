# 版本变更（Changelog）

## 1.0.9-NA（2026-10-04）

**本 fork 正式分支版本。** [Release 下载](https://github.com/illagerCPR/AppliedE/releases/tag/1.0.9-NA)

### 新增

- **配置项 `transmutationBatchSize`**（服务端配置，默认 `1`，最小 `1`）：单个转置换样板在一次合成操作中产出的物品数量。

  合成系统每 tick 能派发的样板操作次数有限，转置换吞吐上限为：

  ```
  转置吞吐上限 = 每 tick 派发操作次数 × transmutationBatchSize
  ```

  调高此值即按比例提升吞吐上限；每次操作消耗的 EMC 与合成存储字节（受 `emcPerByte` 影响）也按比例增加。机制细节与实测数据见 [[Compat-Notes|兼容性与机制笔记]]。

### 修复

- （承自 1.0.8-beta-fix1）层级样板 `NullPointerException`。

### 构建

- 版本号回落值改为 `1.0.9-NA`（CI 打 tag 时仍取 tag 名）。

---

## 1.0.8-beta-fix1（2026-09-20）

[Release 下载](https://github.com/illagerCPR/AppliedE/releases/tag/1.0.8-beta-fix1)

### 修复

- **`TransmutationPattern.equals()` 空指针崩溃**（上游 1.0.8-beta 未修）：

  ```
  java.lang.NullPointerException: Cannot invoke "appeng.api.stacks.AEItemKey.equals(Object)"
  because "pattern.output" is null
  ```

  层级样板（tier pattern，用于表达超大数量的 EMC 梯级）的 `output` 字段为 `null`，合成 CPU 每 tick 比较样板时对可空字段裸调用 `.equals()` 即崩溃。实测由 NeoECO AE 调度器在 AE2 合成 CPU tick 中比较层级样板稳定触发。

  修复：改用 `Objects.equals()` 判等（与 `hashCode()` 的 `Objects.hash` 一致，null 安全且满足对称性）。

### 基线

基于上游 [62832/AppliedE](https://github.com/62832/AppliedE) `1.0.8-beta` 源码（commit `5823b51` 之后的主干状态）。
