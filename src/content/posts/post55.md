---
title: 云原生综合项目实践（下）
published: 2026-12-21T20:11:23+08:00
description: 主要介绍集群建设和基础设施方面的关键点
image: './images/a55.avif'
tags: [项目实践]
category: '计算机技术'
draft: false
lang: '中文'
---


# project-infra

## 1. CIDR：`0.0.0.0/0`不是生产配置

当前 `terraform.tfvars`：

```hcl
ssh_cidr       = "0.0.0.0/0"
```

对应到安全组：

```hcl
resource "alicloud_security_group_rule" "ssh" {
  type        = "ingress"
  ip_protocol = "tcp"
  port_range  = "22/22"
  cidr_ip     = var.ssh_cidr
}

```
> 实验里为了方便，`ssh_cidr` 开了 `0.0.0.0/0`，等于把22端口交给全网扫描。生产不会这么配：SSH 和 6443 只对堡垒机或 VPN 的固定 IP 开放，NodePort 不对公网暴露，节点不绑公网 IP、统一走 NAT 出网，公网只保留 443 给 Ingress/Gateway。

**堡垒机介绍**： 
- 堡垒机一般也只配置内网ip，工作人员通过公司VPN来连接堡垒机，通过堡垒机再ssh到集群服务器。
- 业务服务器不直接开放 22 等运维端口给公网，安全组只放行堡垒机内网 IP。不会被外网扫到。
- 所有人不直接持有业务机器账号密码；在堡垒机上集中授权：谁能登录哪台机器、允许什么操作，统一管控。

**kubectl操作**：kubectl命令一般自己本地电脑上执行(如果要求更严格一些也可以堡垒机)，走VPN或者专线连接到apiserver，生产上对于每个员工的kubectl的执行权限都有不同的限制。

---

## 2. EIP、内网 CLB、公网 CLB 的实际用法

### 2.1 三条典型路径

**kubectl / SSH：**
生产级操作： 
```text
员工->堡垒机→ ssh → 某健康 master:22
kubectl（一般本地电脑执行）→通过VPN接入内网 -> 内网 CLB地址 → master:6443(apiserver)
```

**浏览器站点：**
公网CLB自带固定公网ip
```text
浏览器 / Cloudflare → 公网 CLB micro-bl-public:443
                   → 6 台节点:30443
                   → Cilium → Istio ingressgateway
                   → user / video / interaction / web Service
```

公网 CLB 只做 TCP 转发；TLS 在 Istio Gateway 终止，证书是 `*.temporary-demo.xyz`，Host/Path 路由也在 Istio。

**媒体 / 节点出网（目标 / 生产）：**

```text
浏览器 → https://media.temporary-demo.xyz → 公网 CLB:443 → 节点:30443 → Cilium → Istio Gateway → minio.middleware:9000
Pod    → NAT Gateway（固定 EIP）→ Internet
```
第二行是生产出网：统一走 **NAT Gateway + 固定 EIP**，节点不绑公网 IP；至于为什么不绑定节点自身的公网ip是因为，机器下线，再起一个机器的时候公网ip会变，并且可能多个pod分布在不同节点，出口ip就有很多，接入外部服务时，白名单配置麻烦。所以固定EIP轻松很多，但也需要考虑SNAT单点问题。

### 2.3 管理组件 UI 不适合用 NodePort

当前把 Harbor、ArgoCD、Grafana、Chaos Dashboard、Hubble UI、Tekton、MinIO 都挂到了 NodePort 上，排障方便，但生产不合适。

原因不是这些组件没有登录，而是 NodePort 绕过了入口治理：

- 每台节点都开同一个端口，6 台节点就是 6 个入口，攻击面从“一个 443”变成“节点数 × 端口数”。
- 不经过 Ingress/Gateway：TLS 终止、WAF、SSO、限流、访问日志、审计都不生效。
- 节点 IP 不稳定：扩缩容/重建后公网 IP 会变，NodePort 不是稳定入口；证书、DNS、白名单都难做。

生产做法：

1. 公网只保留一个 443 入口：Ingress/Gateway 按域名分流到各个 UI，统一证书、WAF、DDoS、限流和访问日志。
2. 管理 UI 放内网
3. 临时排障用 `kubectl port-forward`，不要长期开 NodePort。

一句话：**NodePort 适合实验排障，不适合做管理入口。生产应该“一个受信任的 443 入口 + SSO/RBAC + 内网/VPN 访问”，而不是把每个 UI 都开一个公网端口。**

## 4. Terraform state：本地文件必须换成远端存储 + 锁

`versions.tf` 里目前是本地 state：

只适合单人。两个人同时 `apply` 没有锁，会互相覆盖。

生产上放 OSS，并用 Tablestore 做锁：

```hcl
terraform {
  backend "oss" {
    bucket = "micro-bl-tfstate"
    prefix = "prod"
    key    = "terraform.tfstate"
    region = "cn-hangzhou"

    encrypt = true
    acl     = "private"

    tablestore_endpoint = "https://micro-bl-tfstate.cn-hangzhou.ots.aliyuncs.com"
    tablestore_table    = "terraform_lock"
  }
}
```

配套要求：

- OSS bucket 只允许 Terraform 执行角色读写。
- 迁移时先 `terraform init -migrate-state`，确认 state 上传成功后再删本地 `terraform.tfstate`。
- 每个环境独立 prefix/bucket；不要 dev/prod 共用一个 state。
- 生产执行统一走 CI，经过评审后再`apply`，禁止个人本地 `apply`。

---

## 5. RAM 策略
先把四个概念分清：

| 概念 | 是什么 | 凭证 | 典型用途 |
|---|---|---|---|
| RAM 用户 | 账号下的一个长期身份，给人或应用使用 | 控制台密码 / 长期 AK | 运维登录 |
| RAM 角色 | 一个“可被扮演”的身份，本身没有长期密码/AK | 临时 STS 凭证 | ECS 实例角色、CI 扮演、跨账号访问 |
| AK | AccessKey ID + Secret，长期凭证 | 长期 | 本机 Terraform、SDK、CLI |
| STS | 安全令牌服务，颁发临时凭证 | 临时 AK + SecurityToken，有有效期 | 角色扮演、实例元数据 |

一句话关系：

```text
人 / 应用 → RAM 用户（长期 AK） → 调 API
ECS / CI  → 扮演 RAM 角色 → STS 发临时凭证 → 调 API
```

RAM 角色由两部分组成：

- **信任策略**：谁可以扮演它，比如 `ecs.aliyuncs.com` 或另一个账号。
- **权限策略**：扮演之后能做什么，比如只能 `CreateDisk/AttachDisk/DetachDisk`。

简单例子：

- **本机 Terraform**：用 RAM 用户的 AK 调阿里云 API，创建 VPC/ECS/SLB。这是长期凭证，实验够用；生产应改成 CI 扮演 RAM 角色。
- **ECS CSI**：worker 绑定一个 RAM 角色；CSI 通过实例元数据拿 STS 临时凭证，再创建/挂载云盘。节点上没有 AK。
- **CI 部署**：CI 通过 OIDC 或 STS 扮演 RAM 角色，拿一小时有效的临时凭证；不把 AK 存进 Git/Secret。
- **跨账号**：账号 A 建一个角色信任账号 B；B 的用户扮演这个角色，拿临时凭证访问 A 的资源。

生产原则：

- 主账号只做充值/开票/初始配置，开 MFA，不创建主账号 AK。
- 人用 RAM 用户 + MFA + 用户组；应用和机器用 RAM 角色 + STS。
- 长期 AK 能不用就不用；必须用时定期轮换，不写进代码、镜像、前端。
- 权限最小化，按资源 ARN、region、tag 收敛；敏感操作开 ActionTrail。
- 角色拆开：Terraform 执行角色、CSI 角色、CI 角色、节点角色，不要一个角色打天下。

回到本项目：`ram.tf` 里的 CSI 角色就是“ECS 实例角色”。Terraform 负责创建它并绑到 worker；真正调 ECS API 的是 CSI 通过 STS 扮演它，不是 `terraform apply` 的身份。
---

## 6. 如何进行模块化

### 6.1 当前结构

```text
terraform/
├── versions.tf    # provider 版本、backend
├── main.tf        # provider、locals、data source
├── variables.tf   # 输入变量
├── network.tf     # VPC、vSwitch、安全组
├── instances.tf   # ECS、KeyPair
├── eip.tf         # EIP 与绑定
├── slb.tf         # 内网/公网 CLB、监听、后端
├── ram.tf         # CSI RAM 角色/策略
├── inventory.tf   # 渲染 ansible/inventory/hosts.ini
└── outputs.tf     # 输出
```

### 6.2 什么时候才值得拆模块

- 出现 dev/staging/prod 多套环境，或者多个集群复用同一套网络/入口模式。
- 网络、计算、入口由不同团队维护，需要独立 state 和权限边界。
- 这套 Terraform 要被其他项目复用。
- 资源数量涨到几百个，plan 明显变慢，单文件超过几千行。

### 6.3 如果以后要拆，怎么拆

按“网络 → 计算 → 入口 → 权限”的边界：

```text
modules/
├── network/    # VPC、vSwitch、安全组及规则
├── compute/    # ECS、KeyPair、RAM 角色绑定
├── entry/      # EIP、内网/公网 CLB、监听、后端
└── iam/        # RAM Role / Policy
```

根目录只留 provider/versions/backend、变量、`terraform.tfvars`、module 调用、outputs 和 inventory 渲染；`.terraform.lock.hcl` 也在根目录，需要提交：

```hcl
module "network" {
  source   = "./modules/network"
  vpc_cidr = var.vpc_cidr
  vsw_cidr = var.vswitch_cidr
  az       = local.az
}

#......
```

## 7. 集群资源安装策略

**控制机先集中准备，Ansible 再分发；apply 阶段尽量不依赖公网。**

- `prefetch-offline.sh` 在 WSL 把 chart、release 清单、apt key、helm 二进制下到 `ansible/files/offline`。
- `prefetch-images.sh` 用 skopeo 把 71 个镜像拉成 OCI archive，放到 `ansible/files/images`。
- `push-images.sh` 公网只上传一次到 seed worker，其余节点从 VPC 内网 HTTP `:8899` 拉取，再 `ctr images import`。
- 时机是 `01` 之后、`02` 之前；Cilium 在 `02` 里就要用镜像，晚了就省不掉公网拉取。
```
WSL/控制机 --公网一次--> seed worker（1 台 worker）
seed worker 起 HTTP :8899
  ├─ 另外 2 台 worker --VPC 内网--> 拉全部 71 个 archive
  ├─ 3 台 master      --VPC 内网--> 只拉 cilium* 镜像
  └─ seed 自己最后导入全部 71 个
每台节点：ctr images import --index-name "<原始ref>"
最后逐节点按 ref 校验
```
本质就是：**把公网依赖前移到控制机，镜像单点上传、VPC 内扩散，节点不各自去 GitHub/ghcr.io 拉。**

## 8. 从 terraform apply 到全部组件就绪

### 8.1 整体顺序

1. `terraform apply`：创建 VPC、vSwitch、安全组、ECS、EIP、内网/公网 CLB、RAM 角色，并渲染 `ansible/inventory/hosts.ini`。
2. `00-preflight.yml`：检查 inventory 分组、`apiserver_endpoint` 是否存在。
3. `01-provision-nodes.yml`：所有节点按 `common → containerd → kubernetes` 装基础系统、容器运行时和 kubelet/kubeadm/kubectl。
4. `push-images.sh`
5. `02-bootstrap-kubeadm.yml`：
   - master1 执行 `kubeadm init`，跳过 `addon/kube-proxy`（由 Cilium 替换）；
   - 安装 Helm、Cilium；
   - 其余 master 以 control-plane 身份 join；
   - worker join；
   - 等所有节点 `Ready`；
   - 给控制面打 `NoSchedule` 污点；
   - 配置 etcd 每小时备份。
6. `03-install-bootstrap.yml`（只在 master1 执行）：
   - 创建命名空间；
   - `local-path` → 阿里云 CSI → metrics-server → KEDA → Chaos Mesh；
   - cert-manager → sealed-secrets；
   - Istio → Harbor → Tekton → ArgoCD；
   - 最后把 Harbor 内部 CA 分发到所有节点 containerd，并重启 containerd。
7. 手工安装中间件和可观测栈：
   - MySQL、Redis、Kafka、MinIO；MinIO 依赖 cert-manager 先创建 `minio-ca`；
   - kube-prometheus-stack → Prometheus 的 ServiceMonitor/PrometheusRule → Tempo（依赖 MinIO）→ Loki → OTel Collector → Grafana → kafka-exporter。
8. ArgoCD 接管：
   - `apps-micro-bl` 同步业务 Helm chart；
   - 业务 Pod 全部 Ready 后，入口开始正常转发。

前置 Secret 必须提前创建：`micro-bl-credentials`、`mysql-credentials`、`redis-credentials`、`minio-credentials`、`harbor-credentials`、`harbor-pull`、`grafana-admin`、`tempo-s3`。缺一个，对应组件就会停在 `CreateContainerConfigError` / `ImagePullBackOff`。

### 8.2 Pod 内部顺序

按依赖排，不是严格的启动先后：

1. **控制面静态 Pod**：etcd → kube-apiserver → kube-controller-manager / kube-scheduler。
2. **Cilium**：operator + agent 先起来；CNI 就绪后，CoreDNS 才能拿到 IP 并 Ready。
3. **节点 Ready**：kubelet + Cilium 都正常，节点才从 `NotReady` 变成 `Ready`。
4. **存储与基础指标**：local-path provisioner、CSI controller/node、metrics-server。
5. **平台 CRD/控制器**：KEDA、Chaos Mesh、cert-manager、sealed-secrets。
6. **入口**：istiod、istio-ingressgateway。
7. **平台服务**：Harbor、Tekton、ArgoCD。
8. **中间件**：MySQL、Redis、Kafka、MinIO。
9. **可观测**：Prometheus Operator → Prometheus/Alertmanager → Tempo/Loki → OTel Collector → Grafana。
10. **业务**：user/video/interaction/web、worker-counters/transcode；`/ready` 通过后，Ingress/Gateway 才开始转发。

关键依赖，顺序反了就会卡：

- 没有 Cilium，CoreDNS 一直 Pending，节点一直 NotReady。
- 没有 metrics-server，KEDA 的 CPU 触发器拿不到指标。
- 没有 KEDA CRD，apps chart 里的 ScaledObject 同步失败。
- 没有 cert-manager，Harbor、MinIO、MySQL/Redis/Kafka 的证书都出不来。
- 没有 sealed-secrets，SealedSecret 不会变成 Secret。
- 没有 Istio CRD，Gateway/VirtualService 同步失败。
- 没有 Harbor，业务镜像拉不下来。
- 没有 MinIO，Tempo 起不来。
- 没有中间件，业务 `/ready` 失败，Pod 不会进 Ready。

---

## 集群的网络策略

### 如果要写 NetworkPolicy，要写哪些

按主体拆成一张表，入站和出站分开写：

| 主体 | 入站策略 | 出站策略 |
|---|---|---|
| `micro-bl`（命名空间，`podSelector: {}`） | 默认拒绝；只放行本表列出的来源和端口 | 默认拒绝；只放行本表列出的目标和端口 |
| `micro-bl` 全部 Pod（基线） | `observability/prometheus` → `15090`；kubelet 探针不受限制，不写 | `kube-system/kube-dns` → `53 UDP/TCP`；`istio-system/istiod` → `15012` |
| `istio-system/istio-ingressgateway` | 暂不限制（`istio-system` 后面单独做） | `micro-bl/user` → `8081`；`video` → `8082`；`interaction` → `8083`；`web` → `80` |
| `micro-bl/user` | `istio-ingressgateway` → `8081`；`video`、`interaction` → `9081` | `video` → `9082`；`mysql.middleware` → `3306`；`redis.middleware` → `6379/26379`；`minio.middleware` → `9000`；`otel-collector.observability` → `4317` |
| `micro-bl/video` | `istio-ingressgateway` → `8082`；`user`、`interaction` → `9082` | `user` → `9081`；`interaction` → `9083`；`mysql.middleware` → `3306`；`redis.middleware` → `6379/26379`；`kafka.middleware` → `9092`；`minio.middleware` → `9000`；`otel-collector.observability` → `4317` |
| `micro-bl/interaction` | `istio-ingressgateway` → `8083`；`video` → `9083` | `user` → `9081`；`video` → `9082`；`mysql.middleware` → `3306`；`redis.middleware` → `6379/26379`；`kafka.middleware` → `9092`；`otel-collector.observability` → `4317` |
| `micro-bl/web` | `istio-ingressgateway` → `80` | 无业务出站（只保留基线 DNS/istiod） |
| `micro-bl/worker-counters` | 无业务入站（探针除外） | `mysql.middleware` → `3306`；`redis.middleware` → `6379/26379`；`kafka.middleware` → `9092`；`otel-collector.observability` → `4317` |
| `micro-bl/worker-transcode` | 无业务入站（探针除外） | `mysql.middleware` → `3306`；`kafka.middleware` → `9092`；`minio.middleware` → `9000`；`otel-collector.observability` → `4317` |
| `middleware`（后续单独做） | 按上面各服务出站列里指向 `middleware` 的端口反向放行；`observability/prometheus` → MySQL `9104`、Redis `9121`、Kafka `http-metrics`、MinIO `9000`；`observability/tempo` → MinIO `9000`；`observability/kafka-exporter`、`platform-system/keda-operator` → Kafka `9092`；`istio-system/istio-ingressgateway` → MinIO `9000` | 内部互访（Kafka/Redis）；`kube-dns` → `53` |

有几样东西不用写：同一节点 kubelet 发起探针（liveness/readiness）访问，**绕过 NetworkPolicy 的 Ingress 校验**；业务 Pod 没有挂 ServiceAccount token，也不需要访问 kube-apiserver，**所以也不需要特意写一个这样的规则**；`kubectl port-forward` 走的是 apiserver 和 kubelet，**不经过NetworkPolicy**。

下面拿 video 举一个例子，ingress 只开网关的 8082 和同级 gRPC 的 9082，egress 只开它真正依赖的东西：

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: video
  namespace: micro-bl
spec:
  podSelector:
    matchLabels:
      app: video
  policyTypes: [Ingress, Egress]
  ingress:
    - from:                      # 南北向：只允许网关进 8082
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: istio-system
          podSelector:
            matchLabels:
              istio: ingressgateway
      ports:
        - protocol: TCP
          port: 8082
    - from:                      # 东西向：只允许同级服务进 9082
        - podSelector:
            matchLabels:
              app: user
        - podSelector:
            matchLabels:
              app: interaction
      ports:
        - protocol: TCP
          port: 9082
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: user
      ports:
        - protocol: TCP
          port: 9081
    - to:
        - podSelector:
            matchLabels:
              app: interaction
      ports:
        - protocol: TCP
          port: 9083
    - to:                        # video 用到的四个中间件端口
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: middleware
      ports:
        - protocol: TCP
          port: 3306
        - protocol: TCP
          port: 6379
        - protocol: TCP
          port: 26379
        - protocol: TCP
          port: 9092
        - protocol: TCP
          port: 9000
    - to:                        # OTLP 上报
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: observability
          podSelector:
            matchLabels:
              app.kubernetes.io/name: otel-collector
      ports:
        - protocol: TCP
          port: 4317
