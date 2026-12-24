# 智能报价 0.1.21

修复生成报价时被短暂弹窗遮罩阻断的问题，自动等待就绪后继续；匹配、导入和保存进度连续显示，持续遮挡时保留草稿并提示继续方式，未核实提交仍防止重复保存。建议同时更新桌面0.2.2-rc.12，获得完整图片工具准入修复。

Wait for temporary overlays before quotation generation and keep matching, import and save progress active through completion. Retain blocked drafts with a clear continuation step and prevent duplicate saves while outcomes remain uncertain. Update Desktop to 0.2.2-rc.12 as well for the complete image-tool policy fix.

- 短暂遮罩退场后继续生成，沿用原草稿和已确认的导入。
- 匹配、导入和保存进度连续显示；持续受阻时提示处理右栏弹窗后继续。
- 已发出请求但结果未确认时继续防止重复保存，不擅自关闭其他窗口或绕过 ERP 校验。

建议同时升级桌面 0.2.2-rc.12，获得图片工具准入和默认技能发现配置修复。报价保存修复兼容现有 rc.11 原生基座，不需要部署新的 ERP、Python MCP、工具后台或数据库。

独立包加载通过，9 个运行 JS 与已测构建逐字节一致；源码、自动化回归和客户实店验收分别记录。

文件：yigeyun-smart-quotation-0.1.21.tgz
大小：427346 字节
SHA-256：e0017a0dc45a893b84d7d574777915d4e646ea9bc2b09797f102c9ec88d2c0e1
源码关联：31ee48929050d5b03fdf174e48ec2d1d5fd3ee18
