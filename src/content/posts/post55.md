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

## CIDR：`0.0.0.0/0`不是生产配置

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

## EIP、内网 CLB、公网 CLB 的实际用法

### 三条典型路径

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

### 管理组件 UI 不适合用 NodePort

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

## Terraform state：本地文件必须换成远端存储 + 锁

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

## RAM 策略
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

## 如何进行模块化

### 当前结构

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

### 什么时候才值得拆模块

- 出现 dev/staging/prod 多套环境，或者多个集群复用同一套网络/入口模式。
- 网络、计算、入口由不同团队维护，需要独立 state 和权限边界。
- 这套 Terraform 要被其他项目复用。
- 资源数量涨到几百个，plan 明显变慢，单文件超过几千行。

### 如果以后要拆，怎么拆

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

## 集群资源安装策略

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

## 从 terraform apply 到全部组件就绪

### 整体顺序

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
   - `platform-infra`（sync-wave 0）同步 Istio Gateway/VirtualService 等基础设施；
   - `apps-micro-bl`（sync-wave 2）同步业务 Helm chart；
   - 业务 Pod 全部 Ready 后，入口开始正常转发。

前置 Secret 必须提前创建：`micro-bl-credentials`、`mysql-credentials`、`redis-credentials`、`minio-credentials`、`harbor-credentials`、`harbor-pull`、`grafana-admin`、`tempo-s3`。缺一个，对应组件就会停在 `CreateContainerConfigError` / `ImagePullBackOff`。

### Pod 内部顺序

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

# Istio

## 入口链路和资源分工

外网请求进来是四层转发加七层终止：浏览器或 Cloudflare → 公网 CLB `443/TCP` → 节点 `30443`（NodePort）→ Cilium → `istio-ingress` Pod → Gateway 监听器 → VirtualService 路由 → Service/Pod。公网 CLB 只做 TCP 透传，不解 TLS、不看 Host，TLS 在 Istio Gateway 终止。

`istio-ingress` 不是 CRD，是 Helm release 的名字（Deployment + NodePort Service）；`Gateway` 是配置这份 Envoy 的 CR，通过 label `istio: ingressgateway` 选中它。资源分工如下：

| 资源 | 管什么 | 本项目 |
|---|---|---|
| `istio-ingress`（Deployment/Service） | Envoy 数据面；NodePort 30080/30443 | Helm release，istio-system |
| `Gateway` | 监听端口、Host、TLS 终止和证书 | `micro-bl-gateway`，istio-system；HTTP 80 + HTTPS 443 |
| `VirtualService` | 路由匹配、超时、重试、重定向 | `micro-bl`，micro-bl；GET 重试、上传 1800s |
| `DestinationRule` | 连接池、熔断、负载均衡、TLS 发起 | user/video/interaction/web 四份 |
| `EnvoyFilter` | 直接补 Envoy 配置 | 网关本地限流 200/s per Pod |
| `PeerAuthentication` | 网格 mTLS 模式 | mesh 级 STRICT |
| `AuthorizationPolicy` | L4/L7 授权（Istio RBAC） | 目前未启用 |

### 网关转发走 EDS 吗

走。对 Kubernetes Service，istiod 监听 Service 和 EndpointSlice，把 endpoint 列表通过 EDS 推给 Envoy；Envoy 直接连 Pod IP，不先连 Service ClusterIP，所以按 endpoint 做负载均衡、重试、熔断和 mTLS 都在 Envoy 这一层生效。验证用 `istioctl proxy-config endpoints <gateway-pod> -n istio-system`，能看到每个 cluster 的 Pod IP。

例外是“没有 Kubernetes endpoint 的目标”：集群外域名、ExternalName、没有 selector 的 Service，EDS 给不出 endpoint，要靠 `ServiceEntry` 注册，或者走 Passthrough/ORIGINAL_DST。网关到业务 Service 是 EDS；网关到网格外的 MinIO 仍然是 Kubernetes Service（有 endpoint），EDS 能给出 Pod IP，但 TLS 要另外用 DestinationRule 发起。

Cilium 不会因为 EDS 就被绕过：Envoy 发的还是 Pod IP 的包，Cilium 照样做 L3/L4 转发和 NetworkPolicy。

## Gateway / VirtualService / DestinationRule 的现有策略

Gateway 管入口，VirtualService 管路由，DestinationRule 管出口行为，三者别混。

