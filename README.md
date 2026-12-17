# XinTiao — Project Site

这是 XinTiao（信息调试助手）的公开文档站点，包含项目主页、隐私政策与 `downloads/` 下的发布压缩包，用于：

- 微软商店（Microsoft Store）提交所需的**隐私政策 URL**
- 面向用户的项目介绍与下载入口（商店 / Windows AOT / Linux x64、arm64 / DEB 安装包）

主程序源代码位于私有仓库，不在本仓库中。

## 页面

| 路径 | 内容 |
| --- | --- |
| `/` 或 `/index.html` | 项目主页（简体中文 / 繁体中文 / English） |
| `/manual.html` | 使用说明（简体中文 / 繁体中文 / English，含 14 张英文界面截图） |
| `/privacy.html` | 隐私政策（简体中文 / 繁体中文 / English） |
| `/assets/manual/` | 使用说明引用的英文界面截图 |
| `/downloads/` | Windows AOT、Linux 便携版 ZIP 与 DEB 安装包（按版本命名） |
| `/robots.txt` | 搜索引擎抓取规则，声明站点地图地址 |
| `/sitemap.xml` | 站点地图（主页、使用说明与隐私政策） |

## 部署

本仓库使用 GitHub Pages 直接托管，`master` 分支根目录即站点根目录：

- Repository → Settings → Pages → Build and deployment
- Source 选择 **Deploy from a branch**
- Branch 选择 **master**，Folder 选择 **/ (root)**，保存

发布地址：

- https://daipeng0809.github.io/XinTiao-Site/
- https://daipeng0809.github.io/XinTiao-Site/manual.html
- https://daipeng0809.github.io/XinTiao-Site/privacy.html

## 说明

- 页面为纯静态 HTML / CSS / JS，无构建步骤、无第三方框架；
- 左上角品牌在 `XinTiao` 后固定显示“信息调试助手”，不随界面语言切换；
- 页面头部包含 `keywords` / `description` / Open Graph / Twitter Card 与 JSON-LD（SoftwareApplication）结构化数据，便于搜索引擎抓取；
- 语言切换在页面右上角，选择会记录在浏览器本地；
- 下载按钮（便携版 ZIP 与 DEB 安装包）带下载计数：点击时调用公开计数服务 `abacus.jasoncameron.dev`，每个下载包各用一个不含版本号的固定键（`xintiao-dl-win-x64` / `xintiao-dl-linux-x64` / `xintiao-dl-linux-arm64` / `xintiao-dl-linux-x64-deb` / `xintiao-dl-linux-arm64-deb`，命名空间 `daipeng0809.github.io`），发布新版本后继续累加；服务不可用时仅隐藏数字，不影响下载；
- 内容更新以主项目中的 `docs/` 为准，修改后同步到本仓库并提交即可。

## 联系

- 作者：大鹏鹏
- 邮箱：daipeng0809@hotmail.com
