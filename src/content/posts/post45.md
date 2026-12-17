---
title: Istio
published: 2026-10-25T20:11:23+08:00
description: 理解 Istio 服务网格的架构与核心资源，掌握流量治理的常见应用场景
image: './images/a45.avif'
tags: [k8s]
category: '计算机技术'
draft: false
lang: '中文'
---



## 服务网格简介

### 服务网格是什么

**服务网格（Service Mesh）是把"服务间网络通信"这件事从业务代码里抽出来，下沉到一个独立的基础设施层**。Istio 是这个领域的事实标准实现。

先解释一个文中反复出现的词——**Sidecar（边车）**，一句话：就是"**同一个 Pod 里的第二个容器**"。Pod 是 K8s 的最小调度单位，一个 Pod 里可以放多个容器，它们：

- **共享网络命名空间**：同一个 IP、同一个 localhost，容器之间用 `127.0.0.1:端口` 直接互访；
- **共享存储卷**：可以挂同一个 emptyDir、ConfigMap；
- **同生共死**：一起调度到同一节点，一起创建、一起销毁。

"边车"是这种用法的俗名：**主容器干活，副容器在旁边辅助**。它的价值是把通用能力从业务代码里剥离——业务镜像只专注自己的事，辅助能力塞进旁边的容器，业务代码一行不用改。

拿 Kafka 的 JMX 举个真实例子，开了 `metrics.jmx.enabled` 之后，Pod 里就是两个容器：

```text
Pod: kafka-0
├── kafka           主容器：9092 业务端口、9093 controller 端口
└── jmx-exporter    边车  ：9404 指标端口
        └─ 用 localhost 读同 Pod 内 kafka JVM 的 JMX MBean
            翻译成 Prometheus 文本，暴露在 :9404/metrics
```

Service 的 selector 选中这个 Pod、`targetPort: metrics` 指向边车的端口——Prometheus 抓的是 Pod 里的边车，不是单独的工作负载；exporter 不需要独立部署，它"寄生"在 kafka Pod 里。

**为什么 JMX 用 sidecar、lag exporter 却是独立 Deployment？** JMX 的 MBean 是 JVM 本地管理接口，提供broker的一些重要指标，JMX 默认监听 `127.0.0.1:9999` → 只能本机访问，外部 Pod 连不上，所以做成sidecar。而消费组 lag 走 Kafka 协议、连 9092 跨网络去读 `__consumer_offsets`，数据哪都能拿，做成独立deployment pod可以一个进程监听多个broker，而不是作为sidecar与broker1:1.

生产上最常见的 sidecar 就三类：**指标采集**（上面的 JMX exporter）、**日志采集**（Fluent Bit / Filebeat）、**代理**（Envoy）——共同点都是"必须贴着主容器干活"。Istio 属于第三类，也是这个模式最著名的一个用户。

**两个容易混的点。** 一是"注入"这个词：Kafka 的 jmx-exporter 是**静态声明**——chart 写死在 StatefulSet 模板里，看 manifest 就能看到；而 Istio 的 istio-proxy 是**动态注入**——通过 MutatingWebhook 在 Pod 创建时才塞进去，你写 Deployment 时根本看不到这个容器。两者都叫 sidecar，一静一动，后文讲的都是后者。二是**代价**：边车的资源要算进同一个 Pod 的 requests/limits，生命周期绑定（改边车配置的 ConfigMap 会滚动重启整个 Pod），边车挂了还可能拖垮 Pod 的 readiness——sidecar 用耦合换便利，不是免费的。

Istio 的架构只有两个角色：

- **数据平面（Data Plane）**：每个 Pod 里注入一个 **Sidecar 代理（Envoy）**，应用的所有进出流量都被它劫持转发——所有服务间的连接交织起来，形似一张"网"，这就是"网格"名字的由来。
- **控制平面（Control Plane）**：**istiod**，负责把用户写的流量规则（VirtualService 等 CR）翻译成 Envoy 配置、下发给所有 Sidecar，并维护服务发现、证书签发。

```text
传统模式：app-a 的代码 ──(SDK 处理重试/熔断/TLS)──→ app-b 的代码

网格模式：app-a 的代码 ──→ 本 Pod 的 Envoy Sidecar ──(mTLS)──→ app-b 的 Envoy Sidecar ──→ app-b 的代码
                              ↑                        ↑
                              └──── istiod 统一下发规则 ─┘
```

关键认知：**业务代码感知不到 Sidecar 的存在**——应用以为自己在直连对方，实际上流量被透明劫持。这个"透明"正是服务网格最大的卖点，也解释了它的收益和代价（后文展开）。

### Envoy 与 istio-proxy

前文的"Sidecar 代理"、以及后文所有的网关，跑的都是同一个引擎——**Envoy**：CNCF 毕业的高性能 L7 代理（C++ 编写，HTTP/gRPC/TCP 都能解析），是 Istio 整个数据平面的本体。它自己不做任何业务决策，工作方式只有一条：**接收 xDS 协议下发的配置，照着配置转发流量**——没有配置，它就是个空转发器。

**istio-proxy：Istio 打包定制后的 Envoy**——加上 Istio 配套插件（遥测、安全、策略执行）和与 istiod 对接 xDS 的逻辑，**镜像/容器名就叫 `istio-proxy`**。所以 `kubectl get pod` 看到的 Sidecar 容器不是什么新东西，它就是 Envoy。

全文从此只有两族角色反复出场：**一群 Envoy（执行者）+ 一个 istiod（把规则翻译成 Envoy 配置下发）**——"谁执行、谁描述"的完整关系见后文「CR与Envoy」一节。

### mTLS是什么

mTLS（双向 TLS）是普通 TLS 的加强版，区别只在握手阶段：

| | 普通 TLS（浏览器访问网站） | mTLS（服务网格内） |
| ---- | ---- | ---- |
| 客户端验服务端 | ✅ 服务端出示证书 | ✅ 服务端出示证书 |
| 服务端验客户端 | ❌ 任意客户端都能连 | ✅ **客户端也必须出示证书** |
| 防什么 | 防窃听、防冒充服务端 | 额外防"不明身份的服务混进来" |

**Istio 中如何落地**：Citadel（istiod 内的证书模块，见下文）用根证书的私钥给每个 Pod 签发一张 X.509 证书，证书里绑定的身份是该 Pod 的 serviceaccount。两个 Pod 通信时，双方 Sidecar 各自出示证书验证对方身份——**身份来自 K8s 的 serviceaccount，而不是 IP**，Pod 漂移换 IP 身份不变，这正是零信任网络的基础。

**SPIFFE ID 就是这套身份的格式。** Istio 证书里绑定的身份叫 SPIFFE ID，格式固定：

```text
spiffe://<trust domain>/ns/<namespace>/sa/<serviceaccount>
```

单集群 trust domain 默认 `cluster.local`；比如 `prod` 命名空间里用 `sa/payment` 跑的服务，身份就是 `spiffe://cluster.local/ns/prod/sa/payment`。它绑的是 **serviceaccount**，不是 IP 或 Pod 名——Pod 重建、换节点，IP 变了身份不变，授权规则不用跟着改。Istio 授权规则里习惯省略 `spiffe://` 前缀（下面 `principals` 示例就是省略后的写法）。

**应用场景**：

1. **服务间加密**：内网明文通信的时代结束了——一台 Pod 被入侵后抓包即可看到所有敏感数据，mTLS 让链路上全是密文。
2. **服务身份认证**：连接方必须证明"我是支付服务"，无证书的陌生 Pod 根本握不上手，横向渗透被阻断在握手阶段。
3. **细粒度授权的依据**：支付服务只想让结账服务调它。开了 mTLS 后写一条 AuthorizationPolicy 限定调用方身份为 `sa/checkout`；此时黑客拿下了内网另一台 Pod，它没有（也伪造不了）checkout 的证书。

```yaml
rules:
- from:
  - source:
      principals: ["cluster.local/ns/prod/sa/checkout"]   # 只认 serviceaccount 为 checkout 的调用方
  to:
  - operation:
      paths: ["/api/pay"]                                  # 只许调支付接口
```

### mTLS通信过程

一次服务间调用从"手里有证书"到"建立起加密通道"，分三步：

**① 证书准备：每个工作负载一张 SVID。** 工作负载就是跑起来的应用实例——落到 K8s 里本质是 Pod，由 Deployment/StatefulSet/DaemonSet 这类控制器批量管理。istiod 用根 CA 给每个 Pod 签发证书，有效期默认 24 小时，通过 SDS 直接下发给该 Pod 的 Envoy——业务容器里不落证书文件。证书里的身份（SPIFFE ID）跟着 Pod 使用的 serviceaccount 走：同一 Deployment 的副本身份相同，但各自持有自己的证书。

**② 双向握手：两边都验对方。** 调用方 Envoy 向对端发起 TLS 握手，双方各出示证书，各自验两件事：

- 证书链能不能追到同一套信任根（istiod 的根 CA，trust domain `cluster.local`）——追不到直接握不上手；
- 对端证书里的 SPIFFE 身份是否可信（是否被允许访问）——结合 PeerAuthentication / AuthorizationPolicy 才严格生效。

两边都验证通过才建立加密通道。普通 TLS 只有客户端验服务端，mTLS 是双方互验，所以叫"双向"。

