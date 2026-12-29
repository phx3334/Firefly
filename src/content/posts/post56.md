---
title: 对象存储和CDN
published: 2026-11-23T20:11:23+08:00
description: 对象存储的数据结构、桶级治理与访问方式，分片上传、MinIO 实现原理与 K8s 部署、容灾备份与安全要点，以及 CDN 在互联网与游戏场景的落地和踩坑点
image: './images/a16.avif'
tags: [存储,CDN]
category: '计算机技术'
draft: false
lang: '中文'
---


## 对象存储的应用场景与优势

对象存储的优势可以归结为三点：**容量近乎无限（扩容=加机器，无需预先规划）、单 key 一跳寻址（并发能力随机器数线性增长）、HTTP 直接访问（天然适合互联网分发）**。

常见场景按数据特点对号入座：

| 场景 | 数据特点 | 例子 |
|---|---|---|
| 静态资源托管 | 写一次读无数次 | 网站图片/JS/CSS、App 安装包 |
| 备份归档 | 写完基本不改 | 数据库备份、日志归档（Velero 备份进 MinIO 桶，归档存储采用低速大容量磁盘，此外一般如果要读取归档数据会收取高额读取费用） |
| 海量非结构化数据 | 个数以亿计 | 图片/视频库、网盘（OSS+网盘是经典组合） |
| 大数据湖 | 全量留存、多引擎读 | 数据湖存储底座，Spark/OLAP 直接读 |
| 云原生基础设施 | 写一次读多次 | 容器镜像仓库（Harbor）后端、K8s 集群备份 |

结合当下的发展看，对象存储已经从"存文件的另一种方式"变成了**云时代的默认存储底座**：AI 训练数据集几乎都放在对象存储上（容量弹性 + 多计算引擎共享读取）；媒体资产行业用"对象存储 + 转码服务 + CDN"替代自建视频站；连数据库的备份、Binlog 归档也默认往对象存储灌。判断标准就一条：**数据写进去之后基本不改、偶尔整读——满足就用对象存储**。反过来，需要频繁随机更新、强事务的数据（如订单库）依然是块存储/数据库的地盘。

## 数据结构：Region → Bucket → Object

对象存储的数据模型很扁平，只有三层，公有云上会多一层地域：

```text
Region（地域，如 华东1（杭州））
  └─ Endpoint（访问入口，如 oss-cn-hangzhou.aliyuncs.com / minio.example.com:9000）
       └─ Bucket（桶，如 my-blog-assets；创建时绑定 Region，桶名全地域唯一）
            ├─ posts/56/index.html   ┐
            ├─ posts/56/cover.webp   ├─ 这些都是 key，不是目录
            └─ backup/db-1201.sql.gz ┘
```

| 概念 | 是什么 | 面试要点 |
|---|---|---|
| **Region** | 一套独立的数据中心与故障域，桶创建时选定、之后改不了 | 跨地域访问走公网/专线；容灾靠跨地域复制 |
| **Bucket** | 对象的顶层容器，也是权限、配额、生命周期、版本控制规则的边界 | 桶名全地域唯一（要拼进访问域名）；3~63 个字符，只能小写字母/数字/短横线 |
| **Object** | key + 数据本体 + 元数据，三者作为一个整体存取 | key 是完整的路径字符串，`/` 只是前缀，不代表层级 |

**"目录"是错觉**：`images/2026/cat.jpg` 里的 `images/2026/` 只是 key 的前缀。控制台能把它展开成文件夹只是 UI 行为，服务端既没有目录 inode 也不做目录遍历。所谓"列一个目录"，实际是 `ListObjects(prefix="images/2026/")` 的前缀范围扫描。前缀划分好，才能配合生命周期规则（比如只清理 `tmp/` 前缀）和桶策略按前缀授权。

**对象的元数据分两类**：系统元数据（Content-Type、Content-Length、ETag、Last-Modified、StorageClass，开版本控制后还有 VersionId）和用户自定义元数据（`x-amz-meta-*` 头，比如 `x-amz-meta-uploader: alice`）。**对象不可变**——不能原地改一个字节，不能 append，没有 rename；"修改"就是重新 PUT（同名 key 覆盖或生成新版本），"改名"等于 Copy + Delete。

**对象存在哪**：

- 云上：桶绑定 Region，Region 内是多 AZ 拷贝；用户只选 Region，选不了具体机房和节点
- MinIO：**没有 Region 这个层级**（配置里的 region 只是站点复制的标识，可以随便填）；对象落在哪个节点也不由客户端决定——key 哈希决定它属于哪个 Erasure Set，然后切片并发写进这组里的每块盘

## 桶级治理：策略、版本、生命周期与加密

桶不只是容器，**权限、版本、生命周期、加密这些规则全部挂在桶上**。建桶之后真正要调的都在这一层。

**权限：用户策略 + 桶策略**