```

### Cilium 的其他配置

现在 values 里最关键的配置是 `kubeProxyReplacement: true`。它让 eBPF 接管 ClusterIP、NodePort 和 LoadBalancer 的转发，配套 kubeadm 跳过 `addon/kube-proxy`，所以集群里根本没有 kube-proxy。Cilium 起来之前 `10.96.0.1:443` 是不可用的，所以必须显式配 `k8sServiceHost`，当前指向统一入口 EIP 的 6443；这个地址和 inventory 里的 `apiserver_endpoint` 是同一份，EIP 在 destroy/apply 之后会变，变了就要同步改，否则 Cilium agent 起不来，集群也起不来。

IPAM 用的是 Kubernetes 模式，PodCIDR 由 controller-manager 分配，`10.244.0.0/16`，每个节点一个 `/24`。它不是 VPC 原生，Pod IP 不能在 VPC 路由表里直接路由，走 Cilium 默认的 VXLAN，MTU 在 1500 的网卡上实际是 1450。

Hubble 开了 relay 和 UI，但是指标没有接进 Prometheus，所以能人眼看流，不能对“策略拒绝数”做告警。资源上 agent 只配 requests 不配 limits，100m/256Mi，prod 拉到 200m/512Mi，原因是 agent 被 OOMKill 轻则新 Pod 起不来，重则节点上 Pod 网络中断，宁可让它挤占也不能让它被杀；operator 有 limits，因为它是控制面组件,只做IPAM，节点的加入和删除，清理没人引用的indentity。

### 跨节点 Pod 通信选型

目前跨节点 Pod 通信采用的是 Cilium 默认的 VXLAN overlay：PodCIDR 是 `10.244.0.0/16`，每个节点一个 `/24`，Pod 的 MTU 是 1450，跨节点流量封装在 VXLAN 里走节点网络。这个方案不改 VPC 路由表，Pod IP 不需要在 VPC 内可路由，集群可以整体迁移。

| 选型维度 | 倾向 |
|---|---|
| 云环境 | 阿里云托管 K8s（ACK）通常优先 Terway ENI，Pod 直接用 VPC 地址；自建或多云环境更倾向 Cilium overlay，可移植性好 |
| 规模和流量 | 节点/Pod 规模不大、东西向流量一般，overlay 够用；east-west 流量大、对延迟和吞吐敏感，如果是自建集群，一般采用BGP（有时还会混合VXLAN）,如果是云托管集群一般采用VPC原生CNI |
| IP 规划 | VPC 原生要预留足够的 VPC IP、vSwitch 网段和 ENI 配额；IP 紧张时 overlay 更省地址 |
| 安全和合规 | 需要 Pod IP 直接进安全组、网络审计、固定源 IP，ENI 模式更顺；overlay 则要额外考虑 WireGuard/IPsec 加密和 NetworkPolicy |

---

## Istio

### 1. 入口链路和资源分工

外网请求进来是四层转发加七层终止：浏览器或 Cloudflare → 公网 CLB `443/TCP` → 节点 `30443`（NodePort）→ Cilium → `istio-ingress` Pod → Gateway 监听器 → VirtualService 路由 → Service/Pod。公网 CLB 只做 TCP 透传，不解 TLS、不看 Host，TLS 在 Istio Gateway 终止。

`istio-ingress` 不是 CRD，是 Helm release 的名字（Deployment + Service）；`Gateway` 是配置这份 Envoy 的 CR，通过 label `istio: ingressgateway` 选中它。资源分工如下：

| 资源 | 管什么 |
|---|---|
| `istio-ingress`（Deployment/Service） | Envoy 数据面；Service 暴露 NodePort 30080/30443 |
| `Gateway` | 监听端口、Host、TLS 终止和证书 |
| `VirtualService` | 路由匹配、超时、重试、重定向 |
| `DestinationRule` | 连接池、熔断、负载均衡、TLS 发起 |
| `EnvoyFilter` | 直接补 Envoy 配置 |
| `PeerAuthentication` | 网格 mTLS 模式 |
| `AuthorizationPolicy` | L4/L7 授权（Istio RBAC） |

### 2. Gateway / VirtualService / DestinationRule 的现有策略

Gateway 管入口，VirtualService 管路由，DestinationRule 管出口行为，三者别混。

- **Gateway**：`micro-bl-gateway` 在 istio-system，HTTP 80 和 HTTPS 443 两个 server；443 用 `SIMPLE` + `credentialName: temporary-demo-tls`，Host 是 `temporary-demo.xyz` 和 `*.temporary-demo.xyz`。Gateway 在命名空间istio-system、VS在命名空间 micro-bl(只所以放在业务命名空间，因为路由匹配，超时，重试这些属于业务侧策略)，VS 的 `gateways` 必须写 `istio-system/micro-bl-gateway`，短名会找不到。
- **VirtualService**：`hosts` 必须和 Gateway 的 hosts 对得上，否则返回 404 Not Found；`/` 路由匹配必须放最后，否则流量全走`/`,`/api/v1/user`这些匹配全部失效。超时默认 30s，上传单独 1800s；重试只加在 GET，`attempts: 2`、`perTryTimeout: 5s`，POST/上传/点赞不重试——非幂等。`perTryTimeout × (attempts+1)` 要小于外层 `timeout`，否则重试没机会发生。
- **DestinationRule**：四份 DR 都配了 `connectionPool` 和 `outlierDetection`。连续 5 次 5xx 摘除实例 30s，最多摘 50%；HTTP 连接池按服务调 `maxConnections`、`http1MaxPendingRequests`、`http2MaxRequests`。Envoy 只看 HTTP 状态码，项目业务失败返回 200+业务码，所以熔断和重试只对系统错误（5xx）生效，这是设计对齐，不是漏配。
- **灰度**：业务 Pod 只有一个`version`，所以没有使用。

### 3. 限流策略局限及改进
**现状**

现在只有入口网关一层：`EnvoyFilter` 在 `istio: ingressgateway` 的 HTTP connection manager 上挂 `local_ratelimit`，每个网关 Pod 令牌桶 200 token/s、桶容量 200，所有路由共用一个桶；超限返回 429，超限的请求头会被带上 `x-local-rate-limit: true`。总限额等于网关副本数乘 200。

**该网关限流的局限性**

- 管理网关pod的HPA会根据CPU的使用率进行扩缩容,这使得限流的大小并不确定
- 粒度粗：读接口、写接口、上传、媒体、静态资源共用一个 200 的桶，一处的RPS大会影响其他正常的服务。
- 不认身份：没有进行用户级别的限流。

**下面是从上到下完整的限流策略**：  

#### 1. CDN / WAF：先挡恶意和攻击流量

**WAF 是什么**

WAF（Web Application Firewall）是七层 HTTP/HTTPS 防火墙，通常以反向代理形态串在客户端和源站之间，解析请求行、Header、Body、Cookie 和参数，用签名、规则和行为分析拦截 SQL 注入、XSS、命令执行、路径穿越、恶意扫描、CC 攻击、爬虫和已知漏洞利用。

安全组看 IP、端口；WAF 看 HTTP 内容；API 网关偏路由、认证和限流，WAF 偏安全防护。

**怎么获得 WAF**

- 云 WAF：Cloudflare、阿里云 WAF、AWS WAF + CloudFront/ALB、腾讯云 WAF。接入一般是 DNS CNAME 或把 CLB/ALB 配成源站
- 自建：ModSecurity/OWASP CRS + Nginx/Envoy，放在 Istio Gateway 前面。规则可控，但规则维护、性能、升级都要自己扛。
- 本项目：Cloudflare 已经在用，开它的 WAF 和安全规则最省事；或者用阿里云 WAF 以 CNAME 接在 CLB 前面。

`CMAME`：可以理解为域名的别名，api.example.com CNAME xxx.waf-cloud.com。意思是访问 `api.example.com` 时，实际先跳到 WAF 提供的地址。WAF 检查通过后，需要知道请求该转发到哪里，这个地址就是**源站**。所以生产上为了避免被攻击者知道ip从而WAF被攻击绕开，搭配WAF后，一般都会这样做：   
- 源站安全组只允许 WAF 回源 IP 段访问；
- 关闭源站直接公网入口；
- WAF配置域名证书和回源协议。用户通过HTTPS访问到WAF,因为WAF收到的 TLS 请求里，SNI里面是 `api.example.com`，所以 WAF 必须使用 `api.example.com` 的证书来完成 HTTPS 握手。WAF 自己的 `waf-cloud.com` 域名只是WAF厂商的接入域名，不需要HTTPS证书。

**和 CDN 怎么配合**

CDN 负责缓存和分发，把静态资源、图片、媒体放到边缘，减少回源带宽和延迟，如果命中CDN缓存，就不需要再->WAF->源站了。

```text
客户端 → CDN（静态命中直接返回）→ WAF（检查动态请求）→ 源站
```

静态/媒体不压源站，动态 API（需要查询数据库、鉴权、计算等） 先过 WAF，再到源站；WAF/CDN 还能将真实客户端 IP写到请求头的XFF中，但源站要配置只信任它们追加的 XFF。

#### 2. 生产级网关限流
全局限流是指通过统一的限流服务，对多个网关实例、多个业务接口或不同用户的请求进行集中管控，避免单个用户、租户或业务接口流量过大，导致后端服务过载。

与本地限流不同，本地限流通常由每个 Envoy Gateway 实例独立维护计数器，而全局限流通过 Rate Limit Service 和共享存储（如 Redis）维护统一的限流状态，实现多个 Gateway 实例之间的额度共享。

```
                   Client
                      |
                      v
              Istio Ingress Gateway
              +-------------------+
              |      Envoy        |
              |                   |
              | HTTP Filter Chain |
              |  +--------------+ |
              |  | Rate Limit   | |
              |  | Filter       | |
              |  +--------------+ |
              +--------+----------+
                       |
                gRPC 调用 RLS
                       |
                       v
              Rate Limit Service
                       |
                       v
                    Redis
                       |
                 限流判断
                       |
                +------+------+
                |             |
             未超限          超限
                |             |
                v             v
          返回 OK       返回 OVER_LIMIT
                |             |
                v             v
          Envoy 转发       Envoy 返回
          至 Backend       HTTP 429
```
**整个过程**：  
1. 创建路由与限流配置

运维人员在 Kubernetes 中创建 VirtualService（VS）和 EnvoyFilter（EF）等配置资源。
- VS：定义请求的 Host、Path、路由匹配条件及后端转发目标。
- EF：用于修改 Istio 生成的 Envoy 配置，例如在 HTTP Filter Chain 中插入 Global Rate Limit Filter，并配置 RLS 的 gRPC 地址、超时和异常处理策略。
- 限流规则：在 RLS 的配置文件或对应的策略管理系统中定义，例如某 API 每秒 1000 次、单用户每秒 50 次、单租户每秒 500 次。
需要注意：Istio 官方示例中，全局限流 Filter 和 Route 级限流动作也可以分别通过 EnvoyFilter 配置，不一定完全依赖 VS 提供限流规则。
Istio+1


2. Istiod 生成并下发 Envoy 配置

Istiod 监听 Kubernetes 中的 Istio 配置资源，根据 VS、EF 等配置生成对应的 Envoy 路由、Filter Chain 以及限流相关配置。

随后 Istiod 通过 xDS 协议向 Istio Ingress Gateway 中的 Envoy 下发配置，使 Envoy 获得请求路由规则、限流 Filter 配置以及 RLS 的服务连接信息。

3. 客户端请求进入网关

客户端携带 HTTP 请求访问业务 API，例如：
```HTTP
GET /api/orders HTTP/1.1
Host: api.example.com
Authorization: Bearer <JWT>
```
请求首先到达 Istio Ingress Gateway，由 Gateway 中的 Envoy 接收。

Envoy 根据 Listener、Filter Chain 和 HTTP Connection Manager 配置处理请求，并进入 HTTP Filter Chain。

4. Envoy 匹配请求路由及限流规则

Envoy 根据 VS 生成的路由配置匹配请求的 Host、Path 等信息，确定请求对应的 Virtual Host 和 Route。

随后，Envoy 根据该 Route 上配置的 Rate Limit Actions，确定需要执行的限流策略。

例如：
- /api/orders 对应订单 API 限流规则。
- 不同用户请求根据用户 ID 生成用户级限流维度。
- 不同租户请求根据租户 ID 生成租户级限流维度。
5. Envoy 生成 Descriptor

Envoy 根据 Route 上的限流 Action 提取请求中的相关信息，生成 Descriptor（限流描述符）。

Descriptor 是一组用于标识限流对象的 Key-Value 信息，例如：
```text
domain: api-ratelimit

descriptor:
  - key: API
    value: /api/orders

  - key: USER
    value: user_1001

  - key: TENANT
    value: tenant_A

```
它用于告诉 RLS：当前请求属于哪个 API、用户或租户，需要检查哪些限流规则。

注意：用户 ID、租户 ID 通常需要从可信的认证结果或经过验证的请求信息中获取，不能直接信任客户端随意传入的 Header。

6. Envoy 调用 RLS

当请求匹配限流规则后，Envoy 中的 Global Rate Limit Filter 通过 gRPC 向独立的 Rate Limit Service 发送限流请求。

请求中携带对应的限流 Domain 和 Descriptor。

RLS 是一个独立的限流决策服务，负责接收 Envoy 的限流请求、匹配限流策略、维护或查询共享限流状态，并向 Envoy 返回限流决策。

它本身并不是 Envoy Filter，也不是 Redis，而是连接 Envoy 限流过滤器与共享限流状态的服务组件。

7. RLS 匹配限流策略并更新共享状态

RLS 根据收到的 Domain 和 Descriptor，匹配预先配置的限流策略。

例如：
限流维度	限流策略
API	/api/orders 每秒 1000 次
用户	单用户每秒 50 次
租户	单租户每秒 500 次
RLS 根据限流算法，通过 Redis 等共享存储维护或更新限流计数和额度状态，并判断当前请求是否超出限额。

由于多个 Envoy Gateway 实例共享同一套 RLS 和限流状态，因此不同 Gateway 实例收到的请求可以统一计算额度，而不是各自独立计数。

例如两个 Gateway Pod 接收到同一个用户的请求时，RLS 可以对该用户进行统一的额度判断。
Docs+1

8. RLS 返回限流决策

RLS 完成判断后，通过 gRPC 将结果返回给 Envoy。

主要结果包括：
- OK：当前请求未超限，允许继续处理。
- OVER_LIMIT：当前请求超过限额，需要拒绝。
Envoy 根据 RLS 返回的结果执行后续操作。

9. Envoy 执行限流结果

当 RLS 返回 OK 时，Envoy 继续执行后续 HTTP Filter，并根据 VS 配置将请求转发到对应的 Backend Service。

当 RLS 返回 OVER_LIMIT 时，Envoy 直接终止请求处理并返回 HTTP 429 Too Many Requests，不再将该请求转发到后端业务服务。

这样可以在请求进入业务服务之前进行流量控制，减少过载流量对后端资源的消耗。
GitHub+1

10. 异常处理与监控

生产环境中还需要考虑 RLS 或 Redis 出现故障时的处理方式。

Envoy 的 failure_mode_deny 配置用于控制调用限流服务失败时的处理行为：
- false：限流服务调用失败时倾向于放行请求，优先保障业务可用性。
- true：限流服务调用失败时拒绝请求，优先保障限流策略不被绕过。
需要注意，failure_mode_deny 主要控制 Envoy 调用限流服务发生错误时的处理，并不意味着 Redis 的所有故障都能被 Envoy 直接感知或由该参数独立解决。

此外，还需要通过 Prometheus、Grafana 等监控限流请求数量、429 响应比例、RLS 请求延迟、错误率和 Redis 状态，及时发现限流系统自身的性能瓶颈或故障。
Istio+1

#### 3. Kubernetes 后端：保护服务和依赖

限的是 Pod 并发、连接数、DB/Redis/Kafka 连接和下游压力。做法是 HPA/KEDA 扩缩容、requests/limits、`maxReplicas` 上限、`DestinationRule.connectionPool`、熔断、应用线程池/信号量、Kafka lag 和消费并发、DB 连接池上限。

本项目：HTTP 服务 HPA 2→6，worker 按 Kafka lag 扩到分区数；上传/转码是重操作，应用层要限制并发（比如每 Pod 同时处理 N 个上传），避免 CPU、内存、DB 被打满；KEDA 的 `maxReplicas` 不要超过 Kafka 分区数。

#### 4. 业务代码限流：按用户和动作做配额

限的是用户/租户/业务动作，比如登录尝试、发评论、点赞、上传、关注。做法是在 Gin 中间件里用 Redis 计数器/令牌桶，key 用 `ratelimit:{action}:{userID}`，Lua 脚本保证原子，TTL 按窗口设置；超过返回 429，或按项目约定返回 200+业务码。

### 4. 外部服务访问

南北向：外部客户端 → 公网 CLB `443/TCP` → 节点 `30443` → Cilium → `istio-ingress` → Gateway → VS → Service。CLB 只做 TCP，不解 TLS、不看 Host；证书、SNI、Host 路由都在 Gateway/VS。媒体链路走同一个 Gateway：`media.temporary-demo.xyz` 由单独的 VirtualService 转发到 `minio.middleware:9000`，Gateway 到 MinIO 这一段用 DestinationRule 发起 TLS（MinIO 在网格外，应用层单向 TLS）。

东西向出站：默认 `outboundTrafficPolicy.mode: ALLOW_ANY`，sidecar 对没有注册的外部目标直接放行，不做身份校验。生产一般改 `REGISTRY_ONLY`，用 `ServiceEntry` 把外部依赖显式登记，配合 DestinationRule 做 TLS 发起；要固定出口 IP 再加 Egress Gateway（本项目没有用，节点出网走 NAT Gateway）。`middleware` 虽然在集群内，但没注入 sidecar，sidecar 到它的流量是明文转发，加密靠应用层单向 TLS，授权靠 Cilium NetworkPolicy，不靠 AuthorizationPolicy。

ServiceEntry 的最小形态：

```yaml
apiVersion: networking.istio.io/v1beta1
kind: ServiceEntry
metadata:
  name: external-api
  namespace: micro-bl
spec:
  hosts: ["api.example.com"]
  ports:
    - number: 443
      name: https
      protocol: TLS
  location: MESH_EXTERNAL
  resolution: DNS
```

### 5. 证书
| 用途 | 签发 | 证书 | 消费 |
|---|---|---|---|
| 南北向入口 | Let's Encrypt + Cloudflare DNS-01 | `*.temporary-demo.xyz`，90 天 | Secret `temporary-demo-tls`（istio-system），Gateway `credentialName`，`SIMPLE` |
| 网格内 mTLS | cert-manager `micro-bl-ca` 根 → `istio-ca` 中间 CA（1 年） | 每个工作负载一张 SVID，默认 24h 轮换 | `cacerts` Secret → istiod 签发 → SDS 推给 Envoy |

内部 CA 的链路是：cert-manager 先签 `istio-ca`（中间 CA），`istio-cacerts-sync` CronJob 把 `tls.crt/tls.key/ca.crt` 翻译成 `cacerts` 的 `ca-cert.pem`、`ca-key.pem`、`root-cert.pem`、`cert-chain.pem`，istiod 用中间 CA 给 sidecar 和 gateway 签 SVID；根证书只做信任锚，不进证书链。CA 变了 CronJob 会重启 istiod，工作负载不用重启。入口网关自己的服务端证书来自 `credentialName` 指向的 Secret，它作为客户端访问业务时的证书来自 istiod 签的 SVID，两个不是一回事。

本项目Gateway采取http自动重定向到https的策略，证书用 DNS-01 签发，不依赖 80 端口做 HTTP-01，所以重定向不会影响续期。

**SNI 多证书**：一个 443 端口可以挂多个 HTTPS server，每个 server 用不同的 `hosts` 和 `credentialName`，Envoy 按 SNI 选证书；现在一张 `*.temporary-demo.xyz` 通配符覆盖了主站和 media，够用。以后有第二个域名或租户，就再加一个 server 和 Secret（Secret 必须在网关所在命名空间），不需要多开端口。要端到端 TLS、网关不解密，就用 `PASSTHROUGH`。

### 6. AuthorizationPolicy
现在的状态：一条 AuthorizationPolicy 都没有，用户认证还是业务 JWT 在做；业务 Pod 全部共用 `micro-bl-app` 这个 ServiceAccount，principal 完全一样，所以即使写 AP 也区分不了 user/video/interaction，只能做到“命名空间”粒度。要按服务限制调用关系，得先给每个服务拆独立 SA。

一个最小例子：在 micro-bl 里只允许入口网关访问，其他一律拒绝。

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-ingress-gateway
  namespace: micro-bl
spec:
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/istio-system/sa/istio-ingress
```

这条没有 `selector`，对 micro-bl 所有注入 sidecar 的 Pod 生效；只有网关 SA 能进，其余全拒。网关的 SA 是 Helm release `istio-ingress` 建的 `istio-ingress`，principal 就是上面这个。

如果拆了每服务独立 SA，可以再加服务间规则，例如只允许 user 和 interaction 调 video 的 gRPC：

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: video-allow-callers
  namespace: micro-bl
