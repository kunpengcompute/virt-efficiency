## QEMU 社区进展（2026 年 4–5 月）

本周期 QEMU 的核心事件是 **11.0.0 于 2026 年 4 月 22 日正式发布**（2500+ 提交、237 位作者），发布后主线随即进入 **11.1 开发周期**——社区邮件列表 `[PULL]` 流量从 4 月 738 跃升至 5 月 1366，是 11.1 合并窗口全面开放的直接信号。下文先列 11.0 的核心进展与破坏性变更，再以 qemu-devel 邮件列表刻画 11.1 的真实走向，最后给出窗口内安全动态。

> **openEuler 基线锚定：** 本节「启发」对照本地两棵树评估 backport/跟进价值——`/home/xxd/qemu`（openEuler QEMU **8.2.50**，上游基线 v8.2.0 + 681 个 oe 领先 commit，树推进至 2025-12-23，**落后上游 11.0 约 3 个大版本**）与 `/home/xxd/kernel`（openEuler 内核 **Linux 6.6**）。范式为：上游进展 → openEuler 现状（已有/缺失/部分）→ 建议动作。**下文对 oe-qemu 的「缺失」判断均经对该树 grep 核实**（mapped-ram / SMMUv3 `accel=on` / `kvm-psci-version` 属性 / virtio-mmio-transports / VBSA 测试 / named_cpu_model 均确无），非仅据版本号推断。

### 关键时间线

| 日期 | 事件 |
|------|------|
| 2026-04-09 | **Ubuntu USN-8161-1** 安全更新（含 CVE-2026-2243 VMDK 越界读） |
| **2026-04-22** | **QEMU 11.0.0 正式发布；11.1 开发周期同步启动** |
| ~2026-04/05 | QEMU **11.0.1** 点版本（11.0 发布后的首批稳定修复） |
| 2026-05-22 | v10.0.10 稳定版冻结 |

---

### 11.0.0 发布与核心特性

QEMU 11.0 是一次"减法 + 加法"并重的版本：**移除了全部 32 位主机支持**及一大批老旧机型，同时在 ARM 虚拟化、迁移、块设备 I/O 等方向持续加码。发布周期：2025-12-24 开发阶段开始 → 2026-03-10 软特性冻结 → 2026-04-22 正式发布。

#### ARM / arm64（本周期重点）

对 ARM 虚拟化方向尤为关键的几项：**SMMUv3 IOMMU 硬件加速**、**FEAT_ASID2 / FEAT_E2H0**、**KVM PSCI 版本可控**、**virt 板 VBSA 合规测试**。

- **SMMUv3 IOMMU 加速**：新增 `-device arm-smmuv3,accel=on`。此前客户机的 SMMUv3 完全由 QEMU 软件仿真，DMA 路径上的每一次地址翻译都要陷入主机处理，是 vfio-pci 直通吞吐的主要瓶颈；`accel=on` 让翻译走更短的加速路径、减少主机介入，显著提升直通设备的 IOMMU 性能——对网卡/显卡/加速器直通场景收益最大。
- **新增 CPU 架构特性仿真**：`FEAT_ASID2`（扩展虚拟 ASID 空间，缓解高并发/多租户场景下 ASID 耗尽导致的 TLB 刷新）、`FEAT_E2H0`（与主机 VHE 下 EL2 翻译路径相关，简化主机内存翻译）。
- **KVM CPUs 新增 `kvm-psci-version` 属性**：可显式指定 KVM 向客户机呈现的 PSCI 版本（0.2 / 1.0 / 1.1）。这把之前由 KVM 隐式决定的 PSCI 协商变为可配置，便于跨主机/跨版本迁移时的特性一致性，也利于依赖特定 PSCI 调用的客户机兼容性调试。
- **virt 板新增 `virtio-mmio-transports` 属性**：可裁剪 virt 板向客户机暴露的 virtio-mmio 传输数量。此前 virt 板会预生成一批固定的 virtio-mmio 传输槽位，即便未使用也占用客户机地址空间；该属性让地址布局更紧凑、ACPI/DT 更整洁。
- **virt 板 VBSA 规范合规测试**：VBSA（Virtual Base System Architecture）是 ARM 定义的虚机平台基准规范（统一固件接口、设备布局、内存拓扑）。新增测试持续守护 virt 板对 VBSA 的符合性，避免后续改动悄悄偏离规范——直接利好客户机 OS/固件镜像在 QEMU 与其他符合 VBSA 的实现之间的可移植性。
- **Cortex-M WFE 仿真优化**：此前 Cortex-M 仿真中 WFE（Wait For Event）以忙等方式自旋，导致 RTOS/embedded 客户机的 wait-for-event 循环空耗大量主机 CPU；现在改为停止执行直到事件到达，显著降低这类工作负载的主机占用。
- **TCG 可仿真"有 SME 无 SVE"的 CPU**（`-cpu max,sme=on,sve=off`）；macOS 上 hvf 在主机支持时向客户机暴露 SME2。
- **WHPX 加速器扩展到 ARM**：WHPX（Windows Hypervisor Platform）现在支持 ARM 的 `virt` 板，补齐 Windows 主机上 ARM 客户机的加速路径。
- **移除**：已弃用的 `highbank`、`midway` 机型；`ast2700a0-evb`（改用 `ast2700a1-evb`）。
- linux-user：旧的 OABI ABI（含 NWFPE 仿真）被弃用，未来版本将移除。

