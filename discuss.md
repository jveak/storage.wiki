
https://app.box.com/folder/386000500112?s=jvjasx3jr9tq6fwux1kgr7gtlpg7pnfq


Specific Goal: We have confidence to finish the single device experiments (including LMCache and MLPerf benchmarks) in early June. We will dry run our FMS presentations at Theme-1 JDP meeting on 6/9. Then, we will extend our works to array/RAID levels and discuss the cluster-level benefit via Opal simulator/Scale DAT. The deadline of draft FMS slide is 7/3. 
=================================================================
To avoid confusion, the following content about MLPerf storylines are shown in black text, and LMCache storylines are highlighted in green. 



06/01 [Radu] First MLPerf benchmarks
-	I have uploaded two experimental proposals in Theme 1 / workloads ... / KV cache ... / experiments. Each experiment has a detailed overview (.md file in each experiment directory):
1.	Workload 1, uniform_kvc_reuse: a benchmark designed to capture uniform KV cache reuse across stateless (single turn) requests. 
	The input and output lengths are fixed, as well as the reuse percentage of the input (e.g., 80%). 
	The non-shared input and outputs are always persisted to storage.
	The storage capacity limits the size of the KV caches that can be stored. Once the capacity is exceeded, KV caches are evicted, leading to costly re-computation and re-writes. 
	The KV cache working set is proportional with the number of users.
2.	Workload 2, agentic_kvc_reuse: a benchmark design to capture skewed KV cache reuse for agentic workloads: 
	All requests are stateful (multi-turn) and reuse the previously recomputed KV caches. Each turn appends a fixed number of new input tokens and generates a fixed number of output tokens. 
	Similar to the previous experiment, limited KV cache storage capacity leads to evictions which in turn triggers cascading re-computation (an eviction for turn 1, leads to re-computation of all previous KV caches).
	This workload is more complex but shows skewed KV cache accesses: KV caches in early turns are “hotter” since they get reused by all LLM requests in the chain.
-	There is a first implementation of the two proposals. I have pushed the changes to a new git repository in the jdp-theme1 shared github organization: https://github.com/jdp-theme1/mlperf-kvc-fms  . Julien, KunChi, Amber, etc should already have access. We can discuss if there is a better way to share code.
-	I am uploading to Box a first set of results for the two benchmarks to give an idea of the behavior of the system and the analysis required.


Dear Matt, 
I use Claude.ai to modify MLPerf benchmark for the 懲罰機制:

Prompt: when cache missses, does the benchmark counts the additional prefill comutation and additional prefill write?

Claude.ai: The benchmark does NOT simulate the actual GPU prefill computation when a cache miss occurs. It only counts:
✓ The initial prefill write (Step 3)
✓ The additional prefill write on cache miss (Step 5)
✗ The GPU computation time to regenerate KV cache
...

To include recomputation, you'd need to add:

if location is None and not self.decode_only:
    # Add GPU prefill computation time
    prefill_compute_latency = request.context_tokens * PREFILL_TIME_PER_TOKEN
    storage_latency += prefill_compute_latency
Would you like me to add this?

Prompt-2: Yes

Claude.ai: AI-CODING...

Summary of Changes
1. config.yaml - Added prefill timing config

prefill_timing:
  none: 0.0
  fast: 0.0005      # 0.5ms/token
  realistic: 0.002  # 2ms/token
2. cli.py - Added --prefill-mode flag

--prefill-mode {none|fast|realistic}
3. benchmark.py - Added prefill computation to cache miss handler
When a cache miss occurs during decode:

Compute KV cache (context_tokens × prefill_time_per_token)
Sleep for computation time
Write recomputed KV cache to storage 

Prompt-3: When I run the code, it has a error and I ask AI to fix it, claude.ai adding a short code in config.py

Edit config.py

Adding 'prefill_timing': {
            'none': (int, float),
            'fast': (int, float),
            'realistic': (int, float),
        },



Dear Matt and Jiawei,

5/29下午IBM會議中大家同意先完成故事一，以下為Tim & Matt 會後討論的總結: 2tier tim - XWiki 

1. 在故事一中只使用一種request: 將interactive probability in config.yaml 設定為1, context length, generation_range, think time 都保持一樣(避免 context length >10K的case簡化設定) 讓decoded batch size 回復default 設定32, 進一步減少改動
2. [必要改動] Muiti-turn cache miss會因順序消費問題導致turn-1 尚未寫完turn-2就讀取導致miss(在30%/70% fill rate experiment中可看見此現象，cache hit rate 以因為capacity問題被解決而提升,但multi-turn cache hit rate仍極低), Matt will change the code to fix it 
3. [必要改動] 同樣基於LRU，優先寫入至SLC ，滿時改寫至TLC，且維持MLPerf中tier下放就不上去的原則

4. 在average throughput (token/s) 圖表中增加cache miss 懲罰機制，原公式為token/s = elapse time / total generated token, 可實驗結束後依據json file 的# cache miss的數字,並事後將公式改為  token/s = (elapse time + #cache miss * "penalty" ) / total generated token, where penalty time includes prefill computing time + additional write time, 呈現圖表為Y軸: modified token/s; X軸:#user, comparing SLC, TLC, dtSSD drives
Radu稍後會向Animesh 討論實驗細節並上傳至Box:　https://app.box.com/file/2238424969638?s=rb90r8v5x8d59nicieqgjgo4w8affg06
<img width="810" height="307" alt="image" src="https://github.com/user-attachments/assets/efd30379-e1d1-4685-b911-61418c542a44" />
Dear Matt and Jiawei,

As we discussed this morning, our goal is to prove how good dtSSD is with minimum change of MLPerf KVCache source code.

Here I would like to discuss the request-aware usage(the second story in MLPerf) with you. 

Briefly speaking, the idea of request-aware usage is putting different requests into different tiers directly to improve SLA

In the default setting of MLPerf, there are three types of requests: INTERACTIVE, RESPONSIVE, and BATCH with probability distribution 15%/35%/50%.

because the priority starvation in MLPerf benchmark, the completed request are all interactive and no any responsive and batch cases when #user = 1.

We can increase #user to have a portion of other cases, but the ratio is still very hard to control

e.g., in Matt's json file with #user=200 the probability distribution is 85%/12%/4%  (far from default setting 15%/35%/50%.)

<img width="466" height="125" alt="image" src="https://github.com/user-attachments/assets/31ba2be5-b715-4019-b201-38fff61d4f15" />
<img width="258" height="220" alt="image" src="https://github.com/user-attachments/assets/3ebdfc71-08f3-424d-a1c4-ff6311843612" />
As a result, I think we don't need three types of requests  to show the advantages of  two tier drive
just to have two requests (interactive and batch) by change both interactive_probability and responsive_threshold,
<img width="810" height="307" alt="image" src="https://github.com/user-attachments/assets/0bc34993-cb60-4f86-8e7b-07e03d03c85d" />
However, as the discussion  this afternoon with IBM team, they suggest focusing on the first story in MLPerf, then we talk about the second one. 

I think that is not a bad idea, and from now on we won't change decode batch size from 32 to 1024 anymore to avoid the repeated read. 

In other words, we don't change anything in the MLPerf Benchmark, the only change is the following request type:

We can have similar result by adjusting the interactive request to:
1. context length:16384-32768
2. generated token: 128-256 (or maybe smaller)

and only having one request type for the first story (no responsive and batch)

Radu and we will setup the experiment details later on, and we will focus on it next week. and let's discuss the experiment setup formally next Monday.



