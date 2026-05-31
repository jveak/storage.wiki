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
