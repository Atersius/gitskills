# 网线直连宇树机器人 + SSH 排障实战记录与教程

> 环境：Ubuntu 24.04 / NetworkManager / 有线网卡 `enp12s0`（Realtek RTL8168h，r8169 驱动）/ WiFi `wlp18s0` / 宇树机器人开发计算单元 `192.168.123.164`
> 一句话结论：**直连机器人要手动给电脑配同网段静态 IP，不要等 DHCP；连不上按"链路→地址→路由→端口→服务"五层逐层排除。**

---

## 一、实战记录：本次实际遇到的问题与解决过程

### 现场环境（排查起点）

| 项目 | 实际情况 |
|---|---|
| 系统 | Ubuntu 24.04.4 LTS，NetworkManager 管理网络 |
| 有线网卡 | `enp12s0`，r8169 驱动，MAC `18:3d:2d:2b:16:9b` |
| WiFi | `wlp18s0` 已连接 `Aubo_Office`，IP `172.18.14.43/20`，默认网关 `172.18.10.1` |
| 目标 | 通过网线连接宇树机器人，`ssh unitree@192.168.123.164` |

### 问题 1：插上网线后提示"网络连接激活失败"

**现象**：系统弹出"网络连接激活失败"，有线口始终连不上；但 WiFi 上网正常。

**逐层排查（真实命令与输出要点）**：

| 步骤 | 命令 | 实际结果 | 判断 |
|---|---|---|---|
| 1 链路层 | `ip -br link`、`ethtool enp12s0` | `UP ...LOWER_UP`；`Speed: 1000Mb/s`、`Duplex: Full`、`Auto-negotiation: on`、`Link detected: yes` | 物理链路**完全正常**，不是网线/网卡/驱动坏了 |
| 2 地址层 | `ip -br addr` | `enp12s0` 只有 `fe80::ce65:.../64`（IPv6 链路本地），**没有任何 IPv4**；`wlp18s0` 有 `172.18.14.43/20` | 卡在 IP 获取阶段 |
| 2 状态 | `nmcli device status` | `enp12s0` 显示"连接中（正在获取 IP 配置）"，连接名"有线连接 1" | DHCP 一直没拿到地址 |
| 2 日志 | `journalctl -u NetworkManager \| grep -i dhcp` | `dhcp4 (enp12s0): activation: beginning transaction (timeout in 45 seconds)` → `state change: ip-config -> failed (reason 'ip-config-unavailable')` → `Activation: failed for connection '有线连接 1'` → `state changed no lease`，**每 45 秒循环重试** | 明确是 DHCP 超时、无租约，今天已失败 9 次 |
| 2 报文 | `ip -s link show enp12s0` | RX 567 包 / TX 213 包，0 errors，且持续增长 | 链路上有广播流量，但**始终没有 DHCP Offer** |
| 2 配置 | `nmcli connection show "有线连接 1"` | `ipv4.method: auto`，无静态地址、无 802.1X | 不是本机配置写错 |
| 1 稳定性 | `/var/log/kern.log` | 16:50 出现两次 `Link is Down` / `Link is Up` | 有插拔或接触不良，但非主因 |

**当时的结论**：物理层没问题，但对端不回 DHCP；历史上这个网口从未成功拿到过租约。初步判断为"对端无 DHCP 服务 / 需认证 / 需静态 IP"。

> 附加限制：当前账号没有 root 和 `CAP_NET_RAW`，`tcpdump`、`ping` 都无法运行，只能靠系统日志、NM 状态和网卡计数定位。

### 问题 2：`ssh unitree@192.168.123.164` 无响应

**现象**：运行 `ssh unitree@192.168.123.164` 后无响应（卡住/超时）。

**关键转折点——一条命令锁定真凶**：

```bash
ip route get 192.168.123.164
# 实际输出：192.168.123.164 via 172.18.10.1 dev wlp18s0 src 172.18.14.43
```

去机器人的流量**竟然走了 WiFi 默认路由**，被送去了办公室网关 `172.18.10.1`，所以超时。同时用 TCP 探测 `192.168.123.164` 的 22 / 80 / 8080 端口，全部 `TimeoutError`；`~/.ssh/config`、`known_hosts`、历史命令里都没有任何相关记录。