> **启发：**
> - **SMMUv3 加速**：oe-kernel 侧 SMMUv3 + IOMMUFD（含 nesting/SVA/PASID，`drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-iommufd.c`）已就绪，但 **oe-qemu-8.2 的 `hw/arm/smmuv3.c` 缺 `accel=on`**——直通性能的瓶颈卡在 QEMU 用户态侧。建议评估把 `arm-smmuv3,accel=on` 及其 iommufd 适配 backport 到 oe-qemu-8.2，让已有的内核能力在用户态兑现性能。
> - **`kvm-psci-version` / virtio-mmio-transports / VBSA 测试 / named CPU model**：oe-qemu-8.2 均缺。ARM virt 在可管理性与可预测性上向 x86 看齐是明确趋势；若 oe 要做 ARM CPU 模型标准化或 virt 板裁剪，宜提前跟进上游 `named_cpu_model` RFC，避免自研一套与上游长期分叉。

#### x86 / 加速器

- **新增 Intel Diamond Rapids CPU 模型**（下一代 Xeon CPU 模型，供新硬件的 host-passthrough/具名模型使用）。
- **全新 "nitro" 加速器 + `nitro` 机型**：用于在 QEMU 下原生运行 AWS Nitro Enclaves。Nitro Enclave 是 AWS 的隔离计算执行环境；新增专用加速器与机型使其脱离原有 hacky 启动方式，作为一等公民被 QEMU 直接承载。
- MSHV 现要求 Linux 6.19+（对接更新内核的微软 Hypervisor 接口）；WHPX 采用更快的仿真代码，并支持 x2apic 与 vapic（改善 Windows 主机下中断控制器仿真的性能与正确性）。

> **启发：** nitro / MSHV / WHPX 表明设备模型与加速器后端持续解耦。对 oe ARM virt 的启示是关注**加速器后端抽象层**（KVM/HVF/MSHV 共用同一套设备模型）以便跨 hypervisor 复用——oe-qemu 已有 iommufd/CXL/VFIO 框架，后端抽象是其自然延伸方向。

#### 迁移（Migration）

- **mapped-ram 迁移修复**：mapped-ram 用一个平坦的页偏移映射来组织 RAM 流，使迁移流可随机访问、便于与快照/外部备份工具协作；本版修复了它和 `x-ignore-shared`（迁移时跳过共享内存页）联用时的问题，让两者可叠加使用。
- **优化 KVM 下非对齐 ramblock 的脏页同步流程**（dirty sync）：KVM 按 ramblock 边界同步脏页，当 ramblock 起始/大小与客户机物理布局非对齐时会产生冗余同步与额外开销；该优化削减这部分浪费，对 ARM/KVM 等大内存（数百 GB）场景的迁移停顿时间和吞吐有直接收益。
- **新增迁移状态 `"failing"`**：此前迁移出错与正常清理状态混在一起，上层（如 libvirt）难以判断该等还是该回收；新状态明确表示"已发生错误、正在收尾清理"，让上层编排能做更准确的决策。
- **COLO 现支持 multifd**：COLO（Coarse-Grain Lock Stepping，主备连续同步的容错迁移）此前的同步走单通道，瓶颈在带宽；接入 multifd 多通道并行后，主备间的脏页/状态同步吞吐显著提升，使 COLO 在大内存下更实用。

