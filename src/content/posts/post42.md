---
title: k8s用户认证权限管理和secret管理
published: 2026-10-20T20:11:23+08:00
description: k8s 认证体系、RBAC 权限模型与实战、Secret 管理（Vault/KMS + External Secrets Operator），以及公有云 IAM（RAM/CAM/IAM）与 K8s 的衔接
image: './images/a42.avif'
tags: [k8s]
category: '计算机技术'
draft: false
lang: '中文'
---


## 解决了什么问题

前面两章的配额（ResourceQuota/LimitRange）解决的是"namespace 能用多少资源"，但没有回答另一个问题：**谁能对这个 namespace 做什么操作**。默认情况下集群权限是一把抓的——要么拿到 admin 全权，要么什么都做不了，这显然满足不了真实的共享集群：

- 公有云/私有云平台上，每个公司或用户是一个租户，租户之间必须完全隔离
- 同一公司内部多个团队共享集群，既要协作又要有边界
- 同一团队内部，开发、测试、运维对集群的了解和职责完全不同，权限需求也不同

权限管理要回答的就是一句话："**谁（用户/组）能对哪些范围内的哪些资源执行什么操作**"。

**场景一：针对不同租户。** 租户在公有云（阿里云、腾讯云）或私有云平台中，就是创建账号的每个公司或用户。租户申请的空间/项目/环境，在 K8s 里对应不同的 namespace。权限原则很硬：租户对自己名下的所有 namespace 拥有完全访问权（租户 A 可访问自己的 A1、A2），但严格禁止跨租户访问（A 不能碰 B 的 B1）。云服务商靠这个保证不同企业客户的资源完全隔离——上一章多租户隔离里说过"硬隔离要配合 namespace 和 RBAC"，RBAC 就是那里缺的一环。

**场景二：针对不同团队。** 和租户模式的区别在于：同公司内部团队之间可能需要协作，不能一刀切地隔离。基本规则：团队对自己创建的 namespace 完全访问（团队 A 对 A1、A2）；协作项目上做差异化——主责团队保持完全访问（团队 B 对 B1），协作者受限访问（团队 A 对 B1 只能查看日志、执行命令）。典型场景就是跨团队联合开发，主责团队与协作团队的权限不一样。

**场景三：不同场景不同角色。** 同一个集群里，不同角色的权限差异更大：

- 开发人员：可访问开发/测试/生产所有环境，但只给基础操作——查看日志、debug；生产环境限制更严，比如禁止命令执行
- 测试人员：只允许进测试环境，且是只读权限，比如压测时监控资源指标
- 运维人员：熟悉 K8s，可以给近乎完全访问，危险操作（比如删生产 namespace）再单独限制

要点是根据技术能力和职责需求差异化授权，而不是按人头复制同一份权限。

**归纳一下规律。** 用户/组按三个维度创建：租户边界、团队划分、角色职能，且一个用户可以同时属于多个组（既是开发组又是 A 团队成员）。权限分配的特点是：单个用户/组可能对应多个 namespace 的不同权限，粒度既能粗到 namespace 级，也能细到"某个资源的某种操作"。实施路径：先规划清晰的租户/团队/角色矩阵，再用 RBAC 模型落地，最后定期审计权限分配的合理性。

这些需求翻译成 K8s 的语言就是：**给不同的主体（用户/组），在不同范围的资源（整个集群或某个 namespace）上，授予不同级别的操作权限（查看/创建/删除等）**。要落地需要两层机制配合：认证回答"你是谁"，RBAC 回答"你能干什么"。后面分四步展开：先讲认证体系——身份从哪来，再看 RBAC 资源定义——权限怎么表达，然后是用户凭证与 kubeconfig——凭证怎么装，最后串成完整的管理与实战。


## k8s认证体系

认证回答"你是谁"，授权回答"你能干什么"。一条请求进入 apiserver 的处理顺序是：**认证（确认用户名+组）→ 授权（RBAC 判定）→ 准入控制**（LimitRange 和 ResourceQuota 的校验就在这层）。本节展开讲认证层怎么把一个请求变成"某个用户/组"——产出的这些字符串，就是下一章 RBAC 里 User/Group 主体的来源。

