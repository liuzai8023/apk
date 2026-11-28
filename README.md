# 悬浮遥控键（适配步步高 S3 / Android 5.1+）

极简悬浮方向键源码工程，专为在触屏平板上操作「百度网盘 TV 版」调倍速而写：
- `minSdk 21`（原生兼容 Android 5.1）
- 悬浮按钮：`↑ 上`、`↓ 下`、`OK 确认`、`← 左`、`→ 右`，支持自由拖动位置
- 双通道发送 `KEYCODE_DPAD_*`：支持 Root（`su -c input keyevent`）及无 Root（内置静默 `DpadImeService` 输入法通道，不弹出遮挡软键盘）

## 编译成 APK
用电脑上的 **Android Studio** 打开本文件夹，等待 Gradle 同步后点击顶部菜单 **Build → Build Bundle(s) / APK(s) → Build APK(s)** 即可生成安装包。