**③ 数据流：加密只发生在两个 Envoy 之间。** 业务发起的连接被出向规则劫持到本 Pod Envoy 的 **15001**，加密后发给对端 Envoy 的 **15006**，对端解密后再交给业务容器：

```text
app(明文) → PodA Envoy :15001 ══mTLS══► PodB Envoy :15006 → app(明文)
              ↑ 出向劫持                        ↑ 入向劫持
```

"劫持"不是 Envoy 干的，而是 Pod 网络命名空间里的 **iptables NAT 规则**：内核把出向连接 REDIRECT 到 `127.0.0.1:15001`、入向连接重定向到 `15006`，Envoy 只是被动接收这些被改写后的流量。规则本身由 **istio-cni**（主流默认，节点上的 DaemonSet 在 Pod 创建时配好）写入，细节见后文「安装与接入」一节。

**加密覆盖的只是中间那一段**：应用 ↔ 本 Pod Envoy 走 loopback，始终是明文。所以 mTLS 的信任边界是主机边界——防的是网络上的窃听和冒充，防不住同主机同内核的窥探。

证书到期前，istiod 通过 SDS 把新证书推给 Envoy，**轮换过程不需要重启业务 Pod**。

### 收紧 mTLS：PeerAuthentication

mTLS 怎么工作、保护到哪讲完了，这里补上"开关在哪"。Istio 装完默认就是 **auto mTLS**：两端都进网格时自动加密，对端没进网格就降级成明文——能通，但不设防。**PeerAuthentication** 就是管这个策略的 CR，按 namespace/Pod 粒度生效：

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: bookinfo
spec:
  mtls:
    mode: STRICT          # 本 namespace 的 Pod 只接受 mTLS 流量
```

| 模式 | 行为 | 用途 |
| ---- | ---- | ---- |
| **UNSET**（缺省） | 继承上级：Pod → namespace → mesh 根策略 | 不表态，跟着全局走 |
| **PERMISSIVE** | 同时接受明文和 mTLS | 迁移过渡期（auto mTLS 的底层默认） |
| **STRICT** | 只接受 mTLS，明文直接拒 | 正式收紧，零信任的落点 |
| **DISABLE** | 强制明文 | 纯排障用，生产禁用 |

**生产收紧路径**（顺序错了会直接把业务打挂）：

1. **先验证 auto mTLS 正常**：`istioctl proxy-config listener <pod> -n <ns>` 确认 inbound/outbound 已带 mTLS 上下文，两端互访确实走了密文；
2. **先接网格、再开 STRICT**：STRICT 生效后，**没注入 Sidecar 的调用方**（裸 Job、未接管的 Pod、集群外组件）会被握手直接拒掉——这些流量源必须先接入网格，或明确接受它们不通；
3. **按 namespace 分批上 STRICT**：先给非核心 namespace 打 STRICT → 重建 Pod → 验证调用正常再推下一个，出问题摘标签回滚（与前文注入标签同一套分批思路）；
4. **策略各管一层**：PeerAuthentication 管"**怎么连**"（必须 mTLS），"**谁可以连**"由 AuthorizationPolicy 管（见前文 `principals` 示例）——两者配合才是完整的服务间零信任。

一句话：**auto mTLS 让"有网格就加密"，STRICT 让"不加密就别进来"**——前者是默认收益，后者才是安全基线。

### 授权：AuthorizationPolicy

PeerAuthentication 只解决"连接必须加密"，加密之后**谁能调谁**由 AuthorizationPolicy（AP）管。前文 mTLS 那节出现的 `principals` 片段就是它的 rules，这里补全整份资源。AP 在 **Envoy 里执行**，身份取自 mTLS 证书里的 SPIFFE ID，所以只对**注入 sidecar 的 Pod** 生效（网关本身就是 Envoy，同样适用）。

骨架就三块：`selector`（对哪些 Pod 生效，不写 = 整个 namespace）、`action`（放行还是拒绝）、`rules`（从哪来、到哪去、什么条件）：

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-checkout
  namespace: prod
spec:
  selector:
    matchLabels: { app: payment }     # 只作用于 payment 的 Pod
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/prod/sa/checkout"]   # 只认 checkout 的 SPIFFE 身份
    to:
    - operation:
        methods: ["POST"]
        paths: ["/api/pay"]
```

| action | 含义 |
| --- | --- |
| `ALLOW` | 白名单，多条规则之间是**并集**（命中任一即放行） |
| `DENY` | 黑名单，**优先级高于 ALLOW**（先判 DENY，命中直接拒） |
| `AUDIT` | 只记录不拦截，适合灰度验证规则 |
| `CUSTOM` | 交给外部授权服务（ext_authz）判断 |

三个容易踩的点：

- **不写 AP = 全部放行**。Istio 默认没有任何授权；要做到"默认拒绝、按需放行"，先写一条 `action: ALLOW` + 空 `rules` 的全拒策略，再加具体放行——默认拒绝和放行都靠 ALLOW 的并集表达，不要用 DENY 去拼。
- **按服务区分调用方，得先拆 serviceaccount**。所有业务 Pod 共用一个 SA 时 principal 全一样，AP 只能做到命名空间/SA 粒度，拆不出 user/video 这种服务级身份。
- **它管不了没有 sidecar 的东西**。留在网格外的中间件（MySQL/Redis），连接它靠 Cilium NetworkPolicy 这类 L3/L4 手段，AP 看不到。

一句话：**PeerAuthentication 规定"不加密别进来"，AuthorizationPolicy 规定"加密了也得看你是谁"**——前者是身份的前提，后者才是真正的授权。

### 服务网格可以解决哪些问题

微服务把一个进程拆成几十个服务后，"调一次接口"从函数调用变成了跨越网络的远程调用，原来根本不存在的问题全冒出来了。逐个看，每个问题对应网格的一个能力：

| 微服务引入的问题 | 没有网格时的解法 | 网格的解法 |
| ---- | ---- | ---- |
| 服务间明文通信，内网被攻破即裸奔 | 业务代码里集成 mTLS SDK，每个服务改一遍 | Sidecar 间自动 mTLS，**业务代码零改动** |
| 重试、超时、熔断、限流每个服务自己写 | 沉淀公共 SDK，但多语言团队版本各自漂移 | istiod 下发策略，Envoy 统一执行 |
| 灰度发布只能靠 K8s 的随机负载均衡 | 入口网关写复杂的权重路由脚本 | VirtualService 按 90/10 权重精确切流 |
| 排障时不知道请求在服务间怎么走的 | 每个服务自己埋 OTel SDK（post30 做过） | Sidecar 转发流量时自动记录每次调用的延迟、状态码、上下游服务名，自动产出指标和调用链 |

一句话总结收益边界：**网格统一收编了"跨横切面的流量治理"（安全/路由/观测），代价是每个 Pod 多一个 Envoy、多一跳代理的资源和延迟**。小规模微服务（几个服务、单一团队）上 SDK + K8s 原生能力就够；服务数量上规模、多语言、多团队共用平台时，网格的边际收益才盖过成本——先想清楚自己的规模再决定是否引入。


## Istio架构

前文从"能解决什么问题"的视角看了服务网格，现在进入 Istio 内部，看它靠什么实现这些能力。

![Istio 架构：左侧控制平面 istiod（Pilot 配置下发、Citadel 证书签发、Galley 配置校验），右侧数据平面由注入 Envoy Sidecar 的业务 Pod 组成，流量在 Sidecar 之间直接传输，控制平面只下发配置不碰流量](./images/Istio-arch.png)

对照上图，两条铁律贯穿 Istio 的所有设计：

- **控制平面（istiod）只下配置、不碰流量**：用户写流量规则 → istiod 翻译 → 下发给所有代理，数据流量永远不经过 istiod。
- **数据平面靠 Envoy 劫持流量做决策**：没有网格时，网络无法理解流量、也无法按流量类型/来源/目的地做决策；Envoy 负责补上这一层。

### 控制平面istiod内部组成

之前，Pilot、Citadel、Galley 是三个独立部署的控制平面组件，后来合并进了一个二进制——**istiod**。所以今天在集群里只有一个 istiod Deployment，但内部仍保留这三个逻辑模块（老架构图仍按它们分开画）：

注意这里的"控制平面"是 Istio 自己的逻辑概念（对应数据平面），与 K8s 的 master 节点无关——istiod 就是 `istio-system` 里一个普通 Deployment，被调度到哪台工作节点都行（一般不建议调度到master节点），会漂移、可多副本。

| 模块 | 职责 | 关键词 |
| ---- | ---- | ---- |
| **Pilot** | Watch 所有流量 CR（VirtualService/DestinationRule/ServiceEntry），翻译成 xDS 配置下发给 Envoy；同时维护服务发现（对接 K8s API Server） | 配置翻译 + 流量下发，istiod 的**大脑** |
| **Citadel** | 签发和管理 SPIFFE 身份证书：给每个 Pod/工作负载发 X.509 证书，支撑自动 mTLS 的双向认证 | 身份与证书，mTLS 的**信任根** |
| **Galley** | 配置校验的逻辑模块：校验用户提交的 CR 合法性（写错字段直接拒绝）。实际由 istiod 暴露的 ValidatingWebhook 承接校验，写错的 CR 在 `kubectl apply` 阶段就被打回 | 配置的**质检员** |

三者各管一段：**Galley 收配置 → Pilot 翻译成 xDS 推给数据面；Citadel 另一条线发证书给数据面**。合并成 istiod 的动机就是简化部署——三个组件拆开时版本对齐、互相调用都是运维负担。

