# Sakura Kernel · OnePlus SM8750

面向一加 SM8750（骁龙 8 至尊版）全系同源机型，ColorOS / OxygenOS 16 & 17（GKI `android15-6.6`）的日用省电、内存压缩与后台保活内核公开编译/发版仓库。

> 下载请前往 [Releases](../../releases)。

## 支持机型（严格型号白名单防呆）

测试/主线版采用 **OnePlus SM8750 通用包**（`Sakura-OnePlus-SM8750-*.zip`），刷机脚本严格启用 `do.devicecheck=1` 按型号白名单校验，**未列入白名单的机型或其他品牌 SM8750 一律拒绝刷入**：

| 机型 | 型号代码 | 设备标识 (`ro.product.device`) | 代号 |
|---|---|---|---|
| **OnePlus 13**（国行 / 国际） | `PJZ110` / `CPH2649` / `CPH2653` / `CPH2655` | `OP5D0DL1` / `OP5D55L1` | `dodge` |
| **OnePlus 13T**（国行） | `PKX110` | `OP60F5L1` | `pagani` |
| **OnePlus 13s**（印度） | `CPH2723` | `OP612BL1` | `pagani` |
| **OnePlus Ace 6**（国行） | `PLQ110` | `OP6113L1` | `ktm` |
| **OnePlus Ace 5 Pro**（国行） | `PKR110` | `OP60EBL1` | `hummer` |
| **OnePlus Pad 2 Pro**（国行） | `OPD2413` | `OP615EL1` | `erhai` |
| **OnePlus Pad 3**（国际） | `OPD2415` | `OP6190L1` | `erhai` |

## 版本选择

| 通道 | 版本 | 机型与变体 | 说明 |
|---|---|---|---|
| **稳定版（推荐日用）** | [`v0.2.1`](../../releases/tag/v0.2.1) | 13 / 13T 分包（均提供 root 与 `noroot`） | 基于 `v0.2.0-beta3` + 13T + **NoMount v2.3.1**，**不含** `beta4` 起的 NAP / Cambyses / CASS / Vorpal / Reflex 调速器与 `sakurad`；在 `stable/v0.2` 分支编译 |
| 测试版 | `v0.2.0-beta*`（Pre-release） | **OnePlus SM8750 通用包**（`ROOT=bakasu/none`） | 支持上表全部 7 款同源机型；含新调速器（NAP v0.6.1 休眠守卫 + 90 号 s2idle 熔断）、`sakurad` 自适应引擎、自动捕获官核 `uname` 伪装与内置 WireGuard |

- **`ReKernelX` / `ReKernel`、`sakura` 模块、日志 App 全机型通用**，Release 里只放一份（`noroot` 包不含 root / BBG，无法使用 KSU 模块与日志 App）。
- **从 `beta4`–`beta7` 回到稳定版**：刷入稳定版内核包，再覆盖安装 `sakura-v3.8.zip`（降级去掉 `sakurad`，配置保留）；内核名同为 `6.6.143-android15-8-o-Sakura-v0.2-4k`，`ReKernel` 无需重装。

## 核心特性

