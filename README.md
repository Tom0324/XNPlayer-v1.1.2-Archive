# XNPlayer v1.1.2 Archive

[English](README_EN.md) · [Artifacts Release](https://github.com/Tom0324/XNPlayer-v1.1.2-Archive/releases/tag/v1.1.2-artifacts-visible) · [License](LICENSE)

> XNPlayer v1.1.2 稳定版的独立历史归档。本仓库保存该版本的源码快照、已签名 APK、原始 AAR 与校验文件；它不是当前开发仓库，也不参与任何当前构建链。

---

## 归档身份

| 项目 | 当前值 |
|---|---|
| 源码快照提交 | [`4972a8648f3f990f21366f04d183212e0f9ece64`](https://github.com/Tom0324/XNPlayer/commit/4972a8648f3f990f21366f04d183212e0f9ece64)（位于私有的 XNPlayer 主仓库） |
| 归档 tag | `v1.1.2-archive` |
| 产物 tag | [`v1.1.2-artifacts-visible`](https://github.com/Tom0324/XNPlayer-v1.1.2-Archive/releases/tag/v1.1.2-artifacts-visible) |
| 当前开发仓库 | [Tom0324/XNPlayer](https://github.com/Tom0324/XNPlayer)（私有） |
| 当前 native 工厂 | [Tom0324/mpv-android-fongmi](https://github.com/Tom0324/mpv-android-fongmi) |
| 定位 | 历史归档，只读使用；不要在 `main` 上继续升级 |

源提交 `4972a86` 存在于 XNPlayer 主仓库；本归档仓库是从该提交导出的源码快照，因此不包含该提交对象本身。

---

## 归档内容

本仓库保存：

```text
1. XNPlayer v1.1.2 App 源码快照
   - app/src/
   - build.gradle.kts
   - settings.gradle.kts
   - gradle/
   - docs/

2. v1.1.2 native AAR
   - app/libs/mpv-android-avcfix.aar
   - artifacts/XNPlayer-v1.1.2-mpv-android-avcfix.aar

3. v1.1.2 已签名 APK
   - artifacts/XNPlayer-v1.1.2-arm64-v8a-CNTrim.apk

4. 校验与说明文件
   - SHA256SUMS.txt
   - ARCHIVE_INFO.md
   - artifacts/README.md
```

---

## 产物与校验

Release：
[v1.1.2-artifacts-visible](https://github.com/Tom0324/XNPlayer-v1.1.2-Archive/releases/tag/v1.1.2-artifacts-visible)

| 资产 | 大小 | SHA256 |
|---|---:|---|
| `XNPlayer-v1.1.2-arm64-v8a-CNTrim.apk` | 29,865,309 B | `6058ea3142695d66f2414190c9ab007aecc1a459854060102c53fcce79fa05bf` |
| `XNPlayer-v1.1.2-mpv-android-avcfix.aar` | 17,324,928 B | `33092e1ff39517e79ee5eede509374170cf6e5d76fd6b60327f7c56f4461d35e` |

本地归档文件与 Release 资产的 SHA256 已核对一致。校验文件为：

```text
SHA256SUMS.txt
```

---

## v1.1.2 基线特征

| 项目 | 值 |
|---|---|
| 应用名 | XNPlayer |
| 架构 | `arm64-v8a` |
| 签名 | `CN=Trim` |
| mpv | v0.42.0 基线 + AVC PTS patch |
| FFmpeg | n9.1 基线 |
| libplacebo | v7.387.0 基线 |
| OpenList | 不内置 |
| WebDAV ISO | 该稳定版不支持 WebDAV ISO 显示 / 播放 |

这些版本属于 v1.1.2 历史基线，不代表当前 XNPlayer 或当前 AAR 的构建目标。

---

## 与当前构建链的关系

本归档仓库**不被任何当前构建流程依赖**：

- 当前 XNPlayer 使用 [Tom0324/mpv-android-fongmi](https://github.com/Tom0324/mpv-android-fongmi) 产出的新 AAR。
- 当前 native AAR 与 v1.1.2 AAR 是不同文件、不同 Release、不同职责。
- 当前 v1.5.0 的 HW+ 连播修复、ISO 支持、EOF frame reset 等都不在这个归档中。
- 不要把新 AAR 覆盖进本仓库的 `main`。

如果需要从 v1.1.2 基线升级内核，推荐：

1. 从本归档复制或新建一个升级仓库。
2. 在 `mpv-android-fongmi` 构建新 AAR。
3. 验证 JNI、AVC、ISO 与 HW+ 标记。
4. 在升级仓库替换 AAR 并升版本。
5. 云端构建 unsigned APK。
6. 本地签名并发布新 Release。
7. 本归档仓库保持不动。

---

## Actions 红叉说明

本仓库历史上有两个 `Make release` 失败运行。原因是归档仓库没有原项目签名 Secrets，云端重新签名源码构建产物时失败。

这不影响归档目标：

```text
- 不影响已上传的 v1.1.2 APK
- 不影响已上传的 v1.1.2 AAR
- 不影响源码快照
- 不影响 SHA256SUMS.txt
```

归档 APK/AAR 是手工上传并校验过的 Release 资产，不依赖这些 Actions 成功。

---

## 来源与链接核实

| 项目 | 链接 | 用途 | 当前状态 |
|---|---|---|---|
| XNPlayer 主仓库（历史源） | [Tom0324/XNPlayer](https://github.com/Tom0324/XNPlayer) | v1.1.2 源码来源 | 私有，当前主开发仓库 |
| v1.1.2 归档仓库 | [Tom0324/XNPlayer-v1.1.2-Archive](https://github.com/Tom0324/XNPlayer-v1.1.2-Archive) | 历史归档 | 当前仓库 |
| 当前 native 工厂 | [Tom0324/mpv-android-fongmi](https://github.com/Tom0324/mpv-android-fongmi) | 当前 AAR 构建 | 当前构建依赖，非本归档依赖 |
| mpvEx | [marlboro-advance/mpvEx](https://github.com/marlboro-advance/mpvEx) | App UI 上游 | 历史 UI 基线 |
| mpvKt | [abdallahmehiz/mpvKt](https://github.com/abdallahmehiz/mpvKt) | Compose / mpv 上游 | 历史参考 |
| mpv | [mpv-player/mpv](https://github.com/mpv-player/mpv) | 播放引擎上游 | 上游参考 |
| FFmpeg | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) | 音视频解码上游 | 上游参考 |
| libplacebo | [haasn/libplacebo](https://github.com/haasn/libplacebo) | 渲染上游 | 上游参考 |
| OpenList | [OpenListTeam/OpenList](https://github.com/OpenListTeam/OpenList) | 外部文件列表服务 | 不内置 |
| OpenList-Mobile | [OpenListTeam/OpenList-Mobile](https://github.com/OpenListTeam/OpenList-Mobile) | 独立 Android 服务 | 不内置 |

历史配方参考（只说明来源，不参与本归档构建）：

- [NextPlayerCloud/mpv @ NeoPlayer](https://github.com/NextPlayerCloud/mpv/tree/NeoPlayer)
- [NextPlayerCloud/mpv-android @ fongmi](https://github.com/NextPlayerCloud/mpv-android/tree/fongmi)
- [NextPlayerCloud/mpvlibAndroid @ mpv-fongmi](https://github.com/NextPlayerCloud/mpvlibAndroid/tree/mpv-fongmi)
- [NextPlayerCloud/FFmpeg @ release-8.1-fongmi](https://github.com/NextPlayerCloud/FFmpeg/tree/release-8.1-fongmi)

---

## 私有化影响

本仓库是历史归档，**不是任何当前仓库的构建依赖**。

改成 private 后：

- 当前 XNPlayer 构建不受影响。
- 当前 native AAR 构建不受影响。
- OpenList-Mobile 构建不受影响。
- 归档 Release 页面与 APK / AAR 直链仅授权用户可访问。
- 匿名用户无法再下载 v1.1.2 归档资产。

如果这些历史产物仅自用，可以直接私有化。

---

## 维护原则

1. 本仓库只保留 v1.1.2 基线，不继续升级。
2. 不覆盖 `app/libs/mpv-android-avcfix.aar`。
3. 不修改归档 Release 资产。
4. 所有校验以 `SHA256SUMS.txt` 与 Release digest 为准。
5. 新功能在新仓库开发，不在归档仓库继续提交。

## License

本项目使用 [Apache License 2.0](LICENSE)。第三方依赖与上游项目许可以其各自仓库为准。