MinIO 里给应用建用户并绑定策略，策略用 JSON 描述"谁能对哪个桶的哪些 key 做什么"：

```bash
mc admin user add myminio tempo supersecret
mc admin policy create myminio tempo-rw policy.json
mc admin policy attach myminio tempo-rw --user tempo
```

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject"],
      "Resource": ["arn:aws:s3:::tempo-traces/*"]
    }
  ]
}
```

- `Resource` 精确到桶 + 前缀，`Action` 精确到动作——写备份的只需要 `PutObject`，不给 `DeleteObject`
- **桶策略（Bucket Policy）** 是挂在桶上的第二条路，常用于临时开放匿名读或跨账号授权；`"Principal": {"AWS": ["*"]}` 配 `GetObject` 就是公共读，配错等于把桶公开到公网
- 排错顺序：先看请求的 AK 有没有这个 Action → 再看桶策略有没有显式 Deny

**版本控制：防覆盖、防误删的底座**

```bash
mc version enable myminio/backup
```

开启后同名 key 再 PUT 不会覆盖旧值，而是生成新版本；删除也不是真删，而是写入一个 **Delete Marker**（默认 GET 读到的是"已删除"状态，带上 `VersionId` 才能读回旧版本）。代价是空间随版本累积，**必须配合生命周期规则**设定旧版本保留天数。版本控制同时是复制、对象锁的前提。

**对象锁（Object Lock）：WORM，防勒索**

桶创建时必须一并开启对象锁（开启后不可关闭），之后对象可按保留期（Retention）锁定：合规模式（Compliance）谁都删不了（包括 root），治理模式（Governance）有特权的账号可解除；也可以加 legal hold 暂停删除。备份场景用它防勒索——就算攻击者拿到 AK，也删不掉锁定期内的备份。

**生命周期（ILM）：自动清理与降温**

| 规则 | 作用 | 典型场景 |
|---|---|---|
| 过期删除 | 当前版本到期后删除 | `tmp/` 前缀 7 天后清掉 |
| 历史版本过期 | 旧版本保留几天后清理 | 配合版本控制控成本 |
| 转存储类 | 热 → 低频/归档 | 冷数据降本（云上） |
| 中断分片清理 | 清理未完成的 multipart 上传 | 防残片把盘占满 |

```bash
mc ilm rule add myminio/tempo-traces --expire-days 30
mc ilm rule add myminio/backup --noncurrent-expire-days 7
mc ilm rule ls myminio/tempo-traces
```

**加密、CORS 与事件通知**

- **加密**：传输层走 TLS；静态加密分三种——SSE-S3（服务端密钥，MinIO 需先配 KMS）、SSE-KMS（密钥托管在 KMS）、SSE-C（客户端自带密钥，服务端不落密钥）
- **CORS**：浏览器用预签名 URL 直传/直读时，桶必须允许对应来源和 `PUT`/`GET` 方法，否则预检请求直接被拦
- **事件通知**：对象写入/删除后触发 webhook 或 Kafka 消息，用来做"上传后转码、建索引、通知审计"，是对象存储接事件驱动生态的入口

## 怎么访问对象存储

所有访问方式殊途同归：**都在发带签名的 HTTP 请求（S3 API）**，区别只是谁替你发、跑在哪。

### 1. 代码里（SDK）

```python
import boto3

s3 = boto3.client(
    's3',
    endpoint_url='http://10.1.1.50:9000',
    aws_access_key_id='AK...',
    aws_secret_access_key='SK...',
)
s3.create_bucket(Bucket='backup')          # 建桶
s3.put_object(Bucket='backup', Key='logs/app.log', Body=b'hello')
s3.get_object(Bucket='backup', Key='logs/app.log')['Body'].read()
```

Go 用 `minio-go`、Java 用 `minio-java` 或 AWS SDK，入参都是同一个四件套：endpoint + AK + SK + bucket/key。顺带注意地址风格：云上多用虚拟主机风格 `https://bucket.oss-cn-hangzhou.aliyuncs.com/key`，自建 MinIO 常用路径风格 `http://host:9000/bucket/key`（SDK 里有 `addressing_style` / path-style 开关）。

### 2. CLI 与本地演练

```bash
# 起一个单机 MinIO 练手（9000 是 S3 API，9001 是 Console）
docker run -d --name minio -p 9000:9000 -p 9001:9001 \
  -e MINIO_ROOT_USER=minioadmin -e MINIO_ROOT_PASSWORD=minioadmin \
  -v /data/minio:/data minio/minio server /data --console-address ":9001"

# 用 mc 操作
mc alias set local http://127.0.0.1:9000 minioadmin minioadmin
mc mb local/backup
mc cp app.log local/backup/logs/
mc ls --recursive local/backup
```

`mc` 和 `aws s3` 是同一套 API 的封装，建桶、传对象、配桶策略、配生命周期最顺手。

### 3. 预签名 URL（把读写直接下放给浏览器）

