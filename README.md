# Photerm — GPU pooling over a LAN, no cluster required

**Turn one NVIDIA workstation into a shared GPU pool. Run Python on your own computer, forward CUDA calls over the LAN, and manage GPU memory and compute across users.**

Suppose you pause a notebook to inspect a prediction while a colleague starts training. With idle eviction enabled, Photerm can move eligible allocations to host RAM so your colleague can use the freed VRAM. When you resume, your job may need to wait for space.

**[中文介绍与安装指南](https://gitee.com/phototerm/photerm)**　[Download rc.23](https://github.com/liqiu-lin/photerm/releases/tag/v0.1.1-rc.23)　[Download from Gitee](https://gitee.com/phototerm/photerm/releases/tag/v0.1.1-rc.23)　[Report an issue](https://github.com/liqiu-lin/photerm/issues)

**Free public beta, 0.1.1-rc.23.** Single-host LAN sharing requires no activation through March 31, 2027 (UTC).

## How a team shares one GPU

- **Skip cluster setup.** Install Photerm on both ends. Run `photerm start --share` on the host to start sharing, LAN discovery and the dashboard. No Kubernetes, Slurm or per-user Python environments on the server are required.
- **Manage a single-host GPU pool.** Set per-process VRAM limits, schedule competing workloads and see active jobs and memory use on one dashboard. This beta does not combine multiple hosts into a pool.
- **Forward CUDA calls over a trusted LAN.** Your laptop can be GPU-free. After joining, try `photerm run -- python3 train.py` or use `photerm enable` to keep your usual command. Python runs locally. Supported CUDA calls and the data they need travel to the workstation.
- **Bring your own transport protocol.** TCP/IP works out of the box. The MIT-licensed transport SDK lets you replace the byte stream without rewriting CUDA forwarding or scheduling. Custom plugins currently work with a standalone Linux `photerm-server` in direct mode. Shared mode uses TCP.

## Where Photerm fits

| Existing approach | When to try Photerm |
| --- | --- |
| SSH with Python running on the server | Keep the local interpreter, dependencies and debugger while offloading GPU work. |
| [NVIDIA MIG](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/introduction.html) partitions supported hardware into isolated instances | Share idle memory among trusted teammates over a LAN. Choose MIG when hardware isolation is essential. |
| [HAMi](https://project-hami.io/docs) allocates GPU resources to Kubernetes workloads | Share a single workstation without setting up a cluster or packaging scripts into containers. |
| [OrionX](https://virtaitech.com/solution?id=4h3h0mhv8hpwm089h98vse02cx) pools heterogeneous data-center resources and supports remote access | Start with one existing NVIDIA workstation or test a custom transport in direct mode. |

**Building a transport?** See `photerm_transport_v1.h` and the TCP example in `share/photerm/sdk/`. Your plugin provides a reliable, ordered byte stream. RDMA and USB4 require separate implementations and are not bundled.

## Pick a download for each computer

Use the release assets above. The repository ZIP does not include the runtime. Install Photerm on both machines. You don’t need Kubernetes or Slurm.

| Machine | Requirements | Files |
| --- | --- | --- |
| GPU workstation | Ubuntu 22.04 or 24.04 x86_64 with a working NVIDIA driver (`nvidia-smi`) | `photerm-linux-0.1.1-rc.23-install.tar.gz` and `SHA256.txt` |
| Linux client | Either Ubuntu version above and a CUDA build of PyTorch | Same Linux archive and checksum file |
| Windows client | WSL2 with CUDA-enabled PyTorch inside Linux | `photerm-windows-desktop-wsl-0.1.1-rc.23.zip` and its `.zip.sha256` file |

**Trusted LAN only.** Keep TCP 9527 (compute), TCP 19527 (dashboard) and UDP 19529 (discovery) off the public internet. Data needed for computation travels over the network. Share the token privately with authorized members. You cannot revoke it for just one person.

## Run your first calculation

### 1. Install on the host and each Linux client

Use Bash and Python 3 with `tarfile.data_filter`. Put the archive and checksum file in the same empty directory and open a terminal there. For a Windows client, do this step on the host only.

```bash
sha256sum -c SHA256.txt &&
tar -xzf photerm-linux-0.1.1-rc.23-install.tar.gz &&
cd photerm-linux-development &&
sh install.sh install --prefix "$HOME/photerm" &&
sh install.sh verify --prefix "$HOME/photerm" &&
export PATH="$HOME/photerm/bin:$PATH"
```

In a new shell, run `export PATH="$HOME/photerm/bin:$PATH"` again.

### 2. Start sharing on the GPU workstation

```bash
photerm license status
photerm start --share
photerm status
```

Send the displayed host address and token privately to the client. Open `http://<host-ip>:19527` for the dashboard. Choose a quiet period for the first test.

### 3. Join from your computer

**Windows:** Verify the ZIP against the SHA-256 below. The beta app is unsigned. After checking its source and checksum, extract it to a local drive. Open `启动_Photerm.bat` or `photerm-preview.exe` and follow `使用说明.txt`. Use Python inside WSL2. Native Windows Python forwarding is not supported.

**Linux:** Run this in Bash. The token stays hidden while you type.

```bash
(
  read -rp 'Host address (IP or IP:port): ' node
  read -rsp 'Share token: ' token
  echo
  [[ -n "$node" && -n "$token" ]] || exit 1
  photerm join "$node" --token-stdin <<< "$token"
)
```

### 4. Verify the result from Linux or WSL2

Run this in the client environment where you installed CUDA-enabled PyTorch.

```bash
photerm run -- python3 -c 'import torch
x = torch.tensor([[1., 2.], [3., 4.]], device="cuda")
y = (x @ x).cpu().tolist()
print(torch.cuda.get_device_name(0), y)
raise SystemExit(y != [[7, 10], [15, 22]])'
```

Look for the **host GPU name** and **`[[7.0, 10.0], [15.0, 22.0]]`**. Confirm the session on the host dashboard, then try your own project. To run supported commands without the prefix, use `photerm enable`. Revert with `photerm disable`.

On the host, `photerm pause` blocks new sessions while existing work continues. Use `photerm resume` to accept new sessions again. Only run `photerm stop` once all sessions have ended.

## Help us improve the beta

**Where did you get stuck?** If it worked, we’d also like to know which GPU, framework and workload you used. We’re particularly interested in labs and small teams sharing a workstation.

[Open an issue](https://github.com/liqiu-lin/photerm/issues), email `lincupid745@gmail.com` or contact `Berlinfever` on WeChat (mention `photerm`).

```text
Host OS, GPU and driver:
Client OS, Python and PyTorch versions:
What I tried to run:
Where I got stuck or what surprised me:
Error text with tokens, keys, internal addresses and private paths removed:
```

## Scope and limits

- The beta focuses on one shared host. Tests include the RTX 5060 Ti. We have no published H100 or H200 benchmarks. Memory reclamation depends on the driver, allocation strategy and task state. Fair scheduling provides no hardware partition or guaranteed throughput.
- TCP is the default transport. Bandwidth and latency matter for large or frequent transfers. For token-by-token LLM inference, consider running a vLLM API directly on the host.
- The installer includes a transport plugin header and TCP example under `share/photerm/sdk/`. Custom plugins currently work with direct connections to standalone `photerm-server`. Multi-host pools and non-TCP plugins for isolated nodes remain roadmap items.

## SHA-256 and license

Linux archive (2,410,236 bytes)

`1e2e60df032de26aa5c18bb534efe43c1ba400409224225a12a39eb360b803e8`

Windows WSL2 ZIP (99,728,970 bytes)

`61afcf131e26c0bb24b2fccf311f17868721c498b50feb0a2c1d26900b1c7c2a`

The virtualization, elastic memory management, and scheduling engine binaries are closed-source (**All rights reserved**); no core source code is distributed in this repository or its release packages. The bundled transport plugin SDK (`share/photerm/sdk/`) is licensed under the **MIT License**. Do not decompile, resell, or redistribute the closed-source release binaries without permission.

## Optional support

If Photerm helps your team, share it with a colleague or star the repository. Donations are optional and do not affect beta access.

<p align="left">
  <img src="assets/wechat-pay-qr.jpg" alt="Optional WeChat donation" width="180" />
</p>
