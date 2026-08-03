# DeepSeek-V4-Flash-0731 双 RTX 4090 48GB 单节点部署手册

版本：2026-08-03  
适用范围：单台 Linux 主机、2 张独立的 RTX 4090 48GB（Ada / SM89）、256GB 系统内存、DeepSeek-V4-Flash-0731、vLLM API 服务；LMCache 为第二阶段可选组件。

> 重要结论：官方上游 vLLM 没有为 SM89 提供 DeepSeek-V4 所需的完整官方内核路径。本手册使用社区项目 `iSevenDays/vLLM-Moet`，通过 2-bit routed-expert 压缩和 TP=2 GPU residency 让模型运行在两张 48GB 4090 上。这是实验性部署，不应直接视为官方生产配置。

## 1. 目标与边界

本手册的目标是部署一个 OpenAI API 兼容端点：

```text
客户端 / Coding Agent
          │
          ▼
http://服务器IP:8001/v1
          │
          ▼
vLLM-Moet（TP=2）
     ┌────┴────┐
     ▼         ▼
4090 48GB   4090 48GB
 rank 0       rank 1
     └────┬────┘
          │
DeepSeek-V4-Flash-0731
```

部署策略：

- 模型的 routed experts 转换为约 2-bit；
- 约 73GiB 的 2-bit expert base 平均分布到两张 GPU；
- 加上 dense weights、量化参数和运行时分配后，社区文档报告每卡约占 43GiB；
- 256GB RAM 用于模型下载、首次转换、文件缓存，以及后续可选的 LMCache；
- 基线阶段关闭 DSpark/MTP 和 LMCache，先验证基础生成、长上下文和工具调用；
- 通过基线验收后，再启用 prefix cache、LMCache 或 DSpark。

不在本手册保证范围内：

- 原始 FP4/FP8 权重在 96GB 显存中完整驻留；
- 官方 vLLM 对 RTX 4090 的生产级支持；
- 1M 上下文下的稳定高并发；
- 2-bit 量化与官方 API 完全一致的质量；
- 0731 DSpark 在 SM89 社区分支上的长期稳定性。

## 2. 可行性与性能预期

DeepSeek-V4-Flash 主体为约 284B 总参数、13B 激活参数；0731 checkpoint 还附带 DSpark 模块，模型仓库约 167GB。13B 激活参数只代表每个 token 的计算量，不能理解为只需加载 13B 权重。

公开的双 4090D 48GB、vLLM-Moet、GPU-resident 实践报告：

- 首次约 2-bit 转换最长约 60 分钟；
- 无 MTP 时单流约 38 token/s；
- MTP=1 时单流约 56 token/s；
- 四路并发、MTP=1 时约 104 token/s aggregate。

这些数字来自 preview 权重与特定 P2P 驱动环境，不应直接当作 0731 的承诺值。0731 基线关闭 DSpark 后，可将以下指标作为合理验收目标：

| 项目 | 基线目标 | 优化后参考 |
|---|---:|---:|
| 单流 decode | 25～45 token/s | P2P/推测解码稳定后可能更高 |
| 8K prompt prefill | 500～1200 token/s | 取决于内核、batch 和 CPU |
| API 并发 | 1～2 | 稳定后尝试 4 |
| 起步上下文 | 32K | 逐步扩到 128K/262K |
| 冷启动 | 5～15 分钟 | 依机器和缓存而定 |
| 首次转换 | 20～60 分钟 | 只应执行一次 |

## 3. 推荐硬件拓扑

最低建议：

| 组件 | 建议 |
|---|---|
| GPU | RTX 4090 48GB × 2，均为独立 CUDA 设备 |
| 主机 | 两张卡必须在同一台机器中 |
| RAM | 256GB |
| 模型盘 | NVMe，至少 500GB 空闲，建议 700GB |
| PCIe | 每卡 PCIe 4.0 ×8 以上，优选 ×16 |
| CPU | 16 核以上；首次转换和 prefill 受益于更多核心 |
| PSU | 建议 1600W 以上高品质电源，使用独立供电线 |
| 系统 | Ubuntu 24.04 LTS 裸机，优先于 WSL2 |
| 网络 | API 内网使用至少 1/10GbE；GPU 间走主机 PCIe，不走以太网 |