服务端用 AK/SK 现算一个带时效签名的 URL（SigV4 最长 7 天）发给前端，前端直接 PUT 上传或 GET 下载，既不经过业务服务器，也不用把 AK/SK 暴露给浏览器。大文件直传、临时分享都用这个。

### 4. 软件直连（运维最常见的姿势）

Velero（集群备份）、Harbor（镜像仓库后端）、Loki（日志块）、Tempo（链路块）、Thanos（指标块）、Dify 等，都是填 endpoint + AK + SK + bucket 就能跑。

### 5. 在 K8s 集群里访问

同集群内只走 Service 的 ClusterIP + DNS，AK/SK 放 Secret 注入：

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: minio-creds
  namespace: observability
type: Opaque
stringData:
  MINIO_ENDPOINT: http://minio.minio.svc.cluster.local:9000
  MINIO_ACCESS_KEY: tempo
  MINIO_SECRET_KEY: supersecret
```

```yaml
# 业务 Pod（Deployment/DaemonSet）里按环境变量注入
envFrom:
  - secretRef:
      name: minio-creds
```

要点：

- endpoint 写 `minio.minio.svc.cluster.local:9000`（同 namespace 可简写 `minio:9000`），流量不出集群
- MinIO 的 9000（S3 API）和 9001（Console）都别直接暴露公网，管理入口走 Ingress + 鉴权
- 跨集群读写走内网专线、内网 endpoint 或 MinIO 站点复制，别在公网开 9000
- 云上 K8s 访问托管对象存储，优先用 ServiceAccount 绑 RAM Role（AWS IRSA / 阿里云 RRSA）免 AK/SK；但 Loki/Tempo/Velero 这类组件大多仍只认 AK/SK，那就还是 Secret 注入
- 需要 POSIX 语义时用 s3fs / JuiceFS 加一层翻译；纯写对象的场景不要绕这一层

### AK/SK 到底是什么

- **AK（Access Key，身份 ID）**：随请求明文传输，告诉服务端"我是谁、查哪份密钥和策略"
- **SK（Secret Key，密钥）**：只参与签名计算、**永远不随请求发送**。客户端把请求（方法、路径、时间戳、请求头、payload 哈希）用 SK 做 HMAC-SHA256 算出签名；服务端用自己存的 SK 重算一遍比对，不一致就 403
- 签名把请求内容和时间一起捆住了：改一个字节、或把请求晚点重放，签名都对不上——这是**请求级认证**，不是"带账号密码"
- 拿到 AK+SK 等于拿到该策略范围内的全部权限：AK 泄露只是暴露身份，**SK 泄露等于把桶送人**

## 大文件与分片上传

对象不可变，但大对象不可能一次 PUT 到内存里。S3 用 **Multipart Upload（分片上传）** 把大对象拆开并行传：

```text
CreateMultipartUpload  → 拿到 UploadId
  ├─ UploadPart #1   ┐
  ├─ UploadPart #2   ├─ 并发上传，每片可单独重试
  └─ UploadPart #N   ┘
CompleteMultipartUpload → 服务端按片号拼成一个对象（此时才对读可见）
（中途失败 → AbortMultipartUpload 释放已传分片）
```

硬性限制（面试常问）：

| 项 | 限制 |
|---|---|
| 单片大小 | 最小 5MiB（最后一片除外），最大 5GiB |
| 分片数 | 最多 10000 片 |
| 对象上限 | 5TiB |

几个坑：

- **残留占盘**：失败/中断的上传不会自动消失，分片一直占着空间；桶上要配"清理未完成分片"的生命周期规则，并定期用 `mc ls --incomplete` 排查
- **ETag 不再是整体校验和**：单次 PUT 的 ETag 就是整个对象的 MD5；分片上传后 ETag 变成"各片 MD5 拼接再 MD5 的一串 + `-N`"（N 是片数），不能当整体 MD5 用，要校验完整性用 `x-amz-checksum-*` 或服务端的分片校验和
- **并发不是越大越好**：并行分片数受客户端带宽和 MinIO 服务端并发限制，几十个并发基本就是上限级别

大对象的读取端对应 **Range GET**：请求带 `Range: bytes=0-1048575` 只取一段，返回 206；断点续传、视频拖动、多线程下载都靠它。对象不可变，所以任意 Range 请求读到的都是同一版本的数据。

**SDK 会自动分片**：boto3 的 `TransferConfig` 超过阈值自动走 multipart，一般不用手写三步；但排查"桶里为什么多出一堆未完成上传"时要知道这一步存在。

## 实战：Tempo 把链路数据写进 MinIO

Tempo 是 Grafana 系列的分布式链路追踪后端，海量 trace 自己存不下，后端就是对象存储。整条链路正好把"配置 → 路由 → 签名 → 上传 → 校验 → 查询"串一遍。

### 1. Tempo 配置

```yaml
storage:
  trace:
    backend: s3
    s3:
      endpoint: minio.minio.svc.cluster.local:9000
      bucket: tempo-traces
      access_key: tempo
      secret_key: supersecret
      insecure: true     # 集群内走 HTTP
