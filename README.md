# Sakura Kernel · OnePlus 13 (`sm8750`)

面向一加 13（`PJZ110` / `CPH2649` / `CPH2653` / `CPH2655`，ColorOS / OxygenOS 16 & 17，GKI `android15-6.6`）的日用省电、内存压缩与后台保活内核公开编译/发版仓库。

> 下载请前往 [Releases](../../releases)。

## 核心特性

- **0 KMI 破损（硬门禁）**：基于一加官方 `sm8750` 内核合并最新 Google ACK 安全更新（`6.6.143`），每次编译强制校验全部 9,884 个受保护 GKI/厂商符号 CRC **0 变化、0 缺失**，原厂 `system_dlkm` / `vendor_dlkm`（含官方风驰调度、相机、Wi-Fi 与一加 F2FS 免清 data）完整加载。
- **memcomp 内存压缩 + 原生 SDDC v2 + ZMS**：替代 ZRAM，支持 `lz4`（私有 v1.11.1 加速）/ `zstd`（私有 v1.5.7 加速，4 KiB 短块优化）/ `lz4kd` / `lz4kds` 运行时免重启热切换、2 线程 `kcompressd` 异步压缩、原生算法无关去重/差分（SDDC v2，双 Slab 省 >55% 元数据 + 前台直回收零延迟 + 读写全校验，实测 `zstd + SDDC` 净压缩比达 **4.16×**）、按应用免压缩与冷页写回闪存（ZMS）。
- **Root 与安全隐蔽**：内置 BakaSU + SUSFS v2.4.0（含 Unicode Bypass Fix、编译期静默日志）+ `/proc/config.gz` 脱敏 + Baseband-Guard（BBG）防砖分区保护 + `TMPFS_XATTR`/`POSIX_ACL`（支持 Mountify）。
- **调度、存储与网络增强**：AutoFDO + ThinLTO、Lazy RCU、省电 workqueue、SM_IDLE、F2FS 后台 GC 低优先级 + ATGC/GC_MERGE、内置 **NTFS3**（含 LZX/XPRESS，OTG 外接 NTFS 硬盘直读直写）、可选 KMI-safe BORE 6.6、ADIOS / BFQ I/O 调度、BBRv3 / BBR / CAKE / PIE / `IP_SET` / IPv6 NAT / TTL-HL、`/dev/ntsync`（Winlator/Wine 同步原语）。
- **配套工具**：
  - `sakura` KSU 模块（带 WebUI）：调度省电 + ColorOS 16/17 深度保活（含 ColorOS 17 Osense DecisionMaker 水位放宽）+ 内存/SDDC/网络/I/O 一站式开关与一键还原。
  - 可选 `ReKernelX`（NoActive 专用）与 `ReKernel`（Freezeit 专用）同版本模块。
  - `oplus13-logcollector` 一键日志诊断 App。

## 刷机与升级指南

1. **首次刷入**：
   - 务必先备份原厂 `boot.img`（出问题可随时 `fastboot flash boot boot.img` 回退）。
   - 使用 Kernel Flasher 或 BakaSU/KernelSU 刷入 `Sakura-OnePlus13-*.zip`，重启即可（**无需清空 data**）。
   - 按需在管理器中刷入 `sakura-v*.zip` 与对应墓碑模块（`ReKernelX` 与 `ReKernel` 二选一，**切勿同时安装**）。
2. **版本升级（是否需要重装模块？）**：
   - **内核包**：直接覆盖刷入新版本 `Sakura-OnePlus13-*.zip`。
   - **`ReKernelX` / `ReKernel`**：只要内核 `uname -r`（`vermagic`）未变化，**无需重装**（每版 Release 说明会明确标注）。
   - **`sakura` 模块 & 日志 App**：仅在版本号更新时覆盖安装，配置文件 `/data/adb/sakura/config.sh` 自动保留。
3. **推荐搭配**：
   - 24 GB 日用高容量：`memcomp` 算法选 **`zstd`**（私有 1.5.7）+ 开启 **原生 SDDC**（实测 **4.16×** 净压缩比）；追求极低 CPU 负载可选 **`lz4`** + **原生 SDDC**（**3.23×**）；弱网/移动网络可在网络页尝试 **`BBRv3`** + **`fq_codel` / `CAKE`**。

## CI 编译与发版说明

- **编译**：Actions →「编译内核 (OnePlus 13)」→ Run workflow，`SRC_REF` 填要编译的分支或提交（`main` / `dev`），`RELEASE_TAG` 留空只编译。
- **快速补发 Release**：Actions →「从已有构建补发 Release」填入已通过 CI 的 `RUN_ID` 与 `RELEASE_TAG`。
- 所需仓库配置：Actions secret `SRC_TOKEN`、Actions variable `SRC_REPO`。
