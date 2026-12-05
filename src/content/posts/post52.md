---
title: 综合项目实践
published: 2026-12-05T20:11:23+08:00
description: 从业务代码设计到基础设施搭建，总结与改进，全链路实践
image: './images/a52.avif'
tags: [开源经历]
category: '计算机技术'
draft: false
lang: '中文'
---


# micro-bl 云原生全链路复盘：从 Go 业务到 GitOps、可观测性与混沌工程

## 0. 项目概览

| 维度 | 内容 |
|---|---|
| 业务 | Go + Gin + gRPC 的短视频后端：用户、视频、互动三个 HTTP/gRPC 服务，一个异步 worker（拆成两个 Deployment），一个 Nginx 前端 |
| 基础设施 | 阿里云杭州，Terraform 创建 VPC / 6 台 ECS / 2 个 SLB / EIP / RAM；Ansible 安装 kubeadm 集群 |
| 集群 | Kubernetes 1.32，Cilium 1.18（eBPF 替代 kube-proxy），Istio 1.30，Harbor，Tekton，ArgoCD，KEDA，Chaos Mesh |
| 可观测 | OpenTelemetry Collector（gateway + agent）、Prometheus Operator、Loki、Tempo、Grafana、Alertmanager + 钉钉 |
| 存储 | MySQL 使用阿里云 ESSD 云盘，Redis / Kafka / MinIO 使用 local-path；Tempo 数据落 MinIO |
| 验证结果 | 读路径 3000 rps 下 99.99% 成功、p95 48 ms；快速极限压测在 6000 rps 档触顶，实用上限约 3000～4000 rps |

这个项目最有价值的部分不是「组件都装上了」，而是三件事：

1. **链路是通的**：一次代码提交能自动构建 5 个镜像、回写 GitOps 仓库、被 ArgoCD 同步到集群。
2. **问题是自己找出来的**：压测和混沌暴露了 gRPC 端口命名、Kafka 批超时、单分区热点、扩容竞态、慢依赖放大等真实问题。
3. **观测能闭环**：指标发现异常，trace 定位到具体 span，日志解释原因。

整体架构可以压缩成一张图：

```text
客户端 / Cloudflare
   │ HTTPS / HTTP
   ▼
公网 SLB:443 ──► 节点 30443 ──► istio-ingressgateway
                                   │ Host/Path 路由、限流、重试、mTLS
                                   ▼
                 ┌─────────────────┼─────────────────┐
                 ▼                 ▼                 ▼
              user-svc         video-svc        interaction-svc
                 │ gRPC             │ gRPC             │ gRPC
                 └─────────────────┼─────────────────┘
                                   ▼
              ┌────────────────────┼────────────────────┐
              ▼                    ▼                    ▼
            MySQL                Redis                Kafka
         （ESSD 云盘）        （缓存/计数）        （异步事件）
                                                        │
                                          ┌─────────────┴─────────────┐
                                          ▼                           ▼
                                   worker-counters             worker-transcode
```

基线 Pod 数是 11 个：user/video/interaction 各 2，worker-counters 2，worker-transcode 2，web 1；HPA 最低副本为 2，压测时会按 CPU/lag 扩容。成本方面：3 台 2C4G（0.225 元/h）+ 3 台 8C16G（0.9 元/h）+ 云盘/流量，约 4.1 元/h、99 元/天。

---

## 1. 业务系统与关键设计

### 1.1 业务形态与代码结构

业务仓库是单体仓库、多进程部署，目录大致如下：

```text
server/
├── cmd/
│   ├── user/          # HTTP 8081 / gRPC 9081
│   ├── video/         # HTTP 8082 / gRPC 9082
│   ├── interaction/   # HTTP 8083 / gRPC 9083
│   └── worker/        # 无对外端口，消费 Kafka
├── internal/
│   ├── user/          # handler / service / repository / router
│   ├── video/
│   ├── interaction/
│   └── worker/
├── pkg/
│   ├── appboot/       # 统一启动骨架
│   ├── httpx/         # Gin 中间件、统一响应、日志
│   ├── grpcx/         # gRPC server/client、拦截器
│   ├── kafkax/        # producer / consumer 封装
│   ├── otelx/         # OTel 初始化、trace-log 关联
│   └── ...
└── configs/config.yaml
```

| 服务 | 职责 | 依赖 |
|---|---|---|
| user-svc | 注册登录、JWT、验证码、资料/头像、关注粉丝、个人主页聚合 | MySQL `feed_user`、Redis、video gRPC |
| video-svc | 上传、转码状态、详情、公开列表、分区排行、删除 | MySQL `feed_video`、Redis、MinIO、Kafka、user gRPC |
| interaction-svc | 点赞/取消、评论、评论点赞 | MySQL `feed_interaction`、Redis、Kafka、video/user gRPC |
| worker | 消费转码、播放/点赞/评论计数并回刷 DB，重建热度 ZSet | MySQL、Kafka、Redis、MinIO |
| web | Nginx 静态前端 | video/user/interaction API |

每个服务只连自己的库，跨服务数据一律走 gRPC，不跨库查询。这一条边界让服务可以独立扩缩容，也让故障隔离更清晰。

**对外 API 约定**：

| 约定 | 值 |
|---|---|
| 路由前缀 | `/api/v1` |
| 成功 | HTTP 200 + 业务码 `code=3` |
| 业务失败 | HTTP 200 + 业务码 `code=4` |
| 系统错误 | HTTP 500 |
| access token | 请求头 `x-access-token` |
| refresh token | Cookie `x-refresh-token` |
| 列表分页 | 游标（cursor），不用 offset |
| 上传 | multipart，单文件上限 1GB |

业务失败也返回 HTTP 200，是为了让「业务语义错误」和「系统故障」在监控上可区分：5xx 只代表真正的系统错误，业务码由应用指标和日志统计。这个约定会影响 Istio 熔断、重试和告警的设计，后面会反复提到。

### 1.2 关键设计点

**统一启动骨架**：`pkg/appboot` 把配置加载、OTel、MySQL、Redis、Kafka、MinIO、JWT、双端口监听和优雅停机收敛到一处。三个 HTTP 服务只在 `cmd/*/main.go` 里注入自己的 router 和依赖，避免每个服务重复写启动逻辑。

**配置覆盖**：`configs/config.yaml` 里所有可变项都写成 `${APP_XXX:-默认值}`，容器里通过 ConfigMap/Secret 注入环境变量。这样同一份代码可以本地跑、也可以在集群里跑，不需要维护多份配置。

**gRPC 作为内部边界**：user 查视频、video 查作者、interaction 查视频和用户，全部走 gRPC。对外只暴露 HTTP，内部不暴露数据库。gRPC 端口名必须让 Istio 识别为 HTTP/2，这一点后面踩过坑。

**缓存与计数分离**：视频列表、详情、用户信息走 Redis 缓存；播放量、点赞数先写 Redis 计数，再通过 Kafka 异步回刷 MySQL。读路径追求低延迟，写路径允许最终一致。

**异步 worker 拆分**：同一个 worker 镜像通过 `APP_WORKER_MODE` 分成两个 Deployment：

- `worker-counters`：消费播放/点赞/评论三个计数 topic，并跑热度 ZSet 重建 cron
- `worker-transcode`：消费转码 topic，跑 ffmpeg

拆分的原因是两者负载画像完全不同：计数是高频小消息，转码是 CPU 密集长任务。拆开后 KEDA 可以按各自的 Kafka lag 独立扩缩容，不会因为转码积压把计数消费者一起扩容。

**鉴权**：JWT access token 15 分钟、refresh token 7 天；access token 放请求头 `x-access-token`，refresh token 放 HttpOnly Cookie。登录/注册需要图形验证码，演示环境可以通过 `APP_SKIP_CAPTCHA` 关闭。

### 1.3 可观测性如何体现在代码里

可观测性不是部署完 Prometheus 才开始的，业务代码里要有三个东西：trace、结构化日志、业务指标。

**Trace**：`pkg/otelx` 统一初始化 OTLP exporter，HTTP（Gin）、gRPC、GORM、Redis 都有对应的 OTel instrumentation；Kafka 没有自动 span，而是在 producer 里把当前 traceparent 注入消息头，worker 消费时续接同一条 trace（`pkg/kafkax/producer.go`）。一次请求从进入 Gin 开始生成 trace_id，后续的 gRPC 调用、SQL、Redis 命令都会成为它的子 span。

**日志**：`httpx` 的日志中间件把 `trace_id`、`span_id`、`path`、`status`、`cost` 写进 zap 的 JSON 字段。日志直接输出到 stdout，由集群里的 OTel agent 采集，业务不负责推送日志。这样日志和 trace 共用同一个 trace_id，才能在 Grafana 里互相跳转。

**业务指标**：代码里定义了 `video_upload_total`、`video_transcode_total`、`kafka_publish_total`、`auth_login_total`、`counter_flush_lag_seconds` 等指标，通过 OTLP 推给 collector。业务侧不暴露 `/metrics`，避免每个 Pod 再开一个抓取端点。

**SLO 指标**：Prometheus 侧用 recording rule 从上述指标派生 `slo:process:ratio5m/1h`、`slo:upload:ratio5m/1h`、`slo:transcode:ratio5m/1h`，把「业务成功率」变成可告警的时间序列。

### 1.4 修过的业务与配置 Bug

| Bug | 现象 | 根因 | 修复 |
|---|---|---|---|
| protobuf 启动 panic | 服务启动即崩溃，日志指向 proto 注册 | 生成的 `pb.go` raw descriptor 长度字节与 `.proto` 不一致 | 重新生成并修正 descriptor（`b475ad4`） |
| 详情接口 p95 ≈ 1s | 缓存全命中仍然慢，trace 显示时间花在 Kafka 发布 | kafka-go `Writer` 默认 `BatchTimeout=1s`，低流量下每批等满 1s | 设置 `BatchTimeout: 10ms`（`be018ee`），detail p95 1008ms → 21ms |
| 镜像构建慢/失败 | apk/npm 拉取超时 | Dockerfile 使用境外源 | 换国内源 |
| 首次压测 14.83% 失败 | `/api/v1/user/videos` 大量 500，日志 `error reading server preface` | Deployment/Service 端口名写成 `video-rpc`，Istio 当成 HTTP/1.1 转发 gRPC | 端口名统一改为 `grpc-<svc>`|
| ArgoCD 一直 OutOfSync | interaction 同步报错 | `grpc-interaction` 16 字符，超过 K8s 端口名 15 字符上限 | 模板截断为 `grpc-interact`（`aca9b70`） |

前四个是业务/配置层的问题，最后一个说明「基础设施声明也要遵守 K8s 的字段约束」，不是 YAML 写出来就一定能 apply。

### 1.5 一次 HTTP 请求的完整链路

以公开接口 `GET /api/v1/video/list` 为例：

1. 客户端请求 `120.55.117.70:30080`，Host 为入口 EIP。
2. 请求进入 `istio-ingressgateway`，Gateway 按 Host/端口匹配，VirtualService 把 `/api/v1/video/*` 路由到 `video` Service。
3. Envoy sidecar 按 mTLS 把请求转发给 video Pod（网格内 STRICT）。
4. video 的 Gin 路由命中 `video/list` handler，鉴权中间件解析可选的 access token。
5. service 层先查 Redis 列表缓存；命中则直接组装响应，未命中才回源 MySQL `feed_video.videos`，并按游标分页。
6. 列表项需要作者信息时，通过 gRPC 调 `user-svc` 的 `GetUser`，而不是直接查 `feed_user`。
7. 响应按统一格式返回：HTTP 恒 200，业务成功 `code=3`，业务失败 `code=4`，系统错误才返回 500。
8. 整条链路的 span、访问日志和指标都带同一个 trace_id；P95/P99 由 Istio 和 spanmetrics 两套指标分别观测。

详情接口 `GET /api/v1/video/detail` 多两步：Redis `hgetall` 读视频缓存、`hincrby` 增加播放量，然后向 Kafka 发布 `video.playcount` 事件。播放量是最终一致的，不应该阻塞用户响应——这正是后来把 Kafka 批超时从 1s 改成 10ms 的原因。

### 1.6 数据模型、缓存与一致性

业务上围绕五个领域：用户、视频、点赞、评论、关注。每个服务只拥有自己的库，跨域数据走 gRPC；点赞、关注这类关系表用唯一键保证「同一个人对同一个对象只有一条记录」，重复请求不会重复插入，计数回刷仍需额外幂等。

**分页**：视频列表用游标分页（按 id/创建时间），不用 offset。深分页时 offset 越翻越慢，而且数据插入会导致重复/漏项；游标分页的代价是不能随机跳页，但短视频 feed 本来就不需要。

**缓存**：列表、详情、用户信息都是 cache-aside。视频详情用 Redis Hash 存静态字段，动态计数用 `HSETNX` 回填，避免覆盖 `HINCRBY` 的并发递增（`repository_videocache.go`）。设计上应该覆盖穿透、击穿、雪崩三类问题，但当前只做了基础 cache-aside：

- 空值缓存（防穿透）：未实现；
- 热点 key 单飞/互斥（防击穿）：未实现；
- TTL 随机抖动（防雪崩）：未实现。

这些是生产化要补的。更新策略是先写 DB 再删除缓存，而不是更新缓存；删除失败由下一次读回源兜底。

**计数一致性**：播放/点赞/评论数先 `HINCRBY` 到 Redis，再发 Kafka 事件，worker 批量回刷 MySQL。Kafka 是至少一次投递，所以回刷必须幂等（唯一键 / upsert / 版本号），否则重试会重复累加。`counter_flush_lag_seconds` 指标衡量「Redis 计数多久没落到 DB」，SLO 规则用它做账龄告警。

**热度 ZSet**：定时任务重建排行榜，重建时用分布式锁避免多副本同时跑；重建期间读旧 ZSet，完成后原子切换，避免读到半成品。

