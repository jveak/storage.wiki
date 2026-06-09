[dual_tier_visual_report_zh.html](https://github.com/user-attachments/files/28739353/dual_tier_visual_report_zh.html)
[dual_tier_visual_report_zh.md](https://github.com/user-attachments/files/28739354/dual_tier_visual_report_zh.md)
# Dual-Tier SSD KV-Cache 汇报版报告
[dual_tier_remote_20260609_110610.zip](https://github.com/user-attachments/files/28739522/dual_tier_remote_20260609_110610.zip)


## 一页结论

- 本次改动把 MLPerf KV-cache 从单一 storage cache 扩展为 SLC/TLC 两个目录，SLC/TLC 是冷热数据池，可以同时读写，不按传统逐级 tiering 串联。
- Stage1 验证固定 20/80 容量下的语义冷热放置；Stage2 在此基础上加入 TLC->SLC 热数据提升和 SLC->TLC 冷数据降级。
- Stage2 机制已经生效：single-user 中 SLC 读量从 Stage1 的 `0.00 GB` 增至 `9.38 GB`，并发生 `5` 次 TLC->SLC、`65` 次 SLC->TLC 迁移。
- 性能结果是“有价值但需要控制迁移成本”：single-user Stage2 比 Stage1 storage tok/s 提升 `9.4%`，storage P95 降低 `10.9%`；但 E2E P95 变差，说明同步迁移写放大会影响端到端延迟。
- 并发场景更能看到收益：4-user 下 Stage2 相比 Stage1 storage P95 降低 `32.6%`，相比 TLC-only 降低 `30.3%`。

## 本次代码改动讲法

| 模块 | 改动 | 汇报重点 |
|---|---|---|
| `kv_cache/cli.py`, `config.py`, `config.yaml` | 新增 `--slc-cache-dir`, `--tlc-cache-dir`, `--slc-capacity-gb`, `--tlc-capacity-gb`, `--dual-tier-mode {off,stage1,stage2}` 和 hot/cold、H100 miss penalty 参数 | benchmark 可以显式建模双目录 dual-tier SSD |
| `kv_cache/cache.py` | 增加 SLC/TLC 独立容量、读写、entry、usage、迁移统计；Stage1 仅放置不迁移，Stage2 支持 promotion/demotion | SLC/TLC 不是 cascade tier，而是冷热数据池 |
| `kv_cache/cache.py`, `benchmark.py` | 修复 hit/miss：只有 backend read 成功才算 hit；读失败或文件缺失转为 miss | 避免“没有命中也算完成”的错误 |
| `benchmark.py` | miss 后加入可配置 H100 recompute penalty，并输出 `miss_penalty_*` | 大容量设备可以通过减少 miss 体现价值 |
| `workload.py`, `rag.py` | 增加热数据语义：prefix/system/common、多轮复用 KV、RAG chunk 优先进入 SLC | 更贴近 AI 推理 KV-cache offload 的真实复用模式 |
| `utils/run_dual_tier_matrix.sh` | 固定 seed 跑 TLC-only、SLC-only、Stage1、Stage2 四组矩阵 | 可以直接做产品横向对比 |

## 测试环境

- 远端机器：`root@172.15.4.88`，hostname `spdk-dev`。
- SLC：`/mnt/mlperf_slc/kvcache`，设备 `/dev/nvme0n1`。
- TLC：`/mnt/mlperf_tlc/kvcache`，设备 `/dev/nvme2n1p2`，挂载为系统根盘 `/`。
- 显式测试容量：SLC `1 GB`，TLC `4 GB`，即 20/80。
- Workload：`tiny-1b`，`generation-mode none`，RAG enabled，multi-turn disabled，GPU/CPU cache disabled。
- 安全控制：TLC 是系统盘，测试使用显式容量上限和 50GB free-space guard，测试后 `.npy` 已清零。

## 结果图表

### 1. Storage P95 延迟

![Storage P95](charts/storage_p95.svg)

解读：SLC-only 在这组短测里最快，因为 working set 尚未超过 SLC 可承载范围。Stage2 在并发下显著低于 Stage1 和 TLC-only，说明热读迁移到 SLC 后可以压低 storage tail latency。

### 2. Storage 吞吐

![Storage Throughput](charts/storage_throughput.svg)

解读：single-user 下 Stage2 比 Stage1 提升 storage tok/s，但仍低于 SLC-only；并发下 Stage2 比 Stage1 更好，但 wall tok/s 受迁移写放大和调度噪声影响。

### 3. 热读是否真的进入 SLC

![Read Placement](charts/read_placement.svg)

解读：Stage1 基本仍从 TLC 读，Stage2 把大部分 decode read 转到 SLC。这个图是 dual-tier 产品逻辑是否成立的核心证据。

### 4. 迁移成本

![Migrations](charts/migrations.svg)

解读：Stage2 有明显 SLC->TLC demotion，single-user 为 65 次、并发为 82 次。这解释了为什么端到端 P95 并不总是改善，也说明产品 firmware/background migration 策略是关键。

### 5. 命中率和 E2E P95

![Hit Rate](charts/hit_rate.svg)

![E2E P95](charts/e2e_p95.svg)

解读：Stage2 命中率不低，但 E2E P95 未稳定优于 Stage1。当前 benchmark 的迁移是同步 file-backed I/O，真实 SSD 若能把内部数据整理放到后台，端到端收益会更容易体现。

## Stage2 细节指标

| 场景 | SLC entries | TLC entries | SLC usage GB | TLC usage GB | SLC read P95 ms | TLC read P95 ms | SLC write P95 ms | TLC write P95 ms | Migration write GB | Miss penalty ms |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Single-user | 13 | 72 | 0.94 | 2.58 | 202.0 | 274.1 | 68.3 | 232.7 | 1.60 | 14.8 |
| 4-user concurrent | 12 | 88 | 0.94 | 3.43 | 431.3 | 751.4 | 135.9 | 727.2 | 3.36 | 44.3 |

## 推荐汇报口径

1. 先讲问题：原 MLPerf KV-cache 不能表达 dual-tier SSD，hit/miss 也会误计，cache miss 没有 recompute 惩罚，大容量 TLC 的价值难体现。
2. 再讲改法：把 storage 拆成 SLC/TLC 两个目录，Stage1 做固定冷热放置，Stage2 增加热度驱动迁移，同时修复命中统计并加入 H100 recompute penalty。
3. 然后讲数据：Stage2 确实把读从 TLC 转到 SLC，并在并发下明显降低 storage P95；但同步迁移带来写放大，短测里 E2E P95 仍有波动。
4. 最后讲产品判断：dual-tier SSD 有价值，但价值条件是热 KV 命中稳定、working set 超过纯 SLC、且内部迁移不阻塞请求关键路径。

## 产品价值判断

- 相比 TLC-only：Stage2 能降低高分位 storage latency，尤其在并发读场景。
- 相比 SLC-only：当前短测无法证明更快；价值需要在 working set 超出 SLC 容量时体现，通过 TLC 保存冷 KV 降低 miss/recompute。
- Stage1：可作为固定冷热放置基线，但不能纠正误判为冷、后续又被频繁访问的数据。
- Stage2：方向正确，但需要减少 migration write amplification，最好由设备内部后台完成。

## 下一步测试

- 用 `llama3.1-8b` 或更大模型重跑，放大 recompute penalty 的影响。
- 每个 profile 至少 3 次 trial，报告均值、P95、CV。
- 增加容量压力用例：SLC-only 开始 miss/evict，但 dual-tier 仍能保留热 KV。
- 做 H100/vLLM 实测 calibration，替换当前 estimator 默认参数。

## 文件索引

- 原始详细报告：`report.md`
- Single-user 汇总：`single_summary.csv`
- Concurrent 汇总：`concurrent_summary.csv`
- 原始 JSON/log：`raw_single/`、`raw_concurrent/`

