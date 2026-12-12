# XinTiao — Project Site

这是 XinTiao（信息调试助手）的公开文档站点，包含项目主页、隐私政策与 `downloads/` 下的发布压缩包，用于：

- 微软商店（Microsoft Store）提交所需的**隐私政策 URL**
- 面向用户的项目介绍与下载入口（商店 / Windows AOT / Linux x64、arm64）

主程序源代码位于私有仓库，不在本仓库中。

## 页面

| 路径 | 内容 |
| --- | --- |
| `/` 或 `/index.html` | 项目主页（简体中文 / 繁体中文 / English） |
| `/privacy.html` | 隐私政策（简体中文 / 繁体中文 / English） |
| `/downloads/` | Windows AOT 与 Linux 便携版 ZIP（按版本命名） |

## 部署

本仓库使用 GitHub Pages 直接托管，`master` 分支根目录即站点根目录：

- Repository → Settings → Pages → Build and deployment
- Source 选择 **Deploy from a branch**
- Branch 选择 **master**，Folder 选择 **/ (root)**，保存

发布地址：

- https://daipeng0809.github.io/XinTiao-Site/
- https://daipeng0809.github.io/XinTiao-Site/privacy.html

## 说明

- 页面为纯静态 HTML / CSS / JS，无构建步骤、无外部依赖；
- 语言切换在页面右上角，选择会记录在浏览器本地；
- 内容更新以主项目中的 `docs/` 为准，修改后同步到本仓库并提交即可。

## 联系

- 作者：大鹏鹏
- 邮箱：daipeng0809@hotmail.com
