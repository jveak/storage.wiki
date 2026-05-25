针对 KVCache offload 的 storage 部分新增 cache 层：

新增参数 --storage-cache-dir，用于指定 storage-cache 层路径。
原 --cache-dir 保留，作为 disk/storage 层路径。
根据 JOB/QoS 类型选择 offload 目标：
interactive / responsive -> storage-cache 层
batch / 未指定 -> disk/storage 层
每个 cache entry 记录自身 job_type，后续 demote/offload 时按该 entry 的 JOB 类型选择目标，避免不同 JOB 类型互相污染路径。
结果统计新增：
storage_cache_patha
disk_path
storage_cache_entries
disk_entries
offloads_storage_cache
offloads_disk
# mxraidctl 部门演示方案

本文档用于部门内部完整演示 `mxraidctl` 的功能边界、典型操作流程和验证方式。默认演示目录为 `/root/spdk_0514`，默认 RPC socket 为 `/var/tmp/spdk.sock`。

## 演示目标

- 展示 `mxraidctl` 对 SPDK target 的管理入口：service、setup、scan、list、describe。
- 展示物理 NVMe 的单盘绑定、attach 为 PD、detach 和 reset。
- 展示 malloc/null/zero 测试 bdev 的创建、查询和删除。
- 展示 RAID5/RAID5F drive group 创建、journal/superblock/parity_cache 参数、保存配置。
- 展示 spare disk 登记、RAID 降级、spare 激活、rebuild 完成。
- 展示 ublk、NVMe-oF TCP、iSCSI 三种导出和取消导出。
- 展示 save/restore 的配置备份和恢复路径。

## 安全边界

- 系统盘 `/dev/nvme2n1`，BDF `0000:04:00.0`，禁止 bind、create pd、写测试或格式化。
- 物理盘演示只使用未挂载的非系统盘，例如 `0000:02:00.0`、`0000:09:00.0`、`0000:03:00.0`。
- 破坏性读写只在 malloc RAID 上进行；物理 NVMe 演示只做 bind、attach、list、detach、reset。
- `null` 和 `zero` 只用于命令流程展示，不用于 rebuild 数据正确性验证。

## 演示准备

```bash
cd /root/spdk_0514

CLI=mxraidctl/bin/mxraidctl
SOCK=/var/tmp/spdk.sock
STATE=/tmp/mxraid-demo-state.json

rm -f "$STATE"
```

确认系统盘和非系统盘：

```bash
nvme list
findmnt -rn -o SOURCE,TARGET,FSTYPE | grep nvme || true
for d in 0000:02:00.0 0000:03:00.0 0000:04:00.0 0000:09:00.0; do
  printf '%s ' "$d"
  readlink "/sys/bus/pci/devices/$d/driver" 2>/dev/null | xargs -r basename || echo no_driver
done
```

## 1. 基础入口和扫描

```bash
$CLI --help
$CLI version
$CLI scan
$CLI list all
```

说明：

- `scan` 同时展示主机 NVMe 和 SPDK bdev。
- 如果 SPDK target 未启动，`scan` 会展示 host NVMe，并显示 SPDK 连接错误。

## 2. Service 管理

```bash
$CLI service start
$CLI service status
$CLI version
```

确认 socket：

```bash
test -S "$SOCK" && echo "SPDK socket ready"
```

停止时恢复绑定：

```bash
$CLI service stop
```

演示时如果要继续执行后续功能，先保持 service running。

## 3. 单盘 setup 和物理 PD

只对非系统盘执行：

```bash
$CLI setup status 0000:02:00.0
$CLI create pd --name DemoPd0 --traddr 0000:02:00.0 --no-setup
$CLI list pd
$CLI describe pd DemoPd0n1
$CLI delete pd DemoPd0
$CLI setup reset 0000:02:00.0
```

说明：

- service start 已经按 `/etc/mxraid/mxraid.env` 绑定指定 NVMe 时，`create pd` 使用 `--no-setup`。
- 如果未提前绑定，可去掉 `--no-setup`，`create pd` 会对指定单盘执行 setup。

## 4. malloc/null/zero 测试 bdev

```bash
$CLI --state-file "$STATE" create malloc --name DemoM0 --size-mb 64 --block-size 512
$CLI --state-file "$STATE" create malloc --name DemoM1 --size-mb 64 --block-size 512
$CLI --state-file "$STATE" create malloc --name DemoM2 --size-mb 64 --block-size 512
$CLI --state-file "$STATE" create malloc --name DemoSpare --size-mb 64 --block-size 512
$CLI --state-file "$STATE" create null --name DemoNull --size-mb 16 --block-size 512
$CLI --state-file "$STATE" create zero --name DemoZero --size-mb 16 --block-size 512

$CLI --state-file "$STATE" list bdev
$CLI --state-file "$STATE" describe bdev DemoM0
```