```

### 2. 写入过程

```text
应用通过 OTLP 上报 span
   ▼
distributor：按 traceID/tenant 哈希，路由到对应 ingester
   ▼
ingester：在内存里攒 trace，凑成一个 block（约 30 分钟或大小阈值）
   打包成本地文件：data.parquet + meta.json
   ▼
flush 到对象存储：
   PUT /tempo-traces/<tenant>/<block-id>/meta.json
   PUT /tempo-traces/<tenant>/<block-id>/data.parquet
   ▼
MinIO：先用 AK 找到身份和策略，再用 SK 重算签名，验过才落盘
```

### 3. AK/SK 在每一步起什么作用

| 环节 | 发生什么 | 用到的东西 |
|---|---|---|
| 身份识别 | 请求头 `Authorization: AWS4-HMAC-SHA256 Credential=<AK>/...` 里明文带 AK | **AK**（相当于用户名，不是秘密） |
| 生成签名 | SDK 用 SK 对请求做 HMAC-SHA256，签名放进请求头 | **SK**（相当于密码，但不出网） |
| 验签 | MinIO 按 AK 找到该用户的 SK，重算签名比对，不一致就 403 | 双方都持有的 SK |
| 授权 | 验签通过后再看策略：这个 AK 能不能对 `tempo-traces` 做 `s3:PutObject` | Bucket Policy / IAM Policy |
| 查询读回 | querier 先查 ingester 里未落盘的数据，再从对象存储 GET 已 flush 的 block，同样要签名 | 同一套 AK/SK |

一句话：**AK 告诉 MinIO"你是谁"，SK 证明"你确实是"（签名），策略决定"你能不能"**。所以不同组件要分配不同的 AK 并给最小权限（Tempo 只需要指定桶的 `PutObject`/`GetObject`，不需要 `DeleteObject`），SK 只能躺在 Secret 里。

## 以 MinIO 为例看对象存储的实现

MinIO 是最流行的自建对象存储（S3 兼容，Go 写的单二进制），**无中心架构 + 纠删码 + 元数据随数据走**，是拆解对象存储内部实现最好的样本，也是面试里对象存储话题的主要来源。

### 部署形态与数据布局

| 形态 | 启动方式 | 冗余 |
|---|---|---|
| 单机单盘 | `minio server /data` | 无（parity=0），只能开发测试 |
| 单机多盘 | `minio server /data{1...4}` | 有，已走纠删码，坏一块盘可恢复；整机挂了仍不可用 |
| 分布式 | N 节点 × M 盘（每节点盘数一致） | 有，EC 跨节点、跨盘分布，坏节点/坏盘都能恢复 |

几个固定认知：

- **节点对等、无中心**：没有元数据节点，也没有 etcd/ZooKeeper 选主；客户端访问任意一个节点即可，请求可以在任意节点处理
- **本地盘直通（JBOD），不叠 RAID**：MinIO 自己按"片"做冗余和重建，再叠 RAID 是重复冗余
- **一个 Erasure Set 最多 16 块盘**，盘更多会自动切成多个 Set
- 早期还有 Gateway 模式（把请求代理到其他 S3），已弃用，现在只有 erasure 模式

```text
Server Pool（服务池 = 扩容单位，每个池由若干 Erasure Set 组成）
  └─ Erasure Set（纠删集，最多 16 块盘，一组盘共同承载每个对象的 k 数据片 + m 校验片）
       └─ Drive（节点上的本地盘）
            /data1/mybucket/logs/app.log/xl.meta  ← 元数据 + 本盘分片的校验和 + 版本信息
            /data1/mybucket/logs/app.log/part.1   ← 本盘存的那一片（数据片或校验片）
```

**每块盘上都有完整的 `bucket/key` 目录，但只存对象在该盘上的那一片**；元数据全部写在 `xl.meta` 里（分片校验和、data/parity 配置、版本等，小对象的数据还可能直接内联进去），没有独立的元数据服务。记住两句话就能串起后面所有机制：**位置是算出来的，写入是否成功由多数盘决定。**

### 多块磁盘、多台机器在解决什么

单机单盘有两个天花板：**容量上限**（一块 16T 盘装不下 100T 数据）和**可靠性上限**（盘一定会坏，坏就丢数据）。把 N 块盘、N 台机器组织成一个对象存储集群，解决的就是这两件事：

- **容量聚合**：16 台机器 × 8 块盘 = 一块"128T 的逻辑大盘"，业务感知不到盘的边界
- **冗余抗故障**：一个对象不放在一块盘上，而是**切开打散到多台机器的多块盘上**（MinIO 用纠删码：一个对象切 4 份数据片 + 若干校验片）。坏一台机器、坏几块盘，剩下的分片能把数据算回来——这就是"多块盘"真正的价值：**不是存得多，而是坏得起**
- **并发分摊**：不同对象的读写落在不同机器上，吞吐随机器数线性增长

### 纠删码与写仲裁

**EC（Erasure Coding，纠删码）是什么**：一种用"数学冗余"代替"多副本"的容错方式。拿一个对象，切成 k 份数据分片，再用数学算法（和 RAID 5 的异或同宗但更通用）额外算出 m 份校验分片，k+m 份一起散到不同机器的不同盘上。**只要还有 k 份分片存活（不管坏的是数据片还是校验片），就能把原数据完整算回来**——这就是"允许坏 m 份"的含义。

用最直观的对比（以允许坏 2 块为例）：

```text
3 副本（拷贝 3 份）：        EC k=4, m=2：
  存储开销 200%               存储开销 50%（6 片里有 2 片是校验）
  坏 2 份还在                 坏 2 片还能算回来
  = 1T 数据占 3T 空间         = 1T 数据只占 1.5T 空间