spec:
  selector:
    matchLabels:
      app: video
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - cluster.local/ns/micro-bl/sa/user
              - cluster.local/ns/micro-bl/sa/interaction
              - cluster.local/ns/istio-system/sa/istio-ingress
      to:
        - operation:
            ports: ["9082", "8082"]
```
没有拆 SA 之前，这条规则里的 `sa/user`、`sa/interaction` 不存在，写了也不会命中；先把 `serviceAccountName` 按服务拆开，再上规则。

## CICD

整体链路一条线：

```text
GitHub push main
  → GitHub Webhook（NodePort 30081）
  → Tekton EventListener + Trigger
  → PipelineRun：clone → 后端门禁 → 前端门禁 → 构建 5 个镜像 → 推 Harbor → update-gitops
  → 把新镜像 tag（commit SHA）写回 Codeup 的 manifest 仓库
  → ArgoCD 发现 Git 变更，渲染 Helm/Kustomize
  → 同步到集群，Deployment 滚动更新，kubelet 从 Harbor 拉镜像
```

集群里没有 GitHub Actions，GitHub 只负责发一次 push 事件；测试、编译、镜像构建、回写 GitOps、部署全部在集群内闭环。

### 1. Dockerfile：镜像构建值得注意的点

#### server/Dockerfile

server 是一个多阶段、多 target 的 Dockerfile：`builder` 阶段用 `golang:1.26` 编译，`base` 阶段用 `alpine:3.21` 准备运行时底座，最后 `user`、`video`、`interaction`、`worker` 四个 target 各自产出独立镜像。

几个关键设计：

- **依赖层前置，源码层后置**：先 `COPY go.mod go.sum`，再 `go mod download`，最后才 `COPY . .`。改业务代码不会让依赖层失效，依赖下载结果留在镜像层里，可以被 BuildKit 的 registry cache 导出和复用。
- **一次编译四个二进制，四个 target 分别 COPY**：`builder` 阶段一个 `RUN` 把 `cmd/user`、`cmd/video`、`cmd/interaction`、`cmd/worker` 都编译到 `/out`，四个 target 只从 builder 拷贝自己的二进制和 `configs`。这样不用维护四份几乎一样的 Dockerfile，也不会把 Go 工具链、源码、其他服务的二进制带进最终镜像。注意这是“设计意图”；实际能不能省掉重复编译，取决于 registry cache 是否命中。
- **为什么 `go mod download` 不用 `--mount=type=cache`**：cache mount 的内容不会随 registry cache 导出，换节点、换流水线就等于没有缓存；所以依赖必须落进镜像层，让 `mode=max` 的 registry cache 把它带走。编译阶段只给 `go-build` 挂了 cache mount，编译中间产物不落层，避免把 registry cache 撑得过大；也不能挂 `/go/pkg/mod`，否则 cache mount 会遮住上一层已经下载好的模块，导致 `go build` 重新下载依赖。
- **编译参数**：`CGO_ENABLED=0` 产出静态二进制，适合 alpine 这种没有 glibc 的运行时；`-trimpath` 去掉构建机绝对路径，panic 堆栈不泄露本地目录；`-ldflags="-s -w"` 去掉符号表和调试信息，减小二进制体积。
- **运行时底座共用，层数少**：`base` 阶段一个 `RUN` 串联 `apk add ca-certificates tzdata`、建组、建用户、建日志目录和 `chown`，既减少层数，也避免残留 apk 索引缓存（`--no-cache`）。
- **非 root 运行**：镜像里创建 UID/GID 10001 的 `app` 用户，所有 target 都 `USER 10001:10001`；K8s 侧再配 `runAsNonRoot: true`，形成双重约束。容器里不保留默认 root 用户，进程被攻破也拿不到 root。
- **每个服务镜像只带运行需要的东西**：最终镜像只有 alpine 运行时、CA 证书、时区、`configs`、一个二进制、一个 `ENTRYPOINT`；没有 Go 编译器、源码、测试文件。这是多阶段构建最直接的好处：builder 阶段的所有层都不会进入最终镜像。
- **worker 单独装 ffmpeg**：worker 需要 ffmpeg 转码和截帧，其他服务不需要，所以只有 `worker` target 安装 ffmpeg，并且先把 apk 源从 `dl-cdn.alpinelinux.org` 换成 `mirrors.aliyun.com`。默认源在国内拉 111 个包要几小时，换源后才能在超时内完成。
- **`EXPOSE` 只是声明**：8081/9081 这些端口只是元数据，真正暴露给 K8s 的是 Service 和容器端口；`ENTRYPOINT` 直接启动二进制，不再通过 entrypoint 脚本二次分发，容器主进程就是业务进程，能正确接收 SIGTERM。
- **`build context` 是 `server/` 而不是仓库根**：配合 `server/.dockerignore` 排除 `.env`、`node_modules`、`*.exe`、`*.mp4`、`logs/`，构建上下文更小，也不会把本地密钥、日志、测试视频带进镜像。

可以继续改进的点：基础镜像 tag 目前是浮动的（`golang:1.26`、`alpine:3.21`），生产建议按 digest 钉住，保证每次构建可复现；四个 target 在一条流水线里分别构建时，只有缓存命中才真正复用 builder 阶段，这部分在后面的流水线耗时分析里展开。

#### web/Dockerfile

web 也是多阶段：`node:22-alpine` 负责构建，`nginx:alpine` 负责托管静态资源。

- **依赖层和源码层分开**：先 `COPY package*.json`，再 `npm ci --registry=https://registry.npmmirror.com`（安装依赖），最后 `COPY . .` 和 `npm run build`。改页面代码不会让 `npm ci` 这一层失效；`npm ci` 严格按 lockfile（记录依赖版本的文件） 安装，不会改 lock 文件，比 `npm install` 更适合 CI 和可复现构建。
- **npm 源换国内镜像**：npmmirror 是阿里云维护的完整镜像，避免官方源在国内构建时卡住。
- **最终镜像只留 dist 和 nginx.conf**：`COPY --from=build /app/dist` 和 `nginx.conf`，不带 node_modules、源码、Vite、TypeScript，最终镜像只有 nginx 加静态文件，层数只有基础上加两层。
- **`.dockerignore` 排除 `node_modules`、`dist`、`.git`**：避免把本机旧的 `node_modules` 和构建产物 COPY 进构建上下文，既慢又可能污染镜像。

可改进点：`nginx:alpine` 默认以 root 启动 master 进程，生产可以配非 root；基础镜像同样建议按 digest 钉住；构建只跑 `npm ci` 一次，不要让 CI 和镜像构建各跑一遍。

### 2. Tekton：从 webhook 到镜像推送

#### 触发链路

EventListener 监听 GitHub push：

```yaml
apiVersion: triggers.tekton.dev/v1beta1
kind: EventListener
metadata:
  name: github-listener
  namespace: platform-system
spec:
  serviceAccountName: tekton-triggers-sa
  triggers:
    - name: github-push
      interceptors:
        - ref:
            name: github
          params:
            - name: secretRef
              value:
                secretName: github-webhook-secret
                secretKey: secretToken
            - name: eventTypes
              value: ["push"]
        - ref:
            name: cel
          params:
            - name: filter
              value: "body.ref == 'refs/heads/main'"
      bindings:
        - ref: github-push
      template:
        ref: build-app
```

链路分三段：

1. **GitHub webhook**：Payload URL 填 `http://<统一入口 EIP（内网CLB上绑定的）>:30081`，Content-Type 用 `application/json`，Secret 填随机生成的 `secretToken`。这个token分别在github和集群secret里面保存，GitHub 每次发 push 事件时，用这个 Secret 对请求体计算 HMAC-SHA256，把结果放进请求头`X-Hub-Signature-256` 。集群校验github发的push请求是否合法。
2. **Interceptor 校验**：`github` interceptor 先用 shared secret 验 `X-Hub-Signature-256`（HMAC），签名不对直接 401；然后只接 `push` 事件；CEL 再限制只放 `refs/heads/main`，功能分支的 push 不触发镜像构建。
3. **TriggerBinding + TriggerTemplate**：Binding 把 `repo-url`、`revision`、`branch` 映射成 Pipeline 参数；Template 用这些参数生成 PipelineRun。

#### PipelineRun 阶段

`build-app` Pipeline 把一次构建拆成 9 个 Task，TriggerTemplate 渲染出的 PipelineRun 用 `runAfter` 把它们串成一条链：`clone → backend-ci → frontend-ci → build-user → build-video → build-interaction → build-worker → build-web → update-gitops`。几个值得注意的点：

**为什么全部串行，不并行**：source workspace 使用 ReadWriteOnce（RWO） 类型的 PVC，通过 volumeClaimTemplate 动态申请 2Gi 存储卷。RWO 允许单个节点以读写方式挂载卷，但不保证多个节点能够同时挂载同一卷。

当多个 TaskRun 并行执行时，其 Pod 可能被调度到不同节点，导致同一 PVC 出现跨节点挂载冲突，部分 Pod 可能长时间停留在 ContainerCreating 状态，影响流水线的稳定性。

因此，当前采用串行执行策略，以牺牲一定的流水线执行效率为代价，换取不同节点调度拓扑下更稳定的卷挂载行为。为适应串行执行带来的耗时增加，同时避免 Tekton 默认 1 小时超时导致任务提前终止，在 TriggerTemplate 中将超时配置调整为 pipeline: 2h、tasks: 30m。

需要注意，串行执行是当前存储配置下的稳定性保障方案，并非 Tekton 本身不支持并行。如果后续改用支持多节点并发访问的存储方案，或为并行任务提供独立 workspace PVC，则可以重新评估并行执行策略。

**Pod 身份、安全上下文和两个 workspace**：PipelineRun 用 Tekton v1 的 `taskRunTemplate.serviceAccountName` 指定 TaskRun Pod 的身份，这里绑的是 `tekton-build`，它没有任何 Role 且 `automountServiceAccountToken: false`。`podTemplate` 里设置 `fsGroup: 1000` 和 `fsGroupChangePolicy: OnRootMismatch`，是因为 BuildKit 以 UID 1000 运行，`source`、`gitops`、`buildkit-state` 等卷需要组可写，否则写构建状态或仓库会报 `Permission denied`。这里的 `fsGroup` 是 Pod 级设置，作用于这个 PipelineRun 创建的所有 TaskRun Pod：Kubelet 挂载支持属组管理的卷（PVC、emptyDir、Secret 等）时，会把卷根目录的属组改成 1000 并加上组 `rwx`；`OnRootMismatch` 表示只有发现根目录属组不是 1000 时才执行这次调整，避免每次启动都递归遍历整个卷。它只改卷的属组和组权限，不改文件所有者，也不会让进程以 UID 1000 运行——进程的 UID/GID 仍由各 step 的 `runAsUser`/`runAsGroup` 决定（如 build step 是 `1000:1000`，git-clone 是 `65532:1000`）。两个 workspace 分工如下：

- `source`：RWO PVC（2Gi），跨 Task 共享。clone 把业务仓库 `micro-bl` 检出到 workspace 根目录，里面是 `server/`（Go 源码）和 `web/`（前端源码、）；`backend-ci` 在 `$(workspaces.source.path)/server` 下跑 `go vet/build/test`，`frontend-ci` 在 `web/` 下跑 `npm ci/lint/build`，五个构建 Task 分别以 `server` 或 `web` 作为 BuildKit 构建上下文。2Gi 只装源码。
- `gitops`：emptyDir，只在 `update-gitops` 的 clone、update、push 三个 step 之间共享。clone 在 workspace 根目录生成 `askpass.sh`（给clone和push操作的访问凭据，里面只引用secret带来的环境变量）和 `repo/`（浅克隆的 Codeup manifest 仓库，含 `.git` 与 `apps/micro-bl/values-prod.yaml` 等清单）；update 用 `yq -i` 改的就是 `repo/apps/micro-bl/values-prod.yaml` 里的 `images.tag`/`images.pullPolicy`；push 在 `repo/` 里以 `tekton-ci[bot]` 身份 commit 并推送。任务结束随 Pod 删除，manifest 仓库不留在持久卷里。

生产版本不再需要单独的 `image` emptyDir：`build-scan-push` 的 build step 直接用 BuildKit 的 `--output type=image,name=$(params.image),push=true` 推 Harbor，没有 `image.tar` 落盘，也没有单独的 push step。

```yaml
# TriggerTemplate 渲染出的 PipelineRun（节选）
apiVersion: tekton.dev/v1
kind: PipelineRun
metadata:
  generateName: build-app-
spec:
  pipelineRef:
    name: build-app
  taskRunTemplate:
    serviceAccountName: tekton-build
    podTemplate:
      securityContext:
        fsGroup: 1000
        fsGroupChangePolicy: OnRootMismatch
  timeouts:
    pipeline: "2h"
    tasks: "30m"
  params:
    - name: repo-url
      value: $(tt.params.repo-url)
    - name: revision
      value: $(tt.params.revision)
    - name: tag
      value: $(tt.params.revision)        # tag 直接用 commit SHA
    - name: image-registry
      value: $(tt.params.image-registry)
    - name: infra-repo-url
      value: $(tt.params.infra-repo-url)
    - name: infra-branch
      value: main
    - name: infra-values-file
      value: $(tt.params.infra-values-file)  # 默认 apps/micro-bl/values-prod.yaml
  workspaces:
    - name: source
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 2Gi
    - name: gitops
      emptyDir: {}
```

**镜像 tag 用 commit SHA**：TriggerBinding 把 GitHub push payload 的 `body.after` 映射为 `revision`，TriggerTemplate 又把它同时传给 `tag`，所以镜像名形如 `120.55.117.70:30003/micro-bl/micro-bl-user:<commit-sha>`。不可变 tag 让回滚精确到某次提交，也不会出现同一 tag 被覆盖后节点上旧缓存还在的问题。`image-registry`、`infra-repo-url`、`infra-values-file` 这类环境相关值集中放在 TriggerTemplate 的默认值里，不散落在 TriggerBinding。另外 TriggerBinding 里的 `repo-url` 写死成 `https://ghfast.top/https://github.com/phx3334/micro-bl.git`，因为节点直连 github.com 会在 TLS 读取阶段被中断；webhook 事件本身仍由 GitHub 直发，换代理只改这一行。

**构建 Task 的缓存与 TLS**：`build-scan-push` 的 build step 使用 `moby/buildkit:v0.35.0-rootless`，`securityContext` 里的 `runAsUser: 1000`、`seccompProfile`/`appArmorProfile: Unconfined` 是 `--oci-worker-no-process-sandbox` 的硬性前提，不能省略。四个 Go 镜像共用 `cache-ref: .../buildcache-go:main`，`mode=max` 会把 `builder` 阶段 `go mod download` 的层也导回 Harbor，第一个镜像构建完成后后面三个直接命中缓存；`build-web` 单独用 `buildcache-web:main`，因为 npm 依赖层和 Go 层互不相干。`go mod download` 的产物必须落进镜像层，才能被 registry cache 带走。Harbor 证书由 cert-manager 内部 CA 签发，BuildKit 挂 `harbor-tls` 里的 `ca.crt`；BuildKit 取 registry cache token 和直接推送镜像时都走 Go 默认根证书池，所以还要把系统 CA 和内部 CA 合并后用 `SSL_CERT_FILE` 指过去，只配 `buildkitd.toml` 的 `ca` 会报 `x509: certificate signed by unknown authority`。build 最后用 `buildctl-daemonless.sh build ... --output type=image,name=$(params.image),push=true` 直接推送 Harbor，推送凭据来自挂载到 `/home/user/.docker/config.json` 的 `harbor-push`

**门禁在构建之前**：`backend-ci` 依次执行 `go vet ./...`、`go build ./...`、`go test ./...`，`frontend-ci` 执行 `npm ci`、`npm run lint`、`npm run build`，任一失败后续 Task 不会启动，镜像也就不会进 Harbor。因为 Tekton step 以非 root 运行，`go build` 读工作目录中的.git文件时，由于`go build`的执行用户与clone step中的UID 65534不同，会报 `dubious ownership`。触发构建失败，所以`-buildvcs=false`让它不要读.git文件了，tag作为commit标识足够。 

**最后一步：把新 tag 写回 GitOps 仓库**：`update-gitops` 是 Tekton 和 ArgoCD 的衔接点，它只改 manifest 仓库里的一个文件 `apps/micro-bl/values-prod.yaml`，把 `images.tag` 改成这次构建的 commit SHA

```yaml
# cicd/tekton/tasks/update-gitops.yaml 的 update step（节选）
- name: update
  image: mikefarah/yq:4.44.3
  workingDir: $(workspaces.gitops.path)/repo
  env:
    - name: TAG
      value: $(params.tag)
  script: |
    #!/bin/sh
    set -eu
    f="$(params.values-file)"      # 默认 apps/micro-bl/values-prod.yaml
    yq -i '.images.tag = strenv(TAG) | .images.pullPolicy = "IfNotPresent"' "$f"
    # 写后自检：images 段缺失或结构漂移时当场失败，坏 values 不进仓库
    yq -e '.images.tag == strenv(TAG)' "$f" >/dev/null
```

```yaml
# push step（节选）
- name: push
  image: alpine/git:2.45.2
  workingDir: $(workspaces.gitops.path)/repo
  env:
    - name: GITOPS_USERNAME
      valueFrom:
        secretKeyRef: { name: gitops-token, key: username }
    - name: GITOPS_TOKEN
      valueFrom:
        secretKeyRef: { name: gitops-token, key: token }
  script: |
    #!/usr/bin/env sh
    set -eu
    export GIT_ASKPASS="$(workspaces.gitops.path)/askpass.sh"
    export GIT_TERMINAL_PROMPT=0
    if git diff --quiet -- "$(params.values-file)"; then exit 0; fi
    git add "$(params.values-file)"
    git commit -q -m "chore(ci): bump images.tag to $(params.tag) [skip ci]"
    until git push -q origin "HEAD:$(params.infra-branch)"; do
      git pull -q --rebase origin "$(params.infra-branch)"
    done
```

推送成功后，Codeup 上 manifest 仓库的 `main` 分支多了一个提交，ArgoCD 下一次 reconcile 就会看到这个变更，把 `apps-micro-bl` 标记为 OutOfSync 并自动同步；具体怎么渲染、怎么滚动更新见下一节 ArgoCD。

### 总结tekton流程

1. **GitHub push main**：开发者把代码 push 到 `main`，GitHub 用共享密钥对请求体计算 HMAC-SHA256 放进 `X-Hub-Signature-256`，向 `http://120.55.117.70:30081` 发 webhook。
2. **EventListener 接收并校验**：`github-listener`（SA 为 `tekton-triggers-sa`）收到请求后，先由 `github` interceptor 校验签名、只接受 `push` 事件，再由 CEL 过滤 `body.ref == 'refs/heads/main'`；校验不过的请求直接拒绝，不生成 PipelineRun。
3. **TriggerBinding 提取参数**：`github-push` Binding 把 webhook payload 映射成参数：`revision = body.after`（本次 push 的 commit SHA）、`branch = body.ref`、`repo-url` 固定为 ghfast 代理地址。
4. **TriggerTemplate 渲染 PipelineRun**：`build-app` Template 用 Binding 的参数加上自己的默认值（`image-registry`、`infra-repo-url`、`infra-values-file`）生成一个 `build-app-xxxxx` PipelineRun：身份用 `tekton-build`、`fsGroup: 1000`、超时 `pipeline: 2h / tasks: 30m`；创建 `source`（2Gi RWO PVC）和 `gitops`（emptyDir）两个 workspace；
5. **clone**：`git-clone` 按 `revision` 把业务仓库浅克隆进 `source` workspace，后续 Task 都从这块卷读源码。
6. **backend-ci**：在 `source/server` 下依次执行 `go vet ./...`、`go build ./...`、`go test ./...`，设置 `GOFLAGS=-buildvcs=false` 避免 git 属主校验导致失败。
7. **frontend-ci**：在 `source/web` 下依次执行 `npm ci`、`npm run lint`、`npm run build`。
8. **构建 5 个镜像**：`build-user` → `build-video` → `build-interaction` → `build-worker` → `build-web` 依次执行 `build-scan-push`：
   - 前四个以 `server` 为上下文、分别传 `target=user/video/interaction/worker`，共用 `buildcache-go:main` 缓存；
   - 最后一个以 `web` 为上下文、`target` 为空，用 `buildcache-web:main` 缓存；
   - 每个 Task 内 build step 用 rootless BuildKit 构建并用 `--output type=image,push=true` 直接推送到 Harbor 的 `120.55.117.70:30003/micro-bl/micro-bl-<component>:<commit-sha>`，不再经过 `image.tar` 和 skopeo。