双路 CPU 主机需要特别检查 NUMA 和 GPU 拓扑。若两张 GPU 分属不同 CPU socket，TP 通信可能变慢。

## 4. 软件与磁盘准备

建议软件栈：

- Ubuntu 24.04 LTS；
- NVIDIA 驱动能够识别两张 SM89 GPU；
- Docker Engine；
- NVIDIA Container Toolkit；
- Git；
- Python 3.11 或 3.12，仅用于下载工具。

建议磁盘规划：

```text
/srv/models/DeepSeek-V4-Flash-0731   约 167GB
/srv/moet-cache                      约 80～100GB
/var/lib/docker                      预留 100GB 以上
```

创建目录：

```bash
sudo mkdir -p /srv/models/DeepSeek-V4-Flash-0731
sudo mkdir -p /srv/moet-cache
sudo chown -R "$USER":"$USER" /srv/models /srv/moet-cache

df -h /srv /var/lib/docker
```

如果 `/var/lib/docker` 空间不足，应在构建之前调整 Docker data-root，不要等镜像构建到一半再迁移。

## 5. 部署前硬件验收

### 5.1 检查 GPU

```bash
nvidia-smi

nvidia-smi \
  --query-gpu=index,name,uuid,memory.total,compute_cap,pci.link.gen.current,pci.link.width.current \
  --format=csv
```

应确认：

- 能看到 GPU 0 和 GPU 1；
- 每张卡显存接近 48GB；
- compute capability 为 8.9；
- 推理时 PCIe link 不应降到异常的 ×1；
- 两张卡没有其他占用显存的进程。

### 5.2 检查拓扑

```bash
nvidia-smi topo -m
```

保存输出：

```bash
nvidia-smi topo -m | tee /srv/moet-cache/gpu-topology.txt
```

### 5.3 检查 Docker GPU

选择与本机驱动兼容的 NVIDIA CUDA 基础镜像执行：

```bash
docker run --rm --gpus all nvidia/cuda:13.0.0-base-ubuntu24.04 nvidia-smi
```

容器内也必须看到两张 48GB GPU。

### 5.4 检查主存和文件限制

```bash
free -h
ulimit -l
ulimit -n
```

首次 GPU-resident 转换通常不需要占满 256GB RAM，但建议至少保持 100GB 可用，且不要同时运行其他大型模型。

## 6. 下载 DeepSeek-V4-Flash-0731

创建下载环境：

```bash
python3 -m venv ~/venvs/hf
source ~/venvs/hf/bin/activate

python -m pip install -U pip
python -m pip install -U huggingface_hub hf_transfer
export HF_HUB_ENABLE_HF_TRANSFER=1
```

下载模型：

```bash
hf download deepseek-ai/DeepSeek-V4-Flash-0731 \
  --local-dir /srv/models/DeepSeek-V4-Flash-0731
```

下载完成后检查：

```bash
du -sh /srv/models/DeepSeek-V4-Flash-0731
find /srv/models/DeepSeek-V4-Flash-0731 -type f | wc -l
```

不要把 Hugging Face token 写进 shell history、Dockerfile 或部署手册。

## 7. 构建 SM89 vLLM-Moet 镜像

获取代码：

```bash
cd /srv
git clone https://github.com/iSevenDays/vLLM-Moet.git
cd /srv/vLLM-Moet
```

记录当前版本：

```bash
git rev-parse HEAD | tee /srv/moet-cache/vllm-moet-commit.txt
```

构建：

```bash
DOCKER_BUILDKIT=1 docker build \
  -f Dockerfile.sm89-v0251 \
  -t vllm-moet-sm89:v0251 .
```

检查镜像：

```bash
docker image inspect vllm-moet-sm89:v0251 \
  --format '{{.Id}} {{.Created}}'
```

不要在一套已经通过验收的部署上直接执行 `git pull` 并覆盖镜像。升级时应构建新 tag，例如 `vllm-moet-sm89:v0251-20260803`，完成回归测试后再切换。

## 8. 第一阶段：首次量化与隔离启动

### 8.1 为什么先关闭 DSpark、prefix cache 和 LMCache

