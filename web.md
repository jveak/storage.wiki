<img width="1822" height="999" alt="image" src="https://github.com/user-attachments/assets/dd3a7b61-c6c3-44cb-8ae9-03b47c535c65" />
Test enviroment:
IP: 172.17.236.204 AMD server
All my scripts and results are in this server

Test Single dualtier's performance tier ssd by fio
<img width="729" height="418" alt="image" src="https://github.com/user-attachments/assets/d20e0687-19e2-45af-9449-092f868d603a" />

Description: Analysis single performance tier performance
Test tool: FIO (/root/fio/)
Fio scripts: (/root/fio/randwrite_SN850_precon.fio)
<img width="265" height="428" alt="image" src="https://github.com/user-attachments/assets/96fb37b1-0666-40ee-a2ec-f19e4e619ad8" />

Result file: Then we can get the log file of single job
Ex: 
Pasre file: (/root/fio/tools/fio_iops_plot.py) 
<img width="684" height="253" alt="image" src="https://github.com/user-attachments/assets/a1396fd9-34bc-46cb-b836-5551b2e7ddf3" />

Command: 
I use 8 cores (jobs), and 20 seconds per point
<img width="641" height="24" alt="image" src="https://github.com/user-attachments/assets/0a469e2c-9893-4c9b-8da2-54adddac36bc" />
The path is the output log file
Dualtier performance analysis
There are three types of disks

Dual tier AFA
All capacity SSD
All performance SSD
Two types of RAID

Dynamic raid5
Static raid5
Bdevperf config can rectify:

chunk size: 4K, 1M
skew value(F): 0(no skew), 0.7, 0.9, 1.2
Test the performance by the bdevperf

Script:
Dynamic raid5: /root/willy_spdk/run_bdevperf_for_block_with_latency.py
Static raid5: /root/willy_spdk/run_bdevperf_for_block_with_latency_static.py
上述的兩者差別:
according的SPDK library不同
dynamic跑FSW, static跑RMW
Command line:
python3 run_bdevperf_for_block_with_latency.py -o "output_file_dir" -d disk number -c "spdk json config file" -a SPDK -cz chunk_size -sk skew value
-o: 填上想要輸出的資料夾名稱
-d: 總共有幾個碟，目前的測試是4+1，所以d就寫5
-c: 這個很重要，根據你想測試的config有不同: 目前是4+1的RAID5
Dual tier AFA
chunk size=4K: /root/willy_spdk_mxraid_dynamic/t_SN850_dual5.json
chunk size=1M: /root/willy_spdk_mxraid_dynamic/t_SN850_dual5_cz1024.json
All capacity SSD
chunk size=4K: /root/willy_spdk_mxraid_dynamic/t_SN850_dual5_all_tlc.json
chunk size=1M: /root/willy_spdk_mxraid_dynamic/t_SN850_dual5_all_tlc_cz1024.json
All performance SSD
chunk size=4K: /root/willy_spdk_mxraid_dynamic/t_SN850_dual5_all_slc.json
chunk size=1M: /root/willy_spdk_mxraid_dynamic/t_SN850_dual5_all_slc_cz1024.json
-a: 先設置SPDK就好
-cz: 現在只有兩種
chunk size=4K: -c 4
chunk size=1M: -c 1024
-sk: 可以改zipf的F值
no skew: -sk 0
其他只要sk != 1, 數字愈大愈skew
目前會設置: 0.7, 0.9, 1.2
輸出的資料夾就包含:
<img width="524" height="180" alt="image" src="https://github.com/user-attachments/assets/60e91fe3-01db-493e-ab27-c4fb1b789d77" />

iostat.log: 預設每一秒每層bdev的performance和latency
lat_data.json:紀錄latency profile用的
spdk_monitor.json: busy ticks, cpu frequency之類的，但做圖不會用到這個
spdk_monitor2.json: 每個nvme disk read/write的io數量
其他就一些terminal log...
Performance analysis:
根據上述的腳本，調整然後跑出三種SSD type的數據後:

