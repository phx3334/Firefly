---
title: 云原生综合项目实践（上）
published: 2026-12-06T20:11:23+08:00
description: 主要介绍业务源码方面的实践和问题
image: './images/a52.avif'
tags: [项目实践]
category: '计算机技术'
draft: false
lang: '中文'
---

## 1. 业务代码全貌

### 1.1 进程与端口

```text
浏览器
  │ HTTP /api/v1/user/*  /api/v1/video/*  /api/v1/interaction/*
  ▼
istio-ingressgateway
  ├── user:8081          gRPC 9081
  ├── video:8082         gRPC 9082
  └── interaction:8083   gRPC 9083

同步调用（集群内 gRPC）：
  user → video
  video → user、interaction
  interaction → video、user

异步调用（Kafka）：
  video ──video.transcode────────────► worker-transcode ──► MinIO/MySQL
  video ──video.playcount────────────► worker-counters ──► MySQL
  interaction ──video.likecount──────► worker-counters ──► MySQL
  interaction ──video.commentcount───► worker-counters ──► MySQL
```

| 进程 | 对外 | 对内 | 只写库 | 主要依赖 |
|---|---|---|---|---|
| user-svc | `/api/v1/user/*`，HTTP 8081 | gRPC 9081 | `feed_user` | MySQL、Redis、MinIO、video gRPC |
| video-svc | `/api/v1/video/*`，HTTP 8082 | gRPC 9082 | `feed_video` | MySQL、Redis、MinIO、Kafka、user/interaction gRPC |
| interaction-svc | `/api/v1/interaction/*`，HTTP 8083 | gRPC 9083 | `feed_interaction` | MySQL、Redis、Kafka、video/user gRPC |
| worker-counters | 无 | 探针 9091 | `feed_video` | MySQL、Redis、Kafka |
| worker-transcode | 无 | 探针 9091 | `feed_video` | MySQL、MinIO、Kafka |

依赖端口：MySQL 3306、Redis 6379/26379、Kafka 9092、MinIO 9000（TLS）、otel-collector 4317。gRPC 只走集群内 Service DNS，不经 ingress；Service/containerPort 名必须以 `grpc-` 开头，否则 Istio 按 HTTP/1.1 识别，gRPC 会被重置。

### 1.2 前缀路由匹配：看的是请求路径，不是地址栏

浏览器地址栏和网关看到的路由不是一回事。地址栏是前端路由，网关只看 HTTP 请求行里的 Host、方法和路径。

以视频上传为例：

- 用户在页面点“上传”，地址栏可能还是 `/upload` 或 `/video/42`，这是 Vue Router 管的；页面不会因为地址栏是 `/video/42` 就自动发一个 `/video/42` 的业务 API 请求。
- 前端 `request.ts` 的 `baseURL: '/api/v1'`，`video.ts` 调 `/video/upload`，拼起来才是真正的请求路径 `/api/v1/video/upload`。
- 后端 `video` 路由组注册 `POST upload`，完整路径同样是 `/api/v1/video/upload`。
- Gateway 的 VirtualService 按 `uri.prefix: /api/v1/video/upload` 匹配，命中后转给 `video:8082`。

所以“这次请求的路由是什么”不是从地址栏猜的，而是浏览器根据 `fetch`/XHR 的 URL 生成请求行，网关按请求行里的 path 匹配。地址栏里的 `#hash` 根本不会发给服务端，query 参数也不会参与 prefix 匹配。

几个容易混的点：

- 地址栏 `/video/42` 是前端页面路由；真正的 API 可能是 `/api/v1/video/detail?video_id=42`，两者可以完全不同。首次直接打开 `https://temporary-demo.xyz/video/42` 时，浏览器确实会请求 `/video/42` 拿 HTML，但那是 web 静态路由（VS 的 `/` 兜底到 web），不是业务 API；页面加载后的 API 又是另一批请求。
- VS 的 prefix 是“代码契约”，前端 baseURL、后端 router group、VS 三处必须一致；改一处漏一处就会 404。
- 顺序敏感：`/api/v1/video/upload` 必须排在 `/api/v1/video` 前面，`/` 必须最后；Istio 第一条命中即停止。
- Host 也要匹配：Gateway/VS 先看 Host/SNI，再看 path；`media.temporary-demo.xyz` 和 `temporary-demo.xyz` 可以走不同 VS。
- 浏览器地址栏里看到的是 `https://temporary-demo.xyz/video/42`，但视频播放请求是页面里 `<video src="https://media.temporary-demo.xyz/...">` 发出去的，那个 URL 不在地址栏里。

### 1.3 目录与分层

```text
server/
├── cmd/            # 进程入口：只做装配
├── internal/       # 业务域：user / video / interaction
│   └── <domain>/   # router → handler → logic → repository → clients/publisher
├── pkg/            # 与业务无关的公共能力
│   ├── appboot/    # 三服务统一启动骨架
│   ├── auth/       # JWT 与鉴权中间件
│   ├── otelx/      # OTel 初始化、Gin 埋点、Kafka 头透传、日志关联
│   ├── gormx/      # MySQL 连接池 + SQL span
│   ├── redisx/     # Redis 连接、键规范、Hash/ZSet、验证码
│   ├── kafkax/     # Producer/Consumer/PublishBuffer
│   ├── storagex/   # MinIO 抽象
│   └── httpx/ apperr/ config/ log/ util/
└── api/            # proto 契约与生成代码
```

| 层 | 职责 | 约束 |
|---|---|---|
| `cmd/*` | 选服务名、库名、端口，装配 repo/logic/handler | 不写业务规则 |
| handler | 参数绑定、调用 logic、统一响应 | 不碰 DB/Redis |
| logic | 缓存、幂等、事务边界、跨服务编排、错误分类 | 不关心驱动细节 |
| repository | GORM 查询、Redis 结构、Kafka 发布 | 不做 HTTP 响应 |
| `pkg/*` | 连接、埋点、日志、通用原语 | 不反向依赖 `internal` |

每个服务只写自己的库，跨域读走 gRPC，跨域计数走 Kafka。这条边界同时是故障域边界。

### 1.4 进程入口：cmd 装配，appboot 管生命周期

`cmd/*/main.go` 不写启动/停机逻辑，只把“这个服务需要什么”交给 `appboot.Run`。以 user-svc 为例：

```go
func main() {
	appboot.Run(appboot.Options{
		ServiceName:     "user-svc",
		DefaultDBName:   "feed_user",
		DefaultHTTPPort: 8081,
		DefaultGRPCPort: 9081,
		NeedsStorage:    true,
		AutoMigrate:     user.AutoMigrateUser,
		Prepare: func(d *appboot.Deps) (*appboot.Wiring, error) {
			// 构造 repo / logic / handler ...
			return &appboot.Wiring{
				Routes: func(public, private *gin.RouterGroup) {
					user.RegisterRoutes(public, private, handlerGroup)
				},
				GRPC: func(s *grpc.Server) {
					pb.RegisterUserServiceServer(s, user.NewUserGRPCServer(repos.AccountRepo, repos.FollowRepo, d.Storage))
				},
			}, nil
		},
	})
}
```