9. **update-gitops 回写 GitOps 仓库**：clone 用 `gitops-token`浅克隆 Codeup 的 manifest 仓库到 `gitops` workspace 的 `repo/`；update step 用 `yq -i` 把 `apps/micro-bl/values-prod.yaml` 的 `images.tag` 改成这次 commit SHA；push step 以 `tekton-ci[bot]` 身份提交 `chore(ci): bump images.tag to <sha> [skip ci]`，被拒绝时 rebase 重试最多 3 次。
10. **ArgoCD 接管部署**：Codeup `main` 多了一个提交，ArgoCD 在 `timeout.reconciliation: 180s` 内轮询发现变更，用 Helm 渲染 `apps/micro-bl`（叠加 `values-prod.yaml`），标记 `OutOfSync` 后自动同步；Deployment 镜像字段变化触发滚动更新，新 Pod 用 `harbor-pull` 从 Harbor 拉新镜像并通过 `/ready` 后接入流量。

### 当前流水线构建的不足

- **并行度被 RWO PVC 锁死**：`build-video/interaction/worker/web` 之间没有真实依赖，`backend-ci` 和 `frontend-ci` 也没有依赖，只因为共享 `source` 这块 RWO 卷才被迫串行。改一行前端代码也要等 4 个 Go 镜像（4个go镜像也是串行）构建完，总时长等于所有阶段之和。
- **构建阶段重复执行**：四个 Go 镜像分别触发一次 `build-scan-push`，每次都要重新进入 `builder` 阶段、解析构建上下文并导入/导出 registry cache；`server/Dockerfile` 里明明一次 `RUN` 就编译了四个二进制，但拆成四个 TaskRun 后，门禁阶段已经跑过 `go build`/`npm ci`，镜像构建又各跑一遍，前后端依赖安装和编译做了两次。
- **触发粒度太粗**：任何一次 push 到 main 都全量构建 5 个镜像，没有按变更路径过滤；同分支连续 push 会并发起多个 PipelineRun，重复构建同一提交附近的代码，最后还要靠 `update-gitops` 的 rebase 重试兜底。
- **共享缓存 tag 不可靠**：四个 Go 镜像共用 `buildcache-go:main`、前端用 `buildcache-web:main`，这是可变 tag。两个 PipelineRun 并发时会互相覆盖缓存（后写完的覆盖先写完的），缓存命中率不稳定；
- **镜像拉取依赖公网**：Task step 用的 `golang:1.26`、`node:22-alpine`、`moby/buildkit`、`yq`、`alpine/git` 没有预热到节点或 Harbor，新节点首次跑流水线要先从 Docker Hub 拉一遍；构建里的 `apk`、`npm`、`go mod` 也走公网镜像源。
- **可观测性缺失**：TaskRun 的耗时、失败率、排队时间没有接入 Prometheus，也没有清理策略，历史 PipelineRun/TaskRun 会一直堆积在 etcd 里。

### 生产改进

- **并行执行 TaskRun**：最常用做法是把 `source` 换成支持 `ReadWriteMany` 的 StorageClass（NFS/CSI 共享盘），`accessModes` 改成 `["ReadWriteMany"]`，clone 一次后所有 Task 共享读；然后 Pipeline 的 DAG 改成真正并行：`backend-ci`/`frontend-ci` 只依赖 `clone`，四个 Go 镜像只依赖 `backend-ci`，`build-web` 只依赖 `frontend-ci`，`update-gitops` 依赖全部构建完成。
- **消除重复构建**：最常用做法是把四个 Go 镜像合并成一个 `build-go` Task，在同一个 Pod 里只启动一个 buildkitd，同一 daemon 上连续调用 `buildctl --opt target=user/video/interaction/worker` 构建四个 target，让 `builder` 阶段只执行和缓存一次；`build-web` 单独并行。门禁和镜像构建之间通过 workspace 传递产物（门禁产出 Go 二进制、`web/dist`，Dockerfile 只 `COPY` 产物）
- **细粒度触发与并发控制**：最常用做法是在 Trigger 侧解析本次 push 的 changed files，只给受影响的服务设置构建参数，Task 用 `when` 跳过不相关构建；PR 只跑门禁，合并 main 才构建并回写 manifest；同分支新 push 取消旧的 PipelineRun，避免重复构建和 `update-gitops` 写冲突。注意当前 chart 所有组件共用同一个 `images.tag`，要部分构建需先把 values 拆成按组件的 tag（如 `images.user.tag`、`images.web.tag`），`update-gitops` 只回写实际构建过的组件，否则未构建的服务会因新 tag 镜像不存在而 `ImagePullBackOff`。

**按路径过滤**：在 EventListener 的 CEL interceptor 里用 `overlays` 从 push payload 的 `commits[].added/modified/removed` 算出两个参数：

```yaml
# EventListener 的 cel interceptor
- ref:
    name: cel
  params:
    - name: filter
      value: "body.ref == 'refs/heads/main'"
    - name: overlays
      value: |
        - key: build-go
          expression: >-
            string(body.commits.exists(c,
              c.added.exists(f, f.startsWith('server/')) ||
              c.modified.exists(f, f.startsWith('server/')) ||
              c.removed.exists(f, f.startsWith('server/'))))
        - key: build-web
          expression: >-
            string(body.commits.exists(c,
              c.added.exists(f, f.startsWith('web/')) ||
              c.modified.exists(f, f.startsWith('web/')) ||
              c.removed.exists(f, f.startsWith('web/'))))
```

```yaml
# TriggerBinding 把扩展字段映射成参数
params:
  - name: build-go
    value: $(extensions.build-go)
  - name: build-web
    value: $(extensions.build-web)
```

```yaml
# Pipeline 中按条件跳过不相关构建（build-go 是合并后的 Go 构建 Task）
- name: build-go
  taskRef: { name: build-go }
  when:
    - input: "$(params.build-go)"
      operator: in
      values: ["true"]

- name: build-web
  taskRef: { name: build-scan-push }
  when:
    - input: "$(params.build-web)"
      operator: in
      values: ["true"]
```

**按组件 tag 回写**：当前 chart 所有组件共用 `images.tag`，改成按组件 tag 后 `update-gitops` 才能只更新实际构建过的服务：

```yaml
# apps/micro-bl/values.yaml（改造后）
images:
  registry: 120.55.117.70:30003/micro-bl
  pullPolicy: IfNotPresent
  user: { tag: stable }
  video: { tag: stable }
  interaction: { tag: stable }
  worker: { tag: stable }
  web: { tag: stable }
```

```sh
# built-components 由 Trigger 根据 build-go/build-web 拼出，如 "user,video,interaction,worker"
for c in $(echo "$(params.built-components)" | tr ',' ' '); do
  yq -i ".images.${c}.tag = strenv(TAG)" "$f"
done
yq -i '.images.pullPolicy = "IfNotPresent"' "$f"
```

**PR 与 main 分流**：PR 用单独的 Trigger/Template，只生成 `clone → backend-ci → frontend-ci` 的 `pr-ci` PipelineRun，不构建镜像、不写 manifest：

```yaml
# 只接 pull_request 事件，只跑门禁
- name: github-pr
  interceptors:
    - ref: { name: github }
      params:
        - name: secretRef
          value: { secretName: github-webhook-secret, secretKey: secretToken }
        - name: eventTypes
          value: ["pull_request"]
    - ref: { name: cel }
      params:
        - name: filter
          value: "body.action in ['opened', 'synchronize', 'reopened']"
  bindings:
    - ref: github-pr      # revision = body.pull_request.head.sha
  template:
    ref: pr-ci
```

**同分支并发控制**：给 PipelineRun 打分支 label，新触发时取消同分支仍在 Running 的旧 PipelineRun（可在自定义 webhook/controller 里做，或在 Pipeline 开头加一个 `cancel-previous` Task，需要给对应 SA 增加 `list/patch pipelineruns` 权限）：

```yaml
# TriggerTemplate 里给 PipelineRun 打标签
metadata:
  generateName: build-app-
  labels:
    app.kubernetes.io/part-of: micro-bl
    micro-bl/ref: main
```

```sh
# 取消同分支旧的 Running PipelineRun（current 为本次新建的名称）
for pr in $(kubectl -n platform-system get pipelinerun \
  -l app.kubernetes.io/part-of=micro-bl,micro-bl/ref=main \
  -o jsonpath='{range .items[?(@.status.phase=="Running")]}{.metadata.name}{"\n"}{end}'); do
  [ "$pr" = "$current" ] && continue
  kubectl -n platform-system patch "pipelinerun/$pr" --type=merge \
    -p '{"spec":{"status":"Cancelled"}}'
done
```
- **解决缓存tag问题**：
```sh
# 依赖缓存 tag：只跟依赖清单和 Dockerfile 变化，业务代码变更不会改它
GO_DEPS_KEY=$(cat server/go.mod server/go.sum server/Dockerfile | sha256sum | cut -c1-16)
WEB_DEPS_KEY=$(catweb/package-lock.json web/Dockerfile | sha256sum | cut -c1-16)
```
| 维度 | 固定 tag `buildcache-go:main` | 按依赖内容生成 tag |
|---|---|---|
| 并发构建 | 所有构建都写同一个 tag，后完成的覆盖先完成的，缓存命中不稳定 | 依赖或 Dockerfile 不同就写不同 tag，互不覆盖 |
| 依赖升级 | 新依赖缓存直接覆盖旧 tag，旧依赖缓存丢失 | 自动生成新 tag，旧依赖 tag 仍保留 |
| 回滚 | 回滚到旧依赖时缓存可能已被覆盖，需要重新下载 | 旧依赖 tag 还在，可直接命中 |
| 命中稳定性 | 是否命中取决于最后一次是谁写的 | 依赖没变就稳定命中同一 tag |
| 可排查性 | tag 里看不出对应哪套依赖 | tag 就是依赖指纹，能对应到具体依赖版本 |

- **解决镜像拉取依赖公网**：把 Task step 用的工具镜像（`golang:1.26`、`node:22-alpine`、`moby/buildkit`、`yq`、`alpine/git`）提前同步到 Harbor，Task 里的 `image` 改成 Harbor 地址，由 `imagePullSecrets: harbor-push` 拉取，构建内部 `apk`、`npm`、`go mod` 继续使用国内镜像源（Alpine 换阿里云、npm 用 npmmirror、`GOPROXY=goproxy.cn`），基础镜像层也可以通过 registry cache 预热。

- **Git 仓库与 webhook**：生产上 Git 仓库和 ArgoCD 一般都在内网，不能让公网 Git 直接回调集群。做法是给 ArgoCD server 配内网域名（如 `argocd.internal.example.com`）+ TLS Ingress，Git 仓库 webhook 填 `https://argocd.internal.example.com/api/webhook`，Ingress/防火墙只放行 Git 服务器 IP，并配置 webhook secret 校验；如果 Git 是 SaaS 或跨 VPC，可以通过反向代理/专线把 webhook 转发到内网 ArgoCD，同时保留 `timeout.reconciliation` 轮询兜底。不要用 NodePort + `server.insecure` 暴露 webhook。

- **解决可观测性缺失**：Tekton controller 默认在 `tekton-pipelines` 命名空间暴露 `9090/metrics`，在 `observability/prometheus/manifests/` 加 `PodMonitor` 抓取 controller（`namespaceSelector` 放开 `tekton-pipelines`），`kubectl apply -k` 后到 Prometheus `/targets` 确认 `up=1`；在 Grafana 配面板展示 PipelineRun 构建次数、P95 耗时、失败率（如 controller 的 `pipelinerun_count`、`pipelinerun_duration_seconds` 系列指标），并配置失败/耗时告警；历史 PipelineRun/TaskRun（大量残留的元数据）用定时 CronJob 按保留天数清理，避免 etcd 堆积。

### Tekton RBAC

**两个 ServiceAccount**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: tekton-triggers-sa
  namespace: platform-system
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: tekton-build
  namespace: platform-system
imagePullSecrets:
  - name: harbor-push
automountServiceAccountToken: false
```

- `tekton-triggers-sa` 给 EventListener sink 用（EventListener 的 `serviceAccountName`），它需要调 apiserver 创建 PipelineRun、监听 Trigger 资源
- `tekton-build` 给 TaskRun Pod 用（PipelineRun 的 `taskRunTemplate.serviceAccountName`），不绑定任何 Role，且 `automountServiceAccountToken: false`；它需要的凭据由 Task 按需挂载 Secret 卷（`harbor-push`、`harbor-tls` 的 `ca.crt`、`gitops-token`），Task step 只跑 git、buildctl、yq，不调 apiserver。

**`tekton-triggers-sa` 的 Role 和 RoleBinding**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: tekton-triggers-create-pipelinerun
  namespace: platform-system
rules:
  - apiGroups: ["tekton.dev"]
    resources: ["pipelineruns"]
    verbs: ["create", "get", "list", "watch"]
  - apiGroups: ["tekton.dev"]
    resources: ["pipelines", "tasks"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["github-webhook-secret"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: tekton-triggers-create-pipelinerun
  namespace: platform-system
subjects:
  - kind: ServiceAccount
    name: tekton-triggers-sa
    namespace: platform-system
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: tekton-triggers-create-pipelinerun
```

- `apiGroups: ["tekton.dev"]` 对应 Tekton Pipelines 的资源，`pipelineruns` 只给 `create/get/list/watch`，`pipelines`/`tasks` 只读，供 TriggerTemplate 渲染时读取；
- `apiGroups: [""]` 是核心组，`resourceNames: ["github-webhook-secret"]` 把 Secret 权限收窄到这一个对象，只允许 `get`，读不到 `gitops-token`、`harbor-push` 等凭据。

**Trigger 资源和集群级资源**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: tekton-triggers-eventlistener
  namespace: platform-system
