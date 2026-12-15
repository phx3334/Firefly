---
title: k8s网络
published: 2026-08-25T20:11:23+08:00
description: 以云上 VPC 为主线：地址规划、Pod 数据面选型（overlay / ENI）、Service 与入口、跨 VPC 组网、NetworkPolicy 全链路治理
image: './images/a23.avif'
tags: [k8s,计算机网络,云网络]
category: '计算机技术'
draft: false
lang: '中文'
---


## 先立主线：云上 k8s 网络要管什么

任何网络问题最终都能归到四条流量路径：**Pod → Pod**（同节点 / 跨节点）、**Pod → Service**（ClusterIP DNAT）、**Pod → 公网**（NAT / EIP 出站）、**外部 → Pod**（NodePort / LB / Ingress 入口）。后面的章节就是按这四条路径展开，再叠加跨 VPC 和治理。

### 云上的三个硬约束

1. **VPC 是三层网络，没有大二层**：没有广播 / 组播，VLAN、免费 ARP 探测这类玩法不可用，ARP 广播出不了 vSwitch；
2. **VPC 路由表只认"网段 → ENI / 网关"**：不能把单个 Pod IP 或 PodCIDR 指向某台节点。
3. **地址是全局稀缺资源**：VPC、vSwitch、Pod、Service 四段地址两两不能重叠，ENI 直通模式下 Pod 直接消耗 vSwitch 地址。

> 典型事故：两个集群都用了 CNI 默认的 `10.244.0.0/16`，平时各自相安无事；某天业务要用 CEN 打通，路由直接冲突，只能重建其中一个集群的网络。多集群规划时，Pod/Service 网段必须像 VPC 一样统一分配。

## VPC 底层：云上虚拟出来的二层 + 三层

VPC 不是一台交换机或路由器，而是云厂商用虚拟化 + 分布式转发"画"出来的一整套二层 + 三层基础设施。拆开看就四样东西：**vSwitch（虚拟交换机 / 子网）、VPC 路由平面（路由表 + 网关）、安全边界（安全组 / 网络 ACL）、底下真正干活的分布式转发集群**。

| 云概念          | 是什么                                                              | 对应自建机房                                       |
| --------------- | ------------------------------------------------------------------- | -------------------------------------------------- |
| VPC             | 一组隔离的虚拟网络，自带网段和路由表                                | 一整套机房网络                                     |
| vSwitch（子网） | VPC 内按可用区切出的子网，节点网卡挂在这里                          | 一个 VLAN / 网段                                   |
| 可用区 AZ       | 同地域内电力、网络独立的机房                                        | 一栋机房楼 / 一个机架区                            |
| 路由表          | VPC 三层路由，只认节点 / 网关 IP，不认 Pod IP                       | 核心交换机路由                                     |
| 安全组          | 挂在 ENI 上的有状态防火墙                                           | 物理防火墙 ACL                                     |
| NAT 网关 + EIP  | 节点 / Pod 出公网的固定出口                                         | 出口路由器 + 公网 IP                               |
| SLB / CLB       | 托管负载均衡，给 apiserver / Ingress 提供固定入口                   | F5 / keepalived VIP                                |
| VPC骨干         | 云厂商底层私网骨干：跨地域专用传输光纤，能够支持同一个VPC内跨AZ通信 | 某公司各地办公室接入运营商内部的大广域私网进行通信 |

云产品就是把机房硬件（服务器、硬盘、交换机）打包成 API / 控制台可调用的资源；ECS 是 KVM 虚拟化，VPC 是虚拟化网络，同 AZ 共享底层基础设施。

### VPC 与 vSwitch：虚拟出来的二层

- **VPC**：一组隔离的虚拟网络，自带网段、路由表和安全组；VPC 之间默认不通，要显式打通（Peering / CEN / VPN / 专线）。底层跨 AZ 走云厂商的 VPC 骨干
- **vSwitch（子网）**：VPC 内按可用区切出的子网，绑定一个 AZ，节点的 ENI 挂在这里；它相当于一个虚拟交换机，二层域只存在于单个 vSwitch 内部——ARP 广播出不了 vSwitch，跨 vSwitch 一律三层。
- **子网掩码建完基本改不了**：vSwitch 的 CIDR 决定了地址池大小，节点、Pod（ENI 模式）、CLB VIP、RDS、NAT 都从这里分地址；规划时按"节点数 × 2~3 + 云资源"留余量，不够只能新开子网。

### VPC 路由平面：路由表 + 网关

每个 vSwitch 有一个虚拟网关，ENI 发出的包先查 VPC 路由表，按最长前缀匹配选下一跳：

```text
ENI 发包 → 查 VPC 路由表 → 命中目的网段 → 下一跳是 ENI / NAT 网关 / 对等连接 / CEN / VPN
```

- **系统路由**：VPC 网段是 local，同 VPC 内不同 vSwitch、不同 AZ 默认互通；跨 AZ 走 VPC 骨干。
- **自定义路由**：目的网段 → 下一跳，下一跳可以是 ENI、NAT 网关、对等连接、CEN、VPN 网关等；条目有配额。
- **只认网段，不接受 BGP**：VPC 路由表是静态的"网段 → ENI / 网关"，没有 BGP；节点没法像自建机房那样把 Pod 网段动态宣告给 VPC。这就是 calico BGP 在云上失效、跨节点要么用 ENI（Pod IP 就是 VPC 地址）、要么用 overlay 封装（VPC 只看到节点 IP）的根本原因。
- **跨 VPC**：两个 VPC 之间用 Peering / CEN，路由表里加"对方网段 → 对等连接 / CEN"；网段重叠的 VPC 打不通。

### 子网、安全组、网络 ACL

**子网（vSwitch）** 是地址池、可用区、路由和安全规则的边界：一个子网内的 ENI 共享同一段地址，网络 ACL 作用在子网进出口。

**ACL（Access Control List，访问控制列表）** 本质是一张过滤清单：按"源、目的、协议、端口"逐条匹配，命中就执行允许或拒绝，全都不命中走默认动作。是几乎所有访问控制的通用模型。

ACL 这个概念在各层都出现了，载体不同、思想相同：

| 场景            | 载体                                  | 管什么                     |
| --------------- | ------------------------------------- | -------------------------- |
| 路由器 / 交换机 | 接口或 VLAN 上挂的规则列表            | 过滤经过的 IP 包           |
| 云网络 ACL      | vSwitch 的无状态规则                  | 子网进出的流量             |
| 主机防火墙      | iptables / nftables / firewalld       | 单机进出的流量             |
| 文件系统        | -                                     | 用户对文件的读 / 写 / 执行 |
| 数据库          | MySQL GRANT、Redis ACL                | 用户能操作哪些库表 / 命令  |
| 对象存储        | OSS / S3 的 Bucket ACL、Bucket Policy | 谁能读 / 写哪个桶          |
| 消息队列        | Kafka ACL                             | 哪个客户端能读写哪个 topic |
| Web 服务        | Nginx `allow` / `deny`、WAF 规则      | 哪些 IP / 请求能访问       |

共同点就三条：**有序的规则列表 + 逐条匹配 + 默认动作**。网络 ACL 只是这套模型在网络包上的应用。

#### 云上有状态防火墙 = 安全组

- **有状态**：设备记录每条连接的状态（conntrack 表）。出方向放行了一个连接，回包自动放行，不需要再写反向规则。与之相对的**无状态** ACL 只管单个包，去和回要各配一条；
- **挂在 ENI 上**：安全组绑的是虚拟网卡，一台 ECS 换网卡、加网卡，规则跟着网卡走。规则里可以直接把"另一个安全组"当作源，比如"允许 web 安全组访问 db 安全组的 3306"，机器扩缩容、IP 变化都不用改规则。

新建安全组默认拒绝所有入站、放行所有出站，所以上线一台机器第一件事是放行业务端口。

#### 网络 ACL：作用在子网边界上的无状态过滤

云上的网络 ACL 就是把交换机 ACL 那套东西虚拟化到 vSwitch 上，管的是**整个子网所有 ENI 的进出流量**：

- **挂在子网上，不跟着机器走**：一台 ECS 换到别的子网，规则立刻跟着子网变，和它自己绑的安全组无关；
- **无状态**：入站、出站各一张规则表，各自匹配单个包。放行了请求，回程要在反方向的表里单独放行，漏一条就丢包；
- **有序 + 显式拒绝**：规则带编号，从小编号往下逐条匹配，命中即停。既可以allow又可以deny,安全组只支持 allow 规则，"禁止"靠不写规则实现。

**两者是串联关系，任何一侧不放行，包就进不来也出不去**

一个包从外部进到实例，判断顺序是：先过**目的子网的 ACL 入站规则**，再进**实例网卡的安全组入站规则**，两道都放行才交给进程。出方向正好反过来：实例 → 安全组出站 → 子网 ACL 出站。所以安全组写得再准，ACL 里没放行照样不通。

**真实应用情况**： 基本上不会配置网络ACL的，它这个是粗粒度的，并且还要配置回程规则，一般就用安全组就行了。

#### 物理防火墙 ACL
机房里硬件防火墙、核心交换机上配的过滤规则，通常绑在接口或 VLAN 上。它和云安全组的三个差异：

- 多数交换机的 ACL 是**无状态**的，去程放行不代表回程放行，双向都要写；
- 它**集中在一两台设备上**，所有流量都过这台设备，是天然的瓶颈和单点；
- 规则只能写 IP 段和端口，不支持"按安全组 ID 引用"这种动态能力。

**云上这一层是分布式的：安全组跟着网卡走、网络 ACL 跟着子网走；硬件 ACL 是集中式、无状态、跟着网络设备走的。**

### 分布式转发平面

前面讲"路由表"和"安全组"，很容易误以为云上有一台统一的虚拟路由器在那儿转包。实际上不是：云厂商的物理网络本身是一张全互联的交换机网，每台接入交换机都上联到多台核心交换机，VPC 只是在这张网上切出来的逻辑网络。它的做法是**控制面集中、数据面分布**：控制器算好路由和策略，下发到每一台宿主机和交换机的转发表里，包走到哪儿，就由那台设备自己查表转发，不需要再请示中心。

一个包的实际路径是：虚拟机网卡发出 → 宿主机上的虚拟交换机查本地转发表 → 跨宿主机就用隧道封装走物理网络 → 到目的宿主机解封装 → 交给对端虚拟机。整个过程没有"先送到 VPC 网关、再送回来"这一跳，同子网、跨子网、跨可用区都是逐跳转发，所以东西向流量不会因为网关绕路。

这种结构有两个直接结果。一是能横向扩容且没有单点：多一台宿主机就多一份转发能力，不像机房核心交换机那样所有流量挤在一两台设备上。二是安全组能做成真正的分布式防火墙——上一节说它挂在网卡上、规则里能直接引用另一个安全组，根子就在这里：规则被下发到每台宿主机本地执行，包刚出虚拟机就被判断完，不用把流量拉到某台防火墙设备上过一遍，规则写得再多也不改变转发路径。

代价是排障视野变窄。控制台里你能看到的只有路由表、安全组规则这些"意图"，底下几十跳的转发过程碰不到，出问题时只能靠 VPC 流日志、宿主机抓包把路径还原出来。

## 地址规划：云上落地第一件事

### CIDR 核心（背景快速过）

早期 IPv4 按 IP 的前几个 bit 把地址分成 A、B、C 三类，每类对应固定的默认掩码：

| 类别 | 判断规则                      | 默认掩码 | 每个网络可用主机数 |
| ---- | ----------------------------- | -------- | ------------------ |
| A 类 | 第 1 位是 0（1~126 开头）     | /8       | 1677 万+           |
| B 类 | 前 2 位是 10（128~191 开头）  | /16      | 65534              |
| C 类 | 前 3 位是 110（192~223 开头） | /24      | 254                |

这种"一刀切"带来三个问题：地址大量浪费（要 300 个 IP，C 类不够、B 类一次给 6.5 万个）

CIDR（Classless Inter-Domain Routing）把"类别"彻底扔掉：地址 = **网络前缀 + 主机位**，前缀长度任意（/13、/22、/27 都行）。它同时解决两个方向的问题：

