# Photerm — 轻量级 GPU 显存弹性共享与算力调度工具

**面向高校科研课题组与中小 AI 研发团队：无需部署 Kubernetes 或 Slurm，让单台 GPU 主机安全、高效地同时服务多位成员，显著改善“一人占卡、显存闲置、整卡有效利用率偏低”的常见问题。**

让团队成员从自己的电脑、笔记本等设备（Linux / Windows WSL2）直接调用局域网内其他设备的 NVIDIA GPU，保持本地代码、环境与开发习惯不变。

> **当前版本：`0.1.1-rc.23` 公测免激活版（2026-12-20）**  
> **[👉 前往 Releases 下载](https://github.com/liqiu-lin/photerm/releases)** · **[💬 Issues 反馈与定制](https://github.com/liqiu-lin/photerm/issues)** · **[🇨🇳 国内镜像（Gitee）](https://gitee.com/phototerm/photerm/releases)**  
> **Ubuntu 22.04 / 24.04 x86_64 兼容，单机局域网共享公测免激活（有效期至 `2027-03-31 UTC`），随包附带 MIT 协议传输插件开发 SDK。**

---

## 一、传统方案与 Photerm 的定位对比

高校实验室和中小研发团队通常配备 **1～4 台 GPU 主机**，由多位成员共同使用。与传统方案相比，Photerm 专注于更轻量的部署与更精细的单卡共享体验：

| 对比维度 | 共用 SSH / 人工排班 | Kubernetes + 商用池化 | 云端算力平台 | **Photerm** |
| --- | --- | --- | --- | --- |
| **部署与运维复杂度** | 低，依赖人工协调 | 高，需要专职运维与较长建设周期 | 低，但需持续按时长付费 | **轻量部署，单机即可开启共享，无需专职运维** |
| **代码 / 数据 / 环境** | 集中搬上主机，易互相影响 | 需编写编排配置与构建镜像 | 数据需上传至第三方平台 | **保留在成员本地，零代码改造、免命令前缀** |
| **显存闲置处理** | 挂机进程长期占用整卡显存 | 需额外配置回收与调度策略 | 按占卡时长计费 | **支持闲置显存自动换出至主机内存，退出即时释放** |
| **成员切换与收回** | 人工沟通与手动停进程 | 依赖队列与平台管理流程 | 手动迁移作业 | **支持命令行一键开启、接入、暂停新接入与恢复** |
| **传输层扩展性** | 无统一协议抽象 | 绑定重型编排生态 | 绑定云厂商环境 | **默认内置 TCP/IP；开放 MIT 传输插件接口（ABI v1）** |

---

## 二、两大核心能力（按主次排序）

### 核心一：单卡显存弹性共享与隔离
- **多人安全共用一张卡**：按任务进程独立统计显存、施加限额保护与隔离，减少单个调试脚本或 Notebook 锁定整张显卡的情况。
- **闲置显存自动腾位**：长时间挂起、无计算活动的任务可自动将闲置显存换出至主机内存，将真实物理显存让给正在训练的任务；任务正常退出后即时释放显存与配额，避免僵尸占用。
- **算力公平切分与看板可视化**：支持多任务并发下的公平算力分配，配套单主机 Web 实时看板（默认 `http://主机IP:19527`），便于团队负责人直观查看显存利用率、活跃任务与配额情况。

### 核心二：算力解耦与透明转发
- **零代码改造、免命令前缀**：成员端开启透明模式（`photerm enable`）后，直接运行原有 `python3 train.py`、`torchrun` 或标准 CUDA 程序，即可自动调度至算力主机执行，无需改动业务代码（`photerm disable` 可干净还原）。
- **智能动静分配与选卡**：支持“小任务本机算、大任务自动发远端”，并基于历史显存需求记录自动匹配可用显卡。

---

## 三、差异化生态能力：核心闭源 + 底层传输协议开放

- **默认开箱即用**：内置优化后的标准 TCP/IP 传输层（默认 TCP `9527`），普通局域网网线即可直接运行，无需额外配置。
- **开放通信插件接口（MIT 协议）**：底层字节流通信已抽象为独立的 C/C++ 插件接口，随安装包提供 **`share/photerm/sdk/include/photerm_transport_v1.h`** 及 TCP 参考实现 **`transport_plugin_tcp_example.c`**。社区与硬件团队可按需适配 **USB4 / 雷电、高速光模块、RDMA / RoCE** 等高速互联介质；也欢迎通过 **[GitHub Issues](https://github.com/liqiu-lin/photerm/issues)** 提出高速协议定制需求。
- **架构边界清晰**：CUDA 虚拟化、显存弹性管理与调度引擎保持闭源编译分发（`0.1.1-rc.23` 已对 21 个 Linux ELF 完成去符号加固，完整剥离 `.symtab`、`.debug_*` 与 `.comment` 区段），社区仅需关心传输通道本身。

---

## 四、下载与快速上手（`0.1.1-rc.23`）

请前往 **[Releases / 发行版下载页](https://github.com/liqiu-lin/photerm/releases)**（也可从仓库右侧栏「发行版」进入）下载并校验以下文件：

| 平台 | 文件名 | 大小 | SHA-256 | 说明 |
| --- | --- | --- | --- | --- |
| **Linux（主机 + 成员，已发布）** | `photerm-linux-0.1.1-rc.23-install.tar.gz` | `2,410,236` 字节 | `1e2e60df032de26aa5c18bb534efe43c1ba400409224225a12a39eb360b803e8` | 兼容 Ubuntu 22.04 / 24.04 x86_64，含单卡共享三项升级与 MIT 传输插件 SDK |
| **Windows WSL2（成员端，待补传）** | `photerm-windows-desktop-wsl-0.1.1-rc.23.zip` | `99,728,970` 字节 | `61afcf131e26c0bb24b2fccf311f17868721c498b50feb0a2c1d26900b1c7c2a` | Windows 电脑 / 笔记本成员端（内置 `rc.23` Linux 包，经 WSL2 接入） |

*(完整更新内容与验证摘要详见 **[Releases 发行版说明](https://github.com/liqiu-lin/photerm/releases)**。)*

### 环境要求
- **Linux 端**：Ubuntu 22.04 / 24.04 x86_64、Bash、支持 `tarfile.data_filter` 的 Python 3；
- **算力主机**：需已安装可用的 NVIDIA 驱动（`nvidia-smi` 正常）；**成员端**：可无独立显卡，需自备 CUDA 版 PyTorch 环境；
- **网络环境**：仅限受信任的局域网（TCP `9527` 计算、TCP `19527` 看板、UDP `19529` 发现），**请勿映射到公网**。

### 1. Linux 两端分别安装
```bash
sha256sum -c SHA256.txt &&
tar -xzf photerm-linux-0.1.1-rc.23-install.tar.gz &&
cd photerm-linux-development &&
sh install.sh install --prefix "$HOME/photerm" &&
sh install.sh verify --prefix "$HOME/photerm" &&
export PATH="$HOME/photerm/bin:$PATH"
```

### 2. 算力主机开启共享（免激活）
```bash
photerm license status   # 查看公测免激活模式与有效期（至 2027-03-31 UTC）
photerm start --share    # 启动共享服务、看板与局域网发现，打印接入地址和口令
photerm status
```

需要独占显卡时执行 `photerm pause`（仅暂停接收新任务，不影响已在运行的任务），恢复执行 `photerm resume`，确认无活动会话后停止执行 `photerm stop`。

### 3. 成员接入与校验
```bash
(
  read -rp '主机地址（IP 或 IP:端口）: ' node
  read -rsp '共享口令: ' token
  echo
  [[ -n "$node" && -n "$token" ]] || exit 1
  photerm join "$node" --token-stdin <<< "$token"
)
```

确认输出「GPU 连通自检通过」后，运行算例核验结果（应输出主机显卡型号及 `[[7.0, 10.0], [15.0, 22.0]]`）：

```bash
photerm run -- python3 -c 'import torch
x = torch.tensor([[1., 2.], [3., 4.]], device="cuda")
y = (x @ x).cpu().tolist()
print(torch.cuda.get_device_name(0), y)
raise SystemExit(y != [[7, 10], [15, 22]])'
```

之后即可运行 `photerm run -- python3 train.py`，或执行 `photerm enable` 开启免前缀透明模式。

### 4. Windows 成员端（WSL2 路线）
1. 将 Windows 压缩包解压至本地磁盘目录（例如 `D:\photerm-desktop\`）；
2. 双击 `启动_Photerm.bat`（或 `photerm-preview.exe`），按包内 `使用说明.txt` 接入 WSL2；
3. 公测版暂未购买商业代码签名证书，首次启动如遇 SmartScreen 提示，点击「更多信息 → 仍要运行」。

---

## 五、适用范围与能力边界（如实说明）

- **实测硬件范围**：当前已在消费级 NVIDIA 显卡上完成实测跑通（如 RTX 5060 Ti 16 GB），尚未在 H100 / H200 上完成公开压测，不对 H100 / H200 做未实测的提升比例承诺。产品面向实验室高端 GPU 共享场景，欢迎带真实工作负载申请免费试点实测。
- **跨网带宽约束**：跨机默认走局域网 TCP，超大规模高频跨网数据传输受物理网口带宽限制；同机多人共享或后续接入高速传输插件可缓解网口瓶颈。
- **当前部署形态**：当前主推 **单台 GPU 主机局域网共享**（仅限可信内网）；多机资源池与隔离模式（`photerm-node` / `photerm start --share`）下的非 TCP 硬件插件属于后续演进方向。自定义传输插件当前适用于受信任 Linux 单进程直连（独立 `photerm-server`）。
- **推理场景建议**：大模型逐 Token 推理建议直接在算力主机部署 `vLLM` API 供团队调用，不建议走逐调用透明转发。
- **Windows 与共享口令**：Windows 端当前仅支持 WSL2 透明接入路线，暂不支持 Windows 原生 Python 直连远端 GPU；局域网共享口令模式下成员共用口令，不支持单独撤销某位成员；闲置显存实际换出释放量取决于驱动、显存分配方式和任务状态。

---

## 六、反馈建议与联系开发者

项目处于持续公测与迭代阶段，欢迎带真实工作负载提出建议、报错或高速协议定制需求：

- **提交问题 / 高速协议定制需求**：**[GitHub Issues](https://github.com/liqiu-lin/photerm/issues)**（报 Bug 请顺手附上系统版本、`nvidia-smi` 输出、复现步骤与报错信息，注意删掉内网口令和密钥）
- **开发者微信**：`Berlinfever`（备注 `photerm`，欢迎沟通反馈或申请试点实测）
- **联系邮箱**：`lincupid745@gmail.com`
- **平台私信**：点击仓库右上角作者主页联系

## 七、支持开发者（自愿打赏）

Photerm 目前由独立开发者持续维护与迭代，公测期开放单机免费体验。如果项目对你的实验室或团队有所帮助，欢迎通过以下方式支持后续开发：

- 为仓库点亮 **Star**，或分享给有 GPU 共享需求的团队；
- 在 **[Issues](https://github.com/liqiu-lin/photerm/issues)** 反馈真实使用场景与问题；
- 自愿打赏请开发者喝杯咖啡（完全自愿，不影响公测功能）：

<p align="left">
  <img src="assets/wechat-pay-qr.jpg" alt="微信赞赏/收款码（知秋）" width="220" />
</p>

---

## 八、许可声明

Photerm 发行包中的虚拟化、显存弹性管理与调度引擎为闭源软件（All rights reserved），仅分发经去符号加固的编译成品，不含核心源代码；随包附带的传输插件开发 SDK（`share/photerm/sdk/`）采用 **MIT 协议** 开源。未经许可不得对闭源部分进行反编译、转售或二次分发。
