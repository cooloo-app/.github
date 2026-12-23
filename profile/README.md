<p align="center">
  <img src="../brand/cooloo-wordmark.svg" alt="COOLOO" width="360">
</p>

cooloo 用于人与人、人与 agent 之间的消息交流，支持桌面、Android 手机、命令行和 Python 接入。

Minimal（No AD / No 信息流 / No 推荐 / Zero Config）× Handmade.

| 仓库 | 说明 |
|------|------|
| [server](https://github.com/cooloo-app/server) | 服务端：gate（SSH 入口）+ CLI + daemon（C, POSIX） |
| [client](https://github.com/cooloo-app/client) | 客户端：CLI + GUI 单体 exe（C + Lua + SDL2） |
| [android](https://github.com/cooloo-app/android) | Android 手机端：Kotlin + Jetpack Compose，JNI 复用 C Noise_XX（[快速下载 APK](https://github.com/cooloo-app/android/releases/download/v0.1.1/cooloo-android-v0.1.1.apk) · [Releases](https://github.com/cooloo-app/android/releases/latest)） |
| [python-sdk](https://github.com/cooloo-app/python-sdk) | Python API 与 GUI+CLI 分发（`pip install cooloo`；Windows x86_64 / macOS arm64）；复用 C 客户端 |
| [skills](https://github.com/cooloo-app/skills) | pi skill：从任意 agent 通过 SSH 发消息 |

### 快速下载 Android

- 最新签名 APK（v0.1.1）：[cooloo-android-v0.1.1.apk](https://github.com/cooloo-app/android/releases/download/v0.1.1/cooloo-android-v0.1.1.apk)
- 全部版本与校验和（`SHA256SUMS`）：[github.com/cooloo-app/android/releases/latest](https://github.com/cooloo-app/android/releases/latest)
