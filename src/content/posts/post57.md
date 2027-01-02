---
title: 综合项目实践常见面试题
published: 2027-01-01T20:11:23+08:00
description: 整理综合项目实践中的高频面试题，覆盖 K8s 基础设施、Istio 入口、CI/CD、可观测性、中间件与业务 SRE
image: './images/a57.avif'
tags: [面试]
category: '计算机技术'
draft: false
lang: '中文'
---


## 一、Kubernetes 与基础设施

**1. 这个集群从零到业务可用的安装顺序是什么？关键依赖有哪些？**

按顺序：Terraform 建 VPC、交换机、安全组、ECS、EIP、CLB 和 RAM 角色 → 节点初始化（common → containerd → kubeadm/kubelet/kubectl）→ 离线镜像分发 → kubeadm init、安装 Cilium、master/worker join → 平台组件（local-path、阿里云 CSI、metrics-server、KEDA、Chaos Mesh、cert-manager、sealed-secrets、Istio、Harbor、Tekton、ArgoCD）→ 中间件（MySQL、Redis、Kafka、MinIO）→ 可观测栈（Prometheus、Tempo、Loki、OTel Collector、Grafana）→ ArgoCD 同步业务。

依赖链：Cilium 就绪前 CoreDNS 无法 Ready、节点一直 NotReady；没有 metrics-server，KEDA 的 CPU 触发器拿不到指标；没有 cert-manager，Harbor 和中间件证书出不来；没有 KEDA/Istio CRD，对应的 ScaledObject/Gateway 同步失败；没有 MinIO，Tempo 起不来；中间件没起来，业务 Pod /ready 不过就不会接流量。

**2. 为什么用 Cilium 替换 kube-proxy？启动时有什么坑？**

Cilium 用 eBPF 替代 kube-proxy 后，会接管 ClusterIP、NodePort、LoadBalancer 的转发，kubeadm 安装时会跳过kube-proxy，所以集群里没有 kube-proxy 为 apiserver的Service 写转发规则。Cilium agent 是 DaemonSet，启动后要 watch apiserver 拿到 Node、Pod、Service、Endpoint、NetworkPolicy 等信息才能初始化 eBPF 转发和策略；如果它去连apiserver service，此时还没有规则把流量转到 apiserver，就会形成“先有鸡还是先有蛋”的问题：agent 连不上 apiserver 起不来，CNI 不工作，CoreDNS 拿不到 IP、节点一直 NotReady。因此必须在 Cilium 配置中显式指定 k8sServiceHost 和 k8sServicePort 为真实可连的 apiserver 地址。本项目指向统一入口 EIP 120.55.117.70:6443，和 kubeadm 的 controlPlaneEndpoint 是同一个地址；同时要注意 apiserver 证书 SAN 里要包含这个地址，Cilium 的 ServiceAccount 要有 list/watch 节点和 Pod 等资源的 RBAC，节点到 6443 不能被安全组或 NetworkPolicy 拦住，Cilium 要在 master1 的 kubeadm init 之后、其余节点 join 之前装好。

生产上云上集群的做法：如果用云托管 Kubernetes，控制面入口和 CNI 由云平台管理，一般不需要自己配 k8sServiceHost

**3. NetworkPolicy 怎么设计？哪些情况不用写规则？**

按“主体”拆入站和出站，默认拒绝，只放行：网关到服务 HTTP 端口、服务间 gRPC 端口、到 middleware 的真实端口、到 observability:4317，以及所有 Pod 到 kube-dns:53 和 istiod:15012 的基线。kubectl port-forward 走 apiserver 和 kubelet，不经过 NetworkPolicy。

**4.本地盘和云盘怎么选？**

真实生产里，云盘（阿里云 ESSD这类块存储，通过 CSI 动态供应）主要给“数据不能丢、节点挂了要能换台机器挂回来”的有状态负载用，常见几类：

- 数据库：自建 MySQL、PostgreSQL、MongoDB 等的数据目录、binlog/WAL 放云盘。原因是节点宕机或升级时，云盘可以卸载后挂到同可用区的另一台节点上，配合主从切换恢复；同时支持快照、备份、在线扩容，生命周期独立于节点，还能按重要程度选 ESSD 的 IOPS/吞吐档位。注意云盘是单可用区资源，跨可用区要靠数据库自身的多副本和备份，不是挂一块盘就跨 AZ 了。
- 需要持久化的中间件：自建 Kafka、Redis（开 RDB/AOF）、Elasticsearch 等的数据盘一般用云盘。原因是磁盘上存的就是业务数据本身，Pod 重建或节点故障后必须保留；云盘可以卸载后挂到同可用区的新节点，并支持快照备份、在线扩容和按需选 IOPS/吞吐档位，避免节点本地盘损坏后数据全丢、只能靠副本全量重同步；更省事的做法是直接上云托管 RDS/Redis/Kafka。
- 有状态平台组件：自建 Harbor 的 database 存项目、用户、权限、镜像/tag 元数据等核心数据，redis 存缓存和异步任务队列等，这些数据不能随 Pod 重建丢失，用云盘可以在重调度后保留数据并做快照备份，也可以直接换成外部托管 RDS/Redis 省运维；真正占空间的是 registry 镜像层，数据量大且被多个节点读取，更适合放对象存储（OSS/S3）。
- 监控/日志组件：Prometheus 本地 TSDB、Loki 的 chunks/索引、Tempo 的 WAL 等本地数据盘用云盘，保证 Pod 重调度或节点故障恢复后短期数据还在；长期数据再放对象存储，若丢失数据可从对象存储重建，才考虑本地 SSD。

