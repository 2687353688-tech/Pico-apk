# 星愿特快 · PICO Space Pro

本仓库提供星愿特快 0.1.85.74 的 **PICO Space Pro（OS 6）** Android Gradle 工程。应用包名为 `com.defaultcompany.picospace2026`，仅包含 ARM64 版本。

[查看玩家交互指南 PDF](./星愿特快_玩家交互指南_0.1.85.74.pdf) · [阅读文字版](./星愿特快_玩家交互指南_0.1.85.74.md)

指南涵盖两种设备。使用本工程时请参阅 Space Pro 部分。

## 在 PICO Vibe Lab 构建

选择 Unity，填写本仓库地址以及对应提交的完整 40 位 Commit ID。项目根目录与仓库根目录一致。应用模块为 `launcher`，Unity 库模块为 `unityLibrary`。

项目默认版本码为 83，平台注入版本码时以平台配置为准。如需覆盖安装已有应用，请核对应用签名与版本码。

## 本地构建

使用 JDK 17、Gradle 8.11.1、Android Gradle Plugin 8.10.1、Android SDK Platform 36 和 Build Tools 36.0.0。最低 Android API 为 29，目标 API 为 36。设置 `JAVA_HOME` 和 `ANDROID_HOME` 后，在仓库根目录运行以下命令。首次构建需要从 Google Maven 和 Maven Central 下载依赖。

```shell
gradle --no-daemon :launcher:assembleRelease --max-workers=2 -x lintVitalRelease
```

未签名 APK 的输出路径为 `launcher/build/outputs/apk/release/launcher-release-unsigned.apk`。

本机安装测试可运行 `gradle :launcher:assembleRelease -PlocalTestSign=true -x lintVitalRelease`，生成使用本地 Android 调试证书签名的 `launcher-release.apk`。仓库不含签名密钥。

## 工程内容

- `launcher/` 包含 Android 启动配置、PICO 插件和游戏数据。
- `unityLibrary/` 包含 UnityPlayerActivity 的 Java 源码、引擎依赖、资源与预编译 ARM64 原生库。

C# 逻辑已编译为 IL2CPP。修改游戏逻辑或场景需要在原 Unity 工程中重新生成游戏数据和原生库。
