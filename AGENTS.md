# MotionEmulator

本目录是 `zhufucdev/MotionEmulator` 的 fork：`origin` 指 `Sufffeng/MotionEmulator`（唯一推送目标），`upstream` 指原仓库（只读，用于同步）。通用工作流见工作区根 `Agents.md`。

- 构建前置：`local.properties` 需要 `sdk.dir` 与 `amap.web.key`、`AMAP_SDK_KEY`、`GCP_MAPS_KEY`（secrets 插件把它们注入 BuildConfig）。本机当前没装 Android SDK——构建前先确认，缺项直接报告用户，不要伪造密钥。
- 命令：`.\gradlew.bat :app:assembleRelease`，产物在 `app/build/outputs/apk/release/`（`splits.abi` 会额外产出 universal 包），复制到工作区 `成品文件/MotionEmulator/`。
- 仓库没配 signingConfig，`assembleRelease` 出的是未签名包：分发前用 `apksigner` 或 uber-apk-signer 签，再收集。
- 版本号在 `app/build.gradle.kts` 的 `versionCode` / `versionName`，同步更新 `README_zh.md` 与 `README.md`；本仓库还没有 `CHANGELOG.md`，首次发版时按根 `Agents.md` 的格式新建。
- 同步上游：`git fetch upstream && git merge upstream/main`。冲突按根 `Agents.md` 第 4 节交用户决策，推送只打 `origin`。