本地盘（节点本地 SSD，K8s 里常见 local PV、local-path-provisioner等）的目标不是数据安全可迁移，而是性能、成本和数据可重建性，生产常见场景：

- 可重建的临时数据：CI 构建缓存、视频转码/模型推理临时文件、Pod 本地缓存、日志采集器断点位点（checkpoint）等，丢了能 rebuild，放本地盘最划算。
- 分布式存储和多副本中间件：分布式 MinIO、Ceph、Kafka/Elasticsearch/ClickHouse 多副本等，用本地 SSD 换低延迟和高 IOPS，可靠性交给上层多副本；代价是节点故障后要做副本迁移和数据重建。
- 性能敏感且可容忍重启的组件：etcd 等对磁盘延迟敏感，通常用本地 SSD 或高 IOPS 云盘，并靠多节点副本替换故障成员。

**5. terraform destroy 后 MySQL 的云盘为什么还在？**

MySQL 用的这块阿里云云盘不是 Terraform 创建的：K8s 里的 PVC 指定 StorageClass alicloud-disk-essd 后，集群里的阿里云云盘 CSI 驱动会自动在云上创建一块云盘并挂载给 Pod（动态供应），所以它不在 Terraform state 里。StorageClass 配了 reclaimPolicy: Delete：当先停掉使用 PVC 的 Pod，再删 PVC后，K8s 会回收并删除对应 PV，CSI 驱动在 PV 删除流程里再调用云 API 删除底层云盘（如果 reclaimPolicy 是 Retain，则 PV 和云盘都会保留，需要手工清理）。这里的问题是直接 terraform destroy 把集群整个销毁，PVC/PV 的正常删除流程被跳过，CSI 没机会删盘，云盘就会留下来继续计费。所以 destroy 前要先 kubectl delete pvc，或者 控制台手动删除云盘资源。另一个持久化坑：MySQL 的 initdb 只在 PVC 首次初始化时执行，PVC 已存在后补加建库脚本不会重跑，需要手动补执行。生产上initdb 只用于首次初始化。面向已经存在的数据库，每次表结构或数据变更都写成一个带编号的脚本（如`V001__init.sql` 、`V002__add_index.sql` ），记录在 Git 里。迁移工具会维护一张迁移记录表，便于回滚追溯。CI/CD 在部署前用独立 Job 对正在运行的数据库执行脚本。

**6. Secret 和凭据管理怎么做？生产怎么改进？**

仓库只存“凭据契约”：Secret 名称、命名空间、键名和消费者，不存密码本体；Helm values 用 existingSecret 引用，prod 不渲染自建 Secret；真实 Secret 由 kubectl create secret；dockerconfig、webhook config、证书通过 Secret volume 挂载；ArgoCD 管理员密码存 bcrypt 哈希。生产上更常见的做法是外部密钥服务（Vault 或云厂商 KMS 凭据管家）加 External Secrets Operator 定时同步成 K8s Secret，Git 里只留引用路径；注意 Secret 更新后 Pod 不会自动重启，envFrom 场景还要配 Reloader，Vault/ESO 的安装和权限配置也会增加引导阶段的复杂度。

**7. 探针怎么设计？为什么 Readiness 会和“可降级依赖”冲突？**

项目里的探针分两类。user/video/interaction 三个 HTTP 服务：readinessProbe 请求 /ready，livenessProbe 请求 /health。其中 /health 是零 IO 的，只看进程是否还活着，不查任何依赖，避免 MySQL/Redis 抖动导致所有 Pod 被 liveness 批量重启；/ready 会检查 MySQL 和 Redis（带 2 秒超时），检查通过才加入 Service Endpoints 接流量，未通过就摘掉。worker 使用独立的 9091 健康端口，readiness 的 /ready 只查 MySQL（消费是否推进不放进探针，交给 Kafka lag 告警），liveness 的 /health 除了进程存活还额外要求 15 秒心跳在 90 秒内推进，防止消费协程卡死但进程仍在的情况；探针端口不对业务流量开放。/health、/ready 直接注册在 Gin engine 上，不走 /api/v1，也不经过 JWT。

Readiness 和“可降级依赖”冲突，是因为探针的语义和业务降级语义不一致：Redis 在代码里被设计成可降级依赖，缓存未命中可以回源 MySQL，点赞/计数也能降级处理，按理说 Redis 挂了业务应该继续提供降级服务；但 /ready 把 Redis 当硬依赖来检查，Redis 故障超过 failureThreshold 后，三个 HTTP 服务的 Pod 会同时被摘掉 Endpoints，网关直接没有可用后端返回 503，降级路径根本收不到流量。正确做法是让 readiness 只检查“没有它就一定不能服务”的关键依赖（比如 MySQL），Redis 这类可降级依赖不要把结果作为摘流量条件，改为在应用里做超时、回源和降级，并用指标/告警观察 Redis 错误率；如果确实需要临时摘流量，也应该和业务降级开关分开，而不是靠探针一刀切。

## 二、流量入口与 Istio

**8. Gateway、VirtualService、DestinationRule 分别管什么？配置时最容易错哪？**

Gateway 管入口监听端口、Host 和 TLS 终止；VirtualService 管路由匹配、超时、重试、重定向；DestinationRule 管出口连接池、熔断、负载均衡。Gateway 在 istio-system，VirtualService 在 micro-bl（业务侧策略），路由顺序敏感，/api/v1/video/upload 排在 /api/v1/video 前面，/ 放最后，因为 Istio 第一条命中即停止。超时：普通接口 30s，上传 1800s；重试只给 GET（attempts=2、perTryTimeout=5s），DestinationRule 配 connectionPool 和 outlierDetection：连续 5 次 5xx 摘除 30s、最多摘 50%。业务错误统一返回 HTTP 200 + 业务码（原因见第 30 题），所以只有系统 5xx 会触发摘除。

