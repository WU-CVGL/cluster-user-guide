# Network and remote access

[English](Network_and_Remote_Access.md) | [简体中文](Network_and_Remote_Access.zh.md)

This page collects optional transfer, download, proxy, GUI, and remote-desktop workflows. Start with [Getting started](Getting_started.md) for the network, certificates and SSH setup. See [Cluster reference](Cluster_Reference.md#services) for service URLs.

## VPN, DNS, and hosts files

Use the client-side hosts entries and platform instructions in [Getting started](Getting_started.md#2-connect-to-the-campus-network). A hostname failure is a configuration or network issue; disabling SSH or TLS verification does not fix it.

## Internal CA certificates

The login node is already configured. On a personal computer, use the single [CA enrollment procedure](Getting_started.md#3-enroll-the-cluster-ca-when-required). Configure a separate CA store only for software that does not use the system trust store. SSH host keys are unrelated to the HTTPS CA.

## File-transfer clients

For repeatable large transfers, prefer rsync over the `cvgl-login` SSH alias and follow [Shared storage](Shared_Storage.md). `scp`, SFTP, VS Code Remote SSH, SSHFS, MobaXterm, FinalShell, WinSCP, and similar clients can help with small or interactive transfers. Configure the non-default SSH port and verify the host key.

Existing GUI examples:

<details>
<summary>FinalShell file transfer</summary>

![FinalShell file transfer](assets/Getting_started/QQ%E6%88%AA%E5%9B%BE20220624200336.png)

</details>

<details>
<summary>SSHFS on Windows</summary>

![SSHFS on Windows](assets/Getting_started/QQ%E6%88%AA%E5%9B%BE20220624203058.png)

</details>

## Downloads on the cluster

Prefer authoritative dataset sources and verify checksums when provided. Download into an assigned shared directory rather than the login node's system disk. Tools such as `curl`, `wget`, aria2, cloud-provider CLIs, and provider-specific clients may be useful; availability is not guaranteed.

<details>
<summary>Provider-client screenshot</summary>

![Provider download client](assets/Getting_started/QQ%E6%88%AA%E5%9B%BE20220317001515.png)

</details>

If a managed aria2 service is currently offered, obtain its current endpoint and authentication instructions from the administrator. Do not reuse endpoints, RPC secrets, or performance settings from screenshots.

<details>
<summary>AriaNg interface examples</summary>

![Pin the AriaNg extension](assets/Getting_started/pin_aria_ng.png)

![AriaNg connection settings](assets/Getting_started/aria_ng_config.png)

![AriaNg extension options](assets/Getting_started/aria_ng_options.png)

![AriaNg manual task](assets/Getting_started/aria_ng_manual.png)

</details>

## Proxies and mirrors

Check the [proxy status page at proxy.cvgl.lab](https://proxy.cvgl.lab/) when choosing a route. For the protocol your client uses (HTTP or SOCKS5), compare each route’s current status and 24-hour probe success rate. The 96-hour and 30-day histories show whether failures recur. If the page’s hostname does not resolve, see the [hosts entries](Getting_started.md#2-connect-to-the-campus-network).

The supplementary services VM runs HTTP and SOCKS5 proxies. Use the address `192.168.233.8` from the cluster (login node, GPU nodes, Determined tasks) and `10.0.1.68` from the campus network. Each proxy has its own pair of ports on both addresses:

| Proxy | Traffic per month | HTTP | SOCKS5 |
| :--- | :--- | :--- | :--- |
| Bandwagon Los Angeles DC5, CN2 GIA-E (default) | 1 TB | `59889` | `59880` |
| Bandwagon Los Angeles DC1, CN2 GIA | 2 TB | `28889` | `20089` |
| Bandwagon Los Angeles DC6, CN2 GIA-E | 1 TB | `18889` | `10089` |

For example, the default proxy is `http://192.168.233.8:59889` or `socks5://192.168.233.8:59880` on the cluster. Everyone shares the monthly traffic, so use a Chinese mirror for large downloads where one exists.

The five RackNerd entries use the same Los Angeles DC-03 (BGP) exit and share its 12 TB monthly allowance.

| Proxy portal entry | Route to RackNerd | HTTP | SOCKS5 |
| :--- | :--- | :--- | :--- |
| `us-west-racknerd-12tb` | Direct first, with automatic fallback | `58889` | `50089` |
| `us-west-racknerd-12tb-cdn` | Cloudflare CDN to the public endpoint | `61889` | `61089` |
| `us-west-racknerd-12tb-tunnel` | Public hostname routed through Cloudflare Tunnel to RackNerd | `62889` | `62089` |
| `us-west-racknerd-12tb-warp-tunnel` | WARP from the cluster, then the same Cloudflare Tunnel to a private IP on RackNerd | `63889` | `63089` |
| `us-west-racknerd-12tb-warp` | WARP from the cluster to RackNerd’s public IP, bypassing Cloudflare Tunnel (`cloudflared`) | `64889` | `64089` |

For WARP to RackNerd’s public IP, use `http://192.168.233.8:64889` in a cluster task or `socks5h://10.0.1.68:64089` on campus. The direct-first entry accepts connections without credentials. For the four fixed routes, check **My access** in the proxy portal for your account’s connection settings.

Keep proxy addresses out of source code. Scope proxy variables to the command or shell that needs them:

```bash
export HTTP_PROXY=http://192.168.233.8:59889
export HTTPS_PROXY=http://192.168.233.8:59889
export http_proxy="$HTTP_PROXY"
export https_proxy="$HTTPS_PROXY"
export NO_PROXY=localhost,127.0.0.1,.cvgl.lab
export no_proxy="$NO_PROXY"
```

Unset them when finished:

```bash
unset HTTP_PROXY HTTPS_PROXY http_proxy https_proxy NO_PROXY no_proxy
```

`proxychains-ng` can wrap compatible commands after its local configuration has been reviewed:

```bash
proxychains -q curl https://example.org/
```

Some ecosystems support mirrors through their own configuration. Use a mirror only when it is approved and current, and verify downloaded artifacts. Avoid modifying application source merely to hard-code a proxy.

## X11 forwarding

X11 forwarding may be useful for a lightweight GUI on the login node when policy permits it. Linux commonly provides an X server; Windows users can use VcXsrv or another maintained X server; macOS users can use XQuartz.

```bash
ssh -X cvgl-login
```

Do not use the login node for GPU-heavy or long-running GUI workloads. Prefer a Determined shell and the supported IDE workflow described in [Determined AI user guide](Determined_AI_User_Guide.md).

## Remote desktop through SSH

Remote desktop availability, internal port, and desktop environment are deployment-specific. Confirm them before connecting. When an RDP service is enabled only on the login node's loopback interface, create an SSH tunnel using the current port supplied by the administrator:

```bash
ssh -N -L LOCAL_PORT:localhost:REMOTE_RDP_PORT cvgl-login
```

Then point the RDP client at `localhost:LOCAL_PORT`. Windows includes an RDP client; Linux clients include Remmina; macOS clients include Windows App or another maintained RDP client.

<details>
<summary>Windows RDP client screenshots</summary>

![Windows RDP settings](assets/Getting_started/QQ%E6%88%AA%E5%9B%BE20220316211436.png)

![Windows RDP connection](assets/Getting_started/QQ%E6%88%AA%E5%9B%BE20220316211450.png)

</details>

The tunnel carries desktop traffic only. It does not reserve compute resources, keep a Determined shell active, or make a login-node workload appropriate.

## Related guides

- [Getting started](Getting_started.md)
- [Shared storage](Shared_Storage.md)
- [Determined AI user guide](Determined_AI_User_Guide.md)
- [Custom containerized environments](Custom_Containerized_Environment.md)
- [Troubleshooting](Troubleshooting.md)
