# 智能排产 0.1.13

2026-12-17 发布，适用于 Harness `>=0.2.2-rc.5 <0.3.0`。

修复继续已有排产任务时，旧缺料查询和历史单位提示覆盖 ERP 原生预估的问题。原料判断以原生预估表的“满足／不足”为准；继续原批次重新核验，保留已有产品计划和备料，避免重复建单。历史告警不能作为修改基础单位或停止本轮任务的依据。

在「插件 · 技能 → 智能排产」检查更新，升级到 0.1.13 后完全退出并重开工作台，继续原来的排产任务。只需更新此独立插件，无需重装桌面或部署 ERP、MCP、工具后台及数据库。新版工作台从 OSS 下载，GitHub 保留相同发行副本。

安装包为 `yigeyun-smart-scheduling-0.1.13.tgz`，大小 95895 字节，SHA-256 为 `1a16320fcb6f2750c0f36143c8eacfde41b66904731d861aecdba3c3ffafdf01`。OSS 与 GitHub 的匿名完整下载、大小及 SHA-256 均已核验；同事电脑更新后的实际排产验收待完成。 [GitHub Release](https://github.com/xiaoasi-2023/yigeyun-workbench-plugins/releases/tag/smart-scheduling-v0.1.13)
