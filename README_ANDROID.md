# 消息统计助手 v4.0 安卓版（Capacitor APK 工程）

沙盒环境无法直接签发并导出可安装的二进制 `.apk`，因此为你提供了完整的 **Android APK 自动打包工程**（内含已完成的纯本地前端 `www/`，无需微信监控权限）。

### 方式一：GitHub Actions 云端自动出 APK（推荐，零本地环境）
1. 在 GitHub 新建仓库，将本压缩包内文件上传到仓库根目录。
2. 打开仓库 `Actions` 标签页，触发 `Build Android APK`（或推送代码自动构建）。
3. 构建完成后在 `Artifacts` 下载 `StatsAssistant-v4.0-debug-apk` 中的 `app-debug.apk`，传到手机安装即可。

### 方式二：本机命令行打包 APK
需提前安装 Node.js 20+ 与 Android Studio / JDK 21：
```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
产物位于 `android/app/build/outputs/apk/debug/app-debug.apk`。