启动顺序：

```text
LoadConfig + applyDefaults（环境变量优先，否则用 cmd 默认库名/端口）
→ zap → otelx.Init
→ gormx.InitGorm + 可选 AutoMigrate
→ redisx.ConnectRedis → kafkax.NewProducer（懒连接）
→ storagex.NewStorage（仅 user/video）
→ Prepare(deps) 返回 Wiring{Routes, GRPC, Close}
→ newEngine：全局中间件 + /health + /ready
→ publicGroup / privateGroup（private 挂 JWTAuth）→ Routes
→ http.Server + grpc.Server → ListenAndServe / Serve
→ signal.NotifyContext(SIGINT/SIGTERM) → 停机
```

关键点：

- `otelx.Init` 必须在 `gormx` / `redisx` 之前，这两个包靠 `otelx.Enabled()` 决定是否挂自动埋点；初始化失败只降级，不阻断启动。
- `Prepare` 只做业务装配，不碰监听、信号和停机。
- `Routes` 注册时 public/private 已经分好组，private 组统一挂 `JWTAuth`。
- 任一 listener 返回非 `http.ErrServerClosed` 错误，`appboot` 会以非 0 退出，避免 K8s 把“启动失败”当成正常结束。

**HTTP 中间件顺序**

```go
engine.Use(
	httpx.GinRecovery(logger), // 1. 全局：兜 panic
	otelx.GinMiddleware(),     // 2. 全局：trace 上下文 + server span
	httpx.GinLogger(logger),   // 3. 全局：访问日志
)
privateGroup.Use(auth.JWTAuth(cfg, nil)) // 4. 仅私有路由：鉴权
```

| 顺序 | 中间件 | 挂载位置 | 作用 | 为什么在这个位置 |
|---|---|---|---|---|
| 1 | `GinRecovery` | 全局 | panic 转 JSON 500；broken pipe 只记录 | 最外层，兜住后面所有中间件和 handler 的 panic |
| 2 | `otelx.GinMiddleware` | 全局 | 续接/新建 trace，写 `trace_id`，回写 traceparent | 必须在日志前，日志才能取到 trace_id |
| 3 | `httpx.GinLogger` | 全局 | 访问日志：status、耗时、trace_id | 在 `c.Next()` 后记录最终状态 |
| 4 | `auth.JWTAuth` | 仅 private group | 解析 access；过期时用 refresh 换发 | 验证码/登录/注册等公开接口不解析 token |

`/health`、`/ready` 直接注册在 engine 上，走全局 1~3，不在 `/api/v1` 下，也不经过 JWT。

停机顺序：

```text
SIGTERM/SIGINT
→ http.Server.Shutdown（30s，等在途 HTTP）
→ grpc.GracefulStop（最多 10s，超时 Stop）
→ otelShutdown（5s，flush 未发送的 span）
→ wiring.Close（服务特有资源）
→ Kafka Producer.Close → Redis.Close → MySQL sql.DB.Close
```

顺序原因：

- 先停 HTTP 再停 gRPC：停止接收新请求，同时给在途请求时间结束。
- OTel 在连接释放前 flush：最后一批错误 span 不会因为连接关闭而丢。
- 最坏 30s + 10s + 5s，可能超过 K8s 默认 `terminationGracePeriodSeconds=30s`。应用侧超时在 `pkg/appboot/appboot.go`（HTTP 30s / gRPC 10s / OTel 5s）和 `cmd/worker/main.go`（cron 5s / 协程 10s / health 5s / OTel 5s）；K8s 侧在 `project-infra/apps/micro-bl/templates/deployments.yaml` 的 Pod spec 设置 `terminationGracePeriodSeconds: 60`（service 和 worker 两个模板都要加），给 45s 应用预算和 sidecar 留余量。

**worker 的 main**

worker 不使用 `appboot`，生命周期在自己的 `cmd/worker/main.go`：

```text
LoadConfig（默认 feed_video）→ zap → OTel → Gorm
→ Redis（仅 counters 模式）
→ signal.NotifyContext
→ cron（RunCron && counters）：每 1 分钟重建热度 ZSet
→ 按 APP_WORKER_MODE 选择分支：
   counters：3 个消费协程 + 3 个 flush 协程
   transcode：MinIO + 转码消费协程
→ 心跳协程 + :9091 /health /ready
→ 等信号
→ cron.Stop（最多 5s）
→ 等消费/flush 协程退出（最多 10s，聚合器做最后一次 flush）
→ health server shutdown（5s）
→ OTel flush（5s）
→ 关 Redis/MySQL
```

worker 的 `/ready` 只查 MySQL：Kafka 消费是否推进交给 lag 告警，不交给探针。

## 2. 服务间通信

### 2.1 gRPC

| 提供方 | 方法 | 调用方 | 用途 |
|---|---|---|---|
| user-svc | `GetUser` / `GetUsers` / `IsFollowing` | video、interaction | 作者/评论者信息、关注状态 |
| video-svc | `GetVideo` | interaction | 点赞/评论前校验视频存在 |
| video-svc | `ListUserVideos` / `GetUserStats` | user | 主页视频列表与统计 |
| interaction-svc | `GetVideoUserState` | video | 当前用户点赞状态 |

客户端统一 `grpc.NewClient` 懒连接，每次 RPC 包 3 秒超时，并挂 `otelgrpc.NewClientHandler()`；服务端挂 `otelgrpc.NewServerHandler()`。传输层用 `insecure.NewCredentials()`，集群内加密与身份由 Istio mTLS 负责。

错误要区分：`codes.NotFound` 是业务错误（HTTP 200），`Unavailable/DeadlineExceeded` 是下游故障（HTTP 500，`apperr.RPC`）。混成一个“资源不存在”会让 SRE 看不到下游故障。

视频详情在“登录用户看他人视频”时会串行调用 `GetUser`、`GetVideoUserState`、`IsFollowing`，每个 3s；没有整体请求 deadline，下游同时慢时尾延迟会叠加，入口 30s 是最后兜底。

### 2.2 Kafka

| topic | 生产者 | 消费组 | key | 消息/语义 |
|---|---|---|---|---|
| `video.transcode` | video-svc | `worker-transcode` | `video_id` | 视频 ID + MinIO 源 key；失败会让视频停在 `transcoding` |
| `video.playcount` | video-svc | `worker-playcount` | `video_id` | `{video_id, increment}`，每次详情 +1 |
| `video.likecount` | interaction-svc | `worker-likecount` | `video_id` | `{video_id, increment}`，点赞/取消 |
| `video.commentcount` | interaction-svc | `worker-commentcount` | `video_id` | `{video_id, increment}`，评论增删 |

