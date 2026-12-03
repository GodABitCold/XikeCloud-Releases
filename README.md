# XikeCloud Releases

汐客云（XikeCloud）· 安装包与自动更新分发（仅 Release，不放源码）。

- Windows：`XikeCloud-<version>-x64-Setup.exe`（electron-updater payload）
- 自动更新元数据：`latest.yml` / `latest-mac.yml`
- 安装入口：`XikeCloud-Installer-<version>-<arch>.exe`（统一 HTML 安装器）

CI 从源码仓构建后跨仓发布到这里；请勿在本仓提交源码。