## 5. RAID5 和参数展示

```bash
$CLI --state-file "$STATE" create dg \
  --name demo_raid5 \
  --level 5 \
  --strip-size-kb 64 \
  --base-bdevs DemoM0,DemoM1,DemoM2

$CLI --state-file "$STATE" list dg
$CLI --state-file "$STATE" describe dg demo_raid5
```

journal/superblock/parity_cache 参数演示：

```bash
$CLI --state-file "$STATE" create malloc --name DemoJ0 --size-mb 64 --block-size 512
$CLI --state-file "$STATE" create malloc --name DemoJ1 --size-mb 64 --block-size 512
$CLI --state-file "$STATE" create malloc --name DemoJ2 --size-mb 64 --block-size 512

$CLI --state-file "$STATE" create dg \
  --name demo_journal \
  --level 5 \
  --strip-size-kb 4 \
  --base-bdevs DemoJ0,DemoJ1,DemoJ2 \
  --journal

$CLI --state-file "$STATE" list dg
$CLI --state-file "$STATE" delete dg demo_journal
$CLI --state-file "$STATE" delete malloc DemoJ0
$CLI --state-file "$STATE" delete malloc DemoJ1
$CLI --state-file "$STATE" delete malloc DemoJ2
```

### 从 superblock 自动装配（可选）

该段会向持久 base bdev 写入 RAID superblock，只在确认测试盘可覆盖时演示。流程是先创建带 superblock 的 RAID，随后不删除 RAID 直接重启 SPDK，再重新 attach 同名 base bdev，最后让系统读取 superblock 自动装配：

```bash
$CLI --state-file "$STATE" create pd --name Pd0 --traddr 0000:02:00.0 --no-setup
$CLI --state-file "$STATE" create pd --name Pd1 --traddr 0000:09:00.0 --no-setup
$CLI --state-file "$STATE" create pd --name Pd2 --traddr 0000:03:00.0 --no-setup

$CLI --state-file "$STATE" create dg \
  --name demo_sb_nvme \
  --level 5 \
  --strip-size-kb 64 \
  --base-bdevs Pd0n1,Pd1n1,Pd2n1 \
  --journal

$CLI service stop
$CLI service start

$CLI --state-file "$STATE" create pd --name Pd0 --traddr 0000:02:00.0 --no-setup
$CLI --state-file "$STATE" create pd --name Pd1 --traddr 0000:09:00.0 --no-setup
$CLI --state-file "$STATE" create pd --name Pd2 --traddr 0000:03:00.0 --no-setup
$CLI --state-file "$STATE" create dg --from-superblock --base-bdevs Pd0n1,Pd1n1,Pd2n1
$CLI --state-file "$STATE" describe dg demo_sb_nvme
```

当前 `172.15.4.88` 上 `0000:03:00.0` 在 SPDK 读取 LBA 0 时返回 `INTERNAL DEVICE ERROR`，不建议把这段作为现场必跑项；换一组三块健康测试盘后再演示。

## 6. Spare 激活和 rebuild

```bash
$CLI --state-file "$STATE" spare add DemoSpare --dg demo_raid5
$CLI --state-file "$STATE" list spare

scripts/rpc.py -s "$SOCK" bdev_raid_remove_base_bdev DemoM1
$CLI --state-file "$STATE" list dg

$CLI --state-file "$STATE" spare activate DemoSpare \
  --dg demo_raid5 \
  --wait \
  --timeout 300

$CLI --state-file "$STATE" list dg
$CLI --state-file "$STATE" list spare
```

期望：

- 降级后 `members` 显示 `2/2/3`，`base_bdevs` 中出现 `slot1:missing`。
- 激活后 `members` 恢复 `3/3/3`，`DemoSpare` 成为 RAID 成员。

## 7. 导出和取消导出

ublk：

```bash
$CLI --state-file "$STATE" export ublk demo_raid5 --ublk-id 11 --num-queues 1 --queue-depth 64
blockdev --getsize64 /dev/ublkb11
dd if=/dev/ublkb11 of=/dev/null bs=4096 count=1 status=none
dd if=/dev/zero of=/dev/ublkb11 bs=4096 count=4 conv=fsync status=none
$CLI --state-file "$STATE" list export
$CLI --state-file "$STATE" unexport ublk --ublk-id 11
```

NVMe-oF TCP：

