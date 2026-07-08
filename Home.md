1. Performance highlights always compare with TLC RAID. TLC static or TLC dynamic decide by raid config.
2. Result Summary just show  static or dynamic echarts also. decide by raid config.

1. 进行数据收集 null device read blocksize 4k qd[1,2,4,8,16,32,64,128,256] Cores [1,2,4,8,16] 注意 core marsk 排除第一个cpu
2. 收集到的数据需要展示在web上，目前还在研究怎么展示数据
  - 第一个 固定 qd 256 在一张图上显示 cores 的表现
  - 第二个 固定 cores 显示不同QD
3. 数据展示以现在null device来进行修改。不要动到其他页面
4. 修改完成后启动8002端口供我查看 ，我根据查看的结果告诉你选哪种方案

- 原本的/root/willy_spdk/bdevperf_cont.json => 原本的/root/willy_spdk/bdevperf_8core_cont.json
- 新增: /root/willy_spdk/bdevperf_4core_cont.json,
- 最後static raid考慮是不是就先跑20% seq write就好
- /root/willy_spdk/mxraid_dynamic/build/examples/bdevperf -c /root/willy_spdk/fms_demo/test/t_SN850_dual5.json -m 0xff -j /root/willy_spdk/fms_demo/test/bdevperf_8core_cont.conf -q 32 -o 16K -w randwrite -F 1.2 -t 300 -l -r /var/tmp/spdk.sock -z
- /root/willy_spdk/fms_demo/results/20260708-163546-4c4c8dd6/dual_tier_dynamic_randwrite_full/