**进一步核实**：

- 此时 `enp12s0` 已回退到 `169.254.39.48/16`（link-local 自动地址），对应的 NM 连接名变成了 `netplan-NM-4f878547-...`，`ipv4.method` 为 `link-local`。
- 查宇树官方资料确认：`192.168.123.164` 是开发计算单元（PC2/PC4）的默认地址，用户 `unitree`，初始密码 `123`；**开发电脑应配同网段静态 IP `192.168.123.99/24`，且直连时网关、DNS 留空**（另：机器人 `G1_18921` 热点只给 App 用，不能用来 SSH）。
- 附近确实扫到 `G1_18921` 热点，佐证这是宇树 G1 设备。

**两个问题是同一根因**：网线另一头接的是**机器人内部交换机（192.168.123.0/24）**，这个网段**没有 DHCP 服务器**（所以问题 1 激活失败），且电脑没有 `192.168.123.x` 地址、流量被 WiFi 默认路由带走（所以问题 2 SSH 超时）。IP 和用户名从头到尾都没写错。

### 实际解决操作

```bash
# 1. 查有线连接的真实 UUID（注意：连接名里的 4f878547... 不是 UUID，实际 UUID 不同）
nmcli -f NAME,UUID,TYPE,DEVICE connection show
# 本机实际 UUID：a1a5f981-293a-3dd0-a1ca-be763884f14a

# 2. 改为静态 IP：同网段、不设网关、不设为默认路由（保留 WiFi 上网）
nmcli connection modify a1a5f981-293a-3dd0-a1ca-be763884f14a \
  ipv4.method manual \
  ipv4.addresses 192.168.123.99/24 \
  ipv4.gateway "" \
  ipv4.dns "" \
  ipv4.never-default yes

# 3. 重新激活并核对路由
nmcli connection up a1a5f981-293a-3dd0-a1ca-be763884f14a
ip route get 192.168.123.164
# 修复后：192.168.123.164 dev enp12s0 src 192.168.123.99  ✅
```

### 验证结果（真实数据）

| 检查 | 结果 |
|---|---|
| 22 端口 | **OPEN，0.01s 响应** |
| SSH banner | `SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.11`（与宇树机载 Ubuntu 20.04 吻合） |
| SSH 握手 | 成功，ED25519 主机密钥已加入 known_hosts；认证方式 `publickey,password` |
| 同网段 ARP | `192.168.123.164` → `4c:bb:47:27:fa:73` REACHABLE；`.161`（运控单元）、`.120` 也 REACHABLE |
| 端口对照 | `.161`、`.120` 的 22 端口 `Connection refused`（主机在线但无 SSH 服务，正常）；`.18`/`.20`/`.162`/`.163` 超时 |

用无密码模式测试时返回 `Permission denied (publickey,password)`，属于**预期结果**——说明服务端在等密码，直接运行 `ssh unitree@192.168.123.164` 输入密码即可登录。

### 本次踩过的坑

1. **把连接名里的字符串当成 UUID**：`netplan-NM-4f878547-...` 只是名称，真正的 UUID 要用 `nmcli -f NAME,UUID ...` 查（本机是 `a1a5f981-...`），否则 `nmcli connection modify` 报"没有这样的连接配置集"。
2. **只盯 DHCP 日志，没看路由**：DHCP 超时本身只说明"对端没给地址"，真正解释 SSH 超时的是 `ip route get` 显示流量走错了网卡。
3. **无 root 权限时**：`ping`、`tcpdump` 会因缺少 `CAP_NET_RAW` 失败，改用 Python socket 做 TCP 探测 + `journalctl` / `ip neigh` 同样能定位。

---

## 二、通用教程：五层排查法

以后遇到连不上网或连不上某台设备，从下往上逐层排除，**每层通过再进下一层**，不要在某一层反复试错。

