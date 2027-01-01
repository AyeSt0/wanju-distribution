# wanju-distribution

玩剧系列公开更新分发与发布归档仓（`AyeSt0/wanju-distribution`），用于存放玩剧助理（WanJu Bot）、玩剧导演（WanJu Director）与玩剧剪辑（WanJu Cut）的桌面端更新元数据清单（feed），并通过 GitHub Releases 提供各正式版安装包、Android APK、增量补丁与 `SHA256SUMS.txt` 公开归档。

## 分发渠道架构

- **主更新与下载源（VPS 直出）**：`https://update.wanju.kukukaka.cn`
  - 直接提供全部 Windows 安装包（`.exe`）、Android APK（`.apk`）、全量更新包（`.tar.zst`）、差量补丁（`.patch`）、`blockmap`、`SHA256SUMS.txt` 及经 Ed25519 `u1` 私钥签名的更新清单（`.sig`）。
- **公开镜像与归档**：GitHub Releases（`AyeSt0/wanju-distribution`）
  - 每次正式发版同步归档 17 项发布资产（安装包、APK、全量包、增量补丁、各端更新清单与 `SHA256SUMS.txt`）。
- **历史镜像说明**：原 CNB 镜像已于 `2027-01-01` 因远端仓库冻结而正式停用；现行官网下载与客户端自动更新链路均由主源 `https://update.wanju.kukukaka.cn` 直出，不再经过 CNB。

## 目录结构

```text
bot/
  stable/         玩剧助理（WanJu Bot）Windows 正式版 feed（latest.yml、stable-win-x64-update.json）
  beta/           玩剧助理测试通道预留
director/
  stable/         玩剧导演（WanJu Director）Windows 正式版 feed（stable-win-x64-update.json）
  beta/           玩剧导演测试通道预留
cut/
  win/x64/        玩剧剪辑（WanJu Cut）Windows x64 主 feed（latest.yml、stable-win-x64-update.json）
  win/stable/     玩剧剪辑 Windows 兼容别名 feed（latest.yml、stable-win-x64-update.json）
  win/beta/       玩剧剪辑测试通道预留
announcements/    公开公告元数据
notices/          公开通知元数据
```

## 主源 Feed 与下载路由

| 产品 | 平台 | 主源路由（`https://update.wanju.kukukaka.cn`） |
|---|---|---|
| 玩剧助理（WanJu Bot） | Windows x64 | `/bot/stable/latest.yml` · `/bot/stable/stable-win-x64-update.json` |
| 玩剧助理（WanJu Bot） | Android | `/bot/android/WanJuBot-<version>-android.apk` |
| 玩剧导演（WanJu Director） | Windows x64 | `/director/version/stable-win-x64-update.json` · `/director/stable/stable-win-x64-update.json` |
| 玩剧导演（WanJu Director） | Android ARM64 | `/director/android/WanJuDirector-<version>-android-arm64.apk` |
| 玩剧剪辑（WanJu Cut） | Windows x64 | `/cut/win/x64/latest.yml` · `/cut/win/x64/stable-win-x64-update.json` |

统一产品版本目录：`https://update.wanju.kukukaka.cn/releases-manifest.json`（完整校验值见 `/SHA256SUMS.txt`）。

## 发布与校验流程

1. 三端客户端在各自仓库完成构建、签名校验（含 Android `aapt2` / `apksigner`）及 N-1 真实更新器差量补丁回放验证；
2. 归集全量发布资产并生成 `SHA256SUMS.txt`，推送至主源 `https://update.wanju.kukukaka.cn` 完成 `u1` 签名与原子切换；
3. 将经过校验的 7 份跟踪 feed 提交至本仓 `main`，在对应提交创建 GitHub Release（`vX.Y.Z`）并校验全部 17 项资产的 SHA-256 一致后设为 `latest`。

## 安全规则

- 本仓为**公开仓库**，仅存放更新元数据清单、公告/通知与公开 Release 资产；
- **严禁提交**：产品源代码、任何密钥/Token/凭据、`.env`、调试日志、内部运维或服务器配置文档；
- `main` 分支受保护，仅由发布流程更新已校验的正式版本清单。
