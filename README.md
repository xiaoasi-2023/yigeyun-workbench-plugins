# 依格云智能 AI 插件发布

本仓库保留依格云智能 AI 插件的公开版本目录和 GitHub Release 副本。新版工作台默认从阿里云 OSS 的 `platform-saas-api/ai-workbench/plugins/` 下载目录和安装包；仍使用 GitHub 插件源的旧版继续读取本仓库。 [版本目录](catalog.json)

| 插件 | 包名 | 当前版本 | 工作台版本要求 |
| --- | --- | --- | --- |
| 长江现货价格同步 | `@yigeyun/market-sync` | 0.3.3 | `>=0.2.2-rc.5 <0.3.0` |
| 智能排产 | `@yigeyun/smart-scheduling` | 0.1.13 | `>=0.2.2-rc.5 <0.3.0` |
| 企业知识库 | `@yigeyun/project-knowledge` | 0.1.2 | `>=0.2.2-rc.5 <0.3.0` |
| 智能报价 | `@yigeyun/smart-quotation` | 0.1.16 | 桌面 `>=0.2.2-rc.8`；内置 Harness `>=0.2.2-rc.5 <0.3.0` |

智能报价需要桌面 `0.2.2-rc.8` 提供原生报价工作区接口。客户先升级桌面，再从插件市场安装；后续报价功能通过插件独立更新。[智能报价发行说明](releases/smart-quotation-v0.1.16.md)

历史版本和安装包可在发行页查看。 [GitHub Releases](https://github.com/xiaoasi-2023/yigeyun-workbench-plugins/releases)

## 发布插件

1. 在工作台源码中更新插件版本和兼容范围，构建独立安装包并生成 SHA-256、字节数与发行说明。
2. 在本仓库用插件自己的版本标签创建 Release，例如 `knowledge-v0.1.2`，并上传 `.tgz`。发布后用未登录请求校验附件字节数与 SHA-256。
3. 在 `releases/` 保存说明，将 `version`、`enginesDsh`、`tag`、`filename`、`sha256`、`sizeBytes`、`publishedAt` 和中英文 `notes` 登记到 `catalog.json`。目录用 `schemaVersion: 1`，以 npm 包名索引版本。发布目录后，在支持此仓库的工作台核对安装或更新。

工作台校验安装包的大小、SHA-256、包名和版本，并按兼容范围选版本。更新失败时使用已校验的本地缓存恢复原有插件。

## OSS 与 GitHub 双份交付

Codex 负责构建、校验、整理双份材料及上传 GitHub。OSS 默认由用户手动上传；明确授权时可由 Codex 在已登录的 OSS Browser 中代操作。同一插件版本在两边使用相同字节和 SHA-256；先上传 `plugins/<插件名>/<版本>/<文件名>.tgz`，确认可下载后最后更新 `plugins/catalog.json` 并核对缓存头。复用已有同摘要的 GitHub 附件，禁止用不同内容覆盖已发布版本。

本机统一发布入口为桌面源码仓库的 `company/updates/README.zh.md`；它维护打包命令、OSS 完整路径、双方职责和验收顺序。
