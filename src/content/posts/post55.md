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