- **Gateway**：`micro-bl-gateway` 在 istio-system，HTTP 80 和 HTTPS 443 两个 server；443 用 `SIMPLE` + `credentialName: temporary-demo-tls`，Host 是 `temporary-demo.xyz` 和 `*.temporary-demo.xyz`。Gateway 在 istio-system、VS 在 micro-bl，VS 的 `gateways` 必须写 `istio-system/micro-bl-gateway`，裸名会找不到。
- **VirtualService**：`hosts` 必须和 Gateway 的 hosts 对得上，否则返回 404 NR；`/` 前缀必须放最后，否则 `/api/v1/user` 会被它抢走。超时默认 30s，上传单独 1800s；重试只加在 GET，`attempts: 2`、`perTryTimeout: 5s`，POST/上传/点赞不重试——非幂等，重试会造重复数据。`perTryTimeout × (attempts+1)` 要小于外层 `timeout`，否则重试没机会发生。
- **DestinationRule**：四份 DR 都配了 `connectionPool` 和 `outlierDetection`。连续 5 次 5xx 摘除实例 30s，最多摘 50%；HTTP 连接池按服务调 `maxConnections`、`http1MaxPendingRequests`、`http2MaxRequests`。Envoy 只看 HTTP 状态码，项目业务失败返回 200+业务码，所以熔断和重试只对系统错误（5xx）生效，这是设计对齐，不是漏配。
- **限流**：EnvoyFilter 在网关的 HTTP connection manager 上挂 `local_ratelimit`，200 token/s per Pod；总限额等于网关副本数乘 200。扩容网关会等比放大总限额，这是已知偏差；要全局限流得另上 ratelimit 服务加 Redis。
- **灰度**：VS 支持 `route.weight`，但业务 Pod 还没有 `version` 标签，现在配了也只会在同版本间分，所以没启用。

## 外部服务访问

南北向：外部客户端 → 公网 CLB `443/TCP` → 节点 `30443` → Cilium → `istio-ingress` → Gateway → VS → Service。CLB 只做 TCP，不解 TLS、不看 Host；证书、SNI、Host 路由都在 Gateway/VS。媒体链路按 6.4 的方案走同一个 Gateway：`media.temporary-demo.xyz` 由单独的 VirtualService 转发到 `minio.middleware:9000`，Gateway 到 MinIO 这一段用 DestinationRule 发起 TLS（MinIO 在网格外，应用层单向 TLS）。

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

## 证书、TLS 模式与 SDS

两套 PKI，别混：

| 用途 | 签发 | 证书 | 消费 |
|---|---|---|---|
| 南北向入口 | Let's Encrypt + Cloudflare DNS-01 | `*.temporary-demo.xyz`，90 天 | Secret `temporary-demo-tls`（istio-system），Gateway `credentialName`，`SIMPLE` |
| 网格内 mTLS | cert-manager `micro-bl-ca` 根 → `istio-ca` 中间 CA（1 年） | 每个工作负载一张 SVID，默认 24h 轮换 | `cacerts` Secret → istiod 签发 → SDS 推给 Envoy |

内部 CA 的链路是：cert-manager 先签 `istio-ca`（中间 CA），`istio-cacerts-sync` CronJob 把 `tls.crt/tls.key/ca.crt` 翻译成 `cacerts` 的 `ca-cert.pem`、`ca-key.pem`、`root-cert.pem`、`cert-chain.pem`，istiod 用中间 CA 给 sidecar 和 gateway 签 SVID；根证书只做信任锚，不进证书链。CA 变了 CronJob 会重启 istiod，工作负载不用重启。入口网关自己的服务端证书来自 `credentialName` 指向的 Secret，它作为客户端访问业务时的证书来自 istiod 签的 SVID，两个不是一回事。

**TLS 模式**：

| 模式 | 含义 | 本项目 |
|---|---|---|
| `SIMPLE` | 只出示服务端证书，不验客户端 | Gateway 443，浏览器到网关 |
| `MUTUAL` | 双向证书，要客户端证书 | 未用；外部系统要求 mTLS 入口时才用 |
| `PASSTHROUGH` | 不终止 TLS，按 SNI 转发 | 未用；需要端到端 TLS 到后端时用 |
| `AUTO_PASSTHROUGH` | Istio 按 SNI 自动路由，不用显式 VIP | 未用；多集群/高级场景 |
| `ISTIO_MUTUAL` | Istio 自动签发、轮换的 mTLS | sidecar 到 sidecar 默认；DestinationRule 可显式写 |

南北向 TLS 和东西向 mTLS 是两层：前者在 Gateway 终止，后者由 `PeerAuthentication: STRICT` 在 sidecar 之间强制。`middleware` 和 `observability` 没有 sidecar，不受 PeerAuthentication 约束，走应用层 TLS。