（本文只讲单集群：多集群下 istiod 还会通过 remote secret 读取远端集群的服务发现、共用同一套根证书签发跨集群身份——拓扑另文展开，不是本文重点。）

排查问题时的对应关系：路由不生效查 Pilot 的翻译结果（`istioctl proxy-config`，见下文）；mTLS 握手失败查 Citadel 发的证书（`istioctl proxy-config secret`）；CR 提交被直接拒绝是 ValidatingWebhook 拦下的（`kubectl` 侧就有报错信息），提交成功但没效果再查 istiod 日志与下发结果。

### Sidecar和Ambient模式

**Sidecar 模式**：每个 Pod 注入一个 Envoy，功能全、链路长。**Ambient 模式**：Istio 1.24 起正式 GA 的新架构，把"代理"从 Pod 里搬了出来，分两层：

- **ztunnel（必选，L4）**：每个**节点**一个 Rust 写的代理，DaemonSet 部署。负责 mTLS 加密和 L4 遥测，节点上所有 Pod 的流量都汇聚到它，**Pod 里不再注入任何东西**。
- **waypoint（可选，L7）**：按需部署的 Envoy 代理（通常每个 namespace 或每个 Service 一个）。只有需要 L7 能力（HTTP 路由、金丝雀切流、AuthorizationPolicy 按 header 授权）的流量才显式指向它，不需要的服务就停在 ztunnel 的 L4 层。

| 维度 | Sidecar 模式 | Ambient 模式 |
| ---- | ---- | ---- |
| 代理位置 | 每个 Pod 一个 Envoy | 节点级 ztunnel + 按需 waypoint |
| 资源开销 | 每个 Pod 常驻一份代理（CPU/内存随 Pod 数线性增长） | 大幅降低，ztunnel 全节点共享 |
| 升级/发布 | 代理与应用**耦合**：Envoy 升级要滚动重启全部业务 Pod | **解耦**：ztunnel/waypoint 升级与业务无关 |
| 接入方式 | 注入（namespace 加 label 或手动 inject） | namespace 加 `istio.io/dataplane-mode=ambient` label |
| L7 功能 | 全量，开箱即得 | 默认只有 L4，L7 需显式加 waypoint |
| 成熟度 | 多年生产验证，生态/排障资料最全 | GA 时间不长，生产案例仍在积累 |

### 实际选型：Sidecar还是Ambient

选型回答三个问题即可：

1. **L7 需求占多少？** Ambient 省钱的前提是流量停在 L4。如果几乎每个服务都要 HTTP 路由、header 授权，那就全得再挂 waypoint——代理没省下来还多一跳，不如直接用 Sidecar。
2. **规模有多大？** 3000 Pod 的集群（约百节点），Sidecar 约 **600 核**纯代理开销（0.2C/Pod 线性增长），Ambient 每节点一个 ztunnel 合计只要约 **6 核**——规模越大 Ambient 收益越明显，几十个 Pod 的小集群差距不大。
3. **能否接受新技术风险？** Sidecar 的坑社区踩了七八年，排障资料全；Ambient 出问题要分层查 ztunnel/waypoint，团队没积累时排障明显变慢。

| 你的情况 | 建议 |
| ---- | ---- |
| 首次上网格 / 几百 Pod 以内 | **Sidecar**（资料全、有人陪踩坑） |
| 大规模、多数服务只需 mTLS + 遥测 | **Ambient**（资源省一个数量级） |
| L7 治理需求遍布全网格 | **Sidecar** |
| 业务不能随代理升级滚动重启 | **Ambient**（数据面与业务解耦） |

关键认知：**不必一刀切**——两种模式可按 namespace 共存于同一网格（mTLS 自动协商互通）。生产常见路径是渐进式迁移：非核心业务先上 Ambient 试点，L7 重度链路（网关、交易核心）留在 Sidecar。

## 安装与接入

在写任何流量规则之前，先解决两个前置问题：控制平面怎么装、业务 Pod 怎么接入网格。

**安装**：一条命令装好控制平面和数据面网关：

```bash
istioctl install --set profile=demo -y   # demo 配置：含 istiod + ingress/egressgateway（default 配置不含 egressgateway）
kubectl get pod -n istio-system          # istiod + ingress/egressgateway 就位
```
**网关的层级**：
```text
istio-system namespace（Istio 自己的组件住这）
├── Deployment: istiod                    ← 控制平面
├── Deployment: istio-ingressgateway      ← 普通 Pod，容器里跑 Envoy，无业务容器
└── Deployment: istio-egressgateway       ← 同上

业务 namespace（bookinfo 等）
└── 业务 Pod：[业务容器 + istio-proxy 容器]  ← Sidecar 住这里，跟业务 Pod 同生共死
```

这两个网关 Deployment 是**全集群共享**的：全集群的南北向流量都汇聚到这一两个 Pod，业务 Pod 有几千个、网关副本通常只有 1~2 个——是共享的进出口关卡，不是每 Pod 一份的东西。

**接入业务 Pod**：Sidecar 注入靠 namespace 标签触发——istiod 里的 sidecar injector webhook 监听所有 Pod 创建请求，发现 Pod 所在 namespace 带了这个标签，就自动把 **istio-proxy**（常驻容器，Envoy 进程住在这里）塞进 Pod，并让所有进出业务容器的流量先经过 Envoy。

**iptables 规则谁来配**：主流版本默认启用 **istio-cni**——由节点上的 CNI 插件在 Pod 创建时配好重定向规则，所以注入完成的 Pod 里**没有 istio-init 容器**，只有"业务容器 + istio-proxy"；老版本才是注入 istio-init（init 容器，业务容器启动前跑一次 iptables 后即退出）。对应命令：

```bash
# Sidecar 模式：namespace 打标签，之后新建的 Pod 自动注入
kubectl label namespace bookinfo istio-injection=enabled

# Ambient 模式：换一个标签（原理完全不同：Pod 不注入，流量由节点级 ztunnel 接管）
kubectl label namespace bookinfo istio.io/dataplane-mode=ambient
```

1. 两种注入标签：
   - `istio-injection=enabled`：交给**无 revision（默认版）istiod**注入
   - `istio.io/rev=canary`：交给**revision=canary 命名版 istiod**注入
2. 用途：istiod 自身灰度升级，多版本 istiod 并存
3. 切换方式：改 namespace 标签，Pod 重建后由对应版本 istiod 注入 sidecar；改标签即可快速回滚
4. 要点：标签需要手动打，安装 istiod 不会自动打；注入完成的 Pod 会带上对应的`istio.io/rev`标签，标识归属哪个 istiod。

两个必须知道的细节：

- **标签只对打标签之后新建的 Pod 生效**。已运行的 Pod 要重启才会被注入：`kubectl rollout restart deployment -n bookinfo`；
- **验证注入成功**：Pod 容器数从 1/1 变成 2/2（业务容器 + istio-proxy）。`kubectl get pod -n bookinfo` 一眼可辨。

一句话总结接入模型：**网关天生有 Envoy（安装即带），业务 Pod 靠标签注入（webhook 自动塞）**——两批 Pod 的 Envoy 到位后，istiod 才有"工人"可下发配置，后面的流量治理资源才有执行者。

## 网格边界：哪些服务该进，哪些不该

网格不是"集群里所有 Pod 的网络基础设施"。它治理的是**东西向、协议可解析、无状态的服务间调用**——按这个画像套，该不该进一眼可辨；真正需要展开的，是数据库、消息队列这类"看起来也是服务"的中间件。

### 先过三个问题

三个问题全"是"，才值得注入：

1. **流量是 HTTP/1.1、HTTP/2 或 gRPC 吗？** Istio 的 L7 能力（路由、重试、熔断、按 header 授权）只对它能解析的协议生效；
2. **服务无状态、可随时重建吗？** Sidecar 与 Pod 同生共死，升级代理、改注入参数都要滚动重启——有状态服务扛不住这个耦合；
3. **真的用得上网格能力吗？** 灰度、mTLS、统一遥测、跨语言治理——用不上，注入就只剩成本。

### 该进的：业务侧无状态服务

| 类型 | 为什么进 |
| ---- | ---- |
| 自研微服务（HTTP/gRPC） | 网格的 L7 能力就是为它设计的：灰度、重试超时、熔断、mTLS、自动遥测 |
| BFF / 聚合层 / 内部 API | 调用方多、下游多，路由与熔断收益最大 |
| 多语言、跨团队共享的服务 | 各语言 SDK 版本漂移，治理下沉到 Sidecar 才统一 |
| 需要 A/B、金丝雀、按身份授权的服务 | `VirtualService` / `AuthorizationPolicy` 的原生场景 |
| 新服务 / 非核心业务 | 影响面小，适合先跑通 2/2 注入与回滚流程 |

### 不该进的：五类典型

1. **有状态中间件**：MySQL、Redis、Kafka、Elasticsearch、MongoDB、etcd、ZooKeeper、ClickHouse……理由下一节单独展开。
2. **批处理 / Job / CronJob**：跑完就该退出，注入后 Envoy 进程不结束，Job 会卡在 Running（要靠 native sidecar 或额外的退出策略收拾）；这类任务通常只调几个服务，治理需求很低。
3. **系统与基础设施组件**：kube-system 组件、CNI、日志/监控 agent、CSI、istiod 自身——要么需要直连全集群（注入挡路），要么形成循环依赖；
4. **网关自己**：ingress/egressgateway 本来就是 Envoy Deployment，不需要再叠一层 Sidecar。
5. **极小规模或极端性能敏感的服务**：几个服务的小系统，SDK + K8s 原生能力更划算；高频交易、大数据组件间通信，两跳代理的延迟不可接受。