**取舍**：用户资料、视频元数据要求强一致；播放量、点赞数、排行榜接受最终一致。这个边界必须在代码里写清楚，否则会出现「点赞成功但列表里数字没变」的困惑。

当前实现还有一个已知缺口：Kafka 发布失败会进内存环形缓冲重试，进程崩溃时缓冲里的少量事件会丢；没有 outbox 表，属于演示环境可接受、生产必须补的部分。

### 1.7 技术选型与替代方案

| 选择 | 主要替代 | 为什么选它 | 代价 |
|---|---|---|---|
| Cilium | Calico / Flannel | eBPF 替代 kube-proxy，大集群避免 iptables 规则膨胀，Hubble 自带流量观测 | 学习曲线陡，排障要懂 eBPF/Hubble |
| Istio | 不用网格 / Envoy Gateway | L7 路由、重试、连接池、mTLS、统一指标是刚需 | sidecar 资源与延迟，配置复杂度高 |
| Tekton | Jenkins / GitHub Actions | 流水线本身也是 K8s 资源，和集群同生命周期，易做 GitOps | 自建维护成本高，UI/生态不如 Jenkins |
| ArgoCD | Flux | app-of-apps、UI、AppProject 权限模型直观，适合演示与教学 | 默认权限较宽，需要额外 RBAC |
| KEDA | 原生 HPA | worker 必须按 Kafka lag 扩容，CPU 指标对消费积压不敏感 | 多一层组件，ScaledObject 配置有坑 |
| Kafka | RabbitMQ | 高吞吐、可回放、分区并行，适合计数/转码事件 | 运维复杂，单 broker 时副本因子受限 |
| Redis ZSet | MySQL 排序 | 排行榜 O(logN) 更新与范围查询，延迟低 | 需要重建与持久化策略 |

选型的原则不是「哪个最先进」，而是「当前规模下哪个成本最低、故障时最容易解释」。比如 Kafka 在单 broker 下并不高可用，但它的可回放特性让计数链路可以重放验证，这是 RabbitMQ 不容易做到的。

### 1.8 上传与转码链路

短视频的核心写路径是「上传 → 转码 → 可播放」，它的链路比列表/详情更长：

1. 客户端先登录拿 access token，再以 multipart 调 `POST /api/v1/video/upload`。单文件上限 1GB；VirtualService 给上传单独设了 1800s 超时且**不重试**——重试会产生重复视频。
2. video-svc 把原始文件写入 MinIO 的 `micro-bl` 桶，在 `feed_video` 插入一条 `status=transcoding` 的记录（带上源文件 key，供 worker 下载和失败重试），然后向 Kafka `video.transcode` 发布任务，key 是 video_id。
3. 接口立即返回 video_id；客户端轮询 `GET /api/v1/video/upload/status`，而不是同步等待 ffmpeg。
4. worker-transcode 下载源文件 → ffmpeg 按 `libx264 + crf 23 + preset medium` 转码（超时 1800s）→ 截帧生成封面 → 上传到 `video/{id}.mp4` 和 `cover/{id}.jpg` → 更新 DB 为 `status=published`。
5. 失败时清理临时对象、保留记录，`video_transcode_total{result="failed"}` 上升；尾部采样对转码失败 trace 100% 保留，方便从指标跳到 Tempo 看具体失败原因。

这条链路的取舍很明确：上传只负责「收下并排队」，转码完全异步。好处是上传接口不会被 ffmpeg 阻塞；代价是客户端要轮询状态，且 worker 挂掉时视频会停在待转码状态，需要 KEDA 按 lag 扩容和告警兜底。

---

## 2. project-infra：从云资源到集群

### 2.1 仓库结构与职责

`project-infra` 既是基础设施声明仓库，也是 ArgoCD 的 manifest 仓库：

```text
project-infra/
├── terraform/        # 阿里云资源
├── ansible/          # 节点初始化与集群安装
├── infra/            # 平台组件（Istio / Cilium / cert-manager / sealed-secrets / 中间件 values）
├── cicd/             # Tekton / ArgoCD / Harbor
├── observability/    # OTel / Prometheus / Grafana / Loki / Tempo
├── apps/micro-bl/    # 业务 Helm chart
├── chaos/            # Chaos Mesh 实验与压测脚本
└── README.md         # 部署 runbook
```

它和业务仓库的分工是：业务仓库只管源码和 Dockerfile，产出镜像；`project-infra` 管「镜像以什么版本、什么配置跑在集群里」。这个边界让回滚和发布都变成 Git 操作。

命名空间按职责隔离：

| 命名空间 | 内容 |
|---|---|
| `micro-bl` | 业务服务、worker、web、HPA/ScaledObject |
| `middleware` | MySQL / Redis / Kafka / MinIO |
| `observability` | OTel Collector、Prometheus、Alertmanager、Grafana、Loki、Tempo |
| `platform-system` | Harbor、Tekton（Pipeline/Task/Trigger） |
| `argocd` | ArgoCD 控制面与 Application |
| `istio-system` | istiod、ingressgateway、Gateway/VirtualService 等 Istio CR |
| `chaos-mesh` | Chaos Mesh 控制面与实验对象 |
| `cert-manager` | cert-manager 与根 CA |
| `kube-system` | Cilium、CoreDNS、metrics-server、sealed-secrets controller |

关键端口：

| 端口 | 用途 |
|---|---|
| 22 / 6443 | SSH / apiserver（EIP） |
| 30003 | Harbor HTTPS |
| 30080 / 30443 | Istio ingress HTTP / HTTPS |
| 30081 | Tekton EventListener（GitHub webhook） |
| 30082 | ArgoCD |
| 30300 | Grafana |
| 30333 | Chaos Mesh Dashboard |
| 30400 | Hubble UI |
| 30900 | MinIO API |

### 2.2 Terraform：资源层

Terraform 按资源类型拆文件，而不是按环境拆：

| 文件 | 内容 |
|---|---|
| `network.tf` | VPC、交换机、安全组（22/6443/30003/30080/30443/30081/30082/30300/30333/30400/30900） |
| `instances.tf` | 3 master（2C4G）+ 3 worker（8C16G），固定私网 IP 10.0.1.10-12 / 10.0.1.20-22 |
| `slb.tf` | 公网 SLB（TCP 443 → 节点 30443）、内网 SLB（6443，预留给 apiserver） |
| `eip.tf` | 入口 EIP，绑定到入口 SLB/节点 |
| `ram.tf` | ECS 的 RAM 角色，供 CSI 云盘等组件使用 |
| `inventory.tf` + `templates/inventory.tpl` | 渲染 `ansible/inventory/hosts.ini` |
| `outputs.tf` | master/public IP、EIP、SLB、worker IP、安全组等输出 |

几个关键取舍：

- **不用托管 K8s**：目的是把 kubeadm、Cilium、Istio、CSI 的安装过程完整走一遍，理解控制面和网络插件怎么协作。
- **3 master + 3 worker**：3 master 保证 etcd 三节点 quorum，SLB 后至少两台可用；3 worker 让反亲和、滚动更新和单节点故障时仍有容量。
- **固定私网 IP**：kubeadm、etcd、Cilium `k8sServiceHost` 都依赖稳定地址，避免重启后 IP 变化。
- **EIP 后置**：阿里云 EIP 不能指定地址，destroy 后重新 apply 很可能分配新 IP。因此所有涉及 IP 的地方都通过 `ansible/scripts/set-entry-ip.sh` 统一替换，不能在全量 apply 后跳过这一步。
- **内网 SLB 的取舍**：虽然创建了内网 SLB 6443，但实测 VPC 内 VIP 不可达；最终 `group_vars/all.yml` 把 `apiserver_endpoint` 覆盖成 `EIP:6443`，kubeadm 也按这个地址初始化。这是一个「资源建了但没用上」的真实案例。

Terraform 的 state 是 destroy 的唯一依据，必须保留；`outputs.tf` 同时生成 Ansible inventory，做到「资源创建完，Ansible 立刻能接管」。

版本基线固定在 `ansible/inventory/group_vars/all.yml`：

| 组件 | 版本 |
|---|---|
| Kubernetes | 1.32.13-1.1 |
| containerd | 1.7.29 |
| Helm | 3.16.4 |
| Cilium | 1.18.5 |
| metrics-server | 3.14.0 |
| KEDA | 2.21.1 |
| cert-manager | 1.21.3 |
| sealed-secrets | 2.22.0 |
| Istio | 1.30.6 |
| Harbor chart | 1.19.4 |
| ArgoCD chart | 10.18.0 |
| Chaos Mesh | 2.8.9 |
| 阿里云 CSI | 1.37.4 |

### 2.3 Ansible：文件、角色与协作

Ansible 的目录关系是：

```text
ansible/
├── inventory/
│   ├── hosts.ini              # Terraform 生成
│   └── group_vars/all.yml      # 版本、镜像源、组件开关、离线路径
├── playbooks/
│   ├── 00-preflight.yml        # 校验 inventory、数量、apiserver 地址
│   ├── 01-provision-nodes.yml  # common + containerd + kubernetes
│   ├── 02-bootstrap-kubeadm.yml# master init / worker join / 等待 Ready / 打污点
│   └── 03-install-bootstrap.yml# Harbor / Tekton / ArgoCD / cert-manager / sealed-secrets...
├── roles/
│   ├── common/                 # 内核参数、时间同步、基础包、hosts
│   ├── containerd/             # containerd + hosts.toml 镜像加速
│   ├── kubernetes/             # kubelet/kubeadm/kubectl、CNI 前置
│   ├── kubeadm_master/         # kubeadm init、跳过 kube-proxy、kubeconfig
│   ├── kubeadm_worker/         # join
│   └── bootstrap/              # 平台组件安装任务（按 include_tasks 拆分）
├── scripts/
│   ├── prefetch-offline.sh     # WSL 侧预下载 chart / release / 二进制
│   ├── prefetch-images.sh      # WSL 侧预下载容器镜像（OCI archive）
│   ├── push-images.sh          # seed worker 通过内网分发镜像并 ctr import
│   ├── probe-assets.sh         # 校验离线资产 SHA256
│   └── set-entry-ip.sh         # EIP 变化后批量替换 IP
└── files/                      # 离线资产（不入库）
```

角色之间是「按阶段串行」的关系：`01` 把机器变成可运行容器的节点，`02` 把它们组成集群，`03` 在集群上安装平台组件。`bootstrap` 角色内部再按组件拆任务：命名空间 → local-path → 阿里云 CSI → metrics-server → KEDA → Chaos Mesh → cert-manager → sealed-secrets → Istio → Harbor → Tekton → ArgoCD，每一步都等待前一步的 CRD/Webhook 就绪，避免「apply 成功但组件没起来」。

**控制面隔离**：`02` 结束时给 control-plane 打 `NoSchedule` 污点，只允许静态控制面 Pod（apiserver/etcd/controller-manager/scheduler）和 Cilium agent 落在 master。node-exporter、OTel agent、Chaos Mesh 都清空了对 control-plane 的 toleration，CSI 也排除 master。新增组件时必须检查 tolerations——很多 chart 默认容忍所有污点，不检查就会悄悄落到控制面。

### 2.4 集群拉起流程与网络问题

完整流程是：

```text
WSL（有代理）预下载
  ├─ prefetch-offline.sh：chart、release、二进制、apt key，约 24 个资产 / 91 MB
  └─ prefetch-images.sh：71+ 个容器镜像，OCI archive，约 5 GB
        │
        └─ WSL → seed worker：公网只上传一份 OCI archive
              │
              ├─ 01：节点初始化，安装 containerd，配置 hosts.toml 镜像加速
              ├─ push-images.sh：seed worker 通过 VPC 内网 HTTP:8899 分发到其余节点
              │     （master 只取 cilium*；时机在 01 之后、02 之前）
              ├─ 02：kubeadm init/join，Cilium 安装，节点 Ready
              └─ 03：存储 / metrics-server / KEDA / Chaos Mesh / cert-manager /
                    sealed-secrets / Istio / Harbor / Tekton / ArgoCD
                    ├─ 手工初始化 Harbor（项目、robot、harbor-push/pull）
                    ├─ 手工 helm install 中间件（MySQL/Redis/Kafka/MinIO）
                    ├─ kubectl apply 可观测栈（OTel/Prometheus/Grafana/Loki/Tempo）
                    └─ ArgoCD root app → apps-micro-bl 首次同步
```

为什么要在 WSL 预下载？节点直连 GitHub 的 TLS 会被中断（`OpenSSL unexpected eof`），docker.io/ghcr/quay 也经常超时。WSL 有代理，可以稳定下载；下载完成后先把 OCI archive 上传到 seed worker（公网只传一份），再由 seed worker 走同 VPC 内网分发到其余节点。这是国内环境做云原生项目必须面对的现实。

镜像进入集群后还要解决「每个节点都能拉到」的问题：要么分发 OCI archive 后 `ctr -n k8s.io images import`，要么在 `containerd/hosts.toml` 里配置国内镜像加速（docker.io → 1panel/daocloud、ghcr → ghcr.nju.edu.cn、quay/gcr/registry.k8s → daocloud）。`hosts.toml` 只影响 containerd 拉镜像，管不到容器内进程（BuildKit、Trivy、Skopeo），所以 CI 里还要单独配 CA 和国内源。

拉起过程中遇到的典型问题：

