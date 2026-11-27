# XNPlayer

[English](README_EN.md)

XNPlayer 是一个基于 mpvEx 的 Android 播放器项目，重点做了完整中文界面、扁平化 UI、mpv 0.42 + AVC 修复，以及一些针对网络播放的实用修正。

## 归档仓库专用说明（2026-11-27）

本仓库是 **XNPlayer v1.1.2 稳定版独立归档**，不是日常开发仓库。

### 归档身份

```text
源码提交：4972a8648f3f990f21366f04d183212e0f9ece64
源码性质：v1.1.2 源码快照
归档 tag：v1.1.2-archive
产物 Release：https://github.com/Tom0324/XNPlayer-v1.1.2-Archive/releases/tag/v1.1.2-artifacts-visible
```

### 明确保存的组件

```text
1. XNPlayer v1.1.2 App 源码
   - app/src/
   - build.gradle.kts
   - settings.gradle.kts
   - gradle/
   - docs/

2. v1.1.2 native 内核 AAR
   - app/libs/mpv-android-avcfix.aar
   - artifacts/XNPlayer-v1.1.2-mpv-android-avcfix.aar

3. v1.1.2 已签名 APK
   - artifacts/XNPlayer-v1.1.2-arm64-v8a-CNTrim.apk

4. 校验文件
   - SHA256SUMS.txt
   - artifacts/README.md
```

### v1.1.2 产物校验

```text
APK SHA256：
6058ea3142695d66f2414190c9ab007aecc1a459854060102c53fcce79fa05bf

AAR SHA256：
33092e1ff39517e79ee5eede509374170cf6e5d76fd6b60327f7c56f4461d35e
```

### 后续维护要用到哪些组件/仓库

本归档仓库只负责保存 v1.1.2 基线。后续升级 mpv / FFmpeg / libplacebo 时，按下面职责使用：

| 用途 | 地址 / 文件 |
|---|---|
| v1.1.2 稳定基线 | `https://github.com/Tom0324/XNPlayer-v1.1.2-Archive` |
| v1.1.2 APK/AAR 下载 | `https://github.com/Tom0324/XNPlayer-v1.1.2-Archive/releases/tag/v1.1.2-artifacts-visible` |
| v1.1.2 native AAR | `app/libs/mpv-android-avcfix.aar` |
| 当前 XNPlayer 主开发 | `https://github.com/Tom0324/XNPlayer` |
| AAR 构建仓库 | `https://github.com/Tom0324/mpv-android-fongmi` |
| 作者 mpv ISO 内核参考 | `https://github.com/NextPlayerCloud/mpv/tree/NeoPlayer` |
| 作者 mpv-android FongMi 配方 | `https://github.com/NextPlayerCloud/mpv-android/tree/fongmi` |
| 作者 AAR 封装参考 | `https://github.com/NextPlayerCloud/mpvlibAndroid/tree/mpv-fongmi` |
| 作者 FFmpeg 镜像 | `https://github.com/NextPlayerCloud/FFmpeg/tree/release-8.1-fongmi` |
| 当前 v1.3.0 ISO AAR | `https://github.com/Tom0324/mpv-android-fongmi/releases/tag/native-avcfix-mpv042-iso-neoplayer-ffmpeg8.1-fongmi-20261126` |

### 如何升级 v1.1.2 的内核

不要把新 AAR 直接覆盖到本归档仓库的 `main`。

推荐流程：

```text
1. 从本仓库复制/新建升级仓库，例如 XNPlayer-v1.1.2-mpv-upgrade
2. 在 mpv-android-fongmi 仓库构建新 AAR
3. 验证新 AAR 的 libmpv/libplayer/libffmpeg/JNI 与 AVC 补丁
4. 替换升级仓库里的 app/libs/mpv-android-avcfix.aar
5. 升版本
6. 云端构建 unsigned APK
7. 本地签名并发布新 Release
8. 本归档仓库保持不动
```

### 与 v1.3.0 AAR 是否会冲突

不会，原因如下：

```text
1. 本仓库 v1.1.2 AAR SHA256：
   33092e1ff39517e79ee5eede509374170cf6e5d76fd6b60327f7c56f4461d35e

2. 当前 v1.3.0 ISO AAR SHA256：
   693b481d0d8bc4466e02f5558774c538dd0bf8feb25d6f4e07a26470c010d702

3. 两者是不同文件、不同 Release、不同仓库职责。
4. v1.1.2 APK 已作为归档产物上传，v1.3.0 构建从未覆盖本仓库产物。
5. 所有产物都有 SHA256SUMS.txt 与 Release digest 可核对。
```

### Actions 红叉说明

本仓库 Actions 里两个 `Make release` 失败：

```text
45930403515
45931244624
```

失败点：

```text
Sign APKs
java.io.IOException: Tag number over 30 is not supported
```

原因是归档仓库没有原项目的签名 Secrets，GitHub Actions 试图重新云端签名源码构建产物时失败。

这不影响归档目标：

```text
- 不影响已上传的 v1.1.2 APK
- 不影响已上传的 v1.1.2 AAR
- 不影响源码快照
- 不影响 SHA256SUMS.txt
```

本仓库的 APK/AAR 是手工上传并校验过的 Release 资产，不依赖这两个 Actions 成功。

## 当前状态

最新 Release：

```text
https://github.com/Tom0324/XNPlayer/releases
```

当前 APK 基线：