```

冗余效果接近副本，空间省一半以上——代价是**读要凑齐 k 片解码（多一次计算）、写要算校验片**。所以纠删码适合"大对象、写一次读多次"的对象存储/归档场景，数据库这种高频随机小 IO 还是多副本合适。MinIO 默认标准存储类 parity 是 4，盘数少时自动降低，也可以用 `MINIO_STORAGE_CLASS_STANDARD=EC:4` 显式指定。

**写仲裁（write quorum）是什么**：一次写要"多少片落盘成功"才能返回成功。对象的 k+m 片逻辑上分散到组内所有盘上：**读仲裁 = k**（凑齐任意 k 片即可解码）；**写仲裁通常也是 k，但当 k == m 时要求 k+1**（例如 4+4 必须 5 片成功），否则刚好一半盘写成功、一半失败时无法判定这次写入是否成功。凑不够就直接报错，**绝不出现"告诉客户端成功了、但部分盘没写上"的中间状态**。

### key 即地址，定位靠算不靠查

没有一个"账本"记录哪个对象在哪台机器上，任何机器在任何时刻都能从对象名独立算出它的位置：

```text
PUT my-bucket/logs/app.log
  → 对 key 做哈希 → 确定它属于哪一组盘（Erasure Set）→ 数据切片散到组内各盘
```

再靠三层机制保证数据正确不冲突：

1. **key 全桶唯一**：S3 协议保证同名 key 是"覆盖"而非"共存"——不存在一个 key 两个值各存一份的问题，最后一次成功写入就是唯一答案
2. **写仲裁把"成功"定义死**：上面的 quorum 保证了只要客户端收到成功，数据就已在"多数盘"上落定；任何后续读，要么读到旧值、要么读到新值，**绝不会读到几台机器各写了一半的中间态**（强一致）
3. **分片自带校验和**：每片存有校验和（HighwayHash），读取时实时验证；某盘分片损坏，立刻从组内其余分片重新算出正确的片自动修复（`mc admin heal` 还能对历史数据全量巡检）——数据"烂掉"会被自愈，不会以损坏状态扩散

对比一下这套设计的巧妙之处：传统主从复制要回答"主挂了谁说了算"，才需要选举、需要处理脑裂；而**"算出来的位置"没有主从之分，位置本身不会争抢**——冲突只可能发生在"同一个 key 被并发写"这一件事上，而 quorum 把裁决权交给了"多数盘"这个不可辩驳的事实。

### 扩容、一致性与运维

**扩容**：加机器不能往现有池里塞单块盘，而是**新增一个 Server Pool**（一组新节点新盘）。新写入的对象按对象名哈希 + 各池剩余空间选择落点，**老对象留在旧池、不做重平衡**——这和 Ceph 加 OSD 触发 CRUSH 重平衡是最大的区别。管理上只能扩不能缩，去掉一个池要用 pool decommission 把占用的对象迁走；所以每个池容量尽量对齐，避免新老池偏斜。

**一致性**：单对象是强一致的——PUT 返回成功即对所有客户端可读，没有缓存延迟和最终一致窗口；元数据（版本、策略）同样走 quorum 落定。同一 key 并发写按最后一次成功写入生效（覆盖语义），不需要选主仲裁。

## 在 Kubernetes 里部署 MinIO

**核心原则：每个 Pod 挂独立本地盘，每个节点只跑一个 MinIO**

```yaml
apiVersion: minio.min.io/v2
kind: Tenant
metadata:
  name: minio
  namespace: minio
spec:
  pools:
    - name: pool-0
      servers: 4               # 4 个 MinIO 节点
      volumesPerServer: 4      # 每节点 4 块盘 → 一共 16 块盘
      volumeClaimTemplate:
        spec:
          storageClassName: local-path   # 本地盘，不是 NFS
          resources:
            requests:
              storage: 1Ti