一共 4 个 topic。生产端：`acks=all`、Hash 分区、10ms 批超时、同步发送；key 用 `video_id`，保证同一视频的增量按序落到同一分区。Producer 开了 `AllowAutoTopicCreation`，是否真正自动创建还取决于 broker 的 `auto.create.topics.enable`，分区数取 `num.partitions=6`。

消费端：`FetchMessage → handler → CommitMessages`，at-least-once；handler 报错也提交，避免毒消息卡分区。转码有幂等检查（已 `published` 直接跳过），计数类重复消费会多算。

**毒消息为什么会卡分区**：以 `video.transcode` 为例，某条消息的 `video_id` 对应对象不存在，或视频编码不支持，handler 每次处理都返回 error。如果消费循环写成“失败就重试同一条、不提交 offset”，流程会变成：

```text
Fetch offset=100 → handler error → 不提交 offset
→ 重新 Fetch（或进程重启/重平衡后从上次提交位置开始）仍是 100
→ 101、102 永远排在这条后面，整个分区卡住
```

本项目的处理是记录日志后仍然提交：

```go
logger.Error("kafka message handler failed, committing to avoid stuck partition",
	zap.Error(err),
	zap.String("topic", msg.Topic),
	zap.Int("partition", msg.Partition),
	zap.Int64("offset", msg.Offset))
```

这样分区能继续推进，代价是“丢一条任务”：转码视频可能永远停在 `transcoding`，计数消息则直接少算。目前没有 DLQ，也没有失败原因指标，只能靠 worker 日志和视频状态对账发现。

**Kafka 抖动时为什么不阻塞业务**：一次点赞/播放请求的路径是：

```text
1. 先直接 Publish；成功 → result=published，立即返回
2. 失败（超时/leader 不可用/TLS 错）→ 放入内存环形缓冲（最多 10000 条）→ result=deferred，接口仍返回 200
3. 后台 drainLoop 把缓冲取出来重放；失败按 1s → 2s → ... → 30s 指数退避
4. 缓冲满 → 丢最旧一条，给新消息腾位置；被丢的只写日志
5. 进程退出 → 内存缓冲直接消失；PublishBuffer 没有 Stop/Close，停机时不会主动 flush
```

所以 Kafka 短时间抖动表现为 `kafka_publish_total{result="deferred"}` 上涨，业务接口不报错；长时间抖动会开始丢最旧消息，重启则丢掉整个缓冲。`deferred` 这个标签不区分“已重放成功”和“已丢弃”，缓冲满只能从日志里看。

worker 用同一镜像，通过 `APP_WORKER_MODE=counters|transcode|all` 拆分：counters 不连 MinIO，transcode 不连 Redis。

**踩坑：kafka-go 默认批超时 1s**：`kafka.Writer{Async:false}` 同步发送时如果没设 `BatchTimeout`，kafka-go 默认要等 1s 才 flush，表现为 `/api/v1/video/detail` 稳定约 1s 才返回；压测时 Tempo 显示根 span 约 1007ms，而子 span 都在 5ms 内结束，才定位到单条 `WriteMessages` 在等批超时。生产者统一设 `BatchTimeout: 10ms` 后详情延迟回落。

## 3. 业务代码与基础设施的契约

这一节是 SRE 看业务代码时最该关心的部分：代码里的语义直接决定网格、扩缩容和探针怎么工作。

### 3.1 Istio：错误语义、重试与超时

| 基础设施行为 | 配置位置 | 业务代码含义 |
|---|---|---|
| 只有 GET 重试（attempts=2、perTry 5s、总 30s） | `infra/base/istio/virtualservice.yaml` | 写接口不重试：上传/评论重试会产生重复，点赞靠唯一索引幂等，但都没有 HTTP 级幂等键 |
| POST 写接口 30s 超时，上传 1800s | 同上 | 网关是外部有效超时；业务 server 统一 1h 只是兜底，不能按它估接口超时 |
| 5xx 连续 5 次摘实例，最多 50% | `destination-rule.yaml` | 业务错误必须走 200+code=4，系统故障走 500；否则业务失败会被误判为实例故障 |
| 连接池满返回 503 | 同上 | 应用自身健康也可能被入口连接池限流，SRE 要区分“应用 5xx”和“网关 503” |
| 每网关 Pod 200 rps 本地限流 | `envoy-filter-ratelimit.yaml` | 应用层没有用户级限流；所有路由共用这个桶，429 会带 `x-local-rate-limit` |

一句话：**`apperr` 的业务/系统分类不是代码风格，而是网格治理和 SLO 的输入。**

内部 gRPC 不经过 ingress 的 VirtualService，没有那套 GET 重试；只有客户端代码里的 3s deadline，失败由调用方降级或报错。gRPC 的错误率要看网格层指标，不在 HTTP 的 RED 里。

压测还暴露了重试放大的代价：`attempts=2` 在网关和后端饱和时会把一次超时变成 3 次请求（同一条 trace 出现 3 个 `GET /api/v1/video/list` span），延迟和 DB 压力被放大；生产上重试只应给幂等 GET，并配合重试预算、熔断和入口限流。

### 3.2 KEDA：扩缩容契约

| 对象 | 触发 | 范围 | 业务代码含义 |
|---|---|---|---|
| user/video/interaction | CPU 70% | prod 2→6 | 无状态，扩容安全 |
| worker-counters | 三个计数 topic 的 lag，阈值 500 | prod 2→6 | 每个 Pod 各自维护 `pending map`，扩容只是分区重新分配，DB 增量相加 |
| worker-transcode | 转码 lag，阈值 10 | prod 2→6 | 上限 6 等于 Kafka 6 分区；超过 6 个消费者没有意义 |
| worker fallback | KEDA 连续 3 次取不到 lag | 固定 2 副本 | Kafka/TLS 故障时不会拿着旧指标乱扩 |

counters 的 `APP_RUN_CRON=true`，每个 counters Pod 都会注册 cron，但 ZSet 重建靠 Redis 分布式锁保证单实例执行。扩容会触发消费组 rebalance，lag 可能短暂上升，这是正常现象。

这个 cron 只有一件事：每 1 分钟全量读取已发布视频，按 `likes*3 + comments*2 + plays*0.1` 除以 `(发布小时数+2)^1.5` 计算热度，重建 global/zone 两个 ZSet（临时 key + `RENAME` 原子切换，只保留 top 1000），并把变化的 `popularity` 逐条回写 MySQL；锁 TTL 300s、每 60s 续期。

### 3.3 探针与停机

