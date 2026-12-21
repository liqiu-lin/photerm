# Photerm

**A lightweight GPU memory elastic sharing and compute scheduling tool for research labs and small AI R&D teams.**

No Kubernetes or Slurm required. Let a single GPU host safely and efficiently serve multiple team members, addressing exclusive occupation, idle VRAM lockup, and low effective utilization. Team members invoke NVIDIA GPUs on other machines in the same LAN directly from their own computers or laptops (Linux / Windows WSL2), keeping local code, environments, and workflows unchanged.

> **Current Beta: `0.1.1-rc.23` (2026-12-20)**  
> **[Releases](https://github.com/liqiu-lin/photerm/releases)** · **[Issues](https://github.com/liqiu-lin/photerm/issues)** · **[中文文档 / China Mirror (Gitee)](https://gitee.com/phototerm/photerm)**  
> Compatible with Ubuntu 22.04 / 24.04 x86_64. Single-host LAN sharing runs activation-free during public beta (until `2027-03-31 UTC`). Ships with the MIT-licensed Transport Plugin SDK.

---

## 1. Comparison with Traditional Approaches

Labs and small R&D teams typically share **1–4 GPU hosts** among multiple members:

| Dimension | Shared SSH / Manual Scheduling | Kubernetes + Commercial Pooling | Cloud GPU Platforms | **Photerm** |
| --- | --- | --- | --- | --- |
| **Deployment & Ops** | Low, relies on manual coordination | High, requires dedicated ops | Low, ongoing hourly billing | **Lightweight single-host setup, no dedicated ops** |
| **Code / Data / Env** | Moved to host, easy conflicts | Requires YAML, images & mounts | Data uploaded to third parties | **Stays local, zero code changes, no command prefix** |
| **Idle VRAM Handling** | Idle processes lock full GPU VRAM | Requires extra eviction policies | Billed while allocated | **Auto-swaps idle VRAM to host RAM; releases on exit** |
| **Switching & Reclaim** | Manual messaging / killing jobs | Queue & platform workflows | Manual migration | **One-command start, join, pause new jobs & resume** |
| **Transport Extensibility** | No transport abstraction | Coupled to heavy stack | Coupled to cloud vendor | **Built-in TCP/IP; MIT Transport Plugin API (ABI v1)** |

## 2. Two Core Capabilities

### 1. Single-GPU Elastic Memory Sharing & Isolation (Primary)
- **Safe multi-user sharing on one GPU**: Per-process VRAM accounting, quota protection, and isolation reduce single scripts or notebooks locking up the entire card.
- **Automatic idle VRAM eviction**: Idle, suspended tasks can automatically swap unused VRAM to host RAM to free physical memory for active training jobs; VRAM and quotas release immediately on clean exit.
- **Fair compute sharing & live dashboard**: Fair scheduling across concurrent tasks plus a single-host web dashboard (default `http://<host-ip>:19527`) showing VRAM utilization, active tasks, and quotas.

### 2. Decoupled Compute & Transparent Forwarding
- **Zero code changes, prefix-free execution**: After enabling transparent mode (`photerm enable`), run `python3 train.py`, `torchrun`, or standard CUDA workloads directly and transparently on the remote GPU host (`photerm disable` cleanly reverts).
- **Smart placement & GPU selection**: Supports running small tasks locally and dispatching larger tasks remotely, matching available GPUs using historical VRAM profiles.

## 3. Open Transport Protocol + Closed Core

- **Ready out of the box**: Built-in optimized TCP/IP transport (default port `9527`) works over standard LAN Ethernet.
- **MIT-licensed Transport Plugin SDK**: Byte-stream transport is abstracted behind a standalone C/C++ interface shipped in the installer: `share/photerm/sdk/include/photerm_transport_v1.h` and `transport_plugin_tcp_example.c`. Teams and hardware vendors can adapt **USB4 / Thunderbolt, high-speed optical modules, or RDMA / RoCE**, or open a request via **[GitHub Issues](https://github.com/liqiu-lin/photerm/issues)**.
- **Clear architecture boundary**: CUDA virtualization, elastic memory management, and scheduling remain closed-source compiled binaries (`0.1.1-rc.23` strips all 21 Linux ELFs of `.symtab`, `.debug_*`, and `.comment`).

## 4. Downloads & Quick Start (`0.1.1-rc.23`)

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

**Windows member client**: extract to a local drive folder and run `启动_Photerm.bat` (or `photerm-preview.exe`), following the bundled `使用说明.txt`. The beta build is unsigned; click **More info → Run anyway** if SmartScreen prompts.

## 5. Scope & Honest Boundaries

- **Tested hardware**: Verified on consumer NVIDIA GPUs (e.g., RTX 5060 Ti 16 GB). Public benchmarks on H100 / H200 have **not** been conducted — no unverified uplift figures are claimed. Labs with real workloads are welcome to apply for a free pilot test.
- **Network bandwidth**: Default cross-machine forwarding uses LAN TCP; very large or high-frequency cross-network transfers are bounded by physical NIC bandwidth. Same-host sharing or future high-speed transport plugins help alleviate this bottleneck.
- **Deployment & plugin scope**: Current focus is **single-host LAN sharing** (trusted intranet only). Custom transport plugins currently apply to standalone `photerm-server` direct connections; multi-host resource pools and non-TCP hardware plugins under isolated mode (`photerm-node` / `photerm start --share`) are roadmap items.
- **LLM inference note**: For per-token LLM inference, deploy `vLLM` API directly on the GPU host rather than forwarding individual CUDA calls over the network.
- **Windows & shared tokens**: Windows currently uses the WSL2 forwarding path only (no native Windows Python forwarding yet). LAN shared tokens are shared across members without per-member revocation; actual idle VRAM reclaimed depends on driver behavior, allocation strategy, and task state.

## 6. Feedback, Contact & Support

- **Issues / Custom high-speed transport requests**: **[GitHub Issues](https://github.com/liqiu-lin/photerm/issues)** (please include OS version, `nvidia-smi` output, repro steps, and logs with secrets/tokens removed)
- **WeChat**: `Berlinfever` (note `photerm`)
- **Email**: `lincupid745@gmail.com`
- **Support (optional)**: Star the repo, share real-world feedback, or optionally support development via WeChat Pay below (does not affect beta features):

<p align="left">
  <img src="assets/wechat-pay-qr.jpg" alt="WeChat Pay tip jar" width="220" />
</p>

## License

The virtualization, elastic memory management, and scheduling engine binaries are closed-source (**All rights reserved**); no core source code is distributed in this repository or its release packages. The bundled transport plugin SDK (`share/photerm/sdk/`) is licensed under the **MIT License**. Do not decompile, resell, or redistribute the closed-source release binaries without permission.
