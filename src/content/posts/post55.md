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
   - `platform-infra`（sync-wave 0）同步 Istio Gateway/VirtualService 等基础设施；
   - `apps-micro-bl`（sync-wave 2）同步业务 Helm chart；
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