- **向内拆分（VLSM）**：同一网络里允许不同长度的掩码，按需切分。一个 /24 按部门切：

| 需求              | 分配             | 可用主机数 |
| ----------------- | ---------------- | ---------- |
| 服务器区约 100 台 | 192.168.1.0/25   | 126        |
| 研发约 60 台      | 192.168.1.128/26 | 62         |
| 财务约 20 台      | 192.168.1.192/27 | 30         |
| 点对点链路        | 192.168.1.224/30 | 2          |

这样 300 个 IP 的需求，给一个 /23（510 个地址）就够了，再也不是"C 类不够、B 类浪费"二选一。

- **向外聚合**：连续且对齐的多个网段合并成一条前缀对外宣告。例如 4 个连续 /24，第三字节前 6 位相同，聚合成一条 /22：

```text
192.168.0.0/24  ─ 第三字节 000000|00 ─┐
192.168.1.0/24  ─ 第三字节 000000|01 ─┤
192.168.2.0/24  ─ 第三字节 000000|10 ─┼─→ 192.168.0.0/22 一条路由
192.168.3.0/24  ─ 第三字节 000000|11 ─┘
```

配套规则是**最长前缀匹配**：多条路由都匹配时选前缀最长（最精确）的那条，所以聚合路由和明细路由可以共存。再加上层次化地址分配（IANA → 区域注册局 → 运营商 → 企业，每层只向上宣告一条聚合路由），今天的互联网路由表才没有爆炸。

计算公式：可用主机数 = `2^(32-前缀) - 2`（减去网络地址和广播地址）。

### 四段地址规划

云上 k8s 的典型网段规划（四层，两两不能重叠）：

```text
VPC：10.0.0.0/16                       ← 云上最大的网段，由网络组统一分配
  ├─ vSwitch-A（AZ-A）：10.0.1.0/24    ← 节点网卡从这里分 IP
  ├─ vSwitch-B（AZ-B）：10.0.2.0/24
  └─ vSwitch-C（AZ-C）：10.0.3.0/24
Pod 网段：172.20.0.0/16                ← CNI 分配，每个节点一块 /24
Service 网段：10.96.0.0/12             ← 虚拟 IP，不落在任何 vSwitch
```
跨 AZ 部署的取舍：**节点和 Pod 尽量打散到多个 AZ**，单个 AZ 故障不会带走整个集群；但跨 AZ 流量走 VPC 骨干，延迟和流量费都要计入规划。同一个 AZ 内的 ECS 共享底层机房基础设施，AZ 故障会一起挂——跨 AZ 才是云上最基础的容灾手段。

| 网段         | 谁分配                     | 被谁消耗                                                 | 规划要点                                            |
| ------------ | -------------------------- | -------------------------------------------------------- | --------------------------------------------------- |
| VPC          | 网络组 / 账号管理员        | 整个云账号的资源                                         | 一次规划到位，创建后基本改不了                      |
| vSwitch      | 网络组按 AZ 切分           | 节点 ENI、CLB VIP、RDS、NAT 等云资源；ENI 模式下还有 Pod | 按"节点数 × 2~3 + 云资源"留余量                     |
| Pod 网段     | 建集群时确定，CNI 负责细分 | 每个节点一块（flannel 默认 /24）                         | 集群起步给 /16（最多 256 个节点块），多集群统一登记 |
| Service 网段 | 建集群时确定               | 虚拟 IP，不落在任何网卡                                  | /16 或 /12，避开 VPC 和 Pod 段，建完不能改          |

两条容易踩的：   
- **Pod 网段创建后改不了**：每个节点默认切 /24，一个 /16 最多支持 256 个节点块；节点数可能增长就先给集群分 /16 甚至 /14，别等不够了再想改；
- **Service 段别和 VPC 段撞**：kubeadm 默认 `10.96.0.0/12`，如果 VPC 用了 10.96.x.x，初始化集群时就要改掉，事后改成本极高。

## Pod 网络：从创建到跨节点

### 创建 Pod 时，网络是怎么初始化的

网络初始化涉及三方：

| 角色              | 干什么                                |
| ----------------- | ------------------------------------- |
| kubelet           | 监听到 Pod 调度到本节点，串联整个流程 |
| CRI（containerd） | 创建容器，先创建 Pause 沙箱           |
| CNI 插件          | 把 Pause 的网络命名空间"配好网"       |

先起 Pause 容器的唯一目的是**持有 netns**：Pod 内所有业务容器加入它的 netns，共享 IP 和端口，`localhost` 直接互通；业务容器重启网络不用重配；Pause 死了才算 Pod 真死（重启 Pause 等于重启整个 Pod）。

```text
kubelet watch 到 Pod 调度到本节点
  ▼
CRI 创建 Pause 沙箱 → 得到一个空的 netns
  ▼
kubelet 读 /etc/cni/net.d/*.conflist，决定用哪个 CNI、从哪个网段分 IP
  ▼
调 CNI 插件（/opt/cni/bin/ 下的 bridge、flannel 等二进制）：
  1. 创建一对 veth
  2. 一端留在宿主机（插网桥或直接挂路由），另一端塞进 Pause 的 netns 改名 eth0
  3. IPAM（CNI插件的一个模块） 从本节点 Pod 网段分一个 IP 配到 eth0
  4. 容器内写默认路由，网关指向网桥
  ▼
Pod 网络就绪 → 启动业务容器，逐个加入 Pause 的 netns
```

### 同节点 Pod 通信机制
**通过虚拟网桥通信**：创建pod的时候，pod内部会有一个虚拟的eth0网口，它的对端veth连在宿主机的虚拟网桥（充当交换机，支持ARP）上，同节点pod通信时，只看mac地址，不看ip，根据mac->veth的一个关联，直接转发到目标 Pod 的 veth。

**veth直连**：calico CNI 创建 Pod 时不会建网桥，但 Pod 内还是要有一条默认路由，于是把网关写成一个**链路本地地址 169.254.1.1**——这就是 calico 的**链路本地网关**（169.254.0.0/16 是 RFC 3927（IPv4 链路本地地址自动分配规范） 保留的链路本地网段，正常规划不会拿它当 VPC / Pod 网段）。它并不是一台真实的网关设备，而是配在宿主机一侧的 veth 上：Pod 发 ARP 问 169.254.1.1 的 MAC 时由对端直接应答，包顺着 veth 就进了宿主机协议栈，包进主机后，calico 为本机每个 Pod IP 下发的 /32 精确路由生效，内核直接查表送到目标 Pod 的对端 veth。全程没有虚拟网桥，也没有广播域，ARP 只发生在 Pod 和自己那条 veth 之间。

**Cilium 同节点 Pod 直通**：不需要网桥和宿主机路由表，但同样也是采用链路本地网关。到达宿主机`lxcA`（lxc 开头是 Cilium 的 veth 命名习惯）一侧，进入内核，触发TC ingress eBPF程序，查找cilium_lxc（endpoint map），依据pod ip->veth的一个关系，直接转发到目标 Pod 的 veth。如果查不到，说明该pod不再该节点，进行其他策略。

**VPC原生CNI**: 同样不需要网桥，采用链路本地网关。每个ECS实例创建时，会分配一个ENI虚拟网卡，网卡上绑定了一个私网ip，并且还有插槽可以绑定辅助私网ip。常见的做法是，一个ENI上会有好几个插槽，每一个插槽绑定一个CIDR，例如10.0.1.16/28，一共包含16个IP地址，那么这个ECS内部最多可以存在16*插槽数量的pod。pod间通信时，也是从内部eth0出发到宿主机veth一侧，通过内核记录的路由表进行三层路由到目标pod的对端veth。

### 跨节点：自建集群的三条路

先立住 **overlay** 这个词，后面三条路都绕不开它。

**overlay（覆盖网络）** 指在物理网络之上再叠一层逻辑网络：物理设备只负责把外层包送到对面主机，不认识也不需要认识里面的地址。逻辑网络和物理网络因此解耦——物理网络怎么变，里面的地址规划可以不动。

按这个定义，三条路分成两派：

- **overlay 派（VLAN、VXLAN）**：VLAN 是最轻的一档，不封装，只在以太帧里插 4 字节 tag，在共享的物理二层上划出多个逻辑隔离域；VXLAN 是标准做法，把整个二层帧封进三层包，物理网络只看到节点的 IP；
- **underlay 派（BGP）**：不封装、不叠逻辑层，把 Pod 网段通过 BGP 直接注入物理路由表，让物理网络原生态地认识并转发 Pod 地址。

一句话：overlay 是"包中包，物理网络装看不见"；underlay 是"给物理网络发通告，让它认识新地址"。

自建集群网络自己说了算，跨节点常见2条路：

| 方案         | 对物理网络的要求                  | 原理                              | 代价                          |
| ------------ | --------------------------------- | --------------------------------- | ----------------------------- |
| VXLAN 隧道   | 节点间三层可达（UDP 4789 / 8472） | 原始二层帧整体封进 UDP + IP 包    | 封装开销、MTU 缩小            |
| BGP 直接路由 | 交换机 / 路由器配合               | 把 PodCIDR 宣告给物理网络         | 需要网络设备权限              |

#### VXLAN 模式：借物理三层

VXLAN 解决的就是 VLAN 的死穴：**不要求节点在同一广播域，只要节点之间三层 IP 能通**。做法是把原始二层帧整个封进一个 UDP 包，物理网络把它当普通 UDP 流量转发，完全不用改造。

三个核心概念：

| 概念 | 是什么                                                  | 类比       |
| ---- | ------------------------------------------------------- | ---------- |
| VTEP | 隧道端点，负责封装和解封装，一般就是节点 IP             | 快递收发站 |
| VNI  | 24 位虚拟网络标识，相当于放大版的 VLAN ID，约 1677 万个 | VLAN ID    |
| FDB  | MAC 地址到 VTEP 的映射表，决定"这个 MAC 在哪个节点后面" | 路由表     |

封装格式：`外层 IP 头 + UDP 头（标准 4789，flannel 默认 8472）+ VXLAN 头（8 字节，含 VNI）+ 原始以太帧`。

**一次跨节点通信的完整流程**（flannel VXLAN 后端，Pod A 10.244.1.2 在 node1，Pod B 10.244.2.3 在 node2；node1 10.0.2.10、node2 10.0.2.11，两台节点同网段，VXLAN 照样封装）：

```text
1. Pod A 发包，目的 10.244.2.3，查自己的路由 → 默认网关 cni0
2. node1 内核查路由：10.244.2.0/24 via 10.0.2.11 dev flannel.1
   （10.0.2.11 是 node2 的 IP，flannel.1 是 VTEP 虚拟网卡）
3. 包进 flannel.1，查 FDB / ARP 表，确定目的 VTEP 是 10.0.2.11
4. 内核 VXLAN 模块封装：
   外层 IP 10.0.2.10 → 10.0.2.11 + UDP 8472 + VXLAN 头（VNI=1）+ 原始帧
5. 包在物理 / VPC 网络里只按外层节点 IP 转发
6. node2 的 VXLAN 模块按 VNI 解封装，还原出原始以太帧
7. node2 查路由：10.244.2.3 在本地 cni0 后面 → 送到 Pod B
回程按同样的方式反向封装
```

整条路径里物理网络只看到节点 IP，VPC 的交换机、路由表、安全组都不知道 10.244.x.x 的存在。

**代价**：

- **MTU 变小**：1500 - 20（外层 IP）- 8（UDP）- 8（VXLAN）- 14（内层以太头）= 1450。Pod 网卡和 CNI 都要按 1450 配，否则大包会被静默丢弃，典型症状是"小请求正常、大响应超时、TLS 握手偶发失败"；
- **封装开销**：每包多 50 字节，带宽利用率下降约 3%，CPU 还要多做一次封装 / 解封装；

**生产使用情况**：这是今天容器跨节点最通用的方案，flannel 的默认后端就是它，calico、cilium 也都支持。核心原因是它对物理网络要求最低——节点三层可达、UDP 端口放行就行。

#### BGP 模式：让物理网络认识 Pod 地址

BGP 是反向思路：**不封装，让物理网络直接认识 Pod 地址**。