### 举例：交易链路上的服务为什么该进

以电商下单链路为例：`order`（订单，Java）调用 `inventory`（库存，Go）、`payment`（支付，Java）、`risk`（风控，Python）——全部无状态、HTTP/gRPC：

```text
用户 → ingressgateway → order ──→ inventory
                          ├──→ payment
                          └──→ risk
```

注入 Sidecar 后，这条链路上的每一项能力都对应一个真实诉求：

| 能力 | 在这条链路上的落点 | 不进网格得自己做什么 |
| ---- | ---- | ---- |
| mTLS + 身份授权 | payment 只认 `sa/order`：网格外握手被拒，网格内其他身份被 AuthorizationPolicy 拦成 403 | 每个语言集成证书 SDK，证书轮换自己管 |
| 超时 + 重试 | order→inventory 设 2s 总超时、500ms 单次超时，只重试连接失败 | 客户端库各写一套，参数和行为随语言漂移 |
| 灰度 / A-B | risk v2 按 5% 权重切流，出错改权重即回滚 | 代码里写权重路由或改 Nginx，回滚要发版 |
| 自动遥测 | 每次调用自动产出指标与调用链，慢在 inventory 还是 payment 一眼定位 | 每个服务埋 OTel SDK，还得统一采样与标签 |
| 多语言一致 | Java / Go / Python 共用同一套 Sidecar 行为 | 三种语言各维护一份治理 SDK，版本对齐成本高 |

一句话：**这条链路上的服务是"无状态 + HTTP/gRPC + 需要统一治理"的典型画像**——灰度、安全、观测的诉求真实存在，两跳代理的成本相对收益可以接受，所以该进。反过来，如果只是两个内部小工具互调、没有灰度/安全/多团队诉求，注入就只剩成本；

### 举例：MySQL / Redis 为什么停在网格外

"都是服务，为什么数据库不注入？"五个理由，按重要性排：

1. **协议不对路，核心能力用不上**。Istio 的治理建立在能解析 HTTP/gRPC 之上；MySQL 协议、Redis 的 RESP 在网格里按不透明 TCP 处理，只能拿到 L4 转发和 TCP 级指标，路由、按请求重试、基于响应码的熔断全部没有——付了 Sidecar 的成本，只买到一条 L4 代理。
2. **有状态 + 连接语义敏感**。数据库/缓存靠长连接、事务、游标、pub/sub、pipeline 工作，客户端库自己维护拓扑（Redis Cluster 的 MOVED 重定向、MySQL 主从、Kafka metadata）。Sidecar 的连接池、超时、连接老化、重试是给无状态 HTTP 请求设计的，插进这些语义里轻则行为诡异，重则数据错乱。
3. **性能与稳定性代价不可接受**。数据库在调用链最热的位置，每个客户端多两跳代理 = 延迟增加 + 故障点翻倍；更致命的是**升级代理要滚动重启 Pod**——为一次 Sidecar 升级去重启数据库，没有生产团队会接受。
4. **安全与监控已有成熟方案**。数据库有自己的 TLS、账号 ACL、IP 白名单，K8s 侧有 NetworkPolicy；监控有 mysqld-exporter / redis-exporter，指标比 TCP 遥测细得多。网格 mTLS 在这里是重复建设，不是补缺。
5. **注入常与 Operator 打架**。云上 MySQL/Redis 多为 Operator 管理（主从切换、扩缩容、备份），Pod 模板与生命周期被 Operator 掌控，塞进 Sidecar 会打乱它的滚动更新和探针假设。

**关键区别**：不进网格的是**中间件服务端**；调用它的业务 Pod 该注入照样注入——出向流量仍被业务侧 Sidecar 管着。只是到 MySQL 这一段，auto mTLS 会因对端不在网格而降级为明文（PERMISSIVE）；要加密数据库链路，靠的是**数据库原生 TLS**（集群外目标用 egressgateway + TLS origination），不是网格。

### 边界怎么落地

- **namespace 是总开关**：业务命名空间打 `istio-injection=enabled`，中间件命名空间不打——最不容易出错的切法。
- **Pod 级例外用 annotation**：已开注入的 namespace 里，个别 Pod 要排除就加 `sidecar.istio.io/inject: "false"`；反向"namespace 不开、单 Pod 开"不推荐，依赖 webhook 的匹配方式，容易失效。
- **配置范围再收一层**：注入后用 `Sidecar` CR 限定每个 namespace 只接收自己需要的配置（见后文策略③），控制面下发量和 Envoy 内存都省。

一句话收口：**网格收编的是"需要被治理的服务间流量"，不是"集群里所有 Pod"**——业务服务进网格拿治理能力，MySQL/Redis 这类有状态中间件留在网格外，用数据库自己的 TLS、ACL 和 exporter，才是生产常态。

## 流量治理资源

Istio 的流量治理全靠几类 CR，按"流量从哪进、到哪去"理解它们的分工：

| 资源 | 管什么 | 一句话定位 |
| ---- | ---- | ---- |
| **Gateway** | 南北向流量（集群外→集群内） | 声明网格的"大门"：监听哪些端口/协议、管哪些证书 |
| **VirtualService** | 流量路由 | 按 host/路径/header 等条件，把请求转发到谁 |
| **DestinationRule** | 到达目标后的策略 | 定义目标服务的 subset（版本分组）、负载均衡策略、TLS 模式 |
| **ServiceEntry** | 出向流量（集群内→集群外） | 把外部服务（如三方 API）注册进网格，使其可被治理 |

先建立一个总括认知——这些 CR 与真正干活的 Envoy 是什么关系，再逐个拆解，每个资源都回答清楚"hosts 填什么、路由怎么生效"。

### CR与Envoy：逻辑规则与真实执行者

上表四类资源都是**逻辑声明**，集群里没有一个"叫 VirtualService 的进程"在转发流量——执行者 Envoy 是什么、`istio-proxy` 和它什么关系，前文「Envoy 与 istio-proxy」一节已说清。四类规则与执行者的关系只有一条链：

```text
你写的 CR（逻辑规则，不存在于流量路径上）
    Gateway / VirtualService / DestinationRule / ServiceEntry
        ↓ istiod（Pilot）Watch 并翻译
        ↓ 组装成 Envoy 的原生配置对象
        ↓ 通过 xDS 协议下发
真实执行者：Envoy 实例（跑在对应容器里的进程）
    ├─ Sidecar：注入在业务 Pod 里，管东西向流量
    └─ istio-ingressgateway / egressgateway：独立的 Envoy Deployment，管南北向流量
```

这套链路里的 xDS 不是单个协议，而是一组按 Envoy 配置层级拆开的 API，常见的有五类：

| xDS | 全称 | 管什么 |
| --- | --- | --- |
| LDS | Listener Discovery Service | Envoy 监听哪些端口 / 协议 |
| RDS | Route Discovery Service | 请求按什么规则路由 |
| CDS | Cluster Discovery Service | 后端服务集群、负载均衡策略 |
| **EDS** | **Endpoint Discovery Service** | **集群里具体的 Pod IP:Port 列表** |
| SDS | Secret Discovery Service | 证书 / 密钥 |

Envoy 的配置层级就是 `Listener → Route → Cluster → Endpoint`，EDS 在最底下：**它只回答“这个 cluster 背后现在有哪些可用的 Pod IP:Port”**。istiod watch Kubernetes 的 Service / Endpoints / EndpointSlice，把端点变化翻译成 EDS 推给 Envoy；Envoy 拿到 Pod IP 后直接建连，所以负载均衡发生在 Pod 之间，不经过 Service ClusterIP，也不需要 kube-proxy / eBPF 在这一跳做 DNAT。后文 DestinationRule 说“Envoy 通过 EDS 直接拿到后端 Pod IP”，依据就在这里。

**SDS** 前文 mTLS 用到的身份证书、网关 `credentialName` 指向的入口证书，都不是写死在容器里的文件，而是由 **SDS（Secret Discovery Service）** 动态下发的：istiod 充当 SDS server，把证书、私钥、根证书（`ROOTCA`）通过 xDS 推给各个 Envoy，容器里不落证书文件——**证书轮换时 Envoy 直接换新，不用重启 Pod**。入口网关的 `credentialName` 也是 istiod 读对应 Secret 后经 SDS 下发，所以 Secret 一更新就自动生效（见前文 Gateway 的 TLS 一节）。

三个直观的推论：

- **CR 是说明书，Envoy 是工人**：改 CR 只是改了说明书，工人们（所有 Envoy）拿到新版说明书才真正改变行为——所以配置下发有秒级延迟，不是改完立即生效。
- **排查必须看 Envoy 侧的最终配置**：CR 写了但没生效，说明翻译环节断了（典型：VirtualService 忘了绑 `gateways`）。用 `istioctl proxy-config` 系列命令 dump 某个 Envoy 实际收到的 Listener/Route/Cluster 配置，一翻便知规则有没有送达。
- **Sidecar 和 Gateway 是同一个引擎的两种摆位**：Pod 里那个是 Sidecar 摆法，ingressgateway 是独立 Deployment 摆法，跑的都是 Envoy 镜像