> **启发：** **mapped-ram**（11.0）对快照/迁移效率提升明显且改动相对收敛，而 **oe-qemu-8.2 缺该项**，是高性价比的 backport 候选；multifd/COLO（oe 已有）+ 非对齐 ramblock dirty sync（11.0）+ RDMA chunk/postcopy 早同步（11.1）同属"脏页同步效率 + 启动并行度"主线，迁移优化宜持续投这两点。

#### 内存后端

- 内存预分配线程数上限从 16 提升到 **32**。大内存虚机启动时需逐页 touch 触发物理分配，预分配线程数直接决定启动耗时；翻倍后数百 GB 内存的冷启动明显加快，对密集部署/快速拉起场景利好。

#### 块设备 / I/O

- **NFS 块驱动支持 libnfs v6**：对接新版 libnfs 的 API/特性，改善网络块存储后端的性能与稳定性。
- curl 块驱动新增 `force-range` 选项（适用于禁止 HEAD 请求的服务器）：跳过先用 HEAD 探测 Range 支持的步骤，直接用 GET 验证，兼容更多 HTTP(S) 镜像源。
- **FUSE 块导出改为异步处理**，支持多 iothread：此前 FUSE 导出同步处理请求，会阻塞同进程内 VM 的块 I/O；异步化 + 多 iothread 后，VM I/O 与 FUSE 客户端请求可并行，且能跨多个 iothread 分摊负载，吞吐显著提升。
- `query-block` 支持 `flat` 选项（与 `query-named-block-nodes` 对齐，省去遍历 backing 链的递归展开）；`qemu-img create`（qcow2）新增 `keep_data_file` 选项，可复用已有 raw 镜像作为新 qcow2 的数据文件，便于分层/备份场景。

> **启发：** FUSE 异步化 + 多 iothread、NFS libnfs v6 都指向"I/O 路径并行化"。oe-qemu 的块后端设计应默认按 iothread 友好建模，避免同步阻塞拖累 virtio-blk/scsi 直通性能。

#### virtio-gpu / 图形

- virtio-gpu 支持 **native context 驱动**，且每个输出可单独指定分辨率。

#### TCG 与插件

- **TCG 插件树内支持 C++**（in-tree C++ plugins）：此前 TCG 插件只能用 C 编写，复杂插桩逻辑（状态机、面向对象封装、STL 容器）写起来笨重；树内 C++ 支持让性能剖析、fuzz、覆盖率、安全监控类插件更易实现。
- linux-user 新增系统调用过滤插件 API（可只 hook 感兴趣的 syscall 子集，降低开销）；新增 `qemu_plugin_set_pc()`（可改写 PC，支持错误注入与控制流扰动测试）；新增不连续回调 API（中断/异常/主机调用等执行不连续点会触发回调，弥补此前插桩在这些点上的盲区）。

> **启发：** C++ 插件 + syscall 过滤/PC 重定向 API 显著降低运行期插桩成本。建议 oe 用插件机制做虚机行为分析、fuzz、性能剖析，**免侵入式改 QEMU 主线**——这能降低与上游 681 个领先 commit 合并时的冲突面。

#### 其他架构

- **LoongArch**：KVM PMU 迁移支持；TCG 新增 LA v1.1、sc.q、llacq/screl、估算倒数指令。
- **RISC-V**：Zilsd、Zclsd、ZALASR、Smpmpmt 扩展；新增 MIPS P8700 CPU 支持；`info registers` 更好地报告 CSR。
- **s390x**：仿真 "DIVIDE TO INTEGER" 指令；支持从 virtio-blk-pci 设备启动。
- **HPPA**：SeaBIOS-hppa 迭代到 v24（Astro PCI 初始化、64 位 HP-UX 支持、multicell 机型初步支持）；支持 40/44 位物理地址空间的 64 位 CPU 及 64 位 GDB。
- **PowerPC**：多个 ppc 设备快照支持；pseries 迁移修复。