**SDS**：Envoy 的 Secret Discovery Service。istiod 是 SDS server，把证书、私钥、根证书（`ROOTCA`）通过 xDS 推给 Envoy，业务容器里不挂证书文件，轮换也不需要重启 Pod。入口网关的 `credentialName` 也是由 istiod 的 ingress SDS 读取并下发。

**HTTP 跳转**：当前 Gateway 同时开了 80 和 443，没有 `httpsRedirect`，所以 `http://<EIP>:30080` 还能直接访问。生产应该只保留 443，在 Gateway 的 HTTP server 上加：

```yaml
servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts: ["*"]
    tls:
      httpsRedirect: true
```

返回 301 到 HTTPS。本项目证书用 DNS-01 签发，不依赖 80 端口做 HTTP-01，所以跳转不会影响续期。

**SNI 多证书**：一个 443 端口可以挂多个 HTTPS server，每个 server 用不同的 `hosts` 和 `credentialName`，Envoy 按 SNI 选证书；现在一张 `*.temporary-demo.xyz` 通配符覆盖了主站和 media，够用。以后有第二个域名或租户，就再加一个 server 和 Secret（Secret 必须在网关所在命名空间），不需要多开端口。要端到端 TLS、网关不解密，就用 `PASSTHROUGH`。

**TLS 终止和 CLB / externalTrafficPolicy**：TLS 在 Istio Gateway 终止，CLB 是四层 TCP 透传，所以 CLB 看不到 HTTP、做不了 WAF 和路径路由，健康检查也只能是 TCP 30443。网关 Service 是 NodePort，`externalTrafficPolicy` 没设，默认 `Cluster`：NodePort 可以把流量转到任意节点的网关 Pod，源 IP 可能被 SNAT 成节点 IP，网关日志里看不到真实客户端 IP。要保留客户端 IP 就设 `Local`，但要求每个节点都有网关 Pod（或 DaemonSet），并且接受 Local 模式下流量不均、滚动更新时可能丢连接；另一条路是 CLB 开 Proxy Protocol，或从 Cloudflare 的 `X-Forwarded-For` 取，但要配 `numTrustedProxies`，不能无条件信任 XFF。

## Istio RBAC：AuthorizationPolicy

Istio 的授权现在统一叫 `AuthorizationPolicy`；老版本的 `ServiceRole` / `ServiceRoleBinding` 已经废弃，不要再写。它在 Envoy 里执行，身份来自 mTLS 的 SPIFFE（`cluster.local/ns/<ns>/sa/<sa>`），也可以按 JWT claim、namespace、IP、方法/路径匹配；动作有 ALLOW、DENY、AUDIT、CUSTOM，ALLOW 是并集，DENY 优先。

现在的状态：一条 AuthorizationPolicy 都没有，用户认证还是业务 JWT 在做；业务 Pod 全部共用 `micro-bl-app` 这个 ServiceAccount，principal 完全一样，所以即使写 AP 也区分不了 user/video/interaction，只能做到“命名空间/SA”粒度。要按服务限制调用关系，得先给每个服务拆独立 SA。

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

JWT 也能进 AP，但要先有 `RequestAuthentication` 定义 issuer 和 JWKS；本项目 JWT 已经在业务层验，再在网格层验一遍只会重复，除非把认证整体上移到 Istio。边界也要记住：AP 只作用于注入了 sidecar 的 Pod，`middleware` 没有 sidecar，谁能连 3306/6379/9092 只能靠 Cilium NetworkPolicy；L7 的路径/方法/服务身份用 AP，L3/L4 的命名空间/IP/端口用 Cilium，同一意图不要两边各写一遍。

## 现状与差距

| 项 | 现在 | 生产要补 |
|---|---|---|
| 入口授权 | 无 AuthorizationPolicy | 默认拒绝 + 按 SA/路径放行；先拆每服务 SA |
| HTTP | 80/443 都开 | 80 强制 301 到 443，只暴露 443 |
| 证书 | 一张通配符证书 | 多域名/多租户按 SNI 拆证书 |
| 客户端 IP | externalTrafficPolicy 默认 Cluster | 需要时 Local/Proxy Protocol + numTrustedProxies |
| 出站 | ALLOW_ANY | REGISTRY_ONLY + ServiceEntry |
| 限流 | 每 Pod 200/s | 全局限流 + 用户级配额 |
| 灰度 | 无 version 标签 | 加 version + route.weight |
| 媒体链路 | 6.4 的 media VS/DR 待落地 | 补 media 的 VirtualService 和 DestinationRule |