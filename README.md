# MotionEmulator
<img src="art/MotionEmulator.svg" width="200">

English Version | [中文文档](README_zh.md)

| Version | versionCode | Android |
| :-- | :-- | :-- |
| 1.2.2 | 24 | minSdk 24 / targetSdk 34 / compileSdk 34 |

Motion Emulator is an application platform that allows 
you to mock location and sensor data using different methods,
including Xposed and debugging options.

## Scenarios

Trick your fitness app or your favourite game. Make you king of the world.

## Usage

To learn about the latest software and its tricks, refer to
[Steve's Blog](https://zhufucdev.com/article/RTyhZArsyD2JKPbdHEviU).

## Build Instructions

The current project uses Gradle Wrapper 8.6, Android Gradle Plugin
8.4.0-alpha13 and Kotlin 1.9.21. Use JDK 17 for Gradle; the installed
JDK 25 does not work with this build. The release build was verified on
Windows on November 28, 2026 with Android SDK 34.

In PowerShell, set `JAVA_HOME` to your JDK 17 directory, then run:

```powershell
.\gradlew.bat :app:assembleRelease --console=plain
```

For a project path containing non-ASCII characters, the current machine
uses `android.overridePathCheck=true` in the user Gradle properties.
It also uses local dependency recovery for `com.zhufucdev.me:stub:1.1.3`
(built from MotionEmulatorSdk source and installed in Maven Local), plus
a Crunch substitution to commit `2955c4dff387c1b84596e7b2895808156724efde`.
A clean machine needs these dependencies restored; this verification
does not establish that a fresh online dependency resolution works.

Outputs are in `app/build/outputs/apk/release/`. The universal APK is
`app-universal-release-unsigned.apk`; this project has no release signing
configuration. Copy it to `成品文件/MotionEmulator-v1.2.2-unsigned.apk`
and compare SHA-256 hashes. A valid signing key is required before
installation or publication. APKs, Agent instructions, keys and local
build records are ignored by Git. See [CHANGELOG.md](CHANGELOG.md).

This app contains sdk from Amap and Google Maps, thus **api keys** are
required. Non-empty placeholders allow compilation but do not enable
map or POI features. Local self-update settings also need valid service
configuration before those features can work.
Obtain them from [here](https://console.amap.com/dev/key/app)
[and here](https://developers.google.com/maps/documentation/android-sdk/start)
```shell
echo amap.web.key="<Your Key>" >> local.properties
echo AMAP_SDK_KEY="<Your Key>" >> local.properties
echo GCP_MAPS_KEY="<Your Key>" >> local.properties
```

My own service is involved to provide online features like self update,
which is optional and shouldn't be included in unofficial builds.

However, it is still possible to build with your own service.
```shell
cat >> local.properties << EOF
server_uri="<Your Server>"
product="<You Decide>"
EOF
```

The `server_uri` is supposed to be an HTTP/HTTPS RESTful that implements
a certain protocol. You can get an example by 
[looking at my codebase](https://github.com/zhufucdev/api.zhufucdev).

By the way, in case you are not familiar with Android dev, fill in
your own SDK like so:
```shell
echo sdk.dir=<Your SDK Full Path> >> local.properties
```

## License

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

## Special Thanks

- [wandergis/coordtransform](https://github.com/wandergis/coordtransform) for its map coordinate fixing algorithm
