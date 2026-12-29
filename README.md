# Sakura Kernel · OnePlus SM8750

面向一加 / OPPO / realme SM8750（骁龙 8 至尊版）同源机型，ColorOS / OxygenOS 16 & 17（GKI `android15-6.6`）的日用省电、内存压缩与后台保活内核公开编译/发版仓库。

> 下载请前往 [Releases](../../releases)。

> [!CAUTION]
> **ColorOS 17 官方 `abl` 已禁用 Fastboot**。刷机前请务必确认自己有可用 Recovery 或救砖方案，并备份原厂 `boot.img`；若未刷旧版 `abl`，一旦无法开机可能无法进入 Fastboot 回退。

## 支持机型（严格型号白名单防呆）

**OnePlus SM8750 通用包**（`Sakura-OnePlus-SM8750-*.zip`）的刷机脚本严格启用 `do.devicecheck=1` 按型号白名单校验，**未列入白名单的机型或其他品牌 SM8750 一律拒绝刷入**：

### 已验证同源（OnePlusOSS）

| 机型 | 型号代码 | 设备标识 (`ro.product.device`) | 代号 |
|---|---|---|---|
| **OnePlus 13**（国行 / 国际） | `PJZ110` / `CPH2649` / `CPH2653` / `CPH2655` | `OP5D0DL1` / `OP5D55L1` | `dodge` |
| **OnePlus 13T**（国行） | `PKX110` | `OP60F5L1` | `pagani` |
| **OnePlus 13s**（印度） | `CPH2723` | `OP612BL1` | `pagani` |
| **OnePlus Ace 6**（国行） | `PLQ110` | `OP6113L1` | `ktm` |
| **OnePlus Ace 5 Pro**（国行） | `PKR110` | `OP60EBL1` | `hummer` |
| **OnePlus Pad 2 Pro**（国行） | `OPD2413` | `OP615EL1` | `erhai` |
| **OnePlus Pad 3**（国际） | `OPD2415` | `OP6190L1` | `erhai` |

### 实验兼容（同平台 OPPO / realme，自 `v0.3.4` 起加入白名单）

| 机型 | 型号代码 / 代号 |
|---|---|
| **OPPO Find X8 Ultra** | `PKJ110` / `PKU110` |
| **OPPO Find N5** | `PKH110` / `PKH120` / `CPH2671` |
| **OPPO Pad 4 Pro** | `OPD2409` |
| **realme GT7 Pro** | `pista` / `RMX5010` / `RMX5011` / `RMX5061` |
| **realme GT7 Pro 竞速版** | `RMX5090` |

## 版本选择

| 通道 | 版本 | 机型与变体 | 说明 |
|---|---|---|---|
| **主线版（推荐日用）** | [`v0.3.8`](../../releases/tag/v0.3.8) | 上表机型通用，提供 Root 和 NoRoot | 使用 Clang 18。需要 KSU 模块请选 Root，无需 Root 请选文件名带 `-noroot-` 的包 |
| 实验版 | [`v0.3.2`](../../releases/tag/v0.3.2) | 7 款 OnePlusOSS 机型 | 使用 Clang 20 和 `-mcpu=oryon-1`，文件名带 `-clang20-oryon1-` |
| 旧版 | [`v0.2.1`](../../releases/tag/v0.2.1) | 仅 13 / 13T，按机型分包 | 保留在 `stable/v0.2` 分支 |

- **配套模块和日志 App 全机型通用**。NoRoot 包不含 Root 和 BBG，无法使用 KSU 模块与日志 App。

## 核心特性

