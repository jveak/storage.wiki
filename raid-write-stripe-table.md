Hi Jiawei,

因為我rebuild這邊跟direct read有所交集, 所以剛想fetch你的fix過來, 不過看起來好像write stripe table仍是共用的
你的code是從r5_info取出write stripe table, 而r5_info來自raid_bdev  是raid_bdev裡唯一的struct, 所以write stripe table就仍是大家共用的了?
建議可以改成把write stripe table存在r5ch呢, r5ch就應該是每個job thread都會有

https://github.com/mxic/mxraid/commit/ec04a48813d4690bd6d65e0fd9eeb964e1498e24
<img width="636" height="472" alt="image" src="https://github.com/user-attachments/assets/a3c88b31-48c7-4e9b-a989-f1836ddc26c9" />