0731 使用 DSpark speculative decoding；社区 SM89 路线仍有关于长输出、KV 量化和工具调用的最新兼容性反馈。第一次启动只验证 target model 本身，可以显著缩小故障范围。

基线设置：

```text
MTP_TOKENS=0
PREFIX_CACHING=0
MAXLEN=32768
NUM_SEQS=1
NETWORK=none
```

### 8.2 首次启动命令

```bash
cd /srv/vLLM-Moet

MODEL=/srv/models/DeepSeek-V4-Flash-0731 \
CACHE=/srv/moet-cache \
IMG=vllm-moet-sm89:v0251 \
NAME=deepseek-v4-flash-0731 \
RESIDENCY=gpu \
FORCE_RESIDENT=1 \
TP=2 \
GPUS='"device=0,1"' \
CUSTOM_ALL_REDUCE=0 \
MEM_GB=96 \
MAXLEN=32768 \
NUM_SEQS=1 \
BATCHED_TOKENS=1024 \
CUDAGRAPH_SIZES=1,2,4 \
MTP_TOKENS=0 \
PREFIX_CACHING=0 \
SCALE_REFIT=1 \
UTIL=0.98 \
READY_TIMEOUT_S=7200 \
NETWORK=none \
RESTART=no \
./docker/serve_sm89_ds4.sh
```

说明：

- `RESIDENCY=gpu`：2-bit expert base 全部分摊到两张 GPU；
- `FORCE_RESIDENT=1`：确认接受双 48GB 的极限显存配置；
- `TP=2`：两张 GPU 做 tensor parallel；
- `CUSTOM_ALL_REDUCE=0`：stock GeForce 驱动基线，使用 NCCL fallback；
- `MEM_GB=96`：容器主存上限，不代表一定使用 96GB；
- `NETWORK=none`：首次转换过程中 API 不对外开放；
- `READY_TIMEOUT_S=7200`：避免首次转换被默认超时误杀；
- 量化缓存与 TP、residency、SCALE_REFIT 绑定，改变这些设置可能触发重新转换。

### 8.3 观察日志

```bash
docker logs -f deepseek-v4-flash-0731
```

另开一个终端：

```bash
watch -n 1 nvidia-smi
```

健康日志应包含类似信息：

```text
sm_89 Triton emulation ready
moe_w2 STREAM-BUILD armed
moe_w2 planes
GPU-RESIDENT
DeepSeek V4 o_proj: using native SM89 block-scaled FP8 grouped matmul
Available KV cache memory
```

首次转换完成后，检查缓存：

```bash
du -sh /srv/moet-cache
find /srv/moet-cache -maxdepth 3 -type f | head
```

## 9. 第二阶段：开放正式 API

首次转换通过后，用完全相同的模型、TP、residency 和量化参数重启，只调整网络、上下文和服务重启策略：

```bash
cd /srv/vLLM-Moet

MODEL=/srv/models/DeepSeek-V4-Flash-0731 \
CACHE=/srv/moet-cache \
IMG=vllm-moet-sm89:v0251 \
NAME=deepseek-v4-flash-0731 \
RESIDENCY=gpu \
FORCE_RESIDENT=1 \
TP=2 \
GPUS='"device=0,1"' \
CUSTOM_ALL_REDUCE=0 \
MEM_GB=96 \
MAXLEN=131072 \
NUM_SEQS=2 \
BATCHED_TOKENS=1024 \
CUDAGRAPH_SIZES=1,2,4 \
MTP_TOKENS=0 \
PREFIX_CACHING=0 \
SCALE_REFIT=1 \
UTIL=0.98 \
READY_TIMEOUT_S=3600 \
NETWORK=host \
RESTART=unless-stopped \
./docker/serve_sm89_ds4.sh
```

注意：`NETWORK=host` 会让 API 监听主机端口。不要直接把 8001 暴露到公网；至少使用主机防火墙限制来源，生产环境应在前面放带认证和 TLS 的反向代理。

## 10. API 验收

### 10.1 服务发现

```bash
curl --fail http://127.0.0.1:8001/v1/models
```

### 10.2 普通生成