两个前提：

- 多种认证方式可以同时启用，apiserver 挨个尝试，任何一个认出你就通过；全都认不出时，请求被当作匿名用户 `system:anonymous`，能不能干活再由 RBAC 决定
- 无论用哪种方式，认证层最终产出统一的"用户名 + 组"，正好对接 RBAC 的 User/Group 主体——认证体系可以随时换，RBAC 不用动

### CA 信任体系
请看[CA 信任体系](https://phx-blog.online/posts/post20/?kw=k8s&blk=b-8f6a6db7ba#cert-manager%E8%87%AA%E5%8A%A8%E5%8C%96%E8%AF%81%E4%B9%A6%E7%9A%84%E7%AC%AC%E4%B8%89%E6%96%B9%E6%8E%A7%E5%88%B6%E5%99%A8)

### OIDC：把认证交给外部 IdP

OIDC是基于 OAuth2 的身份认证协议，一句话：**apiserver 不存密码，把"验证你是谁"交给外部身份提供商（IdP），验证通过后拿一份 JWT 格式的 id_token 当凭证。**

流程：浏览器登录 IdP → IdP 签发 id_token（内含用户名、组等声明）→ kubectl 请求头带上 `Authorization: Bearer <id_token>` → apiserver 用 IdP 的公
钥验签，把 claims 里的字段映射成用户名和组，交给 RBAC

### ServiceAccount：集群内程序的身份

前面三种方式的凭证都在集群外部（证书文件、IdP、外部服务），面向的是"人"。但集群内部还有一大类调用方：Pod 里运行的程序。cert-manager 要读写 Secret 签证书，CI/CD 流水线要执行 kubectl 部署应用，监控组件要采集指标——它们调 API Server 时同样要过认证层。ServiceAccount（SA）就是给程序准备的账号，而且它是真实的 K8s 资源对象，kubectl 可以直接增删查（对比一下：人的用户名/组只是认证层产出的字符串，etcd 里没有对应对象）：

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: jenkins
  namespace: jenkins
```

SA 有两个默认行为，理解它们就理解了 SA 的日常形态：

- **每个 namespace 自动有一个 default SA**。创建 Pod 时不指定 serviceAccountName，就用所在 namespace 的 default。default 没有绑定任何角色，所以 Pod 默认调 API 全是 403——"程序默认无权限、要干活先 RBAC 绑定"说的就是它
- **Pod 自动挂载 SA token**。Pod 启动时 kubelet 调 TokenRequest API 现签一个 token，通过 projected volume 挂载到 /var/run/secrets/kubernetes.io/serviceaccount/，自带过期时间并由 kubelet 定期轮换。程序读这个文件就拿到凭证，请求头带上 Authorization: Bearer \<token\>，认证层把它解析成 system:serviceaccount:\<ns\>:\<sa名\> 格式的用户名

token 的获取方式经历过一次变化。老版本（1.24 之前）创建 SA 时控制器会自动生成一个同名 Secret 存放 token，并把它的名字自动填进 SA 的 spec.secrets 字段，token 长期存在 Secret 里且永不过期；新版本不再自动生成，token 改为按需签发：`kubectl create token jenkins -n jenkins` 直接输出一个带过期时间的 token，适合临时调试；要长期持有，就显式创建 type 为 kubernetes.io/service-account-token 的 Secret，并用注解关联 SA：

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: jenkins-token            # 名字随意，不要求与 SA 同名
  namespace: jenkins              # 必须和 SA 在同一个 namespace
  annotations:
    kubernetes.io/service-account.name: jenkins   # 用注解指向要关联的 SA
type: kubernetes.io/service-account-token         # type 固定是这个
```

data 里什么都不用写——apply 后 token 控制器检测到这个 type + 注解，会自动往 Secret 里填充 token、ca.crt、namespace 三个字段：

```bash
kubectl get secret jenkins-token -n jenkins -o jsonpath='{.data.token}' | base64 -d
```

## RBAC 资源定义

**Role / ClusterRole 定义"能做什么操作"（权限规则），RoleBinding / ClusterRoleBinding 定义"谁能做"（绑定主体）**。规则和绑定拆成两类对象，权限定义就能复用——一套规则可以绑给多个用户，一个用户也可以同时绑多套规则。

### Role 与 ClusterRole：定义权限规则

Role 是 namespace 级的权限规则，一条 rule 由三部分组成：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: team-a                   # Role 必须挂在某个 namespace 下
rules:
- apiGroups: [""]                     # "" 是核心 API 组（pods、services、configmaps 等）
  resources: ["pods", "pods/log"]     # pods/log 是子资源，对应 kubectl logs
  verbs: ["get", "list", "watch"]     # 允许的操作
```

- apiGroups：API 组，`""` 是核心组；apps 组里是 Deployment、StatefulSet 这类
- resources：资源名，可以写子资源（pods/log、pods/exec——后者对应 kubectl exec 进容器）

**verbs 全表**——动词就是允许的操作，写 `"*"` 表示全部动词：

| verb | HTTP 方法 | 作用 | 对应 kubectl 操作 |
| --- | --- | --- | --- |
| `get` | GET | 读**单个**资源 | `kubectl get pod xxx -o yaml` |
| `list` | GET | 读资源**列表** | `kubectl get pods` |
| `watch` | GET（长连接） | 持续监听资源变化——控制器、informer 全靠它 | `kubectl get pods -w` |
| `create` | POST | 创建资源 | `kubectl create`、`kubectl apply`（新建时） |
| `update` | PUT | **整体替换**，全量提交对象 | `kubectl replace`、`kubectl scale` |
| `patch` | PATCH | **局部修改**，只提交改动的字段 | `kubectl patch`、`kubectl apply`（更新时）、`kubectl edit` |
| `delete` | DELETE | 删除单个资源 | `kubectl delete pod xxx` |
| `deletecollection` | DELETE | 批量删除 | `kubectl delete pods --all` |

```yaml
rules:
# 规则 1：看日志。kubectl logs 实际发的是 GET .../pods/<pod名>/log
- apiGroups: [""]                # "" 表示核心 API 组，pods 就在这个组里
  resources: ["pods/log"]        # pods 的主资源 + log 子资源，单独授权，不用再给 pods 本身权限
  verbs: ["get"]                 # HTTP GET → 动词 get

# 规则 2：进容器。kubectl exec 实际发的是 POST .../pods/<pod名>/exec
- apiGroups: [""]
  resources: ["pods/exec"]       # exec 是 pods 的子资源
  verbs: ["create"]              # HTTP POST → 动词 create（写成 get 会 403）
```

ClusterRole 结构和 Role 完全一样，区别是不属于任何 namespace，管的是集群级资源：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader                   # 没有 namespace 字段
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch"]
```

### RoleBinding 与 ClusterRoleBinding：绑定主体

角色只是"权限说明书"，没人拿着它就什么都不是。Binding 负责把说明书交给具体的人：

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: alice-read-pods
  namespace: team-a
subjects:
- kind: User
  name: alice                         # 集群外的用户，由认证层引入
  apiGroup: rbac.authorization.k8s.io
- kind: ServiceAccount
  name: jenkins                       # 集群内的"用户"，给 Pod 里的程序用
  namespace: jenkins
roleRef:                              # 绑定哪个角色，只能填一个
  kind: Role                          # role+rolebinding和role+clusterrolebinding是只对该命名空间生效。clusterRole+clusterrolebinding是
                                      #全集群所有命名空间生效，clusterRole+rolebinding仅rolebinding命名空间生效。
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

主体（subjects）有三种：

| kind           | 说明                                                                    |
| -------------- | ----------------------------------------------------------------------- |
| User           | 集群外部用户，由认证层引入（客户端证书、OIDC 等），K8s 不存储 User 对象 |
| Group          | 用户组，给一组 User 批量授权                                            |
| ServiceAccount | 集群内部身份，给 Pod 里的程序用——认证章讲过它的默认行为和 token 机制    |

- **RBAC 授权的本质是字符串匹配**：Binding 的 subjects 里写 `name: alice`，和请求认证出来的用户名完全相等就命中，不存在"查询用户是否存在"的步骤
- **组不需要创建**：有没有组完全取决于认证方式给没给——证书写了 O 就有，OIDC 配了 groups claim 就有，没给就是空，此时按用户逐个绑 Binding 即可
- **建议让用户始终带组**：换岗/离职时把人移出组就行，按用户逐个删 Binding 很容易漏——一个用户可能在多个 namespace 里有七八条绑定
- **RBAC 是纯加法**：rules 里只有 allow 没有 deny，一个主体命中多条 Binding 时权限取并集——"除了删资源全都行"这种需求做不到，只能像实战章场景三那样从角色定义里做减法

### 集群自带的现成角色与绑定：内置角色和 system: 身份

**内置 ClusterRole：四个开箱即用的权限规则。** 它们是标准的 ClusterRole 资源，只是由 K8s 预先创建，人类用户的大多数权限需求直接绑这四个就够了：

| 内置角色      | 权限范围                                                        |
| ------------- | --------------------------------------------------------------- |
| cluster-admin | 全部权限，慎用                                                  |
| admin         | namespace 内所有资源的管理（含角色），不含配额和 namespace 本身 |
| edit          | namespace 内读写，不能查看/修改角色                             |
| view          | namespace 内只读（不含 Secret）                                 |

注意只有 view 排除了 Secret 的读权限——防止"能看 Pod 的人顺手把数据库密码捞走"；edit 和 admin 是包含 Secret 读写的（否则没法创建引用 Secret 的 Pod）。这也印证了前面说的"RBAC 是纯加法"：**edit 能建 Pod，Pod 可以引用 namespace 里任意 Secret，所以"给 edit 但不许看 Secret"在原生 RBAC 下做不到**——多租户场景里 Secret 的隔离必须靠 namespace 本身来保证。

**system: 内置身份：集群自己的人和组。** 还有一批以 system: 为前缀的用户名/组，是集群组件和机制在用的保留身份

| 身份                                                                      | 是谁                                  |
| ------------------------------------------------------------------------- | ------------------------------------- |
| system:kube-scheduler / system:kube-controller-manager / system:apiserver | 控制平面组件访问 apiserver 用的用户名 |
| system:node:\<节点名\>                                                    | 每个 kubelet 的身份                   |
| system:serviceaccount:\<ns\>:\<sa名\>                                     | ServiceAccount 在认证层的用户名格式   |
| system:anonymous                                                          | 认证全部失败的请求                    |
| system:masters                                                            | 内置超级用户组，权限不受 RBAC 管理    |
| system:authenticated / system:unauthenticated                             | 认证层给所有请求自动打上的组          |
| system:serviceaccounts / system:nodes                                     | 全部 SA / 全部节点                    |

举例理解：内置的一条也叫cluster-admin的ClusterRoleBinding把cluster-admin角色绑给了system:masters(组身份字符串，来自管理员证书的 O 字段)，如此一来，system:masters组的成员拥有了整个集群的权限。

## 用户凭证与 kubeconfig

身份、权限规则、token 机制都有了，最后一块拼图是客户端：kubectl 怎么知道"用哪个凭证连哪个集群"。这讲 kubeconfig——个人凭证怎么装进一份文件、一份文件怎么管多个集群，最后把前面所有对象放进一条请求的完整链路。

### 生成用户的 kubeconfig

kubeconfig 是 kubectl 的"身份证 + 通讯录"，决定你以什么身份连哪个集群。管理员自己的 ~/.kube/config 显然不能发给普通用户——每个用户应该有独立的 kubeconfig，里面只装自己的凭证。

凭证可以是证书（认证章 X.509 流程的第 4 步），也可以是 token（实验环境借 SA 的 token 最省事），四步命令拼出一份：

```bash
# 1. 集群信息：API Server 地址 + CA 证书
kubectl config set-cluster k8s \
  --server=https://10.0.0.1:6443 \
  --certificate-authority=ca.crt \
  --kubeconfig=jenkins.kubeconfig

# 2. 用户凭证：填入 SA token 或客户端证书
kubectl config set-credentials jenkins \
  --token=<token> \
  --kubeconfig=jenkins.kubeconfig

# 3. 上下文：把集群和用户关联起来
kubectl config set-context jenkins@k8s \
  --cluster=k8s --user=jenkins --namespace=jenkins \
  --kubeconfig=jenkins.kubeconfig

# 4. 启用这份上下文
kubectl config use-context jenkins@k8s --kubeconfig=jenkins.kubeconfig
```

说明一下 `--kubeconfig=jenkins.kubeconfig`：它指定的是**输出文件**，不需要事先存在——kubectl config 发现文件不存在会自动创建，四条命令依次往里追加 clusters、users、contexts、current-context 四个部分，全部跑完才是一份完整的 kubeconfig。不带这个参数的话，这些命令会直接修改你默认的 ~/.kube/config，把管理员自己的配置污染掉。

注意这份 kubeconfig 的身份是 jenkins 这个 SA——上面说了，实验环境借程序的 token 最省事，jenkins 在这里只是"一个有 token 的身份"，不代表它是人。换成任何身份都行：换一个 SA 就重建一个 SA 取新 token，换一个人就把第 2 步的凭证换成证书（--client-certificate/--client-key）或 OIDC token，其余三步命令一模一样。多租户/多成员场景就靠这样批量生成：每人一份文件，凭证互不可见，再配合各自的 RoleBinding，权限隔离就完整了。

### kubeconfig 详解与多集群配置

打开 kubeconfig，核心是 clusters、users、contexts 三段：

```yaml
apiVersion: v1
kind: Config
clusters:                              # 集群连接信息，可以一份kubeconfig管理多个集群
- cluster:
    certificate-authority-data: <CA证书 base64>
    server: https://10.0.0.1:6443
  name: prod-cluster
users:                                 # 用户认证信息
- user:
    token: <token，也可以是 client-certificate-data 证书>
  name: jenkins
contexts:                              # 集群与用户的映射关系
- context:
    cluster: prod-cluster
    user: jenkins
    namespace: jenkins                   # 可选：默认 namespace，不配则用 default
  name: jenkins@prod-cluster
current-context: jenkins@prod-cluster # 当前生效的 context
```

- clusters：API Server 地址 + CA 证书
- users：token 或证书等认证信息
- contexts：把某个 cluster 和某个 user 组合起来起个名字，namespace 字段决定这条 context 下 kubectl 默认操作哪个命名空间

管理建议：生产环境用独立配置文件（--kubeconfig 或 KUBECONFIG 环境变量指定），开发测试环境可以多集群塞一个文件；执行重要操作前先 current-context 确认自己在哪个集群——删错集群是比删错资源更贵的事故。

### 串起前面的概念
Role、User、Group、SA、kubeconfig、token/证书——这些东西每章都出现过，现在把它们放进一条命令的完整生命周期里，看各自站在哪个位置。以"开发者 alice 敲下 `kubectl get/create pods -n team-a`"为例：
```text
kubectl get/create pods -n team-a
        │
        ▼
① kubeconfig（客户端侧：连哪、我是谁）
   current-context 选中一条 context
     → cluster 段：连哪个 apiserver
     → user 段：取出凭证（token 或证书）
        │  请求头带上 Authorization: Bearer <token> / 客户端证书
        ▼ 
② 认证层（apiserver：凭证换身份）
   校验凭证（证书验签 / OIDC JWT 验签 / SA token 校验）
   产出：用户名 alice + 组 dev-team
   （User/Group 不是资源，只是这一步产出的字符串）
        │
        ▼
③ 授权层 RBAC（字符串匹配）
   alice 或 Jenkins 出现在某条 Binding 的 subjects 里？
     → 沿 roleRef 找到 Role/ClusterRole
     → 查 rules：pods + get/create 在不在 resources/verbs 里？
   任一条 Binding 命中 → 放行；全不命中 → 403
        │
        ├── 读请求（get/list/watch）：到这就结束了
        │     从 apiserver 缓存/etcd 读出数据，原路返回给 kubectl
        │     ——没有准入控制，更不会写 etcd
        │
        └── 写请求（create/update/delete）：还要再走两步
              准入控制（LimitRange/ResourceQuota 校验）
              → 写入 etcd → 控制器看到变化，开始调谐
```
## RBAC 管理与实战

### 使用 kubectl 管理 RBAC 资源

四种 RBAC 资源都有对应的命令式创建方式，日常管理不必每次写 yaml：

```bash
# 创建角色（namespace 级 / 集群级）
kubectl create role viewer --verb=get,list,watch --resource=pods -n team-a
kubectl create clusterrole node-reader --verb=get,list,watch --resource=nodes

# 绑定，--user / --group / --serviceaccount 对应三种主体
kubectl create rolebinding alice-view --role=viewer --user=alice -n team-a
kubectl create rolebinding dev-team-view --clusterrole=view --group=dev-team -n team-a
# 集群级绑定：全集群生效（如运维组）
kubectl create clusterrolebinding ops-admin --clusterrole=admin --group=ops-team

# 查看与排查
kubectl get role,rolebinding -n team-a
kubectl describe rolebinding alice-view -n team-a   # 能看到绑了谁、绑了什么角色

# 验证权限：--as 模拟指定用户身份，排障利器
kubectl auth can-i get pods -n team-a --as alice
```

内置的四个 ClusterRole（view/edit/admin/cluster-admin）在资源定义一章已经介绍过，日常授权直接拿来用，不必自己写 rules。

### 实战：集群通用权限管理与多用户管理

把 SA、kubeconfig、内置角色串起来，过一遍开头提到的几个典型场景。前提：用户身份经认证体系（证书/OIDC/token）进来，各自的 kubeconfig 已生成。

**场景一：测试人员只读测试环境。** 最简单的一条绑定：

```bash
kubectl create rolebinding tester-view --clusterrole=view --user=tester -n test
```

**场景二：生产环境只能查看程序日志。** view 范围太宽（能看所有资源），生产排障往往要求"只能看日志，其他一概不能动"，用自定义 Role 做最小授权：

```bash
kubectl create role log-reader --verb=get,list,watch --resource=pods,pods/log -n prod
kubectl create rolebinding oncall-logs --role=log-reader --group=oncall -n prod
```

只有 pods 和 pods/log 的读权限，看日志、定位问题够用，别的都碰不了。

**场景三：开发人员修改部分资源。** edit 能改 namespace 里所有资源，如果只允许开发改 Deployment（Service、ConfigMap 不许动），就在 verbs 和 resources 上做减法：

```yaml
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
```

写进 Role 再 RoleBinding 绑给开发组即可。

**场景四：多租户受限管理员。** 租户管理员要能在自己的 namespace 里建资源、管权限，但绝不能碰集群级对象——内置 admin 正好是"namespace 级管理员"：

```bash
kubectl create rolebinding tenant-a-admin --clusterrole=admin --user=tenant-a-admin -n tenant-a
```

RoleBinding 把 admin 的能力圈死在 tenant-a 内：租户管理员在里面想建什么建什么，想建 ClusterRole 或访问别人的 namespace 都会被 RBAC 拒绝。这就是"多租户受限管理员"的标准落地。

**场景五：应用程序操作集群。** CI/CD 流水线要部署应用、监控组件要采集指标，程序的身份是 SA：

```bash
# 给 ci 命名空间下的 jenkins SA 绑 edit，允许它在 prod 部署应用
kubectl create rolebinding jenkins-deploy --clusterrole=edit \
  --serviceaccount=ci:jenkins -n prod

# 验证 SA 权限，主体写法：system:serviceaccount:<ns>:<sa名>
kubectl auth can-i create deployments -n prod --as system:serviceaccount:ci:jenkins
```

流水线 Pod 侧要指定用哪个 SA（不写就是 default）：

```yaml
spec:
  serviceAccountName: jenkins   # 对应上面绑定的 ci:jenkins
```

为什么必须绑：流水线 Pod 不指定 serviceAccountName 就用 default，而 default 没绑任何角色，程序调 API 全是 403——认证章说的"程序默认无权限、要干活先绑定"就在这里落地。绑定之后，Pod 挂载的 token 认证出 system:serviceaccount:ci:jenkins，字符串匹配命中 subjects 里的 SA 条目，kubectl apply 才能跑通。给程序授权和给人授权用的是同一套 Role + Binding，差别只在主体填 ServiceAccount 还是 User/Group。

五个场景合起来就是 RBAC 日常工作的全部套路：**先用最小权限定义角色（内置或自定义），再用 Binding 圈定主体和范围**。人的身份靠认证体系换来的用户名+组，程序的身份靠 SA，授权逻辑完全一致。

## Secret 管理：从手工创建到外部密钥服务

**现状：值不进仓库 + 手工创建 Secret。** 仓库里只有引用（`existingSecret` / `envFrom.secretRef`），真实值由管理员部署时用 `kubectl create secret` 手工灌进去。数据量小的时候完全够用，规模一大问题就冒出来：

- **轮换靠人**：改一个数据库密码要在每个集群、每个 namespace 重复 create，容易漏
- **没有单一可信源**：多套环境各自一份，谁是最新说不清
- **K8s Secret 只是 base64 编码，不是加密**：etcd 没开静态加密时就是明文

### 几个组件分别是什么

| 组件 | 是什么 | 在链路里的角色 |
|---|---|---|
| **Vault** | 自建密钥管理系统：KV 存密钥、PKI 签证书、数据库/云账号动态凭证（按需签发短期租约）、加密即服务；自带 policy 策略、多种认证方式（K8s 认证用 SA token 换 Vault token）、审计日志 | 密钥的"源头"（自建） |
| **云厂商 KMS 凭据管家** | 阿里云 KMS 凭据管家、AWS Secrets Manager、Azure Key Vault、GCP Secret Manager 这类托管服务：存密钥/凭据、与云 IAM 打通、访问进云审计 | 密钥的"源头"（托管） |
| **ESO**（External Secrets Operator） | K8s Operator，提供两个 CRD：`SecretStore / ClusterSecretStore` 描述"怎么连外部密钥服务"（provider、地址、认证），`ExternalSecret` 描述"要哪些 key、同步成哪个 K8s Secret、多久刷新一次"；控制器定时拉取并写入普通 Secret | 同步器（对外部只读） |
| **Reloader** | 监听 Secret/ConfigMap 变更，给引用它的 Deployment 打注解触发滚动重启 | 让新值真正生效 |

### 云 IAM与 STS
```
主账号（云账号根身份，全权限，不直接给程序用）
  ├─ RAM 用户 ── 加入 ──→ RAM 用户组（组的策略，组内用户自动继承）
  │     └─ 自己的策略（用户级授权）
  ├─ 权限策略 Policy ── 绑定 ──→ 用户 / 用户组 / 角色
  └─ RAM 角色（虚拟身份，无固定密钥）
        ├─ 信任策略：允许谁来扮演
        └─ 权限策略：扮演后能对云资源做什么
              ▲
              │ STS AssumeRole 换临时凭证
        调用方（RAM 用户 / Pod 的 SA 经 OIDC）
```

云上的 KMS 凭据管家不是随便能读的，访问控制靠云厂商自己的 IAM 体系（阿里云叫 RAM），管的是"哪个云身份能对哪些云资源做什么操作"，和 K8s 的 RBAC 是两套互不相干的系统。

### Pod 怎么拿到云上的身份：有 OIDC 和无 OIDC

Pod 要读云上 KMS 凭据管家的密钥，得先有云身份。和 IAM、STS 的配合分两种做法。

**无 OIDC：IAM 发一把长期钥匙。** 在阿里云建一个 RAM 用户、绑好权限策略、生成 AccessKey，把 AK/SK 存进 K8s Secret 注入 Pod，Pod 直接拿它调云 API；也可以再用这把 AK 调 STS AssumeRole 换临时凭证，但源头还是长期 AK。IAM 认的是这个 RAM 用户，和 K8s 里的 SA、Pod 没有任何绑定——权限跟着钥匙走，集群里谁能读到这个 Secret 谁就有权限，轮换靠人

**有 OIDC：IAM 认 SA 的身份，STS 现发临时凭证。** 把集群 apiserver 的 OIDC issuer 登记进 IAM，再建一个 RAM 角色，信任策略里用 `oidc:sub` 把可扮演者锁到某个 namespace 的某个 SA（写法就是 RBAC 里的 `system:serviceaccount:<ns>:<sa>`）；K8s 侧给 SA 关联这个角色，Pod 拿 apiserver 签的 projected token 调 STS 的 AssumeRoleWithWebIdentity，换回一小时左右的临时 AK/SK/SecurityToken，SDK 自动续期。IAM 只管"哪个 SA 允许扮演哪个角色"，STS 负责把身份换成临时凭证，云上叫法不同（EKS 叫 IRSA、ACK 叫 RRSA），原理一样。

**好处**：集群里不存长期密钥，凭证泄露也会自动过期；轮换由 SDK 无感完成；权限绑到 SA，一个工作负载一个角色，能读 Secret 的 Pod 不会顺带拿到云权限；云上审计能追到具体 SA，和 K8s 侧对得上。一句话，无 OIDC 是发一把长期钥匙，有 OIDC 是让 Pod 拿身份去换临时票——和前面 Vault 用 SA token 换 Vault token 是同一个思路。

### 一条完整的链路

```text
Git 仓库（只有引用，没有值）
  ├─ ExternalSecret：要 vault 里 prod/db 的 password，同步成 Secret app-db-secret
  └─ ArgoCD 同步到集群
        ▼
ESO 控制器（对外部密钥服务只有只读权限：
  Vault 走 K8s Auth 用 SA token 换 token，云上走 IAM/IRSA）
  按 refreshInterval 定时拉取
        ▼
写入普通 K8s Secret（app-db-secret）
        ▼
业务 Pod：existingSecret / envFrom.secretRef 引用方式完全不变
        ▼
轮换：在 Vault / 凭据管家里改一次 → ESO 下次同步拿到新值
      → Reloader 发现 Secret 变了，滚动重启 Pod 让新值生效
```

### 配置长什么样

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: vault-backend
spec:
  provider:
    vault:
      server: https://vault.example.com:8200
      path: secret
      version: v2
      auth:
        kubernetes:
          mountPath: kubernetes
          role: eso-read
          serviceAccountRef:
            name: external-secrets
            namespace: external-secrets
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-db
  namespace: prod
spec:
  refreshInterval: 1h              # 多久同步一次
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: app-db-secret            # 同步出来的 K8s Secret 名
    creationPolicy: Owner
  data:
    - secretKey: password
      remoteRef:
        key: prod/db
        property: password
```

业务 chart 不用改：原来 `existingSecret: app-db-secret` 或 `envFrom.secretRef.name: app-db-secret`，ESO 同步出来的 Secret 名字对上就行。

### 这样做的好处

- **仓库里永远没有密钥值**：Git 只留引用路径，仓库泄露、PR 被翻都不泄密
- **单一可信源**：多集群、多环境都从同一个 Vault / KMS 拉，改一处全同步，不再手工复制
- **轮换与吊销集中**：密钥服务里改一次或禁用旧版本，所有集群按 refreshInterval 跟上；Vault 还能发短期动态凭证（数据库账号几小时过期），把长期静态密码干掉
- **权限与审计分离**：谁能读哪个 key 由 Vault policy / 云 IAM 控制，每次读取有审计日志；ESO 只需要只读权限，集群内角色再大也拿不到源头的值
- **K8s 侧无缝**：产物还是普通 Secret，现有 chart、RBAC、Pod 引用都不用动