| 问题 | 根因 | 解决 |
|---|---|---|
| GitHub TLS 中断 | 节点直连 GitHub 被 reset | WSL 预下载 + `ghfast.top` 只读代理 |
| cert-manager chart 拉不到 | charts.jetstack.io 被 reset | 下载 GitHub tag 源码包，用本地 chart + release CRD |
| Cilium 起不来 | kube-proxy 被跳过，Service IP 尚不可用 | 显式配置 `k8sServiceHost: EIP` + `k8sServicePort: 6443` |
| MySQL 自签证书异常 | chart 版本字段写错（`certificatesSecret` vs `tls.existingSecret`） | 改用 `tls.existingSecret` |
| MySQL initdb 没跑 | PVC 已存在，初始化脚本不会重跑 | 手工执行 `01-databases.sql` |
| Kafka `__consumer_offsets` 建不出 | 单 broker 默认副本因子 3 | 设副本因子 1 + 手工创建 topic |
| KEDA fallback 报错 | 字段写错 | 改为 `fallback.replicas` |
| update-gitops 权限拒绝 | clone 后文件属主是 root | `chmod -R a+rwX repo` |

这些问题共同说明：**基础设施的「安装成功」不等于「可用」**，必须用业务请求、指标和日志验证。

### 2.5 自签 CA 与证书链

项目没有依赖公网 CA 做内部通信，而是用 cert-manager 建了一条内部信任链：

```text
micro-bl-ca（根 CA）
├── harbor-tls        Harbor HTTPS
├── istio-ca          Istio 中间 CA（cacerts）
├── mysql-tls         MySQL 服务端证书
├── redis-tls         Redis 服务端证书
├── kafka-tls         Kafka 服务端证书
└── minio-tls         MinIO 服务端证书
```

流程是：

1. cert-manager 创建根 `Certificate/micro-bl-ca`，同时生成 `micro-bl-ca` Secret（`ca.crt` + `tls.crt` + `tls.key`）。
2. 各组件用 cert-manager 签发叶子证书，写入对应命名空间的 Secret。
3. `internal-ca-distributor` CronJob 把根 CA 的 `ca.crt` 分发到 `micro-bl`、`middleware`、`observability` 等命名空间，形成 `internal-ca` ConfigMap。
4. `istio-cacerts-sync` CronJob 把根 CA + 中间 CA 装配成 istiod 需要的 `cacerts` Secret；必须在 istiod 首次启动前完成，否则 istiod 会自签一套根，和中间件形成两套信任锚。
5. 业务 Pod 把 `internal-ca` 挂到 `/certs/internal-ca.crt`，通过 `APP_*_TLS_CA_FILE` 指定；中间件服务端证书的 SAN 与 Service 名一致（如 `mysql.middleware`），客户端同时设置 `tls_server_name`。

这里都是单向 TLS：客户端校验服务端，服务端不要求客户端证书。Istio 网格内部是另一套 mTLS（STRICT），由 istiod 用中间 CA 签发工作负载证书，与「业务连中间件」的 TLS 相互独立。

MinIO 有一个细节：chart 的 `tls.existingCASecret` 指向的必须是根 CA，不能是叶子证书；并且需要同时提供 `ca.crt` 和 `tls.crt` 两个键，否则 Pod 会卡在挂载失败。这是实际踩过的坑。

### 2.6 凭据管理与 SealedSecret

凭据不随仓库分发。`infra/credentials/README.md` 定义了唯一的「凭据契约」：哪个 Secret、在哪个命名空间、有哪些键、谁消费。例如：

| Secret | 命名空间 | 键 | 消费者 |
|---|---|---|---|
| `mysql-credentials` | middleware | `mysql-password`、`mysql-root-password`、`mysql-replication-password` | MySQL chart |
| `micro-bl-credentials` | micro-bl | JWT、DB、Redis、MinIO 六个键 | 业务 chart `envFrom` |
| `harbor-push` | platform-system | `.dockerconfigjson` | Tekton 推镜像 |
| `gitops-token` | platform-system | `username`、`token` | Tekton 回写 manifest 仓库 |
| `codeup-credentials` | argocd | `url`、`username`、`password`、`type` | ArgoCD 拉仓库 |
| `dingtalk-webhook-config` | observability | `config.yml` | 钉钉告警转换层 |

**SealedSecret 的原理**：controller 在集群内生成一对非对称密钥，公钥可以公开；`kubeseal` 用公钥把明文 Secret 加密成 `SealedSecret` CR，密文与「名称 + 命名空间」绑定；controller 用私钥解密后还原成普通 Secret。私钥不出集群，仓库里只放密文，所以即使仓库泄露也拿不到明文。

项目安装了 sealed-secrets（chart 2.22.0），`infra/credentials/README.md` 里给了完整的 `kubeseal --controller-namespace kube-system --format yaml` 流程，使用 strict scope（绑定名称和命名空间）。不过实际部署时，部分 Secret 仍是手工 `kubectl create secret` 创建的——这是项目的一个不足：流程支持了，但没有全部落库。生产上应该把 SealedSecret 或 External Secrets Operator 作为唯一入口。

### 2.7 集群生命周期与灾备

这个项目是「用完即毁」的实验环境，生命周期管理本身也是设计的一部分：

- **销毁顺序**：先删业务和中间件的 PVC，再 `terraform destroy`。直接 destroy 会绕过 CSI 的 PVC 删除流程，留下按 `createdby=alibabacloud-csi-plugin` 标签标识的 ESSD 云盘。
- **状态保留**：Terraform state 必须备份，它是 destroy 和重建的唯一依据；当前用本地 state，生产应改成 OSS 远程后端 + state lock。
- **备份**：生产至少需要 etcd 快照、MySQL 全量/增量备份、PVC 快照、对象存储版本控制。当前 etcd 已配小时级本机快照（第一台 master 的 cron，保留 24 份，防「手滑」但不防节点/集群毁灭）；MySQL、PVC 和对象存储没有自动备份，这是明确的不足——无状态层可以靠 GitOps 重建，有状态数据无法重建。
- **重建顺序**：`terraform apply` → 替换 EIP（`set-entry-ip.sh`）→ `00/01/02` → `03` → Harbor 初始化 → 中间件 → 可观测 → CI 首次构建 → ArgoCD 同步。证书分发和 istio cacerts 装配必须在 istiod 启动前完成，否则会出现两套根 CA。

---

## 3. 网络：Istio 与 Cilium

### 3.1 Istio 在项目里承担什么

Istio 由两部分组成：控制面 `istiod`（配置了资源配额和反亲和，为多副本/HPA 做准备；具体副本数由 chart 和环境决定）和数据面 sidecar/ingressgateway。安装时通过 `values-istiod.yaml` 配置了：

- `meshConfig.defaultProviders.metrics: [prometheus]`、`tracing: [otel-tracing]`：这是 Istio 1.18+ 的开关，只配 tracing 不配 metrics，sidecar 不会生成 `istio_requests_total`。
- `defaultConfig.tracing.sampling`：base 30%，prod 显式声明 30%。
- sidecar 资源配额，避免每个 Pod 的 sidecar 无限制占资源。
- `holdApplicationUntilProxyStarts: true`：等 sidecar 就绪后再启动业务容器，避免滚动更新时 Pod Ready 但代理未就绪导致 502。
- `accessLogFile: /dev/stdout` + JSON 编码：Envoy 访问日志由 OTel agent 采集进 Loki；同时 `enablePrometheusMerge: false`，因为业务没有 `/metrics` 端点，不需要把业务指标拼进 Envoy 的 stats。

**入口**：`istio-ingressgateway` 以 NodePort 暴露 30080（HTTP）和 30443（HTTPS），TLS 证书由 cert-manager 签发。Gateway CRD 里 HTTP 只匹配 Host `120.55.117.70`，HTTPS 匹配 `temporary-demo.xyz` 和 `*.temporary-demo.xyz`。

**路由**：VirtualService 按路径把 `/api/v1/user/*`、`/api/v1/video/*`、`/api/v1/interaction/*` 分到对应 Service。路由顺序敏感，写接口和读接口分开；重试只加在幂等 GET 上（`attempts: 2`、`perTryTimeout: 5s`、`timeout: 30s`），避免写请求被重复执行。这里有个容易忽略的约束：`perTryTimeout × (attempts+1)` 必须小于外层 `timeout`（5s × 3 = 15s < 30s），否则外层先超时，重试根本没机会发生。web 静态资源的 `/` 路由必须放最后，否则会抢走所有 API 前缀。

另外两个部署约束：Gateway 必须放在 `istio-system`（istiod 只在该命名空间查找），VirtualService 引用 Gateway 时必须带命名空间（`istio-system/micro-bl-gateway`），否则路由整条失效。

**连接治理**：DestinationRule 给 user/interaction 配 `maxConnections: 100`、video 配 `200`，并设置 `http1MaxPendingRequests`；outlier detection 只把 5xx 当不健康——因为业务失败是 HTTP 200 + 业务码，不能触发熔断。具体参数是连续 5 次 5xx 摘除 30s、最多摘除 50%，web 的阈值放宽到 10 次。

**限流**：EnvoyFilter 在 ingressgateway 的 HTTP Connection Manager 上挂本地令牌桶，每个 gateway Pod 200 tokens/s。没有用全局限流，是因为全局限流需要额外的 Redis 服务和配置，演示环境用本地限流足够；代价是 gateway 多副本时总量是 200 × 副本数。压测时临时调到 5000/20000，验证完恢复 200。

**mTLS**：网格内 `PeerAuthentication` 为 STRICT，服务之间必须用 sidecar 证书通信。这也意味着「绕过 sidecar 直连 Service」会被拒绝——压测时直连业务 ClusterIP 失败就是这个原因，最后改为走网关。

**哪些服务在网格里**：只有 `micro-bl` 命名空间的业务 Pod 注入 sidecar。中间件（MySQL/Redis/Kafka/MinIO）、可观测组件、Harbor/Tekton/ArgoCD 都不注入。原因是：

1. 中间件是 stateful 第三方组件，协议是 MySQL/Redis/Kafka 二进制协议，Istio 的 L7 能力用不上；
2. sidecar 会增加延迟和资源开销，数据库连接本来就追求低延迟；
3. 中间件已经有自己的 TLS 和 cert-manager 证书链，不需要再套一层 mTLS；
4. 中间件滚动/升级时，sidecar 生命周期会带来额外复杂度。

**Istio 的 RBAC**：项目目前没有落地 `AuthorizationPolicy`，只做了 STRICT mTLS 和统一的 `micro-bl-app` ServiceAccount（未绑定 Role、关闭 token 自动挂载）。因为所有业务服务共用一个 SA，要做按服务授权，需要先拆成每服务一个 ServiceAccount。这是不足：mTLS 只保证「加密和身份」，不保证「谁能调谁」。

### 3.2 Cilium 的作用与 NetworkPolicy

Cilium 在本项目里承担三件事：

1. **CNI**：给 Pod 分配 IP、维护路由。
2. **替代 kube-proxy**：`kubeProxyReplacement: true`，kubeadm init 时跳过 kube-proxy，ClusterIP/NodePort/LoadBalancer 的转发全部由 eBPF 完成。好处是避免大集群下几万条 iptables 规则带来的同步延迟和性能损耗。
3. **流量观测**：开启 Hubble relay + UI（NodePort 30400），可以按命名空间看服务之间的流量、allow/drop 和 drop reason。

Cilium 的配置里有一个关键点：kube-proxy 被跳过后，Cilium 启动前 Service IP 不可用，所以必须显式给 `k8sServiceHost`（入口 EIP）和 `k8sServicePort`（6443），否则 config 容器连 `10.96.0.1:443` 会超时，Helm `--wait` 直接失败。

**NetworkPolicy 现状**：项目目前没有真正 apply 任何 `NetworkPolicy` / `CiliumNetworkPolicy`，只有 README 里的设计说明。这是有意的取舍——先把东西跑通，再收口。但如果要生产化，这是必须补的一层，因为：

- 中间件不在网格里，Istio 的 AuthorizationPolicy 管不到 3306/6379/9092；
- 网格内虽然有 mTLS，但没有「谁能调谁」的限制；
- 默认拒绝 + 最小放行能显著缩小爆炸半径。

建议的基线写法（当前未落地，仅作为设计示例）：

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: default-deny
  namespace: micro-bl
spec:
  endpointSelector: {}
  ingress: []
  egress:
    - toEndpoints:
        - matchLabels:
            io.kubernetes.pod.namespace: kube-system
            k8s-app: kube-dns
      toPorts:
        - ports:
            - port: "53"
              protocol: UDP
    - toEndpoints:
        - matchLabels:
            io.kubernetes.pod.namespace: middleware
      toPorts:
        - ports:
            - port: "3306"
              protocol: TCP
            - port: "6379"
              protocol: TCP
            - port: "9092"
              protocol: TCP
    - toEndpoints:
        - matchLabels:
            io.kubernetes.pod.namespace: observability
      toPorts:
        - ports:
            - port: "4317"
              protocol: TCP
```

注意事项：

- **DNS 必须先放行**，否则默认拒绝会让所有域名解析失败，表现为「随机超时」而不是明显的策略拒绝。
- **CiliumNetworkPolicy 是 L3/L4**；要做 L7（HTTP 方法/路径）需要 Cilium 的 Envoy 支持，配置复杂度高，通常交给 Istio。
- **策略是命名空间内生效**，跨命名空间要写 `toEndpoints` 的 namespace 标签；不要用 IP 白名单，Pod IP 会变。
- **逐步上线**：先在 staging 用 `policyEnforcementMode: audit` 观察，再切 enforce；直接在生产默认拒绝容易把监控、DNS、探针一起挡掉。
- **Host/NodePort 流量**不走 Pod 策略，入口网关和节点级访问要单独考虑。

### 3.3 公网入口链路与 Cloudflare 525

完整入口路径：

```text
客户端
  └─ Cloudflare（代理模式，A 记录指向源站）
       └─ 公网 SLB 121.196.103.148:443
            └─ 节点 30443（TCP 转发）
                 └─ istio-ingressgateway（TLS 终止）
                      └─ Gateway Host 匹配 → VirtualService → 业务 Service
