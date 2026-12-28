# AnyIMS（镜像备份）

纯软件 Android ImsService：原生 VoWiFi、跨卡借流量通话（Backup Calling）、单卡禁止搜索信号、按卡记忆 eSIM 配置；Android 14+，免 LSPosed、免改基带。

本仓库是 [zxjwzn/AnyIMS](https://github.com/zxjwzn/AnyIMS) 的个人镜像备份站：

- **源码**：每天由 [`.github/workflows/sync-upstream.yml`](.github/workflows/sync-upstream.yml) 从上游同步，只增不删，上游删除的文件在本仓库继续保留。
- **安装包**：上游每个 Release 的全部可下载资产（module.zip、release.apk、debug.apk、SHA256SUMS.txt）都镜像到本仓库对应 Release，只增不删；页面只展示可安装包，下载直链全部指向本仓库。
- **下载站**：`index.html` 页尾下载区由 `scripts/build_downloads.py` 从本仓库 Release 生成，上游仓库被删除后依然有效。

## 访问

- 下载站：<https://rdtscx.github.io/anyims-backup/>
- 镜像仓库：<https://github.com/rdtscx/anyims-backup>
- 上游仓库：<https://github.com/zxjwzn/AnyIMS>

## 手动同步

在 Actions 页面用 `workflow_dispatch` 立即触发一次镜像；定时任务每天 08:00 / 20:00（北京时间）自动执行。

## 说明

- 安装以 `-module.zip`（Root 模块）为主；`-release.apk` 用于免重启热更新；`-debug.apk` 未混淆，仅供排障。
- 上游仓库目前未提供 LICENSE 文件，许可证状态待确认。