| 层 | 检查内容 | 命令 | 判据 |
|---|---|---|---|
| 1 链路层 | 线、网卡、交换机是否通 | `ip -br link`、`ethtool <网卡>` | `LOWER_UP`、`Link detected: yes`、速率/双工正常、0 errors |
| 2 地址层 | 有没有有效 IP | `ip -br addr`、`journalctl -u NetworkManager \| grep -i dhcp` | `169.254.x.x` = DHCP 失败；只有 `fe80::` = 无 IPv4 |
| 3 路由层 | 流量从哪块网卡出去 | `ip route get <目标IP>` | `dev` 指向目标网卡、`src` 为同网段地址 |
| 4 端口层 | 目标端口通不通 | `nc -vz <IP> 22`、`ssh -v -o ConnectTimeout=5 <IP>` | 超时 = 不通；refused = 主机通但无服务 |
| 5 服务/认证层 | 服务与账号 | 看 SSH banner、认证方式、用户名密码 | 服务端响应正常，凭据正确 |

**最容易被忽略的是第 3 层**：即使 IP 配对了，如果默认路由被 WiFi/VPN 抢走，流量仍会走错网卡——本次问题的第二个现象正是如此。

---

## 三、直连嵌入式设备（机器人 / 开发板 / 摄像头）标准流程

1. **查设备文档**：默认静态 IP、掩码、用户名密码。宇树常见地址为 `192.168.123.164`（用户 `unitree`，初始密码 `123`）。
2. **电脑配同网段静态 IP**：如 `192.168.123.99/24`，避开设备占用地址（161 / 164 / 18 / 120 / 20 等）。
3. **网关和 DNS 留空、不设为默认路由**：否则会抢走 WiFi 的默认路由导致断网。
4. **核对路由**：`ip route get <设备IP>` 确认 `dev` 是有线网卡。
5. **验证连通**：`ip neigh` 看同网段在线设备，`nc -vz <IP> 22` 看端口，再 `ssh` 登录。

图形界面等效操作：设置 → 网络 → 有线连接 → IPv4 → 手动，填地址 `192.168.123.99`、掩码 `255.255.255.0`，网关和 DNS 留空。

---

## 四、常见坑速查

| 坑 | 说明 |
|---|---|
| `169.254.x.x` 不是"已连接" | 它是 DHCP 失败后的自动链路本地地址，看到它就说明对端没分配地址 |
| 超时 ≠ Connection refused | 超时是网络不通/防火墙丢包（查 1~3 层）；refused 是主机通但端口没服务（查第 5 层） |
| 设备热点 ≠ 设备内网 | 宇树 G1 的 `G1_18921` 热点只用于 App 通信，SSH 必须走有线 RJ45 口 |
| 双网卡默认路由冲突 | 插网线时若 WiFi/VPN 持有默认路由，内网流量可能走错口，务必用 `ip route get` 核对 |
| 连接名 ≠ UUID | `nmcli connection modify` 要传 UUID，用 `nmcli -f NAME,UUID connection show` 查 |
| 换场景要恢复配置 | 静态 IP 仅适用于设备内网；插回办公网/路由器前要改回 DHCP |

### 恢复为自动获取（DHCP）

```bash
nmcli connection modify <UUID> ipv4.method auto ipv4.addresses "" ipv4.never-default no
nmcli connection up <UUID>
```

---

## 五、命令速查卡

```bash
ip -br link                        # 网卡与链路状态
ip -br addr                        # 所有接口的 IP
ethtool <网卡>                      # 链路协商、速率、错包
ip route                           # 完整路由表
ip route get <目标IP>               # 单目标路由（关键）
ip neigh                           # ARP 邻居表
ip -s link show <网卡>              # 收发包与错误计数
nmcli device status                # NM 管理的设备状态
nmcli connection show              # 连接配置与 UUID
nmcli connection modify <UUID> ... # 修改连接配置
nmcli connection up <UUID>         # 激活连接
journalctl -u NetworkManager       # NM 日志（DHCP 失败原因）
nc -vz <IP> 22                     # 端口探测
ssh -v -o ConnectTimeout=5 <用户>@<IP>  # 详细 SSH 连接过程
```