- `/health`：零 IO，只看进程活着；不查依赖，避免依赖抖动触发全体重启。worker 额外要求 15 秒心跳在 90 秒内推进，防止消费卡死但进程仍在。
- `/ready`：HTTP 服务查 MySQL + Redis（2s 超时）；worker 只查 MySQL。Kafka 消费是否推进不放进探针，交给 lag 告警。
- **Readiness 与降级语义冲突**：Redis 在代码里是可降级依赖（缓存回源、点赞降级），但 `/ready` 把它当硬依赖；Redis 故障超过 probe 阈值会把三个 HTTP 服务的 Pod 同时摘掉，降级路径根本收不到流量。
- 停机顺序与预算见 1.4：应用最坏 45s，大于 K8s 默认的 30s 宽限期，且没有 preStop/传播等待，滚动更新可能有短暂 503。
- 被 SIGKILL/OOMKill 时，计数 pending 和 `PublishBuffer` 都不会 flush，这部分数据会丢。

## 4. 可观测性

### 4.1 业务侧只负责两件事

1. **Trace/Metric 通过 OTLP 推给 otel-collector**，业务不暴露 `/metrics`；
2. **日志写 stdout JSON**，由 agent 采集到 Loki。

采集、尾采、spanmetrics、Grafana 数据源都在 `project-infra/observability`，业务代码只需要保证 span 属性和指标语义正确。

### 4.2 埋点方式

| 组件 | 方式 | 结果 |
|---|---|---|
| HTTP server | 自研 `otelx.GinMiddleware` | server span，带 `http.route/method/status_code` |
| gRPC | `otelgrpc` server/client handler | RPC span，自动注入 traceparent |
| MySQL | GORM `tracing.NewPlugin(WithoutMetrics())` | 每条 SQL 子 span，不生成 DB 指标 |
| Redis | `redisotel.InstrumentTracing` | 每条命令子 span |
| Kafka | 手动 `InjectHeaders` / `ExtractHeaders` | trace 跨 MQ 续接 |
| 日志 | `otelx.Logger(logger, ctx)` | 日志带 `trace_id` / `span_id` |
| MinIO | 无自动埋点 | 上传/下载时间表现为父 span 内空档 |

HTTP 埋点核心：

```go
route := c.FullPath()
if route == "" {
    route = "unmatched"
}
ctx, span := tracer.Start(ctx, c.Request.Method+" "+route,
    trace.WithSpanKind(trace.SpanKindServer),
    trace.WithAttributes(
        attribute.String("http.method", c.Request.Method),
        attribute.String("http.route", route),
    ),
)
defer span.End()
c.Request = c.Request.WithContext(ctx)
c.Next()
span.SetAttributes(attribute.Int("http.status_code", c.Writer.Status()))
```

用路由模板而不是真实路径，避免 `video_id` 造成 span/指标基数爆炸。panic 时补 `500 + Error`，但注意生产头采是 **0.3**：约 70% 的 trace（包括错误）在 SDK 就被采样丢弃，尾采的 `errors` 策略只能保留进入 collector 的那 30%。同样地，业务失败走 HTTP 200 + `code=4`，如果 span 没有显式置 ERROR 或打稳定属性（如 `result=failed`），尾采会把它当健康链路，最终只保留约 3%；错误日志里的 `trace_id` 因此也大概率在 Tempo 里查不到。

### 4.3 哪些 span 可以派生 RED

Tempo 本身不聚合 RED；RED 是 collector 的 `spanmetrics` 从 span 派生的。

| span 来源 | 能否派生 RED | 当前启用 | 说明 |
|---|---|---|---|
| HTTP server span | 能 | 是 | 最适合 API 可用性/延迟 SLO |
| gRPC span | 能 | 否 | 打开需调整过滤器，可做内部 RPC RED |
| Kafka 消费 span | 部分能 | 否 | 能算处理成功率/耗时，算不出 lag |
| MySQL/Redis span | 能 | 否 | 量大、基数高，更适合 DB 专用监控 |

好处：业务只埋一次 span；指标和链路同源，SLO 口径一致；exemplar 带 trace_id，可从图表跳 Tempo；spanmetrics 在尾采之前计算，避免尾采造成的偏差。

代价：`calls_total` 是 30% 样本的估计值，稀有错误可能漏采；`video_upload_total`、`auth_login_total`、`counter_flush_lag_seconds` 这类业务指标不采样，仍然精确。

### 4.4 Kafka 链路示例

```text
trace
├─ POST /api/v1/video/upload            [HTTP server span]
│  └─ video.upload                       [手动 span]
│     ├─ INSERT videos                   [GORM span]
│     └─ publish video.transcode         [headers 带 traceparent]
│
└─ worker.transcode                      [手动 span，同一个 trace]
   ├─ SELECT / UPDATE videos             [GORM span]
   ├─ MinIO 下载 / ffmpeg / 上传          [无 span]
   └─ UPDATE videos published            [GORM span]
```

```go
// 生产：把当前 span 的 traceparent 写进 Kafka header
otelx.InjectHeaders(ctx, headers)

// 消费：从 header 还原上下文，worker 内新建的 span 继承同一个 trace
handler(otelx.ExtractHeaders(ctx, headersToMap(msg.Headers)), msg.Key, msg.Value)
```

### 4.5 指标语义与三端关联

业务指标（代码显式创建，不采样）：

| 指标 | 标签 | 用途 |
|---|---|---|
| `video_upload_total` | `result=success/client_error/server_error` | 上传 SLO；分母排除 client_error |
| `auth_login_total` | `result=success/client_error/server_error` | 登录成功率 |
| `video_transcode_total` | `result=success/failed` | 转码成功率 |
| `counter_flush_lag_seconds` | `column` | 计数最终一致延迟 |
| `kafka_publish_total` | `topic`、`result=published/deferred` | Kafka 发布健康 |

Loki/Tempo/Prometheus 的关联只依赖几个稳定标识：

| 关联 | 依赖 |
|---|---|
| Prometheus → Tempo | spanmetrics exemplar 的 `trace_id` |
| Tempo → Loki | span trace_id + 日志正文 `trace_id`（Grafana `tracesToLogsV2`） |
| Loki → Tempo | 日志正文 trace_id（Grafana `derivedFields`） |
| 服务身份 | OTel resource `service.name` → Prometheus `service_name` |

这里有两个实际踩到的口径问题：Tempo 里 `service.name` 是 `video-svc` 等，而 Loki 里是 `service_name=video/user/interaction`，Tempo 的 “Logs for this span” 默认按服务名拼查询会查不到日志，要改成按 `trace_id` 全文检索（见下篇 12.5）；另外 spanmetrics 在 Prometheus 里实际暴露的名字带 connector 前缀，是 `traces_span_metrics_calls_total`、`traces_span_metrics_duration_seconds_bucket`，仪表盘和 SLO 规则按 `calls_total` 查会一直 No data。

日志只把 `level`、`container` 升为 Loki label；`trace_id` 留在正文，避免高基数打爆索引。

## 5. 双 Token 与响应约定

