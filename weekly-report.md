一、工作背景

本周围绕新产品 Dual-Tier SSD 在 AI 推理 KV-cache offload 场景中的价值验证展开。目标是在 MLPerf KV-cache benchmark 中增加对 SLC/TLC 双层 SSD 的建模能力，并修正当前 benchmark 中 hit/miss 统计和 cache miss 惩罚机制不足的问题。

二、本周完成内容

完成 MLPerf KV-cache benchmark 的 dual-tier storage 支持

新增 slc 和 tlc 两个 storage tier。
保留原有单层 NVMe/TLC 测试路径，默认行为不变。
新增 CLI 参数支持：
--dual-tier-mode
--slc-cache-dir
--slc-capacity-gb
--tlc-capacity-gb
--dual-tier-slc-ratio
支持产品三个阶段的测试建模

阶段一：fixed-no-migration
固定 SLC/TLC 比例，SLC 满后新数据直接写入 TLC，不做内部搬运。
阶段二：fixed-migration
固定 SLC/TLC 比例，支持 SLC 到 TLC 的 LRU 降级，以及 TLC 热数据读后提升到 SLC。
阶段三：dynamic-migration
支持逻辑 SLC/TLC 比例动态调整，并保留内部搬运能力。
修正 KV-cache hit/miss 统计问题

原逻辑中，同一请求内刚写入 KV 后再读取，也会被统计为 cache hit，导致 hit rate 偏高。
已将“真实 cache lookup hit/miss”和“请求内部读写”分开统计。
新增 request-level 指标：
requests_completed_with_cache_hit
requests_completed_without_cache_hit
requests_with_cache_miss
requests_failed_cache_miss
增加 cache miss 惩罚机制

新增 --cache-miss-policy：
none：只记录 miss，不惩罚。
recompute：miss 后增加重算延迟。
fail：miss 请求不计入 completed。
新增 miss penalty 参数：
--cache-miss-penalty-ms-per-token
--cache-miss-penalty-fixed-ms
增加 SLC/TLC 独立性能指标

新增 SLC/TLC 独立读写量、带宽、latency、entry 数量。
新增迁移指标：
dual_tier_promotions
dual_tier_demotions
dual_tier_current_slc_ratio
dual_tier_migration_bytes_gb
增加测试和说明文档

新增 focused test：kv_cache_benchmark/tests/test_dual_tier.py
新增测试说明文档：kv_cache_benchmark/docs/dual_tier_ssd.md
补充兼容入口：kv_cache_benchmark/kv-cache.py
三、验证情况

本地验证

Python 语法检查通过。
本地完整 pytest 未执行成功，原因是当前本地 Python 缺少 numpy，且 pip 被代理/SSL 配置阻断，无法安装依赖。
远端验证

已在 root@172.15.4.88 上完成验证。
三阶段 assert smoke 测试通过：
阶段一：SLC 满后跳过到 TLC，不发生 demotion。
阶段二：SLC LRU 数据可 demote 到 TLC，TLC 热数据可 promote 回 SLC。
阶段三：动态 SLC ratio 可根据压力调整。
CLI smoke 测试通过，生成结果文件：
/tmp/kvcache_dual_cli.json
四、初步产品价值判断

Dual-Tier SSD 在 KV-cache offload 场景中具备潜在价值，但依赖 workload 特征。

优势场景：

KV-cache 有明显热数据复用。
热数据集能被 SLC 容量覆盖。
总 working set 大于纯 SLC 容量，但又需要比纯 TLC 更好的读延迟。
阶段二和阶段三更有价值，尤其是支持热数据提升和冷数据降级后，能体现 SLC 性能与 TLC 容量的组合优势。
不足场景：

请求以一次性 streaming 为主，KV-cache 复用率低。
prefill-only/write-heavy 场景占比高。
SLC 容量过小，容易被冷数据污染。
内部搬运带来的写放大超过热数据命中收益。
初步结论：

阶段一价值相对有限，更多用于验证固定分区策略。
阶段二是关键验证点，可判断内部搬运是否能抵消迁移开销。
阶段三最接近产品最终形态，若动态比例调整有效，产品价值最高。
五、下周计划

使用真实 Dual-Tier SSD 路径分别绑定 SLC/TLC 目录，跑长时间 benchmark。
对比四组结果：
纯 TLC
纯 SLC
Dual-tier 阶段一
Dual-tier 阶段二/三
重点分析：
P95/P99 read latency
Storage throughput
SLC/TLC 命中分布
promotion/demotion 次数
cache miss penalty 后的有效完成率
根据测试结果判断：
SLC 容量比例是否合理
内部搬运策略是否需要优化
动态 SLC/TLC 比例是否值得进入产品实现阶段