# 锤子音乐 · 原生源代码仓库

本仓库托管**锤子音乐（Chuizi Music）自研的 Kotlin 原生在线音源实现源码**，是原生源的真相源（source of truth）。

> 架构铁律（2026-12-05 更正）：
> - **原生源** = 本仓库 `sources/` 下的 Kotlin 源码，编译进 App、随包内置、开箱即用，不经过运行时下载安装。
> - **插件源** = Lazer 社区市场的 Lua 网关插件，来自 `lazer.naominet.dev`，与本仓库无关。
> - 本仓库**不再托管任何 lazer 插件 ZIP**。此前把 lazer 插件二进制塞进本仓库并标注「原生源·自有仓库托管」是错误，已于 2026-12-05 删除并更正。

## 目录结构

```
sources/app/src/main/java/com/smartisan/music/
├── diagnostics/AppLog.kt              # 结构化日志（原生源打点依赖）
└── online/
    ├── OnlineSource.kt                 # 原生源统一契约（OnlineSource + Capability）
    ├── OnlineModels.kt                 # 曲目/收藏夹/登录等数据模型
    ├── OnlineHttpClient.kt            # 带 UA/Referer/Cookie 的 HTTP 客户端
    ├── OnlineCredentialStore.kt       # 本机凭据存储（不上传）
    ├── SourceRegistry.kt              # 平台注册表（原生源优先、同名去重）
    ├── bilibili/                       # 哔哩哔哩原生源
    │   ├── BiliSource.kt               # 搜索/收藏夹/取流/扫码/收藏管理
    │   ├── BiliWbiSigner.kt            # WBI 签名（w_rid/wts）
    │   └── BiliIdConverter.kt          # BV/AV 互转、csrf
    └── netease/                        # 网易云音乐原生源
        ├── NeteaseSource.kt            # 搜索/歌单/取流/扫码/收藏管理
        └── NeteaseCrypto.kt            # weapi/eapi 加解密
```

以上源码与主工程 `ODDSTEP/SmartisanMusic-Revived` 保持同构，路径可直接对照覆盖。

## 原生源清单

| 平台 | 实现 | 能力 |
|---|---|---|
| 哔哩哔哩 | `BiliSource`（WBI 签名 + 访客指纹） | 搜索、扫码登录、收藏夹、听视频音频流、歌词、收藏管理/排序/编辑 |
| 网易云音乐 | `NeteaseSource`（weapi/eapi） | 搜索、扫码登录、歌单、音频流、歌词、收藏管理 |

`catalog.json` 的 `nativeSources` 字段记录上述随包内置原生源；`plugins` 字段为空——原生源不从市场安装。

## 说明

- 原生源随 App 编译分发，本仓库源码用于留档、对照与协作，不提供运行时下载安装。
- 凭据仅保存在用户本机，不上传、不记录明文。
- 音乐版权归各平台与版权方所有，本项目不提供任何版权绕过功能。