rules:
  - apiGroups: ["triggers.tekton.dev"]
    resources: ["eventlisteners", "triggerbindings", "triggertemplates", "triggers", "interceptors"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: tekton-triggers-eventlistener
  namespace: platform-system
subjects:
  - kind: ServiceAccount
    name: tekton-triggers-sa
    namespace: platform-system
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: tekton-triggers-eventlistener
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: micro-bl-tekton-triggers-cluster
rules:
  - apiGroups: ["triggers.tekton.dev"]
    resources: ["clusterinterceptors"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: micro-bl-tekton-triggers-cluster
subjects:
  - kind: ServiceAccount
    name: tekton-triggers-sa
    namespace: platform-system
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: micro-bl-tekton-triggers-cluster
```

- `apiGroups: ["triggers.tekton.dev"]` 对应 Triggers 的资源；EventListener sink 启动时会对 `eventlisteners`、`triggerbindings`、`triggertemplates`、`triggers`、`interceptors` 开 informer 缓存，所以需要这些资源的 `get/list/watch`；
- `ClusterInterceptor` 是集群级资源，命名空间 Role 管不到，必须用 `ClusterRole` + `ClusterRoleBinding` 绑定给 `tekton-triggers-sa`；

### 3. ArgoCD：GitOps 持续部署

#### apps of apps
项目用的是 App of Apps：不把业务 Application 直接手工 apply，而是先 apply 一个根 Application，由它同步 `cicd/argocd/applications/prod` 目录，目录里的每个 YAML 就是一个子 Application，再由子 Application 去同步各自的清单。

根 Application 只在 bootstrap 时手工 apply 一次：

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root
  namespace: argocd
spec:
  project: micro-bl
  source:
    repoURL: https://0xkyoubit-cn-hangzhou.devops.aliyuncs.com/codeup/phx3334/micro-bl--manifest.git
    targetRevision: main
    path: cicd/argocd/applications/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - ApplyOutOfSyncOnly=true
```

`cicd/argocd/applications/prod` 下放业务子 Application：

```yaml
# apps-micro-bl.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: apps-micro-bl
  namespace: argocd
spec:
  project: micro-bl
  source:
    repoURL: https://0xkyoubit-cn-hangzhou.devops.aliyuncs.com/codeup/phx3334/micro-bl--manifest.git
    targetRevision: main
    path: apps/micro-bl
    helm:
      valueFiles:
        - values-prod.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: micro-bl
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ApplyOutOfSyncOnly=true
```

#### 同步和发布过程

一次代码发布在 GitOps 侧是“改一个 values 字段 → ArgoCD 发现 → 重新渲染 → 滚动更新”，具体过程：

1. **Tekton 回写 tag**：`update-gitops` 用 `yq` 改 manifest 仓库的 `apps/micro-bl/values-prod.yaml`，把 `images.tag` 从旧的 commit SHA 换成这次构建的 SHA。chart 模板没有任何改动，变的只有这一个文件：

```yaml
# apps/micro-bl/values-prod.yaml（回写后的变化）
images:
  tag: be018ee4a94cede785eac28bbb548bb6dfc54e13   # 上一次的 SHA → 本次构建的 SHA
  pullPolicy: IfNotPresent
```
2. **push 到 manifest 仓库**：提交信息是 `chore(ci): bump images.tag to <sha> [skip ci]`，推送到 Codeup 的 `main` 分支。
3. **ArgoCD 发现变更**：没有配 webhook，ArgoCD 靠轮询仓库，`timeout.reconciliation: 180s` 决定最慢多久发现一次新提交；发现后 repo-server 重新渲染：`apps-micro-bl` 用 Helm 渲染，`_helpers.tpl` 里的 `micro-bl.image` 按 `<registry>/micro-bl-<component>:<tag>` 拼出 5 个业务镜像的完整地址。
4. **对比并自动同步**：controller 把渲染结果和集群实时状态对比，发现 Deployment 的镜像变了就标记为 `OutOfSync`，因为开了 `automated`，直接 apply；`ApplyOutOfSyncOnly=true` 让没有变化的资源跳过，减少 API 调用；`prune: true` 会删掉 Git 里已经移除的资源。
5. **滚动更新**：Deployment 的 `image` 字段变化触发滚动更新，新 Pod 通过 `/ready` 探针后才接流量，kubelet 用 `micro-bl` 命名空间里的 `harbor-pull` Secret 从 Harbor 拉新镜像（tag 是 commit SHA，配合 `IfNotPresent` 不会误用节点上的旧镜像）。
6. **漂移纠正**：`selfHeal: true` 表示有人手工 `kubectl edit` 改了 ArgoCD 管理的资源，会被下一轮 reconcile 改回 Git 里的状态。所以调参要改 values 并提交，而不是直接改集群。（本项目中还有HPA/KEDA这些，会自动扩缩容，为避免冲突，都要用 ignoreDifferences 划出豁免区，否则 selfHeal 与对方控制器互相拉扯，Pod 反复重启。）

#### ArgoCD权限

ArgoCD 的权限分两层：

- **AppProject 白名单**：限制“能从哪个仓库拉、能同步到哪个命名空间、能创建哪些集群级资源”，当前 `micro-bl` 项目只允许 manifest 仓库、六个目标命名空间，以及 `Namespace`/`ClusterIssuer` 两类集群资源；
- **仓库凭据分离**：ArgoCD 只需要 manifest 仓库的只读凭据（`codeup-credentials`），写权限只给 Tekton 的 `gitops-token`，ArgoCD 不直接改 Git。

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: micro-bl
  namespace: argocd
spec:
  sourceRepos:
    - https://0xkyoubit-cn-hangzhou.devops.aliyuncs.com/codeup/phx3334/micro-bl--manifest.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: argocd
    - server: https://kubernetes.default.svc
      namespace: micro-bl
    - server: https://kubernetes.default.svc
      namespace: middleware
    - server: https://kubernetes.default.svc
      namespace: observability
    - server: https://kubernetes.default.svc
      namespace: platform-system
    - server: https://kubernetes.default.svc
      namespace: istio-system
  clusterResourceWhitelist:     #只允许application创建的集群资源
    - group: ""
      kind: Namespace          # 核心 API 组的 Namespace
    - group: cert-manager.io
      kind: ClusterIssuer     # cert-manager 的集群级签发者
```

#### 生产上 ArgoCD 最佳实践

先明确管理边界：当前项目 ArgoCD 只同步 `apps-micro-bl` 这一个业务 Helm chart，集群引导、Istio 控制面、Harbor、Tekton 平台、中间件和可观测栈都不归它管；生产上并不是“要么全交给 ArgoCD、要么都不用”，而是按组件属性分层：

| 组件类型 | 是否交给 ArgoCD | 原因 |
|---|---|---|
| 集群引导、CNI、ArgoCD 自身 | 不交给 | ArgoCD 启动前就要存在，存在先有鸡还是先有蛋的问题 |
| 无状态平台组件（cert-manager、Istio 配置、Tekton、可观测配置等） | 可以交给 | 声明式、无状态、适合 GitOps 和漂移检测 |
| 有状态组件（MySQL、Redis、Kafka、MinIO、Harbor） | 谨慎，通常单独 Application + 手动 sync/审批 | 数据面变更风险高，不适合无人值守自动同步 |
| 业务应用 | 交给 | 与 CI 回写镜像 tag 配合，形成完整发布闭环 |

如果要把平台组件也纳入 ArgoCD，需要同步扩大 AppProject 的 `sourceRepos`/`destinations`/`clusterResourceWhitelist`，并把平台和应用拆到不同 AppProject 或 ArgoCD 实例，避免权限和变更互相影响。

1. **Git 是唯一事实来源，CI 不直接操作集群**：业务仓库只负责代码，CI 只构建镜像并回写 manifest 仓库的镜像 tag，所有部署变更都通过 manifest 仓库提交；禁止手工 `kubectl edit` 已托管资源，调参改 values/overlay 后提交。
2. **仓库和权限隔离**：业务仓库与 manifest 仓库分开；平台团队、应用团队分别建 AppProject，各自限定 `sourceRepos`、`destinations`、`namespaceResourceWhitelist` 和 `clusterResourceWhitelist`
3. **App of Apps / ApplicationSet 分层管理**：应用数量少时用 App of Apps，应用多或需要按集群/环境批量生成时用 ApplicationSet；平台组件和业务组件分 Application，配 `sync-wave` 保证 CRD/operator/基础设施先于业务资源，`sync-wave` 只用于同步顺序，复杂流程交给 Job 或 hook。
4. **同步策略保守但可预期**：
   ```yaml
   syncPolicy:
     automated:
       prune: true
       selfHeal: true
     syncOptions:
       - ApplyOutOfSyncOnly=true     #只对状态是`OutOfSync` 的资源执行 apply，已经和 Git 一致的资源跳过，减少 API 调用和同步耗时；
       - CreateNamespace=true        #如果`destination.namespace` 指定的命名空间不存在，ArgoCD 自动创建它
       - PrunePropagationPolicy=foreground    #级联删除，当 Git 里删除了某个资源、ArgoCD 执行 prune 删除它时先删依赖它的子资源，等子资源删完再删它本身；
       - PruneLast=true             #把 prune 放到同步的最后阶段，适合“新旧资源替换”场景，避免先删旧的后新的还没起来造成中断。
   ```
5. **变更发现用 webhook + 轮询兜底**：生产上一般配置 Git 仓库 webhook 指向 ArgoCD 的 `/api/webhook`，push 后秒级触发 refresh，并配 secret 校验；同时保留 `timeout.reconciliation`作为轮询兜底，防止 webhook 丢失或 Git 服务无法回调时长期不同步。当前项目因为 Codeup 无法回调内网 ArgoCD，只用轮询也是合理的；如果 Git 服务能访问 ArgoCD 入口（TLS Ingress），再补 webhook。
6. **可观测性**：当前项目还没有把 ArgoCD 接入 Prometheus，`observability/prometheus/manifests/` 里没有 ArgoCD 的 `ServiceMonitor`/`PodMonitor`；ArgoCD 组件默认暴露的指标端点是 `argocd-application-controller:8082/metrics`、`argocd-server:8083/metrics`、`argocd-repo-server:8084/metrics`、`argocd-applicationset-controller:8080/metrics`。生产上应补对应的 ServiceMonitor/PodMonitor（`namespaceSelector` 放开 `argocd` 命名空间），在 Grafana 配同步状态、`OutOfSync`、同步失败、reconcile 耗时面板，并对持续 `OutOfSync` 或同步失败告警。

## 证书系统

项目里的证书分两套，互不共用：

| 类别 | 签发者 | 用途 | 有效期/续期 |
|---|---|---|---|
| 内部自建 CA | cert-manager 自签根 CA `micro-bl-ca` | Harbor、Istio mTLS、MySQL/Redis/Kafka/MinIO 单向 TLS、节点 containerd 信任 Harbor | 根 CA 10 年；叶子/中间 CA 1 年，到期前 30 天自动续期 |
| 外部证书 | Let's Encrypt（Cloudflare DNS-01） | Istio Gateway 443 的 `*.temporary-demo.xyz` 通配符证书 | 90 天，到期前 30 天自动续期 |

kubeadm 自己生成的 apiserver、etcd、kubelet通信相关的证书不归 cert-manager 管，这里只讨论业务、入口、镜像仓库和中间件用到的证书。

### 内部自建 CA：从 0 到各组件信任

整个内部证书体系只有一条信任链：**一个根 CA（micro-bl-ca）→ 各叶子证书 / Istio 中间 CA → 所有消费方只信任同一个根**。流程按安装顺序如下。

#### 1. 安装 cert-manager，准备自签引导 Issuer

cert-manager 装好后，Ansible 把 `infra/cert-manager/manifests` 里的清单一次性 apply 到集群。因为此时 Istio 还没装，`istio-system` 命名空间还不存在，所以清单里先建好这个命名空间；这样给 Istio 签发的中间 CA 证书（存成 `cacerts` Secret）就能在装 Istio 之前先准备好，等 istiod 启动时直接用它。

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned-bootstrap
spec:
  selfSigned: {}    #自签类型，发证书时直接用证书自己的私钥签名，解决了先有鸡还是先有蛋问题；
```

#### 2. 签发根 CA：micro-bl-ca

根 CA 用上面的自签 Issuer 签一次，之后所有证书都由它派生

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: micro-bl-ca
  namespace: cert-manager
spec:
  isCA: true
  commonName: micro-bl-internal-ca
  secretName: micro-bl-ca
  duration: 87600h      # 10 年
  renewBefore: 8760h    # 提前 1 年续期
  privateKey:
    algorithm: ECDSA
    size: 256
  usages: [cert sign, crl sign, digital signature]     #用途：允许用这张证书的私钥签发其他证书、允许签发证书吊销列表、允许用于数字签名
  issuerRef:
    name: selfsigned-bootstrap
    kind: ClusterIssuer
```

cert-manager 在 `cert-manager` 命名空间生成 Secret `micro-bl-ca`，里面是 `tls.crt`（根证书）、`tls.key`（根私钥）、`ca.crt`。再建一个引用它的 CA Issuer，后面所有证书的 `issuerRef` 都指向它：

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: micro-bl-ca-issuer
spec:
  ca:
    secretName: micro-bl-ca
```

#### 3. 分发根 CA：internal-ca-distributor

根证书是公开材料，但 K8s 的 Secret/ConfigMap 是命名空间级的，别的命名空间挂不到 `cert-manager` 里的 `micro-bl-ca`。所以有一个每 30 分钟跑一次的 CronJob `internal-ca-distributor`

- 从 `cert-manager` 读 Secret `micro-bl-ca` 的 `ca.crt`；
- 在 `micro-bl`、`middleware`、`observability` 三个命名空间各创建/更新 ConfigMap `internal-ca`，键是 `ca.crt`；
- 执行该Cronjob的SA只允许读 `micro-bl-ca`、只允许写这三个命名空间里名为 `internal-ca` 的 ConfigMap。

消费方都挂这个 ConfigMap，下面是部分举例：

| 消费方 | 使用方式 |
|---|---|
| `micro-bl` 业务 Pod | 挂到 `/certs/internal-ca.crt`，`APP_*_TLS_CA_FILE` 默认都指向它，连 MySQL/Redis/Kafka/MinIO |
| `observability` Tempo | 挂到 `/certs/internal-ca.crt`，`SSL_CERT_FILE` 指向它，走 https 连 MinIO |
| `observability` kafka-exporter | 挂到 `/certs/internal-ca.crt`，`--tls.ca-file` 指向它 |
| `observability` Prometheus | ServiceMonitor 的 `tlsConfig.ca.configMap` 引用 `internal-ca`（MinIO 抓取用） |

根 CA 10 年才轮换一次；CronJob 每 30 分钟对账一次，换根后下一次循环自动更新 ConfigMap，消费方重启后生效。

#### 4. Harbor：证书怎么和 kubelet、Tekton 对上

Harbor 的证书在 `platform-system` 命名空间，SAN 直接写统一入口 EIP，因为所有客户端都用 `120.55.117.70:30003` 访问它：

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: harbor-tls
  namespace: platform-system
spec:
  secretName: harbor-tls
  duration: 8760h
  renewBefore: 720h
  ipAddresses: [120.55.117.70]
  privateKey:
    algorithm: RSA
    size: 2048
    rotationPolicy: Always        #每次证书续期时 重新生成新的私钥 ，不复用旧私钥
  usages: [server auth, digital signature, key encipherment]    #server auth作为服务端证书，用于 TLS 服务端身份认证
  issuerRef:
    name: micro-bl-ca-issuer
    kind: ClusterIssuer
```

cert-manager 根据这个 `Certificate` 在 `platform-system` 命名空间生成 Secret `harbor-tls`，里面包含 `tls.crt`、`tls.key` 和 `ca.crt`（和根 CA 证书里面的ca.crt相同），后续有三处消费：

- **Harbor 自己**：Harbor chart 配置 `expose.tls.secret.secretName: harbor-tls`，Harbor 的 nginx 直接挂载这个 Secret 的 `tls.crt`、`tls.key` 提供 HTTPS；
- **节点 containerd**：Ansible 从 `harbor-tls` 读取 `ca.crt`，写到所有节点的 `/etc/containerd/certs.d/120.55.117.70:30003/ca.crt` 并重启 containerd；节点上的 containerd/kubelet 拉镜像因此可以拉取harbor的镜像
- **Tekton 的 BuildKit**：构建镜像的 BuildKit 运行在 TaskRun 的 build step 容器里。
  - **CA 挂载**：Task 定义 `harbor-ca` 卷，从 `harbor-tls` Secret 只取 `ca.crt` 挂到 `/certs/ca.crt`；
  - **/tmp/buildkitd.toml**：build step 脚本每次启动时用临时生成，从 `params.image` 截出 registry 地址，写入 `[registry."120.55.117.70:30003"] ca = ["/certs/ca.crt"]`，同时配 `[registry."docker.io"] mirrors` 加速站；再通过 `BUILDKITD_FLAGS="--config /tmp/buildkitd.toml ..."` 传给 `buildctl-daemonless.sh` 拉起的 buildkitd
  - **config.json**：提前用 `kubectl create secret docker-registry harbor-push` 创建的 Secret，里面是 Harbor robot 的用户认证；Task 把它的 `.dockerconfigjson` 挂到 `/home/user/.docker/config.json`，并设 `DOCKER_CONFIG=/home/user/.docker`，BuildKit 推业务镜像和读写缓存时用它认证 Harbor；
  - **SSL_CERT_FILE**：Go/OpenSSL 识别的环境变量，指定信任根证书文件路径。脚本执行 `cat /etc/ssl/certs/ca-certificates.crt /certs/ca.crt > /tmp/ca-bundle.crt` 并 `export SSL_CERT_FILE=/tmp/ca-bundle.crt`；
  - **合并两个 CA 的好处**：既信任 Harbor 内部 CA，又保留系统 CA（避免访问 docker.io 加速站时证书校验失败），两边都能正常走 TLS。

续期时 cert-manager 会更新 `harbor-tls` Secret，但 Harbor Pod 和节点 containerd 不会自动重新加载证书文件，需要滚动重启 Harbor。
#### 5. Istio：中间 CA 和 cacerts 同步
不自己分配CA的话，istiod会自己生成一套认证CA，用于网格内的mTLS，这样集群内部有2套CA体系，不好维护。   
cert-manager 签一张中间 CA，再由 istiod 用它给工作负载签 SVID。这样根 CA 私钥只留在 cert-manager 的 Secret 里，istiod 只拿到中间 CA 私钥；

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: istio-ca
  namespace: istio-system
spec:
  isCA: true
  commonName: istio-intermediate-ca   #CN,标识证书身份
  secretName: istio-ca
  duration: 8760h
  renewBefore: 720h
  privateKey:
    algorithm: ECDSA
    size: 256
    rotationPolicy: Always
  usages: [cert sign, crl sign, digital signature]
  issuerRef:
    name: micro-bl-ca-issuer
    kind: ClusterIssuer
```

istiod 读取的不是 `istio-ca`，而是 Istio 约定的Secret，四个键名固定为 `ca-cert.pem`（中间 CA 的证书）、`ca-key.pem`（中间 CA 的私钥）、`root-cert.pem`（根 CA 证书，也就是ca.crt）、`cert-chain.pem`（中间 CA 到根 CA 的证书链）。

之后 istiod 用这张中间 CA 给所有注入 sidecar 的 Pod 和 ingressgateway 签发 SVID（按 Istio 默认 TTL 24h 轮换），通过 SDS 推给 Envoy。`PeerAuthentication` 在 `istio-system` 设了 mesh 级 `STRICT`，所以 `micro-bl` 里注入 sidecar 的业务服务之间（HTTP/gRPC）全部走 mTLS；`middleware` 和 `observability` 没注入 sidecar，不受这条策略约束，它们和业务之间走的是下一节的**应用层单向 TLS**。入口网关 443 用的 `temporary-demo-tls` 是外部证书，和这套内部 CA 无关。

#### 6. 中间件：MySQL / Redis / Kafka / MinIO 单向 TLS

MySQL、Redis、Kafka、MinIO 的证书都由同一个 `ClusterIssuer micro-bl-ca-issuer` 签发，和 Istio 中间 CA 同属一条信任链，客户端只要信任根 CA `ca.crt` 即可。和 Istio 需要转换成 `cacerts` 四个固定文件名类似，对于Kafka/MinIO,这些证书也会按各 chart 的要求做转换/映射后使用，细节不一一赘述。根 CA 通过 `internal-ca` ConfigMap 分发到 `micro-bl`、`middleware`、`observability`，供业务 Pod、exporter 和 Prometheus、tempo使用。

证书 SAN 按“客户端实际连接的主机名”来配：既包含短名和 Service 名（`mysql`、`mysql.middleware`、`mysql.middleware.svc`、`mysql.middleware.svc.cluster.local`），也包含 exporter sidecar 连本机用的 `127.0.0.1`/`localhost`；MinIO 还额外加了统一入口 EIP `120.55.117.70`，供浏览器直链访问。SNI 是客户端握手时按连接主机名发出的，连接短名或完整域名时 SNI 会对应变化，连接 IP 时通常不带 SNI、直接按 IP SAN 校验。

Prometheus 抓取分两类：MySQL、Redis 由 bitnami chart 的 exporter sidecar暴露指标并自动生成 ServiceMonitor；Kafka 同时抓 chart 内置 JMX exporter 和独立的 `kafka-exporter`；MinIO 不用 exporter，直接抓服务端 9000 端口的 `/minio/v2/metrics/cluster`，ServiceMonitor 配 `scheme: https`、`tlsConfig.ca` 引用 `internal-ca`、`serverName: minio.middleware`。Tempo 则通过 S3 兼容接口连 MinIO（`minio.middleware:9000`），用 `tempo-s3` Secret 里的凭据和 `internal-ca` 校验 TLS，把 trace 数据写到 MinIO 的 bucket 里。

### 外部证书：Let's Encrypt 通配符

外部证书只用于域名入口，和内部 CA 完全独立。核心对象是一个 `Certificate`：

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: temporary-demo-wildcard
  namespace: istio-system
spec:
  secretName: temporary-demo-tls
  issuerRef:
    name: letsencrypt-cloudflare
    kind: ClusterIssuer
  dnsNames:
    - temporary-demo.xyz
    - "*.temporary-demo.xyz"
```

整个签发流程是：

1. `ClusterIssuer letsencrypt-cloudflare` 指向 Let's Encrypt 生产 ACME 目录，ACME 账户私钥保存在 `cert-manager` 命名空间的 `letsencrypt-cloudflare-account` Secret；
2. cert-manager 看到 `Certificate` 后创建 ACME 订单，通过 Cloudflare DNS-01 solver 调用 Cloudflare API，在 `_acme-challenge.temporary-demo.xyz` 下添加 TXT 验证记录；
3. Let's Encrypt 查询公网 DNS 看到 TXT 记录后完成验证，签发证书；
4. cert-manager 删除临时 TXT 记录，把证书写入 `istio-system` 的 `temporary-demo-tls` Secret（`tls.crt`/`tls.key`/`ca.crt`）；
5. Istio Gateway 的 443 server 配置 `mode: SIMPLE`、`credentialName: temporary-demo-tls`，因为 Gateway 和 Secret 都在 `istio-system`，ingressgateway 直接读取该 Secret 终结 TLS；`hosts` 写 `temporary-demo.xyz` 和 `*.temporary-demo.xyz`，通配符不覆盖顶级域所以 apex 单独列；
6. 自动续期：Let's Encrypt 证书默认 90 天，cert-manager 在到期前约 30 天自动重新走一遍“加 TXT → 验证 → 删 TXT”，更新 Secret，Gateway 通过 SDS 感知新证书，不需要手工换证书或重启。

Cloudflare API Token 存在 `cert-manager` 命名空间的 Secret `cloudflare-api-token`（键 `api-token`），权限只给 Zone → DNS → Edit、作用域限定 `temporary-demo.xyz`。它只在 DNS-01 验证时被 cert-manager 用来增删 TXT 记录

为什么用 Cloudflare 而不是阿里云 DNS：

- 这个域名的 DNS 和 CDN 本来就托管在 Cloudflare，Cloudflare 是权威 DNS，改 TXT 直接生效；
- cert-manager 内置了 Cloudflare DNS-01 solver，不需要额外 webhook；阿里云 DNS 通常要额外部署 webhook solver 并配置 RAM AccessKey；
- Cloudflare 免费套餐就带 CDN 代理，国内阿里云 CDN 涉及 ICP 备案和域名接入流程，课程实验用 Cloudflare 更省事。

**cloudflare如何作为CDN**：

域名 `temporary-demo.xyz` 托管在 Cloudflare，Cloudflare 同时是权威 DNS 和 CDN 边缘代理，靠 DNS 记录的“橙云/灰云”开关区分是否走代理：

```text
浏览器
  │ ① DNS 查询 temporary-demo.xyz → 返回 Cloudflare 边缘节点 IP（不是源站 IP）
  │ ② TLS 握手：用 Cloudflare 边缘证书（浏览器看到的是 Cloudflare 的证书）
  ▼
Cloudflare 边缘节点（缓存静态资源、WAF/DDoS、限流）
  │ ③ 未命中缓存 → 回源
  ▼
公网 SLB micro-bl-public:443（TCP 透传）
  → 6 台节点:30443 → Cilium → istio-ingressgateway
  → Gateway 用 *.temporary-demo.xyz 通配证书终结 TLS
  → VirtualService → user / video / interaction / web Service
```
- **橙云（Proxied）**：DNS 返回 Cloudflare 边缘 IP，流量先到 Cloudflare 再到源站。站点和 API 的域名走橙云，浏览器与 Cloudflare 之间用 Cloudflare 边缘证书，Cloudflare 回源时校验源站的 Let's Encrypt 通配符证书，所以 SSL/TLS 模式要用 Full (strict)；用 Flexible 的话 Cloudflare 到源站这一段是明文，源站证书也白配了。
- **回源 IP 放行**：安全组必须放行 Cloudflare 官方 IPv4 段。生产上更进一步：源站 443/30443 只允许 Cloudflare 回源段访问，源站 IP 不暴露，避免绕过 CDN/WAF 直接打源站。
- **灰云（DNS only）**：DNS 直接返回公网 SLB 的 IP，不经过 Cloudflare 边缘，没有 CDN 缓存和 WAF，浏览器直接和源站 Gateway 校验证书；
- **媒体不走 CDN**：`media.temporary-demo.xyz` 不开橙云缓存，视频/封面/头像请求直接回源 MinIO。视频文件大、耗回源带宽，Cloudflare 非 Enterprise 套餐不允许缓存视频类内容。

**目前的缓存策略**

仓库里没有配置 Cloudflare Cache Rules，全部按 Cloudflare 默认缓存行为加源站响应头执行：

| 资源 | 是否缓存 | 理由 |
|---|---|---|
| `/assets/*.js`、`/assets/*.css`（公共组件等，如视频卡片） | 缓存 | 文件名带内容哈希，nginx 对 `/assets/` 配了 `expires 1y`，Cloudflare 按 `Cache-Control: max-age=31536000`（HTTP 响应头，用来告诉浏览器和 CDN，这个资源可以缓存一年） 缓存在边缘；文件内容一变，CDN自动回源重新缓存|
| `/favicon.svg`、`/images/avatar-default.jpg` | 缓存 | 来自 `public/` 的静态文件，nginx 没配长 TTL，但 Cloudflare 按默认扩展名规则缓存 |
| `/index.html`| 不缓存 | Cloudflare 默认不缓存 HTML，nginx 还配了 `expires -1`（`no-cache`），保证发版后立刻拿到新的入口页和新的哈希资源引用 |

- **只缓存匿名可共享的 GET 响应**：热门榜单、公开视频列表这类允许短延迟的只读接口，可以单独加 Cache Rules：只匹配GET,TTL 设短（如 30~60 秒），源站返回 `Cache-Control: public, max-age=30`
- **收敛缓存 Key**：Cloudflare 默认按完整 URL缓存，例如`https://api.example.com/list?type=hot&utm_source=wechat`、`https://api.example.com/list?type=hot&utm_source=douyin`会被当作2个key,生成2份缓存，但事实上只需要聚合成`https://api.example.com/list?type=hot`。

## 可观测性系统

三条数据流加一条告警流：

```text
业务的4个进程 ──OTLP gRPC 4317──▶ otel-collector──traces──▶ Tempo ──S3──▶ MinIO(tempo-prod)
   │                                   │
   │                                   └──metrics /metrics:8889──▶ Prometheus ──▶ Grafana
   │
   └── stdout JSON ──▶ otel-collector-agent(DaemonSet, filelog) ──push──▶ Loki ──▶ Grafana

中间件 exporter / Istio sidecar / cert-manager / K8s 组件 ──ServiceMonitor/PodMonitor 抓取──▶ Prometheus
Prometheus ──▶ Alertmanager ──▶ dingtalk-webhook ──▶ 钉钉机器人
```

### 组件分工

| 组件 | 形态 | 职责 | 关键配置 |
|---|---|---|---|
| `otel-collector`（Gateway模式） | Deployment，1 副本（`tail_sampling`有状态，不能直接加副本） |接收四个业务进程上传的traces 和 metrics，`spanmetrics`派生 RED 指标,`tail_sampling`进行尾采策略 | `otel/opentelemetry-collector-contrib:0.121.0`镜像；OTLP gRPC 4317 接收上报，traces 拆双管道：metrics 分支不采样派生 RED、sampled 分支尾采后推 Tempo；派生指标经 8889 暴露给 Prometheus 抓取，exemplar 开启（指标点带 trace_id）; |
| `otel-collector-agent` | DaemonSet（只落 worker节点） | filelog采集节点日志，解析 zap JSON 后推 Loki |将节点本机的目录挂载给容器，作为日志落盘的位置，filelog作为日志采集器，配置日志采集策略；`/var/lib/otelcol/file_storage`存日志采集进度的位点，防止pod重启后无法进行断点续采 |
| Prometheus | 通过kube-prometheus-stack安装Prometheus的所有组件 | 抓取各种指标、告警规则 | `exemplar-storage` |
| Alertmanager | kube-prometheus-stack里面包含这个组件 | 告警分组、路由 | 默认 `dingtalk`，告警 1h 重复一次 |
| `dingtalk-webhook` | Deployment | 把 Alertmanager 载荷转成钉钉格式并加签 | 使用`prometheus-webhook-dingtalk:v2.1.0`这个社区开源镜像 |
| Tempo | Deployment + Service | 存 trace，S3 后端指向 MinIO | `grafana/tempo:2.6.1`，数据保留14天，暴露HTTP端口3200供grafana查询 |
| Loki | Deployment + Service | 接收 agent HTTP 推送的日志，按低基数 label（`level`/`container`）建 TSDB 索引，日志正文留在 chunk 里靠全文检索；索引按天切分，chunks + index 全部落 PVC `/var/loki`，超期数据由 compactor 删除 | `grafana/loki:3.3.2`镜像，数据保留14天，暴露HTTP端口3100供grafana查询 |
| Grafana | Deployment + Service | 统一看板入口，数据源和看板全部 provisioning | `grafana/grafana:11.3.0`镜像 |

### 指标：Prometheus

Prometheus 是“拉”模型，但业务指标不是直接从业务 Pod 拉的，而是先推给 collector、再统一抓 collector：

三个 HTTP 服务和 worker 在进程内用 OTel SDK 埋点，`otelx.Init` 创建 `MeterProvider`，`PeriodicReader` 组件每 10 秒（短于 Prometheus 15 秒抓取间隔）通过 OTLP gRPC 推给 `otel-collector.observability:4317`。collector 的 `prometheus` exporter 在 `:8889` 暴露指标，Prometheus 通过唯一一个业务 `ServiceMonitor`抓这个端口。这样做的好处是抓取目标固定，不随业务副本数变化，也不用给每个业务端口开网络例外；

#### 业务指标分两类

**第一类：trace 派生的 RED 指标（自动，不用业务代码埋点）**

**怎么派生的**：业务 HTTP 请求进来时，Gin 中间件 `otelx.GinMiddleware` 自动创建一个 server span，并写上 `http.method`、`http.route`（路由模板）、`http.status_code` 和耗时；span 通过 OTLP 推给 collector。collector 的 `spanmetrics` connector 逐条扫描这些 span：每看到一条业务 HTTP span 就当成一次请求，累计成 `calls_total`，同时把 span 的耗时记进 `duration_seconds` 直方图。

**进入 collector 后的链路**：

```text
业务进程 OTLP(4317)
  → otlp receiver
  → traces/metrics 管道：memory_limiter（） → filter → spanmetrics connector
      （filter 只保留 instrumentation_scope.name == "micro-bl/http" 的 span，排除 Istio/Envoy 的 span 防止重复计数）
  → metrics 管道：otlp + spanmetrics → memory_limiter → batch → prometheus exporter(:8889)
  → Prometheus 通过 ServiceMonitor 抓 :8889
```

**具体得到的指标**：

| 指标 | 类型 | 标签 | 用途 |
|---|---|---|---|
| `calls_total` | counter | `service_name`、`http_route`、`http_status_code`、`http_method` | QPS、5xx 错误率、接口调用量 |
| `duration_seconds_bucket`（及 `_count`/`_sum`） | histogram（直方图） | 同上 | P50/P95/P99 延迟 |

**和手动埋点的区别**：

| | trace 派生（spanmetrics） | 手动埋点（`otelx.Meter`） |
|---|---|---|
| 怎么来 | collector 从 HTTP span 自动派生，业务代码不写指标 | 业务代码在逻辑分支里 `Add`/`Record` |
| 反映什么 | 接口层的流量、错误、延迟（RED） | HTTP 状态码看不到的业务结果、异步链路、最终一致性 |
| 维度 | span 上天然带的 route/status/method | 代码里自己定义的 `result`、`topic`、`column` 等 |
| 覆盖范围 | 只覆盖有 HTTP 中间件的接口 | 可以覆盖 worker、Kafka、DB 回刷等非 HTTP 路径 |
| 局限 | 只看 HTTP 状态码；项目业务失败也是 200，5xx 只能反映系统故障 | 要自己埋点、自己保证口径与状态码一致 |

**第二类：业务自定义指标（手动埋点，代码里 `otelx.Meter(...)` 创建）**

这类指标反映的是 **HTTP 状态码看不出来的业务结果和异步链路状态**。项目里业务响应一律 HTTP 200 + 业务码，看不出来业务的具体错误。所以必须用 `result` 标签记录业务语义：

| 指标 | 标签 | 反映什么 |
|---|---|---|
| `video_upload_total` | `result=success\|client_error\|server_error` | 上传成功率，区分用户侧错误和服务端故障 |
| `video_transcode_total` | `result=success\|failed` | worker 异步转码成功率，消费端没有 HTTP 状态码，只能靠它 |
| `auth_login_total` | `result=success\|client_error\|server_error` | 登录成功情况，失败原因多（账号不存在、密码错、DB 故障） |
| `kafka_publish_total` | `topic`、`result=published\|deferred` | Kafka 发布情况，`deferred` 表示 MQ 抖动走了本地缓冲 |

**指标名后缀怎么统一（不走collector的指标，其后缀由各自的exporter维护）**：业务代码和 OTel 侧只写**裸名**（如 `video_upload`、`duration`、`counter_flush_lag_seconds`），不手写 `_total`、`_seconds`、`_bucket` 这些后缀；由 collector 的 `prometheus` exporter 开启 `add_metric_suffixes: true` 统一转换，避免不同服务各写各的后缀导致指标名对不上。

| 后缀 | 含义 | 例子 |
|---|---|---|
| `_total` | counter（单调递增的累计计数） | `video_upload` → `video_upload_total`、`calls` → `calls_total`；名字已带 `_total` 不会重复加 |
| `_seconds` / `_bytes` | 单位后缀，已有同名单位会去重 | `duration`（unit=s）→ `duration_seconds`；`counter_flush_lag_seconds` 保持原样 |
| `_bucket` | histogram 的桶计数，带 `le` 标签 | `duration_seconds_bucket{le="0.1"}` |
| `_sum` | histogram 所有观测值之和 | `duration_seconds_sum` |
| `_count` | histogram 观测次数 | `duration_seconds_count` |
| 无后缀 | Gauge类型或者recording rule 指标 | `slo:upload:ratio1h`（recording rule 用冒号命名风格） |

#### 中间件、网格、集群指标

这些不走 collector 推送，都是 Prometheus 通过 ServiceMonitor/PodMonitor 直接拉 `/metrics`：

**中间件**（middleware 命名空间）：

这些在前面认证系统已有简单介绍，不再赘述。

**网格**

业务 Pod 注入 sidecar 后，入站和出站的网络流量都会经过 Envoy 代理（由 iptables 重定向）。Envoy 处理每个 HTTP/gRPC 请求时，内置的`istio_stats` filter 会自动记录：请求数、响应码、gRPC 状态码、请求耗时等；此外需要显式`enablePrometheusMerge: false`，这个含义就是不要让Envovy暴露的指标和业务pod里面暴露的/metrics指标合并到一个端口输出了，因为业务指标是走otel-collector。

- `podmonitor-istio.yaml` 用 PodMonitor 抓每个注入 sidecar 的业务 Pod（标签 `security.istio.io/tlsMode: istio`），端口 `http-envoy-prom`（容器里的 Envoy 暴露的端口）、路径 `/stats/prometheus`（Envoy 导出 Prometheus 格式统计指标的接口）；
- ingressgateway 单独一个 PodMonitor（入口 QPS 和限流 429 指标）；
- prometheus抓取`/stats/prometheus`时，指标都要通过 `metricRelabelings` 过滤，只保留 `istio_requests_total`（按 reporter/source/destination/response_code这些标签统计服务间请求量和 gRPC 状态码错误率） 和 `istio_request_duration_milliseconds_bucket`（服务间调用延迟）两条，其余几百条 Envoy stats 丢掉省存储。

**集群**：
kube-prometheus-stack 自带抓取：node-exporter（节点 CPU/内存/磁盘/网络）、kubelet + cAdvisor（Pod/容器 CPU、内存、重启、探针）、kube-state-metrics（Deployment/StatefulSet/Pod 的期望副本 vs 就绪副本、状态、重启次数）、apiserver/etcd/CoreDNS 等控制面指标；

#### 告警

**① 用 PrometheusRule 定义告警表达式**

PrometheusRule 是 Operator 的 CRD，里面按 `groups` 组织规则，每条告警写 `expr`（触发条件）、`for`（持续多久才真正告警）、`labels`（严重级别等）和 `annotations`（通知内容）。以项目里的 5xx 告警为例：

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: micro-bl-slo
  namespace: observability
spec:
  groups:
    - name: slo-alerting
      interval: 1m                 # 这个规则组每 1 分钟评估一次
      rules:
        - alert: Process5xxDetected
          expr: |
            sum by (service_name) (increase(calls_total{http_status_code=~"5.."}[10m])) > 0
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "{{ $labels.service_name }} 进程出现 5xx（panic/框架级故障）"
            description: "业务失败走 200 + 业务码，5xx 只可能是 panic 或框架级故障，每一条都是代码缺陷。"
```

**② Prometheus 持续求值，告警在三种状态间流转**

Prometheus 按全局 `evaluationInterval` 和规则组自己的 `interval` 周期执行 `expr`：

```yaml
# kube-prometheus-stack values（values.yaml）
prometheus:
  prometheusSpec:
    evaluationInterval: 15s
```

状态流转：

```text
inactive（条件不满足）
  → pending（expr 开始为真，但还没持续够 for 时长）
  → firing（持续为真超过 for，比如上面的 5m）
```

`for` 的作用是过滤瞬时抖动：刚满足条件时只进 pending，持续够久才 firing；条件消失则回到 inactive。

**③ firing 的告警由 Prometheus 推给 Alertmanager**

Prometheus 自己不会发通知，而是把 firing 告警通过 HTTP POST 发给 Alertmanager。Prometheus 配置里的 `alerting.alertmanagers` 指定 Alertmanager 地址，这部分由 prometheus-operator 根据 Alertmanager 资源自动生成，不需要手写：

```yaml
# Prometheus 配置里的 alerting 段（由 prometheus-operator 自动生成，示意）
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - prometheus-kube-prometheus-alertmanager.observability.svc.cluster.local:9093
```

**④ Alertmanager 分组、路由、抑制后经 receiver 发出通知**

Alertmanager 收到告警后不做规则求值，只负责去重、分组、路由、通知。

```yaml
alertmanager:
  enabled: true
  config:
    global:
      resolve_timeout: 5m
    route:
      receiver: "dingtalk"                  # 根路由：默认都发 dingtalk
      group_by: [alertname, service_name]   # 同告警名 + 同服务的合并成一条
      group_wait: 30s                       # 等 30s 把同组告警攒一起
      group_interval: 5m                    # 同组新告警至少隔 5m 再发
      repeat_interval: 4h                   # 未恢复时每 4h 重复提醒
      routes:
        - matchers:
            - severity=critical
          receiver: "dingtalk"
          repeat_interval: 1h               # critical 覆盖为每 1h 重复
    receivers:
      - name: "null"                        # 临时停发外部的开关
      - name: "dingtalk"
        webhook_configs:
          - url: "http://dingtalk-webhook.observability.svc.cluster.local:8060/dingtalk/alertmanager/send"
            send_resolved: true             # 恢复时也发恢复通知
```

#### SLO

先分清三个概念：

| 概念 | 是什么 | 例子 |
|---|---|---|
| **SLI**（Service Level Indicator，服务水平指标） | 用来衡量服务质量的**具体指标/计算公式**，是可测量的数值 | 上传成功率 = `success / (success + server_error)`；接口 P99 延迟；5xx 错误率 |
| **SLO**（Service Level Objective，服务水平目标） | 给 SLI 设定的**内部目标**，通常带时间窗口 | 1 小时内上传成功率 ≥ 99%；1 小时内进程可用性 ≥ 99.5%；P99 < 10s |
| **SLA**（Service Level Agreement，服务水平协议） | 对客户的**商业合同/承诺**，包含未达标的赔偿或惩罚条款 | 月度可用性 ≥ 99.9%，低于 99.9% 按比例赔付 |

关系：**SLI 是度量，SLO 是内部目标，SLA 是对外承诺**。通常内部 SLO 要比对外 SLA 更严格，留出缓冲（比如 SLO 99.9%、SLA 99.5%），这样在违反 SLA 之前内部已经先告警并处理了。

项目里的四条 SLO（定义在 `prometheusrule-slo.yaml`）：

| SLO | 目标 | 窗口 | SLI 口径 | 告警方式 |
|---|---|---|---|---|
| 进程可用性（5xx/panic） | 99.5% | 1h | `1 - 5xx率`，按 `service_name` 分组 | 阈值告警 |
| 上传成功率 | 99% | 1h | `success / (success + server_error)`，排除 `client_error` | 燃烧率告警 |
| 转码成功率 | 95% | 1h | `success / (success + failed)` | 阈值告警 |
| 计数新鲜度 | P99 < 10s | 5m 滑窗 | `histogram_quantile(0.99, ...)` | 阈值告警 |

**Recording rule 先算好 SLI**：

```yaml
# prometheusrule-slo.yaml（节选）
- record: slo:upload:ratio5m
  expr: |
    (
      sum(rate(video_upload_total{result="success"}[5m]))
      or (sum(rate(video_upload_total{result=~"success|server_error"}[5m])) * 0)
    )
    /
    (sum(rate(video_upload_total{result=~"success|server_error"}[5m])) > 0)

- record: slo:upload:ratio1h
  expr: avg_over_time(slo:upload:ratio5m[1h])
```

这样 5 分钟成功率、1 小时达成率都存成指标，看板和告警直接引用，不用每次重复算。

**燃烧率（Burn Rate）**：`实际错误率 / 允许错误率`，其中 `允许错误率 = 1 - SLO`。上传 SLO 99% → 允许错误率 0.01；当前错误率 0.02 时燃烧率为 2，表示按这个速度 1 小时的错误预算半小时就会烧完。项目只对上传这条连续请求型核心链路用燃烧率。生产上标准做法是**多窗口多燃烧率（Multiwindow, Multi-burn-rate）**：短窗口负责快速发现，长窗口确认持续性，避免单窗口抖动误报：

```yaml
# 快烧：5m 和 1h 都 > 14.4 倍 → 1 小时烧掉 30 天预算的 2%，立即通知
- alert: SLOUploadBudgetFastBurn
  expr: |
    (1 - avg_over_time(slo:upload:ratio5m[5m])) / 0.01 > 14.4
    and
    (1 - avg_over_time(slo:upload:ratio5m[1h])) / 0.01 > 14.4
  for: 2m
  labels:
    severity: critical

# 中烧：30m 和 6h 都 > 6 倍 → 6 小时烧掉 5% 预算，warning
- alert: SLOUploadBudgetMediumBurn
  expr: |
    (1 - avg_over_time(slo:upload:ratio5m[30m])) / 0.01 > 6
    and
    (1 - avg_over_time(slo:upload:ratio5m[6h])) / 0.01 > 6
  for: 15m
  labels:
    severity: warning

# 慢烧：6h 和 3d 都 > 1 倍 → 3 天烧掉 10% 预算，warning
- alert: SLOUploadBudgetSlowBurn
  expr: |
    (1 - avg_over_time(slo:upload:ratio5m[6h])) / 0.01 > 1
    and
    (1 - avg_over_time(slo:upload:ratio5m[3d])) / 0.01 > 1
  for: 1h
  labels:
    severity: warning
```

#### 生产改进

- **collector 是单点**：所有业务指标都汇到一个单副本 collector，它挂了或重启期间业务指标整体断流；`tail_sampling` 有状态，又不能简单加副本，等于把监控链路的可用性绑在一个 Pod 上。
- **collector 容易成为瓶颈**：所有服务的指标、traces、spanmetrics 派生都挤在一个进程里，标签基数一高内存/CPU 压力就上来；容器限制和 `memory_limiter` 只能防 OOM，不能解决容量问题。

生产上的改进策略：

1. **collector 高可用与分层**：

   当前单副本 collector 同时做接收、尾采、指标派生三件事，不能简单加 replicas：`tail_sampling` 要求同一 `trace_id` 的 span 落到同一实例才能做完整决策；`spanmetrics` 的聚合值在实例内存里，多副本各自持有一份部分数据，只抓一个副本会丢数据。按“无状态接收层 + 有状态尾采层 + 独立指标层”拆开：

   ```text
   业务 OTLP(4317/4318)
     → Service → 无状态接收层（N 副本，可 HPA）
         ├─ traces → loadbalancing exporter（routing_key: traceID）→ 尾采层（headless Service，M 副本）
         │            tail_sampling → batch → Tempo
         └─ metrics → 独立指标 collector（K 副本）
                       memory_limiter → batch → prometheus exporter(:8889)
   ```

   - **无状态接收层**：只做 OTLP 接收、限流、按信号分流，不缓存 trace、不维护聚合状态，可以多副本 + HPA；前面挂普通 Service，业务发到哪个副本都行。
   - **尾采层按 traceID 路由**：接收层的 `loadbalancing` exporter 用 `routing_key: traceID` 对 trace_id 做哈希，把同一 trace 的 span 固定发到同一个尾采 Pod；尾采层用 headless Service（`clusterIP: None`）让 DNS 返回所有 Pod IP：

     ```yaml
     exporters:
       loadbalancing:
         routing_key: traceID
         protocol:
           otlp:
             timeout: 1s
             tls:
               insecure: true
         resolver:
           dns:
             hostname: otel-collector-tail-headless.observability.svc.cluster.local
     ```

     不按 traceID 路由的话，普通 Service 随机转发会把同一 trace 的 span 打散到多个副本，`tail_sampling` 各自只看到半条链路，决策不完整。
   - **metrics 管道拆开独立扩容**：traces 受 `decision_wait` 内存限制，metrics 不需要 trace 亲和，只做接收 → 限流 → 批处理 → `:8889` 暴露，可以单独部署成指标 collector，按指标量独立扩副本/HPA。
   - **Prometheus 用 `PodMonitor` 抓每个 Pod 的 `:8889`**：多副本时每个 Pod 各有一份累计值，要保证每个 Pod 都是独立抓取目标；`PodMonitor` 按标签选中所有指标 collector Pod，避免只抓到其中一个副本导致数据不完整或数值跳动。查询时在 PromQL 里按维度聚合，如 `sum by (service_name, http_route, http_status_code, http_method) (rate(calls_total[5m]))`，直方图用 `histogram_quantile(0.95, sum by (le, http_route) (rate(duration_seconds_bucket[5m])))`；Pod 重启导致的 counter 归零由 `rate()` 处理。
2. **Prometheus 自身高可用**：多副本 + 数据放到另外的后端长期存储（比如对象存储），本地只留短期数据
3. **监控链路自身**：监控系统挂了时业务告警会跟着“变安静”，所以链路本身也要被监控和加固：
   - **断流告警**：保留项目已有的 `MetricsAbsent`（`absent_over_time(calls_total[5m]) == 1`，critical最高告警等级），`absent_over_time`用来判断某个指标在指定时间窗口内是否完全没有样本;指标消失 5 分钟即告警；
   - **collector 自身指标**：collector 在 `:8889` 除了业务指标还会暴露自身运行指标。项目已有 `servicemonitor-collector.yaml` 抓这个端口，生产上应基于这些指标做看板/告警：是否开始拒绝数据、导出到 Tempo/Loki 是否失败、队列是否积压、是否频繁 OOM 重启。还可以加一条告警规则`expr`：`up==0`，`up` 是 Prometheus 为每个抓取目标自动生成的内置指标，抓取成功为 1、失败为 0；`up == 0` （collector Pod 挂了、端口不通、ServiceMonitor 配置错误或被网络策略拦截）不指定目标时，会匹配 所有抓取目标。它和 `MetricsAbsent` 互补：`up == 0` 是“抓不到目标”，`MetricsAbsent` 是“抓到了但 `calls_total` 没数据”。
   - **`sending_queue` 与重试**：给 collector 的 exporter 开启内存队列和失败重试，下游 Tempo/Loki 短时不可用时先缓冲重试而不是直接丢数据，例如：

### Trace：Tempo

**collector 处理**：gateway 接收 OTLP 后分两条 traces 管道：

```yaml
# observability/otel-collector/base/config.yaml（节选）
traces/metrics:            # 先派生 RED 指标，不带尾采
  receivers: [otlp]
  processors: [memory_limiter, filter/only-app-spans]
  exporters: [spanmetrics]

traces/sampled:            # 再决定哪些 trace 存 Tempo
  receivers: [otlp]
  processors: [memory_limiter, tail_sampling, batch]
  exporters: [otlp/tempo]
```

**尾采保留哪些 trace**：`tail_sampling` 配了四条策略，满足任一即保留：

- `errors`：span 的 status 为 ERROR（服务端故障：panic/框架级 5xx、上传/登录的 `server_error`、转码失败等被标 Error 的链路）必留；
- `business-failure`：span 属性 `transcode.result=failed`
- `slow`：耗时超过 2s 的慢链路必留；
- `healthy`：其余健康快链路按 `TAIL_SAMPLE_PERCENT`概率保留。

`decision_wait: 10s` 表示 span 进入后等 10 秒，等待同一trace的span全部上报完成，超时不等待剩余span了，此外即便提前收集完，也要等待10s结束才进行下一步。

#### Tempo存储策略

Tempo 用单进程模式（`target: all`，Deployment 1 副本、`Recreate` 策略），一个进程同时承担 distributor / ingester / querier / compactor：

- **入口**：4317 OTLP gRPC 接收 collector 的 `otlp/tempo` exporter 推送，4318 OTLP HTTP 预留未用，9095 是组件间内部 gRPC；3200 HTTP API 给 Grafana 查询和 `/ready` 探针。
- **本地只放 WAL**：PVC `tempo-wal`（1Gi）挂到 `/var/tempo`，ingester 收到 span 先追加写 WAL `/var/tempo/wal`，进程崩溃也不丢还没 flush 的数据；flush 成 block 上传 MinIO 后，WAL 对应段落才清理。主体数据不在本地盘，所以 1Gi 够用。
- **MinIO 存储配置**（S3 兼容接口）：
  - 桶：用 `tempo-prod`（MinIO chart 的 `defaultBuckets` 提前创建，base 默认 `tempo`）；
  - endpoint：`minio.middleware:9000`（跨命名空间写全名），`region: us-east-1`（AWS SDK 要求非空，MinIO 不校验），`forcepathstyle: true`（默认是虚拟主机模式，S3访问格式为https://bucket.minio.middleware:9000/，内网没用关于这个的域名解析，直接报错。目前采取的策略的访问模式是https://minio.middleware:9000/bucket/。域名固定是 MinIO 的服务域名，内网 DNS 能正常解析。）；
  - 凭据：Secret `tempo-s3` 的 `accessKey`/`secretKey` 通过环境变量 `TEMPO_S3_ACCESS_KEY`/`TEMPO_S3_SECRET_KEY` 注入。目前ak的值就是MinIO账户，sk的值就是对应账户密码。
  - TLS：MinIO 开了单向 TLS，`insecure: false` 表示走 https 并校验服务端证书；容器把 `internal-ca` ConfigMap 的 `ca.crt` 挂到 `/certs/internal-ca.crt`，并设 `SSL_CERT_FILE=/certs/internal-ca.crt`，让 Go 默认证书池信任 cert-manager 内部 CA 签发的 `minio-tls`。
- **保留期**：compactor 的 `block_retention`设为 `336h`（14 天），按整块删除 MinIO 里的过期 block；如果 compactor 没正常运行，过期 block 不会被回收，MinIO 容量会一直涨。
- **资源**：requests 500m/512Mi、limits 2C/2Gi；不挂 SA token，只做 OTLP 接收和 S3 读写。

#### 采样改进

当前是“头采 + 尾采”叠加，存在几个问题：

- **头采把大部分错误链路挡在门外**：入口 ingressgateway 的 `traceSampling: 30`（istio里面链路追踪的头采配置）、业务 SDK 的 `ParentBased(TraceIDRatioBased(0.3))`，头采策略只有 30% 的请求会生成/继续 trace；剩下 70% 的 5xx、慢请求、转码失败根本到不了 collector，尾采的 errors/slow/business-failure 规则再准也捞不到。健康链路最终保留率只有 `30% × 10% ≈ 3%`，Tempo 里数据很稀。
- **异步长链采集不到**：转码是分钟级异步链路，`decision_wait: 10s` 只能等同步段，worker转码时需要的时间较长，此时尾采决策早已做出，例如上传链路的根span已经上报，但是转码的span还没上报，超过10s后，尾采策略按照健康链路保留10%的策略，可能就把上传链路丢弃了，哪怕后面转码失败也采集不到了。
- **两层采样规则割裂**：Istio 代理层和业务 SDK各配一套头采比例，现在只是碰巧都写 30，靠 `ParentBased` 对齐；任意一边改了另一边不会跟着变，实际保留率就漂移。

这里说的 `ParentBased` 是 OTel SDK 的采样器包装：**有父 span 就沿用父 span 的 sampled 决定，只有根 span 才用自己的概率策略**。

```text
ingressgateway(Envoy) 创建根 span，按 Istio traceSampling=30% 决定 sampled
  → 通过 traceparent 头把 sampled 标志传给下游
  → 业务服务 SDK 的 ParentBased：父 sampled=1 就采，=0 就丢
  → gRPC / Kafka 消息头继续传 traceparent，worker 也跟随同一决定
```

所以“对齐”不是两处配置同步，而是**上游一旦决定、下游跟随**；业务 SDK 的 0.3 只对它自己创建的根 span 生效（比如没有父 span 的定时任务或直连调用），对经过 Envoy 的入站流量并不起作用。

改进方向：

1. **把采样决策收敛到尾采（头采统一 100%）**：入口和业务侧头采都开到 100%，让所有 trace 先到 collector，由尾采统一决定存不存——错误/慢/业务失败必留，健康链路按 10% 保留。这样 5xx 和转码失败不会再被头采漏掉。需要同步评估 collector 的 CPU/内存和 `memory_limiter`

2. **异步长链单独处理**：上传链路的根 span 和 worker span 都打上 `keep.trace=true` 属性，尾采加一条 `string_attribute` 策略，只要上报的span命中`keep.trace=true` 就直接保留。

3. **消除两层配置割裂**：统一只保留一个“头采来源”——要么 Istio 和业务 SDK 都设为 100%，要么全部 `ParentBased(AlwaysSample)` 把决策交给尾采；不要两边各写一个比例。worker 这种不经 Envoy 的路径也要单独确认采样策略，避免漏采。

### 日志：Loki

**日志产生**：业务四个进程把 zap JSON 打到 stdout，不做主动上报。`trace_id`/`span_id` 不是全局自动带的，取决于打日志时有没有通过 `otelx.Logger(logger, ctx)` 从请求上下文里取 span 信息：

- **带 `trace_id`/`span_id` 的日志**：HTTP 访问日志（`httpx.GinLogger` 里 `otelx.Logger(logger, c.Request.Context())`，记录 status/method/path/query/ip/cost/user-agent/error-message，并附带 `trace_id`、`span_id`）、panic 恢复日志（`GinRecovery`）、以及业务 handler 中显式用 `otelx.Logger(logger, ctx)` 打印的日志；worker 从 Kafka 消息头续接 trace 上下文后，如果用带 ctx 的 logger 打日志也会带上。
- **不带 `trace_id`/`span_id` 的日志**：直接用注入的 `logger.Info(...)` / `zap.L()` 打印的日志、进程启动/关闭日志、后台 goroutine 或定时任务里没有请求 `ctx` 的日志

**采集**：`otel-collector-agent` 以 DaemonSet 跑在每个 worker 上，只读挂载宿主机 `/var/log/pods`，以最小特权 root 运行（节点上的容器日志文件是 kubelet 写的，权限通常是0640，所以agent设置为`runAsUser: 0`，但 capabilities 全删、根文件系统只读、禁止提权），配置：

```yaml
# observability/otel-collector/base/config-agent.yaml（节选）
receivers:
  filelog:
    include: [/var/log/pods/*/*/*.log]
    exclude: [/var/log/pods/*_otel-collector*_*/*/*.log]  # 不采自己，防放大回路
    start_at: end
    include_file_path: true
    storage: file_storage
    operators:
      - type: container       # 解析 CRI 行，提取 pod/ns/container 元数据
      - type: json_parser     # zap JSON 解析成日志属性
        parse_from: body
        parse_to: attributes
      - type: move            # k8s.container.name → container（Loki label 不允许点号）
        from: resource["k8s.container.name"]
        to: attributes.container
```

`file_storage` 的位点存在 hostPath `/var/lib/otelcol`，重启后不会重复回灌历史日志。`attributes/labels` 只把 `level`、`container` 两个低基数属性显式升格成 Loki label；`trace_id`、`user_id`、`video_id` 这类高基数字段留在日志正文里靠全文检索，升成 label 会把 Loki 索引打爆。最后 `loki` exporter push 到 `http://loki:3100/loki/api/v1/push`。

**Loki 存储策略**：单片模式（Deployment 1 副本、`Recreate` 策略），chunks 和 TSDB v13 索引都落在本地文件系统 PVC `loki-data`（3Gi，挂 `/var/loki`），索引按天切分；通过 `LOKI_RETENTION=336h` 保留 14 天，由 compactor 的 `retention_enabled: true` 按保留期清理过期数据，并限制写入速率（`ingestion_rate_mb: 16`、`burst: 32`）防止日志洪峰打挂单实例。

### Grafana：三个数据源怎么串起来

**数据源 provisioning**：Grafana 启动时从 `/etc/grafana/provisioning/datasources/datasources.yaml`（ConfigMap 挂载）自动创建三个数据源，**uid 固定**为 `prometheus`、`tempo`、`loki`，看板和互跳配置都靠 uid 引用：

| 数据源 | uid | 地址 | 作用 |
|---|---|---|---|
| Prometheus | `prometheus` | `http://prometheus-kube-prometheus-prometheus:9090` | 指标查询 |
| Tempo | `tempo` | `http://tempo:3200` | trace 查询 |
| Loki | `loki` | `http://loki:3100` | 日志查询 |

`access: proxy` 表示查询由 Grafana 后端代理到数据源，浏览器不直连它们。看板则通过 `dashboards.yaml` 的 file provider 每 30 秒扫描 `/var/lib/grafana/dashboards` 自动加载，面板里指定 `datasource: {type: prometheus, uid: prometheus}`。

**三库之间怎么跳**：核心是同一个 `trace_id` 在三处都有——日志正文里的 `trace_id`、Prometheus exemplar 上的 `trace_id`、Tempo 里的 traceID，Grafana 通过数据源配置把它们串起来。

1. **Loki → Tempo（日志跳 trace）**：Loki 数据源配 `derivedFields`，用正则从日志正文提取 `trace_id`，生成可点击的 `TraceID` 链接指向 Tempo：

   ```yaml
   # datasources.yaml（Loki 数据源节选）
   jsonData:
     derivedFields:
       - datasourceUid: tempo
         matcherRegex: '"trace_id":"([a-f0-9]+)"'
         name: TraceID
         url: "$${__value.raw}"
   ```

   日志行带 `trace_id`（如访问日志）就会显示 `TraceID` 按钮，点一下打开 Tempo 里对应 trace；没有 `trace_id` 的日志不显示跳转。

2. **Tempo → Loki（trace 跳日志）**：Tempo 数据源配 `tracesToLogsV2`，在 trace 详情里点“Logs for this span”会按 `trace_id` 去 Loki 查该链路的日志：

   ```yaml
   # datasources.yaml（Tempo 数据源节选）
   jsonData:
     tracesToLogsV2:
       datasourceUid: loki
       filterByTraceID: true
       filterBySpanID: false
   ```

3. **Tempo → Prometheus（trace 跳指标 / 服务地图）**：Tempo 数据源配 `tracesToMetrics`、`serviceMap`、`nodeGraph`，在 trace 里可以从 span 跳到同一服务的指标，或看基于指标生成的服务拓扑：

   ```yaml
   # datasources.yaml（Tempo 数据源节选）
   jsonData:
     tracesToMetrics:
       datasourceUid: prometheus
     serviceMap:
       datasourceUid: prometheus
     nodeGraph:
       enabled: true
   ```

4. **Prometheus → Tempo（指标点跳 trace）**：靠 exemplar 实现，需要三处配合：
   - collector 的 `spanmetrics` 开启 `exemplars.enabled: true`，派生 `calls_total`/`duration_seconds` 时把 span 的 `trace_id` 附在数据点上；
   - Prometheus 开启 `enableFeatures: [exemplar-storage]`，否则 exemplar 被丢弃；此外，exemplar 存储在pod的内存中，重启后会丢失，如果数据量比较大的话，可以在prometheus短期保留一些数据外，还可以将数据持久化到外部对象存储里面。
   - Grafana 查询 Prometheus 指标时在面板/查询选项里显示 exemplar，点数据点上的 exemplar 标记即可拿到 `trace_id` 跳 Tempo（数据源里可通过 `exemplarTraceIdDestinations` 把 trace_id 映射到 `uid: tempo` 实现点击直达）。

### 总结

**Mimir / Thanos 简单介绍**：两者都是 Prometheus 生态的**长期存储 + 全局查询后端**，解决单机 Prometheus 本地 TSDB 容量小、保留期短、不能跨集群汇总的问题。做法都是让 Prometheus 通过 `remote_write` 把指标复制到后端，后端把 TSDB block / 索引存到对象存储（S3/OSS），Grafana 通过兼容 PromQL 的查询接口读取。区别是：**Thanos** 出现更早，常用 Sidecar + Store Gateway + Querier + Compactor 模式，适合给已有 Prometheus 做长期存储和多集群去重查询；**Mimir** 是 Grafana Labs 的 remote_write 原生后端，多租户、水平扩展能力更强，适合大规模云原生平台。本项目未部署二者，仍是单机 Prometheus + 本地 PVC。

**目前项目的查询流程**（Grafana 在 `observability` 命名空间，数据源 `access: proxy`，由 Grafana 后端按数据源地址请求）：

```text
Grafana
 ├─ Prometheus 数据源 →GET http://prometheus-kube-prometheus-prometheus:9090/api/v1/query_range
 |                     ?query=sum by (service_name) (rate(calls_total%7Bhttp_status_code%3D~%225..%22%7D%5B5m%5D))
 |                     &start=1700000000
 |                     &end=1700003600
 |                     &step=15s
 │                   → Prometheus 查本地 TSDB（PVC 上的 block + 内存）
 │                   → exemplar 单独存内存，Grafana 调 /api/v1/query_exemplars 查
 │     
 │
 ├─ Tempo 数据源 → http://tempo:3200
 │     /api/traces/<traceID>(或者/api/search/......)
 │     → 最近的 trace 在 ingester（内存/WAL），较旧的从 MinIO `tempo-prod` 的 block 读
 │
 └─ Loki 数据源 → http://loki:3100
       /loki/api/v1/query_range/......
       → 查本地 PVC 上的 chunks + TSDB 索引
```

查询之后通过 `trace_id` 互跳：Prometheus exemplar → Tempo；Loki 用 `derivedFields` 从日志提 `trace_id` → Tempo；Tempo 用 `tracesToLogsV2` → Loki、`tracesToMetrics` → Prometheus。

**生产上的查询路径**（引入长期存储后，Grafana 依然不直接读对象存储，只改数据源 URL 指向查询入口）：

```text
写入：
  Prometheus（抓取 + 短期本地 TSDB + 规则评估）
      │ remote_write（指标 + exemplar）
      ▼
  Mimir / Thanos ──▶ 对象存储（S3/OSS/MinIO：TSDB block、索引、长期保留）
  Tempo：collector → ingester WAL → flush block → 对象存储

查询：
Grafana
 ├─ 指标（数据源 URL 改成 Mimir query-frontend/querier 或 Thanos Querier，仍是 PromQL API）
 │     ├─ 最近时间范围 → Mimir ingester / Thanos Sidecar（Prometheus 本地 TSDB）
 │     ├─ 较旧时间范围 → store-gateway 读对象存储里的 block 和索引
 │     └─ 合并、去重后返回；exemplar 从后端 exemplar API 查 trace_id
 │
 ├─ Tempo（数据源 URL 改成 Tempo query-frontend/querier）
 │     Grafana → Tempo query-frontend（查询入口，做查询拆分、排队、缓存）
 │                   │
 │                   ▼
 │               querier（无状态，可多副本）
 │                   ├─ 最近数据 → ingester（多副本，各自 WAL + 对象存储）
 │                   └─ 历史数据 → backend worker/store-gateway 读对象存储 block
 │     compactor 独立部署，单独做 block 压缩和保留期清理
 │     distributor 独立部署，负责写入路由和副本复制
 │
 └─ Loki（生产长期方案同理：query-frontend/querier → ingester + 对象存储 chunks/index）
```

整体上，长期存储只是把“本地 PVC 的短期数据”换成“本地/ingester 短期数据 + 对象存储长期数据”，Grafana 的数据源、PromQL/LogQL 查询、uid 互跳配置都保持不变，变化集中在后端如何合并最近数据和历史 block。

## 补充

### kustomize在项目中的作用

kustomize 在这里主要解决四个问题：

- **base/overlay 复用**：base 与环境无关，prod overlay 只写差异（副本数、资源 limits、保留期、NodePort、域名等），避免复制整份 YAML；
- **ConfigMap 自动生成与滚动**：`configMapGenerator` 把配置文件现场生成 ConfigMap，并自动加内容 hash 后缀；配置变化后 Deployment 引用的 ConfigMap 名变化，触发滚动更新；
- **namespace / patch 统一处理**：如 `namespace: observability` 批量落命名空间，patch 只改个别字段（Service 类型、资源、host）；
- **CRD 实例编排**：像 Prometheus Operator 的 ServiceMonitor/PrometheusRule 这类 CR，用一个 `kustomization.yaml` 列出统一 apply。注意 **CRD 本身不是 kustomize 创建的**，而是 Helm chart 在 bootstrap 阶段先安装好；kustomization 里只包含 CR 实例，依赖 CRD 已就绪后再 apply。

### apps/目录下是如何搭建helm的

`apps/micro-bl` 是项目自研的业务 Helm Chart，用来一次管理 user / video / interaction / worker / web 这些结构相似的业务负载：

```text
apps/micro-bl/
├── Chart.yaml              # apiVersion v2，name: micro-bl，type: application，version 0.1.0
├── values.yaml             # 基础值：镜像仓库、各服务副本/端口/资源、配置、worker、web、HPA、Secret 引用等
├── values-prod.yaml        # prod 覆盖：replicas、worker min/max、sampleRatio、externalSecret、MinIO endpoint 等
└── templates/
    ├── _helpers.tpl        # fullname、namespace、labels、镜像名、configMap/secret 名等命名函数
    ├── deployments.yaml    # range .Values.services 生成 user/video/interaction 等 Deployment
    ├── web.yaml            # 前端 web Deployment + Service
    ├── services.yaml       # 各服务 ClusterIP Service（HTTP/gRPC 端口）
    ├── configmap.yaml      # 渲染非敏感配置（如 OTEL endpoint、sampleRatio、Redis/MinIO 地址等）
    ├── secret.yaml         # 未指定 existingSecret 时自建 Secret；prod 走外部 micro-bl-credentials 不渲染
    ├── serviceaccount.yaml # 业务共用 SA
    ├── scaledobject.yaml   # KEDA ScaledObject（HPA / Kafka lag 扩缩容）
    └── NOTES.txt      #它不会作为 Kubernetes 资源 apply 到集群，helm安装成功后渲染并打印到终端，类似安装完成后的“使用说明”。
```

模板编写要点：

- **用循环复用模板**：`deployments.yaml` 里 `range $name, $svc := .Values.services`，每个服务从 values 读取 `replicas`、`httpPort`、`grpcPort`、`dbName`、`resources`，生成对应 Deployment；`_helpers.tpl` 里的 `micro-bl.image` 用 `images.registry` + 组件名 + `images.tag` 拼出镜像地址，保证和 Tekton 推送的镜像名一致；
- **配置变更自动滚动**：Deployment 的 `annotation` 里放了 `checksum/config`、`checksum/secret`，ConfigMap/Secret 内容变化时 Pod template hash 变化，触发滚动更新，避免改了配置还跑旧值；
- **外部 Secret 切换**：`_helpers.tpl` 的 `micro-bl.secretRefName` 判断 `.Values.secret.existingSecret`，prod 指定 `micro-bl-credentials` 后使用外部 Secret，不在仓库渲染明文；
- **探针与端口命名**：readiness `/ready`、liveness `/health`；gRPC 端口名必须以 `grpc` 开头，Istio 才能按协议识别；端口名还受 15 字符限制做了 trunc。
- **ServiceAccount**：没有绑定任何 Role/RoleBinding。`serviceaccount.yaml` 里只创建了一个 `<fullname>-app`（prod 为 `micro-bl-app`），设置 `automountServiceAccountToken: false`；该设置即不给该SA分配向apiserver标识自己身份的token,因为业务代码不访问 Kubernetes API。至于为什么还要显式的写一个SA,因为不写的话，集群会默认吧default SA 给业务用，这样业务pod的身份会不明了，此外会带上用于身份标识的token。

values 分层与发布流程：

```text
Chart values.yaml（默认）
   + values-prod.yaml（prod 覆盖）
   → ArgoCD Application apps-micro-bl（repoURL=manifest 仓，path=apps/micro-bl，
        helm.valueFiles=[values-prod.yaml]，destination=micro-bl）渲染并同步
   → Tekton update-gitops 只回写 values-prod.yaml 的 images.tag（commit SHA）和 pullPolicy
   → ArgoCD 发现变更，滚动更新业务 Deployment
```

### 项目目前存储策略

项目里有两套 StorageClass，所有 PV 都是**动态供应**（仓库里没有手写 PV 清单）：

- **默认 StorageClass `local-path`**：落盘在 worker 的 `/data/local-path`（worker 80G ESSD 数据盘），PV 与节点绑定、RWO；
- **`alicloud-disk-essd`**：阿里云云盘 CSI，只给 MySQL 用，通过 worker 绑定的 RAM 角色 `micro-bl-csi` 调云 API，不存 AK。

#### 1. 云盘挂载（阿里云 ESSD 动态云盘）

| 组件 | 容量 | 说明 |
|---|---|---|
| MySQL primary | 20Gi | 唯一显式指定 `storageClass: alicloud-disk-essd` 的 PVC；按量 ESSD，Pod 调度到哪个 AZ 就在哪个 AZ 创建云盘，可跨节点重新挂载，适合数据库关键数据 |

补充：所有 worker 节点的系统盘和数据盘本身也是阿里云 ESSD（terraform `cloud_essd`），但节点数据盘是作为节点本地盘给 local-path 用的，不提供跨节点漂移。

#### 2. 本地盘挂载（local-path PVC / hostPath）

**local-path PVC（默认 SC，数据落在节点 `/data/local-path`，节点绑定）**：

| 组件 | 容量（prod） | 用途 |
|---|---|---|
| MinIO | 15Gi（base 50Gi） | 本地对象存储后端的数据盘（实际存媒体和 trace block） |
| Kafka | 10Gi | broker 数据 |
| Redis | master 5Gi + replica 5Gi × 2 | 主从节点持久化 |
| Prometheus | 5Gi（base 8Gi） | TSDB 指标数据（StatefulSet volumeClaimTemplate） |
| Alertmanager | 1Gi | 静默/通知状态 |
| Grafana | 1Gi | Grafana 数据（数据源/看板由 provisioning 提供） |
| Loki | 3Gi | chunks + TSDB 索引（`/var/loki`） |
| Tempo | 1Gi | 只放 WAL（`/var/tempo`），trace block 上传 MinIO |
| Harbor | registry 5Gi、trivy 1Gi，database/redis/jobservice 各 1Gi（base registry 10Gi/trivy 2Gi） | 镜像仓库及内部依赖 |
| Tekton source workspace | 每次 PipelineRun 2Gi | `volumeClaimTemplate` 建的临时 RWO PVC，放业务仓库源码 |

**hostPath（节点本地路径，不是 PV/PVC）**：

- `otel-collector-agent`：只读挂 `/var/log/pods`（采集容器日志），可写挂 `/var/lib/otelcol`（存 filelog 断点位点）；
- 节点底层（Ansible 安装配置，落在节点本地磁盘，不是 PV/PVC）：
  - master `/var/lib/etcd`：etcd 集群状态数据（所有 K8s 对象、配置、Secret 等元数据），是集群最核心的数据，靠定时快照备份；
  - worker `/data/kubelet`：kubelet 工作目录，存 Pod 运行目录、emptyDir/volume 挂载点、device plugin、checkpoint 等；
  - worker `/data/containerd`（`containerd_root`）：containerd 运行时数据，存镜像层、snapshot、容器元数据；放在 80G 数据盘上，避免镜像把系统盘撑满；
  - worker `/data/local-path`（`local_path_root`）：local-path-provisioner 的存储根目录，所有 local-path PVC 的实际数据都落在这里。

**emptyDir（Pod/任务级临时卷，跟着 Pod 生命周期销毁）**：

- Tekton 的 `gitops` workspace：PipelineRun 级 emptyDir，只给 `update-gitops` 三个 step 共享（克隆/改 tag/推送 manifest 仓），结束后销毁；
- `build-scan-push` 的 `buildkit-state`：TaskRun 级 emptyDir，挂到 `/home/user/.local/share/buildkit` 存 BuildKit 运行状态，随 TaskRun 销毁（镜像缓存走 Harbor `buildcache-*`）；
- `otel-collector-agent` 的 `/tmp`：容器只读根文件系统下的可写临时目录，Pod 重建清空。

#### 3. 对象存储（MinIO S3）

| 项 | 内容 |
|---|---|
| 运行形态 | MinIO 部署在 `middleware`，本身的数据盘是 local-path PVC（prod 15Gi）；对外提供 S3 兼容 API，集群内 `minio.middleware:9000`，浏览器/外部走 NodePort 30900 |
| 桶 | `micro-bl`（视频源文件、转码后视频、封面、头像等业务媒体）、`tempo-prod`（Tempo 的 trace block） |
| 使用方 | 业务服务读写 `micro-bl` 桶；Tempo 通过 S3 接口写 `tempo-prod` 桶，凭据 `tempo-s3`、TLS 走内部 CA |
| 持久化边界 | 数据最终落在 MinIO 所在的 local-path PVC 上；MinIO Pod 重建/重调度到另一节点时受本地卷绑定影响；生产可换阿里云 OSS 或分布式 MinIO + 云盘 |

### 环境变量

项目里环境变量按“敏感/非敏感、是否由 Helm 渲染、是否进仓库”分成几种定义方式：

- **ConfigMap + `envFrom.configMapRef`**：业务 chart 的 `configmap.yaml` 生成 `micro-bl-config`，`envFrom` 整包注入 `APP_DATABASE_HOST`、`APP_REDIS_HOST`、`APP_OTEL_ENDPOINT` 等非敏感配置；
- **Secret + `envFrom.secretRef`**：业务 Pod 用 `micro-bl-credentials` 整包注入 `APP_DATABASE_PASSWORD`、`APP_JWT_ACCESS_TOKEN_SECRET` 等，键名即环境变量名；
- **Secret + `secretKeyRef`**：键名和环境变量名不一致时逐项映射，如 `tempo-s3` 的 `accessKey`/`secretKey` → `TEMPO_S3_ACCESS_KEY`/`TEMPO_S3_SECRET_KEY`，`grafana-admin` → `GF_SECURITY_ADMIN_PASSWORD`；
- **Deployment 直接写 `env.value`**：少量非敏感值，如 `TEMPO_S3_BUCKET`、`TAIL_SAMPLE_PERCENT`、`APP_WORKER_MODE`；
- **第三方 chart `existingSecret`**：MySQL/Redis/MinIO/Harbor 从外部 Secret 注入 env，不把密码写进 values；
- **Secret 挂载为文件**：`harbor-push` 的 dockerconfig、`dingtalk-webhook-config` 的 `config.yml`、`harbor-tls` 的 `ca.crt`。

#### 总结：项目如何做到凭据不暴露到仓库的

- **仓库只存“凭据契约”**：仓库只写 Secret 名称、命名空间、键名和消费者，不写密码本体；示例文件用 `*.example.yaml` 和 `REPLACE_...` 占位符；
- **Helm values 只写引用**：用 `existingSecret: micro-bl-credentials`、`auth.existingSecret: mysql-credentials` 等，模板不渲染含明文的自建 Secret；
- **Secret 独立创建**：真实 Secret 由 `kubectl create secret` 或 CI 变量注入，不随仓库和 kustomize 下发；
- **构建/部署凭据不随 kustomize 下发**：`harbor-push`、`gitops-token`、`codeup-credentials` 等不在 kustomization 的 resources 里，由集群单独创建；
- **敏感内容走文件挂载**：dockerconfig、webhook config、证书通过 Secret volume 挂载，不写进镜像或 values；
- **非明文哈希例外**：ArgoCD 管理员密码以 bcrypt 哈希保存，不可逆，不属于明文凭据。

#### 生产级改进

项目目前的做法是“值不进仓库 + 手工/CI 创建 Secret”

现在稍微有点规模的公司，主流做法是**外部集中管理密钥 + External Secrets Operator（ESO）同步进集群**：密码原件统一放在 Vault（开源的密钥管理服务，密码、证书、AK 这类敏感值集中存进去，按路径控制谁能读、谁在什么时候读过都有审计；也可以换成云厂商的 KMS 凭据管家，ESO 侧用法基本一样），集群里只跑 ESO，按 Git 里的 `ExternalSecret` 声明定时把值同步成普通 K8s Secret：

- **Vault 是唯一真源**：按 `prod/<应用>/<凭据组>` 组织 KV，改密码、轮换只操作 Vault；Git 里只留指向路径的 `ExternalSecret` 声明，连密文都不入库。etcd 里的 K8s Secret 变成 ESO 同步出来的副本，不再是人工维护对象。
- **ESO 用 Kubernetes 认证读 Vault**：ESO 拿自己的 ServiceAccount JWT 到 Vault 的 kubernetes auth 换短期 token，Vault role 绑定“哪个命名空间的哪个 SA 才能读哪个 path”，集群里不放 Vault token 或静态 AK，读取权限只到指定路径：

```sh
# Vault 侧：只允许 ESO 的 SA 读 prod/micro-bl 下的键
vault policy write eso-micro-bl - <<EOF
path "kv/data/prod/micro-bl/*" { capabilities = ["read"] }
EOF
vault write auth/kubernetes/role/eso-micro-bl \
  bound_service_account_names=external-secrets \
  bound_service_account_namespaces=external-secrets \
  policies=eso-micro-bl
```

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: vault-prod
spec:
  provider:
    vault:
      server: https://vault.internal:8200
      path: kv
      version: v2
      auth:
        kubernetes:
          mountPath: kubernetes
          role: eso-micro-bl
          serviceAccountRef:
            name: external-secrets
            namespace: external-secrets
```

- **ExternalSecret 声明“要哪个 path、同步成哪个 Secret”**：

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: micro-bl-credentials
  namespace: micro-bl
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-prod
    kind: ClusterSecretStore
  target:
    name: micro-bl-credentials
  dataFrom:
    - extract:
        key: prod/micro-bl/credentials
```

Vault 里这 6 个键保持和现有键名一致（`APP_JWT_ACCESS_TOKEN_SECRET`、`APP_DATABASE_PASSWORD` 等），`extract` 会把整组键原样展开成 Secret 的 data，业务 chart 的 `existingSecret: micro-bl-credentials` 和 `envFrom.secretRef` 完全不用改。键名不一致的（`tempo-s3` 的 `accessKey`/`secretKey`、`grafana-admin` 的 `adminPassword`）用 `data` 逐项 `remoteRef.property` 映射。MinIO 同组凭据在三个命名空间各一份的场景，改成三个 namespace 各写一个 `ExternalSecret` 指向同一个 Vault path，由 ESO 各自同步，不再靠人手保证一致。

- **轮换与生效**：改 Vault 后，ESO 在下一个 `refreshInterval` 更新 K8s Secret，但 `envFrom` 注入的环境变量不会让 Pod 自己重启。项目 Deployment 的 `checksum/secret` 算的是 chart 内 `secret.yaml` 的渲染结果，prod 走 `existingSecret` 时该模板渲染为空，hash 不会随外部 Secret 变化，所以生产上要配合 Reloader（监听 Secret 变更自动触发滚动重启）；数据库密码这类消费方和提供方都要改的，走“新旧密码并存过渡”的轮换顺序，避免 ESO 更新 Pod 重启的窗口里连不上。
- **审计与权限**：Vault 开 audit log，能查谁在什么时候读了哪个 path；写权限只给密钥管理员，ESO 只有读权限。
- **引导顺序**：ESO 读 Vault 依赖 SA JWT，要先装 Vault、配好 kubernetes auth 和 role、再装 ESO，最后 apply `ExternalSecret`；在这之前仍可用 `kubectl create secret` 作为 bootstrap 兜底，业务 chart 的引用方式不变。

## 压测和混沌工程

### 压测（k6）

压测脚本和 Job 在 `chaos/loadtest/`：`k6-read.js` 支持 smoke / ramp / extreme / spike / breakpoint / limit / background 场景，`k6-write.js` 测点赞写，`k6-job.yaml`、`k6-extreme-job.yaml`、`k6-background-job.yaml` 是在集群内跑的 Job。测试从集群内直打 `istio-ingress.istio-system`（Host 头 `120.55.117.70`），不走公网 SLB/Cloudflare；用 `VIDEO_ID_POOL=1-201` 随机视频 ID 打散 Kafka 分区。

| 轮次 | 场景 | 结果 | 发现/处理 |
|---|---|---|---|
| 第一次 | ramp 10→150 rps，7m30s | 30,447 请求，失败 14.83%，p95 923ms | 服务间 gRPC 全 500：端口名写成 `user-rpc`/`video-rpc`，Istio 没识别出这是 gRPC，按普通 HTTP/1.1 转发，导致 gRPC 的 HTTP/2 连接被 Envoy 重置；把端口名改成 `grpc-<svc>` 后恢复 |
| 第二次（修复后） | 同上 | 30,446 请求，**0 失败**，checks 100%，avg 155ms / med 3.47ms / p95 928ms | `/api/v1/video/detail` 约 1s：Tempo 显示根 span 1s 但子 span 都在 5ms 内，定位到 `kafka.Writer{Async:false}` 未设 `BatchTimeout`，kafka-go 默认等 1s 才 flush；改成 10ms 后详情延迟回落 |
| 第三次 breakpoint | 100→3000 rps，13m | 1,262,999 请求，5 失败（99.99%），avg 15ms / med 8.68ms / p95 48ms / max 275ms | 用户侧无拐点；内部 video/user HPA 已到 6/6、MySQL 连接 124/151；|
| 第四次 limit | 2000→8000 rps，约 6m | 1,644,146 请求，**60.15% 失败**，p95 2.19s，max 60s，k6 dropped 125,853 | 主因是快速扩容时 MySQL 连接被拒（6 万+ `connect: operation not permitted`），Cilium 身份/网络策略在新 Pod 大批创建时尚未收敛；次因 k6 生成器 6000+ 档到顶。结论：当前配置实用上限约 **3000～4000 rps** |

压测还暴露了网关重试放大：VirtualService `retries.attempts=2` 在饱和时把一次超时变成 3 次请求（同一条 trace 出现 3 个 `GET /api/v1/video/list` span），延迟和 DB 压力被放大；生产应限制重试次数并配合重试预算/熔断/入口限流。

### 混沌工程（Chaos Mesh）

Chaos Mesh 已安装（控制面 Pod 排除 master），实验清单在 `chaos/experiments/`，用 `k6-background-job` 以 80 rps 跑 30 分钟背景流量，逐个注入故障观察指标与恢复：

| 实验 | 注入方式 | 结果 | 结论 |
|---|---|---|---|
| video CPU stress | StressChaos 对 video 单 Pod 打 90% CPU，5m | 单 Pod CPU 1812m（Pod cgroup 内 throttling），KEDA 触发扩容；因 maxReplicas 仍是 12，实际扩到 12 而非预期 6 | KEDA CPU 扩缩容生效；实验前要把 `maxReplicas` 复位到 6 |
|  video→MySQL 延迟 | NetworkChaos 对 video→MySQL 双向 200ms 延迟，3m | video P99 4.9s、5xx 46.5%；`context deadline exceeded` 13,944 条；MySQL 连接峰值 94/151，不是连接耗尽 | 多条串行 DB 查询把延迟放大，超过请求 deadline，“只慢不坏”变成大量 5xx，说明应用超时预算不足 |
|  worker-counters pod-failure | PodChaos 让 worker-counters 全部不可用 2m | Kafka lag 0→1277（6 分区各约 200），KEDA 补起新 worker Pod 继续消费；读接口正常 | 异步解耦成立；pod-failure 只影响注入时已有 Pod，HPA 新建 Pod 不受影响；80 rps 下 lag 信号偏小，需 150 rps 或更久注入 |