完整的挂载顺序与原因见 1.4；这里只展开双 Token 和响应约定。

### 5.1 双 Token

| Token | 位置 | 默认有效期 | 用途 |
|---|---|---|---|
| access | 请求头 `x-access-token` | 15m | 无状态校验 |
| refresh | HttpOnly Cookie `x-refresh-token` | 7d | 换发 access |

登录：校验密码 → 签发两种 token → refresh 写 Redis `{prefix}:jwt:{userID}` → Cookie 下发 refresh、响应体返回 access。

请求：解析 access；缺失/过期时解析 refresh，签发新 access，通过 `new-access-token` / `new-access-expiry` 响应头返回，不回查账号库。

**踩坑：空 token 日志刷屏**：压测不带 token 访问详情接口时，`auth.Getclaims` 对每个请求都打一条 `parse claims error: token is malformed`（一轮 7,649 条）；无 token 或格式错误应直接短路并静默处理（或降为 debug），避免把 Loki 和磁盘刷满。

### 5.2 响应约定

- 成功：HTTP 200，`code=3`；
- 业务错误：HTTP 200，`code=4`；
- 鉴权失败：HTTP 200，`code=4` + `data.reload=true`；
- 系统错误：HTTP 500，`code` 为字符串细分码（`DB_TIMEOUT`、`REDIS_TIMEOUT`、`GRPC_UNAVAILABLE`、`MINIO_TIMEOUT` 等）。

系统错误走 5xx 才能进入 spanmetrics 的 5xx 和 Istio 的异常点驱逐；业务错误走 200 意味着登录失败、参数错误在 5xx 指标里看不到。

## 6. 中间件在业务中的角色

MySQL 只展开索引与分页；Redis 只展开 singleflight 和纯缓存定位；Kafka/MinIO 保留 SRE 关注点和缺陷表。

### 6.1 MySQL

**角色**：每个服务的事实来源；`feed_user` 账号/关注，`feed_video` 视频/计数/热度，`feed_interaction` 点赞/评论。

**实现**：GORM + 连接池；仓储查询默认 5s 超时；点赞用唯一索引 + `OnConflict{DoNothing:true}` 保证幂等。

**索引优化**

- 复合索引按“等值条件 → 排序字段 → 范围字段”排列；排序和游标字段放最后，才能同时吃到过滤和 `ORDER BY`。
- 低基数列（`status`、`deleted_at`）单独建索引意义不大，要和 `created_at`/`id` 组合。
- 尽量覆盖查询列减少回表，但不要为了覆盖把大字段塞进索引。
- 避免在索引列上做函数、隐式类型转换、前导通配 `%x`；`OR` 条件拆成 `UNION` 或分开查询。
- 用 `EXPLAIN` 看 `type/rows/Extra`；出现 `Using filesort`、`Using temporary` 要重点优化。
- 定期清理冗余索引，关注 `sys.schema_unused_indexes` 和 `performance_schema`。

| 查询 | 建议索引 |
|---|---|
| 全站信息流：`status + deleted_at + created_at` | `(status, deleted_at, created_at, id)` |
| 分区信息流：`status + deleted_at + zone + created_at` | `(status, deleted_at, zone, created_at, id)` |
| 作者主页：`author_id + status + deleted_at + created_at` | `(author_id, status, deleted_at, created_at, id)` |
| 顶级评论：`video_id + parent_id + like_count + created_at` | `(video_id, parent_id, like_count, created_at, id)` |
| 回复列表：`parent_id + created_at` | `(parent_id, created_at, id)` |
| 热度榜：`status + deleted_at + popularity` | `(status, deleted_at, popularity, id)` |
| 点赞判重 | `(user_id, video_id)` 唯一；评论点赞 `(user_id, comment_id)` 唯一 |

评论按 `like_count DESC` 排序，所以索引要带 `like_count`；点赞频繁会带来索引维护成本，必要时用单独的热度字段或异步更新。

**普通分页 vs 游标分页**

普通分页是 `LIMIT offset, size`：

```sql
SELECT id, title, created_at
FROM videos
WHERE status = 'published' AND deleted_at IS NULL
ORDER BY created_at DESC, id DESC
LIMIT 100000, 20;
```

MySQL 要先扫过前 100000 行再丢弃，越翻越慢；期间有新视频插入，还会出现重复/漏项。

游标分页是“从上一页最后一条之后继续”：

