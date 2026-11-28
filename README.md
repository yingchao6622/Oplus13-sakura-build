# Oplus13-sakura-build

Sakura Kernel（一加 13）的公开编译仓库。源码在私有仓库，这里只放编译流程，并发布 Release。

- 编译：Actions →「编译内核 (OnePlus 13)」→ Run workflow，`SRC_REF` 填要编译的分支或提交（`main` / `dev`），`RELEASE_TAG` 留空只编译
- 发版：`RELEASE_TAG` 填 `v0.1.0-betaN`（源码里要有 `release/v0.1.0-betaN.md`），会在这个仓库建 tag 并发 Release，附刷机包、模块 zip 和日志 App
- 需要的配置：Actions secret `SRC_TOKEN`（对源码仓库只读的 fine-grained token），Actions variable `SRC_REPO`
- `.github/workflows/` 是源码仓库同名文件的副本，改编译流程时两边一起改

下载请到 [Releases](../../releases)。