**9. gRPC 端口名为什么会被 Envoy 重置？端口名还有什么限制？**

Istio 按容器端口名识别协议，gRPC 端口名必须以 grpc 开头（如 grpc-video）；写成 video-rpc，Istio 会按普通 HTTP/1.1 转发，gRPC 的 HTTP/2 preface 被 Envoy 重置，表现为 connection reset by peer。另一个限制是 K8s 端口名最多 15 字符，grpc-interaction 超长会让 ArgoCD 报 invalid，模板里做了 trunc 8，变成 grpc-interact。

**10. mTLS 落在哪一层？为什么没上 AuthorizationPolicy？**

PeerAuthentication 在 istio-system 设置 mesh 级 STRICT，只约束注入 sidecar 的 Pod；middleware 和 observability 不注入 sidecar，不受 mTLS 约束，它们和业务之间走应用层单向 TLS（cert-manager 内部 CA 签发），授权靠 Cilium NetworkPolicy。AuthorizationPolicy 暂时没意义：业务 Pod 全部共用同一个 ServiceAccount micro-bl-app，principal 完全一样，区分不了 user、video、interaction，只能做到命名空间粒度；要按服务限制调用关系，必须先把 serviceAccountName 按服务拆开。

**11. 限流为什么要分层？项目现状和局限是什么？**

目前只有入口网关 EnvoyFilter 本地令牌桶：每个 ingressgateway Pod 200 token/s、桶容量 200，所有路由共用一个桶，总限额等于网关副本数 × 200。问题：网关 HPA 扩缩容后总额度不可预期；粒度粗，读接口、写接口、上传、静态资源互相挤占；不认身份，没有用户级限流。完整分层：CDN/WAF 先挡恶意流量；全局限流用 RLS + Redis 在多网关实例间共享计数，按 API、用户、租户分桶；Kubernetes 层用 HPA/KEDA、requests/limits、connectionPool、熔断、DB 连接池保护依赖；业务层用 Redis 计数器/令牌桶按用户和动作做配额。需要监控 429 比例、RLS 延迟与错误、Redis 状态；用户/租户标识必须来自可信认证，不能直接信客户端 Header。

**12. 重试在系统饱和时会有什么副作用？**

压测里看到同一条 trace 出现 3 个 GET /api/v1/video/list span，对应 VirtualService retries.attempts=2：首次请求超时或失败后，网关再打两次，额外请求继续压数据库，延迟和负载被放大。生产上重试只给幂等 GET，并配合重试预算（例如限制重试流量占总流量的10%）、熔断、入口限流；高压时降低重试次数。

**13. 证书体系怎么搭？**

内部一条信任链：selfsigned-bootstrap 自签根 CA micro-bl-ca（10 年）→ CA ClusterIssuer → 签 Harbor、中间件（MySQL/Redis/Kafka/MinIO 单向 TLS）和 Istio 中间 CA。Istio 用的 cacerts Secret 四个键名固定：ca-cert.pem、ca-key.pem、root-cert.pem、cert-chain.pem，istiod 用它给 sidecar 签 SVID。根 CA 通过每 30 分钟运行的 CronJob internal-ca-distributor 分发到 micro-bl、middleware、observability 的 ConfigMap internal-ca。节点 containerd 要单独信任 Harbor CA；BuildKit 要把系统 CA 和 Harbor CA 合并后用 SSL_CERT_FILE 指定，只配 buildkitd.toml 的 ca 取 registry token 时仍会 x509。外部入口证书是 Let's Encrypt 通配符，Cloudflare DNS-01 签发，90 天、到期前 30 天自动续期，Gateway 用 credentialName 引用。

## 三、CI/CD 与 GitOps

**14. 从 push 代码到部署的完整链路是什么？**

GitHub push main → webhook 到 Tekton EventListener（github interceptor 校验 HMAC，CEL 只接 refs/heads/main）→ TriggerBinding/Template 生成 PipelineRun：clone → backend-ci（go vet/build/test）→ frontend-ci（npm ci/lint/build）→ 依次构建 5 个镜像 → 推 Harbor → update-gitops 用 yq 改 manifest 仓库的 values-prod.yaml 中 images.tag（commit SHA）并 push 到 Codeup → ArgoCD 轮询（timeout.reconciliation 180s）发现变更，Helm 渲染并与集群对比，自动同步、滚动更新。GitHub 只发事件，测试、构建、回写、部署全部在集群内闭环；CI 不直接操作集群，Git 是部署的唯一事实来源。

**15. 为什么流水线全部串行？生产怎么优化？**

source workspace 用的是 RWO PVC（2Gi），多个 TaskRun 并行时 Pod 可能被调度到不同节点，同一 RWO 卷跨节点挂载冲突，Pod 卡在 ContainerCreating，所以牺牲效率换稳定性；同时把超时调成 pipeline 2h、tasks 30m，避免 Tekton 默认 1 小时超时。还有重复构建（四个 Go 镜像各自重新进 builder 阶段，门禁和镜像构建各编译一次）、触发粒度粗（任何改动全量构建 5 个镜像）、共享缓存 tag 不可靠（buildcache-go:main 并发互相覆盖）、Task 工具镜像没预热依赖公网等问题。生产方向：source 换 RWX 存储后 DAG 并行；四个 Go target 合并成一个 build-go Task，共用一次 buildkitd 和构建缓存；按变更路径过滤（CEL overlays + when），PR 只跑门禁、合并 main 才构建并回写；同分支新 push 取消旧 PipelineRun；按组件拆 images.tag，只回写实际构建过的组件；缓存 tag 按依赖清单和 Dockerfile 哈希生成。