```sql
SELECT id, title, created_at
FROM videos
WHERE status = 'published' AND deleted_at IS NULL
  AND (created_at < ? OR (created_at = ? AND id < ?))
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

它直接定位到 `(created_at, id)` 附近，扫描量约等于 pageSize；翻页稳定，但只能上一页/下一页，不能直接跳到第 N 页。

一般选型：**对外信息流、评论、粉丝/关注优先游标分页；后台管理、小数据、必须跳页才用 offset**。offset 要设最大深度（例如 1000），超过就拒绝或转游标。当前视频列表已经是 cursor；评论/关注还是 `page/pageSize`，数据量上来后应改 cursor。

### 6.2 Redis

**角色**：缓存 + 少量临时状态。key 省略统一前缀：

| 用途 | 结构 | key |
|---|---|---|
| 视频/用户静态缓存 | Hash | `video:static:{id}`、`user:static:{id}` |
| 动态计数 | Hash | `video:dynamic:{id}`、`user:dynamic:{id}` |
| 点赞判重 | SET | `video:liked_users:{videoID}` |
| 热度榜 | ZSet | `video:published:{zone}` |
| 验证码 | String | `captcha:{id}` |
| refresh token | String | `jwt:{userID}` |
| 分布式锁 | String | `cron:rebuild_zset`（无前缀） |

**实现**：静态缓存 3 天 + 抖动，空对象 1 分钟；动态计数 `HSETNX`/`HINCRBY`；点赞 `SADD + EXPIRE` 用 Lua；热榜先写 `:temp` 再 `RENAME`；锁 `SET NX EX` + Lua。

**singleflight 的作用**

缓存未命中时，同一进程内相同 key 的并发请求只让一个 goroutine 回源，其余等待并共享结果：

```go
sfResult, sfErr, _ := v.sfGroup.Do(fmt.Sprintf("video:%d", videoID), func() (interface{}, error) {
    ctx := context.WithoutCancel(ctx) // 首个请求取消，不传染给等待者
    cacheMap, missedIDs, _ := v.deps.VideoCacheRepo.GetVideoCache(ctx, []uint{videoID})
    dbVideos, err := v.deps.VideoRepo.FindPublishedVideosByIDs(ctx, missedIDs)
    // 省略缓存回填细节
    v.deps.BackfillRepo.BackfillVideoCache(ctx, dbVideos, missedIDs, cacheMap)
})
```

它解决的是“热点 key 刚过期，瞬间大量请求同时打 DB”的缓存击穿。`context.WithoutCancel` 是为了让第一个请求断开时，回源和回填不中断；否则所有等待者会一起失败。

**singleflight 的局限**

- 只在单进程生效：3 个 Pod 就有 3 个 singleflight，缓存未命中时仍会有 3 次回源。
- 只合并完全相同的 key；不同视频/不同用户不会合并。
- 等待者共享第一个请求的结果和错误；第一个慢，全部慢；第一个失败，全部失败。
- 它不缓存结果；如果回填失败，下一次请求还会重新回源。
- 对跨分片热 key、大 key、批量 miss 无效。

**替代/补充**

| 方法 | 适用 | 代价 |
|---|---|---|
| Redis 分布式锁/租约 | 跨 Pod 只让一个回源 | 多一次 Redis 依赖；锁过期/续期 |
| stale-while-revalidate | 先返回旧值，后台刷新 | 短时间旧数据 |
| 本地缓存 + TTL/抖动 | 吸收极热 key | 多副本一致性 |
| 概率提前过期（XFetch） | 分散集中失效 | 实现复杂 |
| 预热/后台刷新 | 可预测热点 | 需要任务 |
| 请求限流/队列 | 保护 DB | 用户等待 |

实践：singleflight + TTL 抖动 + stale-while-revalidate 足够覆盖大多数场景；分布式锁只用于“重建很贵、不能重复”的 key。要监控命中率和回源 QPS，否则不知道有没有效果。

### 6.3 Kafka

**角色**：转码任务队列 + 跨域计数通道 + 削峰。点赞/播放先写 Redis + Kafka，worker 每 5 秒聚合回刷 MySQL。

**实现**：生产端 `acks=all`、Hash 分区、10ms 批超时；消费端 `MinBytes=1`、`MaxBytes=10MB`，逐条提交；计数聚合器维护 `pending map[videoID]increment`，flush 成功才扣减，失败保留重试，停机前做最后一次 flush。

**SRE 关注点**

- 消费积压：应用不导出 lag，靠 Kafka exporter；四个消费组分别看。
- 分区/副本：6 分区、ISR/under-replicated、磁盘、网络；单分区热点看 partition lag。
- 生产健康：`kafka_publish_total{result="deferred"}`、缓冲深度、缓冲满日志、TLS 证书。
- 消费健康：fetch/commit 错误、rebalance 次数、handler 错误日志；错误也提交意味着“丢消息”不会体现在 lag 上。
- topic 配置：分区数、副本数、retention；自动建 topic 可能建错。
- 转码资源：ffmpeg 超时 1800s、CPU limit 1；CPU 被限流时，长视频会接近超时并落 `failed`。

**在 Grafana 里怎么看**

以上大部分指标已经落在大盘里（Grafana NodePort 30300，数据源 Prometheus），两个看板的分工：**中间件看板**看 Kafka 本身（kafka-exporter），**业务概览看板**看应用发布/消费（OTel 指标）。逐条对应：

| SRE 关注点 | 看板/面板 | PromQL |
|---|---|---|
| 消费积压 | 中间件看板“Kafka 消费组 lag” | `clamp_min(sum by (consumergroup) (kafka_consumergroup_lag), 0)`；按 `consumergroup` 分四个组，重点盯 `worker-transcode`（阈值 10）和三个计数组（阈值 500，KEDA 同款） |
| 分区/副本 | 中间件看板“Kafka broker 与分区” | `kafka_brokers`（少于 3 说明有 broker 掉了）、`sum(kafka_topic_partitions)`（应为 4 个 topic 共 24 分区） |
| 生产健康 | 业务概览“Kafka 发布降级（deferred）” | `sum by (topic) (rate(kafka_publish_total{result="deferred"}[5m]))`；不为 0 就是 Kafka 抖动/进缓冲 |
| 转码结果 | 业务概览“业务成功率（上传 / 转码）” | `sum(rate(video_transcode_total{result="success"}[5m])) / sum(rate(video_transcode_total[5m]))`；掉下去结合 CPU throttling 和 worker 日志看 |
| 计数回刷 | 业务概览“计数回刷账龄 P99” | `histogram_quantile(0.99, sum by (le, column) (rate(counter_flush_lag_seconds_bucket[5m])))`；积压大时这个值先涨 |

压测时踩到两个 Kafka 观测坑：一是**单分区热点**——k6 早期固定 `VIDEO_ID=1`，播放量事件按 video_id 哈希全进 partition 4（HW 348,839、lag 207,088），其余 5 个分区几乎为 0，`worker-counters` 扩到 6 副本也只有 1 个在消费；这不是 KEDA 或容量问题，而是热点 key（生产爆款视频同样会遇到），测试侧改用 `VIDEO_ID_POOL=1-201` 后 6 个分区 lag 均匀，生产侧需要生产端本地聚合批量发送或 partition key 加随机桶。二是 **kafka-exporter 的 lag 会出现负值**（-2～-21）：HW 和 committed offset 来自两次独立查询，高吞吐时 consumer 在两次请求之间又提交了新 offset，就出现“HW 取旧值 < committed 取新值”；围绕 0 的小幅负值属正常噪声，看板和告警统一 `clamp_min(..., 0)`，告警只看持续正 lag（如 `max_over_time(clamp_min(sum by (consumergroup) (kafka_consumergroup_lag), 0)[5m:]) > 1000`）。

两点边界要知道：

- **ISR/under-replicated、rebalance 次数、fetch/commit 错误当前没有指标**：kafka-exporter 只导出 broker 数/分区/lag，JMX 指标没接。这些只能进 Kafka Pod 看日志（`kubectl -n middleware logs`），或以后加 JMX exporter 补齐。
- **缓冲深度/缓冲满没有指标**：`PublishBuffer` 只在日志里打 `publish buffer full`，去 Loki 按 `container` label 搜这条日志；这也是缺陷表里要补 `kafka_publish_dropped_total` 的原因。

**代码逻辑缺陷与解决措施**

| 缺陷 | 影响 | 解决措施 |
|---|---|---|
| `PublishBuffer` 没有 `Close` 和 dropped 指标 | Pod 重启/下线时会丢弃全部缓冲消息 | 实现 `Close` 并在停机时 flush 缓冲；增加 `kafka_publish_dropped_total` 统计丢弃数量 |
| 毒消息只记日志后提交 | 视频卡住，无 DLQ/失败原因 | 增加 `video.transcode.dlq` + failure_reason 指标/告警 |
| 播放量每次详情 +1，无去重 | 热点视频放大流量，计数可被刷 | 事件 ID/用户+视频+时间窗去重；异步批量 |

### 6.4 MinIO

**角色**：头像、视频源文件、转码产物、封面。DB 只存对象 key，响应时转公开直链或预签名 URL。

**实现**：启动检查/创建 bucket；`Put` 按扩展名推断 Content-Type；`Delete` 幂等；上传失败清理已写对象；worker 下载源文件到临时目录，转码后上传产物并清理源对象。

**公开直链 vs 预签名**

| 模式 | 代码行为 | 适合 | 风险 |
|---|---|---|---|
| 公开直链 | `PublicRead=true` 时启动 `SetBucketPolicy` 设匿名只读；`URL()` 返回 `{scheme}://{endpoint}/{bucket}/{key}` | 公开视频、封面、头像等可被任何人看的资源；CDN 友好 | 拿到 URL 就能读；bucket 策略配错会暴露对象 |
| 预签名 | `PublicRead=false` 时 `PresignedGetObject` 生成带签名和过期时间的 URL；TTL 默认 24h | 私有文件、按用户/按次授权、临时下载 | URL 过期后 403；签名绑定 host、路径、方法和过期时间，改域名会失效；URL 泄露后在有效期内可被复用 |