```

压测时走的是 `120.55.117.70:30080`，Host 头设为入口 EIP，直接绕过 Cloudflare 和公网 SLB，避免带宽和 CDN 干扰。安全组只对 `node_port_cidr` 放行 NodePort。

TLS 在 ingressgateway 终止，证书由 cert-manager 通过 Cloudflare DNS-01 签发，SAN 包含 apex 和通配符 `*.temporary-demo.xyz`。直连源站 443 做 TLS 握手是正常的。

**525 的排查**：Cloudflare 报 525（SSL handshake failed），但直连源站证书和握手都正常，说明问题在 Cloudflare 到源站这一段，而不是集群。常见原因是 A 记录仍指向旧 IP，或者 SSL/TLS 模式与源站证书不匹配（Full strict 要求源站证书链完整）。区分几个错误码：521 是源站拒绝连接，522 是连接超时，525 是握手失败。最终需要在 Cloudflare 控制台修正 A 记录和 SSL 模式，集群侧不需要改配置。

---

## 4. 应用部署与中间件

### 4.1 apps/micro-bl chart

业务 chart 主要包含：

- `deployments.yaml`：user/video/interaction 三个 HTTP+gRPC 服务，worker-counters / worker-transcode 两个 Deployment，web 一个 Nginx。
- `services.yaml`：ClusterIP + gRPC 端口名 `grpc-<svc>`。
- `configmap.yaml` / `secret.yaml`：非敏感配置与敏感配置分离；Deployment 用 `checksum/config` 注解触发滚动。
- `scaledobject.yaml`：KEDA 的 ScaledObject，按服务生成。
- `values.yaml` / `values-prod.yaml`：环境无关默认值 + prod 覆盖（镜像 tag、副本、资源、域名、OTel 地址）。

每个业务 Pod 都是 2/2（app + istio-proxy），挂载 `internal-ca`，配置 readiness/liveness 探针：readiness 探 `/ready`（查依赖），liveness 只探 `/health`（防止依赖故障导致无限重启）。

### 4.2 KEDA 如何工作

KEDA 不直接改 Deployment 副本，而是为每个 ScaledObject 创建一个 HPA，再由 HPA 调整副本。项目里有五类触发：

| ScaledObject | 触发器 | 阈值 | min/max |
|---|---|---|---|
| user / video / interaction | CPU | 70%（相对 request） | 2 / 6 |
| worker-counters | Kafka lag（三个消费组） | 每组 500 | 2 / 6 |
| worker-transcode | Kafka lag | 10 | 2 / 6 |

KEDA 每 30 秒轮询一次指标；缩容有 `cooldownPeriod: 300s`，所以流量降下来后副本会保持约 5 分钟再缩。扩容由 HPA 执行，受扩容速率限制，不是瞬间到 max。base values 的 `maxReplicas` 是 4，prod 覆盖为 6，本文以 prod 为准。

Kafka 触发器还有两个配套细节：通过 `TriggerAuthentication` 从 `internal-ca` ConfigMap 读取 `ca.crt`（broker 是单向 TLS，KEDA 必须信任内部 CA）；`fallback` 在连续 3 次取不到指标时把副本钉到 2，避免 HPA 拿着过期指标乱扩。ScaledObject 的 `minReplicaCount` 不能设 0：counters 侧有 ZSet 重建 cron，transcode 侧在消费组没有已提交 offset 时可能发现不了 topic。

两个实际踩到的点：

- HPA 的 CPU 百分比是「相对 request」，不是相对 limit。业务 request 100m、limit 500m 时，41% 只代表用了 41m，离 limit 还很远。
- 临时把 `maxReplicaCount` 改成 12 后忘记复位，混沌实验里 video 直接扩到 12，而不是预期的 6。实验前必须确认 ScaledObject 的 max 是基线值。

### 4.3 中间件：为什么不进网格、存储怎么选

中间件（MySQL/Redis/Kafka/MinIO）都在 `middleware` 命名空间，不注入 sidecar。除了 3.1 提到的原因，还有一个现实因素：这些 chart 的 Pod 模板由第三方维护，强行注入 sidecar 容易在升级时出问题。

**存储策略**：

| 组件 | 存储 | 原因 |
|---|---|---|
| MySQL | `alicloud-disk-essd` 动态 PVC，20Gi | 有状态核心数据，需要持久化、低延迟、节点故障后可重新挂载 |
| Redis | local-path | 缓存/计数可重建，演示环境接受节点本地盘 |
| Kafka | local-path | 单 broker demo，数据可重放；生产应使用云盘或专业消息队列 |
| MinIO | local-path | 对象存储 demo；Tempo 的 trace 数据也落这里 |
| Prometheus/Alertmanager | PVC（默认 StorageClass） | 指标/告警状态需要跨重启保留 |

**MySQL 为什么用云盘**：云盘（ESSD）与 ECS 生命周期解耦，Pod 漂移到其他节点后 PVC 可以重新挂载；提供稳定的 IOPS 和低延迟；支持在线扩容和快照备份。对于数据库、消息队列、搜索引擎这类「数据是资产」的有状态服务，云盘应该是第一选择。

配置过程由 CSI 完成：`alicloud-disk-controller` 监听 PVC，按 StorageClass 的 provisioner 动态创建 ESSD 云盘，再挂载到 Pod 所在节点。`reclaimPolicy: Delete` 意味着正常删除 PVC 会连带删盘；但 `terraform destroy` 直接删集群不会走 PVC 删除流程，会留下带 `createdby=alibabacloud-csi-plugin` 标签的残留云盘，所以 destroy 前应先删 PVC。

反过来，local-path 适合：可重建的缓存、临时数据、对 IOPS 要求极高且能接受节点故障的场景（本地 NVMe）。项目里 local-path 落在 worker 的 80G 数据盘（`/data/local-path`）。它的风险是 Pod 被调度到其他节点后数据不可用，必须配合节点亲和或接受重建。

### 4.4 账号、密码与连接方式

- MySQL：root 密码 + 业务账号 `phx`，每个库单独授权（`feed_user` / `feed_video` / `feed_interaction`），初始化 SQL 在 `01-databases.sql`。业务通过 `APP_DATABASE_*` 连接，密码来自 `micro-bl-credentials`。
- Redis：密码在 `redis-credentials`，业务通过 `APP_REDIS_PASSWORD` 注入；集群内用 Sentinel 地址，演示环境可直连。
- Kafka：demo 未开 SASL，依靠网络隔离和 TLS；生产应开 SASL/SCRAM 或 mTLS。
- MinIO：root 账号密码在 `minio-credentials`，业务用 access/secret key；桶策略默认 public read（演示方便），生产应改为预签名 URL。
- JWT：access/refresh 两个 secret 存在 `micro-bl-credentials`，不能与中间件密码混用。

业务 Pod 通过 `envFrom` 整体注入 ConfigMap 和 Secret，避免每个变量单独写；Secret 缺失时 Pod 会停在 `CreateContainerConfigError`，显式失败而不是静默用错值。

### 4.5 每个中间件在项目中的实际用法

> 2025-08 Bitnami 免费镜像下线，`bitnami/*` 拉取会返回 403；项目把 MySQL/Redis/Kafka/MinIO 及其 exporter 统一换成 `bitnamilegacy` 的最终快照。这是国内/演示环境做中间件时容易突然踩到的供应链问题。

**MySQL**

- 三个库：`feed_user`、`feed_video`、`feed_interaction`，每个服务只连自己的库；初始化 SQL 在 `01-databases.sql`，业务账号 `phx` 按库授权。
- 核心数据：用户与关注关系、视频元数据与转码状态、点赞/评论关系。点赞、关注用唯一键保证幂等；列表用游标分页，避免深 offset。
- 连接池：`max_open_conns=100`、`max_idle_conns=10`，每个服务独立配置；TLS 单向，客户端只校验服务端。这里有个容易忽略的预算问题：单 Pod 最多 100 个连接，副本一多，理论总连接数会远超 MySQL 的 `max_connections=151`。实测 3000 rps 时已经到 124/151；生产上要么按副本数收敛每 Pod 的连接池，要么加 ProxySQL/连接池代理。
- 存储：20Gi ESSD 云盘，`alicloud-disk-essd` 动态供给；资源 limit 2C2G。
- 监控：mysqld-exporter 0.17.2 以 sidecar 形式注入，暴露连接数、QPS、慢查询、行锁等待、Buffer Pool 等。压测时连接数峰值约 124/151（不同时间点/口径下为 109～124），是容量上的第一警戒线。
- 缺口：长事务、按表锁等待没有原生指标，需要 sql_exporter 或自定义查询补（见 6.8）。

**Redis**

- 部署形态：Sentinel，1 主 + 2 从，每个 5Gi 持久化，密码由 `redis-credentials` 提供；业务支持 Sentinel 地址，演示环境也可直连。
- 缓存：视频列表、详情、用户信息；key 前缀 `feedsystem:v1`，避免与其他环境混用。
- 计数：详情页用 Hash 存 `play_count/likes_count/comment_count`，`HINCRBY` 原子递增；缓存回填时用 `HSETNX`，不会覆盖并发递增的结果。
- 排行榜：热度 ZSet，由 worker 的 cron 任务重建，使用 `pkg/util/lock` 的分布式锁（token + TTL 续期），避免多副本重复重建。
- 缺口：没有空值缓存、单飞和 TTL 抖动；缓存击穿/穿透需要生产化补齐（见 9.1）。

**Kafka**

- 部署形态：单节点 KRaft，无 ZooKeeper；单向 TLS（客户端只验 broker），`sslClientAuth: none`；日志保留 24 小时。
- Topic：`video.playcount`、`video.likecount`、`video.commentcount`、`video.transcode`；自动建 topic，分区数 6，副本因子 1。

| Topic | Key | 生产者 | 消费组 | 用途 |
|---|---|---|---|---|
| `video.playcount` | video_id | video-svc | worker-playcount | 播放量 +1 |
| `video.likecount` | video_id | interaction-svc | worker-likecount | 点赞数增量 |
| `video.commentcount` | video_id | interaction-svc | worker-commentcount | 评论数增量 |
| `video.transcode` | video_id | video-svc（上传后） | worker-transcode | 转码任务 |

- 生产：key 用 video_id，保证同一视频的计数事件有序；`BatchTimeout=10ms`，失败进入内存缓冲重试。
- 消费：四个消费组 `worker-playcount`/`worker-likecount`/`worker-commentcount`/`worker-transcode`；KEDA 按 lag 扩容。
- 一个硬约束：**Kafka 分区数必须 ≥ worker 的 maxReplicas**，否则 KEDA 扩到分区数就再也上不去。项目把分区数设为 6，与 prod 的 maxReplicas 对齐。
- 监控：JMX exporter 以 sidecar 注入，另有 kafka-exporter 提供消费组 lag、分区 offset；`__consumer_offsets` 在单 broker 下必须把副本因子设为 1，否则消费组协调器起不来。
- 风险：单 broker 无高可用；热点视频会把所有事件打到同一分区，消费并行度退化为 1（压测时已实测）。

**MinIO**

- 桶：`micro-bl`（视频、封面、头像）和 `tempo-prod`（Tempo 的 trace 数据）。
- 访问：API 走 NodePort 30900，浏览器可以直接消费公开直链；集群内 Tempo 走 `minio.middleware:9000`。
- 凭据：root 账号在 `minio-credentials`；业务用 access/secret key 生成预签名或公开 URL。
- 存储：15Gi 本地盘；TLS 证书 `minio-tls`，信任锚是 `minio-ca`（根 CA）。
- 缺口：演示环境默认 public read，生产应改为预签名 URL；没有开启版本控制、生命周期和对象锁定。

**监控对应关系**

| 中间件 | 指标来源 | 关键指标 |
|---|---|---|
| MySQL | mysqld-exporter（sidecar） | 连接数/上限、QPS、慢查询、行锁等待、Buffer Pool |
| Redis | redis-exporter（sidecar） | 客户端连接、内存、evicted keys、命中率 |
| Kafka | JMX exporter + kafka-exporter | 消费 lag、分区 offset、磁盘容量、ISR |
| MinIO | 内置 metrics | 容量、节点在线状态、请求量 |

这些 exporter 大多由 chart 以 sidecar 形式生成，ServiceMonitor 不带 Helm release 标签，所以 Prometheus 必须设置 `serviceMonitorSelectorNilUsesHelmValues: false` 才能发现它们。

---

## 5. CI/CD：Tekton 与 ArgoCD 如何配合

### 5.1 两个仓库的分工

```text
业务仓库（GitHub: micro-bl）
  └─ push main → GitHub webhook → Tekton EventListener
        └─ 构建 5 个镜像 → 推送 Harbor
              └─ update-gitops 回写 manifest 仓库的 images.tag

manifest 仓库（Codeup: micro-bl--manifest）
  └─ ArgoCD 拉取 → 渲染 apps/micro-bl + platform-infra
        └─ 同步到集群，滚动发布
```

业务仓库是「源」，manifest 仓库是「期望状态」。Tekton 只负责把源变成镜像并更新期望状态，ArgoCD 只负责让集群收敛到期望状态。两者职责不重叠，回滚就是回退 manifest 仓库的一个 commit。

### 5.2 Tekton 流水线

Pipeline 的任务链是：

```text
clone
  → backend-ci（go vet / test）
  → frontend-ci（npm build/check）
  → build-scan-push（user）
  → build-scan-push（video）
  → build-scan-push（interaction）
  → build-scan-push（worker）
  → build-scan-push（web）
  → update-gitops
```

为什么 5 个镜像串行？source workspace 是 RWO PVC，如果并行，TaskRun 可能被调度到不同节点，第二个 Pod 挂载同一个 RWO 卷会卡在 ContainerCreating。串行是用时间换稳定。

构建用 BuildKit，缓存通过 Harbor 里的 cache 镜像：

- `--import-cache type=registry,ref=...`
- `--export-cache type=registry,ref=...,mode=max`

推送用 Skopeo，需要显式设置 `REGISTRY_AUTH_FILE`；BuildKit 拉缓存要信任 Harbor 自签 CA，所以构建步骤把系统 CA 和 `/certs/ca.crt` 合并到 `SSL_CERT_FILE`。这两个都是实际踩过的坑。

触发器链路：GitHub webhook → EventListener（NodePort 30081）→ GitHub interceptor 校验 `X-Hub-Signature-256` → CEL 只接受 `refs/heads/main` 的 push → TriggerBinding 提取 repo/commit → TriggerTemplate 创建 PipelineRun。

首次跑 PipelineRun 时曾卡在 clone：节点拉不到 Tekton catalog 的 git-clone 镜像。预下载并分发 `ghcr.io/tektoncd-catalog/git-clone:v1.7.1` 后删除旧 PipelineRun 重建即可。这类「catalog 镜像不在业务镜像清单里」的遗漏，是离线环境搭 CI 的常见坑。

### 5.3 Tekton 的 RBAC

项目把身份拆成两个 ServiceAccount：

- `tekton-triggers-sa`：EventListener sink 使用，只允许 `pipelineruns` 的 create/get/list/watch、`pipelines/tasks` 的只读、以及按名字读取 `github-webhook-secret`；另外需要 `triggers.tekton.dev` 的 informer 权限和 `clusterinterceptors` 的 ClusterRole。
- `tekton-build`：TaskRun Pod 使用，挂 `harbor-push` 镜像拉取凭据；`automountServiceAccountToken: false`，因为构建步骤只用 git/buildctl/skopeo，不需要访问 K8s API。

这种拆分保证：触发器身份不能拿仓库凭据，构建身份不能创建 PipelineRun。RBAC 不是「给个 cluster-admin 图省事」，而是按最小权限写。

### 5.4 ArgoCD 的配置与权限

ArgoCD 用 app-of-apps：

```text
root Application
  └─ cicd/argocd/applications/prod
        ├─ apps-micro-bl
        └─ platform-infra
```

两个子 Application 都开启 `automated: {prune: true, selfHeal: true}` 和 `ApplyOutOfSyncOnly`。`platform-infra` 指向 `infra/overlays/prod`，目前只管理命名空间、默认 SA 收紧和 Istio 的 Gateway/VirtualService/DestinationRule/PeerAuthentication/EnvoyFilter；中间件与可观测栈不在这个 app 里，是单独安装的。`selfHeal` 的好处是有人手工改集群会被改回；坏处是临时手工调参（比如压测时改限流）会被 ArgoCD 立刻还原——必须临时关闭 automated，或者把改动写进 Git。

权限边界靠 `AppProject`：

- `sourceRepos` 只允许 Codeup 的 manifest 仓库；
- `destinations` 只允许 argocd/micro-bl/middleware/observability/platform-system/istio-system 六个命名空间；
- `clusterResourceWhitelist` 只允许 Namespace 和 cert-manager 的 ClusterIssuer，其他集群级资源一律拒绝。

权限分两层：`AppProject` 限制「ArgoCD 能同步什么」，`argo-cd-values.yaml` 里的 RBAC 限制「谁能操作 ArgoCD」。当前配置是：

- `policy.default: role:readonly`，未登录/未授权用户只能读；
- `policy.csv` 只把内置 `admin` 绑定到 `role:admin`；
- dex 关闭、没有接 SSO，所以实际上只有 admin 一个可写身份。

这比「所有人都是 admin」安全，但生产上仍应接 OIDC/SSO，按团队分配 `role:developer`/`role:readonly`，并限制 sync/delete 权限。

### 5.5 完整发布流程与耗时

一次提交的完整链路：

1. 开发者 push 到业务仓库 main。
2. GitHub webhook 触发 EventListener，校验签名后创建 PipelineRun。
3. clone → CI 检查 → 5 个镜像构建推送（串行）。
4. update-gitops 用 `gitops-token` clone manifest 仓库，改 `values-prod.yaml` 的 `images.tag`，提交并 push。
5. ArgoCD 检测到 manifest 仓库变化，自动 sync，滚动更新业务 Deployment。

实测一次完整流水线约 **13 分钟**，拆开看：

| 阶段 | 耗时 |
|---|---|
| clone | 15s |
| backend-ci | 149s |
| frontend-ci | 79s |
| build-user | 236s（本次唯一全量编译） |
| build-video / interaction / worker / web | 84s / 84s / 110s / 21s |
| update-gitops | 7s |

即使有缓存，仍然慢的原因：

1. **源码变了，编译层必然失效**：`COPY . .` 之后的 `RUN go build` 是单层，改一个文件整层重建，build-user 要把 4 个二进制全编一遍。
2. **每个镜像是一个独立 TaskRun/Pod，各自一个 BuildKit 实例**：跨 TaskRun 只能通过 Harbor cache 镜像复用，每次都要 import/export，后 4 个镜像即使命中缓存也要 70～90s。
3. **RWO PVC 强制串行**：5 个构建不能并行。
4. **tar + skopeo 两步**：先导出 `image.tar` 再推送，多一次落盘和读盘。

改进方向在「不足与生产化」里展开。

### 5.6 Harbor 与镜像供应链

Harbor 部署在 `platform-system`，NodePort 30003，项目名为 `micro-bl`。CI 和集群用两个 robot 账号：

- `harbor-push`：Tekton 的 BuildKit/Skopeo 推镜像；
- `harbor-pull`：业务 Pod 的 `imagePullSecrets` 拉镜像。

镜像 tag 用 commit SHA，由 `update-gitops` 写回 manifest 仓库；`values.yaml` 里的 `stable` 只是首次同步前的占位符，第一次 CI 完成前业务 Pod 会 `ImagePullBackOff`，这是预期状态。

当前 Harbor 没有开启镜像保留策略、GC 和漏洞扫描（Trivy 步骤为了构建速度被移除）。生产上至少需要：保留策略防止磁盘打满、定期 GC、推送时扫描并阻断高危漏洞、镜像签名与 SBOM，以及跨地域复制。

---

## 6. 可观测性：从采集到关联

### 6.1 组件与数据流

```text
业务进程
  ├─ OTLP traces ─┐
  ├─ OTLP metrics ┼─→ otel-collector gateway（Deployment）
  │                 ├─ traces/metrics 管道 → spanmetrics → Prometheus exporter :8889
  │                 ├─ traces/sampled 管道 → tail_sampling → Tempo
  │                 └─ metrics 管道 → Prometheus exporter :8889
  │
  └─ stdout JSON → otel-collector agent（DaemonSet，filelog + json_parser）→ Loki
```

几个关键取舍：

- **业务不暴露 `/metrics`**：所有业务指标走 OTLP 推给 collector，Prometheus 只抓 collector 的 `:8889`。好处是业务无状态、无需为每个 Pod 配 ServiceMonitor；代价是 collector 成为指标链路的单点，需要多副本和队列。
- **日志走 agent**：每个节点一个 DaemonSet，tail `/var/log/pods`，用 `container` operator 解析 k8s 元数据，`json_parser` 把 zap JSON 解析成属性，再写 Loki。Loki 的 label 只保留 `level`、`container`（以及默认的 `service_name`），`trace_id`、`user_id`、`video_id` 这类高基数字段留在正文，避免索引膨胀。
- **Tempo 数据落 MinIO**：trace 是对象存储型数据，按 trace_id 查询，适合 S3 兼容存储；Prometheus 只保留 15 天指标。

### 6.2 指标治理：哪些要，哪些不要

指标不是越多越好。序列数过多会带来四个问题：抓取和存储成本上升、PromQL 查询变慢、告警噪声变大、真正重要的指标被淹没。

项目在采集侧做了明确裁剪。cAdvisor 是全集群序列数最大的来源（每个容器约 80 条），因此用 `cAdvisorMetricRelabelings` 丢弃：

| 丢弃的指标 | 原因 |
|---|---|
| `container_fs_*` | 容量问题看 `node_filesystem_*` 和 `kubelet_volume_stats_*` |
| `container_blkio_*` | 没有看板/告警消费 |
| `container_tasks_*` | 排查时再临时放开 |
| `container_memory_numa_*`、`memory_failures_total`、`migrations` | 单机 demo 用不上 |
| `container_last_seen` | 对趋势无意义 |
| `container_spec_*` | 与 kube-state-metrics 重叠 |

保留的是 CPU、内存 working set、网络、重启次数、Pod 状态、节点 CPU/内存/磁盘，以及业务指标（上传、转码、Kafka 发布、计数回刷账龄）和 spanmetrics 派生的 RED 指标。

**指标太多/太少的坏处**：

- 太多：Prometheus 内存和磁盘暴涨，查询超时，告警规则互相干扰，Dashboard 加载慢，长期存储成本失控。
- 太少：故障时无法定位，SLO 无法计算，容量规划没有依据，告警只能靠「服务挂了」这种滞后信号。

原则是：**每个看板和告警实际消费的指标才保留；同一语义只留一个来源；高基数维度（user_id、video_id、trace_id）绝不进指标 label。**

### 6.3 Prometheus 如何「定义指标」和告警

Prometheus 本身不定义指标，指标来自 exporter、OTLP 和 recording rule。项目里分三层：

1. **采集目标**：ServiceMonitor / PodMonitor 声明抓取谁。业务指标只有 collector 的 `:8889`；中间件用 mysqld/redis/kafka/minio 的 exporter ServiceMonitor；Istio 用两个 PodMonitor（sidecar 和 ingressgateway）。
2. **派生指标**：PrometheusRule 的 `record` 定义 SLO 序列，例如 `slo:process:ratio5m`、`slo:upload:ratio1h`、`sli:counter:flush_lag_p99`。
3. **告警规则**：PrometheusRule 的 `alert` 定义表达式、`for`、`severity`、`annotations`。项目里的告警组包括：
   - 证书：`CertManagerCertExpiringSoon/Critical`、`CertManagerCertNotReady`、`CertManagerControllerSyncFailures`
   - SLO：`SLOUploadBudgetBurning/FastBurn`、`Process5xxDetected/Storm`、`TranscodeFailureRateHigh/Spike`、`MetricsAbsent`、`SLOCounterFreshnessBreach/Warning`
   - 中间件：`MySQLConnectionsHigh`、`RedisEvicted`、`KafkaConsumerLagHigh/Growing`、`KafkaDiskCapacityLow`、`MinioCapacityLow`、`MinioNodesOffline`
   - 网格：`MeshGRPCErrorRateHigh`、`MeshUpstream503`

一个容易忽略的点：`serviceMonitorSelectorNilUsesHelmValues: false` 等三行必须为 false，否则业务 Chart 生成的 ServiceMonitor 不带 Helm release 标签，Prometheus 根本不会发现它们，表现为「配置了但没数据」。

### 6.4 钉钉机器人配置过程

链路是：

```text
Prometheus → Alertmanager → dingtalk-webhook → 钉钉自定义机器人
```

为什么需要中间层：Alertmanager 发的是自己的 JSON 结构，钉钉机器人只认 `{"msgtype":"text",...}`；如果机器人开了「加签」，还要求 URL 带 `timestamp + HMAC-SHA256(sign)`，这两件事 Alertmanager 都做不了。项目用 `prometheus-webhook-dingtalk v2.1.0` 做转换。

配置步骤：

1. 在钉钉群创建自定义机器人，安全设置选「加签」，拿到 `access_token` 和 `secret`。
2. 创建 Secret `dingtalk-webhook-config`，`config.yml` 内容大致是：

```yaml
targets:
  alertmanager:
    url: https://oapi.dingtalk.com/robot/send?access_token=xxx
    secret: SECxxxx
```

3. Alertmanager 的 receiver 指向转换层：

```yaml
receivers:
  - name: dingtalk
    webhook_configs:
      - url: http://dingtalk-webhook.observability.svc.cluster.local:8060/dingtalk/alertmanager/send
        send_resolved: true
```

4. 路由：默认 receiver 为 dingtalk，`group_by: [alertname, service_name]`，`group_wait: 30s`，`repeat_interval: 4h`；critical 单独路由，重复间隔 1h。

这套配置目前是对的：URL 里的 `alertmanager` 必须与 `config.yml` 里的 target 名一致，Secret 挂载到 `/etc/prometheus-webhook-dingtalk`；镜像 tag 必须是真实存在的 `v2.1.0`（写 `v2.2.0` 会 ImagePullBackOff）。要注意的是 Secret 不在仓库里，换环境要重新创建；告警链路也应该定期发测试告警验证，而不是等真故障时才发现发不出去。

### 6.5 Tempo / Loki / Prometheus / OTel Collector 关联的意义

四者不是重复建设，而是各回答一个问题：

| 组件 | 回答的问题 | 数据特征 |
|---|---|---|
| Prometheus | 有没有问题、趋势如何、是否违反 SLO | 聚合、低基数、长期留存 |
| Tempo | 这一次请求慢在哪一跳、错在哪个 span | 单请求、高基数、按 trace_id 查 |
| Loki | 具体报错、参数、上下文是什么 | 文本、全文检索、按时间查 |
| OTel Collector | 把三种信号统一接入、加工、分流 | 管道、采样、标签治理 |

关联的钥匙是 **trace_id**：

- 业务日志里写 trace_id；
- 每个 span 带 trace_id；
- spanmetrics 的 exemplar 带 trace_id；
- Grafana 的数据源配置把这些 ID 变成可点击的跳转。

意义在于把「发现 → 定位 → 解释」串起来：告警告诉你 video 的 P99 升高（Prometheus），点 exemplar 进入一条慢 trace（Tempo），看到时间花在 `select videos` span，再点 Logs 看到 `context deadline exceeded`（Loki）。没有这套关联，排障只能靠猜。

当前项目的关联还有两个缺口：

1. **服务名不一致**：Tempo 里是 `video-svc`，Loki 里是 `service_name=video`。Tempo 的 “Logs for this span” 自动生成 `{service_name="video-svc"}`，必然查不到。正确做法是把 `tracesToLogsV2` 改成按 trace_id 全文检索，并且必须打开 `customQuery`：

```yaml
tracesToLogsV2:
  datasourceUid: loki
  filterByTraceID: false
  filterBySpanID: false
  customQuery: true
  query: '{service_name=~".+"} |= "${__trace.traceId}"'
```

2. **Prometheus→Tempo 的 exemplar 跳转未配置**：datasource 的 `jsonData` 里缺少：

```yaml
exemplarTraceIdDestinations:
  - name: trace_id
    datasourceUid: tempo
```

补上后，在 Explore 打开 Exemplars 开关，直方图的菱形点就能点进 trace。

### 6.6 各组件怎么采样

| 信号 | 当前策略 | 说明 |
|---|---|---|
| Metrics | 全量采集，但裁剪高成本指标 | 聚合指标必须完整，否则 SLO 和告警失真 |
| Logs | 全量 stdout，Loki 只索引低基数 label | error 全量、info 可后续降采样 |
| Traces（头采） | `APP_OTEL_SAMPLE_RATIO=0.3` | 30% 请求导出 span；之后的尾采无法补回未导出的 |
| Traces（尾采） | 错误 100%、转码失败 100%、慢于 2s 100%、健康 10% | 由 collector 的 tail_sampling 执行 |

这套策略的实际效果：

- 错误/慢 trace 的保留率上限 = 头采 30%，不是 100%；
- 健康 trace 的保留率约 3%（30% × 10%）；
- 业务失败如果仍是 HTTP 200 + code=4，span status 可能是 UNSET，会被当成健康 trace，只留约 3%。

采集节奏方面：Prometheus `scrapeInterval` 和 `evaluationInterval` 都是 15s，保留 15 天；Istio sidecar 的 PodMonitor 是 30s，ingressgateway 是 15s；OTel collector 和日志 agent 的 batch timeout 都是 5s。指标查询窗口不要小于 2 倍抓取间隔，否则 `rate()` 会因样本不足返回空。

销毁前做过一次验证：Tempo Search 能查到 `video-svc` 的近期 trace，`traces_span_metrics_calls_total` 存在，抽查 3 条 500 日志的 trace_id 有 2 条能在 Tempo 命中——符合「头采 30% + 错误全留」的预期，说明尾采策略是生效的，关联困难主要来自头采比例和服务名不一致。

**生产建议**：SDK 100% 头采，尾部采样负责丢弃；错误、慢请求、关键接口 100% 保留，健康流量 1%～5%。这样日志里的 trace_id 都有机会命中，关联才可靠。演示环境想点通日志→trace，可以把 `sampleRatio` 临时设为 1.0、`TAIL_SAMPLE_PERCENT` 设为 100。

### 6.7 Tempo 采集链路有什么用

Tempo 不是「为了有个链路追踪面板」，它的实际用途是：

1. **延迟归因**：一次请求 800ms，瀑布图能直接看出是 DB、Redis、gRPC 还是队列慢。
2. **错误定位**：错误 span 带状态和属性，比日志更早看到失败发生在哪一跳。
3. **依赖拓扑**：service graph / node graph 展示服务间调用关系和耗时。
4. **exemplar 目标**：Prometheus 指标点跳转到具体 trace，连接「聚合」和「个体」。
5. **压测复盘**：慢 trace 能证明网关重试把一次失败放大成 3 次请求、总耗时 7.93s。

它不适合做聚合统计（那是 Prometheus 的职责），也不适合存全量 trace（成本太高），所以必须采样。

### 6.8 MySQL exporter 缺少重要指标怎么办

当前用 bitnami MySQL chart 自带的 mysqld-exporter 0.17.2。它默认只开三个 collector：`global_status`、`global_variables`、`slave_status`。连接数、QPS、慢查询、行锁等待这些够用，但以下指标缺失或不足：

- 长事务（`information_schema.innodb_trx`）
- 按表/按索引的锁等待
- 特定业务 SQL 的延迟分布

扩展方式：

1. **开启 exporter 已有但默认关闭的 collector**：通过 chart 的 `metrics.extraArgs` 传 `--collector.innodb`、`--collector.perf_schema.eventsstatements` 等；先确认镜像版本支持哪些 collector。
2. **exporter 本身不支持的指标**：用 `sql_exporter` 或自定义 exporter，写 SQL 查询并把结果暴露成 Prometheus 指标，例如：

```sql
SELECT COUNT(*) AS long_trx_count
FROM information_schema.innodb_trx
WHERE TIMESTAMPDIFF(SECOND, trx_started, NOW()) > 60;
```

3. **接入**：给新 exporter 建 Service + ServiceMonitor，写 PrometheusRule；指标命名遵守 `mysql_` 前缀，label 控制基数。
4. **不要直接查业务库**：自定义 exporter 应该用只读账号，查询加超时，避免监控把数据库拖垮。

### 6.9 可观测性目前的不足

> 这里只列现象，具体补齐方法统一收口在 9.5。

- 服务名两套（Tempo `-svc` vs Loki 无后缀），跳转失败；
- 采样过低，日志→trace 命中率差；
- exemplar 跳转未配置；
- SLO 规则里的 spanmetrics 指标名少了 `traces_span_metrics_` 前缀，部分 SLO 面板无数据；
- Tempo/Loki/Collector 都是单副本，演示可用，生产不具备高可用；
- 没有对告警链路本身做监控（Alertmanager 静默、webhook 失败没有人知道）；
- 日志里非请求上下文（cron、GORM、启动）没有 trace_id，属于埋点覆盖不全。

### 6.10 SLO、告警阈值与处置

SLO 不是「面板上写个 99.9%」，而是要定义 SLI、目标和错误预算：

| SLI | 定义 | 目标示例 |
|---|---|---|
| 请求成功率 | `1 - 5xx / 总请求` | 99.9% / 30 天 |
| 上传成功率 | `success / (success + server_error)`，client_error 不计入分母 | 99.5% |
| 转码成功率 | `success / 总转码` | 99% |
| 计数新鲜度 | `counter_flush_lag` P99 < 10s | 99% 的时间满足 |

99.9% 的 30 天错误预算是 0.1%，约 **43 分钟**。燃烧率 = 实际错误率 / 预算比例：

```promql
# 上传 SLO 的 1 小时燃烧率
(1 - slo:upload:ratio1h) / 0.001

# 快速燃烧：5 分钟和 1 小时窗口同时超过 14.4 倍
(1 - slo:upload:ratio5m) / 0.001 > 14.4
and
(1 - slo:upload:ratio1h) / 0.001 > 14.4
```

5xx 风暴的告警表达式类似（实际指标名以 collector/spanmetrics 为准，注意 `traces_span_metrics_` 前缀）：

```promql
sum(rate(calls_total{http_status_code=~"5.."}[5m]))
/
sum(rate(calls_total[5m])) > 0.01
```

收到告警后的处置顺序：

1. 确认影响范围和时间窗（哪个服务、哪个接口、是否单实例）；
2. 看最近是否有发布/配置变更（ArgoCD 同步记录、镜像 tag）；
3. 看下游：MySQL 连接/慢查询、Redis 延迟、Kafka lag、网关 429/URX；
4. 选择止损：回滚、扩容、关闭重试、临时限流；
5. 记录时间线和根因，补一条可复现的测试或告警。

告警链路本身也要测试：用 Alertmanager 的 API 发一条测试告警，确认钉钉收到、`send_resolved` 也生效；长期不测试，真故障时才发现 webhook Secret 过期或机器人被移出群。

---

## 7. 压测：从基线到极限

### 7.1 方法与声明式文件

压测用 k6，脚本和 Job 都是声明式的，放在 `chaos/loadtest/`：

- `k6-read.js`：读场景，支持 `smoke / ramp / extreme / spike / breakpoint / limit / background`
- `k6-write.js`：点赞/取消点赞写场景，需要 access token
- `k6-job.yaml`：走网关的基线 Job
- `k6-extreme-job.yaml`：极限/断点 Job
- `k6-background-job.yaml`：混沌实验背景流量（80 rps，30 分钟）

关键设计：

- 在集群内跑，直打 `istio-ingress.istio-system` Service，Host 头设为入口 EIP，避免公网 SLB/Cloudflare 的带宽和 CDN 干扰。
- 容量场景使用 `feed_video` 里预灌的 200 条 `loadtest-*` published 视频，detail 用 `VIDEO_ID_POOL=1-201` 随机；单视频复现场景才固定 `VIDEO_ID=1`。
- 场景用 `ramping-arrival-rate`，按目标 rps 控制，而不是按 VU 数；VU 只是执行器。
- 校验同时检查 HTTP 200 和响应体 `"code":3`，因为业务失败也返回 HTTP 200。
- 429 单独计数为 `rate_limited`，避免和真实错误混在一起。
- `VIDEO_ID_POOL` 支持在 1～201 个种子视频中随机，避免所有详情请求打到同一个 Kafka 分区。

### 7.2 结果演进

| 轮次 | 场景 | 请求数 | 失败 | 延迟 | 结论 |
|---|---|---|---|---|---|
| 第一次 | ramp 10→150 rps | 30,447 | 14.83% | p95 923ms | gRPC 端口名错误，作废 |
| 第二次 | ramp 10→150 rps | 30,446 | 0% | p95 928ms | gRPC 修好；detail 仍被 Kafka 1s 批超时拖慢 |
| 第三次 | breakpoint 100→3000 rps | 1,262,999 | 0.0004% | p95 48ms / max 275ms | 读路径 3000 rps 稳定；瓶颈转到异步计数和 MySQL 余量 |
| 第四次 | limit 2000→8000 rps | 1,644,146 | 60.15% | p95 2.19s / max 60s | 6000 档崩溃；k6 也到生成上限 |

**第一次失败**：日志里大量 `error reading server preface: connection reset by peer`，根因是 Deployment/Service 的端口名 `video-rpc` 不被 Istio 识别为 HTTP/2，gRPC 被按 HTTP/1.1 转发。改成 `grpc-video` 后，`/api/v1/user/videos` 恢复 `code=3`。

**第二次仍慢**：缓存全命中，trace 显示时间花在 `PublishIncrement`。kafka-go `Writer` 默认 `BatchTimeout=1s`，低流量下每批等满 1s。改成 10ms 后 detail p95 从 1008ms 降到 21ms。

**第三次的发现**：

- 3000 rps 下用户侧 99.99% 成功、p95 48ms，读路径本身还有余量；
- video/user 都顶到 `maxReplicas=6`，是配置上限而不是节点上限；
- MySQL 连接 124/151，余量不多；
- Kafka playcount lag 20.7 万，但全部压在 partition 4——detail 固定 `VIDEO_ID=1`，所有事件哈希到同一分区，6 个 worker 里只有一个能消费；
- 网关重试把一次失败放大成 3 次请求，trace 总耗时 7.93s。

**第四次崩溃**：

- 2000/4000 档还能撑，6000 档开始大面积 500；
- 三服务日志 6 万+ 条 `dial tcp 10.96.229.22:3306: connect: operation not permitted`，集中在 HPA 6→12 扩容窗口；
- MySQL 连接峰值约 109～124/151，不是连接耗尽；
- 判断是 Cilium 在大批 Pod 创建时身份/策略尚未收敛，新 Pod 连 MySQL 被拒绝；测试结束后自动恢复；
- k6 在 6000+ 档 `dropped_iterations` 12.5 万，生成器先到顶，8000 档数据不可信。

### 7.3 系统极限 QPS

综合四轮结果：

- **已验证稳定**：3000 rps 读路径，99.99% 成功、p95 48ms；
- **实用上限**：约 3000～4000 rps；
- **第一个瓶颈**不是 CPU，而是「快速扩容时的数据库连接建立」，其次是 MySQL 连接余量和单分区热点；
- 想继续往上，需要预扩容（避免扩容竞态）、调大 `maxReplicas`、提高 MySQL 连接上限、把 Kafka key 打散。

这个结论比一个「8000 rps」的数字更有价值：它指出了系统在压力下**先坏在哪里**。

压测之后做的改动：修复 gRPC 端口名；Kafka `BatchTimeout` 改为 10ms；detail 的 `video_id` 改为 1～201 随机池；每次压测/混沌前复位 `maxReplicas`、网关限流和副本数；把「网关重试放大」和「MySQL 超时预算」列入待办。

---

## 8. 混沌工程：验证「怎么失败」

### 8.1 为什么选这四个实验

Chaos Mesh 以 containerd runtime 安装，Dashboard 30333。实验放在 `chaos/experiments/`，按「从轻到重、从单点到依赖」设计：

| 实验 | 故障 | 时长 | 想验证什么 |
|---|---|---|---|
| 01 web pod-kill | 杀掉 web Pod | 一次性 | Deployment 自愈、入口短暂错误 |
| 04 video CPU stress | 单 Pod CPU 打满 | 5m | KEDA CPU 扩容、扩容期间延迟 |
| 03 worker-counters pod-failure | 计数消费者全不可用 | 2m | 异步解耦：读不等待消费 |
| 02 video→MySQL delay | 双向 200ms 网络延迟 | 3m | 慢依赖是否只慢不坏、爆炸半径 |

选择依据是：这四个覆盖了「进程故障、资源饱和、异步解耦、依赖变慢」四类最常见问题，而且都能用现有指标验证，不需要额外改造。

### 8.2 实验结果

**04 CPU 压力**：video 单 Pod CPU 被 stress 到 1812m（stress 在 Pod 级 cgroup，超出单容器 500m limit）。HPA 触发扩容，但当时 `maxReplicaCount` 还是临时改的 12，实际扩到 12 而不是 6。结论：KEDA 扩缩容生效；实验前必须复位 max。

**02 DB 延迟**：video P99 4.9s、5xx 46.5%，日志 `context deadline exceeded` 13,944 条；MySQL 连接峰值 94/151，不是连接耗尽。结论：双向 200ms 延迟经多条串行 DB 查询放大，超过请求 deadline，把「只慢不坏」变成大量 5xx，说明应用超时预算不足。

**03 worker 全停**：lag 从 0 涨到 1277（6 分区各约 200），KEDA 把 worker-counters 扩容，Deployment 补起一个新 Pod 继续消费；读接口保持正常。结论：读路径不依赖消费完成，异步解耦成立；pod-failure 只作用于注入时的 Pod，新扩出来的 Pod 不受影响；80 rps 下 lag 信号太小，想看得明显需要更高流量或更长注入。

**01 web 强杀（未有效执行）**：这一轮背景流量只打 API，不打 web，即使注入也看不到入口错误，因此没有把它作为有效实验，只保留了设计。结论：01 对当前流量模型观测价值低，建议改为 video pod-kill，或给背景流量增加 web 首页请求。

这一轮也有教训：02 和 03 曾被同时应用，数据互相污染；混沌实验必须一个一个来，且实验前把 HPA、限流、副本数恢复到基线。

### 8.3 混沌工程验证了什么

- **扩容链路**：KEDA + HPA 能在 CPU 压力下扩容；
- **异步解耦**：消费端全挂，读接口仍然可用；
- **故障降级**：慢依赖会通过 deadline 变成错误，系统没有熔断/超时隔离；
- **自愈能力**：Kubernetes 的 Deployment 自愈机制是确定的，但 01 没有在有效流量下执行，这一轮没有实测数据；需要改造后重跑；
- **观测有效性**：错误日志、P99、lag、HPA 事件能把故障过程还原出来。

混沌工程的价值不是「制造故障」，而是**在可控范围内提前看到系统如何失败**，并把「超时预算、重试策略、扩缩容上限」这些平时拍脑袋的参数变成有依据的配置。

### 8.4 实验的声明式文件与判读

实验 02（网络延迟）的关键字段：

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: video-to-mysql-delay
  namespace: chaos-mesh
spec:
  action: delay
  mode: all
  selector:
    namespaces: [micro-bl]
    labelSelectors:
      app: video
  delay:
    latency: "200ms"
    jitter: "50ms"
    correlation: "100"
  direction: both
  target:
    mode: all
    selector:
      namespaces: [middleware]
      labelSelectors:
        app.kubernetes.io/name: mysql
  duration: "3m"
```

- `mode: all` 对全部 video 副本注入，避免只有部分请求变慢，P99 被稀释；
- `direction: both` + `target` 表示请求和响应两个方向各延迟 200ms，RTT 约 +400ms；
- `duration` 到点自动结束，但对象会保留，需要手动 `kubectl delete -f` 清理；
- 判读：video P99 抬升约 400ms、5xx 基本不变、interaction 不受影响。实际观察到 P99 4.9s、5xx 46.5%，说明应用 deadline 比预期更紧，这是实验的额外收获。

实验 04（CPU 压力）的核心字段：

```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: StressChaos
spec:
  mode: one
  selector:
    namespaces: [micro-bl]
    labelSelectors:
      app: video
  stressors:
    cpu:
      workers: 2
      load: 90
  duration: "5m"
```

`mode: one` 只打一个 Pod，用于观察 KEDA 是否扩容；如果 `mode: all`，所有副本都忙，扩容后仍然慢，反而看不清扩容效果。

### 8.5 实验方法论的教训

这一轮压测和混沌，暴露的不只是系统问题，还有实验方法本身的问题：

1. **单点数据会造成假象**：detail 固定 `VIDEO_ID=1`，所有 Kafka 事件落到同一分区，lag 20 万被误读为消费能力不足；改成随机池后才看到真实分布。
2. **实验不能叠加**：02 和 03 同时生效，5xx 和 lag 互相污染，无法归因。一个实验结束、指标回到基线，再开下一个。
3. **压测器也会成为瓶颈**：k6 `dropped_iterations` 12.5 万，说明 8000 档的数据是「生成不动」而不是「系统扛不住」。先确认生成侧有余量，再谈系统极限。
4. **配置漂移会改变结论**：临时把 `maxReplicas` 改成 12 没复位，CPU 实验扩到 12 而不是 6。实验前要有一张「基线检查清单」：副本、限流、采样、混沌对象、后台 Job。
5. **测试数据要和业务数据隔离**：`loadtest-*` 种子混在真实视频里，清理时要按标题前缀删除；更好的做法是独立库或独立 schema。

---

## 9. 实现不足与补齐方案

> 这里把散落在各节的“缺口”统一收口。每项写清「现状不足 → 影响 → 怎么补」，并按 P0（生产前必须）/ P1（下一阶段）/ P2（优化）标注优先级。

### 9.1 业务与数据一致性

1. **缓存三防缺失（P1）**
   - 现状：只有 cache-aside 和 `HSETNX` 回填，没有空值缓存、单飞、TTL 抖动。
   - 影响：热点 key 失效时请求直接打穿到 MySQL；不存在的 ID 会被反复查询。
   - 实现：不存在的 key 写空值并设 30～60s TTL；回源用 `golang.org/x/sync/singleflight` 合并同 key 请求；TTL 加 ±10% 随机抖动；补压测验证缓存失效瞬间的 DB QPS。

2. **Kafka 发布可能丢事件（P0）**
   - 现状：发布失败进入内存环形缓冲，进程崩溃会丢少量计数事件；没有 outbox。
   - 影响：播放/点赞数最终少计，且很难发现。
   - 实现：引入 outbox 表（`id/topic/key/payload/status/created_at`），业务事务内写 outbox，后台 relay 轮询或 Debezium CDC 投递；消费端用 `event_id` 去重表保证幂等；关键事件用 `acks=all`。

3. **计数回刷缺少对账（P1）**
   - 现状：Redis 计数靠 worker 批量回刷，没有定期对账。
   - 影响：异常退出、重复消费会导致 Redis 与 MySQL 长期不一致。
   - 实现：定时任务抽样比较 Redis `HGET` 与 DB 值，按差值修复；记录 `counter_flush_lag` 与修复次数；为回刷加唯一键/版本号，保证重放幂等。

4. **点赞/关注幂等依赖应用层（P1）**
   - 现状：关系写入需要应用层判重，数据库层没有强约束。
   - 影响：并发重复请求可能产生重复计数。
   - 实现：`(user_id, video_id)` / `(follower_id, followee_id)` 建唯一索引；写用 `INSERT ... ON DUPLICATE KEY UPDATE` 或 `INSERT IGNORE`；返回值区分“首次”和“已存在”。

5. **测试数据与业务数据混用（P1）**
   - 现状：`loadtest-*` 种子直接写进业务库，清理靠标题前缀。
   - 影响：压测数据污染列表/排行，清理不彻底会影响演示。
   - 实现：独立 schema 或加 `tenant/source` 字段；压测前用迁移灌数据，结束后按 source 删除；CI 里加清理步骤。

6. **深分页与索引（P2）**
   - 现状：已用游标分页，但索引是否覆盖排序字段需要确认。
   - 影响：数据量大时回源查询变慢。
   - 实现：为 `(created_at, id)` 或 `(author_id, created_at, id)` 建联合索引；用 `EXPLAIN` 验证；禁止 offset 分页进入代码评审。

### 9.2 安全边界

1. **没有 NetworkPolicy（P0）**
   - 现状：Cilium 已承担 CNI、Service LB 和 Hubble 观测，但没有默认拒绝策略。
   - 影响：任何 Pod 都能访问 MySQL/Redis/Kafka，横向移动没有阻挡。
   - 实现：先 `audit` 模式观察，再切 `enforce`；默认拒绝 + 放行 DNS、middleware 端口、observability 抓取；用 CiliumNetworkPolicy 而不是纯 IP 白名单。

2. **没有 Istio AuthorizationPolicy（P0）**
   - 现状：只有 STRICT mTLS，没有“谁能调谁”的限制。
   - 影响：拿到任意服务身份就能调用其他服务。
   - 实现：按 ServiceAccount 写 `AuthorizationPolicy`（如只允许 interaction 调 video 的 `GetVideo`）；用 `istioctl x authz check` 验证；先在 staging 开 audit。

3. **ArgoCD 只有内置 admin（P1）**
   - 现状：`policy.default: readonly`，但可写身份只有 admin，没有 SSO。
   - 影响：无法按团队授权，admin 共享无法审计。
   - 实现：接 OIDC（如 GitHub/企业 SSO），按角色绑定 `role:developer`/`role:readonly`；禁用 admin 日常使用；开启审计日志。

4. **Secret 管理半自动化（P1）**
   - 现状：SealedSecret 流程有了，但部分 Secret 仍手工创建。
   - 影响：换环境/重建时需要人工补齐，容易漏。
   - 实现：所有 Secret 统一走 SealedSecret 或 External Secrets Operator；备份 controller 私钥；轮换流程写成 runbook；仓库 CI 检查是否出现明文 Secret。

5. **中间件认证不足（P0）**
   - 现状：Kafka 无 SASL，MinIO 默认 public read，MySQL 用共享账号。
   - 影响：内网被突破后数据可被直接读写；媒体链接可被任意枚举。
   - 实现：Kafka 开 SASL/SCRAM 或 mTLS；MinIO 关 public read，改预签名 URL；MySQL 每服务独立账号并限制库/表权限；定期轮换密码。

6. **镜像供应链不完整（P1）**
   - 现状：Harbor 没有扫描、保留策略、GC 和签名；CI 的 Trivy 被移除。
   - 影响：高危镜像可能被部署；仓库磁盘会被历史 tag 打满。
   - 实现：恢复 Trivy 扫描并阻断高危；Cosign 签名 + Kyverno 验签；Harbor 配 retention 和 GC；生成 SBOM。

7. **Pod 安全上下文（P2）**
   - 现状：业务容器没有显式 `runAsNonRoot`、只读根文件系统、capability 限制。
   - 影响：容器逃逸后的影响面更大。
   - 实现：启用 Pod Security Admission（restricted）；镜像用非 root 用户；`readOnlyRootFilesystem` + emptyDir；drop 所有 capability；seccomp RuntimeDefault。

8. **管理面 UI 直接暴露（P1）**
   - 现状：Grafana、ArgoCD、Chaos Dashboard 走 NodePort，部分用 HTTP，且没有 SSO。
   - 影响：管理面暴露在公网 IP 上，凭据泄露或弱口令的风险高。
   - 实现：统一走 Ingress + TLS + OIDC/SSO；安全组限制来源或只允许 VPN/堡垒机；Harbor 关闭匿名访问；管理面与业务入口分开。

### 9.3 高可用与容量

1. **MySQL 单实例（P0）**
   - 现状：单 Pod + ESSD，节点故障期间不可用。
   - 影响：所有写路径和缓存未命中的读路径中断。
   - 实现：生产换 RDS/PolarDB 多可用区，或 MySQL Operator 一主两从 + 自动 failover；开启 binlog 备份和定期恢复演练。

2. **Kafka 单 broker（P0）**
   - 现状：KRaft 单节点，副本因子 1，broker 挂掉期间事件无法写入。
   - 影响：计数/转码链路中断，恢复前的事件可能丢。
   - 实现：至少 3 broker，副本因子 3、`min.insync.replicas=2`；分区数按消费者上限设置；开启 rack awareness；生产可直接用云消息队列。

3. **入口与观测组件单点（P1）**
   - 现状：ingressgateway、collector、Tempo、Loki 都是低副本。
   - 影响：滚动升级或节点故障时入口/观测中断。
   - 实现：gateway 至少 2 副本 + PDB + 反亲和；collector gateway 多副本；Tempo/Loki 分布式或至少多副本；Alertmanager 集群模式。

4. **数据库连接预算（P0）**
   - 现状：单 Pod `max_open=100`，副本一多，理论总连接远超 MySQL 151。
   - 影响：扩容时连接被拒，表现为 5xx。
   - 实现：按 `max_connections × 安全系数 / 总副本数` 反推每 Pod 池大小；或加 ProxySQL/连接池代理；HPA 扩容前预留连接余量；把连接数纳入容量基线。

5. **扩缩容上限与节点容量（P1）**
   - 现状：`maxReplicas=6` 是配置上限，不是节点上限；没有集群自动扩缩容。
   - 影响：流量上涨时只能扩到 6，之后靠单 Pod 硬扛。
   - 实现：按节点 CPU/内存和单 Pod request 计算可承载副本数；配合 Cluster Autoscaler/节点池扩容；压测前预扩容，避免“边压边扩”的竞态。

6. **扩容竞态与连接拒绝（P0）**
   - 现状：大批 Pod 同时启动时，MySQL 连接出现 `operation not permitted`。
   - 影响：6000 rps 档 60% 失败，恢复依赖测试结束。
   - 实现：确认 Cilium 策略/身份收敛顺序；启动探针 + 连接重试（指数退避）；预扩容代替压测中扩容；必要时把中间件访问策略改为“先放行、后收紧”；压测里单独验证扩容路径。

7. **热点 key（P1）**
   - 现状：同一视频的计数事件落同一分区，单分区消费成为瓶颈。
   - 影响：爆款视频的计数延迟升高，扩副本无效。
   - 实现：生产端本地聚合后批量发送；partition key 加随机桶（`video_id:bucket`）后消费端汇总；增加分区数；监控 per-partition lag。

8. **网关重试放大（P1）**
   - 现状：`retries.attempts=2`，饱和时一次失败变 3 次请求。
   - 影响：延迟被放大到 8s，重试进一步压垮后端。
   - 实现：只对幂等 GET 重试；加 retry budget（按比例限流重试）；`perTryTimeout` 要大于应用 P99 deadline；配合熔断/入口限流；压测验证关闭重试后的拐点。

9. **应用超时预算（P1）**
   - 现状：实验 02 中 400ms 额外延迟就触发大量 `context deadline exceeded`。
   - 影响：慢依赖直接升级为 5xx。
   - 实现：为 HTTP、gRPC、DB、Redis 分别设置明确的 timeout，并保证上层 timeout > 下层；对慢查询加超时和熔断；把超时配置纳入 SLO 评审。

### 9.4 CI/CD 与交付

1. **流水线 13 分钟（P1）**
   - 现状：5 个镜像串行，每个 TaskRun 独立 BuildKit，缓存靠 Harbor 镜像搬来搬去。
   - 影响：反馈慢，紧急修复交付周期长。
   - 实现：合并 5 个 build 到一个 TaskRun，共享本地 BuildKit 状态；backend/frontend CI 并行；每个镜像独立 clone 到 emptyDir，摆脱 RWO 串行；`--output type=image,push=true` 去掉 tar + skopeo；只构建受影响服务。

2. **RWO workspace 限制并行（P1）**
   - 现状：source workspace 是 RWO PVC，只能串行。
   - 影响：无法利用多节点并行构建。
   - 实现：改用 RWX 存储、对象存储拉源码，或每个 Task 自行 clone；workspace 用 emptyDir + 远程缓存。

3. **测试策略偏薄（P0）**
   - 现状：CI 只有 `go vet`/单测和前端检查，没有集成/E2E；ArgoCD 同步后没有自动冒烟。
   - 影响：配置错误只能在运行时发现（如端口名超长、gRPC 命名）。
   - 实现：Testcontainers/kind 跑集成测试；ArgoCD PostSync Job 跑接口冒烟；关键链路（登录→上传→列表→详情→点赞）做 E2E；失败自动回滚。

4. **没有渐进式发布（P1）**
   - 现状：ArgoCD 同步即全量滚动。
   - 影响：坏版本会影响全部副本。
   - 实现：Argo Rollouts 金丝雀 + 分析指标（错误率/P99）；按比例放量，异常自动回滚。

5. **Harbor 生命周期（P2）**
   - 现状：tag 只增不减，没有扫描/签名/保留策略。
   - 影响：磁盘增长，供应链风险。
   - 实现：保留最近 N 个版本 + 按时间清理；推送时扫描；镜像签名与准入校验。

### 9.5 可观测性

1. **服务名不一致（P1）**
   - 现状：Tempo `video-svc`，Loki `video`，tracesToLogs 自动查询失败。
   - 影响：日志与链路无法一键跳转。
   - 实现：统一 OTel `service.name` 为 `video/user/interaction`，或保留名称但在 datasource 里用 `customQuery: true` + `{service_name=~".+"} |= "${__trace.traceId}"`；同步更新看板和 SLO。

2. **头采 30% 过低（P1）**
   - 现状：头采 30% × 尾采 10%，健康 trace 仅约 3%，错误 trace 上限 30%。
   - 影响：日志里的 trace_id 大多在 Tempo 找不到。
   - 实现：SDK 100% 头采，尾采负责丢弃；错误/慢/关键接口 100% 保留，健康 1%～5%；多副本 collector 时用 tail sampling LB 保证同一 trace 落到同一实例。

3. **Exemplar 跳转未配置（P1）**
   - 现状：Prometheus 数据源缺少 `exemplarTraceIdDestinations`。
   - 影响：指标点无法跳到 trace。
   - 实现：在 datasource provisioning 的 `jsonData` 下补 `exemplarTraceIdDestinations: [{name: trace_id, datasourceUid: tempo}]`；重启 Grafana 后验证菱形点。

4. **SLO 指标名不同步（P1）**
   - 现状：spanmetrics 实际指标名带 `traces_span_metrics_` 前缀，部分面板/规则仍用旧名。
   - 影响：SLO 面板无数据，告警不触发。
   - 实现：统一改为 `traces_span_metrics_calls_total` / `_duration_seconds_bucket`；在 CI 里加指标名 lint（对照 collector 实际暴露的指标列表）。

5. **非请求日志没有 trace_id（P2）**
   - 现状：cron、GORM、启动日志直接用 `zap.L()`，没有上下文。
   - 影响：后台任务出问题时无法和 trace 关联。
   - 实现：统一用 `otelzap`/`logger.WithContext(ctx)`；GORM logger 接 context；cron 为每轮任务创建根 span 并注入 logger。

6. **告警缺少演练与元监控（P1）**
   - 现状：告警规则有了，但没定期测试；Alertmanager/webhook 自身没有监控。
   - 影响：真故障时可能发不出去。
   - 实现：定期发测试告警验证钉钉；监控 Alertmanager 通知失败数、队列长度；告警加 runbook_url；多副本 Alertmanager。

7. **Tempo/Loki/Prometheus 单点与保留期（P1）**
   - 现状：Tempo/Loki 单副本，Prometheus 本地 15 天。
   - 影响：观测数据不可靠，无法做长期趋势。
   - 实现：Tempo/Loki 分布式 + 对象存储；Prometheus 远程写 Mimir/Thanos；设置合理的 retention 和降采样。

8. **看板与规则缺少 CI 校验（P2）**
   - 现状：Dashboard JSON 与指标演进不同步。
   - 影响：面板悄悄变成 No data。
   - 实现：Dashboard as Code + `promtool check rules` + 指标存在性检查；变更时跑一次渲染/查询测试。

### 9.6 IaC 与运维

1. **Terraform 本地 state（P0）**
   - 现状：state 在本地，没有锁。
   - 影响：多人操作会冲突，机器丢失会失去资源管理能力。
   - 实现：OSS 远程后端 + TableStore/OSS 锁（按 Terraform 版本选择）；state 加密和版本控制；按环境分 workspace。

2. **备份不完整（P0）**
   - 现状：etcd 有小时级本机快照；MySQL、PVC、对象存储没有自动备份。
   - 影响：机器盘损坏或误删 PVC 时，有状态数据不可恢复。
   - 实现：MySQL 全量 + binlog 备份到 OSS；PVC 快照；MinIO 开版本控制；定期做恢复演练并记录 RTO/RPO；etcd 快照再同步一份到对象存储，避免只留在本机。

3. **EIP 与 IP 硬编码（P1）**
   - 现状：多处依赖 `120.55.117.70`，重建后要手工替换。
   - 影响：漏改一处就起不来（Cilium/apiserver/证书 SAN）。
   - 实现：Terraform output 驱动模板渲染；CI 检查旧 IP 残留；或使用域名 + 内部 DNS，减少 IP 依赖。

4. **destroy 残留云盘（P1）**
   - 现状：直接 destroy 会留下 CSI 动态创建的 ESSD。
   - 影响：持续产生费用，且可能误挂到新集群。
   - 实现：destroy 前删 PVC；定期按 `createdby=alibabacloud-csi-plugin` 巡检；写成一键清理脚本。

5. **没有多环境（P1）**
   - 现状：只有 prod 一套 values。
   - 影响：变更无法先在 staging 验证。
   - 实现：Kustomize overlay / Helm values 分 dev/staging/prod；独立命名空间或集群；ArgoCD 按环境拆分 Application。

6. **漂移与升级（P2）**
   - 现状：ArgoCD 能发现漂移，但 Terraform 没有定期 plan；集群/组件升级没有版本矩阵。
   - 影响：手工改动和版本不兼容会在某次升级时集中爆发。
   - 实现：定时 `terraform plan` + ArgoCD diff 告警；维护 kubeadm/Istio/chart 的升级顺序和回滚方案；升级前跑冒烟和压测。

### 9.7 压测与混沌方法论

1. **压测/混沌未自动化（P1）**
   - 现状：手工 apply/delete，结果只在日志里。
   - 影响：无法回归，容易漏步骤。
   - 实现：Tekton CronJob 定时跑基线；k6 结果 remote write 到 Prometheus 或上传报告；Chaos Mesh 用 Schedule/Workflow；实验前后自动检查基线。

2. **基线检查清单缺失（P1）**
   - 现状：出现过 maxReplicas 未复位、实验叠加、旧 Job 未删。
   - 影响：实验结论失真。
   - 实现：脚本化检查副本数、限流、ScaledObject、混沌对象、后台 Job、Kafka lag；全部符合才允许开始。

3. **数据偏差（P1）**
   - 现状：早期固定 `VIDEO_ID=1` 导致单分区热点。
   - 影响：把测试构造问题误判为系统瓶颈。
   - 实现：随机视频池（已做）；覆盖多接口、多用户；压测数据独立 schema；每次记录数据分布。

4. **压测器瓶颈（P1）**
   - 现状：8000 rps 档 k6 `dropped_iterations` 12.5 万。
   - 影响：测到的是生成器上限，不是系统上限。
   - 实现：监控 k6 CPU 和 dropped；提高 CPU/内存；多 Job 分片；必要时用分布式压测。

5. **实验隔离（P1）**
   - 现状：02 和 03 曾同时生效。
   - 影响：指标互相污染，无法归因。
   - 实现：一次只跑一个实验；用独立命名空间/独立流量；实验结束等指标回基线再开下一个。

6. **可复现性（P2）**
   - 现状：集群已销毁，结果依赖文档记录。
   - 影响：无法快速复现某次结论。
   - 实现：记录 commit、镜像 tag、values、压测脚本版本；提供一键重建 + 一键基线脚本；关键结果归档。

### 9.8 落地顺序

如果只做三件事：**先补 P0 的安全与备份（NetworkPolicy/AuthorizationPolicy、Secret 全量封存、MySQL/Kafka 高可用、etcd/MySQL 备份），再做 P0 的扩容竞态与连接预算，最后做 P1 的可观测关联和 CI 并行**。P2 的优化可以随迭代推进，不必一次性全做。

---

## 10. 如果改造成生产级大集群

如果让我把这个项目改造成真实生产级别，我会按下面的优先级做：

**基础设施**

- 使用托管 K8s（ACK）或多可用区自建控制面，节点池按负载类型拆分（通用/计算/内存）；
- MySQL 换 RDS/PolarDB，Kafka 换阿里云消息队列 Kafka 版，MinIO 换 OSS；自建只保留有特殊需求的组件；
- 入口使用多副本 ingressgateway + SLB，跨可用区；etcd 独立盘、定期备份。

**CI/CD**

- 构建并行化：每个镜像独立 clone/workspace，或使用持久化 BuildKit + 远程缓存；
- 去掉 tar + skopeo，直接 `--output type=image,push=true`；
- 前端/后端 CI 并行，只构建受影响的服务；
- 引入 Argo Rollouts 做金丝雀/蓝绿，镜像签名、SBOM、漏洞扫描进流水线；
- 多环境（dev/staging/prod）用 Kustomize overlay 或 Helm values 分离，ArgoCD 按环境拆分 Application。

**可观测性**

- OTel Collector 以 gateway 集群部署，多副本 + 队列 + 重试；尾部采样按 trace_id 做负载均衡；
- Tempo/Loki 使用分布式部署 + 对象存储，Prometheus 用 Mimir/Thanos 做长期存储；
- SDK 100% 头采，尾部采样保留错误/慢/关键接口；日志全量但分级保留；
- SLO 平台化：错误预算、燃烧率告警、告警路由到 on-call；Alertmanager 多副本；
- 统一服务名，修好 tracesToLogs / exemplars / service graph；
- 对监控链路本身做 meta-monitoring。

**安全**

- 默认拒绝的 NetworkPolicy + Istio AuthorizationPolicy，按服务账号限制调用；
- ArgoCD 接 OIDC/SSO，按角色限制 sync/delete；Tekton 保持最小权限；
- External Secrets Operator / SealedSecret 统一管理凭据，定期轮换；
- 镜像签名与准入控制（Cosign + Kyverno/OPA）；
- Kafka SASL、MinIO 私有桶、数据库每库独立账号。

**稳定性与容量**

- 多可用区、PodDisruptionBudget、反亲和、资源 request/limit 按实测画像配置；
- 容量规划基于压测基线，保留 30% headroom；
- 扩容竞态治理：预扩容、连接池预热、就绪探针与 NetworkPolicy 收敛顺序；
- 混沌工程进入 staging 常规演练，配合 Game Day；
- 成本：按命名空间/团队做成本分摊，非生产环境定时缩容。

---

## 11. 结语

这个项目最大的收获不是「用了多少组件」，而是理解了它们之间的因果关系：

- 端口名写错，gRPC 就会在 Istio 里被当成 HTTP/1.1；
- Kafka 批超时默认 1s，缓存全命中也救不了详情接口；
- 一个视频 ID 就能把 6 个消费者的并行度打成 1；
- 扩容不是越快越好，新 Pod 连不上数据库时，扩得越快错得越多；
- 采样不是「开了就行」，头采比例决定了关联的上限；
- 指标不是越多越好，删掉不用的指标和保留关键指标同样重要。

从「能跑」到「可观测、可压测、可故障演练、可回滚」，中间隔着的就是这些具体而琐碎的工程问题。这个项目把这条路上的坑基本踩了一遍，也把每一步的证据留在了 Grafana、Tempo、Loki 和 progress 文档里。

---

> 附：项目关键数据
>
> - 集群：6 节点（3 master / 3 worker），K8s 1.32，Cilium 1.18，Istio 1.30
> - 业务：3 个 HTTP/gRPC 服务 + 2 个 worker + 1 个 web，基线 11 个 Pod
> - CI：Tekton 5 镜像串行构建，约 13 分钟；ArgoCD 自动同步
> - 压测：3000 rps 读路径 99.99% 成功、p95 48ms；实用上限约 3000～4000 rps
> - 混沌：执行了 CPU stress、Kafka 消费者全停、MySQL 网络延迟；Pod kill 保留设计（背景流量不覆盖 web）
> - 观测：OTel + Prometheus + Loki + Tempo + Grafana + 钉钉告警