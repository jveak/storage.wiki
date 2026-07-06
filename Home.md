以下是null bdev的測試設定:
4K random Read: 113.087 M IOPS, 16 cores => 18.85MIOPs per core
4K random Write: 9.928 M IOPs, 16 cores => 0.63 M IOPS/core
順便給你測試設定 static raid5 SW stack (/root/willy_spdk/mxraid_static/), no dual tier, 4+1 null bdev raid5:/root/willy_spdk/mxraid_static/t_null_5.json
core=16, iodepth=64
bdevperf cmd: 
/root/willy_spdk/mxraid_static/build/examples/bdevperf -c /root/willy_spdk/mxraid_static/t_null_5.json -m 0x1fffe -C -q 64 -o 4K -w randwrite/randread -t 60