- **0 KMI 破损（硬门禁）**：基于一加官方 `sm8750` 内核合并 Google ACK **`android15-6.6-2026-10_r6`** 安全更新（`6.6.143` + 7 项 6.6 上游高危 CVE 回移），每次编译强制校验全部 9,884 个受保护 GKI/厂商符号 CRC **0 变化、0 缺失**，原厂 `system_dlkm` / `vendor_dlkm`（含官方风驰调度、相机、Wi-Fi 与一加 F2FS 免清 data）完整加载。
- **memcomp 写入时分层压缩**：选择 ZSTD 并开启分层后，直接回收用 LZ4，后台压缩、`MADV_PAGEOUT` 和 `shmem` 用 ZSTD。若设为 L3，后台压缩压力大时自动降至 L1，压力消退 20 ms 后恢复 L3。`codec_stats` 按当前驻留页分别显示 LZ4 和 ZSTD 的页数、压缩前后体积与压缩率。
- **SDDC v2 去重与差分**：用四路并行 ARM64 硬件 CRC32 计算指纹。只有一票的弱候选先通过 64 位 sketch 筛选，减少无效解压。LZ4KD 一旦超出差分大小预算就提前停止编码。
- **内存管理**：memcomp 替代 ZRAM，支持在 `lz4` / `zstd` / `lz4kd` / `lz4kds` 之间免重启切换，支持按应用免压缩和冷页写回闪存（ZMS）。两个 `kcompressd` 线程异步压缩，每批 16 页双缓冲。
- **Root 与安全隐蔽**：root 包内置 **BakaSU v1.0.0** + **SUSFS v2.4.0**（含 Unicode Bypass Fix、编译期静默日志）+ **NoMount v2.4.0**（只读快路径与热路径优化，未装元模块时默认休眠）+ `/proc/config.gz` 全脱敏 + `(kleaf@build-host)` 构建身份 + Baseband-Guard（BBG）防砖分区保护 + `TMPFS_XATTR`/`POSIX_ACL`；另提供不含任何 root/BBG 组件的 `noroot` 包。（注：`v0.3.5` 已移除会导致 Root 版 Recovery 无法进入的 adb/jdwp socket 隐藏补丁。）
- **编译优化**：主线面向 ARMv8.6-A + CRC 编译，按 `neoverse-v2` 调优。在 AutoFDO 和 ThinLTO 基础上，同时使用 MLGO 双模型优化寄存器分配和函数内联，对内存压缩和哈希计算等热点代码开启 `-O3`。
- **调度、省电、存储与网络增强**：Lazy RCU、省电 workqueue、SM_IDLE、s2idle 待机省电调优（减少重复唤醒尝试 + 冻结超时缩短；`beta10` 起 `alarmtimer` 退避恢复原厂 2 s）、上游 `cpuidle`（pending-IPI 防误深睡 + `menu`/`TEO` 修复）、运行时可切换的调度器与调速器（**BORE** / **Cambyses v0.7.2** / **CASS** / **Reflex v0.4.0** / **Vorpal v2.3** / **Context-Banked NAP v0.6.1** 含内核 PM 休眠守卫与 90 号 s2idle 空转熔断，开机默认稳态原厂 `walt` + `qcom-cpu-lpm`）、F2FS 后台 GC 低优先级 + ATGC/GC_MERGE + 写入去拥塞、内置 **NTFS3**（含 LZX/XPRESS，OTG 直读直写）、电脑 USB-A **900 mA** 充电覆写、事件驱动 `usbadb_gate`（0 轮询，默认关）、ADIOS 4.0 / BFQ I/O 调度、内核内置 **WireGuard**、**BBRv3** / BBR / **TCP Brutal v2.0.1**（按需单连接）/ CAKE / PIE / `IP_SET` / IPv6 NAT / TTL-HL、`/dev/ntsync`（Winlator/Wine 同步原语）。
- **配套工具**：
  - **Sakura KSU v3.20.1**（`versionCode=51`，带 WebUI）：默认遵循官调 WALT + ColorOS 16/17 深度保活（含 ColorOS 17 Osense DecisionMaker 水位放宽）+ 官核 `uname` 自动捕获伪装 + 内存/SDDC/网络/I/O/USBADB Gate 一站式开关，内置事件驱动的 `sakurad` 自适应引擎；已完成 P0/P1 稳定性与安全审计修复（ZMS 防溢出、PID 归属校验、原子配置保存、WebUI 错误回滚、温控云控 SELinux 管道修复）。
  - 可选 `ReKernelX`（NoActive 专用）与 `ReKernel`（Freezeit 专用）同版本模块。
  - **Oplus13 LogCollector v1.3.5**：一键采集诊断日志，查看分层压缩率、`memcomp` 耗时、免压缩名单和常见休眠中止原因。
  - [Memcomp Monitor v1.2.1](https://github.com/yingchao6622/memcomp-monitor)：独立 App，可实时查看 LZ4 / ZSTD 各自的压缩率及 SDDC（含弱投票预过滤）、ZMS 状态。
  - 每次 Release 自动附带 `SHA256SUMS.txt` 校验清单。

## 刷机与升级指南

> [!IMPORTANT]
> **切勿在 KernelSU / BakaSU 的「模块」页刷入内核包！**
> `Sakura-OnePlus-SM8750-*.zip`（约 19 MB）是 AnyKernel3 内核包，不是 KSU 模块，在「模块」页刷入会报 `Error: specified file not found in archive`。

1. **首次刷入**：
   - 务必先备份原厂 `boot.img`（出问题可随时 `fastboot flash boot boot.img` 回退）。
   - 使用 **Recovery（OrangeFox / TWRP）**、**Kernel Flasher** 或 **HorizonKernelFlasher** 刷入通用包 `Sakura-OnePlus-SM8750-*.zip`（不带 root 选 `-noroot` 版），重启即可（**无需清空 data**）。刷机包内置全套原生 ARM64 工具，国际版 OxygenOS / ColorOS Global（无 32 位支持）可直接刷入。
   - **Root 版内核包**刷入时会顺带自动安装配套模块（`sakura` / `ReKernel` / `ReKernelX`，已装同版本 `sakura` 自动跳过）；如需单独安装或更新模块，请在管理器「模块」页刷入独立包 `sakura-v*.zip` 与对应墓碑模块（`ReKernelX` 与 `ReKernel` 二选一，**切勿同时安装**）。
2. **版本升级（是否需要重装模块？）**：
   - **内核包**：用 Recovery / Kernel Flasher 直接覆盖刷入新版本 `Sakura-OnePlus-SM8750-*.zip`。
   - **`ReKernelX` / `ReKernel`**：只要内核 `uname -r`（`vermagic`）未变化，**无需重装**（`v0.3` 起默认采用固定大版本命名 `6.6.x-android15-8-o-Sakura-v0.3-4k`，同大版本内升级小版本无需重装）。
   - **`sakura` 模块 & 日志 App**：仅在版本号更新时覆盖安装，配置文件 `/data/adb/sakura/config.sh` 自动保留。
3. **推荐搭配**：
   - 24 GB 日用高容量：`memcomp` 算法选 **`zstd`**（私有 1.6.0 + 工作区分离）+ 开启 **原生 SDDC**（实测 **4.16×** 净压缩比）；追求极低 CPU 负载可选 **`lz4`** + **原生 SDDC**（**3.23×**）；弱网/移动网络可在网络页尝试 **`BBRv3`** + **`fq_codel` / `CAKE`**。

## 上游项目与致谢

本内核在以下开源上游项目基础上整合与适配（按模块分类）：

| 分类 | 项目 / 上游 | 用途说明 |
|---|---|---|
| 内核底座 | [OnePlusOSS/kernel_manifest](https://github.com/OnePlusOSS/kernel_manifest) / [android_kernel_oneplus_sm8750](https://github.com/OnePlusOSS/android_kernel_oneplus_sm8750) | 一加 SM8750 官方开源内核源码（`oneplus/sm8750_b_16.0.0_oneplus_13`） |
| 上游安全更新 | [Android Common Kernel (Google ACK)](https://android.googlesource.com/kernel/common) | `android15-6.6` LTS 与安全补丁（持续跟进上游 tag） |
| Root / 隐蔽 / 安全 | [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU) | Root 版集成的内核级 Root 方案 |
| | [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) | SUSFS 内核层隐蔽框架（`gki-android15-6.6`） |
| | [maxsteeel/nomount](https://github.com/maxsteeel/nomount) | NoMount 内核层 VFS 无挂载重定向 |
| | [vc-teahouse/Baseband-guard](https://github.com/vc-teahouse/Baseband-guard) | Baseband-Guard（BBG）防砖分区保护 LSM |
| 墓碑唤醒 | [Sakion-Team/Re-Kernel](https://github.com/Sakion-Team/Re-Kernel) / [myflavor/ReKernel-X](https://github.com/myflavor/ReKernel-X) | 可选墓碑唤醒模块（Freezeit / NoActive） |
| 内存压缩 | [nakixii/memcomp](https://github.com/nakixii/memcomp) | memcomp 内存压缩上游（Linux 6.12 RFC，含冷页写回底层框架） |
| | [ltcdz5/gt5pro-pulse-kernel](https://github.com/ltcdz5/gt5pro-pulse-kernel) | memcomp Oplus 移植基线与 Pulse2 优化参考 |
| | [ferstar/kernel_manifest](https://github.com/ferstar/kernel_manifest) | memcomp 运行时算法热切换（`runtime-codec`）与 `Ezr` 兼容参考 |
| | [lz4/lz4](https://github.com/lz4/lz4) / [facebook/zstd](https://github.com/facebook/zstd) | 私有符号隔离版 LZ4 v1.11.1 与 Meta ZSTD v1.6.0 |
| | [SukiSU-Nova/SukiSU_patch](https://github.com/SukiSU-Nova/SukiSU_patch) | 华为 `lz4kd` 编解码源码来源 |
| | [Crystal HybridSwap (whitewhale0612)](https://github.com/whitewhale0612/android_kernel_common_oneplus_sm8750-C16) | SDDC（相同页去重 + 相似页差分）与带闪存配额的 ZMS 写回思路启发（Sakura 侧为完全独立开源实现） |
| 调度 / 调速 / I/O | [Masahito Suzuki (firelzrd)](https://github.com/firelzrd) | BORE 5.9.6、Cambyses v0.7.2、Reflex v0.4.0、NAP（Context-Banked NAP v2）、ADIOS I/O 调度器 |
| | [Sultan Alsawaf (kerneltoast)](https://github.com/kerneltoast) | CASS 容量感知选核器 |
| | [Steambot12 (Templar)](https://github.com/Steambot12) | Vorpal v2.3 CPUFreq 调速器 |
| 网络 | [google/bbr](https://github.com/google/bbr) | TCP BBRv3（GKI KABI 适配参考 fatalcoder524） |
| | [apernet/tcp-brutal](https://github.com/apernet/tcp-brutal) | TCP Brutal v2.0.1 拥塞控制 |
| 刷机与工具 | [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3) | AnyKernel3 内核刷机包框架（`arm64-tools`） |
| | [yingchao6622/memcomp-monitor](https://github.com/yingchao6622/memcomp-monitor) | Memcomp 独立实时监控 App |

## CI 编译与发版说明

- **编译**：Actions →「编译内核 (OnePlus SM8750)」→ Run workflow，`SRC_REF` 填要编译的分支或提交（`main` / `dev`），`ROOT` 选 `bakasu` 或 `none`，`RELEASE_TAG` 留空只编译。
- **旧版（仅 13 / 13T）**：在 `stable/v0.2` 分支上 Run workflow（保留旧分包模式）。
- **快速补发 Release**：Actions →「从已有构建补发 Release」填入已通过 CI 的 `RUN_ID` 与 `RELEASE_TAG`。
- **上游自动巡检**：每周一定时检查 Google ACK 新 tag 与一加官方 `sm8750` 新分支。
- 所需仓库配置：Actions secret `SRC_TOKEN`、Actions variable `SRC_REPO`。
