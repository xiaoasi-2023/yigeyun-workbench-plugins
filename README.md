# 依格云智能 AI 插件发布

支持 GitHub 插件源的工作台在「插件 · 技能」里安装和更新可选插件。插件市场读取主分支的版本目录，从对应 GitHub Release 下载 `.tgz` 安装包。 [版本目录](catalog.json)

| 插件 | 包名 | 当前版本 | 工作台版本要求 |
| --- | --- | --- | --- |
| 长江现货价格同步 | `@yigeyun/market-sync` | 0.3.3 | `>=0.2.2-rc.5 <0.3.0` |
| 智能排产 | `@yigeyun/smart-scheduling` | 0.1.11 | `>=0.2.2-rc.5 <0.3.0` |
| 企业知识库 | `@yigeyun/project-knowledge` | 0.1.1 | `>=0.2.2-rc.5 <0.3.0` |

历史版本和安装包可在发行页查看。 [GitHub Releases](https://github.com/xiaoasi-2023/yigeyun-workbench-plugins/releases)

## 发布插件

1. 在工作台源码中更新插件版本和兼容范围，构建独立安装包并生成 SHA-256、字节数与发行说明。
2. 在本仓库用插件自己的版本标签创建 Release，例如 `knowledge-v0.1.1`，并上传 `.tgz`。发布后用未登录请求校验附件字节数与 SHA-256。
3. 在 `releases/` 保存说明，将 `version`、`enginesDsh`、`tag`、`filename`、`sha256`、`sizeBytes`、`publishedAt` 和中英文 `notes` 登记到 `catalog.json`。目录用 `schemaVersion: 1`，以 npm 包名索引版本。发布目录后，在支持此仓库的工作台核对安装或更新。

工作台校验安装包的大小、SHA-256、包名和版本，并按兼容范围选版本。更新失败时使用已校验的本地缓存恢复原有插件。
