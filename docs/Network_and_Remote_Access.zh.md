<a id="network-and-remote-access"></a>
# 网络与远程访问

[English](Network_and_Remote_Access.md) | [简体中文](Network_and_Remote_Access.zh.md)

本页汇总可选的传输、下载、代理、GUI 和远程桌面工作流。网络、证书和 SSH 设置请先阅读[入门指南](Getting_started.zh.md)。服务 URL 请参阅[集群参考](Cluster_Reference.zh.md#services)。

<a id="vpn-dns-and-hosts-files"></a>
## VPN、DNS 与 hosts 文件

请使用[入门指南](Getting_started.zh.md#2-connect-to-the-campus-network)中的客户端 hosts 条目和各平台说明。域名失败属于配置或网络问题；关闭 SSH 或 TLS 验证并不能解决它。

<a id="internal-ca-certificates"></a>
## 内部 CA 证书

登录节点已经配置完成。在个人计算机上，请使用唯一的 [CA 登记流程](Getting_started.zh.md#3-enroll-the-cluster-ca-when-required)。只有不使用系统信任存储的软件才需要单独配置 CA 存储。SSH 主机密钥与 HTTPS CA 无关。

<a id="file-transfer-clients"></a>
## 文件传输客户端

对于可重复的大型传输，优先使用基于 `cvgl-login` SSH 别名的 rsync，并遵循[共享存储](Shared_Storage.zh.md)指南。`scp`、SFTP、VS Code Remote SSH、SSHFS、MobaXterm、FinalShell、WinSCP 等客户端可用于小型或交互式传输。请配置非默认 SSH 端口并验证主机密钥。

现有 GUI 示例：

<details>
<summary>FinalShell 文件传输</summary>

![FinalShell 文件传输](assets/Getting_started/QQ%E6%88%AA%E5%9B%BE20220624200336.png)

</details>

<details>
<summary>Windows 上的 SSHFS</summary>

![Windows 上的 SSHFS](assets/Getting_started/QQ%E6%88%AA%E5%9B%BE20220624203058.png)

</details>

<a id="downloads-on-the-cluster"></a>
## 在集群上下载

优先使用权威数据源，并在提供校验和时进行验证。请下载到分配的共享目录，不要占用登录节点的系统盘。`curl`、`wget`、aria2、云服务商 CLI 和特定服务商客户端可能有用，但不保证已经安装。

<details>
<summary>服务商客户端截图</summary>

![服务商下载客户端](assets/Getting_started/QQ%E6%88%AA%E5%9B%BE20220317001515.png)

</details>

如果当前提供托管 aria2 服务，请向管理员获取最新端点和认证说明。不要复用截图中的端点、RPC secret 或性能设置。

<details>
<summary>AriaNg 界面示例</summary>

![固定 AriaNg 扩展](assets/Getting_started/pin_aria_ng.png)

![AriaNg 连接设置](assets/Getting_started/aria_ng_config.png)

![AriaNg 扩展选项](assets/Getting_started/aria_ng_options.png)

![AriaNg 手动任务](assets/Getting_started/aria_ng_manual.png)

</details>

<a id="proxies-and-mirrors"></a>
## 代理与镜像

选择线路时，先查看[代理状态页 proxy.cvgl.lab](https://proxy.cvgl.lab/)。按客户端使用的协议（HTTP 或 SOCKS5），比较各条线路的当前状态和过去 24 小时的探测成功率。要判断故障是否反复出现，可以查看最近 96 小时或 30 天的历史记录。如果状态页域名无法解析，请参阅[入门指南中的 hosts 条目](Getting_started.zh.md#2-connect-to-the-campus-network)。

辅助服务虚拟机提供 HTTP 和 SOCKS5 代理。在集群内（登录节点、GPU 节点、Determined 任务）使用地址 `192.168.233.8`，在校园网中使用 `10.0.1.68`。每个代理在两个地址上使用相同的一对端口：

| 代理 | 每月流量 | HTTP | SOCKS5 |
| :--- | :--- | :--- | :--- |
| Bandwagon 洛杉矶 DC5，CN2 GIA-E（默认） | 1 TB | `59889` | `59880` |
| Bandwagon 洛杉矶 DC1，CN2 GIA | 2 TB | `28889` | `20089` |
| Bandwagon 洛杉矶 DC6，CN2 GIA-E | 1 TB | `18889` | `10089` |

例如，在集群内默认代理是 `http://192.168.233.8:59889` 或 `socks5://192.168.233.8:59880`。每月流量由所有人共享，大文件下载如有国内镜像，请使用镜像。

RackNerd 的五个入口共用洛杉矶 DC-03（BGP）出口和每月 12 TB 的流量额度。

| 代理门户中的名称 | 到 RackNerd 的线路 | HTTP | SOCKS5 |
| :--- | :--- | :--- | :--- |
| `us-west-racknerd-12tb` | 优先直连，故障时自动切换到备用线路 | `58889` | `50089` |
| `us-west-racknerd-12tb-cdn` | 经 Cloudflare CDN 回源到公网入口 | `61889` | `61089` |
| `us-west-racknerd-12tb-tunnel` | 通过公开域名接入 Cloudflare Tunnel，回源到 RackNerd | `62889` | `62089` |
| `us-west-racknerd-12tb-warp-tunnel` | 从集群经 WARP 接入 Cloudflare，再通过同一条 Tunnel 到达 RackNerd 私网地址 | `63889` | `63089` |
| `us-west-racknerd-12tb-warp` | 从集群经 WARP 访问 RackNerd 公网 IP，绕过 Cloudflare Tunnel（`cloudflared`） | `64889` | `64089` |

要经 WARP 访问 RackNerd 公网 IP，集群任务可使用 `http://192.168.233.8:64889`，校园网客户端可使用 `socks5h://10.0.1.68:64089`。直连优先入口免认证。四个固定入口的账号接入信息可在代理门户的**我的接入**中查看。

不要把代理地址写进源代码。把代理变量限制在确有需要的命令或 shell 中：

```bash
export HTTP_PROXY=http://192.168.233.8:59889
export HTTPS_PROXY=http://192.168.233.8:59889
export http_proxy="$HTTP_PROXY"
export https_proxy="$HTTPS_PROXY"
export NO_PROXY=localhost,127.0.0.1,.cvgl.lab
export no_proxy="$NO_PROXY"
```

使用完毕后取消设置：

```bash
unset HTTP_PROXY HTTPS_PROXY http_proxy https_proxy NO_PROXY no_proxy
```

审核本地配置后，可以用 `proxychains-ng` 包装兼容的命令：

```bash
proxychains -q curl https://example.org/
```

部分生态系统通过自身配置支持镜像。只有在镜像得到批准且仍然有效时才使用，并验证下载的制品。不要仅为硬编码代理而修改应用源代码。

<a id="x11-forwarding"></a>
## X11 转发

策略允许时，X11 转发可用于登录节点上的轻量 GUI。Linux 通常提供 X server；Windows 用户可以使用 VcXsrv 或其他仍在维护的 X server；macOS 用户可以使用 XQuartz。

```bash
ssh -X cvgl-login
```

不要在登录节点上运行 GPU 密集型或长时间运行的 GUI 工作负载。请优先使用 Determined shell 和 [Determined AI 用户指南](Determined_AI_User_Guide.zh.md)中支持的 IDE 工作流。

<a id="remote-desktop-through-ssh"></a>
## 通过 SSH 使用远程桌面

远程桌面的可用性、内部端口和桌面环境取决于部署。连接前请先确认。如果 RDP 服务只在登录节点的 loopback 接口上启用，请使用管理员提供的当前端口建立 SSH 隧道：

```bash
ssh -N -L LOCAL_PORT:localhost:REMOTE_RDP_PORT cvgl-login
```

然后让 RDP 客户端连接 `localhost:LOCAL_PORT`。Windows 自带 RDP 客户端；Linux 客户端包括 Remmina；macOS 可使用 Windows App 或其他仍在维护的 RDP 客户端。

<details>
<summary>Windows RDP 客户端截图</summary>

![Windows RDP 设置](assets/Getting_started/QQ%E6%88%AA%E5%9B%BE20220316211436.png)

![Windows RDP 连接](assets/Getting_started/QQ%E6%88%AA%E5%9B%BE20220316211450.png)

</details>

该隧道只承载桌面流量。它不会预留计算资源、保持 Determined shell 活跃，也不会让登录节点工作负载因此变得合适。

<a id="related-guides"></a>
## 相关指南

- [入门指南](Getting_started.zh.md)
- [共享存储](Shared_Storage.zh.md)
- [Determined AI 用户指南](Determined_AI_User_Guide.zh.md)
- [自定义容器环境](Custom_Containerized_Environment.zh.md)
- [故障排查](Troubleshooting.zh.md)
