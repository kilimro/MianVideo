# MianVideo 公共资源仓库

本仓库只承载 MianVideo 播放器运行时需要的公共资源与安装包，不含应用源码。

## 目录

- `resources/play-sources.json`：片源清单。客户端启动时经 jsDelivr 拉取，版本号大于本地即生效；客户端内置的 512 KB 体积上限、30 个源上限、单次最多丢弃 15% 等安全约束不可被本文件改写。
- Release：`MianVideo-Android-<版本>.apk` 等安装包，供客户端检查更新。

## 修改片源

1. 编辑 `resources/play-sources.json`，把 `version` 加一，更新 `verifiedAt`。
2. 提交到 `main`。jsDelivr 缓存约 12 小时，需要立即生效可访问 `https://cdn.jsdelivr.net/gh/kilimro/MianVideo@main/resources/play-sources.json` 触发刷新。
3. 客户端下次启动（或 15 分钟后重试）自动生效，无需发版。

## 许可

片源清单为配置数据；应用本体基于 MIT 许可的上游项目二次开发。