**16. BuildKit 构建时的典型坑有哪些？**

- BuildKit 取 registry cache token 和推镜像走 Go 默认根证书池，不认 buildkitd.toml 里配的 ca，所以要把系统 CA 和 Harbor CA 拼起来 export SSL_CERT_FILE，否则报 x509: certificate signed by unknown authority。
- rootless BuildKit 以 UID 1000 运行，需要配 runAsUser 1000 和对应的 seccomp/appArmor 设置；clone 以 UID 65532 检出源码，go build 读 .git 会报 dubious ownership，设 GOFLAGS=-buildvcs=false 跳过 VCS 读取。
- update-gitops 中 clone 出来的 repo 属主是 root，yq 镜像默认非 root，直接改文件会 permission denied，需要 clone 后 chmod -R a+rwX repo。
- go mod download 不能用 --mount=type=cache 指望缓存复用：cache mount 不随 registry cache 导出，依赖必须落进镜像层；编译缓存才适合挂 cache mount。

**17. ArgoCD 权限和同步策略怎么管？selfHeal 和 HPA 冲突怎么解决？**

权限两层：AppProject 限制 sourceRepos、destinations（六个命名空间）和 clusterResourceWhitelist（只允许 Namespace、ClusterIssuer）；仓库凭据分离，ArgoCD 只有 manifest 仓库只读凭据，写权限只给 Tekton 的 gitops-token。同步策略 automated prune/selfHeal，配合 ApplyOutOfSyncOnly、CreateNamespace、PrunePropagationPolicy=foreground、PruneLast 等选项。HPA/KEDA 会自动改 Deployment replicas，selfHeal 会把副本数改回 Git 里的值，导致来回拉扯、Pod 反复重启，所以要用 ignoreDifferences 豁免 HPA 管理的 replicas 字段。生产上平台组件和业务分 Application/AppProject，并配 Git webhook + 轮询兜底；当前只有轮询（Codeup 无法回调内网 ArgoCD）。

## 四、可观测性

**19. 指标、链路、日志三条链路怎么串起来？**

业务进程通过 OTLP gRPC 把 traces 和 metrics 推给 otel-collector gateway：traces 分两条管道，一条进 spanmetrics connector 派生 RED 指标（经 :8889 暴露给 Prometheus 抓取），另一条 tail_sampling → Tempo；业务不直接暴露 /metrics，Prometheus 只抓 collector 的 8889，抓取目标固定，不随业务副本数变化，也不用为每个业务 Pod 开网络策略。日志：业务 stdout JSON（zap）→ 节点上的 otel-collector-agent DaemonSet（filelog）→ Loki；filelog 位点存 hostPath，重启不回灌历史日志。三端关联靠 trace_id：Prometheus exemplar 带 trace_id 跳 Tempo；Loki derivedFields 从日志正文提取 trace_id 跳 Tempo；Tempo tracesToLogsV2 按 trace_id 查 Loki。Grafana 数据源 uid 固定为 prometheus、tempo、loki。

**20. 头采和尾采为什么叠加后数据很少？业务失败为什么容易漏？**

业务 SDK 头采 0.3，Istio ingress 头采也是 30%（下游 ParentBased 跟随父 sampled），只有 30% 的 trace 会到 collector；尾采虽然配了 errors 100%、slow（>2s）100%、transcode.result=failed 100%、健康 10%，但前面没进 collector 的 70% 错误和慢请求根本捞不到，健康链路最终保留率约 30% × 10% ≈ 3%。另外业务失败是 HTTP 200 + 业务码 code=4（原因见第 30 题），如果 span status 没显式置 ERROR、也没有稳定属性（如 transcode.result=failed），尾采会按健康链路处理；转码是分钟级异步链路，decision_wait 10s 只能等同步段，根 span 可能已被健康策略丢弃。改进：头采统一 100% 把决策收敛到尾采；异步长链打 keep.trace=true 属性并加 string_attribute 策略；业务失败显式标 ERROR；统一头采来源避免 Istio 和 SDK 两边比例割裂。

**21. 哪些观测口径问题会导致 No data 或关联失败？**

- spanmetrics 实际暴露的指标名带 connector 前缀：traces_span_metrics_calls_total、traces_span_metrics_duration_seconds_bucket，按 calls_total 查会一直 No data。
- Tempo 的 service.name 是 video-svc 等，Loki 的 service_name 是 video/user/interaction；Tempo “Logs for this span” 默认按服务名拼查询会查不到日志，要改成按 trace_id 全文检索：tracesToLogsV2 里 filterByTraceID/filterBySpanID 设为 false、customQuery: true，query 用 __trace.traceId 拼 LogQL；日志正文里的 trace_id 必须是 32 位，长度不对也查不到。
- Prometheus 数据源缺 exemplarTraceIdDestinations（放在 jsonData 下）时，指标点无法点击跳转 Tempo。

**22. 告警和 SLO 怎么设计？燃烧率是什么？**

SLI 是可直接测量的指标或计算方式；SLO 是带时间窗口的内部目标；SLA 是对外商业承诺。项目有四条 SLO：进程可用性（5xx/panic，99.5%/1h）、上传成功率（99%/1h，排除 client_error）、转码成功率（95%/1h）、计数新鲜度（P99 < 10s，5m 滑窗）。先用 recording rule 把 5 分钟、1 小时成功率预计算成指标，看板和告警直接引用。燃烧率 = 实际错误率 / 允许错误率（1 - SLO）；多窗口多燃烧率用短窗口快速发现、长窗口确认持续性，避免单窗口抖动误报，例如 5m 和 1h 都大于 14.4 倍为快烧 critical、6h 和 3d 都大于 1 倍为慢烧 warning。告警流：PrometheusRule 求值 → pending（还没持续够 for）→ firing → Alertmanager 去重、分组、路由、抑制 → dingtalk-webhook → 钉钉。监控链路自身也要监控：MetricsAbsent（absent_over_time(calls_total[5m])）看指标断流，up == 0 看抓取目标失败，collector 自身队列、拒绝、导出失败也要看板告警。