#### 移除与破坏性变更（升级需关注）

- **移除全部 32 位主机支持**——维护 32 位主机对项目是沉重负担，本版本彻底移除。
- 移除老旧机型：`pc-i440fx-2.6`、`pc-q35-2.6` 至 `pc-i440fx-4.0`/`pc-q35-4.0`（i440FX/Q35 旧版本）。
- 移除 `qemu-system-microblazeel`（改用 `qemu-system-microblaze`）。
- QMP/migrate 接口清理：`migrate` 的 `fd:` URI 仅限 socket；移除已失效的 `zero-blocks`、`detach` 参数及 `query-migrationthreads` 命令；`--name` 的 `debug-threads` 参数被弃用。

> 若仍在 32 位主机或依赖旧 pc 机型/OABI 运行，升级到 11.0 前需评估兼容性。

> **启发：** 上游砍 32 位主机/旧机型是主动清技术债。oe-qemu 已带 681 个 oe 领先 commit（特有 backport），维护成本与技术债偏高；宜借上游思路定期评估 oe 补丁的**上游化/合并/废弃**，缩小与上游分叉，**为 8.2→11.x 升级（落后约 3 版本）做减法铺垫**。

---

### 主线开发动态：11.1 周期（4–5 月）

> 数据来源：[qemu-devel 邮件列表存档](https://lists.nongnu.org/archive/html/qemu-devel/) 2026-04 与 2026-05 月度索引。GitLab master 提交页返回陈旧缓存（2024-10），故以邮件列表 `[PULL]` 流量作为 master 合入的权威代理。

#### 流量概况

| 指标 | 2026-04 | 2026-05 |
|------|---------|---------|
| 索引消息数 | 6,606 | 8,553 |
| `[PULL]` 合并请求（≈ 进入 master 的提交批次） | 738 | 1,366 |
| `[RFC]` 新提案线程（去重前） | 172 | 268 |

PULL 数从 4 月 738 跃升至 5 月 1366，与"11.0 发布后 11.1 合并窗口全面开放"完全吻合——这是 11.1 正在高速吸纳特性的直接证据。

#### PULL 请求 Top 维护者（合入动向）

- **Peter Maydell**（4 月 150 / 5 月 206）— ARM 总线维护者，5 月大量合入 `target/arm/ptw` 页表走查重构。
- **Paolo Bonzini**（4 月 88）— KVM/通用；MSHV/WHPX 改进。
- **Richard Henderson**（4 月 53 / 5 月 67）— TCG/ARM；FEAT_FP8 系列。
- **Cédric Le Goater**（5 月 73）— VFIO/IOMMU 改动活跃。
- **Stefan Hajnoczi**（5 月 72）、**Peter Xu**（5 月 55）— 迁移/virtio/vhost。

#### ARM 虚拟化相关重点线索（11.1 开发中）

| 方向 | 线索 | 相关作者 |
|------|------|----------|
| **加速器直通** | **CXL Type-2 设备经 vfio-pci 直通**（GPU/AI 加速器显存映射入虚机），含 `hw/arm/virt` CXL FMWS PA 窗口、SMMUv3 主总线适配。CXL Type-2 = 带设备内存的加速器，直通让虚机直接访问加速器显存，是 AI 推理/训练虚拟化的关键基础设施 | mhonap（含 Jonathan Cameron 评审） |
| **ARM64 KVM CPU 模型** | **`named_cpu_model` 基础设施**——为 ARM64 KVM 引入类 x86 的具名 CPU 模型与 ID 寄存器属性层。此前 ARM 多用 `host`/`max`/`cortex-aXX`，缺乏稳定的、可迁移的具名模型；该基础设施为 CPU 模型标准化与跨主机迁移一致性铺路 | Eric Auger、Khushit Shah |
| **MSHV on ARM64** | `target/arm/mshv: implement vcpu state operations for ARM64`（v3 04/14）——微软 Hypervisor（MSHV）加速器扩展到 ARM64，与 WHPX/KVM/HVF 并列，丰富 ARM 的加速器后端选择 | — |
| **PCI 可预测性** | `hw/arm/virt + hw/pci`: **PCI 预枚举与固定 BAR 分配**（提升直通/固件可预测性）。把 PCI 枚举与 BAR 地址固定下来，避免每次启动地址漂移，对固件兼容、设备直通、SR-IOV 等场景的可重复性有利 | Tushar Dave、Michael S. Tsirkin |
| **新 ARM 机型** | TI K3 AM64x SoC + **AM64-virt 机型**；Cortex-M7 非对称多处理启动（i.MX） | Wadim Mueller |
| **嵌套/IOMMU** | `vfio/iommufd`: 用 `IOMMU_HWPT_ALLOC_PASID` 创建 nesting parent hwpt（嵌套翻译 + PASID）。嵌套翻译（二级 stage）支持嵌套虚拟化下的设备 DMA，PASID 支持多进程地址空间共享单设备（SIOV/scalable IO），是设备直通向多租户/嵌套演进的基础 | — |
| **Apple Silicon 直通** | `vfio: PCI device passthrough on Apple Silicon Macs`（新增 `vfio-apple` 文档） | Mohamed Mediouni、Scott Goldman |

#### 其他值得跟踪的 11.1 线索

- **`target/arm: Implement FEAT_FP8`**（41-patch v8 系列，Richard Henderson）——ARM FP8（8 位浮点，AI 低精度训练/推理格式）的 TCG 仿真实现。落地后在无 FP8 硬件的主机上也能开发、运行、测试 FP8 客户机软件，5 月持续推进。
- **`target/arm/ptw`: Flip sense of `get_phys_addr*` 返回值**（41+ 补丁大重构，Peter Maydell 主导）——`get_phys_addr*` 是 ARM 页表走查（stage-1/stage-2/MPU）的核心内部 API，遍布多处调用点；该系列统一其返回值语义（成功/失败的方向），降低误用与 bug 面，为后续 stage-2、MPAM 等特性清出干净路径，是 4–5 月贯穿两个月的核心重构。
- **TPM CRB 分块迁移支持**（Arun Menon）——TPM CRB 接口的状态按块迁移，补强 TPM 设备在热迁移下的状态一致性，对启用 vTPM 的虚机迁移可用性利好。
- **`migration/rdma: x-rdma-chunk-size` 参数**（可调 RDMA 迁移的传输分块大小，适配不同 RDMA 网卡/拓扑以优化吞吐）与 **postcopy 切换阶段更早同步 CPU**（Peter Xu、Juraj Marcin，缩短切换停顿）。
- **`hw/s390x/ccw: Disable legacy virtio-pci by default (v11.1+)`**——PULL 标题直接确认 **11.1 为当前活跃开发版本**。

> 以上均为 **4–5 月在 qemu-devel 公开讨论/评审中**，多数尚处于 RFC/patchset 阶段，**不一定已合入 master**，更不会出现在 11.0 正式版中。它们刻画的是"下一个版本（11.1）正在往哪走"，对前瞻规划有参考价值。

> **启发：** 5 月 PULL 738→1366 是 11.1 合并窗口开放信号。对 oe 的启示：跟踪 qemu-devel `[PULL]`/`[RFC]` 可提前判断哪些特性会进 11.x，从而规划 oe-qemu 的升级与 backport 路线。其中 **CXL Type-2 直通、`named_cpu_model`、iommufd 嵌套+PASID** 是下阶段 ARM 加速器虚拟化的基础设施——**iommufd 嵌套+PASID 内核侧（oe-kernel）已具备，QEMU 侧需对齐**；CXL Type-2 因 oe-kernel 的 CXL 仍较基础，短期跟踪、择机投入。

---

### 安全动态

> 窗口内（2026-04-01 ~ 05-31）实打实落地的 QEMU 安全事件：

- **USN-8161-1（2026-04-09，Ubuntu）**："Several security issues were fixed in QEMU"，含 **CVE-2026-2243**——解析特制 VMDK 镜像时触发越界读，导致约 12 字节主机内存信息泄露（属只读泄露、非破坏性，但可被恶意镜像利用）。（[Ubuntu USN-8161-1](https://ubuntu.com/security/notices/USN-8161-1)、[Rapid7 CVE-2026-2243](https://www.rapid7.com/db/vulnerabilities/ubuntu-cve-2026-2243/)）
- **Ubuntu 22.04 jammy qemu 安全更新（2026-04-10）**：use-after-free 修复。（[UbuntuUpdates jammy](https://www.ubuntuupdates.org/package/core/jammy/main/updates/qemu)）
- **前瞻**：virtio-blk 设备在写入数据前未校验输入描述符（in descriptor）大小，导致堆越界写（**CVE-2026-48914**）——客户机可借特制请求队列触发主机 QEMU 进程堆破坏。实际 **6 月 12 日才披露（窗口外）**，影响面较大，SUSE/Amazon ALAS 同步于 6 月修复，建议提前关注。（[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-48914)、[Red Hat](https://access.redhat.com/security/cve/cve-2026-48914)）

> **启发：** virtio-blk 描述符越界写（CVE-2026-48914）与 VMDK 越界读（CVE-2026-2243）均源于**设备仿真输入校验缺失**。经核实，oe-qemu-8.2.50 树冻结于 **2025-12-23**、早于该 CVE 的 2026-06 披露，git 历史无对应修复，**未含权威修复**；不过 `hw/block/virtio-blk.c` 已有一条预存的 inhdr 长度校验（`in_iov[..].iov_len < sizeof(virtio_blk_inhdr)`，约 952 行）。建议**对照上游 2026 补丁确认该路径是否已覆盖 CVE**，若否则 backport 修复，并对设备模型建立输入边界 fuzz 流程，"校验长度再写"作为默认编码模式。

---

### 小结

QEMU 4–5 月的主线很清晰：**11.0.0 落地一批 ARM 虚拟化、迁移、I/O 的成熟度增强，11.1 随即以高位邮件列表流量（5 月 1366 个 PULL）开足马力吸纳下一批特性**。对 openEuler ARM 虚拟化开发而言，核心矛盾是**版本代差**：oe-qemu 停在 8.2，上游已 11.0 且 11.1 开发中，落后约 3 个大版本。

一个值得注意的错位是：**oe-kernel（6.6）在 SMMUv3+IOMMUFD（nesting/SVA/PASID）、GICv3/ITS、嵌套虚拟化等前沿已较完备，瓶颈反而在用户态 QEMU 落后**——即"内核先行、用户态追赶"。这意味着许多上游进展的落地价值，取决于能否把它 backport 或升级进 oe-qemu。

据此把本节启发收敛为分优先级的行动清单：

- **立即（低风险/高收益）**：核查并修复 oe-qemu-8.2 的 virtio-blk 描述符校验（对齐 CVE-2026-48914）；评估 backport **mapped-ram**（迁移效率、改动收敛）；评估 backport **SMMUv3 `accel=on`**（让已有内核 IOMMUFD 能力在用户态兑现直通性能）。
- **中期（对齐上游主线）**：跟进 **`named_cpu_model`** RFC 避免 ARM CPU 模型自研分叉；推进 **iommufd 嵌套+PASID** 的 QEMU 用户态对齐（内核侧已具备）；持续投**迁移性能**（非对齐 ramblock dirty sync、预分配多线程、multifd/COLO）。
- **长期（路线与减负）**：规划 **8.2→11.x 升级**，借上游"砍 32 位主机/旧机型"思路对 681 个 oe 领先 commit 做上游化/合并/废弃，缩小技术债；用 TCG 插件机制做非侵入式测试以降低升级合并冲突；对 **CXL Type-2 直通** 等 11.1 前沿保持跟踪、择机投入（oe-kernel CXL 仍较基础）。

一句话：**短期补点（mapped-ram、SMMUv3 accel、virtio-blk 安全）、中期对齐（CPU 模型、iommufd 嵌套、迁移）、长期减负升级（8.2→11.x + 技术债清理）**，是这轮上游进展映射到 openEuler ARM 虚拟化的可行路径。