**最佳实践**

- 公开资源和私有资源分 bucket：视频/封面/头像可以放公开 bucket；源文件、未发布视频、备份放私有 bucket，不要混在一起。
- 私有资源用短 TTL 预签名（分钟到小时级）；
- 对象要设置正确的 `Content-Type`、`Cache-Control`，否则播放器可能不能拖动进度或直接不播。
- 不要把预签名 URL 全量写日志（带签名），日志只记录 bucket/key 前缀和过期时间。

**SRE 关注点**

| 维度 | 看什么 | 怎么判断/告警 |
|---|---|---|
| 容量 | `minio_bucket_usage_total_bytes`、`minio_cluster_capacity_usable_free_bytes`、`minio_node_disk_used_bytes`、PVC `kubelet_volume_stats_used_bytes`；`mc du` | 使用率 70% 预警、85% 告警；看日增长率和源文件/产物比例；worker 崩溃残留源对象会推高增长 |
| 带宽 | `minio_s3_traffic_sent_bytes`、`minio_s3_traffic_received_bytes`、节点网卡、应用 Pod 网络；CDN 命中率 | 上传/转码/播放高峰是否打满节点带宽 |
| 可用性/延迟 | `minio_s3_requests_total{api,code}`、`minio_s3_requests_errors_total`、请求 P99、`minio_cluster_nodes_offline_total`、磁盘延迟 | 4xx 先分 403（策略/预签名过期）和 404（key 错）；5xx 看磁盘/节点；P99 升高时对照父 span 和 `mc admin trace` |
| 业务 SLO | 上传 PUT 成功率、媒体 GET 2xx、预签名失败率、播放首帧时间 | 按 bucket/operation 分；403 和 5xx 分开算；播放失败要能区分“URL 不可达”和“对象不存在” |

**代码逻辑缺陷与解决措施**

| 缺陷 | 影响 | 解决措施 |
|---|---|---|
| Prometheus 只抓取 `/minio/v2/metrics/cluster`，业务代码里没有 span | 看不到慢在 MinIO 本身、Pod 到 MinIO 的网络，还是 SDK/业务代码 | 在 `storagex` 外包一层 OTel span：`storage.system=minio`、`operation`、`bucket`、`object_size`、`http.status_code`、`error.type`；key 只记前缀避免高基数；再加 `minio_client_request_duration_seconds`、`minio_client_errors_total` 指标 |
| Pod 和浏览器共用同一地址 | 集群内请求也走 EIP:30900，链路明显绕远 | 集群内走 `minio.middleware:9000`；浏览器走 `media.temporary-demo.xyz` → Istio Gateway → MinIO `9000`，不再走 EIP:30900 |
| 上传经应用 Pod 转发 | 大文件占用 video Pod 的 CPU/内存/带宽/临时磁盘；上传连接最长 1800s；扩容上传要扩整个应用；节点临时盘可能被打满 | 优先浏览器预签名直传 MinIO，应用只签发 URL、记录元数据；必须经应用时加 `MaxBytesReader`、大小限制、`ephemeral-storage`/`emptyDir.sizeLimit`，并考虑独立上传服务 |
| 浏览器不认集群内部自建根 CA 签的证书 | 媒体静默失败：封面/头像裂图、播放器黑屏或一直转圈、上传成功但预览打不开；控制台报 `ERR_CERT_AUTHORITY_INVALID`，不是 403 | `media.temporary-demo.xyz` 的 A 记录改指向公网 CLB IP `121.196.103.148`，与主站 `temporary-demo.xyz` 一致；`*.temporary-demo.xyz` 的 Let's Encrypt 通配证书已在 Istio Gateway 上，无需另配；给 `media.temporary-demo.xyz` 单独建 VirtualService，`/` 路由到 `minio.middleware.svc.cluster.local:9000` |

**浏览器访问 MinIO 全流程**

以用户点开视频 `42` 为例，前提是对象已转码完成、视频状态为 `published`：

1. 用户在首页点视频卡片，前端执行 `router.push('/video/42')`，地址栏变成 `https://temporary-demo.xyz/video/42`。
2. `GET https://temporary-demo.xyz/api/v1/video/detail?video_id=42`。路径：浏览器 → 公网 CLB `121.196.103.148:443` → 节点 `30443` → Istio Gateway（`*.temporary-demo.xyz` 通配证书终止 TLS）→ VirtualService `/api/v1/video` → `video-svc:8082`。
3. `video-svc` 取视频元数据（Redis 缓存优先，未命中回源 MySQL `feed_video`），通过 gRPC 补作者、点赞/关注状态，同时把播放量 +1 发到 Kafka `video.playcount`（异步同步 MySQL，不影响播放），然后生成媒体 URL：
   - Pod 内部的 Put/Get/Delete 继续走 `minio.middleware:9000`；
   - 预签名用单独的 presign client：endpoint `media.temporary-demo.xyz`、`Secure=true`、显式设置 Region，对 `video/42.mp4`、`cover/42.jpg` 调 `PresignedGetObject`。签名是本地计算，不读视频字节。
4. 接口返回 `play_url = https://media.temporary-demo.xyz/micro-bl/video/42.mp4?X-Amz-...`、`cover_url = https://media.temporary-demo.xyz/micro-bl/cover/42.jpg?X-Amz-...`。地址栏仍然是 `/video/42`，预签名 URL 只出现在 `<video src>` 和 `<img src>` 里。
5. 浏览器发起第二条独立请求：`https://media.temporary-demo.xyz/micro-bl/video/42.mp4?...`。DNS 解析到公网 CLB `121.196.103.148` → `:443` → 节点 `30443` → Istio Gateway。Gateway 按 Host `media.temporary-demo.xyz` 匹配到单独的 VirtualService，用同一张通配证书终止 TLS，再转发到 `minio.middleware.svc.cluster.local:9000`；Gateway 到 MinIO 这段由 DestinationRule 发起 TLS，信任内部 CA。
6. MinIO 用 Host `media.temporary-demo.xyz` 和 query 里的签名验 SigV4。Host 必须和签名时一致，所以 Gateway 不能改写 Host，应用也不能用 `120.55.117.70:30900` 签。验签通过后从 PVC 读对象返回 `200`；播放器拖进度时带 `Range`，返回 `206`。

