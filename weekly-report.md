# Dual-Tier SSD KV-cache 测试开发周报

日期：2026-06-05

## 一、工作背景

本周围绕新产品 Dual-Tier SSD 在 AI 推理 KV-cache offload 场景中的价值验证展开。

产品设计目标是将 NAND 颗粒划分为 SLC/TLC 两个区域，在容量和性能之间取得更优平衡：

- SLC：容量相对较小，但读写性能更好。
- TLC：容量更大，但读写性能相对较弱。

希望通过 MLPerf KV-cache benchmark 验证 Dual-Tier SSD 是否能在 AI 推理 KV-cache offload 流程中，相比纯 TLC 或纯 SLC 方案取得更好的综合表现。

当前 MLPerf KV-cache 测试存在几个问题：

- hit/cache miss 统计存在偏差，没有真实 hit 也可能被计为完成。
- 原 benchmark 只能测试单一 storage tier，无法表达 Dual-Tier SSD 的 SLC/TLC 结构。
- cache miss 没有惩罚机制，大容量设备的优势难以体现。

## 二、本周完成内容

### 1. 增加 Dual-Tier SSD storage 支持

已在 MLPerf KV-cache benchmark 中新增 `slc` 和 `tlc` 两个 storage tier。

原有单层 NVMe/TLC 测试路径默认保持不变，只有显式指定 dual-tier 参数时才启用新逻辑。

新增主要 CLI 参数：

```bash
--dual-tier-mode
--slc-cache-dir
--slc-capacity-gb
--tlc-capacity-gb
--dual-tier-slc-ratio
```

### 2. 支持产品三个阶段的测试建模

已支持三种 dual-tier 模式，对应产品三个阶段：

| 产品阶段 | Benchmark 模式 | 行为描述 |
|---|---|---|
| 阶段一 | `fixed-no-migration` | 固定 SLC/TLC 比例，SLC 满后新数据直接写入 TLC，不支持内部搬运 |
| 阶段二 | `fixed-migration` | 固定 SLC/TLC 比例，支持 SLC 到 TLC 的 LRU 降级，以及 TLC 热数据读后提升到 SLC |
| 阶段三 | `dynamic-migration` | 支持逻辑 SLC/TLC 比例动态调整，并保留内部搬运能力 |

### 3. 修正 KV-cache hit/miss 统计问题

原逻辑中，同一请求内刚写入 KV 后再读取，也会被统计为 cache hit，导致 hit rate 偏高。

本周已将“真实 cache lookup hit/miss”和“请求内部读写”分开统计。

新增 request-level 指标：

```text
requests_completed_with_cache_hit
requests_completed_without_cache_hit
requests_with_cache_miss
requests_failed_cache_miss
```

### 4. 增加 cache miss 惩罚机制

新增 `--cache-miss-policy` 参数：

| Policy | 行为 |
|---|---|
| `none` | 只记录 miss，不额外惩罚 |
| `recompute` | miss 后增加重算延迟 |
| `fail` | miss 请求不计入 completed |

新增 penalty 参数：

```bash
--cache-miss-penalty-ms-per-token
--cache-miss-penalty-fixed-ms
```

该机制可以更真实地体现大容量设备减少 cache miss 后的收益。

### 5. 增加 SLC/TLC 独立指标

新增 SLC/TLC 独立读写量、带宽、latency、entry 数量等指标。

关键新增指标包括：

```text
cache_stats.tier_slc_kv_bytes_read_gb
cache_stats.tier_slc_kv_bytes_written_gb
cache_stats.tier_tlc_kv_bytes_read_gb
cache_stats.tier_tlc_kv_bytes_written_gb
cache_stats.slc_read_p95_ms
cache_stats.tlc_read_p95_ms
cache_stats.dual_tier_promotions
cache_stats.dual_tier_demotions
cache_stats.dual_tier_current_slc_ratio
cache_stats.dual_tier_migration_bytes_gb
```

### 6. 增加测试和说明文档

新增和修改内容：

- 新增 focused test：`kv_cache_benchmark/tests/test_dual_tier.py`
- 新增测试说明文档：`kv_cache_benchmark/docs/dual_tier_ssd.md`
- 新增兼容入口：`kv_cache_benchmark/kv-cache.py`

## 三、验证情况

### 本地验证

本地完成 Python 语法检查，结果通过。

完整 pytest 未在本地执行成功，原因是当前本地 Python 环境缺少 `numpy`，且 pip 被代理/SSL 配置阻断，无法安装依赖。

### 远端验证

已在远端机器完成验证：

```text
root@172.15.4.88
```

远端环境：

```text
Python 3.10.12
hostname: spdk-dev
```

已完成验证：

- 三阶段 assert smoke 测试通过。
- CLI smoke 测试通过。
- 生成结果文件：`/tmp/kvcache_dual_cli.json`

验证覆盖内容：

- 阶段一：SLC 满后跳过到 TLC，不发生 demotion。
- 阶段二：SLC LRU 数据可 demote 到 TLC，TLC 热数据可 promote 回 SLC。
- 阶段三：动态 SLC ratio 可根据压力调整。
- hit 统计修正：非真实 lookup 的 decode read 不再虚增 hit rate。

## 四、初步产品价值判断

Dual-Tier SSD 在 KV-cache offload 场景中具备潜在价值，但价值高度依赖 workload 特征。

### 优势场景

产品更适合以下场景：

- KV-cache 有明显热数据复用。
- 热数据集可以被 SLC 容量覆盖。
- 总 working set 大于纯 SLC 容量，但又需要比纯 TLC 更好的读延迟。
- 阶段二/阶段三中，热数据提升和冷数据降级可以有效发挥作用。

在这些场景下，Dual-Tier SSD 有机会接近 SLC 的热点读性能，同时保留 TLC 的大容量优势。

### 不足场景

产品在以下场景中优势较弱：

- 请求以一次性 streaming 为主，KV-cache 复用率低。
- prefill-only 或 write-heavy 场景占比较高。
- SLC 容量过小，容易被冷数据污染。
- 内部搬运带来的写放大超过热数据命中收益。

### 阶段价值判断

| 阶段 | 初步判断 |
|---|---|
| 阶段一 | 价值相对有限，主要用于验证固定分区策略 |
| 阶段二 | 是关键验证点，可判断内部搬运是否能抵消迁移开销 |
| 阶段三 | 最接近最终产品形态，若动态比例调整有效，产品价值最高 |

## 五、下周计划

1. 使用真实 Dual-Tier SSD 路径分别绑定 SLC/TLC 目录，跑长时间 benchmark。
2. 对比四组结果：
   - 纯 TLC
   - 纯 SLC
   - Dual-tier 阶段一
   - Dual-tier 阶段二/三
3. 重点分析以下指标：
   - P95/P99 read latency
   - storage throughput
   - SLC/TLC 命中分布
   - promotion/demotion 次数
   - cache miss penalty 后的有效完成率
4. 根据测试结果判断：
   - SLC 容量比例是否合理
   - 内部搬运策略是否需要优化
   - 动态 SLC/TLC 比例是否值得进入产品实现阶段

## 六、结论

本周已完成 MLPerf KV-cache benchmark 对 Dual-Tier SSD 的核心测试能力改造，并完成远端 smoke 验证。

当前 benchmark 已具备验证产品三个阶段的能力，也可以通过新增 miss penalty 机制更真实地评估大容量设备在 KV-cache miss 场景中的收益。

下一步重点是基于真实设备路径运行长时间测试，用实际性能数据判断 Dual-Tier SSD 在 AI 推理 KV-cache offload 场景中的产品价值。
