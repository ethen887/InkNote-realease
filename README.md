# InkNote-realease
InkNote (InkCopilot) 官方安装包发布仓库（iPadOS / Android 平板）


# InkNote (InkCopilot) 安装包发布页

本仓库仅用于发布 **InkNote (InkCopilot)** 的正式版与内测版安装包（支持 **iPadOS** 与 **Android 平板**）。

👉 **获取最新版本**：请前往右侧或上方 **[Releases](https://github.com/ethen887/InkNote-Releases/releases)** 页面下载对应平台的安装包。

---

## iPadOS 安装与升级说明（Sideloadly 侧载）

### 首次安装
1. 在电脑安装最新版 [Sideloadly](https://sideloadly.io/)（Windows 需安装苹果官网版 iTunes 与 iCloud，请勿使用微软商店版）。
2. 从 [Releases](https://github.com/ethen887/InkNote-Releases/releases) 下载最新 `.ipa` 安装包。
3. 使用数据线连接 iPad 并点击「信任此电脑」。
4. 打开 Sideloadly，将 `.ipa` 拖入窗口，输入 Apple ID 后点击 **Start** 签名安装。
5. 首次打开前，前往 iPad **设置 → 通用 → VPN 与设备管理** 信任对应开发者证书，并在 **隐私与安全性** 中开启开发者模式。

### 覆盖升级与数据保护
- **切勿先卸载旧版 App**：卸载会连带删除 iPad 本地沙盒中的所有笔记数据。
- **同账号直接覆盖**：升级时使用与旧版相同的 Apple ID 直接在 Sideloadly 覆盖安装即可保留全部笔记。
- **建议定期备份**：升级前可通过 iPad「文件」App 进入 `我的 iPad → Saber`，或使用应用内导出功能备份重要笔记。

---

## Android 平板安装与升级说明

1. 确认平板为 **ARM64 (arm64-v8a)** 架构（主流 Android 平板均满足）。
2. 从 [Releases](https://github.com/ethen887/InkNote-Releases/releases) 下载最新 `.apk` 安装包（如 `app-debug.apk` 或正式版 `.apk`）。
3. 在平板上点击 `.apk` 并允许「安装未知来源应用」即可安装或覆盖升级。

---

## 更新提醒说明
- 应用内置在线版本检测，当 [Releases](https://github.com/ethen887/InkNote-Releases/releases) 发布新版本时，回到主页会自动提示更新（书写与画布编辑期间不会弹窗打扰）。