```text
应用名：XNPlayer
ABI：arm64-v8a
签名：CN=Trim
mpv：v0.42.0
FFmpeg：n9.1
libplacebo：v7.387.0
AVC：已打 PTS patch
OpenList：不内置
```

## 这个仓库负责什么

本仓库负责组装最终 XNPlayer APK：

```text
- mpvEx UI 壳
- Android App 模块
- 完整中文资源与硬编码汉化
- 扁平化 UI
- WebDAV 网络播放列表修复
- WebDAV 播放列表真实文件名显示
- 添加/编辑连接整页布局
- Tab 显示开关与默认启动页
- 本地 AVC-fixed mpv AAR
- arm64-v8a 单 ABI 构建
- 最终 APK Release
```

## native 内核仓库

native 内核不在这个仓库重建。  
用于生成 AVC-fixed mpv AAR 的仓库是：

```text
https://github.com/Tom0324/mpv-android-fongmi
```

该仓库负责：

```text
- mpv v0.42.0
- FFmpeg n9.1
- libplacebo v7.387.0
- AVC PTS patch
- 输出 mpv-android-avcfix.aar
```

## OpenList 策略

本项目不内置 OpenList。

OpenList 使用独立 OpenList-Mobile APK。  
如需在播放器中访问，请添加 WebDAV：

```text
http://127.0.0.1:5244/dav
```

## ABI

当前只构建：

```text
arm64-v8a
```

不构建：

```text
armeabi-v7a
x86
x86_64
universal
```

## 版本号说明

当前 APK 仍继承 mpvEx 的 `versionName = 1.3.1-1`、`versionCode = 1312`。  
后续建议切换为 XNPlayer 自己的版本体系：

```text
v1.0.5 → versionCode 10005, versionName 1.0.5
v1.1.0 → versionCode 10100, versionName 1.1.0
v2.0.0 → versionCode 20000, versionName 2.0.0
```

规则：

```text
versionCode = major * 10000 + minor * 100 + patch
```

注意：

```text
只要 applicationId 与签名不变，并且 versionCode 大于 1312，就可以覆盖安装。
versionName 显示成 1.0.5 不影响覆盖安装。
```

## 文档

- `docs/REPO_ROLES.md` - 仓库职责与不可删除项
- `docs/CUSTOM_CHANGES.md` - 所有本地自定义修改
- `docs/CONFLICTS.md` - 与上游 mpvEx 合并时的冲突点
- `docs/MAINTENANCE.md` - 维护与同步流程
- `docs/VERSION_MATRIX.md` - 版本矩阵
- `docs/OPENLIST.md` - OpenList 策略

## 构建

主 workflow：

```text
.github/workflows/ui-shell-unsigned.yml
```

流程：

```text
1. checkout master
2. 使用本地 app/libs/mpv-android-avcfix.aar
3. 只构建 arm64-v8a
4. 上传 unsigned APK 到 Release asset
```

最终签名 APK 会发布到 XNPlayer Release。

## 不要删除

```text
- app/libs/mpv-android-avcfix.aar
- .github/workflows/ui-shell-unsigned.yml
- docs/
- Release assets
- Tom0324/mpv-android-fongmi 仓库
```

## 致谢

XNPlayer 基于许多优秀开源项目和上游成果构建。这里列出主要来源与用途。

### 直接基础

- [mpvEx](https://github.com/marlboro-advance/mpvEx)  
  App UI 与 Android 工程基础。XNPlayer 的界面骨架来自 mpvEx。

- [mpvKt](https://github.com/mpvKt/mpvKt)  
  Kotlin/Android 播放器上游项目之一，为 Compose UI 与 mpv 集成提供基础。

- [mpv / mpv-android](https://github.com/mpv-player/mpv)  
  核心播放器 engine 与 Android JNI 基础。XNPlayer 使用 mpv `v0.42.0` 并保留 AVC PTS patch。

- [FFmpeg](https://github.com/FFmpeg/FFmpeg)  
  音视频解码与处理基础。当前 native AAR 使用 `n9.1`。

- [libplacebo](https://github.com/haasn/libplacebo)  
  高质量视频渲染基础。当前 native AAR 使用官方稳定 `v7.387.0`。

### Android / UI

- [Jetpack Compose](https://developer.android.com/jetpack/compose)
- [Material 3](https://m3.material.io/)
- [AndroidX](https://developer.android.com/jetpack/androidx)
- [Kotlin](https://kotlinlang.org/)

### 本地 UI / 资源参考

- NeoPlayer 1.7.5 Beta3  
  部分中文字符串、颜色、主题、字体和界面布局参考来自用户提供的 Beta3 APK 反编译资源。当前项目只把这些作为本地 UI/文案参考，不等同于直接使用 Beta3 源码。

### 外部配套，不内置

- [OpenList-Mobile](https://github.com/OpenListTeam/OpenList-Mobile)  
  XNPlayer 不内置 OpenList。用户单独安装 OpenList-Mobile 后，可通过 WebDAV 地址访问：
  ```text
  http://127.0.0.1:5244/dav
  ```

- [OpenList](https://github.com/OpenListTeam/OpenList)  
  作为外部文件列表服务使用，不打包进 XNPlayer APK。

### 历史参考，当前主线不使用

- [AListLiteAndroid](https://github.com/Tom0324/AListLiteAndroid)  
  曾用于内置 OpenList 实验。当前方案不内置 OpenList，因此不进入主线。

完整致谢说明见：

```text
docs/ACKNOWLEDGEMENTS.md
```