- **0 KMI 破损（硬门禁）**：基于一加官方 `sm8750` 内核合并最新 Google ACK 安全更新（`6.6.143` + 7 项 6.6 上游高危 CVE 回移），每次编译强制校验全部 9,884 个受保护 GKI/厂商符号 CRC **0 变化、0 缺失**，原厂 `system_dlkm` / `vendor_dlkm`（含官方风驰调度、相机、Wi-Fi 与一加 F2FS 免清 data）完整加载。
- **memcomp 内存压缩 + 原生 SDDC v2 + ZMS**：替代 ZRAM，支持 `lz4`（私有 v1.11.1 加速）/ `zstd`（私有 **Meta ZSTD 1.6.0** + `Pulse2 r70` 编/解码工作区分离，48 个上下文常驻工作区从 ~64 MiB 骤降至 **~4.2 MiB**）/ `lz4kd` / `lz4kds` 运行时免重启热切换、2 线程 `kcompressd` 异步压缩、原生算法无关去重/差分（SDDC v2，双 Slab 省 >55% 元数据 + 前台直回收零延迟 + 读写全校验，实测 `zstd + SDDC` 净压缩比达 **4.05×–4.16×**）、按应用免压缩与冷页写回闪存（ZMS）。
- **Root 与安全隐蔽**：root 包内置 BakaSU + SUSFS v2.4.0（含 Unicode Bypass Fix、编译期静默日志、对普通 App 隐藏 `adbd` / `jdwp-control` socket）+ **NoMount v2.3.1**（无挂载 VFS 重定向，未装元模块时默认休眠）+ `/proc/config.gz` 全脱敏 + `(kleaf@build-host)` 构建身份 + Baseband-Guard（BBG）防砖分区保护 + `TMPFS_XATTR`/`POSIX_ACL`；另提供不含任何 root/BBG 组件的 `noroot` 包。
- **编译、调度、省电、存储与网络增强**：AutoFDO + ThinLTO + **Clang MLGO** 链接期寄存器优化、Lazy RCU、省电 workqueue、SM_IDLE、s2idle 待机省电调优（减少重复唤醒尝试 + 冻结超时缩短；`beta10` 起 `alarmtimer` 退避恢复原厂 2 s）、上游 `cpuidle`（pending-IPI 防误深睡 + `menu`/`TEO` 修复）、测试线全套 0-KMI 运行时可切换调度/调速器（**BORE** / **Cambyses v0.7.2** / **CASS** / **Reflex v0.4.0** / **Vorpal v2.3** / **Context-Banked NAP v0.6.1** 含内核 PM 休眠守卫与 90 号 s2idle 空转熔断，开机默认稳态原厂 `walt` + `qcom-cpu-lpm`）、F2FS 后台 GC 低优先级 + ATGC/GC_MERGE + 写入去拥塞、内置 **NTFS3**（含 LZX/XPRESS，OTG 直读直写）、电脑 USB-A **900 mA** 充电覆写、事件驱动 `usbadb_gate`（0 轮询，默认关）、ADIOS 4.0 / BFQ I/O 调度、内核内置 **WireGuard**、**BBRv3** / BBR / **TCP Brutal v2.0.1**（按需单连接）/ CAKE / PIE / `IP_SET` / IPv6 NAT / TTL-HL、`/dev/ntsync`（Winlator/Wine 同步原语）。
- **配套工具**：
  - `sakura` KSU 模块（带 WebUI）：默认遵循官调 WALT + ColorOS 16/17 深度保活（含 ColorOS 17 Osense DecisionMaker 水位放宽）+ 官核 `uname` 自动捕获伪装 + 内存/SDDC/网络/I/O/USBADB Gate 一站式开关（测试线另含 `sakurad` 零轮询自适应引擎）。
  - 可选 `ReKernelX`（NoActive 专用）与 `ReKernel`（Freezeit 专用）同版本模块。
  - `oplus13-logcollector` 一键日志诊断与真机特性自动验证 App。
  - 每次 Release 自动附带 `SHA256SUMS.txt` 校验清单。

## 刷机与升级指南

1. **首次刷入**：
   - 务必先备份原厂 `boot.img`（出问题可随时 `fastboot flash boot boot.img` 回退）。
   - 使用 Kernel Flasher 或 BakaSU/KernelSU 刷入通用包 `Sakura-OnePlus-SM8750-*.zip`（不带 root 选 `-noroot` 版），重启即可（**无需清空 data**）。刷机包内置全套原生 ARM64 工具，国际版 OxygenOS / ColorOS Global（无 32 位支持）可直接刷入。
   - 按需在管理器中刷入 `sakura-v*.zip` 与对应墓碑模块（`ReKernelX` 与 `ReKernel` 二选一，**切勿同时安装**）。
2. **版本升级（是否需要重装模块？）**：
   - **内核包**：直接覆盖刷入新版本 `Sakura-OnePlus-SM8750-*.zip`。
   - **`ReKernelX` / `ReKernel`**：只要内核 `uname -r`（`vermagic`）未变化，**无需重装**（`v0.2` 起默认采用固定大版本命名 `6.6.x-android15-8-o-Sakura-v0.2-4k`，同大版本内升级小版本无需重装）。
   - **`sakura` 模块 & 日志 App**：仅在版本号更新时覆盖安装，配置文件 `/data/adb/sakura/config.sh` 自动保留。
3. **推荐搭配**：
   - 24 GB 日用高容量：`memcomp` 算法选 **`zstd`**（私有 1.6.0 + 工作区分离）+ 开启 **原生 SDDC**（实测 **4.16×** 净压缩比）；追求极低 CPU 负载可选 **`lz4`** + **原生 SDDC**（**3.23×**）；弱网/移动网络可在网络页尝试 **`BBRv3`** + **`fq_codel` / `CAKE`**。

## CI 编译与发版说明

- **编译**：Actions →「编译内核 (OnePlus SM8750)」→ Run workflow，`SRC_REF` 填要编译的分支或提交（`main` / `dev`），`ROOT` 选 `bakasu` 或 `none`，`RELEASE_TAG` 留空只编译。
- **稳定版（13 / 13T）**：在 `stable/v0.2` 分支上 Run workflow（保留旧分包模式）。
- **快速补发 Release**：Actions →「从已有构建补发 Release」填入已通过 CI 的 `RUN_ID` 与 `RELEASE_TAG`。
- **上游自动巡检**：每周一定时检查 Google ACK 新 tag 与一加官方 `sm8750` 新分支。
- 所需仓库配置：Actions secret `SRC_TOKEN`、Actions variable `SRC_REPO`。