```bash
$CLI --state-file "$STATE" export nvmeof demo_raid5 \
  --traddr 127.0.0.1 \
  --trsvcid 4421 \
  --nqn nqn.2026-05.io.mxraid:demo_raid5

$CLI --state-file "$STATE" list export
$CLI --state-file "$STATE" unexport nvmeof \
  --nqn nqn.2026-05.io.mxraid:demo_raid5 \
  --trtype tcp \
  --traddr 127.0.0.1 \
  --trsvcid 4421
```

iSCSI：

```bash
$CLI --state-file "$STATE" export iscsi demo_raid5 \
  --target-name demo-raid5 \
  --traddr 127.0.0.1 \
  --trsvcid 3260 \
  --pg-tag 11 \
  --ig-tag 11 \
  --queue-depth 64

$CLI --state-file "$STATE" list export
scripts/rpc.py -s "$SOCK" iscsi_get_target_nodes
$CLI --state-file "$STATE" unexport iscsi \
  --target-name demo-raid5 \
  --pg-tag 11 \
  --ig-tag 11 \
  --cleanup-groups
```

iSCSI target 短名称会由 SPDK 补成完整 IQN，例如 `demo-raid5` 会显示为 `iqn.2016-06.io.spdk:demo-raid5`。名称中不要使用下划线。

## 8. Save/restore

用一个独立 null bdev 验证恢复流程：

```bash
$CLI --state-file "$STATE" create null --name RestoreNull --size-mb 8 --block-size 512
$CLI --state-file "$STATE" save --subsystems bdev --output /tmp/mxraid-demo-restore.json
$CLI --state-file "$STATE" delete null RestoreNull
$CLI --state-file "$STATE" restore --input /tmp/mxraid-demo-restore.json
$CLI --state-file "$STATE" describe bdev RestoreNull
$CLI --state-file "$STATE" delete null RestoreNull
```

如果 restore 输出 `skipped_startup_methods`，表示配置中包含 SPDK 启动阶段 option RPC，当前 target 已经运行，mxraidctl 已跳过这些非资源创建项。

## 9. 清理

```bash
$CLI --state-file "$STATE" unexport ublk --ublk-id 11 || true
$CLI --state-file "$STATE" unexport nvmeof --nqn nqn.2026-05.io.mxraid:demo_raid5 || true
$CLI --state-file "$STATE" unexport iscsi --target-name demo-raid5 --pg-tag 11 --ig-tag 11 --cleanup-groups || true

$CLI --state-file "$STATE" delete dg demo_raid5 || true
$CLI --state-file "$STATE" delete spare DemoSpare --force || true

for b in DemoM0 DemoM1 DemoM2 DemoSpare DemoNull DemoZero RestoreNull; do
  $CLI --state-file "$STATE" delete malloc "$b" 2>/dev/null || true
  $CLI --state-file "$STATE" delete null "$b" 2>/dev/null || true
  $CLI --state-file "$STATE" delete zero "$b" 2>/dev/null || true
done
```

确认没有残留：

```bash
$CLI list bdev
$CLI list dg
$CLI list export
ls -l /dev/ublkb11 /dev/ublkc11 2>/dev/null || echo "ublk removed"
```

最后停止服务并删除临时文件：

```bash
rm -f "$STATE" /tmp/mxraid-demo-restore.json
$CLI service stop
```

## 10. 本次验证结果

验证时间：2026-05-25，主机：`root@172.15.4.88:/root/spdk_0514`。

已通过：

- `scan`、`version`、`service start/status/stop`。
- 单盘 `setup status`、`create pd --no-setup`、`list/describe/delete pd`。
- `malloc/null/zero` 创建、列表、描述、删除。
- RAID5 创建，`--journal` 自动开启 `superblock` 和 `parity_cache`。
- `save/restore`，运行期 restore 会跳过启动阶段 option RPC 并输出 `skipped_startup_methods`。
- spare 注册、模拟缺盘、激活、等待 rebuild，RAID 恢复 `3/3/3`。
- ublk 导出后 `/dev/ublkb11` 读写验证。
- NVMe-oF TCP 导出和取消导出。
- iSCSI 导出和取消导出，短名称 `demo-raid5` 被解析为 `iqn.2016-06.io.spdk:demo-raid5`。

未作为主流程必跑：

- `create dg --from-superblock`。AIO 文件 bdev 不触发 RAID superblock 自动装配；当前物理测试盘 `0000:03:00.0` 有 SPDK 读错误。该功能命令已保留在可选段，需更换健康持久测试盘后演示。
[DEMO_PLAN.md](https://github.com/user-attachments/files/28211060/DEMO_PLAN.md)
[OPERATIONS.md](https://github.com/user-attachments/files/28211064/OPERATIONS.md)
