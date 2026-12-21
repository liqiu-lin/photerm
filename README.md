# Photerm

**Lightweight GPU memory elastic sharing & compute scheduling tool · 轻量级 GPU 显存弹性共享与算力调度工具**

**[中文说明](#中文说明)** · **[English](#english)** · **[Releases / 下载](https://github.com/liqiu-lin/photerm/releases)** · **[Issues / 反馈与定制](https://github.com/liqiu-lin/photerm/issues)** · **[China Mirror / 国内镜像 (Gitee)](https://gitee.com/phototerm/photerm/releases)**

---

## 中文说明

**面向高校科研课题组与中小 AI 研发团队：无需部署 Kubernetes 或 Slurm，让单台 GPU 主机安全、高效地同时服务多位成员，显著改善“一人占卡、显存闲置、整卡有效利用率偏低”的常见问题。**

让团队成员从自己的电脑、笔记本等设备（Linux / Windows WSL2）直接调用局域网内其他设备的 NVIDIA GPU，保持本地代码、环境与开发习惯不变。

> **当前版本：`0.1.1-rc.23` 公测免激活版（2026-12-20）**  
> Ubuntu 22.04 / 24.04 x86_64 兼容，单机局域网共享公测免激活（有效期至 `2027-03-31 UTC`），随包附带 MIT 协议传输插件开发 SDK。

### 一、传统方案与 Photerm 的定位对比

高校实验室和中小研发团队通常配备 **1～4 台 GPU 主机**，由多位成员共同使用：

| 对比维度 | 共用 SSH / 人工排班 | Kubernetes + 商用池化 | 云端算力平台 | **Photerm** |
| --- | --- | --- | --- | --- |
| **部署与运维复杂度** | 低，依赖人工协调 | 高，需专职运维与较长周期 | 低，需持续按时长付费 | **轻量部署，单机即可开启共享，无需专职运维** |
| **代码 / 数据 / 环境** | 集中搬上主机，易互相影响 | 需编写编排配置与构建镜像 | 数据需上传至第三方平台 | **保留在成员本地，零代码改造、免命令前缀** |
| **显存闲置处理** | 挂机进程长期占用整卡显存 | 需额外配置回收与调度策略 | 按占卡时长计费 | **支持闲置显存自动换出至主机内存，退出即时释放** |
| **成员切换与收回** | 人工沟通与手动停进程 | 依赖队列与平台管理流程 | 手动迁移作业 | **命令行一键开启、接入、暂停新接入与恢复** |
| **传输层扩展性** | 无统一协议抽象 | 绑定重型编排生态 | 绑定云厂商环境 | **默认内置 TCP/IP；开放 MIT 传输插件接口（ABI v1）** |

### 二、两大核心能力（按主次排序）

1. **核心一：单卡显存弹性共享与隔离**
   - **多人安全共用一张卡**：按任务进程独立统计显存、施加限额保护与隔离，减少单个调试脚本或 Notebook 锁定整张显卡的情况。
   - **闲置显存自动腾位**：长时间挂起、无计算活动的任务可自动将闲置显存换出至主机内存，将真实物理显存让给正在训练的任务；任务正常退出后即时释放显存与配额，避免僵尸占用。
   - **算力公平切分与看板可视化**：支持多任务并发下的公平算力分配，配套单主机 Web 实时看板（默认 `http://主机IP:19527`），便于直观查看显存利用率、活跃任务与配额情况。
2. **核心二：算力解耦与透明转发**
   - **零代码改造、免命令前缀**：成员端开启透明模式（`photerm enable`）后，直接运行原有 `python3 train.py`、`torchrun` 或标准 CUDA 程序，即可自动调度至算力主机执行（`photerm disable` 可干净还原）。
   - **智能动静分配与选卡**：支持“小任务本机算、大任务自动发远端”，并基于历史显存需求记录自动匹配可用显卡。

### 三、差异化生态能力：核心闭源 + 底层传输协议开放

- **默认开箱即用**：内置优化后的标准 TCP/IP 传输层（默认 TCP `9527`），普通局域网网线即可直接运行。
- **开放通信插件接口（MIT 协议）**：底层字节流通信已抽象为独立 C/C++ 插件接口，随包提供 `share/photerm/sdk/include/photerm_transport_v1.h` 与 TCP 参考实现 `transport_plugin_tcp_example.c`。社区与硬件团队可按需适配 **USB4 / 雷电、高速光模块、RDMA / RoCE** 等高速互联介质；也欢迎通过 **[GitHub Issues](https://github.com/liqiu-lin/photerm/issues)** 提交高速协议定制需求。
- **架构边界清晰**：CUDA 虚拟化、显存弹性管理与调度引擎保持闭源编译分发（`0.1.1-rc.23` 已对 21 个 Linux ELF 完成去符号加固，完整剥离 `.symtab`、`.debug_*` 与 `.comment` 区段）。

### 四、下载与快速上手（`0.1.1-rc.23`）

请前往 **[Releases 下载页](https://github.com/liqiu-lin/photerm/releases)**（国内可走 **[Gitee 镜像](https://gitee.com/phototerm/photerm/releases)**）下载并校验：

| 平台 | 文件名 | 大小 | SHA-256 | 说明 |
| --- | --- | --- | --- | --- |
| **Linux（主机 + 成员，已发布）** | `photerm-linux-0.1.1-rc.23-install.tar.gz` | `2,410,236` 字节 | `1e2e60df032de26aa5c18bb534efe43c1ba400409224225a12a39eb360b803e8` | Ubuntu 22.04 / 24.04 x86_64，含单卡共享三项升级与 MIT 插件 SDK |
| **Windows WSL2（成员端，待补传）** | `photerm-windows-desktop-wsl-0.1.1-rc.23.zip` | `99,728,970` 字节 | `61afcf131e26c0bb24b2fccf311f17868721c498b50feb0a2c1d26900b1c7c2a` | Windows 电脑 / 笔记本成员端（内置 `rc.23` Linux 包，经 WSL2 接入） |

- **环境要求**：Ubuntu 22.04 / 24.04 x86_64、Bash、支持 `tarfile.data_filter` 的 Python 3；主机需已安装 NVIDIA 驱动（`nvidia-smi` 正常），成员机自备 CUDA 版 PyTorch 环境。**仅限可信局域网**（TCP `9527` / `19527`、UDP `19529`），请勿映射到公网。

```bash
# 1. Linux 两端分别安装
sha256sum -c SHA256.txt &&
tar -xzf photerm-linux-0.1.1-rc.23-install.tar.gz &&
cd photerm-linux-development &&
sh install.sh install --prefix "$HOME/photerm" &&
sh install.sh verify --prefix "$HOME/photerm" &&
export PATH="$HOME/photerm/bin:$PATH"

# 2. 算力主机开启共享（免激活）
photerm license status
photerm start --share
photerm status
# 暂停新接入：photerm pause | 恢复：photerm resume | 停止：photerm stop

# 3. 成员接入与验证
(
  read -rp '主机地址（IP 或 IP:端口）: ' node
  read -rsp '共享口令: ' token
  echo
  [[ -n "$node" && -n "$token" ]] || exit 1
  photerm join "$node" --token-stdin <<< "$token"
)
photerm run -- python3 -c 'import torch; x = torch.tensor([[1., 2.], [3., 4.]], device="cuda"); y = (x @ x).cpu().tolist(); print(torch.cuda.get_device_name(0), y); raise SystemExit(y != [[7, 10], [15, 22]])'
```

Windows 成员端：解压至本地磁盘目录，双击 `启动_Photerm.bat`（或 `photerm-preview.exe`）按包内 `使用说明.txt` 接入 WSL2；公测版暂未购买代码签名证书，首次启动如遇 SmartScreen 提示请选择「更多信息 → 仍要运行」。

### 五、适用范围与能力边界

- **实测硬件范围**：当前已在消费级 NVIDIA 显卡实测跑通（如 RTX 5060 Ti 16 GB），尚未在 H100 / H200 上完成公开压测，不对未实测硬件做提升比例承诺；欢迎实验室带真实工作负载申请免费试点实测。
- **跨网带宽约束**：跨机默认走局域网 TCP，超大规模高频跨网传输受物理网口带宽限制；同机多人共享或后续接入高速传输插件可缓解网口瓶颈。
- **部署与插件范围**：当前主推**单台 GPU 主机局域网共享**（仅限可信内网）；自定义传输插件当前适用于受信任 Linux 单进程直连（独立 `photerm-server`），多机资源池与隔离模式（`photerm-node` / `photerm start --share`）下的非 TCP 硬件插件作为后续演进方向。
- **推理场景建议**：大模型逐 Token 推理建议直接在算力主机部署 `vLLM` API，不建议走逐调用透明转发。
- **Windows 与共享口令**：Windows 端当前仅支持 WSL2 透明接入路线；局域网共享口令模式下成员共用口令，不支持单独撤销某位成员；闲置显存实际换出释放量取决于驱动、显存分配方式和任务状态。

### 六、反馈、联系与支持开发者

- **提交问题 / 高速协议定制需求**：**[GitHub Issues](https://github.com/liqiu-lin/photerm/issues)**（报 Bug 请附上系统版本、`nvidia-smi` 输出、复现步骤与报错信息，注意删掉内网口令和密钥）
- **开发者微信**：`Berlinfever`（备注 `photerm`）
- **联系邮箱**：`lincupid745@gmail.com`
- **自愿支持**：点亮 **Star**、反馈真实场景或自愿打赏请开发者喝杯咖啡（不影响任何公测功能）：

<p align="left">
  <img src="assets/wechat-pay-qr.jpg" alt="WeChat Pay / 微信赞赏码（知秋）" width="220" />
</p>

---

## English

**Built for university research labs and small AI R&D teams: no Kubernetes or Slurm required. Let a single GPU host safely and efficiently serve multiple team members, addressing common issues such as exclusive occupation, idle VRAM lockup, and low effective utilization.**

Team members can invoke NVIDIA GPUs on other machines in the same LAN directly from their own computers or laptops (Linux / Windows WSL2), keeping local code, environments, and workflows unchanged.

> **Current Beta: `0.1.1-rc.23` (2026-12-20)**  
> Compatible with Ubuntu 22.04 / 24.04 x86_64. Single-host LAN sharing runs activation-free during public beta (until `2027-03-31 UTC`). Ships with the MIT-licensed Transport Plugin SDK.

### 1. Comparison with Traditional Approaches

Labs and small R&D teams typically share **1–4 GPU hosts** among multiple members:

| Dimension | Shared SSH / Manual Scheduling | Kubernetes + Commercial Pooling | Cloud GPU Platforms | **Photerm** |
| --- | --- | --- | --- | --- |
| **Deployment & Ops** | Low, relies on manual coordination | High, requires dedicated ops | Low, ongoing hourly billing | **Lightweight single-host setup, no dedicated ops** |
| **Code / Data / Env** | Moved to host, easy conflicts | Requires YAML, images & mounts | Data uploaded to third parties | **Stays local, zero code changes, no command prefix** |
| **Idle VRAM Handling** | Idle processes lock full GPU VRAM | Requires extra eviction policies | Billed while allocated | **Auto-swaps idle VRAM to host RAM; releases on exit** |
| **Switching & Reclaim** | Manual messaging / killing jobs | Queue & platform workflows | Manual migration | **One-command start, join, pause new jobs & resume** |
| **Transport Extensibility** | No transport abstraction | Coupled to heavy stack | Coupled to cloud vendor | **Built-in TCP/IP; MIT Transport Plugin API (ABI v1)** |

### 2. Two Core Capabilities

1. **Single-GPU Elastic Memory Sharing & Isolation (Primary)**
   - **Safe multi-user sharing on one GPU**: Per-process VRAM accounting, quota protection, and isolation reduce single scripts or notebooks locking up the entire card.
   - **Automatic idle VRAM eviction**: Idle, suspended tasks can automatically swap unused VRAM to host RAM to free physical memory for active training jobs; VRAM and quotas release immediately on clean exit.
   - **Fair compute sharing & live dashboard**: Fair scheduling across concurrent tasks plus a single-host web dashboard (default `http://<host-ip>:19527`) showing VRAM utilization, active tasks, and quotas.
2. **Decoupled Compute & Transparent Forwarding**
   - **Zero code changes, prefix-free execution**: After enabling transparent mode (`photerm enable`), run `python3 train.py`, `torchrun`, or standard CUDA workloads directly and transparently on the remote GPU host (`photerm disable` cleanly reverts).
   - **Smart placement & GPU selection**: Supports running small tasks locally and dispatching larger tasks remotely, matching available GPUs using historical VRAM profiles.

### 3. Open Transport Protocol + Closed Core

- **Ready out of the box**: Built-in optimized TCP/IP transport (default port `9527`) works over standard LAN Ethernet.
- **MIT-licensed Transport Plugin SDK**: Byte-stream transport is abstracted behind a standalone C/C++ interface shipped in the installer: `share/photerm/sdk/include/photerm_transport_v1.h` and `transport_plugin_tcp_example.c`. Teams and hardware vendors can adapt **USB4 / Thunderbolt, high-speed optical modules, or RDMA / RoCE**, or open a request via **[GitHub Issues](https://github.com/liqiu-lin/photerm/issues)**.
- **Clear architecture boundary**: CUDA virtualization, elastic memory management, and scheduling remain closed-source compiled binaries (`0.1.1-rc.23` strips all 21 Linux ELFs of `.symtab`, `.debug_*`, and `.comment`).

### 4. Downloads & Quick Start (`0.1.1-rc.23`)

Download and verify from **[GitHub Releases](https://github.com/liqiu-lin/photerm/releases)** (China mirror: **[Gitee](https://gitee.com/phototerm/photerm/releases)**):

| Platform | File | Size | SHA-256 | Notes |
| --- | --- | --- | --- | --- |
| **Linux (Host + Member, Published)** | `photerm-linux-0.1.1-rc.23-install.tar.gz` | `2,410,236` bytes | `1e2e60df032de26aa5c18bb534efe43c1ba400409224225a12a39eb360b803e8` | Ubuntu 22.04 / 24.04 x86_64, includes MIT Transport Plugin SDK |
| **Windows WSL2 (Member, Pending Upload)** | `photerm-windows-desktop-wsl-0.1.1-rc.23.zip` | `99,728,970` bytes | `61afcf131e26c0bb24b2fccf311f17868721c498b50feb0a2c1d26900b1c7c2a` | Windows desktop/laptop member client (WSL2-based, embeds `rc.23`) |

- **Requirements**: Ubuntu 22.04 / 24.04 x86_64, Bash, Python 3 with `tarfile.data_filter`; working NVIDIA driver (`nvidia-smi`) on host; CUDA-enabled PyTorch on member. **Trusted LAN only** (TCP `9527` / `19527`, UDP `19529`) — do not expose to the public internet.

```bash
# 1. Install on both host and member (Linux)
sha256sum -c SHA256.txt &&
tar -xzf photerm-linux-0.1.1-rc.23-install.tar.gz &&
cd photerm-linux-development &&
sh install.sh install --prefix "$HOME/photerm" &&
sh install.sh verify --prefix "$HOME/photerm" &&
export PATH="$HOME/photerm/bin:$PATH"

# 2. Start sharing on GPU host (no activation needed during beta)
photerm license status
photerm start --share
photerm status
# Pause new sessions: photerm pause | Resume: photerm resume | Stop: photerm stop

# 3. Join and verify from member machine
(
  read -rp 'Host address (IP or IP:port): ' node
  read -rsp 'Share token: ' token
  echo
  [[ -n "$node" && -n "$token" ]] || exit 1
  photerm join "$node" --token-stdin <<< "$token"
)
photerm run -- python3 -c 'import torch; x = torch.tensor([[1., 2.], [3., 4.]], device="cuda"); y = (x @ x).cpu().tolist(); print(torch.cuda.get_device_name(0), y); raise SystemExit(y != [[7, 10], [15, 22]])'
```

Windows member client: extract to a local drive folder and run `启动_Photerm.bat` (or `photerm-preview.exe`), following the bundled `使用说明.txt`. The beta build is unsigned; click **More info → Run anyway** if SmartScreen prompts.

### 5. Scope & Honest Boundaries

- **Tested hardware**: Verified on consumer NVIDIA GPUs (e.g., RTX 5060 Ti 16 GB). Public benchmarks on H100 / H200 have **not** been conducted — no unverified uplift figures are claimed. Labs with real workloads are welcome to apply for a free pilot test.
- **Network bandwidth**: Default cross-machine forwarding uses LAN TCP; very large or high-frequency cross-network transfers are bounded by physical NIC bandwidth. Same-host sharing or future high-speed transport plugins help alleviate this bottleneck.
- **Deployment & plugin scope**: Current focus is **single-host LAN sharing** (trusted intranet only). Custom transport plugins currently apply to standalone `photerm-server` direct connections; multi-host resource pools and non-TCP hardware plugins under isolated mode (`photerm-node` / `photerm start --share`) are roadmap items.
- **LLM inference note**: For per-token LLM inference, deploy `vLLM` API directly on the GPU host rather than forwarding individual CUDA calls over the network.
- **Windows & shared tokens**: Windows currently uses the WSL2 forwarding path only (no native Windows Python forwarding yet). LAN shared tokens are shared across members without per-member revocation; actual idle VRAM reclaimed depends on driver behavior, allocation strategy, and task state.

### 6. Feedback, Contact & Support

- **Issues / Custom high-speed transport requests**: **[GitHub Issues](https://github.com/liqiu-lin/photerm/issues)** (please include OS version, `nvidia-smi` output, repro steps, and logs with secrets/tokens removed)
- **WeChat**: `Berlinfever` (note `photerm`)
- **Email**: `lincupid745@gmail.com`
- **Support (optional)**: Star the repo, share real-world feedback, or tip via WeChat Pay above (completely optional; does not affect beta features).

---

## License / 许可声明

The virtualization, elastic memory management, and scheduling engine binaries are closed-source (**All rights reserved**); no core source code is distributed in this repository or its release packages. The bundled transport plugin SDK (`share/photerm/sdk/`) is licensed under the **MIT License**. Do not decompile, resell, or redistribute the closed-source release binaries without permission.
