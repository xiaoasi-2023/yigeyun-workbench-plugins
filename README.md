# 依格云智能 AI 插件发布

本仓库保留依格云智能 AI 插件的公开版本目录和 GitHub Release 副本。新版工作台默认从阿里云 OSS 的 `platform-saas-api/ai-workbench/plugins/` 下载目录和安装包；仍使用 GitHub 插件源的旧版继续读取本仓库。 [版本目录](catalog.json)

| 插件 | 包名 | 当前版本 | 工作台版本要求 |
| --- | --- | --- | --- |
| 长江现货价格同步 | `@yigeyun/market-sync` | 0.3.3 | `>=0.2.2-rc.5 <0.3.0` |
| 智能排产 | `@yigeyun/smart-scheduling` | 0.1.18 | `>=0.2.2-rc.5 <0.3.0` |
| 企业知识库 | `@yigeyun/project-knowledge` | 0.1.3 | `>=0.2.2-rc.5 <0.3.0` |
| 智能报价 | `@yigeyun/smart-quotation` | 0.1.20 | 桌面 `>=0.2.2-rc.9`；内置 Harness `>=0.2.2-rc.5 <0.3.0` |

智能报价查询需要桌面桥接能力（最低 `0.2.2-rc.9`）及已部署的配套ERP接口；桌面 `0.2.2-rc.10` 及后续版本提供完整的店铺隔离、业务引导和操作建议。智能排产 0.1.18 修复异常退出后的原任务恢复。满足版本要求的桌面可直接在「插件·技能」检查更新，无需重复安装桌面，按界面提示重启；原任务记录保留。[智能报价发行说明](releases/smart-quotation-v0.1.20.md) · [智能排产发行说明](releases/smart-scheduling-v0.1.18.md)

历史版本和安装包可在发行页查看。 [GitHub Releases](https://github.com/xiaoasi-2023/yigeyun-workbench-plugins/releases)

## 发布插件

1. 在工作台源码中更新插件版本和兼容范围，构建独立安装包并生成 SHA-256、字节数与发行说明。
2. 在本仓库用插件自己的版本标签创建 Release，例如 `knowledge-v0.1.2`，并上传 `.tgz`。发布后用未登录请求校验附件字节数与 SHA-256。
3. 在 `releases/` 保存说明，将 `version`、`enginesDsh`、`tag`、`filename`、`sha256`、`sizeBytes`、`publishedAt` 和中英文 `notes` 登记到 `catalog.json`。目录用 `schemaVersion: 1`，以 npm 包名索引版本。发布目录后，在支持此仓库的工作台核对安装或更新。

工作台校验安装包的大小、SHA-256、包名和版本，并按兼容范围选版本。更新失败时使用已校验的本地缓存恢复原有插件。

### 从 OSS 发布 GitHub 副本

智能报价、智能排产和企业知识库可通过 `Publish plugin release` 工作流发布 GitHub 副本。先上传并校验 OSS 的版本包，再在 `releases/<标签>.json` 登记该公开包的 URL、文件名、字节数和 SHA-256，并提供同名 `.md` 发行说明。提交推送后，创建并推送对应的 `smart-quotation-v<版本>`、`smart-scheduling-v<版本>` 或 `knowledge-v<版本>` 标签。

工作流只读取该标签提交中的发行记录，下载 OSS 包并核对大小与摘要，通过后使用当前任务的 `GITHUB_TOKEN` 创建带附件的 Release；校验失败不创建发行版，已有发行版不覆盖。它不上传 OSS、不更新插件目录，也不需要在本机保存 GitHub 发布令牌。两处公开附件均核验通过后，再更新 GitHub 和 OSS 的 `catalog.json`，并核对 OSS 清单缓存头。

也可以在 Actions → `Publish plugin release` → `Run workflow` 手动发布：选择包含发行记录的 `main`，在 `tag` 填完整插件标签。工作流先校验已上传的 OSS 包，再用本次提交创建标签和带附件的发行版，无需在网页重复上传安装包。推送标签的原有入口继续要求标签已存在；两种入口都不替换已公开的版本文件，也不自动开放插件目录。

## OSS 与 GitHub 双份交付

Codex 负责构建、校验、整理双份材料及上传 GitHub。OSS 默认由用户手动上传；明确授权时可由 Codex 在已登录的 OSS Browser 中代操作。同一插件版本在两边使用相同字节和 SHA-256；先上传 `plugins/<插件名>/<版本>/<文件名>.tgz`，确认可下载后最后更新 `plugins/catalog.json` 并核对缓存头。复用已有同摘要的 GitHub 附件，禁止用不同内容覆盖已发布版本。

本机统一发布入口为桌面源码仓库的 `company/updates/README.zh.md`；它维护打包命令、OSS 完整路径、双方职责和验收顺序。
