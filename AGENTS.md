# MotionEmulator

本目录是 `zhufucdev/MotionEmulator` 的 fork：`origin` 指 `Sufffeng/MotionEmulator`（唯一推送目标），`upstream` 指原仓库（只读，用于同步）。通用工作流见工作区根 `Agents.md`。

## 构建环境（2026-11-28 实测通过）

- JDK 17：`C:\Program Files\Eclipse Adoptium\jdk-17.0.21.10002-hotspot`。系统 `java` 是 25，Gradle 8.6 的 Kotlin 脚本编译器解析不了 `25.0.1`，必须固定到 17。
- SDK：`D:\Android-studio-sdk`（Android Studio 装在 `D:\Android-studio`，其 jbr 是 25，不能当 Gradle JVM）。`platforms\android-34` 已装；`build-tools` 只有 36.0.0。
- 路径：工作区在 `E:\我的文件夹\软件开发`，含中文，AGP 默认拒绝构建。

## 仓库外的本机适配（不进版本控制，换机器要重做）

1. `%USERPROFILE%\.gradle\gradle.properties`：`org.gradle.java.home` 指向 JDK 17，另加 `android.overridePathCheck=true` 放开中文路径检查。
2. `%USERPROFILE%\.gradle\init.d\stub-1.1.2.gradle`：给仓库列表加 `mavenLocal()`，并把 `com.github.Redempt:Crunch` 固定到 JitPack 上仍留有 jar 的提交 `2955c4dff387c1b84596e7b2895808156724efde`（1.1.2 只剩 pom，jar 已失效）。
3. `com.zhufucdev.me:stub:1.1.3` 已查不到：作者发布在已失效的 sonatype staging，Maven Central 最高只有 1.1.2，而 1.1.2 缺 `SensorMoment`、`MotionTimeline`、`timelines`、`sensorsInvolved`，代码编译不过。做法是用 `github.com/zhufucdev/MotionEmulatorSdk`（其根 `build.gradle.kts` 里 `version = "1.1.3"`）源码 `.\gradlew.bat :stub:assembleRelease` 出 `stub-release.aar`，手工装进 `~\.m2\repository\com\zhufucdev\me\stub\1.1.3\`（`publishToMavenLocal` 会因缺签名密钥失败，别走那条路）。

## 构建

```
.\gradlew.bat :app:assembleRelease
```

产物在 `app/build/outputs/apk/release/`：9 个 ABI 分包加 `app-universal-release-unsigned.apk`（约 66 MB，`versionCode 24` / `versionName 1.2.2` / minSdk 24 / targetSdk 34）。仓库没配 signingConfig，全部未签名，分发前用 `D:\Android-studio-sdk\build-tools\36.0.0\apksigner.bat` 签，再复制到本项目 `成品文件/`。

`local.properties`（已忽略）必须五项齐全：`sdk.dir`、`AMAP_SDK_KEY`、`amap.web.key`、`GCP_MAPS_KEY`、`server_uri`、`product`。三个 Key 留空会让 secrets 插件生成 `public static final String X = ;` 直接编译失败，占位值可以编译但地图运行时不可用。

## 版本与上游

- 版本号在 `app/build.gradle.kts` 的 `versionCode` / `versionName`，同步更新 `README_zh.md` 与 `README.md`；本仓库还没有 `CHANGELOG.md`，首次发版时按根 `Agents.md` 的格式新建。
- 同步上游：`git fetch upstream && git merge upstream/main`。冲突按根 `Agents.md` 第 4 节交用户决策，推送只打 `origin`。
