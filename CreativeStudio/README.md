# 创作工作台 1.0（Android 项目）

这是一个基于 Android WebView 的本地创作工作台原型。仓库已配置 GitHub Actions：向 `main` 或 `master` 分支推送代码后会自动编译 Debug APK；也可以在 GitHub 仓库的 **Actions** 页面手动运行 `Android APK Build`。

## 自动编译与下载 APK

1. 将本项目中的所有文件和隐藏文件夹（尤其是 `.github/workflows/android-build.yml`）上传到 GitHub 仓库根目录。
2. 提交到 `main` 或 `master` 分支，或进入 **Actions → Android APK Build → Run workflow** 手动触发。
3. 打开最新一次运行记录，等待 `Build debug APK` 成功。
4. 在运行记录页面底部的 **Artifacts** 区域下载 `CreativeStudio-debug-apk`，解压后得到 `app-debug.apk`。

每次成功运行的 APK Artifact 默认保留 14 天。此工作流使用 GitHub Actions 安装 JDK 17、Gradle 8.9 和 Android SDK 35，因此项目不需要提交 `gradlew` 或 `gradle/wrapper`。如果未来改为本地构建或希望完全依赖 Gradle Wrapper，再生成并提交 Wrapper 文件即可。

## 项目配置

- Android Gradle Plugin：8.7.3
- Gradle（CI）：8.9
- JDK：17
- compileSdk / targetSdk：35
- minSdk：26
- applicationId：`com.local.studio`
- versionName：`1.0`

## 当前原型功能（以源码为准）

- 本地账户切换及账户独立数据
- 提示词维度编辑、变量展开、保存、搜索、复制
- 负面提示词保存
- 基础画布：图片/文字节点、平移、缩放、拖动、多画布
- JSON 备份与恢复

## 已知限制

- 这是原型，不包含 AI 生图服务或云同步。
- 尚未实现密码级账户隔离、独立图片资产库、复杂图层/撤销等完整专业功能。
- 数据保存在应用私有存储中；卸载应用会删除本地数据。请定期导出备份。
- 首次 GitHub Actions 构建需要联网下载 Gradle 插件及 Android 构建组件。
- 本项目在生成此压缩包时未能连接 Android 构建环境执行真实编译；必须以 GitHub Actions 的实际构建结果为准。如失败，请把 Actions 日志发回以便继续修复。