```

软硬件与调度要点：

- **用 local PV 绑定本机盘**（云上用每节点一块独立云盘或本地 NVMe），不要用 NFS/CephFS 这类共享存储——纠删码要求每个 drive 是独立故障域，共享网络盘既拖性能又容易一起坏
- **Pod 反亲和**：每个节点最多放一个 MinIO Pod，否则同一个对象的多个分片会落在同一台机器上，节点一挂就凑不够读仲裁
- 每节点盘数对齐（4 的倍数起步），整个集群的盘数决定 erasure set 怎么拆
- **节点时钟必须同步（chrony/NTP）**

**日常运维动作**：

- **扩池**：在 Tenant 的 `spec.pools` 追加一个新 pool，滚动拉起后新写入自动流向新池，旧池不做重平衡
- **健康检查**：`/minio/health/live` 探进程存活，`/minio/health/ready` 探集群是否可读写
- **监控**：Prometheus 抓 `/minio/v2/metrics/cluster`，要告警的：磁盘离线、容量水位（70%/85%）、heal 失败、4xx/5xx 比例、请求延迟、节点时间偏移
- 可观测栈（Loki/Tempo/Thanos）每个组件单独建桶并挂生命周期，前缀规划见上文 Tempo 示例
- 注意**监控自己也可能依赖 MinIO** 的循环：MinIO 挂了监控数据同样会断，关键告警要有独立通道

## 容灾与备份

三层保护各管各的故障，缺哪层就会在对应场景翻车：

| 层 | 手段 | 防什么 | 防不了什么 |
|---|---|---|---|
| 本地冗余 | EC（数据片/校验片跨盘跨节点） | 坏盘、坏节点 | 误删、覆盖、整个集群没了 |
| 版本与保护 | 版本控制 + 对象锁 + 生命周期 | 误删、覆盖、勒索加密 | 集群/机房级灾难 |
| 异地冗余 | 站点复制 / 跨地域复制 / `mc mirror` | 机房/地域级灾难 | 逻辑删除同步过去的场景（要靠版本+锁兜底） |

**复制的前提**：MinIO 站点复制（Site Replication）要求各站点都先开启版本控制，跨云复制同理；复制是异步的，**RPO > 0**，按业务定"能接受丢几分钟数据"。

**备份（Velero → MinIO）**：

- 备份桶单独建、单独 AK，备份账号只给 `PutObject/GetObject/ListBucket`，不给 `DeleteObject`
- 备份桶开版本控制 + 对象锁，防备份本身被删被加密
- **备份不演练等于没备份**：定期 `velero restore` 到测试 namespace 验证可恢复，并记下实际 RTO
- 记住 3-2-1：3 份副本、2 种介质、1 份异地

**提前写好的演练清单**：拔一块盘（看是否自动恢复）、停一个节点（确认在线盘仍 ≥ 读仲裁）、误删对象（带 VersionId 找回）

## 安全要点

| 维度 | 做法 | 常见错误 |
|---|---|---|
| 身份与权限 | 一应用一 AK，策略限定桶+前缀+动作；应用账号不用 root | 多个组件共用一把 admin AK；`Principal: *` 配 `s3:*` |
| 临时凭证 | 云上 K8s 用 IRSA/RRSA，自建 MinIO 用 STS 发短期凭证，减少长期静态 AK | 一把 AK 在 CI 里挂几个月不换 |
| 传输与静态加密 | 集群内也建议 TLS；静态加密用 SSE-KMS，密钥进 KMS | 内网全走 HTTP；密钥和 S3 放同一台机器 |
| 网络入口 | 9000/9001 不出集群，管理面走内网/VPN，对外只经 CDN 或网关 | Console 暴露公网、默认口令 |

## 各大公有云的对象存储

公有云的对象存储和 MinIO 协议同源（都兼容 S3），差别在**地域化部署**：云厂商在全国/全球部署多个**地域（Region）**，每个地域是一套完整独立的基础设施（数据中心集群 + 孤立的故障域），这就是控制台上看到的"华东1（杭州）、华北2（北京）、华南1（深圳）"：

| 厂商 | 产品 | 地域示例 | 特点 |
|---|---|---|---|
| 阿里云 | OSS | 华东1、华北2、华南1... | S3 兼容 + 原生 API，国内生态最全 |
| 腾讯云 | COS | ap-beijing、ap-shanghai、ap-guangzhou | 命名用地区代码 |
| 华为云 | OBS | 华北-北京四、华东-上海一 | 政企市场常见 |
| AWS | S3 | us-east-1、ap-northeast-1 | S3 协议的定义者，全球节点最多 |
| Azure | Blob Storage | East Asia、China North | 与微软生态绑定 |

地域背后的设计逻辑：

- **低延迟**：选离用户近的地域（华东业务选华东节点），物理距离决定基础延迟
- **合规**：数据不出境要求（金融、政务数据必须留在境内指定地域）
- **容灾**：跨地域复制（华东桶 → 华北桶），一个地域级灾难不影响另一份
- **存储类型分层**：同一地域内还分标准存储（热、高频访问）、低频存储（IA）、归档存储（冷、解冻要等几分钟到几小时）、深度归档——价格从高到低，**冷热分层是省存储成本的第一手段**

> 每个桶创建时必须指定地域，桶名在全地域全局唯一（因为访问域名是 `bucket.oss-cn-hangzhou.aliyuncs.com`，地域直接编码进域名）。跨地域访问桶要走公网或专线，内网加速只在同地域内生效（如 ECS 挂同地域 OSS 走内网 endpoint，免流量费且延迟低）。

## CDN：给对象存储装上分发网络

**为什么需要 CDN**：对象存储再强也是"集中存放"——桶在杭州，广州用户访问要跑 1400 公里，跨运营商还要绕路。静态资源 80% 以上的流量是重复读同样的内容，让每个用户都回源取，既慢又浪费源站带宽。CDN（Content Delivery Network，内容分发网络）的解法：**把内容缓存到离用户最近的边缘节点**。

**一次请求的完整路径**：

```text
用户请求 img.example.com/cat.jpg
  ▼