### Gateway：声明网格的大门

Gateway 本身**不转发任何流量**，它只是一份"大门规格书"——声明监听哪个端口、什么协议、接受哪些域名的请求。真正监听端口的是 `selector` 选中的那批 **istio-ingressgateway** Pod（独立的 Envoy Deployment）：

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: bookinfo-gateway
spec:
  selector:
    istio: ingressgateway        # 选中 istio-ingressgateway 的 Pod，由它们执行这份"规格书"
  servers:
  - port: { number: 80, name: http, protocol: HTTP }
    hosts: ["bookinfo.example.com"]   # 大门只放行请求这个域名的流量，其他域名直接拒之门外
```
**`hosts` 字段的含义**：只有 Host 头为 `bookinfo.example.com` 的请求能进门。一个 ingressgateway 上可以声明多个 Gateway，分别对应不同域名（`api.example.com`、`admin.example.com`），实现"一个入口按域名分流给多套业务"——生产完整实例见后文「南北向入口实战」一节。

**`selector` 选中的 Pod 从哪来**：Gateway 不是进程，真正监听 80 的是 `selector` 匹配的那批网关 Pod——`istioctl install` 时自动生成的 **istio-ingressgateway Deployment**（骨架，只保留与 selector 相关的部分）：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: istio-ingressgateway
  namespace: istio-system
spec:
  selector:
    matchLabels:
      istio: ingressgateway      # ← 与上面 Gateway 的 selector 一一对应
  template:
    metadata:
      labels:
        istio: ingressgateway    # label 对上了，这份"规格书"才会下发到这些 Pod
    spec:
      containers:
      - name: istio-proxy        # 无业务容器，这一个容器跑的就是 Envoy
        image: auto              # 占位符，安装时按 istiod 版本解析为 proxyv2 镜像
        ports: [{ containerPort: 80 }, { containerPort: 443 }]
```

#### TLS 终止与证书

前文 `PeerAuthentication` 讲的是**网格内 Envoy ↔ Envoy 的东西向 mTLS**；这里 Gateway 的 `tls` 管的是**外部客户端 → 网关卡**这一段南北向加密，网关充当 TLS 服务端，两者互不替代。

`hosts` 决定"认哪些域名"，`tls` 决定"这段连接怎么加密、证书是谁"：

```yaml
servers:
- port: { number: 443, name: https, protocol: HTTPS }
  hosts: ["bookinfo.example.com"]
  tls:
    mode: SIMPLE
    credentialName: bookinfo-cert   # Secret 名，必须和网关 Pod 同 namespace（istio-system）
```

| mode | 含义 | 用途 |
| ---- | ---- | ---- |
| `SIMPLE` | 网关出示服务端证书，不验客户端 | 标准 HTTPS，浏览器/外部客户端，最常用 |
| `MUTUAL` | 双向证书，客户端也要出示证书 | 对接要求双向认证的外部系统 |
| `PASSTHROUGH` | 不终止 TLS，按 SNI 把原始 TCP 透传后端 | 要端到端 TLS、网关不解密的场景 |
| `AUTO_PASSTHROUGH` | 按 SNI 自动路由，不用显式配目标 | 多集群 / 网关直连 |
| `ISTIO_MUTUAL` | 网关用 Istio 自动签发的 SVID（SPIFFE 标准里的可验证身份凭证，一般就是 X.509 证书） 做 mTLS | 网关与网格内 Envoy 之间，这个一般是定义在DR里面，因为网格内服务mTLS不需要Gateway |

证书落地有三个要点：

- **Secret 同 namespace**：`credentialName` 指向 `kubernetes.io/tls` 类型的 Secret，且必须放在网关 Pod 所在的 `istio-system`；如果要跨 namespace 引用不生效，必须在网关 ns 里复制一份。
- **走 SDS，不挂文件**：istiod 通过 SDS 把证书下发给 Envoy，**证书轮换不用重启网关 Pod**；老做法手工把证书挂进容器目录、改证书要重启，已被淘汰。生产上这个 Secret 交给 **cert-manager + Let's Encrypt** 自动签发续期，不要手写 90 天过期。
- **强制 HTTPS**：Gateway 同时开 80/443 时，HTTP 不会自动跳转到https，在 80 的 server 上加 `tls: { httpsRedirect: true }`，返回 301,重定向到https://用 DNS-01 签证书不依赖 80 端口，做跳转不影响续期。

**kubernetes.io/tls**：K8s 给 TLS 证书约定好的标准 Secret 类型。它要求内部固定两个 key：（`tls.crt`：证书公钥，`tls.key`：私钥）

**同一 443 挂多张证书**：多个 server 共用一个 443 端口，各自写自己的 `hosts` 和 `credentialName`，Envoy 按 **SNI** 挑证书——一张通配符证书能覆盖就共用一张，多域名/多租户就拆多个 server + 多个 Secret，不必多开端口。

### VirtualService：定义路由规则

VirtualService 是路由的核心，**它管理的是"host"这个维度上的所有请求**，按匹配条件转发。它的 `hosts` 字段填两类值，含义完全不同：

- **对外域名**（如 `bookinfo.example.com`）：配合 `gateways` 字段绑定 Gateway，处理南北向流量——外部用户进门后的第一站路由；
- **内部服务名**（如 `reviews`）：处理网格内东西向流量——其他服务调用 reviews 时的路由。

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: bookinfo
spec:
  hosts: ["bookinfo.example.com"]      # 对外域名，处理外部请求
  gateways: ["bookinfo-gateway"]       # 必须绑定 Gateway 才对外生效；不写则只作用于网格内部
  http:
  - match:                             # 规则从上到下依次匹配，命中即停
    - uri: { prefix: /static }
    route:
    - destination: { host: productpage, port: { number: 9080 } }  # productpage 是 Service 名，全名 <service>.<namespace>.svc.cluster.local
  - route:                             # 没有任何 match 的规则是兜底路由
    - destination: { host: productpage, port: { number: 9080 } }
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts: ["reviews"]                   # 内部服务名，即 K8s Service 名，处理网格内的调用
  http:
  - route:
    - destination: { host: reviews, subset: v1 }
      weight: 95
    - destination: { host: reviews, subset: v2 }
      weight: 5
```

**路由的匹配维度**：`uri`（路径前缀/精确匹配）、`headers`（请求头正则）、`query`（查询参数）、`port`——组合起来可以做"header 带 `user=admin` 的请求全走 v2"这类精细控制；`destination.subset` 指向的版本分组由 DestinationRule 定义，两者是配套的（引用未定义的 subset 会直接导致请求失败，典型的 503 no healthy upstream）。

### VirtualService 的重定向与重写

VirtualService 除了"路由到哪"，还能对请求本身做两类变形——redirect（重定向）与 rewrite（重写），语义完全不同：

**redirect：告诉客户端"换地址再来"**（HTTP 301/302）：

```yaml
http:
- match:
  - uri: { exact: /v1/products }
  redirect:
    uri: /v2/products              # 302 到新路径，浏览器地址栏会变
    # authority: www.new-domain.com  # 还可整域跳转
    # scheme: https                  # 还可强制跳 https
  # 注意：redirect 规则里不写 route——响应 302/301 给客户端，由客户端重新发起请求
  # httpCode: 301   302是临时重定向，301是永久重定向（浏览器会缓存新地址）
 
```

**rewrite：客户端无感地改"转发目标"**：

```yaml
http:
- match:
  - uri: { prefix: /bookinfo }
  rewrite:
    uri: /                # 前缀剥掉：/bookinfo/productpage 转发成 /productpage
  route:
  - destination: { host: productpage, port: { number: 9080 } }
