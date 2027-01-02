# InkNote 安装包发布仓库

本仓库提供 **InkNote**（iPadOS / Android 平板）的最新安装包下载与安装说明。

- **最新版本下载**：[前往 Releases 页面下载](https://github.com/ethen887/InkNote-realease/releases)

---

## 一、iPadOS 安装教程（使用 Sideloadly 侧载）

由于 InkNote 暂未上架 App Store，iPad 用户需要使用电脑上的免费工具 **Sideloadly** 将 `.ipa` 安装包签名并安装到 iPad 上。全程免费，不需要越狱。

### 1. 准备工作（仅首次需要）

- **一台 Windows 电脑或 Mac**，以及一根**能传数据的 USB 数据线**（注意部分纯充电线无法识别设备）。
- **下载并安装 Sideloadly**：访问 [sideloadly.io](https://sideloadly.io/) 下载对应系统版本。
- **Windows 用户特别注意**：必须安装苹果官网的 **独立版 iTunes 和 iCloud**（不要使用微软商店 Microsoft Store 下载的版本，否则 Sideloadly 可能无法识别 iPad 或 Apple ID）：
  - 在 Sideloadly 官网下载页面下方通常自带非商店版 iTunes / iCloud 下载链接；
  - 安装完成后建议重启一次电脑。
- **一个 Apple ID**：普通免费苹果账号即可（如担心隐私，也可以临时注册一个备用 Apple ID）。

### 2. 下载安装包

前往 [Releases 页面](https://github.com/ethen887/InkNote-realease/releases)，下载最新的 `.ipa` 文件（例如 `InkNote-iPadOS-unsigned-v1.39.4.ipa`）到电脑上。

### 3. 连接 iPad 并侧载安装

1. 用数据线将 iPad 连接到电脑，解锁 iPad 屏幕；
2. 若 iPad 弹出「要信任此电脑吗？」，点击 **信任** 并输入锁屏密码；
3. 打开电脑上的 **Sideloadly**：
   - **iDevice** 一栏确认已经显示你的 iPad 名称；
   - **Apple ID** 一栏输入你的苹果账号邮箱；
   - 将下载好的 `.ipa` 文件**直接拖拽**到左侧的 IPA 图标框中（或点击图标选择文件）；
4. 点击右下角 **`Start`** 按钮开始签名和安装；
5. 首次使用会提示输入 Apple ID 密码，以及可能弹出苹果双重认证验证码（在 iPad/iPhone 上查看 6 位验证码并填入即可）；
6. 等待底部进度条走完，显示 **`Done.`** 即表示安装完成，iPad 桌面会出现 **InkNote** 图标。

### 4. 在 iPad 上信任证书并开启开发者模式（仅首次需要）

刚装好时直接点击图标会提示「未受信任的开发者」，按下面两步开启即可：

1. **信任开发者证书**：
   - 打开 iPad **设置 → 通用 → VPN 与设备管理**；
   - 在「开发者 App」下方找到你的 Apple ID 邮箱，点进去点击 **「信任 "..."」**，弹窗确认 **信任**。
2. **开启开发者模式**（iPadOS 16 及以上系统）：
   - 打开 iPad **设置 → 隐私与安全性**；
   - 拉到最底部找到 **开发者模式**，打开开关；
   - 按提示点击 **重新启动** iPad，开机解锁后弹窗确认 **开启** 并输入锁屏密码。

完成后即可正常打开 **InkNote** 使用！

### 5. 关于 7 天续签

使用免费个人 Apple ID 侧载的应用，苹果规定签名有效期为 **7 天**。
- 到期后打不开 App 属于正常现象，**不会丢失任何笔记**；
- 只要再次连接电脑打开 Sideloadly，用**同一个 Apple ID** 重新安装一次 `.ipa` 即可续签 7 天（Sideloadly 也支持开启 Wi-Fi 自动刷新）。

### 6. 版本升级与笔记备份（重要）

- **升级时绝对不要卸载旧版！** 卸载会清空应用沙盒内的全部本地笔记。
- 正确升级方式：下载新版 `.ipa`，用 **Sideloadly + 同一个 Apple ID** 直接覆盖安装，原有笔记和设置会完整保留。
- 重要笔记建议定期通过 iPad 自带的 **「文件」App → 我的 iPad → InkNote / Saber** 或应用内导出功能备份。

---

## 二、Android 平板安装教程

1. 设备要求：**ARM64（`arm64-v8a`）** 架构的 Android 平板。
2. 前往 [Releases 页面](https://github.com/ethen887/InkNote-realease/releases) 下载最新的 `.apk` 文件（例如 `InkNote-Android-arm64-v1.39.4.apk`）。
3. 在平板上点击该 `.apk` 文件，若系统提示限制，开启 **「允许来自此来源的应用 / 安装未知应用」** 后按提示安装或覆盖升级即可。