
  本周工作总结

  - 完善 demo 默认数据、skew 控制、测试时长选择、chunk size 配置和 API matrix 默认结果更新。
  - 对齐 MXRAID5/bdevperf 测试脚本到 PDF 流程，增强 shutdown/signal 处理。
  - 修复 result cache 对 chunk-size-only 结果的匹配问题。
  - 改进远端结果解析：保留 raw chart samples、解析 flash ops、支持 SPDK latency histogram，修复 LAT 曲线都一样的问题。
  - 实时数据侧改为 1 秒 iostat 采样，并增加 5 秒滑动平均，让实时图表更接近测试完成后的平滑效果。
  - 打包 ECharts 到本地，支持离线使用。
  - 最新改动：System Arch 现在由运行时 /root/willy_spdk/fms_demo/test/*.json 决定，不再被仓库模板配置误导。


Improved result parsing and visualization.
Enhanced real-time monitoring accuracy.
Added offline dashboard support.
- Installed SaltStack clients on existing System Network VMs
- 调试chunyao使用SZ的环境做波形分析,done
- 解决yingbo使用HQ CAD 提供的Server登陆异常的问题，done
- Supported Chunyao with waveform analysis using the SZ environment.
- Resolved Yingbo's HQ CAD server login issue.