**23. otel-collector 为什么不能直接加副本？生产怎么高可用？**

当前 otel-collector 单副本同时做接收、尾采、spanmetrics 派生。tail_sampling 要求同一 trace_id 的 span 落到同一实例才能完整决策；spanmetrics 的聚合值在实例内存里，多副本各持一部分，只抓一个副本会丢数据。所以不能简单把 replicas 改成 3，生产要按职责拆成三个独立 Deployment：

![OTel Collector 生产高可用分层](./images/otel-collector-ha.svg)

- **无状态接收层（N 副本，可 HPA）**

Deployment otel-collector-receiver 挂普通 ClusterIP Service，业务仍然只往一个 OTLP 地址推，不需要改业务配置。配置是 otlp receiver → memory_limiter → batch → 分流：这里不跑 tail_sampling，也不在内存里做跨 span 聚合，任意副本接请求都行，挂了换一个副本。traces 分两路：一路通过 loadbalancing exporter 发到尾采层，用于最终写 Tempo；另一路只过滤业务 HTTP span（filter/only-app-spans）后，连同业务 metrics 一起发给指标层，用于 spanmetrics 派生（必须在尾采之前算，避免采样让错误率失真）。

接收层的 loadbalancing exporter 要配置 routing_key: traceID，并用 DNS resolver 指向尾采层的 headless Service，让同一 trace 的 span 按 traceID 哈希固定落到同一个尾采 Pod：