DNS 调度：GSLB 按用户 IP 归属地 / 运营商 / 节点健康，
         返回最近且健康的边缘节点 IP（广州用户 → 广东节点）
  ▼
边缘节点（Edge / L1）：
  ├── 命中（Hit）→ 直接返回，延迟几 ms 级
  └── 未命中（Miss）→ 回源：向对象存储桶要文件 → 缓存到本地 → 返回
         下一个同区域用户再请求就是 Hit
  ▼
边缘没有、中间层（L2 / Parent）也没有时，才真正打到源站
  ▼
缓存是否过期由 Cache-Control / CDN 缓存规则控制（如 max-age=86400）
```

**对象存储 + CDN = 静态资源的标准架构**：对象存储当**源站**只管存，CDN 当**缓存层**只管快。收益三连：延迟从几百 ms 降到几十 ms；源站带宽成本大降（90%+ 请求被边缘消化，回源流量极少）；对象存储只承受回源级别的低压力。个人博客和视频巨头用的是同一套架构，差别只在规模。

### 互联网场景怎么用

| 场景 | 怎么配 | 关键点 |
|---|---|---|
| 网站前端静态资源 | 对象存储放构建产物，CDN 缓存 CSS/JS/图片/字体 | 产物文件名带内容哈希、长 TTL，发布不用刷缓存 |
| SPA / 博客 / 文档站 | 入口 HTML 短 TTL（或不缓存），静态资源长 TTL | 入口 HTML 长缓存会让人一直拿到旧版本 |
| 视频点播 / 直播 | 源站切成 HLS（m3u8 + ts）或 DASH，CDN 缓存切片 | 直播切片短 TTL（几秒），点播长 TTL；切片别太碎，否则请求数成本高 |
| 大文件下载 / 安装包 | 源站支持 Range，CDN 缓存大对象 | 断点续传、多线程下载；上线前预热，避免首发回源打爆源站 |
| 图片 / 电商素材 | 边缘图片处理（缩放 / 转 WebP）+ 缓存 | 处理参数要进缓存键，否则不同尺寸串图 |
| API 动态加速 | 全站加速 / 动态 CDN：不缓存，走节点间专线和最优回源路径 | 和"缓存 CDN"是两种产品：动态加速省的是路由绕路，不是回源次数 |
| 安全与边缘计算 | CDN 上开 WAF、DDoS 清洗、边缘函数 | 边缘函数做签名校验、A/B、重定向，减少回源 |

自己博客就是这套：Astro `pnpm build` 出纯 HTML/CSS/JS → 推到对象存储（Cloudflare R2 / OSS / S3 都行）→ Cloudflare CDN 接管域名 DNS、指向桶并开启边缘缓存。R2 出口流量免费 + Cloudflare CDN 流量免费，读多写少几乎零成本。

### 游戏场景怎么用

游戏对网络的要求比网站复杂：**资源分发是"大文件、瞬时高并发"，对局是"低延迟、绝不能缓存"，安全是"不能被刷"**。所以生产上不是一张 CDN 打完，而是组合使用：

| 场景 | 用什么 | 说明 |
|---|---|---|
| 安装包 / 资源包 / 热更新 | 缓存 CDN（对象存储当源站） | 新版本上线瞬间百万级并发下载，包体大、要 Range 断点续传；靠**预热 + 边缘分摊**扛首发峰值，否则一起回源打爆源站 |
| 资源分版本发布 | 版本目录 / 内容哈希 + 灰度 | 用 `res/1.2.3/...` 或 hash 文件名；灰度让部分玩家先拉新版，全量后旧资源仍保留方便回滚；**不要靠刷新缓存发版** |
| 登录服 / 大厅 / 公告 / 商城 API | 动态加速（全站加速）+ API 网关 | 这些接口绝不能缓存（`no-store` 或配置不缓存规则），否则出现"看到别人登录态/价格"的事故 |
| 实时对战（FPS / MOBA） | 四层加速 / 全球加速专线（GAAP、Anycast） | 走 UDP/TCP 转发和最优路径，不是 HTTP 缓存 CDN；靠就近接入 + 跨境专线压延迟 |
| 全球同服 / 出海 | 多区域源站 + 全球 CDN 调度 + 跨境专线 | 海外玩家就近节点下载；同时注意数据合规与域名备案/许可 |
| 防刷 / 防盗 | 签名 URL（带时效 token）、IP 限频、CDN 抗 DDoS | 安装包下载、登录、支付回调最容易被刷；CDN 扛流量，源站只对 CDN 回源 IP 开放 |

一句话区分：**资源分发交给缓存 CDN，实时通信交给四层加速，两者不是一回事。**

### 生产上要注意的点

**1. 缓存命中率是命根子**

命中率低 = 回源多 = 源站压力大、延迟高、成本高。常见把命中率打穿的原因：

- URL 带随机参数（`?t=<timestamp>`、`?token=...`）：缓存键默认按完整 URL（含 query），每个请求都是新 key；版本走路径或 hash 文件名，鉴权参数用签名 URL 并让规则忽略鉴权参数
- 源站回了 `Cache-Control: no-store/private` 却指望 CDN 缓存
- TTL 太短且流量小，热文件根本热不起来

**2. 发布更新：靠文件名，不靠刷新**

- 静态资源文件名带内容哈希（`app.9f3c2a.js`），HTML 引用新文件名，长 TTL 也能立刻生效
- 缓存刷新（URL 刷新 / 目录刷新）是**异步**的、有配额有延迟，全网生效要几分钟；把刷新当发布手段，等于每次发版全网回源
- 目录刷新最慢最贵，能不用就不用

**3. 回源配置最容易出事**

- **回源 Host**：回源带的 Host 头必须和源站对得上（OSS 桶域名 / MinIO 虚拟主机风格域名）；配错就是 403/404
- **私有桶回源鉴权**：源站是私有桶时，CDN 要配回源授权（OSS 私有桶授权 / AWS OAC / Cloudflare 回源鉴权），别为了省事把桶开成公共读
- **源站保护**：DNS 只解析到 CDN，源站安全组只放 CDN 回源 IP 段，真实 IP 不暴露；源站带宽封顶，防止缓存雪崩时被打挂
- **多源站主备与多级缓存**：主源故障切备源；回源超时和重试要短，避免用户干等
- **回源合并与预热**：热点冷 key 被并发回源（回源放大）会瞬间打爆源站；大促/新版本上线前预热热点文件

**4. 什么绝对不能缓存**

登录、支付、订单、个人中心、带 `Set-Cookie` / `Authorization` 的响应、报错页（4xx/5xx 默认不缓存，也别自己配成缓存）。在 CDN 上给这些路径配"不缓存"规则，不要只靠后端加 `no-store` 兜底——兜底可能被忽略。

**5. 安全**

- **签名 URL / 回源鉴权**：私有内容用带时效的签名 URL，别只靠 Referer 防盗链（Referer 能伪造，App 里还可能没有）
- **HTTPS 全程**：边缘证书自动续期；回源也走 HTTPS 并校验源站证书，别"边缘 HTTPS、回源 HTTP"把明文暴露在公网段
- **源站隐藏 + 白名单**：源站只放行 CDN 回源 IP，防止绕过 CDN 直连源站、绕过 WAF 和限流
- **DDoS / WAF 放在 CDN 层**，不要放在源站

**6. 大文件与视频的坑**

- 大文件必须支持 Range 回源，否则 1GB 文件每次从 0 重下
- HLS 切片别切太碎（2 秒一片，1 小时视频就是 1800 个请求），请求数成本会上去；直播 TTL 短但别短到 0
- 大文件首发前先预热，避免第一批用户同时 miss 一起回源

**7. 排查与成本**

- 排障先看响应头：`X-Cache: HIT/MISS`、`Age`、`Via`、`Cache-Control`；`curl -I` 加唯一 query 可强制验证回源是否正常
- 监控盯四个指标：命中率、回源带宽、5xx 比例、首包时间 TTFB；开日志投递查单个请求链路
- 成本 = 流量费（或峰值带宽）+ 请求数费 + 回源流量费 + HTTPS 请求费；小文件场景请求数占比高，能合并就合并（资源合并、图片雪碧图），大文件别用碎切片
- 国内 CDN 域名要走 ICP 备案；跨境加速另有合规要求

小结：**对象存储解决"海量数据放哪"，CDN 解决"怎么让全球用户都快"——桶当源站、边缘当缓存。生产上的功夫不在"接上 CDN"，而在缓存键与命中率、发布方式、回源与源站保护、以及不缓存清单。**