每个节点跑一个 BGP 客户端（calico 用 BIRD），把"本节点 Pod 网段 + 节点 IP"通过 BGP 通告给上游交换机或路由器。物理设备的路由表里就有了 `10.244.1.0/24 → node1`、`10.244.2.0/24 → node2` 这样的条目。跨节点通信时，包带着真实 Pod IP 直接发出去，物理网络按路由一跳跳送到对端节点，没有任何额外包头。

原理只有一句话：**BGP 是路由协议，它不搬运数据，只交换"哪个网段在谁后面"的信息**，转发还是靠每个设备各自的路由表。

**一次完整通信流程**（node1 10.0.1.10、node2 10.0.1.11，两台节点同网段，交换机与两台节点建了 BGP peer）：

```text
1. node1 的 BIRD 向交换机宣告：10.244.1.0/24，下一跳 10.0.1.10
   node2 同样宣告：10.244.2.0/24，下一跳 10.0.1.11
2. 交换机路由表：
   10.244.1.0/24 → 10.0.1.10
   10.244.2.0/24 → 10.0.1.11
3. Pod A(10.244.1.2) 访问 Pod B(10.244.2.3)，包出 Pod A
4. node1 查路由：10.244.2.0/24 → 10.0.1.11
5. 原始包直接从节点发出，源 10.244.1.2、目的 10.244.2.3，无封装
6. 交换机按 MAC 把包转发给 node2（同网段不用查 Pod 路由）
7. node2 查本地路由，10.244.2.3 在本机 → 送到 Pod B
回程对称：node2 按 10.244.1.0/24 的路由退回
```

**跨网段的前提**：上面是同网段的例子，下一跳在本地子网内，包二层直接送到对端节点，物理网络认不认识 Pod IP 都不影响。跨网段时下一跳不在本地子网，包必须先交给网关，而目的 IP 仍然是 Pod IP——比如 node1（10.0.1.10）访问 node3（10.0.3.20）上的 Pod，包到 node1 的网关时目的地址还是 `10.244.3.4`，网关和沿途每个路由器都必须有 `10.244.3.0/24 → 10.0.3.20` 这条路由，否则包到网关就丢。所以跨网段直路由的硬前提是**物理网络参与 BGP 并把 Pod 网段传播出去**，只在节点之间组 mesh 不够；物理网络做不到，就只能退到下一节的 CrossSubnet，把跨网段流量放进隧道。

**优点**：零封装、MTU 1500、性能最好；Pod IP 全程可见，抓包和设备排障直观；不依赖隧道端口。

**缺点**：强依赖物理网络能力，交换机要支持 BGP 且网络团队愿意配 peer；Pod 路由进入物理路由表，节点多了路由条目和收敛时间都要评估；

**BGP 和 VXLAN 的区别**：

|                       | VXLAN                           | BGP                           |
| --------------------- | ------------------------------- | ----------------------------- |
| 思路                  | 物理网络不认识 Pod IP，隧道封装 | 物理网络认识 Pod IP，直接路由 |
| 封装                  | 有，约 50 字节，MTU 1450        | 无，MTU 1500                  |
| 对物理网络的要求      | 节点三层可达即可                | 交换机支持 BGP、愿意配 peer   |
| Pod IP 在物理网络可见 | 不可见，只有节点 IP             | 可见                          |
| 规模瓶颈              | 隧道端点表和 FDB                | 物理路由表容量与收敛          | 

**生产使用情况**：BGP 直路由是自建 IDC 和裸金属集群的主力，calico 的经典形态，前提是网络设备权限在自己手里。公有云上基本用不了：VPC 路由表是托管的，节点没法把 Pod 网段注入 VPC，BGP 只能在节点之间交换路由。

#### BGP搭配VXLAN

两者管的不是同一件事：**BGP 负责告诉节点"对方 Pod 网段在哪、下一跳是谁"，VXLAN 负责在路由走不通的地方打隧道**。所以不是二选一，可以串起来用。

calico 的 CrossSubnet 模式就是这个组合，判断依据是"对端节点和自己是否在同一子网"：

```text
同网段：node1 10.0.2.10、node2 10.0.2.11，同属 10.0.2.0/24
node1 路由表：
  10.244.1.0/24 dev cni0 scope link        本机 Pod 网段，直连
  10.244.2.0/24 via 10.0.2.11 dev eth0     对端 Pod 网段，下一跳是 node2

1. Pod A(10.244.1.2) 访问 Pod B(10.244.2.3)，出 Pod 交给网关 cni0
2. node1 查路由，最长前缀命中 10.244.2.0/24，下一跳 10.0.2.11，出接口 eth0
3. 10.0.2.11 与 eth0 的 10.0.2.10 同子网，直接 ARP 问到 node2 的 MAC，
   包原样发出，源 10.244.1.2、目的 10.244.2.3，零封装、MTU 1500
4. node2 上 10.244.2.0/24 是 dev cni0 的直连路由，直接送到 Pod B（也就通节点pod通信时veth直连模式）

不同网段：node1 10.0.2.10（10.0.2.0/24）、node3 10.0.3.20（10.0.3.0/24）
node1 路由表：
  10.244.3.0/24 via 10.0.3.20 dev vxlan.calico   BGP 学到下一跳不在同子网，改走隧道口

1. Pod A(10.244.1.2) 访问 Pod C(10.244.3.4)
2. node1 查路由命中 10.244.3.0/24，下一跳 10.0.3.20，出接口 vxlan.calico
3. 10.0.3.20 不在 eth0 的子网里，进 vxlan.calico 后查 FDB，找到对端 VTEP 的 MAC
4. 做 VXLAN 封装：外层 IP 10.0.2.10 → 10.0.3.20 + UDP 8472 + VNI=1，
   内层原始帧不变，整包长度多 50 字节，MTU 按 1450
5. 外层包是普通 IP 包，再查一次路由命中默认路由 via 10.0.2.1 dev eth0，
   交给网关跳出本子网；沿途设备只看 10.0.3.20，不认识 10.244.x.x
6. node3 按 VNI 解封装还原原始帧，10.244.3.0/24 是本地 cni0 直连，送到 Pod C
```

关键点：同子网还是跨子网，是 **BGP 交换路由时按节点 IP 的子网关系算出来的**，算完就固化成路由表里的两种条目（直路由 / 走隧道口），转发时每个包只做一次普通查表，不额外判断。

好处：   
- **封装只落在跨网段的少数流量上**：数据中心里大部分东西向调用是同机架、同 AZ 内完成的，这部分零封装、MTU 1500、不查 FDB；只有跨网段才付出 50 字节包头和 1450 MTU 的代价。按流量分布分层，不是一刀切；
- **物理网络不用认识 Pod 网段**：跨网段走隧道穿透三层，交换机不需要为每个节点维护 Pod 路由，网络团队只要放行隧道端口（VXLAN 的 UDP 8472 / 4789）。这比纯 BGP 方案的落地阻力小很多；
- **省掉同子网的隧道开销**：纯 VXLAN 下每个跨节点包都要封装一次，每条对端节点都要维护 FDB 和 ARP 表项；同子网改直路由之后，热点路径没有这部分开销和表项压力；

代价是同一个集群里两条路径的 MTU 不一致：同子网 1500、跨子网 1450，Pod 网卡仍要按 1450 配，否则跨网段的大包会被丢。排障也要分两套看：同子网查路由表，跨子网查隧道设备和 FDB。

## 云上跨节点通信
**和自建集群最本质的不同：网络能力的边界由云厂商划定**。  
- 没有交换机和路由器权限，VLAN、BGP、组播、免费 ARP 全部失效；
- 路由表托管，只能加"网段 → 网关 / ENI"的条目，Pod 明细路由进不去；
- 二层能力只存在于单个 vSwitch 内部，跨 vSwitch 一律三层；

### VPC原生

**本质：Pod IP 就是 VPC 地址**。CNI 调云 API 把 vSwitch 的辅助私网 IP 绑到节点的 ENI 上，再配给 Pod；VPC 的控制面本来就知道每个 IP 绑在哪块 ENI 上，所以跨节点不需要 Pod 路由，也不需要隧道，VPC 自己就能把包送到对端。

**一次跨节点通信**（Pod A 10.0.1.16 在 node1、vSwitch-A（AZ-A），Pod B 10.0.2.20 在 node2、vSwitch-B（AZ-B），跨 vSwitch、跨 AZ）：

```text
1. Pod A 发包，目的 10.0.2.20；Pod 内默认路由指向主机侧 veth 的链路本地网关（169.254.1.1）
2. node1 查路由：10.0.2.20 不在本机，也不在 vSwitch-A 的 10.0.1.0/24 内，
   命中 VPC 内网路由，交给 vSwitch-A 的网关，从节点主 ENI eth0 发出
3. 包进 VPC：源 10.0.1.16（Pod IP，不是节点 IP）、目的 10.0.2.20，零封装
   VPC 按"IP → ENI"的绑定关系查到 10.0.2.20 在 AZ-B、vSwitch-B 的 node2 ENI 上，
   经 VPC 骨干从 AZ-A 送到 AZ-B，再交给 node2 的 ENI
4. node2 内核按 Pod 的 /32 路由，把包从主机侧 veth 送进 Pod B
回程对称：10.0.1.16 同样绑在 node1 的 ENI 上，VPC 直接送回
```

同 vSwitch 的节点走的是同一条路：VPC 按"IP → ENI"直接送到对端 ENI，只是少了跨 vSwitch 的那一跳，转发方式不变。

**两种落地粒度**：

- **共享节点 ENI**：节点主 ENI 绑一批辅助私网 IP，Pod 各取一个。省 ENI 配额、成本低，代价是 Pod 共用节点的安全组；
- **独占 ENI（trunk ENI）**：每个 Pod 挂一块独立 ENI，能给 Pod 配独立安全组和单独的流日志，例如 RDS 白名单直接引用 Pod 的安全组，不用再维护 Pod 网段；代价是 ENI 配额消耗快，单节点 Pod 密度更低。

**代价**：

- **地址消耗在 vSwitch 上**：每个 Pod 占一个 vSwitch 地址，单节点 Pod 上限由实例规格的 ENI / IP 配额决定，不是 `max-pods` 说了算；算错就是 Pod Pending 或子网地址耗尽，而 vSwitch 掩码建完改不了，只能新开子网；
- **Pod 生命周期受云 API 影响**：申请 IP、挂 ENI 都要调云 API，限流、配额不足、ENI 挂载延迟都会让扩容卡住；
- **和云绑定**：CNI 是云厂商插件，节点要挂 RAM 角色，换云就得换实现

### 云上 overlay（把 Flannel/Calico/Cilium 作为主 CNI）

**本质：在 VPC 上再叠一层 Pod 网络**。VPC 只负责"节点到节点"，Pod 网段由 CNI 自己管，跨节点时把原始 Pod 包封进节点 IP 之间——VPC 完全不知道 10.244.x.x 的存在。"链式"指的就是这条链上套着两层地址：外层归 VPC，内层归 CNI，两层各查各的路由表。

**一次跨节点通信**（Pod A 10.244.1.2 在 node1 10.0.1.10，Pod B 10.244.2.3 在 node2 10.0.2.11，两台节点跨网段）：

```text
1. Pod A 出包，node1 路由命中：10.244.2.0/24 via 10.0.2.11 dev vxlan.calico
2. 进隧道设备封装：
   VXLAN：加外层 IP + UDP 8472/4789 + VXLAN 头，约 50 字节
   外层 10.0.1.10 → 10.0.2.11，内层 10.244.1.2 → 10.244.2.3 原样保留
3. 外层包以节点身份进 VPC：vSwitch、路由表、安全组、流日志看到的都是节点 IP
4. node2 拆掉外层头，按本地路由把原始包送进 Pod B 的 veth
回程对称
```
**同 vSwitch 也一样走隧道**

**代价**：

