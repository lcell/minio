# 编译出包 / Build and package MinIO

社区版 MinIO 目前只提供源码。本目录和相关脚本用于从源码编译 MinIO，并产出与历史官方
Release 相同命名和布局的二进制与安装包。

The community edition of MinIO is distributed as source only. These scripts build
MinIO from source and produce binaries and packages that follow the naming and
layout of the historical official releases.

## 产物 / Artifacts

输出目录 `dist/`（可用 `DIST_DIR` 环境变量修改）：

| 类型 | 文件名 |
| --- | --- |
| Linux 二进制 | `minio.linux-amd64.<LABEL>`、`minio.linux-arm64.<LABEL>`、`minio.linux-ppc64le.<LABEL>` |
| macOS 二进制 | `minio.darwin-amd64.<LABEL>`、`minio.darwin-arm64.<LABEL>` |
| Windows 二进制 | `minio.windows-amd64.<LABEL>.exe` |
| deb | `minio_<版本>_amd64.deb`、`minio_<版本>_arm64.deb`、`minio_<版本>_ppc64el.deb` |
| rpm | `minio-<版本>-1.x86_64.rpm`、`minio-<版本>-1.aarch64.rpm`、`minio-<版本>-1.ppc64le.rpm` |
| apk | `minio_<版本>_x86_64.apk`、`minio_<版本>_aarch64.apk`、`minio_<版本>_ppc64le.apk` |
| 校验和 | 每个文件对应一个 `<文件名>.sha256sum`，另有汇总 `sha256sums.txt` |

- `<LABEL>`：HEAD 正好位于 `RELEASE.<时间戳>` 形式的 tag 上时为该 tag（二进制内版本为
  `RELEASE.<时间戳>`）；否则为 `DEVELOPMENT.<提交时间 UTC>`。
- `<版本>`：标签中的时间戳去掉分隔符再加 `.0.0`，例如 `RELEASE.2025-09-07T16-13-09Z`
  对应 `20250907161309.0.0`。
- deb/rpm/apk 内容与官方包一致：`/usr/local/bin/minio` 和 `/lib/systemd/system/minio.service`。
  安装包不会创建 `minio-user` 用户和 `/etc/default/minio`，与官方包相同，需要按官方文档自行准备。

## 本地构建 / Local build

需要 Go（版本见 `go.mod`）、git、bash 和 [nFPM](https://nfpm.goreleaser.com)：

```sh
NFPM_VERSION=2.49.2
curl -sSfL -o /tmp/nfpm.tar.gz \
  "https://github.com/goreleaser/nfpm/releases/download/v${NFPM_VERSION}/nfpm_${NFPM_VERSION}_Linux_x86_64.tar.gz"
sudo tar -xzf /tmp/nfpm.tar.gz -C /usr/local/bin nfpm

make package            # 或 bash buildscripts/package.sh
ls dist/
```

可选环境变量：`TARGETS`（如 `TARGETS="linux/amd64 linux/arm64"`）、`PKG_FORMATS`
（默认 `deb rpm apk`）、`DIST_DIR`、`RELEASE_LABEL`、`PKG_VERSION`、`NFPM`。

## GitHub Actions

工作流 `.github/workflows/package.yml`（名称 **Build packages**）：

1. **手动触发**：仓库页面 → Actions → Build packages → Run workflow，可选择分支，
   并可修改 `targets`。注意：`workflow_dispatch` 只有在该工作流文件进入默认分支
   （master）后才会出现在页面上。
2. **推送 tag 触发**：`git tag RELEASE.<时间戳> && git push origin RELEASE.<时间戳>`。

产物位置：

- 两种触发方式都会把 `dist/` 上传为该次运行的 artifact，名称为
  `minio-packages-<分支或 tag 名>`，在运行页面底部 Artifacts 下载。
- 由 tag 触发时，还会把全部产物附加到本仓库中该 tag 对应的 GitHub Release；
  如果 Release 不存在会自动创建。