```bash
curl --fail http://127.0.0.1:8001/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "deepseek-v4-flash",
    "messages": [
      {
        "role": "user",
        "content": "用 Python 实现一个并发安全的 LRU Cache，并给出单元测试。"
      }
    ],
    "temperature": 1.0,
    "top_p": 0.95,
    "max_tokens": 2048,
    "chat_template_kwargs": {
      "thinking": true,
      "reasoning_effort": "high"
    }
  }'
```

官方对 0731 推荐 `temperature=1.0`；Agent 场景推荐 `top_p=0.95`。

### 10.3 非思考模式

```json
"chat_template_kwargs": {
  "thinking": false,
  "reasoning_effort": "low"
}
```

### 10.4 工具调用验收

至少准备三个固定测试：

1. 单工具、两个简单参数；
2. 工具参数包含多行代码和 XML/HTML 字符；
3. 连续三轮工具调用，每一轮把 tool result 回传给模型。

检查返回值是否被 vLLM 的 `deepseek_v4` parser 正确解析成结构化 `tool_calls`，而不是把 DSML 标签泄漏到普通文本中。不要只验证一次成功；建议至少连续运行 50 次。

## 11. 上下文扩容方法

按以下顺序扩容：

```text
32K → 64K → 128K → 262K
```

每次只改变 `MAXLEN`，并运行同一套长上下文测试。

64K：

```text
MAXLEN=65536
NUM_SEQS=2
```

128K：

```text
MAXLEN=131072
NUM_SEQS=2
```

262K：

```text
MAXLEN=262144
NUM_SEQS=1
CUDAGRAPH_SIZES=1,2
```

社区双卡配置记录过约 286K 总 token slots。这通常意味着可以容纳一路 262K，或多路总量较小的请求；`NUM_SEQS=4` 不表示能够同时保存四路 262K 会话。

不建议第一天直接设置 1M。即使 KV cache 容量允许，百万 token 的 prefill、恢复时间、调试成本和 Agent 会话污染风险也很高。

## 12. RTX 4090 P2P 策略

### 12.1 安全基线

GeForce RTX 4090 的 stock driver 通常不提供本项目期望的 CUDA P2P 路径。基线保持：

```text
CUSTOM_ALL_REDUCE=0
```

这会禁用 vLLM custom all-reduce，并使用 NCCL fallback。功能优先，性能可能低于开启 P2P 的公开实测。

### 12.2 检测 P2P

如果安装了 CUDA samples，可运行：

```bash
./p2pBandwidthLatencyTest
```

只有当 GPU 0↔GPU 1 的 peer access 和带宽测试都正常时，才尝试：

```text
CUSTOM_ALL_REDUCE=1
```

切换后重新运行全部生成、长上下文和并发测试。

### 12.3 社区驱动补丁风险

公开的双 4090D 结果使用了定制的 open-gpu-kernel-modules P2P 补丁。安装该补丁会改变主机内核驱动，可能导致：

- 内核升级后 NVIDIA 模块无法加载；
- SSH 远程主机失去 GPU 服务；
- 与现有 CUDA/容器版本冲突；
- 非标准 48GB 改卡出现额外稳定性问题。

除非具备本地控制台、可回滚内核和已验证的系统备份，否则不要把 P2P 补丁作为首轮部署步骤。

## 13. Prefix cache 与 LMCache

### 13.1 是否必须使用 LMCache

在 `TP=2 + RESIDENCY=gpu` 下，模型权重已经驻留 GPU。LMCache 不参与模型权重加载，它只负责 KV cache 的存储和复用。

适合 LMCache 的场景：

- 多轮 Coding Agent 反复携带同一仓库上下文；
- 多个请求共享长 system prompt；
- RAG 请求反复使用同一批文档前缀；
- vLLM GPU KV 空间不足以长期保留大量可复用前缀。

不适合或收益很小的场景：

- 每个 prompt 都完全不同；
- 只有一个短会话；
- 主要瓶颈是逐 token decode；
- 希望用 LMCache 代替显存保存模型权重。

### 13.2 先验证 vLLM prefix cache

基础生成稳定后，先只启用：

```text
PREFIX_CACHING=1
```