- **MTU**：VXLAN 1450，Pod 网卡和 CNI 必须同步调小；云上基本是纯隧道，没有自建那种"同网段 1500、跨网段 1450"的分层，统一按封装后的最小值配；
- **VPC 层看不到 Pod**：安全组只能按节点 / ENI 配，流日志只有节点 IP，Pod 之间的访问控制只能靠 CNI 自己的 NetworkPolicy；排障要分两层——节点间不通查 VPC，节点通但 Pod 不通查隧道设备、FDB 和路由；
- **性能与成本**：每包一次封装 / 解封装，多 20~50 字节开销，跨 AZ 还要叠加 VPC 骨干的延迟和流量费；
- **换来的是地址自由**：Pod 网段随便划，不占 vSwitch 地址、不吃 ENI 配额，Pod 密度只受节点资源限制，这是大集群和地址紧张场景仍然选 overlay 的理由。

**两条路的取舍**：

| 维度            | VPC 原生（ENI 直通）             | 链式叠加（overlay）                   |
| --------------- | -------------------------------- | ------------------------------------- |
| Pod IP 来源     | vSwitch 子网，绑在 ENI 上        | 独立 Pod CIDR                         |
| 单节点 Pod 上限 | 实例规格的 ENI / IP 配额         | `max-pods`（默认 110）                |
| 地址消耗        | 每 Pod 一个 vSwitch 地址         | 不占 VPC 地址                         |
| 隔离粒度        | 可到 Pod 级安全组（视云厂商）    | 节点安全组 + NetworkPolicy            |
| 跨 VPC          | 对端要有 Pod 网段的回程路由      | 节点 IP 可达即可                      |
| 排障            | 直接看 ENI、安全组、VPC 路由     | 多一层隧道，要看 FDB / 路由 / BPF Map |

生产上，云托管集群默认基本都是 VPC 原生，overlay 更多出现在自建集群、多集群互通和 vSwitch 地址不够的场景。

## 云上 CNI 选型

### 先理清：CNI 和数据面模式是什么关系

CNI（Container Network Interface）是一份**接口规范**，只规定两件事：kubelet 怎么调插件，插件怎么把结果（分配的 IP、网关、路由）返回给 kubelet。

它不管包具体怎么转发。一个完整的 CNI 方案通常包含四块：

| 模块        | 干什么                                       | 典型实现                                 |
| ----------- | -------------------------------------------- | ---------------------------------------- |
| IPAM        | 从 Pod 网段给这个 Pod 分 IP                  | host-local、calico-ipam、云厂商 ENI 分配 |
| 网卡配置    | 建 veth、插网桥或写路由，把 IP 配到容器 eth0 | bridge 插件、各 CNI 自己的插件           |
| 数据面      | 决定跨节点怎么通                             | VXLAN、IP-in-IP、BGP、ENI 直通           |
| 策略 / 服务 | 可选：NetworkPolicy 引擎、Service 转发       | calico Felix、Cilium eBPF、kube-proxy    |

所以"选 CNI"选的是一个插件和它背后的数据面组合：flannel 是"CNI + VXLAN"，calico 是"CNI + BGP / VXLAN + 策略"，cilium 是"CNI + eBPF"，Terway 是"CNI + ENI 直通"。

VXLAN、BGP 这些是**数据面的实现手段**，CNI 是**调用这些手段的规范和外壳**。同一个 CNI 能换数据面（calico 支持三种后端），同一个数据面也能被多个 CNI 使用（flannel 和 calico 都用 VXLAN）。这也说明"选 flannel 还是 calico"和"用 VXLAN 还是 BGP"是两个不同层面的问题。

### flannel：只解决连通性

**是什么**：最简单的 CNI 插件，只做一件事——把跨节点 Pod 网络打通。不做网络策略，不做 Service 转发。

**架构**：每节点一个 flanneld（DaemonSet），从 apiserver / etcd 拿集群网段和节点分配表，给本节点切一块 PodCIDR，把模式信息写进 `/etc/cni/net.d/` 的 conflist；网卡配置由标准的 bridge 插件完成，跨节点转发由内核完成（VXLAN 模块）。

**优缺点**：组件少、配置简单、稳定、好排查；代价是功能少（没有策略、没有 L7），适合小集群、学习环境、只要求连通的场景；需要网络策略就不要单用它。

### calico：路由 + 策略，自建集群的主力

拥有**可选的 BGP 路由数据面**和**完整的 NetworkPolicy 实现**。自建 IDC 里它是出现频率最高的选择，也是很多托管 k8s 服务的策略底座。

**架构**：

| 组件                    | 位置               | 职责                                                                   |
| ----------------------- | ------------------ | ---------------------------------------------------------------------- |
| Felix                   | 每节点 DaemonSet   | 核心：把期望状态写进内核——路由、iptables 规则，ipset规则             |
| BIRD                    | 每节点（BGP 模式） | BGP 客户端，和其他节点 / 交换机交换 PodCIDR 路由                       |
| confd                   | 每节点             | 监听配置变化，通知 BIRD 重算路由                                       |
| Typha                   | 集群级（大规模）   | 缓存 apiserver 事件分发给各节点 Felix，避免几千个 watch 打爆 apiserver |
| CNI 插件                | 每节点             | 建 veth、配 IP、写路由，把 Pod 注册给 Felix                            |
| calico-kube-controllers | 集群级             | IPAM 块回收、策略同步等控制器逻辑                                      |

**IPAM**：按 block 动态分配，不是给每个节点静态切 PodCIDR。默认的 calico-ipam 不看 Node 的 `podCIDR` 字段，自己维护一个全局 IPPool（就是建集群时给 Pod 的网段，如 `10.244.0.0/16`），再切成 block 按需分配：节点上第一个 Pod 要 IP 时，calico-ipam 发现本地没有可用 block，就从 IPPool 里挑一个空闲 block（默认 /26，64 个地址）绑定到本节点，写成 IPAMBlock 对象（记录归属节点、CIDR 和已分配的 IP）；之后这个节点的 Pod 都从这块里分，用完再申请下一块。节点删除或 block 空了，由 calico-kube-controllers 回收。blockSize 可以在 IPPool 里改（IPv4 默认 26），节点密度大就调小提高利用率，代价是 block 数量和路由条目变多。和 flannel 每节点固定一块 /24 相比，这种方式对 Pod 密度差异更友好，地址利用率更高。

**除了上述策略也可以采取云厂商IPAM,这个pod ip获取方式已经在上文说过了**

**数据面模式**：

| 模式        | 原理                                              | 适用                       |
| ----------- | ------------------------------------------------- | -------------------------- |
| BGP         | 把节点 PodCIDR 宣告给物理网络或节点间同步，不封装 | 自建 IDC，交换机支持 BGP   |
| VXLAN       | 同 VXLAN 原理                                     | 云上、需要跨三层           |
| CrossSubnet | 同子网直路由，跨子网才封装                        | 大规模集群，兼顾性能与通用 |

**策略是什么**：NetworkPolicy 本质是一张 L3/L4 白名单——按标签选中 Pod，被选中的方向只放行规则里写的来源 / 目的和端口，没写的默认拒绝；没有策略选中的 Pod 仍然全通。它只是一个 API 对象，自己不执行；calico 的 Felix 在每个节点把策略翻译成 iptables 链，按 Pod 的 veth / IP 匹配流量，在内核里过滤，所以策略是**分布式执行**的：每个节点只管本机 Pod 的进出流量，不经过中心网关。

**ipset 是什么**：内核里的一个 IP 集合容器，把一批 IP / 网段 / 端口预存成哈希表（`hash:ip`、`hash:net`、`hash:ip,port`）。iptables 规则不逐个写 IP，只引用集合名，匹配时做一次哈希查找。calico 把策略里"一组源 / 目的 IP、端口"都写成 ipset，Pod 扩缩容或策略变化时只更新集合内容，不用重写 iptables 链；比纯 iptables 逐条遍历快，但包仍要走 netfilter，几千条策略的规模下还是有开销。

### cilium：eBPF 数据面，云上可观测性最好

**是什么**：Cilium 是一个基于 eBPF 的开源云原生网络、安全与可观测性平台，同时也是一个 CNI 插件。它由 Isovalent 发起，是 CNCF 毕业项目，现在由 Cisco 支持。flannel / calico 更多是"把 Pod 网络打通"（calico 额外提供策略），Cilium 则把网络转发、Service 负载均衡、NetworkPolicy、L3-L7 策略和流量观测放在同一个 eBPF 数据面上。

**能做什么**：

- 网络：可以作为CNI插件，支持overlay，native routing，多集群网络互通
- 安全：基于 identity 的 NetworkPolicy，支持 L3/L4 和 L7；
- 服务：eBPF 替代 kube-proxy。
- 可观测：Hubble 提供实时流量、策略裁决和 metrics；

