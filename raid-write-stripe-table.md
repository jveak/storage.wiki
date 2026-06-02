Hi Jiawei,

因為我rebuild這邊跟direct read有所交集, 所以剛想fetch你的fix過來, 不過看起來好像write stripe table仍是共用的
你的code是從r5_info取出write stripe table, 而r5_info來自raid_bdev  是raid_bdev裡唯一的struct, 所以write stripe table就仍是大家共用的了?
建議可以改成把write stripe table存在r5ch呢, r5ch就應該是每個job thread都會有

https://github.com/mxic/mxraid/commit/ec04a48813d4690bd6d65e0fd9eeb964e1498e24
<img width="636" height="472" alt="image" src="https://github.com/user-attachments/assets/a3c88b31-48c7-4e9b-a989-f1836ddc26c9" />
确认点：

stripe_id_table 已改为按 owner slot 分表：write_stripe_tables[stripe_index % write_stripe_table_count]，不是所有线程共用一个表。
表在 raid5_start() 初始化，entry 数组预分配，I/O 路径不做动态 alloc。
write 提交前记录 stripe，完成回 origin 前后通过带锁表移除，refcnt 支持同 stripe 多 write。
read miss 直接走 raid5_submit_rw_request_with_channel_locked()，不进 raid5_stripe_enter_or_queue()；read hit 正在写的 stripe 时才 spdk_thread_send_msg() 到 owner thread。
直接 read 完成路径即使调用 stripe release，也会在未持有 stripe state 时直接返回，不会卡住 queue。