重复执行相同长前缀请求，确认答案、工具调用和缓存开启前一致。若出现特定前缀乱码、DSML 泄漏或工具调用退化，立即退回 `PREFIX_CACHING=0` 并保存复现 prompt。

### 13.3 构建带 LMCache 的派生镜像

在 `/srv/vLLM-Moet` 创建 `Dockerfile.lmcache`：

```dockerfile
FROM vllm-moet-sm89:v0251
RUN python -m pip install --no-cache-dir lmcache
```

构建：

```bash
cd /srv/vLLM-Moet
docker build -f Dockerfile.lmcache \
  -t vllm-moet-sm89-lmcache:v0251 .
```

### 13.4 启动 LMCache MP 服务

双卡 GPU residency 后，256GB RAM 有较充分空间。建议从 64GB L1 开始，而不是一开始分配 100GB以上：

```bash
docker run -d \
  --name lmcache \
  --restart unless-stopped \
  --network host \
  --ipc host \
  --ulimit memlock=-1:-1 \
  --memory 96g \
  vllm-moet-sm89-lmcache:v0251 \
  lmcache server \
    --host 127.0.0.1 \
    --port 5555 \
    --http-port 8080 \
    --l1-size-gb 64 \
    --eviction-policy LRU \
    --chunk-size 256
```

检查：

```bash
curl --fail http://127.0.0.1:8080/healthcheck
docker logs lmcache
```

### 13.5 把 LMCache connector 接入 vLLM-Moet

vLLM 容器中也必须使用带 LMCache 包的派生镜像：

```text
IMG=vllm-moet-sm89-lmcache:v0251
```

在 `docker/serve_sm89_ds4.sh` 的 vLLM 启动参数中、`--port "$PORT"` 之前加入：

```bash
--kv-transfer-config \
'{"kv_connector":"LMCacheMPConnector","kv_connector_module_path":"lmcache.integration.vllm.lmcache_mp_connector","kv_role":"kv_both","kv_connector_extra_config":{"lmcache.mp.host":"127.0.0.1","lmcache.mp.port":5555}}' \
```

并在脚本的 `docker run` 参数中加入：

```bash
--ulimit memlock=-1:-1
```

接入 LMCache 时先保持：

```text
PREFIX_CACHING=0
MTP_TOKENS=0
```

不要为 DeepSeek-V4 随意添加 `--disable-hybrid-kv-cache-manager`。该模型具有多个不同 block geometry 的 sparse-MLA KV cache group，LMCache 官方配方已针对这种混合结构处理。

### 13.6 验证 LMCache 命中

连续发送两次共享至少数千 token 前缀的请求，然后检查：

```bash
docker logs lmcache 2>&1 | grep -E 'Stored|Retrieved'
```

预期第一次出现 `Stored`，第二次出现 `Retrieved`。同时记录两次请求的 TTFT，确认第二次确有收益。

> LMCache 官方已验证 DeepSeek-V4-Flash 架构，但“0731 + 社区 SM89 fork + LMCache”仍应视为组合回归测试目标，而不是官方端到端保证。

## 14. DSpark 启用策略

0731 官方 DSpark 参数形式为：

```bash
--speculative-config \
'{"method":"dspark","num_speculative_tokens":7,"draft_sample_method":"greedy"}'
```

不要把 preview 使用的 `deepseek_mtp` 直接套在 0731 上。

当前建议：

1. 首先保持推测解码关闭；
2. 完成至少 24 小时基础稳定性测试；
3. 确认使用的 vLLM-Moet commit 明确包含 0731 DSpark/SM89 修复；
4. 从 `num_speculative_tokens=1` 开始；
5. 再尝试 3，最后才考虑官方示例中的 7；
6. 每一级都运行长输出、tool call、长上下文和并发测试；
7. 如果吞吐没有增加，或输出在约千 token 后异常，立即关闭。

## 15. 推荐分阶段参数

### 15.1 稳定性基线

```text
TP=2
RESIDENCY=gpu
FORCE_RESIDENT=1
CUSTOM_ALL_REDUCE=0
MAXLEN=32768
NUM_SEQS=1
BATCHED_TOKENS=1024
CUDAGRAPH_SIZES=1,2,4
MTP_TOKENS=0
PREFIX_CACHING=0
UTIL=0.98
```

