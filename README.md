# FeedTune Android 更新兼容入口

源码、正式安装包、更新说明和更新清单已统一迁至 **[KangNa-K/FeedTune-Android](https://github.com/KangNa-K/FeedTune-Android)**。

- [下载最新正式版](https://github.com/KangNa-K/FeedTune-Android/releases/latest)
- [查看源码和项目说明](https://github.com/KangNa-K/FeedTune-Android)
- [主仓库更新清单](https://raw.githubusercontent.com/KangNa-K/FeedTune-Android/main/update/version.json)

本仓库仅用于兼容已安装的旧版 FeedTune，不再单独发布新版本。既有 Release 和下载地址保持可用，`update/version.json` 自动同步主仓库，使旧版本仍能获得后续更新。

兼容同步由 GitHub Actions 每小时检查一次，也可在主仓库完成发布后手动运行：

```sh
gh workflow run sync-update-manifest.yml --repo KangNa-K/FeedTune-Android-updates
```

请勿删除、改名或归档本仓库，否则已安装旧版本的固定更新地址将失效，或无法继续同步。新问题和贡献请提交到主仓库。
