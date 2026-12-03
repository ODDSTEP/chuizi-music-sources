# 锤子音乐 · 在线源仓库

锤子音乐（Chuizi Music）在线音乐插件源的托管仓库。App 内「在线音乐 → 市场」可直接下载安装这里的源，安装前做 SHA-256 校验。

> 本仓库仅托管**开源许可**的 Lazer 网关插件（MIT / AGPL-3.0），版权归各自原作者所有，见下方来源。网易云音乐、Apple Music 等私有许可的源不在本仓库收录，其能力由锤子音乐内置原生源提供。

## 源列表

| ID | 名称 | 版本 | 许可 | 上游 |
|---|---|---|---|---|
| `lazer.kugou` | 酷狗音乐 | 0.2.1 | MIT | [VincentZyu233/lazer-plugin-kugou](https://github.com/VincentZyu233/lazer-plugin-kugou) |
| `lazer.youtube` | YouTube Music | 0.2.8 | MIT | [VincentZyu233/lazer-plugin-youtube](https://github.com/VincentZyu233/lazer-plugin-youtube) |
| `community.spotube.music` | Spotube | 0.2.4 | AGPL-3.0 | [VincentZyu233/lazer-plugin-spotube](https://github.com/VincentZyu233/lazer-plugin-spotube) |
| `community.bilibili.music` | 哔哩哔哩 | 0.6.1 | MIT | [kumthor/lazer-plugin-bilibili](https://github.com/kumthor/lazer-plugin-bilibili) |

## 清单格式

`catalog.json` 为源清单，`schemaVersion=1`，每个条目含 `id` / `name` / `version` / `license` / `file` / `upstream` 等字段。锤子音乐内置市场地址可通过设置切换到本仓库的 `catalog.json`。

## 安装方式

1. 打开锤子音乐 → 在线音乐 → 市场；
2. 选择源，App 下载 ZIP、校验 SHA-256 后安装到本地；
3. 到「设置 → 在线音乐 → 插件管理」启用 / 停用 / 卸载（默认启用）。

## 许可与免责声明

各插件版权归其原作者，按各自开源许可证分发。本仓库不修改插件源码，仅作二进制托管与分发，供锤子音乐 App 安装使用。音乐版权归各平台与版权方所有，本项目不提供任何版权绕过功能。