### 15.2 日常低并发 Coding Agent

```text
TP=2
RESIDENCY=gpu
CUSTOM_ALL_REDUCE=0 或已验证的 1
MAXLEN=131072
NUM_SEQS=2
BATCHED_TOKENS=1024
CUDAGRAPH_SIZES=1,2,4
MTP_TOKENS=0
PREFIX_CACHING=1（通过回归后）
UTIL=0.98
```

### 15.3 单路超长上下文

```text
MAXLEN=262144
NUM_SEQS=1
CUDAGRAPH_SIZES=1,2
MTP_TOKENS=0
```

## 16. 监控

GPU：

```bash
watch -n 1 nvidia-smi
```

持续采样：

```bash
nvidia-smi dmon -s pucvmet
```

容器：

```bash
docker stats deepseek-v4-flash-0731 lmcache
```

日志：

```bash
docker logs --tail 200 -f deepseek-v4-flash-0731
```

服务：

```bash
curl --fail http://127.0.0.1:8001/v1/models
```

建议监控并记录：

- 每张 GPU 显存、利用率、功耗、温度；
- prompt token/s；
- generation token/s；
- TTFT；
- 请求失败率；
- NCCL error；
- LMCache hit token 数量和命中率；
- 工具调用解析失败率。

## 17. 故障排查

### 17.1 容器被 OOM Kill

```bash
docker inspect deepseek-v4-flash-0731 \
  --format '{{.State.ExitCode}} {{.State.OOMKilled}}'

sudo dmesg -T | grep -iE 'oom|killed process' | tail -20
```

处理顺序：

1. 确认 `RESIDENCY=gpu`；
2. 首次转换把 `MEM_GB` 从 96 提升到 128；
3. 关闭其他模型和文件缓存压力；
4. 不要同时启动大容量 LMCache；
5. 检查 Docker 宿主是否还有足够 RAM 和 swap。

### 17.2 `Available KV cache memory` 为负

按顺序调整：

1. `CUDAGRAPH_SIZES=1,2`；
2. `NUM_SEQS=1`；
3. `BATCHED_TOKENS=512`；
4. 保持 `MTP_TOKENS=0`；
5. 确认两张卡没有显示服务或其他进程占用显存；
6. 不要盲目提高 `UTIL` 超过项目已验证范围。

降低 `MAXLEN` 通常不能减少模型权重本身的显存，只会减少相关 KV/调度压力。

### 17.3 TP/NCCL 初始化失败

```bash
nvidia-smi topo -m
docker logs deepseek-v4-flash-0731 2>&1 | grep -iE 'nccl|p2p|all-reduce'
```

处理：

- stock 驱动保持 `CUSTOM_ALL_REDUCE=0`；
- 确保容器能够看到两张 GPU；
- 确保 `TP=2` 与 `GPUS='"device=0,1"'` 一致；
- 检查 IOMMU/ACS 和 PCIe 拓扑；
- 检查是否有一张卡运行于 PCIe ×1；
- 不要使用由 TP=1 生成的量化缓存直接启动 TP=2。

### 17.4 每次启动都重新量化

检查以下参数是否与第一次完全一致：

- `TP=2`；
- `RESIDENCY=gpu`；
- `SCALE_REFIT=1`；
- 模型 checkpoint identity；
- `/srv/moet-cache` 是否正确挂载；
- 缓存目录是否可写；
- 没有误删 plane cache。

### 17.5 生成乱码、循环或质量明显下降

按顺序回退：

1. 关闭 DSpark/MTP；
2. 关闭 LMCache；
3. 关闭 prefix caching；
4. 使用 `temperature=1.0`、`top_p=0.95`；
5. 新建干净会话，避免把错误工具输出继续带入上下文；
6. 使用固定 prompt 对比官方 DeepSeek API；
7. 记录模型 commit、vLLM-Moet commit 和完整启动参数。

### 17.6 工具调用损坏

确认启动参数包含：

```text
--tokenizer-mode deepseek_v4
--tool-call-parser deepseek_v4
--enable-auto-tool-choice
--reasoning-parser deepseek_v4
```

