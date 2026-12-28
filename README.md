# 高铁模拟器 Android 外壳项目

这是一个将 `https://gaotie-njly.pages.dev/` 加载到 Android WebView 中的 APK 工程模板。
它不是原游戏源码，也不是铁路官方应用。

## 构建 APK

1. 在电脑安装 Android Studio（建议稳定版）和 Android SDK 35。
2. 用 Android Studio 打开本文件夹 `gaotie_simulator_android`。
3. 等待 Gradle Sync 完成；如提示安装 Android SDK Build-Tools，请按提示安装。
4. 选择菜单 **Build > Build Bundle(s) / APK(s) > Build APK(s)**。
5. 构建成功后，APK 通常位于 `app/build/outputs/apk/debug/app-debug.apk`。
6. 将 APK 传到安卓手机安装。首次安装可能需要允许该来源安装应用。

## 当前功能与限制

- 应用名称：高铁模拟器
- 应用图标：简化高速列车图标
- 启动后加载原网站，网站内容更新时通常会显示网站最新版本。
- 需要联网；游戏资源仍由原网站提供。
- 网页游戏本身的内测权限、服务器和浏览器数据规则仍然适用。
- 游戏作者没有在此项目中提供原生 Android 源码或 APK；本工程只是 WebView 封装。
- 目前未集成离线游戏资源、推送通知或原作者后台接口。

## 安全说明

应用仅允许 HTTPS 页面加载，不启用文件访问，不允许混合 HTTP 内容。
安装前请确认你信任原网站及其运营者。


## 手机无电脑：云端编译（GitHub Actions）

项目包含 `.github/workflows/build-apk.yml`。可在手机浏览器中：
1. 登录 GitHub 并新建一个空的 Public 或 Private repository。
2. 将解压后的项目文件上传到仓库根目录（包括隐藏的 `.github` 文件夹）。
3. 打开仓库的 **Actions** 页面，选择 **Build Android APK**，点击 **Run workflow**。
4. 等待任务完成，进入该次运行页面的 Artifacts，下载 `gaotie-simulator-apk`。
5. 解压下载的 artifact，找到 `app-debug.apk` 并安装。

说明：此流程需要 GitHub 账号，并且必须把项目文件（含隐藏的 `.github/workflows` 工作流文件）上传到仓库。GitHub 页面在手机上的文件上传体验可能不方便。