```

浏览器地址栏**不变**，改写只发生在网关/Sidecar 内部转发时。**典型场景**：① 对外统一域名、内部各服务认自己的路径——多个业务共用一个入口靠前缀区分（`/bookinfo/*` 剥前缀给 productpage、`/shop/*` 剥给 shop 服务），后端代码完全不用改；② 把对外路径映射成后端真实路径，隐藏内部实现。

一句话对比：**redirect = "客户端自己去新地址"（地址栏变、两次请求）；rewrite = "我帮你改好了再转发"（地址栏不变、一次完成）**。

### 超时与重试：控制失败的传播速度

熔断是"下游不行了把它摘掉"，超时与重试是更前置的一对：**超时决定一次调用最多等多久，重试决定失败后再给几次机会**。两者都写在 VirtualService 的路由规则里，由**调用方一侧的 Envoy** 执行——重试不是业务代码或客户端 SDK 干的，是 Sidecar 替你干的。

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts: [reviews]
  http:
  - route:
    - destination: { host: reviews, port: { number: 9080 } }
    timeout: 2s                     # 整个调用（含所有重试）的总预算，超时 Envoy 直接回 504
    retries:
      attempts: 3                   # 最多重试 3 次（加上首发共 4 次尝试）
      perTryTimeout: 500ms          # 单次尝试的超时
      retryOn: connect-failure,refused-stream,unavailable,cancelled
```


 **retryOn 决定"什么样的失败值得再试"**：`connect-failure`（连接没建立）、`refused-stream`、`unavailable` 这类**没打到后端业务逻辑**的错误可以放心重试；默认**不含 5xx**——业务返回 500 说明请求已被处理过，POST 下单这类非幂等接口跟着重试就是重复扣款。

生产默认建议：**超时必须显式设**——不设就没有全链路的时间约束，慢下游会长期占住调用方的连接与并发；重试 attempts ≤ 3、perTryTimeout 明确给出。配完用后文的故障注入实测一遍：延迟注入到 5s，确认调用方在 2s 干净超时、按预期重试、没有拖垮整条链路。

### DestinationRule：定义目的地

VirtualService 说"把 5% 流量给 reviews 的 v2"，但**v2 是哪些 Pod、按什么策略负载均衡，由 DestinationRule 回答**。它按 Pod label 把一个服务切分成命名的 subset；`trafficPolicy` 可以写在 `spec` 下（全局，对所有 subset 生效），也可以写在某个 subset 里（局部，仅该 subset 生效），**subset 级覆盖全局**：

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews                        # 针对哪个服务，K8s 内填 Service 名即可
  trafficPolicy:                       # 全局策略：没有自己 trafficPolicy 的 subset 都用它
    loadBalancer:
      simple: RANDOM                   # v2 用的就是它
    # connectionPool:                  # 还可配置连接池（熔断的基础）
    # outlierDetection:                # 异常实例剔除：连续错误N次后摘除该Pod一段时间
  subsets:
  - name: v1
    labels: { version: v1 }            # 选中带 version=v1 label 的 Pod
    trafficPolicy:                     # subset 级策略：优先级高于全局
      loadBalancer:
        simple: LEAST_REQUEST          # v1 覆盖为最小请求优先
  - name: v2
    labels: { version: v2 }            # 选中带 version=v2 label 的 Pod
```
**负载均衡算法怎么选**：
| 算法 | 行为 | 生产建议 |
| ---- | ---- | ---- |
| ROUND_ROBIN 轮询 | 依次轮流分配 | **不推荐**：请求耗时不均时，顺序分配会稳定踩中慢实例 |
| **LEAST_REQUEST 最小请求** | 随机挑两个实例，比活跃请求数，发给少的那个 | **无脑选它**：应对快慢实例混合最稳 |
| PASSTHROUGH 直通 | 不负载均衡，直连调用方请求的原始 IP | 特殊场景才用，了解即可 |
| UNSPECIFIED | 留空，让 Istio 挑默认值 | 建议**显式指定**，别把行为交给版本升级 |

**Istio 七层和 kube-proxy 四层的负载均衡**

同一个集群里其实有两套负载均衡在同时工作：**kube-proxy 的四层**负责"把连接送到 Service 背后"，**Istio 的七层**负责"把每个请求分给哪个实例"。

四层的本质是"把连接均分给后端"，它看不懂内容，也感知不到后端"质量"；七层是"看懂每个请求再决定发给谁"，还能按真实健康状况调整——**能力差距是维度性的**。

**什么时候才需要 ipvs**：ipvs 的价值是大规模普通应用的连接分摊——几万个后端、百万级连接时，iptables 每包遍历规则链扛不住，ipvs 的哈希表才有意义。所以策略很简单：

- **没有接入服务网格的普通应用**：流量只能靠 kube-proxy 执行四层调度，连接多、后端多的集群才把 iptables 换成 ipvs；
- **已接入网格的流量**：客户端 Envoy 通过 EDS（前文「CR与Envoy」讲过，就是端点发现）直接拿到后端 Pod IP 并**直连**，根本不走 Service 的 ClusterIP，ipvs 的会话表对这段流量完全不参与——此时**不需要再为它启用 ipvs 调度策略**，负载均衡决策全部交给 Istio 七层。

换句话说，网格内 kube-proxy 退化成"只会把非网格流量送进 Service VIP"的基础设施，**分活的大权在客户端 Envoy 手里**。

七层负载均衡的灵活性正是网格的核心卖点，全部由一条 DestinationRule 声明（见下文）：

- **按服务换算法**：不同服务用不同策略，同一个服务的不同子集还能各用各的（subset 覆盖全局）；
- **按内容分流**：灰度看 header/URL 权重切流（配合 VirtualService 见前文），四层永远做不到"带 canary 头的请求只进 v2"；
- **按真实表现调度**：LEAST_REQUEST + outlierDetection 让"慢实例"自然少接活，而不是干等 Pod 被杀；
- **声明式、可回滚**：改 DR 就是改 YAML，istiod 秒级下发到全网格，比改 ipvs 规则、重启 kube-proxy 干净得多。

#### 熔断与过载保护

**熔断解决的是"下游不行了，别把它拖死"**。微服务链路里最怕的雪崩剧本：C 服务变慢 → B 的调用线程全堵在等 C → B 也变慢 → A 堵在等 B……故障像多米诺一样逐级向上传播。熔断的思路是给这条链路装"保险丝"：**某实例连续出错/变慢就把它摘出负载均衡池，过一会儿再试探恢复**——把故障隔离在局部，而不是让全链路陪葬。

Istio 的熔断由 DestinationRule 的 `trafficPolicy` 承载，两个字段各管一摊：

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  trafficPolicy:
    connectionPool:                    # 过载保护：限制流量强度
      http:
        http1MaxPendingRequests: 100   # 最多 100 个请求排队，超出的直接拒绝（fast fail）
        maxRequestsPerConnection: 10   # 每个连接最多 10 个请求后重建，防连接老化
        http2MaxRequests: 1000         # 对该上游的最大并发请求数
    outlierDetection:                  # 熔断：摘除不健康实例
      consecutive5xxErrors: 5          # 连续 5 次 5xx → 摘除该 Pod
      interval: 10s                    # 每 10 秒检测一轮
      baseEjectionTime: 30s            # 摘除至少 30s，之后按比例试探性放回
      maxEjectionPercent: 50           # 最多摘除 50% 的实例，防止全摘导致服务整体不可用
```

**为什么要限制请求队列长度。** 队列只能吸收突发，吸收不了持续过载：一旦下游处理速度跟不上到达速度，队列每秒都在净堆积，排队延迟无上界——请求还在队里排着，调用方早就超时重试了，重试的请求又排进队列，形成"越慢越重试、越重试越慢"的雪崩正反馈，最后队列被永远不会被消费的僵尸请求塞满，所有请求一起超时。有界队列 + fast fail 换来的是：**已进入的请求正常完成，超出的立刻拿到错误**，调用方瞬间降级/切兜底，而不是整条链路陪葬。

**连接老化是什么。** HTTP/1.1 长连接会被 Envoy 一直复用，一条连接处理得越久，问题越多：对端实例可能已经变慢甚至被摘除，但连接仍"钉"在它上面（扩容、缩容、摘除对这条连接都不生效，新实例分不到它的流量）；连接上的缓冲区、状态也随使用时间不断累积。`maxRequestsPerConnection: 10` 就是**强制连接到点就换新**——既重新做一次负载均衡分发，也把老连接上的陈旧状态一并丢掉。

**摘除不健康实例的好处。** 没有 outlierDetection 时，Pod 没死就一直接流量，哪怕它已经连续 5xx：健康实例要替它背锅，上游还在把重试往它身上砸。摘除后：**故障被隔离在一个实例**，其余实例继续正常服务；上游的重试落到健康实例上、成功率恢复；到 `baseEjectionTime` 结束再试探性放回——恢复了就回归，没恢复就再摘，形成自愈闭环。`maxEjectionPercent: 50` 是最后的保险：极端情况下最多只摘一半，避免"全摘光 = 服务直接 0 可用"。

关键认知：**业务代码一行熔断逻辑都不用写**。对比传统做法，Istio 把熔断下沉到了 Sidecar——配置在 DR 上，对业务完全透明。验证：`istioctl proxy-config cluster <pod>` 看 cluster 配置里的 outlierDetection 段，或故意 kill 掉一个副本观察 `istioctl proxy-config endpoint` 里它被摘出的过程。

### ServiceEntry：把外部世界纳入网格

网格默认只认识集群内的 Service。想治理"访问外部 API"的流量（统一出口、mTLS、限流），先用 ServiceEntry 把外部目标注册成一个"逻辑服务"：

```yaml
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: external-api
spec:
  hosts: ["api.thirdparty.com"]        # 外部服务的域名，网格内从此可以用它做路由
  ports:
  - number: 80                         # 示例统一用 80/HTTP，与后文 egressgateway 全链路保持一致
    name: http
    protocol: HTTP
  location: MESH_EXTERNAL              # 声明这是网格外的目标
```

> 真实的三方 API 基本都是 HTTPS：此时 SE 填 `443/HTTPS`，并要给出口配 **TLS origination**（DestinationRule 里 `tls: { mode: SIMPLE }`），否则 Envoy 发往外部的仍是明文 HTTP——端口、协议、网关、VS 路由必须整条链对齐，改一处要全改。

注册之后，这个外部域名和其他内部服务一视同仁——可以给它写 VirtualService 做路由、配 DestinationRule 做超时重试，再配合 AuthorizationPolicy 限定"哪些服务允许访问它"。

### Egressgateway：出向流量的门（与 ingress 对照）

ServiceEntry 解决的是"网格认不认识外部服务"；如果还要**把出站流量强制收口到统一出口**（审计、固定出口 IP、出口限流），就部署 istio-egressgateway——它和 istio-ingressgateway 是同构的东西，只是站位在出口方向：

| | istio-ingressgateway | istio-egressgateway |
| ---- | ---- | ---- |
| 站位 | 集群边缘，接住外面进来的流量 | 集群边缘，把集群内的流量送出去 |
| 方向 | 外 → 内 | 内 → 外 |
| 大门 CR 的 selector | `istio: ingressgateway` | `istio: egressgateway` |

egressgateway **默认不部署**，也可以用 IstioOperator 显式开启——开启后生成的 Deployment/Service 与 ingressgateway 完全同构：

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  components:
    egressGateways:
    - name: istio-egressgateway
      enabled: true
```

**① 出向大门 Gateway**（CR 写法与 ingress 的 bookinfo-gateway 完全一致，只换 selector）：

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: egress-gateway
spec:
  selector:
    istio: egressgateway           # 换成出向网关 Pod；ingress 那边是 istio: ingressgateway
  servers:
  - port: { number: 80, name: http, protocol: HTTP }
    hosts: ["api.thirdparty.com"]  # 只放行这个外部域名的出站流量过网关
```

**② VirtualService：两跳接力**（`gateways: [mesh, egress-gateway]` 同时绑定两侧，两条 match 各管一跳）：

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: api-egress
spec:
  hosts: ["api.thirdparty.com"]        # 目标 = 上面 ServiceEntry 注册的外部域名
  gateways: [mesh, egress-gateway]     # mesh：绑业务 Sidecar；egress-gateway：绑出向网关
  http:
  - match:
    - gateways: [mesh]                 # 第一跳：业务 Sidecar → 先送进 egressgateway
      port: 80
    route:
    - destination:
        host: istio-egressgateway.istio-system.svc.cluster.local
        port: { number: 80 }
  - match:
    - gateways: [egress-gateway]       # 第二跳：egressgateway → 真正发往外部
    route:
    - destination: { host: api.thirdparty.com, port: { number: 80 } }
```

完整流量路径：`Pod Sidecar → istio-egressgateway（Envoy）→ api.thirdparty.com`。验证：

```bash
istioctl proxy-config route deploy/istio-egressgateway -n istio-system   # 第二跳（→ 外部）已下发
istioctl proxy-config route deploy/<业务Pod> -n <业务ns>                  # 第一跳（→ 网关）已下发
```

一句话对照：**ingress 回答"外面的流量怎么进来"，egress 回答"里面的流量怎么出去"**——Gateway/VS 的写法、istiod 翻译下发的机制完全相同，差别只在 selector 指向哪批网关 Pod 和流量方向。

### EnvoyFilter
EnvoyFilter 本质是一个Envoy的一个配置补丁CRD,通过 Istio 的 xDS 下发给 Sidecar 或 Gateway 的 Envoy，直接修改 Envoy 的运行时配置。
```
Envoy大致配置层级
Listener
  └─ Filter Chain
       └─ Network Filter
            └─ HTTP Connection Manager
                 └─ HTTP Filter Chain
                          ├─ JWT Authentication
                          ├─ Rate Limit Filter
                        
```
- Listener负责在某个地址和端口上接收连接。一个 Listener 可以有多条 Filter Chain，根据 SNI、目标端口、连接属性等选择。
- Filter Chain 是一组过滤器的有序集合，用来处理一条连接。
- Network Filter 工作在 TCP/UDP 连接层面，处理的是原始字节流。
- HTTP Connection Manager（HCM）是一个特殊的 Network Filter，负责把 TCP 字节流解析成 HTTP 请求和响应。
- HTTP Filter Chain 是 HCM 内部的过滤器链，每个过滤器都可以在请求转发前或响应返回前处理数据。
```yaml
apiVersion: networking.istio.io/v1alpha3
kind: EnvoyFilter
metadata:
  name: gateway-local-ratelimit
  namespace: istio-system
spec:
  workloadSelector: { labels: { istio: ingressgateway } }    #只对带有 `istio: ingressgateway` 标签的入口网关 Pod 生效
  configPatches:
  - applyTo: HTTP_FILTER   #表示这次修改的是 HTTP Filter，也就是 HCM 内部的七层过滤器。
    match:    
      context: GATEWAY   #只匹配网关流量，不匹配普通 Sidecar 东西向流量。
      listener: { filterChain: { filter: { name: envoy.filters.network.http_connection_manager } } }
    patch:
      operation: INSERT_BEFORE    #把下面的过滤器插入到目标 HTTP Filter 链的前面。
      value:   
        name: envoy.filters.http.local_ratelimit
        typed_config: 
          "@type": type.googleapis.com/udpa.type.v1.TypedStruct
          type_url: type.googleapis.com/envoy.extensions.filters.http.local_ratelimit.v3.LocalRateLimit
          value:
            stat_prefix: http_local_rate_limiter    #限流相关指标会使用这个前缀
            token_bucket: { max_tokens: 200, tokens_per_fill: 200, fill_interval: 1s }     #令牌桶最大拥有200个令牌，每隔一秒补充200个令牌。
```
**为什么envoyfilter很少用**：   
除了做限流，EnvoyFilter 还可以做认证鉴权等很多事情。但是以下几个硬伤决定了它用的很少：     
- **版本脆弱，升级就废**：补丁直接绑定 Envoy 内部配置结构，Istio/Envoy 升级后字段一变，轻则补丁悄悄失效，重则 xDS 下发报错、整个网关配置崩掉。
- **没有校验，错也照收**：`kubectl apply` 不会帮你检查 patch 对不对，可能线上出故障才发现，排障成本高。
## 南北向入口实战：一个 ingress 挂两个 Gateway

先把入口四件套的本质钉死——**谁是进程、谁是规则**：

- **istio-ingressgateway：独立部署的 Envoy**。普通 Deployment、无业务容器，跑的和 Sidecar 同一个定制版 Envoy（`istio-proxy`，前文一节），只是站位在网格边缘接管南北向流量，生产上前面通常再挂一个 LoadBalancer Service 对外暴露。
- **Gateway / VirtualService / DestinationRule：规则描述，不是进程**。Gateway 定"监听哪些域名/端口"，VS 定"进门后转发到哪"，DR 定"到达后按什么策略连"——三者都是 CR，由 istiod 翻译成 xDS 配置、下发给 Envoy 执行：Gateway/VS 的规则落到 ingressgateway 这个 Envoy 上；DR 在**发起调用一侧**的 Envoy 生效（此刻就是 ingressgateway，服务间互调时则是双方 Sidecar）。流量永远不经过 istiod。

下面用一个完整例子把四件套串起来，并故意做成**多个 Gateway 挂在同一个 ingress 上**——这是生产最常见的摆法。

### 完整例子：两个域名、两道门、一个网关

一个电商入口：`www.mall.com`（官网，带 5% 灰度）与 `api.mall.com`（开放接口），共用同一个 istio-ingressgateway：

![一个 istio-ingressgateway 挂两个 Gateway：www-gateway 经 VirtualService 做路径分流与 95/5 灰度、DestinationRule 定义 web v1/v2 子集；api-gateway 经 VirtualService 转发、DestinationRule 限流；istiod 把 Gateway/VS/DR 翻译成 xDS 配置下发给这个独立部署的 Envoy](./images/istio-multi-gateway.svg)

**⓪ istio-ingressgateway：先把站岗的进程摆出来**（①②③都是规则，规则要下发到这批 Pod 上才有意义）：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: istio-ingressgateway
  namespace: istio-system
spec:
  replicas: 2
  selector:
    matchLabels:
      istio: ingressgateway       # ← ①里两个 Gateway 的 selector 都按这个 label 选中本组 Pod
  template:
    metadata:
      labels:
        istio: ingressgateway     # label 对上，两道门的 listener 才会下发到这里
    spec:
      containers:
      - name: istio-proxy         # 无业务容器，跑的就是 Envoy
        image: auto               # 占位符，安装时按 istiod 版本解析为 proxyv2 镜像
        ports:
        - { containerPort: 80 }
        - { containerPort: 443 }  # ①里两道门都监听 443，就落在这
---
# 对外暴露：LB Service
apiVersion: v1
kind: Service
metadata:
  name: istio-ingressgateway
  namespace: istio-system
spec:
  type: LoadBalancer
  selector:
    istio: ingressgateway
  ports:
  - { name: http, port: 80, targetPort: 80 }
  - { name: https, port: 443, targetPort: 443 }
```

> 生产里这份 Deployment/Service 由 `istioctl install` 自动生成（见前文「安装与接入」），贴出来是为了对齐三件事：**Gateway 的 selector ↔ Deployment 模板 label**、**证书 Secret 要和网关同 namespace（istio-system）**、**对外暴露的 LB IP 从哪来**。

**① Gateway ×2：同一网关池上的两道门**（selector 都指向同一批 ingress Pod，靠域名区分）：

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: www-gateway
spec:
  selector:
    istio: ingressgateway        # 和 api-gateway 选中同一批网关 Pod
  servers:
  - port: { number: 443, name: https, protocol: HTTPS }
    hosts: ["www.mall.com"]      # 第一道门：只放行 www.mall.com
    tls:
      mode: SIMPLE
      credentialName: mall-www-cert  # 该域名证书（存为 ingressgateway 同 namespace 的 Secret）
---
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: api-gateway
spec:
  selector:
    istio: ingressgateway        # 同一批 Pod，第二道门
  servers:
  - port: { number: 443, name: https, protocol: HTTPS }
    hosts: ["api.mall.com"]
    tls:
      mode: SIMPLE
      credentialName: mall-api-cert
```

**② VirtualService ×2：进门之后的路线**（各自绑定各自的门）：

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: www
spec:
  hosts: ["www.mall.com"]
  gateways: ["www-gateway"]      # 只挂 www 的门；漏写这行 = 规则送不到网关，表现为 404
  http:
  - match:
    - uri: { prefix: /api }      # 官网页面里的接口请求转给 api 服务
    route:
    - destination: { host: api, port: { number: 8080 } }
  - route:                       # 兜底：官网流量按 95/5 灰度到 web 的两个版本
    - destination: { host: web, subset: v1, port: { number: 8080 } }
      weight: 95
    - destination: { host: web, subset: v2, port: { number: 8080 } }
      weight: 5
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: api
spec:
  hosts: ["api.mall.com"]
  gateways: ["api-gateway"]
  http:
  - route:
    - destination: { host: api, port: { number: 8080 } }
```

**③ DestinationRule ×2：到达目的地之后的策略**（在发起调用的 ingress Envoy 上生效）：

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: web
spec:
  host: web                       # 上面 VS 的 subset: v1/v2 必须在此有定义，否则 503
  subsets:
  - name: v1
    labels: { version: v1 }
  - name: v2
    labels: { version: v2 }
  trafficPolicy:
    loadBalancer: { simple: LEAST_REQUEST }
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: api
spec:
  host: api
  trafficPolicy:                  # 没有版本分组也要写 DR：限住并发，过载快速失败
    loadBalancer: { simple: LEAST_REQUEST }
    connectionPool:
      http: { http2MaxRequests: 1000 }
```

**职责一表收口**：

| 环节 | 配置 | 本质 | 回答的问题 |
| ---- | ---- | ---- | ---- |
| 站岗的 | istio-ingressgateway | **进程**：独立部署的 Envoy（`istio-proxy`） | 谁在监听 443？ |
| 大门 | Gateway ×2 | 规则 → 下发给这个 Envoy 的 listener | 哪些域名进得来？ |
| 门内路线 | VirtualService ×2 | 规则 → 下发给这个 Envoy 的路由表 | 进门后转发给谁？ |
| 目的地策略 | DestinationRule ×2 | 规则 → 下发给**发起调用一侧**的 Envoy | 到了目标怎么连（版本子集 / 负载均衡 / 熔断）？ |
| 翻译工头 | istiod | 控制平面 | Watch CR → 翻译成 xDS → 下发，不碰流量 |

### 数据路径：ingressgateway 怎么到达后端 Pod

规则讲完，回到包本身。外部请求进门后，数据路径是：

```text
外部客户端
  → CLB
  → istio-ingressgateway 的 Envoy
  → 按 VirtualService 选中 cluster
  → 从 EDS 拿到后端 Pod IP:Port，直接建连
  → 后端 Pod
```

关键点：

- **EDS 只解决“网关 → 后端 Pod”这一跳**：Envoy 的 cluster 类型是 EDS，端点列表由 istiod 推送，里面是 Pod IP:Port，不是 ClusterIP；所以这一段不需要 kube-proxy / eBPF 做 Service DNAT；
- **外部 → 网关这一段没变**： 
- **CNI 仍在转发**：Envoy 把包发到 Pod IP 后，跨节点仍然走 Calico / Cilium / Flannel 的路由或隧道，eBPF/CNI 没有消失，只是不参与 Service VIP 的负载均衡；
- **源 IP 变了**：后端看到的源 IP 是 ingressgateway 的 Pod IP，不是外部客户端 IP；要保留客户端 IP 用 X-Forwarded-For，NetworkPolicy 也要放行网关 Pod。

验证命令：

```text
istioctl proxy-config cluster  <ingressgateway-pod> -n istio-system   # 看 cluster 类型是不是 EDS
istioctl proxy-config endpoint <ingressgateway-pod> -n istio-system   # 看端点是不是后端 Pod IP
```

### A/B 测试：灰度的姊妹场景

实战里那个 95/5 是**灰度**；还有一类长得像、目的完全不同的切流——**A/B 测试**。两者用的机制一模一样（VirtualService 路由 + DestinationRule subsets），混用是常见误区：

| | 灰度 / 金丝雀 | A/B 测试 |
| --- | --- | --- |
| 目的 | **技术验证**：新版本没坏（错误率、延迟） | **业务决策**：哪个方案转化好（点击率、下单率） |
| 生命周期 | 过渡态，验完就全量、配置删掉 | 两个变体**长期并存**做实验 |
| 切流方式 | 按**比例**（`weight: 95/5`），每请求随机 | 按**用户维度**（header/cookie/user-id）：同一用户必须恒定落在同一组 |
| 判定依据 | Prometheus 技术指标 | 业务埋点指标 + 样本量、显著性检验 |

**为什么 A/B 不能用 weight**：权重切流是每请求独立掷硬币——同一个用户第一眼看到 A、刷新变 B，实验数据直接被污染。所以 A/B 用 `match` 按分组标路由，把"用户 → 组"的映射固定下来：

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: www
spec:
  hosts: ["www.mall.com"]
  gateways: ["www-gateway"]
  http:
  - match:
    - headers:
        x-ab-group: { exact: "b" }   # 分组标：实验平台按 user-id/cookie 哈希后写进 header
    route:
    - destination: { host: web, subset: v2, port: { number: 8080 } }   # B 组 → 新方案
  - route:                          # 兜底：没带标的一律当 A 组
    - destination: { host: web, subset: v1, port: { number: 8080 } }   # A 组 → 基线
```

DestinationRule 复用实战那份 `v1/v2` subsets 即可，唯一的变化就是 VS 里 **weight 换成了 match**——这正是前文"按内容分流"那句的正主。

两个边界要记清：

1. **分组标不是 Istio 打的**：A/B 的"分桶"发生在流量进网格**之前**——实验平台/边缘层按 user-id 或 cookie 哈希出组别、写进 header（或客户端自带 cookie），Istio 只负责"看标路由"。打标错了，网格路由得再对数据也是废的。
2. **Istio 只管把流量分对**：埋点上报、指标统计、显著性检验是业务代码和实验平台的活，网格是执行层不是裁判。看板上盯的是转化率，不是错误率。

一句话收口：**灰度用 weight（按比例、过渡态、看技术指标），A/B 用 match（按用户、并存态、看业务指标）——VS 只是路由器，分组靠上游打标，裁决靠实验平台。**

## 中大厂使用istio的策略

大厂落地 Istio 的共性可以概括成一句话：**能力按需开、范围按批扩、配置当代码管**——网格从来不是"一刀切全量上"的工程，而是分阶段、可回滚的基础设施演进。拆开是六条实战策略：

**① 渐进接入，不搞一刀切**：按 namespace 打标签分批注入（见前文「安装与接入」），新服务/非核心业务先行，核心交易链路最后进；接入动作统一为"打标签 → 重建 Pod → 验证容器 2/2"，回滚就是摘标签重启，业务代码零改动。Sidecar/Ambient 的取舍同样保守：L7 重度链路（网关、交易核心）留 Sidecar，Ambient 只在非核心服务试点（见前文选型一节）。

**② 入口：逻辑拆、物理合**：常态是一个集群只养 1~2 个 ingressgateway Deployment（多副本 + HPA），上面挂几十个 Gateway CR——**按域名/业务域拆 Gateway，不按团队拆 Deployment**。道理很实在：Envoy 靠 SNI/Host 天然分流多域名，拆逻辑规则零成本、秒级生效；拆部署则是每个团队各养副本、各自的 LB/证书/HPA，网关碎片化、资源闲置、升级标准分裂。多团队协作靠 RBAC 按资源隔离：平台团队持有网关 Deployment（升级、HPA、PDB 归它管），业务团队只维护自己的 Gateway/VS。补一句：不少大厂最外层根本不走 istio-ingressgateway，而是 APISIX/自研网关打头阵、Istio 退到内层做网格入口——但"逻辑拆、物理合"的原则同样适用。

**③ 网格范围收敛**：不是所有 workload 都进网格——有状态中间件、边角服务、批处理任务不注入（取舍见前文「网格边界」一节）；用 Sidecar CR 限定每个 namespace 只接收自己需要的配置，控制 istiod 的下发量与内存。网格越大越要主动"圈边界"，否则控制平面被无关配置灌满。

**④ 配置当代码管**：VirtualService / DestinationRule / AuthorizationPolicy 全走 GitOps——PR 评审 → 合并 → istiod 秒级下发，YAML 是唯一事实来源，出问题 `git revert` 就是回滚；故障注入这类危险配置纳入同一套审批与清理流程（测完即删，见前文故障注入一节）。

**⑤ 先可观测、后治理**：上网格前先把 Prometheus / Grafana / Kiali / 链路追踪铺好——灰度比例、熔断阈值全靠指标说话，否则"5% 灰度到底打没打到 v2"都没法验证；出了问题没有指标，网格反而成了排障黑盒。

**⑥ 升级走 revision 灰度**：控制面用 `istio.io/rev` 让新旧版本 istiod 并存，按 namespace 切标签分批迁移（见前文注入标签一节），数据面随 Pod 滚动更新——避免全集群一次性升级赌运气，出问题摘标签即回退。

一句话收口：**大厂用 Istio 用的是"收敛的网格"——入口合、范围收、配置进 Git、升级分批**；功能上反而克制（默认 mTLS + LEAST_REQUEST 不折腾），把复杂度花在灰度、可观测这些真能保命省钱的地方。