**和传统 CNI 的根本区别**：传统 CNI 用内核现成的网桥、路由、iptables 拼装转发逻辑；Cilium 用 eBPF 程序挂到网络栈钩子上执行转发和策略，规则存在 BPF Map 里，查找是 O(1)。以及一套新的心智模型。官方定义和最新能力以 [Cilium 官方文档](https://docs.cilium.io/) 为准。

#### eBPF带给cilium的能力

- 传统 CNI：需求固定 → 用内核已有的 iptables / 路由 / 隧道模块**拼装**转发逻辑；
- Cilium：需求任意 → Agent 把需求**编译成 eBPF 程序**，注入内核网络栈的关键路径，数据包在内核态一路被"程序化"处理。

这个差异带来几个质变：eBPF 程序运行在内核态，没有 iptables 那种逐规则遍历；很多路径直接绕过 netfilter，socket 层就能完成转发；还能看到 L7（HTTP 路径、gRPC 方法）。

#### 架构与组件

![cilium架构：Node 内 Agent 守护进程经 BPF Tools 管理 Maps 和 BPF 程序，Watchers watch apiserver；Cilium Operator 集群级组件](./images/cilium-overview.png)

| 组件            | 位置                | 职责                                                                                                        |
| --------------- | ------------------- | ----------------------------------------------------------------------------------------------------------- |
| cilium-agent    | 每节点 DaemonSet    | 核心执行者：watch apiserver 拿 Pod / Service / NetworkPolicy，编译并加载 BPF 程序、维护 BPF Map，兼 CNI 后端与指标、Hubble 采集 |
| Cilium Operator | 集群级 Deployment   | 干"每集群一次"的活：IPAM 分配、identity 回收、CRD 与节点事件；不参与转发，短暂挂掉集群照常跑              |
| CNI 插件        | 每节点 /opt/cni/bin | kubelet 调它配网，它通过本地 API 找本节点 Agent 要 IP、注册 Endpoint                                        |
| Hubble server   | 内置于 agent        | 把 BPF 数据面产生的事件组装成 flow，存本节点内存 ring buffer，对外提供 gRPC 查询                            |
| Hubble Relay    | 集群级 Deployment   | 汇总所有节点 Hubble server 的流，CLI / UI 只连它一个端点，集群视图靠它拼出来                                |
| Hubble UI       | 集群级 Deployment   | Web 界面：服务依赖图、flow 列表、策略命中，数据来自 Relay                                                   |

Agent 的核心数据结构是两样东西：**BPF Map**（内核哈希表，存 endpoint、service、策略规则，查找 O(1)）和 **BPF 程序**（挂在网卡 tc 层 / 容器 veth 上，每个包执行）。

#### Agent 与 Operator

这一对最容易混。先给结论：**agent 挂了，本节点新建 Pod 建不起来，但已经在跑的 Pod 网络不会断；operator 挂了完全不影响转发和策略，只影响「新东西」的创建**

**cilium-agent（每节点）是唯一真正干活的人**：

- **数据面**：启动时把 eBPF 程序编译加载到内核（veth / 网卡 tc 的 ingress、egress 钩子，还有 socket 层 hook），之后策略、Service、NAT 的变化都表现为改 BPF Map 内容或替换程序，而不是改 iptables 链；
- **状态同步**：watch apiserver 的 Pod / Service / Endpoints / NetworkPolicy / Node，把期望状态翻译成 endpoint、ipcache、policy、services 这几张 Map 的内容
- **CNI 后端**：kubelet 调 `/opt/cni/bin` 里的插件，插件再经本地 API 找 agent 要 IP、建 veth、注册 Endpoint，真正配网的是 agent；
- **本节点观测**：暴露 `cilium_*` 指标，并内置 Hubble server 采集 flow。

**Cilium Operator只做「每集群一次」的事**：

- **IPAM**：cluster-pool 模式下给节点分配 PodCIDR 写进 CiliumNode CRD；
- **垃圾回收**：清理没人引用的 CiliumIdentity、节点删除后残留的 endpoint 与 IP 记录；
- **CRD 与节点生命周期**：注册 / 升级 Cilium 系列 CRD，处理k8s节点加入、删除事件；

它挂掉的症状很典型：**现有流量、策略、Service 全正常，但新节点分不到地址、identity 回收停摆**，新 Pod 卡在 `ContainerCreating` 或 `Pending`。

**IPAM**:
- **Cluster Pool（默认模式）**：由 Cilium Operator 管理集群级总 CIDR（如 `10.0.0.0/16`），节点加入时为其静态分配固定掩码的独立 Pod CIDR（默认 `/24`）并写入 `CiliumNode`。每节点单条聚合路由，架构简单。
- **Multi-Pool（多地址池模式）**：支持通过 `CiliumPodIPPool` CRD 定义多个独立的 IP 池，可按命名空间（Namespace）或 Pod 注解（Annotation）分配不同网段；支持动态追加新池与按需扩缩。calico新版IPAM支持的功能和这个也差不多，只是实现方式不同。
- **flannel模式**：和**Cluster Pool（默认模式）**策略几乎一样，只是权威是`kube-controller-manager`。适合原集群本就是由`kube-controller-manager`来管理podCIDR的。
- 也支持云厂商IPAM

#### Hubble的可观测性

**flow 从哪来**：Hubble 不抓包，数据是数据面 BPF 程序在转发和策略裁决时"顺手"上报的。前面组件表里的 Hubble server 内置于每个 cilium-agent，消费本节点 ring buffer 里的数据面事件，再用 endpoint 补上 namespace、Pod、workload、identity 等元数据，组装成一条条 Flow（网络通信事件记录）；Relay 汇总所有节点的流，CLI / UI 只连 Relay 一个端点。

```text
BPF 程序（veth tc / socket hook）
  ▼ 观测到的事件：新建连接、策略裁决、DNS、L7 请求
ring buffer → cilium-agent：补元数据、组装 Flow
  ▼
本节点 ring buffer（Hubble server）→ Hubble Relay → CLI / UI / gRPC
```
verdict（这某条流量做出的最终处置结果）来源于eBPF程序的处理结果，能够获得处置的结果和异常的原因，`tcpdump`只能看到结果。
#### Endpoint 与 Identity：Cilium 怎么"认"一个 Pod

Cilium 不按 IP 管理对象，而是两个抽象：

- **Endpoint**：一组共享网络身份的容器（约等于一个 Pod 的 netns），每个 Endpoint 有自增 ID。Agent 在 veth 两端都挂 BPF 程序——进 Pod 和出 Pod 的流量，第一站就是 Cilium 的程序；
- **Identity**：把 Endpoint 的标签（namespace、app、version...）映射成一个 16 位范围内的身份 ID。策略不写"允许 10.244.1.5"，写"允许身份为 prod-frontend 的"——IP 漂了无所谓，身份跟着标签走。

这就是 Cilium 策略最大的卖点：以身份为中心，而不是以 IP 为中心。Pod 重建、IP 变了，标签没变，策略自动跟上。

#### 数据面：BPF 程序挂在哪、数据怎么走

![cilium数据面：Daemon 生成 BPF 程序，字节码注入到 eth0 和各容器 veth 上](./images/cilium.png)

```text
Pod A(10.244.1.2, node1) → Pod B(10.244.2.3, node2)：

Pod A eth0
  ▼ veth 出端：lxc-xxx 的 BPF 程序（egress）
  │ 查 endpoint map：目的 IP → Pod B 的 identity
  │ 查 policy map：源 identity → 目的 identity 是否放行（L3/L4 决策，内核态完成）
  ▼ node1 路由：下一跳 node2（native routing 或 VXLAN 隧道）
  ▼
node2 入站：lxc-yyy 的 BPF 程序（ingress）再做一次策略检查 → 直送 Pod B
```
### 总结
|              | flannel             | calico                     | cilium                                   |
| ------------ | ------------------- | -------------------------- | ---------------------------------------- |
| 数据面       | 内核 vxlan 模块     | 内核路由表                 | **eBPF 程序 + BPF Map**                  |
| Service 转发 | kube-proxy iptables | kube-proxy iptables / ipvs | **自己用 eBPF 做 DNAT，替代 kube-proxy** |
| 策略执行     | 无                  | iptables 链（O(n)）        | **BPF Map 哈希查找（O(1)）**             |
| L7 能力      | 无                  | 无                         | 有（socket 层 hook，可看 HTTP 语义）     |

#### 优缺点

**优点**：

- 性能最好的一档：数据面全在内核态编程，无逐规则遍历、无用户态切换；大规模 Service / 策略下延迟几乎不涨；
- 以身份为中心的策略 + L7 支持：能按 HTTP 路径、gRPC 方法做访问控制；
- 可观测性极强：Hubble 能看到每条流量的 policy verdict（放行 / 丢弃原因），排障从"猜 iptables 链"变成"看结构化事件"；
- 替代 kube-proxy，原生支持带宽管理、加密等，组件越并越少。

**缺点**：

- 内核版本要求高
- 学习曲线陡峭：eBPF、BPF Map、identity 一套新心智模型；排障要用 bpftool / cilium-cli / Hubble，传统 tcpdump 只能看到表层；
- 资源消耗：每节点 Agent 常驻 + 编译 BPF 程序的 CPU 开销，小集群上收益不明显。

**怎么选**：普通业务、追求稳 → calico（成熟、策略够用）；云原生深度玩家、微服务安全治理、大规模高性能诉求 → Cilium。趋势上 Cilium 是明确的下一代方向，但落地前先确认内核版本和团队学习成本。

### VPC原生CNI

**是什么**：云厂商提供的 CNI 插件，Pod 直接使用 VPC 地址——Pod IP 就是 ENI 或 ENI 辅助私网 IP，跨节点交给 VPC 原生路由，不做任何封装。代表是阿里云 Terway、AWS VPC CNI、腾讯云 VPC-CNI；它和 flannel / calico / cilium 不是同一类，后者自己造一层 Pod 网络，前者把 Pod 直接塞进 VPC。

**能力边界**：

- 转发、路由、跨 AZ 全交给 VPC，无封装、MTU 1500；
- Pod IP 在 VPC 里可见，VPC flow log、网络 ACL 能直接看到 Pod；独占 ENI 模式下还能给 Pod 绑独立安全组；
- 但 Pod 级策略不是 VPC 自带的：Terway 默认模式用 Calico Felix 执行 NetworkPolicy、kube-proxy 做 Service 转发；DataPath V2 / IPvlan 模式再换成 Cilium eBPF 替代 kube-proxy 和策略。所以"VPC 原生"说的是地址和转发，策略与 Service 仍要靠叠加的组件。

**优缺点**：

- 优点：性能最好的一档（无封装、MTU 1500）；Pod IP 在 VPC 里可观测、可绑安全组；跨 AZ、跨 VPC 直接用 VPC 的 Peering / CEN，不用自己维护隧道；
- 缺点：地址消耗大，每个 Pod 一个 vSwitch IP；受 ENI / IP 配额硬限制，配额到顶就是 Pod Pending；创建 Pod 依赖云 API，限流、ENI 挂载延迟会拖慢扩容；和云厂商绑定，换云要换插件。

**怎么选**：云上生产、性能敏感、需要 Pod 级安全组或流日志 → 优先 VPC 原生；vSwitch 地址不够、要多集群互通、或想跨云可移植 → overlay。托管集群默认基本都是 VPC 原生（ACK 默认 Terway、EKS 默认 VPC CNI）。

## Service 与南北向入口

### 先分清：内核原生 vs 用户态

数据面真正干转发 / 封装的是内核原生能力：VXLAN、veth、网桥、路由表、FDB、ARP 表、iptables、IPVS，都是内核模块或内核网络栈的一部分。

控制面跑在用户态：BGP 协议本身内核不认识，是 BIRD / gobgp 算好路由再写进内核；flanneld、calico、cilium-agent、kube-proxy 也都是用户态进程，负责把期望状态翻译成内核表项，自己不转发包。

分清这条线，排障时就知道该看"内核表"还是"用户态进程日志"。

### CCM：把 Service / Node / Route 翻译成云资源

k8s 自己不认识阿里云 CLB。`type: LoadBalancer` 的 Service 能被分配 VIP、Node 能带上一堆云上标签，是因为集群里有一个 **Cloud Controller Manager（CCM）** 在调云 API。

CCM 是 k8s 的云厂商适配层，不转发任何包，一般只跑2个控制器：

| 控制器 | 干什么 | 和网络的关系 |
| --- | --- | --- |
| Service controller | watch `type=LoadBalancer` 的 Service，调云 API 创建 / 更新 CLB、监听器、后端服务器组、健康检查；Service 删除时回收 CLB | 南北向入口的 CLB 就是它建的 |
| Node controller | 给节点打 providerID、可用区 / 实例规格标签、污点，云上实例删除时同步删对应k8s的Node对象 | ENI 模式要靠 providerID / 实例信息找网卡 |

**托管集群和自建集群的区别**：

- ACK / EKS 这类托管集群，CCM 由云厂商负责部署和维护（ACK 一般能在 `kube-system` 看到 `cloud-controller-manager`），不用自己装
- 自建集群要自己部署 CCM，并给它对应的 RAM 角色 / 权限，否则 `LoadBalancer` Service 会一直 Pending。

**Service annotation 就是传给 CCM 的参数**：CLB 规格、带宽、公网 / 私网类型、健康检查、是否复用 CLB，都是通过 `service.beta.kubernetes.io/alibaba-cloud-loadbalancer-*` 这类 annotation 下发的。CCM 把这些字段翻译成云 API 调用，kube-proxy 只负责后面的 NodePort → Pod。

### CLB 的本质：分布式软件转发服务，不是一台机器

阿里云 CLB（Classic Load Balancer）和 VPC、NAT 一样，是云厂商分布式转发平面上的一个逻辑对象，在控制台上能感知到的只有四样东西：**一个 VIP、若干监听器、后端服务器、健康检查**。

工作模型是**监听器 + 转发规则**：一个 CLB 实例挂一个 VIP，按协议 / 端口切监听器（TCP / UDP 做四层转发，HTTP / HTTPS 做七层路由），监听器里配转发规则（按域名、路径分发）和后端服务器组，健康检查负责把坏后端摘除、恢复后加回。

集群里会遇到两类 CLB，职责完全不同：

|        | apiserver CLB                                                                                                                      | 业务 CLB                                      |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| 谁创建 | 创建托管集群时自动建，你不管                                                                                                       | 你自己建（LoadBalancer Service / Ingress）    |
| 位置   | 默认是集群 VPC 内的**私网 CLB（不绑 EIP）**，后端是托管 apiserver 节点的 6443；只有显式开"公网访问"才额外开公网 CLB（自带公网 IP） | 随 Service / Ingress 创建，公网还是私网由你选 |
| 谁在连 | kubelet、kubectl、CI/CD、控制面组件                                                                                                | 外部用户和调用方                              |
| 作用   | 给集群一个稳定的 API 入口，多 apiserver 挂在同一个 VIP 后面做 HA                                                                   | 业务流量的南北向入口                          |

**CLB VIP 的作用**：VIP 是这个实例的"服务地址"，不绑定在任何网卡上——**它是内网还是公网取决于实例类型，别一概当成内网 IP**：

- **私网 CLB**：VIP 是 vSwitch 网段里分的内网 IP，只在 VPC 内可达，外网连不进来。要让外网访问，给它绑一个 EIP——外网客户端连 EIP，EIP 把流量转进这个内网 VIP，这才是"内网 VIP + 外网 EIP"的模型；
- **公网 CLB**：VIP 就是系统分配的固定公网 IP（与实例强绑定，不是 EIP，不能换绑），外网客户端直接连 VIP，中间没有 EIP 这一层。

无论哪种地址，客户端只连这一个 VIP，CLB 的转发集群负责把连接摊到健康后端，坏节点被健康检查自动摘除。你只需在 DNS 和客户端配置里写这一个地址，后端扩缩容、换节点都不用改配置——这和 Service 的 ClusterIP 是同一个思想，只是 CLB 在集群外面、ClusterIP 在集群里面；ClusterIP 只在集群内有意义，CLB VIP 是给集群外客户端用的稳定入口。

两条完整链路。

apiserver CLB（控制面；默认私网、不绑 EIP）：

```text
kubelet / kubectl / CI-CD（VPC 内直连，或本地经 VPN / 专线进来）
  → apiserver CLB VIP:6443
  → 监听器健康检查，挑一台健康的 apiserver
  → 托管 apiserver 节点
回包原路返回；某台 apiserver 挂掉 → 健康检查摘除 → 自动摊到剩下的，客户端无感知
```

业务 CLB（数据面；公网 CLB + kube-proxy 模式）：

```text
客户端 → DNS 解析到 CLB 的公网地址（公网 CLB 的固定公网 IP，或私网 CLB 绑的 EIP）
  → 安全组放行 → CLB 监听器（L4 转发；要七层路由就交给 Ingress Controller Pod）
  → 节点 NodePort（externalTrafficPolicy 决定要不要 SNAT）
  → kube-proxy DNAT：NodePort → Pod IP
  → Pod
回包原路返回：Pod → 节点 → CLB 公网地址 → 客户端
```

链路长，排障按段切：DNS 解析对不对 → CLB 健康检查和安全组 → NodePort 通不通 → Service Endpoints 里有没有 Pod。

### 外部 → Pod：从输入 URL 到后端 Pod

上面 CLB 那条是 L4 入口；如果集群前面挂了 Ingress 做七层路由，链路会多一跳。下面是完整流程：

```text
浏览器 → DNS → Ingress Controller → Service(ClusterIP) → kube-proxy DNAT → Pod
```

以 `a.com/api/*` → `blog-api` 为例：`blog-api` 监听 8080，起了 3 个副本，service 同名，ingress 把 `a.com/api/*` 转到它的 8080 端口。用户在浏览器输入 `https://a.com/api/health` 回车，发生了什么？

**第 1 步：DNS 解析**

浏览器先查 DNS，把域名 `a.com` 解析成一个 IP。这个 IP 通常就是 ingress controller 对外暴露的地址：

- 云上一般是 ingress controller 的 `LoadBalancer` 类型 service 分配到的外部 IP；
- 自建集群可能是某个节点的 IP + `NodePort`，直接用的节点 IP。

总之，这个 IP 指向的是 **ingress controller 所在的 Pod**，而不是你的应用 Pod。

**第 2 步：建立 TCP 连接 + TLS 握手（HTTPS）**

浏览器与该 IP 的 443 端口建立 TCP 连接，然后进行 TLS 握手。ingress controller 上配置的证书（可以来自 cert-manager 自动签发，或手动挂的 Secret）会返回给浏览器，双方协商出加密通道。如果是 HTTP 则跳过 TLS，直接到 80 端口。

**第 3 步：发送 HTTP 请求**

浏览器发出 HTTP 请求，关键字段包括：

- `Host: a.com`（请求的是哪个域名）
- `Path: /api/health`（请求路径）
- `Method: GET` 等。

注意：这俩字段（Host + Path）正是 ingress 能做 7 层路由的"原材料"——纯 service 是看不到这些的。

**第 4 步：请求到达 ingress controller**

数据包到达 ingress controller 的 Pod。它通常以 Deployment 部署，里面跑着一个真正的 7 层代理（如 nginx），监听 80/443。

**第 5 步：ingress controller 匹配路由规则（7 层路由核心）**

ingress controller 启动后，会通过前面讲过的 **list-watch 机制持续监听 API Server 上的 Ingress 资源**。当你 `kubectl apply` 那条 ingress 规则时，controller 就把规则翻译成自己内部的代理配置（比如 nginx 的 `server` / `location`），并 reload 生效。

所以当请求到来，根据 `Host: a.com` + `Path: /api/health` 一查，命中规则："`a.com/api/*` → service `blog-api` 的 8080 端口"。

**第 6 步：定位后端 service（ClusterIP）**

ingress controller 现在知道目标是一个叫 `blog-api` 的 service、端口 8080。在集群里，`blog-api` 这个 service 有一个**虚拟 IP（ClusterIP，例如 10.96.0.20）**和映射端口。ingress controller 把请求的目标地址设为 `10.96.0.20:8080`，**建立新的 TCP 连接**，准备转发。

**第 7 步：四层负载均衡——把 ClusterIP 换成某个 POD 的 IP**

转发包进入 ingress controller 所在节点的内核，然后在路由决策前被节点上的转发规则拦下——这些规则是 kube-proxy watch Service / Endpoints 后生成的，作用就一件事：把目标 `10.96.0.20:8080` 换成某个真实 POD 的 `IP:8080`。

kube-proxy 常见的有 iptables 和 ipvs 两种工作模式，负载均衡的实现方式不一样：

- **iptables 模式（默认）**：转发包在根据内核中的 iptables 规则链匹配这个 ClusterIP，然后每个后端 POD 写一条 iptables 的 DNAT 规则，并把它们串成一条"概率链"。以 `blog-api` 有 3 个健康副本为例：

  - 第 1 条：以 1/3 的概率命中，把目标 DNAT 成 POD-1（`10.244.1.15:8080`）；没命中（剩 2/3）就继续往下；
  - 第 2 条：在剩下的流量里以 1/2 的概率命中，DNAT 成 POD-2（`10.244.2.23:8080`）；没命中就继续；
  - 第 3 条：无条件（100%）命中，DNAT 成 POD-3（`10.244.3.7:8080`）。

  缺点：新连接的分配没有顺序保证，短时间内连接分布可能抖动；遇上长连接时，不均衡会更明显。

- **ipvs 模式**：同样转发包根据内核中的 iptables 规则链匹配这个 ClusterIP，然后 kube-proxy 用 Linux 内核的 LVS（IP Virtual Server）来干活。它为 `blog-api` 的 ClusterIP:Port 建一个"虚拟服务"，下面挂 3 个真实服务器（就是 3 个 POD 的 IP:Port），以下是常见的调度算法：

  - `rr`（轮询 round-robin）：请求一个一个轮流分给各 POD；
  - `lc`（最少连接 least connection）：优先发给当前连接数最少的 POD；
  - `sh`（源地址哈希 source hashing）：同一客户端 IP 总落到同一 POD，实现**会话保持**。

  ipvs 是内核态转发、性能远高于 iptables，集群 service 数量很大时推荐开启。

**补充**：无论是 iptables 还是 ipvs 模式，在进行 DNAT 时，ClusterIP → Pod IP 的这条记录关系都会写到 conntrack 里面，后续这条连接上的所有包都不走规则链了，直接通过 conntrack 进行转发，回程包也是一样。但是对于 eBPF 模式，一般来说在这个场景下是不需要 conntrack，因为它自带连接追踪，但在其他场景下，Cilium 依旧需要 conntrack。

**eBPF 模式（Cilium kube-proxy replacement）**：思路是不再维护"一大片规则表"，而是把转发逻辑编译成小程序，挂到内核的关键挂载点上执行。Cilium 以 CNI 身份部署、开启 kube-proxy replacement 后，节点上可以不装 kube-proxy。回到我们的场景：ingress controller 这个 pod 发起 `connect(10.96.0.20:8080)` 时，挂在该节点 socket 层的 eBPF 程序（connect hook）当场查 BPF map 里的 Service 表、选好 POD，把连接目标直接改写成 `10.244.x.x:8080`（svc.endpoint 里面的真实 Pod IP），SYN 出协议栈时就已经不指向 ClusterIP；没走 socket 层的流量（比如集群外部进入的包），在包进入节点后由网卡 TC 层的 eBPF 程序做同样的改写，全程不经过 iptables 规则链。

它相对前两种模式的优势：

- **查找是哈希表 O(1)**：iptables 模式每个包都要沿规则链逐条匹配，Service 上千后开销线性增长；eBPF 一次 map 查找就定位到后端；
- **更新是原子改 map**：Endpoints 一变，iptables 模式要重写整张表，规模大时会明显卡顿；eBPF 只改对应表项，不影响现有连接；
- 调度算法更多样，比如 `maglev` 一致性哈希：后端扩缩容时受影响的连接最少，比 ipvs 的 `sh` 更平滑。

代价是排障方式全变了：`iptables-save`、`ipvsadm -Ln` 里看不到转发规则，得改用 `cilium service list`（Service 到后端的映射）、`cilium bpf lb list`（LB 表项）、`hubble observe`（逐条流观测）；而且 eBPF 程序跑在内核态，出问题影响面比用户态进程大，升级内核或 Cilium 前要确认兼容性。

不管用哪种方式，最终效果一致：从 `blog-api` 的多个 Endpoint 里挑出一个 POD 的真实 IP:端口（如 `10.244.1.15:8080`），把目标地址改写掉——iptables/ipvs 是在内核网络栈里做 **DNAT（目标地址转换）**，eBPF 的 socket 层则是在连接建立前就把目标定死。DNAT 发生时会顺带写入内核的 **conntrack 连接跟踪表**，同一连接后续的包按记录改写，回包自动反向还原，不必再查一遍规则。

**顺带一个常见疑惑：Pod 之间能 ping 通，ping ClusterIP 却不通**

clusterip并没有绑定veth这么一个虚拟网卡，内核路由表里面并没有这么一个ClusterIP地址。ClusterIP只是记录在iptables规则链里面，`daddr == ClusterIP`，然后跳转到对应的负载均衡链，做 DNAT 到后端 Pod。

所以验证 Service 别用 `ping`，用 `nc -zv 10.96.0.20 8080` 或 `curl`。顺带把两种失败分开看：**connection refused（立刻失败）**说明 Endpoints 是空的，kube-proxy 写了 REJECT 规则，属于"没有后端"；**timeout（一直等）**才是规则、路由或安全组没通。

**第 8 步：到达 POD 网络（CNI）**

如果 ingress controller 和后端 Pod 不在同一节点，改写后的包会通过集群网络插件（CNI，如 Calico、Flannel、Cilium）跨节点路由到目标 POD 所在节点，再送进具体的容器。`blog-api` 容器里监听 8080 的进程收到请求。

**第 9 步：应用处理并返回响应**

`blog-api` 处理 `/api/health`，生成响应体（比如 `{"status":"ok"}`）。

**第 10 步：响应原路返回**

响应沿原路径回去：容器 →（CNI 网络）→ 节点 → conntrack 连接跟踪按记录做反向 NAT 还原地址 → ingress controller →（经 TLS 加密）→ 浏览器。浏览器收到 `{"status":"ok"}`，渲染或处理。

### externalTrafficPolicy
`externalTrafficPolicy` 控制外部流量进入节点后的转发策略，只有`Nodeport`和`LoadBalancer`才生效。  
- `cluster`(默认)：CLB可以将数据包转发到任一节点，不用担心丢包，因为即便该节点没有网关pod，kube-proxy或者eBPF也会将数据包转发到有该网关pod的节点，但是源ip将不再是原先客户端的ip，而是该节点的ip。CNI eBPF 保源（Cilium 等）可以解决源ip变化，属于L4方法。
- `local`：CLB负载均衡，如果请求到没有网关pod的节点，直接丢包，可以保证源ip不变。常见做法是采用daemonset部署网关，让每个节点都有网关pod。

### 保源ip策略

#### X-Forwarded-For（XFF）

- **是什么**：HTTP/HTTPS 的请求头，每经过一层七层代理就追加一个 IP，格式 `X-Forwarded-For: 客户端IP, 代理1IP, 代理2IP`，**最左边是原始客户端**。
- **谁来加**：不是四层 CLB，而是七层代理——ingress-nginx或者IEnvoy。它们解析 HTTP 时把上一跳地址追加进 XFF，后端应用读这个头就拿到真实 IP。
- **必须限定信任链**：XFF 客户端可以随意伪造，无条件相信它等于把 IP 白名单、限流交给攻击者。要把"只信任最后几跳"显式配出来：ingress-nginx 开 `use-forwarded-headers: true`；Envovy网关需要配 `numTrustedProxies`值为N，Envoy 从右往左取第 N 个 IP 当真实客户端。
- **局限**：只有 HTTP/HTTPS 能用；纯 TCP连接没有 header，用不上。

#### CLB Proxy Protocol

- **是什么**：CLB 开启后，解析网络层的IP头后，得到客户端ip和端口，然后把它写到TCP头里面。
- **谁来解析**：后端必须同时开启——ingress-nginx或者Evovy也需要开启 `proxy_protocol`
- **优势**：不依赖 HTTP，任意 TCP 协议都能保源；能同时拿到源 IP 和源端口。
- **局限**：链路上每一跳都要支持，同一后端组要么全支持要么全不支持；只携带最近一跳的信息。

#### 不同保源方式解决的问题
**Proxy Protocol / XFF 分别在传输层和应用层携带真实 IP，Local 则是在网络层就保住 IP 头的源地址**。一句话概括：前两者是"把客户端 IP 当数据带过去"，Local 是"不让源 IP 被改写"。

| 方式 | 解决的问题 |
| --- | --- |
| **XFF / Proxy Protocol** | 应用层要知道真实客户端 IP：日志、按 IP 限流防刷、地理路由。它不改变 IP 头，四层转发可以继续用均衡的 `Cluster`；两者只是实现不同——XFF 把 IP 写进 HTTP 头，Proxy Protocol 写进 TCP 载荷 |
| **Local** | 只能解析网络层ip头的信息：NetworkPolicy、安全组、conntrack这些读 IP 头的机制才能生效。代价是流量必须落在有 Pod 的节点，分布不均、滚动更新可能丢连接 |

#### 什么时候优先选哪个

| 场景 | 优先选择 | 原因 |
| --- | --- | --- |
| HTTP/HTTPS，链路里有 L7 代理（ingress-nginx / Istio Gateway） | **XFF** | 七层代理本来就在解析 HTTP，读 header 最自然，还能处理 CDN/多级代理链 |
| 纯四层 TCP（MySQL、裸 gRPC、私有协议） | **Proxy Protocol** | 没有 HTTP 头，只能靠四层前置头携带源 IP |
| 需要源端口，而不只是源 IP | **Proxy Protocol** | XFF 里只有 IP、没有端口 |
| CLB → L7 网关 → 业务 Pod 的完整链路 | **两者配合** | CLB 用 Proxy Protocol 把真实 IP 交给网关，网关再转成 XFF 传给业务 |
| CLB 直接四层转发到 Pod（中间无 L7 代理） | **Proxy Protocol**（或 `externalTrafficPolicy: Local`） | XFF 没人生成，用不上 |

## 跨 VPC 与混合云组网

### 术语解释
- **对等连接（Peering）**：把两个 VPC 点对点接起来。两端都要在各自的路由表里加一条"对方网段 → 对等连接"的路由，流量只在这两个 VPC 之间走。
- **路由传递（Transitive Routing）**：A 连 B、B 连 C，A 能不能自动到 C？Peering 不支持，必须 A-C 再建一条；CEN / Transit Gateway 支持，因为它是一个中心网关，路由会向所有接入者传播。
- **CEN（Cloud Enterprise Network）/ Transit Gateway**：企业级中心网关。所有 VPC、IDC（自建机房）都接到这个中心，由它统一转发和传播路由，适合多 VPC、混合云
- **VPN 网关**：在公网上建一条 IPsec（一种标准的加密隧道协议）加密隧道，把 VPC 和 IDC / 另一个云连起来。开通快、成本低，但走公网，延迟和抖动不可控。
- **专线**：从机房拉一条物理线路接到云上，不走公网。带宽大、延迟低、稳定，但价格高、开通周期长。
- **网段重叠**：两个 VPC 用了相同 CIDR（比如都用了 `10.0.0.0/16`）。Peering 会直接拒绝；即使 CEN 打通，相同地址也无法判断该往哪边送。

### 三条打通路径怎么选

| 方式                  | 本质                                     | 适用                   | 代价                                                            |
| --------------------- | ---------------------------------------- | ---------------------- | --------------------------------------------------------------- |
| 对等连接 Peering      | 两个 VPC 点对点互联，各自加路由          | 少量 VPC 两两互联      | 不支持路由传递；网段不能重叠；VPC 多了连接数按平方增长（O(n²)） |
| CEN / Transit Gateway | 所有 VPC、IDC 接到中心网关，路由自动传播 | 多 VPC、多地域、混合云 | 按流量计费；要规划路由策略，避免环路                            |
| VPN / 专线            | 加密隧道或物理专线连 IDC / 另一个云      | 混合云、跨云           | VPN 受公网质量影响；专线贵、开通慢                              |

### 对 k8s 的三个关键点

1. **网段不能重叠是硬约束**：两个集群的 Pod CIDR、Service CIDR、节点网段都要全局唯一。Peering 会直接拒绝重叠网段；即使 CEN 打通，重叠地址也没法路由。这是多集群组网规划的第一件事；
2. **overlay 模式：跨 VPC 通的是节点 IP**：Pod 包封在"节点 IP → 节点 IP"的隧道里，外层是节点的 VPC 地址。只要节点 IP 跨 VPC 可达（Peering / CEN + 两端路由表 + 安全组放行 VXLAN UDP 端口，flannel Linux 默认 8472、RFC 分配 4789），Pod 就能通；对端 VPC 不需要认识 Pod 网段；

多集群规划建议：每个集群分配独立的 Pod / Service 段（例如按环境、地域、集群编号切分），统一登记；不要把 CNI 默认网段直接用于生产；CEN 打通前先做一次全局网段冲突扫描。

## 出网与 DNS：最容易被忽略的治理面

### Pod 怎么访问公网

节点默认没有公网 IP，Pod 出公网的标准路径是 **Pod → 节点 → NAT 网关 → EIP**。

**NAT 网关也是分布式转发平面上的逻辑对象**：你在控制台"创建"它，实际是在云厂商的转发集群里划出一份带状态表的服务，再在 VPC 路由表里加一条"默认路由指向它"——从此所有出 VPC 的流量都被引到这组设备上处理。

**NAT 网关自己没有公网地址，必须绑定 EIP 才有公网身份**：绑定这个动作，就是给这组转发服务指定"对外用哪个公网 IP"，之后 SNAT 转换出来的源地址永远是这个绑定的 EIP。EIP 可以换绑到另一个 NAT 网关，但换绑瞬间出口 IP 就变，对端白名单立刻失效——生产上把"NAT ↔ EIP 绑定关系"当对外承诺管理，变更走流程。SNAT 条目按"源网段 → EIP"配置：默认整个 VPC 网段共享这一个 EIP，也可以按 vSwitch、按 ECS 拆条目、绑多个 EIP 分流，例如镜像仓库节点段绑 EIP-1、业务段绑 EIP-2，出口互不干扰，白名单和限速各配各的。

它做的事情是 **SNAT**，把"内网 IP:端口"转换成"绑定的 EIP:端口"：

- 出方向：源地址从 `10.1.1.5:54321` 改成 `EIP:随机端口`，记录在状态表里；
- 回方向：云端对端只认 EIP，回包到 `EIP:该端口`，NAT 查状态表改回 `10.1.1.5:54321` 送进 VPC——**整个 VPC 里的 Pod / 节点可以共用一个 EIP**，对端看到的始终是同一个出口 IP；
- 端口无法复用情况：一个 EIP的可用端口大概6万多，如果多个pod访问的时同一个ip:端口，那么为了为了让五元组不一样，区分不同的连接，每个pod转换后的端口都需要不一定样。由于收到FIN/RST后，NAT并不会立刻删除状态表，而是要等待一段时间确认此次连接已经不会再有数据包发过来了，再删除状态表，将此次端口投入新连接。由于这个延时，当大量短连接并发时，可能会出现EIP端口耗尽，后续连接建立失败的情况

**拉镜像**是最典型的出网场景：优先用云厂商的容器镜像服务 VPC 端点（PrivateLink / endpoint），流量不出 VPC、不走 NAT、不花公网流量费；跨境拉镜像再考虑加速器。

### DNS 治理

DNS 治理的核心就三件事：**减少无效查询、把查询拦近、别把地址写死**；

#### ndots:5：一个短域名要查好几次

Pod 的 `/etc/resolv.conf` 默认长这样（以 `default` 命名空间为例）：

```text
search default.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

`ndots:5` 的规则是：**域名里的点少于 5 个，就先当成相对域名，依次拼上 search 域去查**；全部失败后，才按原名查一次,这样做可以方便我们在集群内通信时，用短域名就行了。

- 查集群内的 `api`（0 个点）：依次尝试 `api.default.svc.cluster.local` → `api.svc.cluster.local` → `api.cluster.local` → `api.`，命中就停；同 namespace 的短域名通常第一次就中，跨 namespace 才多查几次；
- 查外部域名 `api.example.com`（2 个点）：`api.example.com.default.svc.cluster.local` → `api.example.com.svc.cluster.local` → `api.example.com.cluster.local` → `api.example.com`，前三次都是无效查询。

单次调用看不出问题，但外部域名多的集群，CoreDNS 的 QPS 会被放大几倍；外部域名越多，无效查询越多，解析延迟也跟着涨。

**怎么处理**：

- 外部域名写 FQDN，末尾带点：`api.example.com.`，resolver 不再拼 search 域；
- 集群内短域名为主的服务保持默认 5，不要一刀切调小。

#### NodeLocal DNSCache：先在本机命中

CoreDNS 是集群级 Deployment，所有 Pod 的 DNS 都打到它；集群一大，QPS 和网络往返都压在它身上。NodeLocal DNSCache 的做法是**在每个节点跑一个 DNS 缓存**（DaemonSet），监听链路本地地址 `169.254.20.10:53`，kubelet 把 Pod 的 cluster DNS 指向它：

```text
Pod → 169.254.20.10（本机缓存）
        命中 → 直接返回
        未命中 → 转发给 CoreDNS（kube-dns Service）→ 回填缓存
```

代价是多一个 DaemonSet（资源很小）、缓存有 TTL（TTL 内可能拿到旧记录）、`169.254.20.10` 这个链路本地地址要在 CNI / 网络策略里放行。

#### PrivateZone：内部域名不要写死 IP
`PrivateZone`是阿里云这类公有云提供的**私有域名解析服务**：域名只在你关联的 VPC 里面生效，你可以在里面录入 A 记录：RDS、Redis、中间件等内网域名 → 内网私网 IP。VPC 里的 ECS、Pod 查询这个域名.像 RDS 主备切换、实例迁移、底层运维迁移实例，**内网私网 IP 有可能变，但域名不变**。多VPC也可以共享一个`PrivateZone`

## 网络治理：四层模型

### 安全组与 NetworkPolicy 的分工

这是云上最容易混淆的一对概念：

|              | 安全组                            | NetworkPolicy            |
| ------------ | --------------------------------- | ------------------------ |
| 绑在哪       | ENI / 节点网卡                    | Pod                      |
| 谁能管       | 云平台控制台 / IaC                | k8s API                  |
| 能力         | L3/L4，有状态，可引用其他安全组   | L3/L4 白名单，只有 allow |

一个包要**同时**通过安全组和 NetworkPolicy 才能到达 Pod：安全组管"谁能进这张网卡"，NetworkPolicy 管"哪个 Pod 能访问哪个 Pod"。排障时先看安全组（连接超时、ICMP 通但 TCP 不通，优先怀疑安全组），再看策略。

### NetworkPolicy 的四条关键语义

NetworkPolicy 只是一个 API 对象，描述"谁可以访问谁"的期望状态，自己不执行任何东西；真正把规则落进内核的是 CNI——calico 的 Felix 翻译成 iptables + ipset，Cilium 翻译成 BPF Map。

| 语义                                 | 说明                                                                                                                                             |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| 没有策略 = 全通                      | 只有被策略 `podSelector` 选中的 Pod 才受限；一旦被某条 Ingress 策略选中，入站就变成"默认拒绝，只放开规则里写的"                                  |
| 只能 allow，没有 deny                | 多条策略选中同一 Pod 时取并集。"拒绝"只能靠不写 allow 实现                               |
| namespaceSelector 匹配标签，不是名字 | 每个 namespace 带 `kubernetes.io/metadata.name=<名字>`；`namespaceSelector: {}` 匹配所有 namespace（含 kube-system）                             |
| 同一 from 元素内 AND，多个元素 OR    | `namespaceSelector` + `podSelector` 写在同一个 `from` 元素里 = "那个 ns 里带这个标签的 Pod"；拆成两个元素 = 两种来源都放行。这是最高频的配置事故 |

### 落地顺序：先关门，再开窗

1. **划分 namespace + 定标签规范**：
2. **每个 namespace 先上默认拒绝入站**（生产环境建议连出站一起拒绝）；
3. **放行 DNS**：出站一收紧，第一个挂的就是域名解析；
4. **按业务逐条放行**：数据库只允许 API 访问、监控只允许 Prometheus 抓取；

```yaml
# ① 基座：namespace 默认拒绝入站
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: prod
spec:
  podSelector: {}    #选中pro命名空间所有pod
  policyTypes: [Ingress] #定义入站策略，由于没有定义出站规则，默认所有请求全部拒绝
---
# ② 跨 namespace：只放行 frontend命名空间里带 app=web 的 Pod 访问 api:8080
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-allow-frontend
  namespace: prod
spec:
  podSelector:
    matchLabels: {app: api}
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: frontend   # 同一元素 = AND
          podSelector:
            matchLabels: {app: web}
      ports:
        - protocol: TCP
          port: 8080
---
# ③ 出站白名单：DNS 必须第一个放行，如果由本地DNS缓存，这里也要放行
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-egress
  namespace: prod
spec:
  podSelector:
    matchLabels: {app: api}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels: {k8s-app: kube-dns}
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
    - to:
        - podSelector:
            matchLabels: {app: postgres}             #没有写 `namespaceSelector`，默认就是策略所在命名空间；没有限制端口 → 端口不限
    - to:
        - ipBlock:
            cidr: 10.20.0.0/16           #放行10.20.0.0/16网段，除了10.20.5.0/24
            except: [10.20.5.0/24]          
```

还有三类高频策略，套路相同，直接看 YAML：

```yaml
# ④ 同 namespace 互访：只允许本 ns 内任意 Pod
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-same-namespace    
  namespace: prod
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: {}
---
# ⑤ 数据库：只允许 app=api 访问 5432
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-allow-api
  namespace: prod
spec:
  podSelector:
    matchLabels: {app: postgres}
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: {app: api}
      ports:
        - protocol: TCP
          port: 5432
---
# ⑥ 监控抓取：只允许 monitoring 里的 Prometheus
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-prometheus
  namespace: prod
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
          podSelector:
            matchLabels: {app: prometheus}
      ports:
        - protocol: TCP
          port: 8080
```

### ipBlock和toFQDNs
**ipBlock的局限**：
- **IP 必须稳定**：写死一个 /24，外部云服务、CDN、第三方 API 的 IP 经常变，不适合用 ipBlock；
- **什么时候够用**：目标 IP 固定——自建机房的固定网段、固定的第三方 IP、内网数据库地址。例如只放行到 `10.20.0.0/16`、排除 `10.20.5.0/24`：

入站规则和出站规则都能写**ipBlock**,下面Egress 代理种策略一般只出现于出站规则：

**Egress 代理**：应用流量走Envoy之类的代理，NetworkPolicy 只放行代理，代理做域名 / SNI 白名单。跨 CNI、跨云都能用，粒度也更细（能看 SNI、HTTP Host），代价是多一跳、代理要做 HA 和容量规划。

举个例子：业务要调 `api.stripe.com` 和 `oss-cn-hangzhou.aliyuncs.com`，这两个域名的 IP 会变，标准 NetworkPolicy 没法按域名写。做法是：集群里放一个 egress 代理（Envoy），业务把 `HTTPS_PROXY` 指向它；NetworkPolicy 只放行 `app=api` 到代理的 3128 端口，其他出站全拒；代理按域名 / SNI 白名单放行，名单外直接拒绝；代理自己的出站再走 NAT 网关的固定 EIP 出去。这样策略里只出现一个代理地址，域名名单在代理里维护，换域名只改代理配置，不用动 NetworkPolicy。

**生产实践**：入站以标签为主，外部入口交给安全组。出站以默认拒绝 + DNS 先行 + 代理 / 网关收口为主，`ipBlock` 只做固定 IP 的例外。
### 按identity匹配

**Cilium 的底层做法：先把标签归一成 identity，再按 identity 查策略。**

- **标签 → identity**：agent 把 Pod 的安全相关标签（namespace、app、version...）算成一个数值 ID，标签集合相同的 Pod 共享同一个 identity；
- **identity → 策略**：NetworkPolicy 的 selector 被翻译成"源 identity → 目的 identity + 端口"的允许关系，存进 BPF Map；
- **包 → identity**：包进内核后先查 ipcache（IP → identity），再查 policy map（identity 对 → 放行 / 拒绝），全程哈希查找，规则里不出现具体 IP。

举个具体例子：`app=api` 有三个副本，它们共享同一个 identity；某个 Pod 重建、IP 从 `10.244.1.5` 变成 `10.244.1.9`，identity 不变，策略不用改一行，新 Pod 自动继承。这就是"以身份为中心"的实际含义——**策略绑定的是标签组合，不是 IP**。

**同样写 selector，Calico 走的是另一条路：标签最终被翻译成 IP 集合。**

- Felix 监听 Pod / Endpoint / 策略变化，把每个 selector 展开成一组匹配的 Pod IP，写进 ipset；
- iptables 规则只引用 ipset 名字，不逐个写 IP；
- Pod 增删、标签变化、IP 漂移时，Felix 更新 ipset 成员；包路径还是 iptables / netfilter，按 IP 匹配。

**cilium优势**
- IP 漂移不用改策略 ：策略绑定 identity，Pod 重建、扩缩容、换节点，只要标签不变 identity 就不变；Calico 要更新每个节点上的 ipset 成员，Pod 高频变更时差距明显。
- 规模随 identity 数增长，不随 Pod 数增长 ：1000 个同标签 Pod 共享一个 identity；Calico 的 ipset 里要装这 1000 个 IP，且每个节点各存一份，Pod 越多集合越大、更新越频繁。

### 验证：别只看 "apply 成功"

`kubectl apply` 成功只代表对象存进了 etcd，不代表生效。三层验证：先用策略里的 selector 反查，确认选中了预期的 Pod（选不中 = 策略悄悄失效）；再从另一个 Pod 实测连通性；Cilium 环境直接看 Hubble 的 DROPPED 事件，能告诉你哪条策略、什么原因。

### 常见坑

| 坑                      | 现象                                 | 原因                                                                                                                      |
| ----------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| CNI 不支持策略          | apply 成功，一切照旧全通             | flannel 只做转发不做策略，要有 calico / cilium 这类策略引擎                                                               |
| selector 选不中         | 策略"看起来"没生效                   | 标签写错 → 选中 0 个 Pod → 策略等于不存在，而且不会报错                                                                   |
| 限制 Egress 后 DNS 全挂 | 域名访问超时，IP 直连正常            | 忘了放行 kube-dns 的 UDP / TCP 53                                                                                         |
| 跨 ns 的 AND 写成 OR    | 放行了整个 namespace，比预期宽       | `namespaceSelector` 和 `podSelector` 拆成了两个 `from` 元素                                                               |
| `policyTypes` 省略      | Egress 没被限制住                    | 不写 `policyTypes` 时，只有出现 `egress` 规则才启用 Egress；要"默认拒绝出站"必须显式写 `policyTypes: [Egress]` 且不给规则 |
| 来源 IP 对不上          | `ipBlock` 规则匹配不到               | NodePort / LB 默认 `externalTrafficPolicy: Cluster`，源地址被 SNAT 成节点 IP；改 `Local` 才保留真实源 IP                  |
| kubelet 探针被误杀      | Pod 一直 NotReady，事件里 probe 超时 | 探针从节点 IP 发起，部分 CNI 的 default-deny 会挡住；视实现决定是否放行节点 CIDR                                          |

### 多租户：软隔离与硬隔离

| 模型                  | 隔离手段                             | 强度 | 成本 | 适用               |
| --------------------- | ------------------------------------ | ---- | ---- | ------------------ |
| 共享集群 + namespace  | RBAC + ResourceQuota + NetworkPolicy | 软   | 低   | 内部团队、互信业务 |
| 共享集群 + 独立节点池 | 污点 / 亲和 + 节点安全组 + NP        | 中   | 中   | 业务线之间         |
| 独立集群              | 独立控制面、独立 CNI、独立网段       | 强   | 高   | 合规、高风险业务   |
| 独立 VPC              | VPC 级网络隔离                       | 最强 | 最高 | 对外 SaaS、强监管  |

共享集群的软隔离有几个天然缺口：hostNetwork / privileged Pod 可以绕过 NetworkPolicy；CNI、kubelet、容器运行时是共享攻击面；节点故障会影响所有租户。**能接受这些缺口就用 namespace + NP，接受不了就上独立集群或独立 VPC，不要指望策略能补上架构级的隔离。**

### 容量与配额治理

云上网络故障很大一部分不是"配错了"，而是"配额到了"：

- **ENI / IP 配额**：单节点 ENI 数、每 ENI 辅助 IP 数、vSwitch 剩余地址，任意一个到顶都会导致 Pod Pending；
- **LB / EIP / NAT 配额**：Service 类型 LoadBalancer 每个占一个实例，数量要提前申请；
- **conntrack 容量**：`nf_conntrack_count / nf_conntrack_max` 到 80% 要告警，满了表现为"新建连接随机失败"；
- **策略规模**：calico 的 ipset、cilium 的 BPF Map 都有内存上限，几千条策略要评估节点内存。

监控四件事：vSwitch IP 使用率、ENI 分配失败次数、conntrack 使用率、NAT 连接数与带宽。

## 公有云集群通信策略总结

以 VPC 原生 CNI（ENI 直通，Pod IP 就是 VPC 地址）为例：

| 场景           | 路径与策略                                                                                                                                                                       |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 外部到集群     | 客户端 → EIP / 公网 CLB → Ingress / NodePort → Pod。只暴露 CLB / Ingress 一个入口；安全组两级放行——CLB 只开放 443，节点 ENI 放行 CLB 网段到 NodePort；Pod IP 在 VPC 内可直达，CLB 后端可直接挂 Pod IP |
| 集群内到外部   | Pod → 节点主 ENI → VPC 默认路由 → NAT 网关 → EIP → 公网。节点不配公网 IP，出口统一收口到 NAT；安全组只在 ENI 上有意义（出方向默认放行）；访问 RDS 这类内网服务由 VPC 路由直接送达，不出 NAT |
| 跨 VPC         | 集群 A Pod → 节点 ENI → 路由表（对方网段 → 对等连接 / CEN）→ 集群 B 节点 ENI → Pod。两端路由表都要加对方网段，安全组互放对方 Pod 网段；网段重叠直接判死，CEN 打通前先扫冲突 |
| 同节点 Pod     | Pod A veth → 节点内核路由（链路本地网关 169.254.1.1）→ 对端 veth → Pod B。不出 ENI、不进 VPC，安全组管不到，Pod 间隔离只能靠 NetworkPolicy |
| 不同节点 Pod   | Pod A → 节点主 ENI → VPC 按"IP → ENI"绑定直达 → 对端节点 ENI → Pod B。零封装、无 Pod 明细路由；共享节点 ENI 时 Pod 共用节点安全组，要 Pod 级安全组就上 trunk ENI |
| 跨 AZ Pod 通信 | 同上，只是中间多一跳 VPC 骨干。转发方式不变，多的是延迟和跨 AZ 流量费；出公网仍走本 AZ 的 NAT，别跨 AZ 绕 |

三句话记住这张表：**Pod IP 是 VPC 地址时，跨节点零封装，全靠 VPC 的"IP → ENI"绑定；安全组只管 ENI 进出口，同节点 Pod 互访它管不到；入口必须过 LB，出口必须过 NAT。**