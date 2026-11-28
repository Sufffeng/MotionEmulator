# MotionEmulator

<img src="art/MotionEmulator.svg" width="200">

[English Version](README.md) | 中文文档

| 版本 | versionCode | Android |
| :-- | :-- | :-- |
| 1.2.2 | 24 | minSdk 24 / targetSdk 34 / compileSdk 34 |

Motion Emulator是个模拟连续定位和传感器变化的应用平台。
它支持多种方式，如Xposed和开发者选项。

## 使用场景

如果你是不幸的中国大学生，或许体验过 _校园跑_ 

尽管教职工总希望我们在夕阳下跑阳光长跑，我想做些有创造性的事情来让生活更轻松一点

## 使用方法

要了解最新、最全面的使用方法和注意事项，请参阅[Steve的博客](https://zhufucdev.com/article/G1lNhmtzI5-RQnVmYEbXm)

## 构建指南

当前项目使用 Gradle Wrapper 8.6、Android Gradle Plugin 8.4.0-alpha13 和 Kotlin 1.9.21。
Gradle 使用 JDK 17，本机 JDK 25 无法完成该构建。2026-11-28 已在 Windows、Android SDK 34 环境验证 release 构建通过。

在 PowerShell 将 `JAVA_HOME` 设置为自己的 JDK 17 路径，再执行：

```powershell
.\gradlew.bat :app:assembleRelease --console=plain
```

中文项目路径在本机通过用户 Gradle 配置 `android.overridePathCheck=true` 处理。
本机另有依赖恢复：`com.zhufucdev.me:stub:1.1.3` 由 MotionEmulatorSdk 源码构建并安装到 Maven Local，
Crunch 替换为提交 `2955c4dff387c1b84596e7b2895808156724efde`。
新环境需要先恢复这些依赖；本次验证不代表全新机器能够直接在线解析全部依赖。

产物位于 `app/build/outputs/apk/release/`。通用包为 `app-universal-release-unsigned.apk`，
Gradle 默认不配置 release 签名。签名顺序为 Android SDK `zipalign` 对齐、`apksigner sign` 使用长期保留的项目密钥签名，
再执行 `apksigner verify --verbose --print-certs` 并复核对齐。

2026-11-28 的本机通用包已使用本 fork 独立的 RSA 3072 证书签名，可安装文件为
`成品文件/MotionEmulator-v1.2.2.apk`，v2/v3 签名、证书、对齐和版本校验均通过；
未签名原始包以 `-unsigned` 后缀保留。不同证书的版本无法直接覆盖升级，后续更新应始终使用同一项目密钥。
签名私密材料保存在已忽略的本机 `signing/` 目录，不随源码分发，本次没有创建新的正式版本。
APK、Agent 指令、密钥和本地构建记录均被 Git 忽略。变更记录见 [CHANGELOG.md](CHANGELOG.md)。

地图 Key 使用非空占位值可通过编译，但地图与 POI 功能不可用；自更新功能也需要真实可用的服务配置。

项目使用了高德地图和Google Maps的API，你得申请些自己的，网址在[这儿](https://console.amap.com/dev/key/app)和
[这儿](https://developers.google.com/maps/documentation/android-sdk/start)

申请完别忘了做些事情
```shell
echo amap.web.key="<Your Key>" >> local.properties
echo AMAP_SDK_KEY="<Your Key>" >> local.properties
echo GCP_MAPS_KEY="<Your Key>" >> local.properties
```

我的私有服务被用来提供一些在线特性，例如自检查更新。这些服务是可选的，并且不会被包括在
第三方构建中。

但还是可以用你自己的服务来构建的
```shell
cat >> local.properties << EOF
server_uri="<Your Server>"
product="<You Decide>"
EOF
```

`server_uri`是一个HTTP/HTTPS的RESTful API，它实现了特定的一些协议。你可以通过
[查看我的代码库](https://github.com/zhufucdev/api.zhufucdev)来了解这是一个怎样的协议。

顺便说一句，万一你不熟悉Android开发，你要把自己的SDK填进去，就像这样：
```shell
echo sdk.dir=<Your SDK Full Path> >> local.properties
```

## 营业执照

```
Copyright 2022-2023 zhufucdev

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

## 特别鸣谢

- [wandergis/coordtransform](https://github.com/wandergis/coordtransform) 的地图坐标系转化算法