如果公开视频/封面/头像改成 `publicRead: true`，第 3 步不再签名，第 6 步不再验签，`play_url` 直接是 `https://media.temporary-demo.xyz/micro-bl/video/42.mp4`；链路和证书完全一样，只是少了 query 和过期时间。

**播放协议建议：MP4 换 HLS/DASH**

当前播放器是 ArtPlayer + 单个 MP4 URL（`play_url`），浏览器原生 `<video>` 可能对 MinIO 发一个持续到文件结束的 `Range` 响应：视频 1 小时，这条连接就可能持续 1 小时，而不是“加载几秒就结束”。网关的 `VirtualService` 超时（媒体路由现在是 1800s）、CLB 连接空闲超时、MinIO 读超时、客户端网络抖动，任何一层断开，播放都会中断；而且浏览器是否分片请求并不由页面控制，所以只能把 1800s 当作保守上限，这属于协议形态带来的限制，不是 MinIO 慢。

建议把播放协议换成 HLS 或 DASH：转码时输出 `m3u8`/`mpd` 清单和固定时长（比如 6～10 秒）的切片，播放器用 hls.js/dash.js 按 segment 拉取（ArtPlayer 可以通过 `customType` 接 HLS）。这样每个 HTTP 请求只对应一个短切片，超时按切片算，不再按视频总长算；视频有 1 小时也不会要求一条连接活 1 小时，还能顺带拿到自适应码率、快速起播和 CDN 缓存。

代价是转码产物从“一个 MP4”变成“清单 + 多个切片”，存储和清理逻辑要跟着改，播放器也要换；原来的 MP4 可以保留为源文件或下载格式。上传和转码自己的 1800s 仍然存在，但播放链路不再受单请求时长限制。短期不换协议的话，保持短视频 + 1800s 是合理折中；要支持长视频，HLS/DASH 是更稳的方案。

## 7. SRE 视角的故障场景

### 7.1 故障场景下代码的预期行为

| 场景 | 代码行为 | SRE 该看什么 |
|---|---|---|
| video → MySQL 延迟 200ms（NetworkChaos，3m） | video P99 4.9s、5xx 46.5%，日志出现 13,944 条 `context deadline exceeded`：多条串行 DB 查询把 200ms 放大并超过请求 deadline，不是“只慢不坏” | P99、5xx、Tempo 慢 SQL span；确认 8.1 的请求总预算已生效 |
| worker-counters 全体不可用 2m | 点赞/播放接口仍 200，lag 上涨，KEDA 扩容 | Kafka lag、`counter_flush_lag_seconds`；注意 pending 少算 |
| video CPU 压到 90% | CPU 70% 触发扩容，P99 先升后落 | HPA 副本数 |
| web Pod 被强杀 | 短暂 503/连接重置，新 Pod 自愈 | 入口错误率尖峰、restart 次数 |
| Redis 宕机 | 代码本可缓存回源/点赞降级，但 `/ready` 会摘掉 HTTP Pod，实际表现为入口 503 | Redis 错误率、ready 503、user-svc 的 200+code4 |
| Kafka 抖动 | 直发失败进缓冲，接口不报错 | `kafka_publish_total{result="deferred"}`、缓冲满日志 |

## 8. 超时与跨切面细节

这一节把散落在各层的超时和跨切面问题集中列出，便于按优先级修。

### 8.1 停机、请求与依赖超时

一个请求可能同时受三层超时约束，范围不同，不能混为一谈：

| 超时类型 | 起止范围 | 当前值/问题 | 处理方式 |
|---|---|---|---|
| 网关（Ingress） | 网关收到客户端请求 → 返回响应或断开上游 | 普通接口 30s、上传 1800s；GET 配 `attempts=2、perTry=5s`（天然幂等） | 对外防护，不是业务 SLO 目标；超时返回 504，业务若没正确传 ctx 仍可能继续执行 |
| 业务 Context | 单请求业务逻辑内部 | 视频详情未设总 deadline，3 个串行 gRPC 各 3s，叠加串行 DB 查询，最坏 9s+；混沌注入 video→MySQL 200ms 延迟实测 5xx 46.5% | 在 logic 入口加总预算；子调用更长的 timeout 会被父 ctx 截断，`context.WithoutCancel` 会切断取消链（如 singleflight 缓存回填） |
| 停机（K8s） | SIGTERM → SIGKILL 的等待窗口 | 应用最坏 30s+10s+5s=45s，K8s 默认 `terminationGracePeriodSeconds=30s`，收尾会被截断 | service/worker 的 Pod spec 调到 60s（位置见 1.4）；只影响优雅退出，节点宕机不会触发 |

停机顺序、应用侧预算和 `terminationGracePeriodSeconds: 60` 的修改位置见 1.4，这里不再重复。下面展开最需要改的业务超时。

#### 视频详情的整体 deadline

当前详情会串行调 `GetUser`、`GetVideoUserState`、`IsFollowing`，每个 3s；没有整体 deadline，最坏 9s，入口 30s 只是最后兜底。入口 30s 不能当业务目标，P99 会被这三个串行调用拖死。这里不只是 gRPC 的问题：混沌给 video→MySQL 注入 200ms 延迟后，多条串行 DB 查询同样会叠加并超过 deadline，把“只慢不坏”变成 46.5% 的 5xx（见 7.1）；logic 内部必须有总预算，否则任何一层变慢都会把请求拖成系统错误。

在 logic 入口加一个总预算，例如 1s：

```go
ctx, cancel := context.WithTimeout(ctx, 1*time.Second)
defer cancel()
// 后续 DB / Redis / gRPC 都用这个 ctx
```

子调用里的 `context.WithTimeout(ctx, 3s)` 会被父 ctx 的 1s 截断，不会真的等 3s；前提是所有下游都传这个 ctx。能并行的 `GetUser`/状态/关注可以并行，整体预算不变。

建议：详情 800ms~1s；普通列表/写接口 3~5s；上传单独 25 分钟左右（小于网关 1800s）。

### 8.2 其他跨切面细节

| 问题 | 影响 | 解决措施 |
|---|---|---|
| 入口限流是每网关 Pod 200 rps | 网关扩容后总限流放大，仍无用户级限流 | 加全局/用户级配额，按路由分桶；429 指标化 |
| 缓存没有按业务维度命中率 | 无法判断回源压力和缓存收益 | 加 video/user/empty 的 hit/miss counter 与 P99 |
| 点赞 Redis + MySQL 双写，回滚可能失败 | 缓存说已赞、DB 没有，TTL 内一直误判 | 回滚失败重试/告警；以 DB 为准做对账，必要时缩短 SET TTL |
