狀況一：restore 實體 NVMe 失敗
原因：load_config() 有 race condition

spdk.py : 436-463 的 load_config：


for item in list(config_items):
    if item.get("method") not in current:
        continue
    client.call(item["method"], item.get("params", {}))   # 同一輪迴圈
    config_items.remove(item)
bdev_nvme_attach_controller（重新掛載 Pd0/Pd1/Pd2）和 bdev_raid_create 在同一輪 while loop 裡依序呼叫。問題是：bdev_nvme_attach_controller 只是將 NVMe 初始化排入 SPDK 事件佇列就回傳成功，NVMe namespace bdev（Pd0n1）實際上可能還沒就緒，馬上執行 bdev_raid_create 就找不到 Pd0n1，報錯退出。

正常流程（create pd → 等待 → create dg）之間有自然的時間差，所以不會碰到這個問題。

結論：真實情境。 任何使用 restore 恢復 physical NVMe config 的流程都會碰到，是 load_config 的設計缺陷。



狀況 二：export iscsi 用 127.0.0.1 失敗
原因：CLI 預設值與 OPERATIONS.md 指令不一致

cli.py : 170：


p.add_argument("--traddr", default="0.0.0.0", ...)
malloc test（test 12）用 0.0.0.0（CLI 預設值）→ PASS
physical NVMe test（test 14）按 OPERATIONS.md 12.2 用 127.0.0.1 → FAIL
SPDK iSCSI 的 iscsi_create_portal_group 是否支援 127.0.0.1 綁定需要驗證，但重點是：OPERATIONS.md 寫的是 127.0.0.1，照著做就失敗，不管原因是 SPDK 限制還是 MD 文件寫錯，都是需要修正的問題。

結論：真實情境。 任何使用者照著 OPERATIONS.md section 12.2 敲指令都會碰到。




狀況 三：create dg --superblock 在刪除 journal DG 後失敗
原因：delete dg 不清除 base bdev 上的 superblock

根據 OPERATIONS.md：

--journal 会自动启用 superblock=true 和 parity_cache=true

流程：

create dg raid5_nvme_journal_test --journal → SPDK 在 Pd0n1/Pd1n1/Pd2n1 寫入 superblock
delete dg raid5_nvme_journal_test → SPDK 刪除 RAID bdev，但 superblock 留在磁碟上
create dg raid5_nvme_flags_test --superblock → SPDK 看到磁碟上已有 superblock，無法建立新的 → 失敗
確認根據：test 14 中 create dg raid5_nvme_test（無 superblock flag）和 create dg raid5f_nvme_test（無 superblock flag）都 PASS，表示 SPDK 預設 superblock=false，磁碟是乾淨的。只有 --journal 強制寫入 superblock，導致後續 --superblock flag DG 失敗。

結論：真實情境。 任何使用者建立一個有 journal 的 RAID、刪掉後想用同一批磁碟建立另一個 superblock DG，都會碰到這個問題，根本原因是 bdev_raid_delete 沒有清除磁碟上的 superbloc
[test.zip](https://github.com/user-attachments/files/28825488/test.zip)
k。
