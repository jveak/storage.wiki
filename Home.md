# 本周调整报告

日期：2026-06-26
项目：SPDK RAID5 / DTRAID Demo Web

## 1. 总览

本周主要完成了远端测试前处理、实时性能采集、默认结果缓存、批量默认性能脚本、Web UI 交互，以及 Story PPT 轮播改造。整体目标是让 Demo Web 更接近可演示、可恢复、可自动化采集默认性能值的状态。

本周未由本次开发流程发起新的性能测试；主要工作集中在脚本、后台逻辑、页面交互和数据持久化机制。

## 2. 测试执行与磁盘处理

- 增加远端测试前 XTR NVMe format 流程。
- 后台会从当前选中的 bdevperf JSON 中解析 `bdev_nvme_attach_controller`，只处理 controller name 以 `xtr` 开头的 PCIe 设备。
- 支持将 `47:00.0` 这类 BDF 自动规范化为 `0000:47:00.0`。
- 远端 format 流程顺序为：
  - `setup.sh reset`
  - 从 `/sys/bus/pci/devices/<bdf>/nvme/...` 解析 kernel namespace
  - 执行 `nvme format /dev/nvme*n1 --ses=1 -f`
  - 再执行 `setup.sh`
- 如果当前配置没有 XTR 设备，会记录日志并跳过 format。
- 如果 clean script 缺失，则使用 config-based XTR format 作为 clean fallback，避免同 disk kind 连续测试时因为 reserved clean script 缺失而无法清理。
- dry-run 模式会跳过 reset/format/setup，只记录跳过信息。

## 3. 性能采集与实时刷新

- 移除了 bdevperf 命令中的 `-S 10`，避免 bdevperf live report 对性能造成影响。
- 改为通过 SPDK `scripts/iostat.py` 每 1 秒采样。
- 测试脚本每累计 10 个 `dtraid` 样本后计算平均值，并输出 `LIVE_METRIC`。
- Web runner 会消费 `LIVE_METRIC`，更新 job result。
- 前端仍每 1 秒轮询 job 状态，但图表数据按 iostat 每 10 秒新增一次点。

## 4. Zipfian 参数与结果缓存

- Zipfian distribution 改为新的显示与参数映射：
  - `no_skew` -> `-F 0.0`
  - `20/60` -> `-F 0.7`
  - `20/80` -> `-F 0.9`
  - `20/95` -> `-F 1.2`
- 后台 result cache 已改为按 `workload` 和 `skew` 区分，避免不同 skew 的结果互相覆盖。
- 已检查当前 cache：
  - 每个 entry 都包含 `config.skew`
  - 每个 entry 都包含 `latency_percentiles`
- 新增系统默认结果快照：
  - `app/data/demo_results/default_result.json`
  - `app/data/demo_results/default_results.json`
- 新增 reset 逻辑：页面点击 Reset Results 后，会将 default cache 恢复到 latest cache。

## 5. 默认性能矩阵脚本

- 新增 `scripts/run_default_performance_matrix.py`。
- 默认矩阵为 72 项：
  - disk count：`5`
  - IO pattern：`rmw`, `rcw`, `fsw`
  - skew：`0.0`, `0.7`, `0.9`, `1.2`
  - disk kind：`all_performance`, `all_capacity`, `dual_tier`
  - RAID mode：`static`, `dynamic`
- 脚本直接走底层 runner 流程，不依赖 Web API。
- 支持：
  - `--dry-run`
  - `--resume`
  - `--continue-on-error`
  - `--batch-id`
  - `--summary`
- 脚本全部测试成功后，会自动将当次生成的 `latest_result(s)` 持久化为新的系统 default result cache。
- 如果任一测试失败，即使使用 `--continue-on-error` 跑完，也不会更新系统默认值。

## 6. Web UI 调整

- Dashboard 增加 Reset Results 按钮，用于恢复系统默认数据。
- Dashboard 增加 Stop Test 按钮，用于停止当前运行中的测试。
- Stop Test 后端会记录 cancel request，并终止当前 subprocess 的进程组，避免只杀 shell 不杀 bdevperf。
- job 新增 `cancelled` 终态，前端轮询会将其作为完成状态处理。
- Header 区域改为鼠标移动到顶部时出现，默认收起，减少演示时遮挡。
- Story 页面改为图片轮播，不再使用原来的文字 slide。
- Story 轮播新增：
  - 点击 PPT 画面暂停
  - 再次点击恢复播放
  - 白色背景，与 PPT 一致
  - 移除左上角 `Story / SPDK RAID5 Demo Flow`
  - 轮播画面整体居中

## 7. PPT 转图片与 Story 资源

- 新增 `scripts/pptx_to_story_images.py`。
- 默认输入：
  - `/root/kcc/_s_2026-FMS_DTRAID_Draft_v3.pptx`
- 默认输出：
  - `app/static/story_slides/`
- 脚本会生成：
  - `slide-001.png` 到 `slide-012.png`
  - `slides.json`
- 已安装缺失工具：
  - `libreoffice-impress`
  - 使用已有 `pdftoppm`
- 已成功将 Demo PPT 生成 12 张轮播图片。

## 8. 服务与仓库状态

- 当前目录已初始化 Git 仓库。
- 已完成初始提交：
  - `8e454ca Initial commit`
- 后续 Story 轮播点击暂停/白底/居中等调整目前仍是未提交修改。
- `.gitignore` 已忽略运行产物，例如：
  - `uvicorn.log`
  - `uvicorn.pid`
  - `runs/`
  - `latest_result(s)` 和 `run_state.json`
- default result cache 已纳入版本控制，用于系统默认恢复。

## 9. 验证情况

已执行过的检查包括：

- Python 编译检查：
  - `app/baseline.py`
  - `app/main.py`
  - `app/runner.py`
  - `scripts/run_default_performance_matrix.py`
  - `scripts/pptx_to_story_images.py`
- 前端 JS 语法检查：
  - `node --check app/static/app.js`
- PPT 转图片脚本实际转换成功，输出 12 张 PNG。
- Web 静态资源已确认能访问 Story slide 图片。
- `/api/health` 曾确认返回正常。

## 10. 注意事项与后续建议

- 若服务尚未重启，后端新增 API 和部分 JS/CSS 更新需要重启或刷新缓存后才会完全生效。
- `run_default_performance_matrix.py` 会执行真实测试，后续运行前应确认设备状态、XTR format 风险和测试窗口。
- Stop Test 可以终止当前 Web runner 管理的 job；如果服务重启后只剩历史 running job 文件，则无法可靠停止旧进程。
- 建议下一步将当前未提交的 Story UI 调整提交到 Git。