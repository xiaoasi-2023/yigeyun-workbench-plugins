# 智能排产 0.1.12

2026-12-17 发布，适用于 Harness `>=0.2.2-rc.5 <0.3.0`。

原料判断沿用 ERP 原生预估表的“满足／不足”。满足项继续；不足项按已确认方案备料或等待。接口单位提示、需求与库存比较及独立换算不覆盖原生评估。下发前重新读取原生预估，报错或计划、数量、仓库变化时暂停。

继续原任务时复用已保存的产品计划和备料，避免重复建单。在「插件 · 技能 → 智能排产」检查更新，升级到 0.1.12 后完全退出并重开工作台，继续原来的任务。只需更新此独立插件，无需重装桌面或部署 ERP、MCP、工具后台及数据库。新版工作台从 OSS 下载，GitHub 保留相同发行副本。

安装包为 `yigeyun-smart-scheduling-0.1.12.tgz`，大小 93926 字节，SHA-256 为 `da13d934d1e0a5a2da7804bb0a4d4ee817ca0cd5c13680b12c935b4271575af7`。 [GitHub Release](https://github.com/xiaoasi-2023/yigeyun-workbench-plugins/releases/tag/smart-scheduling-v0.1.12)
