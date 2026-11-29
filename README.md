# wanju-distribution

玩剧系列产品更新分发仓。存放三款桌面产品的 electron-updater feed 文件和版本元数据。

## 目录结构

```
bot/
  stable/      玩剧Bot 正式版 feed（latest.yml / latest.json）
  beta/        玩剧Bot 测试版 feed（beta.yml / beta.json）
director/
  stable/      玩剧导演台 正式版 feed（JSON + YAML）
  beta/        玩剧导演台 测试版 feed
cut/
  win/stable/  玩剧剪辑台 Windows 正式版 feed
  win/beta/    玩剧剪辑台 Windows 测试版 feed
  mac/stable/  玩剧剪辑台 macOS 正式版 feed（预留）
```

## Feed URL 规则

| 产品 | 通道 | URL |
|---|---|---|
| 玩剧Bot | stable | `https://github.com/AyeSt0/wanju-distribution/releases/latest/download/bot-stable-latest.yml` |
| 玩剧Bot | beta | `https://github.com/AyeSt0/wanju-distribution/releases/latest/download/bot-beta-latest.yml` |
| 玩剧导演台 | stable | `https://update.wanju.kukukaka.cn/director/version` |
| 玩剧导演台 | beta | `https://update.wanju.kukukaka.cn/director/beta/version` |
| 玩剧剪辑台 | stable | `https://update.wanju.kukukaka.cn/cut/win/stable` |
| 玩剧剪辑台 | beta | `https://update.wanju.kukukaka.cn/cut/win/beta` |

## 发布流程

1. 各产品 CI 构建完成后，把 `.exe` 安装包 + `latest.yml`（或 `latest.json`）上传到本仓库对应的 GitHub Release
2. 更新对应通道的 feed 文件
3. 客户端 electron-updater 会自动检测并提示更新

## 安全规则

- 此仓库只存放安装包、feed metadata、校验/签名文件和版本说明
- 禁止提交：源码、密钥、凭据、调试日志、内部文档
- 安装包 Release assets 对公众可见；测试通道和正式通道隔离路由，不隔离可见性
