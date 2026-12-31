# Windows AMD64 二进制依赖清单与编译指南

本文件记录 `bin/Windows/AMD64/` 下所有预编译二进制的来源、版本与可复现的编译方式，对应 Issue #53 / #55。所有更新的二进制均直接取自对应上游官方发行包，不使用未经来源确认的本地替换件。

> **维护原则**：本工具用于制作/解包手机系统镜像，任何二进制升级都必须先验证与 `run.py`、`src/fspatch.py`、`src/contextpatch.py` 的调用参数及产出格式兼容，避免因 `fs_config` / `file_contexts` 语义变化生成不可用的镜像。

## 当前版本与来源

| 文件 | 当前版本 | 上游来源 | 备注 |
| --- | --- | --- | --- |
| `brotli.exe` | 1.2.1 | [google/brotli](https://github.com/google/brotli) `v1.2.1` `brotli-x64-windows-static.zip` | `-j` 为 `--rm`，与 `run.py` 用法兼容；压缩产物与 1.0.9 逐字节一致且双向可解压 |
| `busybox.exe` | 1.39.0-FRP-6354-g5f09fb446 | [BusyBox for Windows (frippery)](https://frippery.org/busybox/) 官网 `busybox64u.exe` | Unicode 64 位；ramdisk 打包流程与 1.37.0 一致 |
| `cygwin1.dll` | Cygwin 3.6.10-1 | [sekaiacg/erofs-tools](https://github.com/sekaiacg/erofs-tools) `v1.9.4-261112` Cygwin_x86_64 包 | 与保留的 `extract.erofs.exe` 及新版 `mkfs.erofs.exe` 均已验证兼容 |
| `mkfs.erofs.exe` | erofs-utils v1.9.4-gf36cadb5 | [sekaiacg/erofs-tools](https://github.com/sekaiacg/erofs-tools) `v1.9.4-261112` Cygwin_x86_64 包 | 与上一版在 TIK 参数下产出逐字节一致（含 `-E legacy-compress`） |
| `extract.erofs.exe` | erofs-utils 1.8.10-gee46dd74 / extract.erofs 1.0.7-2512171911 | [sekaiacg/erofs-utils](https://github.com/sekaiacg/erofs-utils) `v1.8.10-251217` | **暂不升级**，见下方说明 |
| `mke2fs.exe` | 1.47.2 (android-platform-15.0.0_r5-314-ga1f793f6b) | [Android SDK platform-tools](https://developer.android.com/studio/releases/platform-tools) 37.0.3 | ext4 超级块特性/尺寸与 1.46.6 一致 |
| `zstd.exe` | 1.6.0 | [facebook/zstd](https://github.com/facebook/zstd) `v1.6.0` `zstd-v1.6.0-win64.zip` | 压缩产物与 1.5.5 逐字节一致且双向可解压 |
| `cpio.exe` | GNU cpio | [GNU cpio](https://savannah.gnu.org/projects/cpio/) | |
| `dtc.exe` | DTC 1.6.0-Android-build | [dgibson/dtc](https://github.com/dgibson/dtc) | |
| `e2fsdroid.exe` | AOSP e2fsprogs contrib | [AOSP external/e2fsprogs](https://android.googlesource.com/platform/external/e2fsprogs/) | |
| `make_ext4fs.exe` | android-tools / make_ext4fs | [jamflux/make_ext4fs](https://github.com/jamflux/make_ext4fs) | |
| `img2simg.exe`, `lpmake.exe` | AOSP libsparse / liblp | [Rprop/aosp15_partition_tools](https://github.com/Rprop/aosp15_partition_tools/tree/main/windows_x86) | |
| `mkfs.f2fs.exe`, `sload.f2fs.exe` | f2fs-tools 1.15.0 | [jaegeuk/f2fs-tools](https://github.com/jaegeuk/f2fs-tools) | |
| `magiskboot.exe` | Magisk | [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk) | |
| `mv.exe` | GNU coreutils | [MSYS2 coreutils](https://packages.msys2.org/package/coreutils) | 仅 Windows 平台辅助使用 |

## 关于 `extract.erofs.exe` 暂不升级

`sekaiacg/erofs-tools` `v1.9.3-261112` / `v1.9.4-261112` 中的 `extract.erofs.exe` 已升级到 v2.0.0，经实测存在两处与 TIK 不兼容的行为变更：

1. 生成的 `*_fs_config` 与 `*_file_contexts` 路径不再带分区名前缀（例如由 `mi_product/etc/build.prop` / `/mi_product/etc/build\.prop` 变为 `/etc/build.prop` / `/etc/build\.prop`），且 `*_fs_options` 改名为 `*_mkfs_options`。`src/fspatch.py` 与 `src/contextpatch.py` 会按带分区名前缀的路径匹配原配置，直接使用会导致原有权限与 SELinux 标签全部丢失并被猜测值替代。
2. 在真实 `system_dlkm.img` 上解包失败（退出码 7），而 1.0.7 正常完成。

因此本次保留 `extract.erofs.exe` 与 `v1.8.10-251217` 配套。后续升级前需要同步改造解包配置生成、patch 与打包链路，并做完整镜像回归测试。

## MSYS2 UCRT64 参考编译环境

以下编译命令以 MSYS2 UCRT64（`ucrt64.exe`）为例，适用于 `bin/Windows/AMD64`。

```bash
# 基础工具链
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake \
  mingw-w64-ucrt-x86_64-make autoconf automake libtool pkgconf \
  mingw-w64-ucrt-x86_64-zlib mingw-w64-ucrt-x86_64-lz4 \
  mingw-w64-ucrt-x86_64-zstd mingw-w64-ucrt-x86_64-brotli
export PREFIX=/ucrt64
```

### brotli.exe

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DBROTLI_BUILD_CLI=ON \
  -DCMAKE_INSTALL_PREFIX=$PREFIX
cmake --build build --config Release
```

### zstd.exe

```bash
make -C programs zstd
```

### cpio.exe

```bash
./configure --prefix=$PREFIX --disable-nls --enable-largefile
make && make install
```

### dtc.exe

```bash
make PREFIX=$PREFIX
```

### mkfs.f2fs.exe / sload.f2fs.exe

```bash
autoreconf -fi
./configure --prefix=$PREFIX --disable-nls
make && make install
```

### e2fsdroid.exe / mke2fs.exe

优先直接使用 Android SDK platform-tools 提供的 `mke2fs.exe`；如需从源码构建，使用 AOSP `external/e2fsprogs` 在 Android 构建环境中分别编译 `mke2fs` 与 `contrib/android/e2fsdroid`（依赖 `libext2fs`、`libsparse`）。

### img2simg.exe / lpmake.exe

来自 AOSP `system/core/libsparse`（`img2simg`）与 `system/core/fs_mgr/liblp`（`lpmake`），可使用 [Rprop/aosp15_partition_tools](https://github.com/Rprop/aosp15_partition_tools/tree/main/windows_x86) 提供的 Windows 预编译产物，或在 AOSP 环境中编译。

### cygwin1.dll / mkfs.erofs.exe / extract.erofs.exe

Cygwin 版本由 [sekaiacg/erofs-tools](https://github.com/sekaiacg/erofs-tools) 的 GitHub Actions 统一构建发布，下载对应 release 的 `*-Cygwin_x86_64.zip` 即可；`cygwin1.dll` 必须与同包内的 Cygwin 可执行文件一同替换/验证。
