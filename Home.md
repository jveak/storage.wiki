针对 KVCache offload 的 storage 部分新增 cache 层：

新增参数 --storage-cache-dir，用于指定 storage-cache 层路径。
原 --cache-dir 保留，作为 disk/storage 层路径。
根据 JOB/QoS 类型选择 offload 目标：
interactive / responsive -> storage-cache 层
batch / 未指定 -> disk/storage 层
每个 cache entry 记录自身 job_type，后续 demote/offload 时按该 entry 的 JOB 类型选择目标，避免不同 JOB 类型互相污染路径。
结果统计新增：
storage_cache_path
disk_path
storage_cache_entries
disk_entries
offloads_storage_cache
offloads_disk
