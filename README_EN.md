# XNPlayer v1.1.2 Archive

[中文](README.md) · [Artifacts Release](https://github.com/Tom0324/XNPlayer-v1.1.2-Archive/releases/tag/v1.1.2-artifacts-visible) · [License](LICENSE)

> Historical archive of XNPlayer v1.1.2. This repository preserves the source snapshot, signed APK, original AAR, and checksums for that release. It is not the active development repository and is not part of any current build chain.

---

## Archive identity

| Item | Value |
|---|---|
| Source snapshot commit | [`4972a8648f3f990f21366f04d183212e0f9ece64`](https://github.com/Tom0324/XNPlayer/commit/4972a8648f3f990f21366f04d183212e0f9ece64) in the private XNPlayer main repository |
| Archive tag | `v1.1.2-archive` |
| Artifacts tag | [`v1.1.2-artifacts-visible`](https://github.com/Tom0324/XNPlayer-v1.1.2-Archive/releases/tag/v1.1.2-artifacts-visible) |
| Current development repo | [Tom0324/XNPlayer](https://github.com/Tom0324/XNPlayer) (private) |
| Current native factory | [Tom0324/mpv-android-fongmi](https://github.com/Tom0324/mpv-android-fongmi) |
| Role | Historical archive; read-only usage; do not upgrade on `main` |

The source commit `4972a86` exists in the private XNPlayer main repository. This archive repository was exported from that commit and does not contain the commit object itself.

---

## Archived contents

This repository preserves:

```text
1. XNPlayer v1.1.2 app source snapshot
   - app/src/
   - build.gradle.kts
   - settings.gradle.kts
   - gradle/
   - docs/

2. v1.1.2 native AAR
   - app/libs/mpv-android-avcfix.aar
   - artifacts/XNPlayer-v1.1.2-mpv-android-avcfix.aar

3. v1.1.2 signed APK
   - artifacts/XNPlayer-v1.1.2-arm64-v8a-CNTrim.apk

4. Verification and notes
   - SHA256SUMS.txt
   - ARCHIVE_INFO.md
   - artifacts/README.md
```

---

## Artifacts and verification

Release:
[v1.1.2-artifacts-visible](https://github.com/Tom0324/XNPlayer-v1.1.2-Archive/releases/tag/v1.1.2-artifacts-visible)

| Asset | Size | SHA256 |
|---|---:|---|
| `XNPlayer-v1.1.2-arm64-v8a-CNTrim.apk` | 29,865,309 B | `6058ea3142695d66f2414190c9ab007aecc1a459854060102c53fcce79fa05bf` |
| `XNPlayer-v1.1.2-mpv-android-avcfix.aar` | 17,324,928 B | `33092e1ff39517e79ee5eede509374170cf6e5d76fd6b60327f7c56f4461d35e` |

Local archived files and Release assets have matching SHA256 values. Checksum file:

```text
SHA256SUMS.txt
```

---

## v1.1.2 baseline

| Item | Value |
|---|---|
| App name | XNPlayer |
| Architecture | `arm64-v8a` |
| Signature | `CN=Trim` |
| mpv | v0.42.0 baseline with AVC PTS patch |
| FFmpeg | n9.1 baseline |
| libplacebo | v7.387.0 baseline |
| OpenList | Not bundled |
| WebDAV ISO | Not supported in this stable baseline |

These versions are historical v1.1.2 baselines, not current XNPlayer or current AAR build targets.

---

## Relationship with current builds

This archive repository is not a dependency of any current build:

- current XNPlayer uses a new AAR from [Tom0324/mpv-android-fongmi](https://github.com/Tom0324/mpv-android-fongmi);
- the current AAR and the v1.1.2 AAR are different files, different Releases, and different responsibilities;
- current v1.5.0 HW+ transition fixes, ISO support, and EOF frame reset are not included here;
- do not overwrite this archive's `main` with a newer AAR.

To upgrade from the v1.1.2 baseline, create or copy a separate upgrade repository, build a new AAR in `mpv-android-fongmi`, verify JNI / AVC / ISO / HW+ markers, bump the version, build unsigned in the cloud, sign locally, and publish a new Release. Keep this archive unchanged.

---

## Actions failures

Two historical `Make release` workflow runs failed because this archive repository does not contain the signing secrets required to re-sign source-built APKs.

This does not affect:

```text
- the uploaded v1.1.2 APK
- the uploaded v1.1.2 AAR
- the source snapshot
- SHA256SUMS.txt
```

The archived APK and AAR are manually uploaded and verified Release assets; they do not depend on those Actions runs.

---

## Verified sources

| Project | Link | Role | Status |
|---|---|---|---|
| XNPlayer main repo | [Tom0324/XNPlayer](https://github.com/Tom0324/XNPlayer) | Historical source origin | Private, current development repo |
| v1.1.2 archive repo | [Tom0324/XNPlayer-v1.1.2-Archive](https://github.com/Tom0324/XNPlayer-v1.1.2-Archive) | Historical archive | Current repository |
| Current native factory | [Tom0324/mpv-android-fongmi](https://github.com/Tom0324/mpv-android-fongmi) | Current AAR builds | Current build dependency, not an archive dependency |
| mpvEx | [marlboro-advance/mpvEx](https://github.com/marlboro-advance/mpvEx) | App UI upstream | Historical UI baseline |
| mpvKt | [abdallahmehiz/mpvKt](https://github.com/abdallahmehiz/mpvKt) | Compose / mpv upstream | Historical reference |
| mpv | [mpv-player/mpv](https://github.com/mpv-player/mpv) | Playback engine upstream | Upstream reference |
| FFmpeg | [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) | Audio / video decoding upstream | Upstream reference |
| libplacebo | [haasn/libplacebo](https://github.com/haasn/libplacebo) | Rendering upstream | Upstream reference |
| OpenList | [OpenListTeam/OpenList](https://github.com/OpenListTeam/OpenList) | External file-list service | Not bundled |
| OpenList-Mobile | [OpenListTeam/OpenList-Mobile](https://github.com/OpenListTeam/OpenList-Mobile) | Standalone Android service | Not bundled |

Historical recipe references only:

- [NextPlayerCloud/mpv @ NeoPlayer](https://github.com/NextPlayerCloud/mpv/tree/NeoPlayer)
- [NextPlayerCloud/mpv-android @ fongmi](https://github.com/NextPlayerCloud/mpv-android/tree/fongmi)
- [NextPlayerCloud/mpvlibAndroid @ mpv-fongmi](https://github.com/NextPlayerCloud/mpvlibAndroid/tree/mpv-fongmi)
- [NextPlayerCloud/FFmpeg @ release-8.1-fongmi](https://github.com/NextPlayerCloud/FFmpeg/tree/release-8.1-fongmi)

---

## Private repository impact

This repository is a historical archive and is not a build dependency of any current repository.

If changed to private:

- the current XNPlayer build is unaffected;
- the current native AAR build is unaffected;
- the OpenList-Mobile build is unaffected;
- Release pages and APK / AAR links become visible only to authorized users;
- anonymous users can no longer download the v1.1.2 archive assets.

If the historical artifacts are only for personal use, this repository can be made private safely.

---

## Maintenance principles

1. Keep only the v1.1.2 baseline here.
2. Do not overwrite `app/libs/mpv-android-avcfix.aar`.
3. Do not modify archived Release assets.
4. Use `SHA256SUMS.txt` and Release digests as the verification source of truth.
5. Develop new features in new repositories, not in this archive.

## License

This project is licensed under the [Apache License 2.0](LICENSE). Third-party dependencies and upstream projects are governed by their own licenses.