```yaml
exporters:
  loadbalancing/traces:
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

- **尾采层（M 副本，headless Service）**

Deployment otel-collector-tail 加 headless Service（clusterIP: None），DNS 会返回所有尾采 Pod 的 IP，接收层才能按 traceID 哈希分别投递，而不是被 Service 随机转发打散。配置仍是 otlp receiver → memory_limiter → tail_sampling → batch → otlp/tempo：decision_wait 10s，errors、business-failure、slow>2s、healthy 10% 这些策略保持不变；因为同一条 trace 的 span 都在同一个 Pod，决策看到的链路是完整的。M 个副本一起分摊 trace 量和内存，按内存/decision_wait 压力扩 M；某个尾采 Pod 重启时，正在决策、尚未导出的 trace 可能丢，这是水平扩展换来的取舍，需要用接收层队列重试和监控尽量降低影响。

- **指标层（K 副本，独立扩容）**

Deployment otel-collector-metrics 同时接收业务 metrics 和接收层复制来的全部业务 span，跑 spanmetrics connector 派生 RED 指标，prometheus exporter 在 :8889 暴露。它不需要 trace 亲和，每个 Pod 各自累计自己处理的那部分请求；所以 Prometheus 不能只通过一个 Service 抓取某一个 Pod，而是用 PodMonitor 按标签选中所有指标 collector Pod，逐个抓取每个 Pod 的 :8889。查询时再跨 Pod 聚合：

- 请求量 / 错误率：sum by (service_name, http_route, http_status_code, http_method) (rate(traces_span_metrics_calls_total[5m]))
- P95 延迟：histogram_quantile(0.95, sum by (le, http_route) (rate(traces_span_metrics_duration_seconds_bucket[5m])))

Pod 重启导致的 counter 归零由 rate() 自动处理，不需要人工修正。

- **配套原则**

接收层按入口流量扩 N 副本（HPA），尾采层按内存和 decision_wait 压力扩 M，指标层按 span/metrics 写入量扩 K，三者互不影响；Prometheus 自身也要多副本 + 远程长期存储（对象存储后端 Mimir/Thanos），否则 Prometheus 仍然是单点；exemplar 继续保留 trace_id 以便从指标跳 Tempo；监控链路自身要有 MetricsAbsent（指标断流）、up == 0（抓不到目标）、collector 队列/拒绝/导出失败告警，避免监控宕机时业务告警“变安静”。

另外也可以考虑托管可观测性方案，如云厂商的 APM（应用性能监控）：业务仍用 OTel SDK 埋点，采集端或网关把数据发到厂商接入点，存储、查询、采样、告警和高可用都由平台负责，省掉自建 collector 分层和后端存储的运维；代价是数据出集群、按量计费、受厂商接口/网络和合规约束，适合团队规模小或没有专职可观测性运维时使用。

## 五、中间件与业务 SRE

**24. Kafka 生产消费语义是什么？毒消息和降级缓冲有什么坑？**

项目里 Kafka 是转码任务队列 + 跨域计数通道，一共 4 个 topic：video.transcode（video→worker-transcode）、video.playcount（video→worker-playcount）、video.likecount（interaction→worker-likecount）、video.commentcount（interaction→worker-commentcount），分区 key 都是 video_id，保证同一视频的计数增量按序落到同一分区。

生产端：acks=all 保证消息写入所有同步副本，Hash 分区，BatchTimeout 10ms，同步发送；Producer 开了 AllowAutoTopicCreation，但能否自动建 topic 还取决于 broker 的 auto.create.topics.enable，分区数取 num.partitions=6。消费端：FetchMessage → handler → CommitMessages，是 at-least-once；计数类重复消费会多算，转码有幂等检查（视频已经 published 就直接跳过）。

毒消息的坑：如果某条消息（比如 video_id 对应对象不存在、编码不支持）handler 每次都报错，而消费循环选择“失败不提交 offset、重试同一条”，那么 offset 会一直卡在这条消息上，后面该分区的消息全都消费不了，整个分区堵死。项目现在的做法是 handler 报错也记日志并提交 offset，保证分区继续推进，代价是丢这一条任务：转码视频可能永远停在 transcoding，计数消息少算。目前没有 DLQ，也没有失败原因指标，只能靠日志和视频状态对账发现；生产改进是加 video.transcode.dlq 死信 topic 和 failure_reason 指标/告警。

降级缓冲的坑：点赞/播放这类计数请求不是强依赖 Kafka 成功，所以代码先在请求里直接 Publish，成功就返回 result=published；如果失败（超时、leader 不可用、TLS 错误），就放进一个最多 10000 条的内存环形缓冲，返回 result=deferred，接口仍然返回 200，后台 drainLoop 按 1s→2s→…→30s 指数退避重放。问题是：缓冲满时丢最旧一条只写日志，deferred 标签也区分不了“最后重放成功”还是“被丢弃”；进程退出时内存缓冲直接消失，PublishBuffer 没有 Close、停机时不会 flush，Pod 重启或发版就会丢掉全部缓冲消息。所以需要补 Close 并在停机时 flush，同时增加 kafka_publish_dropped_total 和缓冲深度指标，缓冲满能看日志（publish buffer full）或告警。

**25. kafka-go 踩过什么坑？单分区热点和负 lag 怎么看？**

kafka-go v0.4.51 的 Writer{Async:false} 不设 BatchTimeout 时默认等 1s 才 flush，详情接口每条同步发播放量事件就卡约 1s；Tempo 里根 span 1007ms 但子 span 都在 5ms 内结束，定位后设 BatchTimeout: 10ms 恢复。单分区热点：k6 固定 VIDEO_ID=1，所有播放量按 video_id 哈希进 partition 4，HW 348,839、lag 207,088，其余分区几乎为 0；同一分区消费组内只有一个 consumer 能消费，worker-counters 扩到 6 副本也只有 1 个在干活。这是热点 key 问题，不是 KEDA 扩容问题；测试改用 VIDEO_ID_POOL=1-201 打散。

**负 lag**：Kafka Consumer Lag 表示分区最新 Offset 与 Consumer Group 已提交 Offset 的差值：Lag = LatestOffset − CommittedOffset，正常情况下不应为负数。

但 Kafka Exporter 在采集分区最新 Offset 和 Consumer Group 已提交 Offset 时，可能采用两次独立的查询，不是同一时刻的原子快照。例如 Exporter 先取到最新 Offset 为 1000，随后消费者继续消费并提交了 Offset 1005，Exporter 再取已提交 Offset 得到 1005，最终算出 -5。因此采集时序不一致会产生短暂的负 Lag。另外还要考虑 Exporter 版本缺陷、Offset 被重置、分区重建/数据变化等情况，不能仅凭负数就直接认定为采集噪声。

监控判断要同时看当前积压量和变化趋势：Lag 为 0 表示消费者已经追上最新 Offset；Lag 为正说明存在未消费积压，要结合业务阈值判断是否异常；Lag 持续增长说明生产速度超过消费速度；Lag 为负本身属于需要排查的异常指标，不能直接视为正常消费状态。只有当负 Lag 长期围绕 0 小幅波动，且消费者 Offset 正常推进、用 Kafka CLI 查询正常、没有明显消费错误时，才能进一步判断是 Exporter 采集时序问题。

![Kafka consumer group lag 为负的 Prometheus 曲线](./images/kafka-negative-lag.png)

回到这张图：它是未经 clamp 的原始查询 `sum by (consumergroup) (kafka_consumergroup_lag)` 最近 1 小时的曲线，可见 worker-transcode 的值在 -5、-4、-3 之间呈阶梯变化，始终是绝对值很小的负值，窗口内没有出现持续为正且不断上升的 lag。这种形态可以怀疑是采集时序问题，但仍要按上面的口径核实：消费者 Offset 正常推进、Kafka CLI 查询无积压、没有频繁 rebalance，才能判定为正常噪声；如果负值幅度很大、长期不回归或突然大幅跳变，就要排查 Offset 重置、分区重建或 Exporter 缺陷。展示时按 partition clamp 后再聚合，图就会变成贴近 0 的平稳线，同时原始指标继续保留用于观察 Exporter 本身是否异常。

**26. MySQL 索引和分页怎么优化？**

复合索引按“等值条件 → 排序字段 → 范围字段”排列，排序和游标字段放最后，才能同时吃到过滤和 ORDER BY；低基数列（status、deleted_at）单独建索引意义不大，要和 created_at/id 组合；尽量覆盖查询列但别把大字段塞进索引；避免索引列函数、隐式类型转换、前导通配；OR 拆 UNION 或分开查；用 EXPLAIN 看 type/rows/Extra，重点处理 Using filesort、Using temporary。分页：LIMIT offset, size 在大偏移时要扫过并丢弃前 offset 行，越翻越慢且期间插入会出现重复/漏项；游标分页用 (created_at < ? OR (created_at = ? AND id < ?)) 配合 ORDER BY created_at DESC, id DESC LIMIT 20，扫描量约等于 pageSize，适合信息流/评论/关注，代价是不能直接跳页；offset 要设最大深度。点赞幂等用 (user_id, video_id) 唯一索引 + OnConflict DoNothing。

**27. Redis 缓存击穿和 singleflight 的局限？**

缓存未命中时，同一进程内相同 key 的并发请求只让一个 goroutine 回源，其余等待并共享结果，用来解决热点 key 刚过期瞬间大量请求打 DB；context.WithoutCancel 让首个请求断开时回源和回填不中断。局限：只在单进程生效，3 个 Pod 就是 3 个 singleflight，仍可能 3 次回源；只合并完全相同的 key；等待者共享首个请求的结果和错误，第一个慢全部慢、第一个失败全部失败；不缓存结果，回填失败下次还会回源；对跨分片热 key、大 key、批量 miss 无效。补充手段：跨 Pod 分布式锁/租约、stale-while-revalidate、本地缓存 + TTL 抖动、概率提前过期、预热、限流队列。

**28. MinIO 公开直链和预签名怎么选？上传为什么是瓶颈？**

项目里 MinIO 存头像、视频源文件、转码产物和封面，MySQL 只存对象 key，接口返回公开直链或预签名 URL，两种方式的区别和风险：

- 公开直链：PublicRead=true 时服务启动会把 bucket 设为匿名只读，URL 是 scheme://endpoint/bucket/key。适合公开视频、封面、头像这类任何人可看的资源，对 CDN 友好；风险是拿到 URL 就能读，bucket 策略配错会暴露对象。
- 预签名：PublicRead=false 时用 PresignedGetObject 生成带签名和过期时间的 URL（默认 TTL 24 小时）。适合私有文件、按用户或按次授权下载；签名绑定 host、路径、方法和过期时间，改域名会失效，URL 泄露后有效期内仍可被复用。生产建议公开和私有资源分 bucket，私有资源用短 TTL，对象设置正确的 Content-Type 和 Cache-Control，不要把带签名的 URL 全量写日志。

上传为什么会成为瓶颈：目前上传要经过业务 Pod 转发，大文件会占用 video Pod 的 CPU、内存、带宽和临时磁盘，上传连接最长可到 1800 秒，上传压力大时要扩整个 video 服务；更好的做法是浏览器用预签名 URL 直传 MinIO，应用只负责签发 URL、校验和记录元数据；另外浏览器访问媒体要走 media 域名 → Istio Gateway → MinIO（用公网通配证书，不能直接用内部 CA 证书），集群内业务访问走 minio.middleware:9000

**29. 服务端超时和停机预算怎么设计？**

超时和停机都要按“层”来算预算：外层超时要大于内层总预算，内层要能及时截断，避免请求一直挂着或外层先放弃、内层还在干活。

超时分三层：

- 网关层：普通接口 30s、上传 1800s 的超时和 GET 重试配置见第 8 题；关键预算约束是重试总耗时 5s × (2+1)=15s 小于 30s，避免外层超时先到、重试没机会发生。
- 业务 Context 层：gRPC 客户端每次调用 3s 超时；视频详情串行调 GetUser、GetVideoUserState、IsFollowing，再叠加多条串行 DB 查询，没有整体 deadline 时最坏 9s+。入口 30s 只是最后兜底，不能当业务目标；做法是在 logic 入口加 context.WithTimeout 总预算（详情约 1s，普通列表/写 3~5s，上传约 25 分钟小于网关 1800s），后续 DB/Redis/gRPC 都用这个 ctx，子调用更长的超时会被父 ctx 截断。混沌给 video→MySQL 注入 200ms 延迟后出现大量 context deadline exceeded、5xx 46.5%，说明串行依赖没有总预算时，“只慢不坏”也会变成大量 5xx；能并行的查询还应并行。
- 停机窗口层：应用优雅停机预算是 HTTP Shutdown 30s + gRPC GracefulStop 10s + OTel flush 5s，最坏 45s；K8s 默认 terminationGracePeriodSeconds 是 30s，会导致收尾没做完就被 SIGKILL，所以 Pod spec 调到 60s（service 和 worker 两个模板都要）。

停机顺序：先停 HTTP 再停 gRPC（停止接收新请求、给在途请求时间），再 flush OTel（避免丢最后一批 span），最后关业务资源和 Kafka Producer、Redis、MySQL；worker 是 cron.Stop、等消费和 flush 协程退出并做最后一次聚合 flush、关健康端口、OTel flush。被 SIGKILL/OOMKill 时计数 pending 和 PublishBuffer 不会 flush，会丢数据。生产上还要注意 K8s 删 Pod 时 Endpoints 摘除和节点转发规则更新有延迟，进程收到 SIGTERM 立刻关闭监听仍可能被转发到，通常加 preStop sleep 或让 readiness 先失败等一会再退出，且 terminationGracePeriodSeconds 要大于应用各段预算之和并留余量。

**30. 为什么业务错误用 HTTP 200 + 业务码，系统错误才用 500？**

这样 5xx 只代表 panic、框架级故障或下游故障，职责清晰。Istio 的 outlierDetection 和 spanmetrics 的 5xx 指标都看 HTTP 状态码或 span status：业务错误如果返回 5xx，会把实例误摘除、并污染 5xx 告警；统一走 200 + 业务码后，outlierDetection 只对系统故障生效（见第 8 题），代价是登录失败、参数错误这类业务失败在 5xx 指标里看不到，需要用业务指标（result 标签）或 span 属性观察。业务失败如何进尾采和链路见第 20 题。

## 六、测试

**31. 压测怎么设计？怎么从结果判断系统上限？**

压测工具用的是 k6（grafana/k6:0.54.0）：脚本通过 ConfigMap 挂载，在集群内起一个 K8s Job 跑，请求地址是集群内的 istio-ingress Service，带 Host 头和测试数据，不走公网 SLB/Cloudflare，避免公网带宽把结果带偏。读脚本 k6-read.js 按比例混合请求视频列表、视频详情、用户作品和评论列表，每个请求校验 HTTP 200 和业务码 code=3；写脚本 k6-write.js 用登录拿到的 x-access-token 压点赞/取消点赞。压测数据提前灌好 201 条 published 视频，用 VIDEO_ID_POOL=1-201 随机取详情 ID，把播放量事件打散到 Kafka 的 6 个分区。

冒烟测试的设计：用 constant-vus（k6 的一种执行器executor：在指定时长内保持固定数量的 VU（虚拟用户） 并发执行脚本。），5 个并发跑 30 秒，阈值是请求失败率 <1%、checks >99%。它的作用不是测性能，而是正式加压前先低成本验证脚本本身、入口链路（Service DNS、Host 头、Gateway 路由）、测试数据、鉴权 token 和业务返回码都正常；避免一上来就 ramp，脚本或数据有问题时把“测试问题”误判成系统故障。

压测主要测两类地方：一是读路径（列表、详情、用户作品、评论），实际覆盖入口网关、Istio 路由和限流、三个 HTTP 服务、服务间 gRPC、MySQL/Redis、Kafka 生产；二是写路径（点赞/取消点赞，token 15 分钟有效所以只压 30 rps 跑 2 分钟），覆盖写接口和 Kafka 计数链路。压高 RPS 前会把网关每 Pod 200 rps 本地限流临时调大，否则先撞 429 测不到后端；同时确认 HPA/KEDA 的 maxReplicas 和监控看板正常。

采用阶梯式增加 RPS，而不是一上来打满：k6 用 ramping-arrival-rate 执行器，控制的是“每秒目标请求数”而不是固定 VU，更接近真实流量模型，也能在不同响应时间下保持目标 RPS 便于横向比较。执行顺序是 smoke → ramp 10→50→100→150 rps 基线 → breakpoint 100→3000 rps 找拐点 → limit 2000→6000 rps 找崩溃点。每档都保留一段平台期，原因是 KEDA/HPA 轮询和扩容需要时间（比如 KEDA 30 秒轮询 + 滚动扩容），阶梯和停留能让系统预热、扩容完成，从而分清“冷启动抖动”和“真实瓶颈”，也能看到失败率、延迟随流量从哪一档开始恶化；ramp 在低负载时配上失败率<1%、p95<500ms、p99<1s 阈值作为继续加压的前提

最后怎么总结：先看 ramp 基线，第一次暴露了 gRPC 端口名不对导致 14.83% 失败，修好后又通过慢 span 发现 kafka-go BatchTimeout 默认 1s，改成 10ms 后恢复；复测 0 失败。breakpoint 到 3000 rps 时 126 万请求只失败 5 条（99.99%）、p95 48ms，用户侧没有明显拐点，但内部 video/user HPA 已经顶到 6/6、MySQL 连接 124/151，说明接近配置和资源边界。limit 冲到 8000 rps 时失败率 60.15%、p95 2.19s、max 60s、k6 dropped_iterations 125,853，主因是快速扩容时 Cilium 身份/网络策略在新 Pod 大批创建前没收敛，导致 MySQL 报 connect: operation not permitted（6 万+条）.综合“失败率和业务 code=3 比例是否持续 >1%、p95/p99 是否陡增、后端资源是否顶到 maxReplicas/MySQL 连接/节点 CPU 等配置上限给出当前配置实用上限约 3000～4000 rps，并强调这个数字是绑定当前副本数、maxReplicas 和限流配置的；继续加压前应先调大 maxReplicas、预扩容，否则瓶颈是配置而不是集群。

## 七、开放题

**33. 这个项目还有哪些可以改进的点？你会怎么排优先级？**

- 可观测性：collector 单点拆成无状态接收 + traceID 路由的尾采 + 独立指标层；头采改 100% 把采样决策收敛到尾采；Prometheus 多副本 + 远程存储；补监控链路自身告警（断流、up == 0、collector 自身指标）。
- CI/CD：source 改 RWX 实现并行；合并 build-go 复用 BuildKit；按路径触发、PR/main 分流、同分支取消旧任务；按组件 tag 回写；缓存 tag 用依赖指纹；Git webhook 走内网 TLS 替代 NodePort，ArgoCD 补 webhook + 轮询兜底。
- 流量与安全：全局限流 RLS + Redis 按路由和用户分桶；拆分每服务 ServiceAccount 后上 AuthorizationPolicy；管理 UI 走内网/SSO/VPN 替代 NodePort；安全组禁止 0.0.0.0/0，节点不绑公网 IP 统一走 NAT 网关。
- 数据与中间件：MySQL 主从/高可用、连接池与超时预算、评论/关注改游标分页；MinIO 换 OSS 或分布式 MinIO；Harbor 存储换对象存储、数据库/Redis 外部化；Kafka 加 DLQ、PublishBuffer Close 和 dropped 指标；修正 Redis readiness。
- 配置与凭据：Terraform 远端 state + 锁；Vault/KMS + ESO 管理凭据并配 Reloader；梳理集群引导顺序。

**34. 你怎么理解 SRE？项目里怎么体现？**

SRE 不是等故障了再救火，而是用软件工程手段控制可用性：定义 SLI/SLO 和错误预算，用监控、告警、值班、复盘、变更管理形成闭环，持续降低重复劳动和单点风险。这个项目里的体现：用 spanmetrics、业务指标和四条 SLO 量化质量；用 for 和燃烧率做告警而不是只看瞬时值；用自动化 CI/CD、GitOps、ArgoCD selfHeal 管变更和漂移；用压测和混沌主动找瓶颈和故障（Kafka 批超时、网关重试放大、扩容竞态、依赖降级冲突）；把“业务返回 200 但内部失败”通过业务指标和 span 语义显性化。