如果仍有问题：

- 暂时关闭 speculative decoding；
- 暂时关闭缓存；
- 检查客户端是否二次解析或重写 DSML；
- 使用最小工具 schema 复现；
- 不要让 Agent 自动执行未闭合或缺少参数的补丁工具调用。

## 18. 验收清单

### 硬件

- [ ] 两张 GPU 都显示约 48GB；
- [ ] 两张 GPU 都是 SM89；
- [ ] 两卡 PCIe 链路宽度符合预期；
- [ ] 满载温度和供电稳定；
- [ ] NVMe 可用空间不少于 400GB；
- [ ] RAM 可用空间不少于 100GB。

### 模型与服务

- [ ] 模型下载完整；
- [ ] vLLM-Moet commit 已记录；
- [ ] 首次量化完成且缓存能够复用；
- [ ] 两卡日志都进入 GPU-resident 路径；
- [ ] SM89 FP8 output projection 生效；
- [ ] `/v1/models` 正常；
- [ ] 普通生成连续成功 100 次；
- [ ] 32K/64K/128K 长上下文分别通过；
- [ ] 工具调用连续测试通过；
- [ ] 24 小时无 OOM、NCCL hang 或输出污染。

### 可选功能

- [ ] prefix cache 开启前后答案一致；
- [ ] LMCache 能看到 Stored/Retrieved；
- [ ] LMCache 确实降低重复前缀 TTFT；
- [ ] DSpark 在长输出和工具调用下无回归；
- [ ] P2P 开启后吞吐提升且结果正确。

## 19. 推荐上线顺序

```text
硬件检查
  → 下载模型
  → 构建 SM89 镜像
  → TP2/GPU residency 首次转换
  → 32K、单并发、无缓存验收
  → 128K、双并发验收
  → 工具调用验收
  → 24小时稳定性测试
  → prefix cache
  → LMCache（确有重复前缀时）
  → P2P 优化
  → DSpark 最后启用
```

任何阶段出现错误，都应退回上一个已经通过验收的配置，而不是同时调整多个参数。

## 20. 关键资料

- DeepSeek-V4-Flash-0731 官方模型页：<https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731>
- vLLM DeepSeek-V4 配方：<https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4-Flash>
- vLLM DeepSeek-V4 路线图及 SM89 说明：<https://github.com/vllm-project/vllm/issues/40902>
- vLLM-Moet：<https://github.com/iSevenDays/vLLM-Moet>
- vLLM-Moet SM89 文档：<https://github.com/iSevenDays/vLLM-Moet/blob/main/docs/ada-sm89-port.md>
- vLLM-Moet SM89 launcher：<https://github.com/iSevenDays/vLLM-Moet/blob/main/docker/serve_sm89_ds4.sh>
- 双 4090D 48GB 实践：<https://www.reddit.com/r/LocalLLaMA/comments/1v4n8wj/deepseek_v4_flash_105_ts_on_two_nvidia_4090d_48g/>
- LMCache DeepSeek-V4 配方：<https://docs.lmcache.ai/recipes/deepseek_v4_flash.html>
- LMCache Quickstart：<https://docs.lmcache.ai/getting_started/quickstart.html>
- LMCache CPU RAM 说明：<https://docs.lmcache.ai/kv_cache/cpu_ram.html>
- 社区 P2P 驱动补丁（高级、非首轮步骤）：<https://github.com/Duanyll/open-gpu-kernel-modules/tree/595.71.05-p2p-48g>

## 21. 最终推荐配置

在没有完成 P2P、LMCache 和 DSpark 回归前，建议以以下配置长期运行：

```text
TP=2
RESIDENCY=gpu
FORCE_RESIDENT=1
CUSTOM_ALL_REDUCE=0
MAXLEN=131072
NUM_SEQS=2
BATCHED_TOKENS=1024
CUDAGRAPH_SIZES=1,2,4
MTP_TOKENS=0
PREFIX_CACHING=0
SCALE_REFIT=1
UTIL=0.98
temperature=1.0
top_p=0.95
```

这不是速度最高的组合，但最适合作为双 4090 48GB、DeepSeek-V4-Flash-0731 的可诊断稳定基线。