Dual tier AFA
All capacity SSD
All performance SSD
可以透過/root/willy_spdk/parse_iostat.py 腳本來產圖

<img width="502" height="350" alt="image" src="https://github.com/user-attachments/assets/8c33c06a-8312-4f84-8231-48c69fc87d71" />

Input dictionary:

<img width="1017" height="193" alt="image" src="https://github.com/user-attachments/assets/a9290d05-5c84-44d1-875e-7fc27831136f" />
最多可以同時打印五張圖，因為輸出只要三條線。所以file_dir 4 5 是變成空""
他會自動到資料夾去把iostat.log的數據讀出來
Config and workname setup
<img width="1008" height="263" alt="image" src="https://github.com/user-attachments/assets/d7f16050-8495-4d27-b8d5-3900b32974a7" />
這邊根據runtime: 因為上面的腳本都跑10mins
sameple: 5/60就是每5秒做一次average window
wkld:基本上都是randwrite
iodepth: 32
bs: 這個就要根據Workload:
chunk size: 有4K, 1024K兩種
FSW: chunk size * (num device -1)
RMS: chunk size
EX: FSW  (4+1)顆碟 chunk size=4K => 所以bs = 4*4 = 16
num_ssd: number of ssd
jobs: 幾個core就寫幾個
上面這些config根據bdevperf 腳本來調整
workload_name: 輸出的線要教的名稱，如果固定止吐這三種線，那就不用動了
Command line:
<img width="534" height="113" alt="image" src="https://github.com/user-attachments/assets/3f503b90-76f2-4c60-9f78-7e60f10d0e8c" />
<img width="338" height="38" alt="image" src="https://github.com/user-attachments/assets/0e96a363-e769-4541-a8ee-fbc17b02d538" />

-d: 選要輸出bandwidth還是iops
-rt: 三種raid type可以選
-st: 從第幾秒開始打印，可以濾掉前面不好的數據
Latency profile analysis
<img width="610" height="425" alt="image" src="https://github.com/user-attachments/assets/4ae86f40-853f-445f-a431-f155d2f3f1f1" />

基本上可以一次畫三張圖，目前預設就是三種disk，依序是dual tier => all tlc => all slc

script dictionary: /root_willy_spdk/draw_latency_bdev_perf.py

Input dictionary: 一樣可以選擇輸入三種的資料，若只要一種或兩種就讓位址為空""
<img width="991" height="129" alt="image" src="https://github.com/user-attachments/assets/e1bf8419-27d4-4d45-99fc-9b615d132870" />
workload:
<img width="229" height="33" alt="image" src="https://github.com/user-attachments/assets/f1273082-baae-430c-97d1-9f511e0c8693" />
output flag:
<img width="321" height="45" alt="image" src="https://github.com/user-attachments/assets/1fc9ef7d-4c67-4c49-b1c6-5499f4f2db80" />我會根據目前這個workload是dynamic/static和skew的不同來打，目前是要手改，之後說不定可以用command line輸入
Other configure:
<img width="515" height="170" alt="image" src="https://github.com/user-attachments/assets/b543b312-ab08-4d42-afe6-dd05042c7136" />
Run command:

<img width="329" height="38" alt="image" src="https://github.com/user-attachments/assets/054ec35e-e09b-42a3-982a-5c55b000e495" />
這樣就可以了
IO profile in each disks
<img width="355" height="353" alt="image" src="https://github.com/user-attachments/assets/5ea53951-5295-4f10-8fff-24bcea85e0a3" />

這個目前做的比較陽春:

把這三個的spdk_monitor2.json的path依序打在後面

<img width="1056" height="90" alt="image" src="https://github.com/user-attachments/assets/9bc2795e-7bb6-4be5-a839-d700b159348e" />
python3 parse_spdk_monitor.py (dual tier spdk_monitor2.json) (all capacity spdk_monitor2.json) (all performance spdk_monitor2.json)