---
title: eBPF
published: 2026-09-30T23:11:23+08:00
description: 学习eBPF的原理和在可观测性系统里面的应用 
image: './images/a33.jpg'
tags: [linux,可观测性系统]
category: '计算机技术'
draft: false
lang: '中文'
---


## eBPF介绍
- eBPF（extended Berkeley Packet Filter）一句话概括：**一个运行在内核里的虚拟机，让我们能把自己写的代码安全地送进内核态执行，而不需要修改内核源码，也不用加载危险的内核模块**。
- 它的前身是 1992 年的 BPF——一个用于 tcpdump 的高效报文过滤器。2014 年 Linux 3.18 引入 eBPF，把"过滤报文"扩展成了"通用的内核可编程接口"，从此内核多了一种官方认可的扩展方式。
- eBPF可以让我们都能够简单地在一定程度上对内核代码进行自定义修改，它把"修改内核"变成了"扩展内核"——扩展点是内核官方暴露的受控接口。**代码由开发者编写，安全性由 Verifier 保证，性能由 JIT 保证，生命周期由加载/卸载控制**。装完即用、卸载即走，内核不用重启；配合 CO-RE（一次编译、到处运行），内核升级后程序甚至不用重编。

### 在可观测性系统中的应用

可观测性最缺的不是存储和展示，而是**数据源**。而内核天然拥有最全的数据：所有系统调用、所有网络包、所有进程调度都要经过内核。eBPF 可以挂在 kprobe（动态探针,几乎 任何内核函数 的入口或返回处）、tracepoint（静态探针,内核开发者 主动预埋 在代码里的固定观测点）、XDP、TC 等钩子上，把这些数据"就地"采集起来。

典型应用：  
- **零侵入追踪**：`bpftrace` 一行命令观测任意内核函数，应用不用接任何 SDK；
```bash
# ①内存：统计各进程触发的 page fault 次数（定位内存抖动/swap 元凶）
#    Ctrl-C 退出时自动打印聚合结果；@ 开头的变量就是聚合 Map
bpftrace -e 'tracepoint:exceptions:page_fault_user { @[comm] = count(); }'

#  进程：追踪新进程的创建（排查"谁在频繁 fork/exec"）
bpftrace -e 'tracepoint:sched:sched_process_exec
    { printf("%s -> %s\n", comm, str(args->filename)); }'
```

#### 为什么 tcpdump 只能看到表层

tcpdump 的观测方式是"在协议栈的某个位置旁路复制一份报文"，它能回答"线上跑了什么字节"，回答不了"内核为什么这么处理这个包"：

- **看不到被提前丢弃的包**：XDP 层就丢掉（DDoS 清洗）、conntrack 表满被 netfilter 丢掉——这些包根本到不了 tcpdump 的抓包点，抓包里一片安静，但用户侧已经在超时。bpftrace 挂 `kfree_skb` tracepoint 就能直接看到"在哪个位置、因为什么原因丢"。
- **只有报文，没有内核上下文**：tcpdump 看得到五元组，看不到这个包属于哪个 socket、哪个 cgroup、哪个 Pod；eBPF 能顺着 `sk_buff` 取到 socket、netns、进程等关联信息。
- **加密后只剩密文**：抓 HTTPS 只能看到 TLS 记录，bpftrace 用 uprobe 挂在 `SSL_read` / `SSL_write` 上，就能在加密前拿到明文请求。
- **观测范围只有网络**：tcpdump 不看系统调用、线程调度、文件 IO；bpftrace 可以同时挂 sched、syscalls、vfs 等钩子，把一条请求从 socket 到磁盘串起来。

一句话：tcpdump 看的是**报文本身**（结果），bpftrace 看的是**内核处理报文的过程**（原因）。

## eBPF的实现细节

### 沙箱：为什么不会把内核搞挂

内核态代码出 bug 是全局 panic，所以 eBPF 的"可编程"必须用沙箱兜底，核心是三道关卡：

1. **Verifier（验证器）**：加载时把程序的所有指令分支模拟执行一遍，检查：不允许越界访问内存、不允许死循环、指针必须先验证再解引用、程序大小有上限。任何一条不满足，直接拒绝加载——这就是"一个有 bug 的 eBPF 程序最多加载失败，不会搞挂内核"的原因。
2. **JIT 编译器**：验证通过后，把字节码即时编译成本平台机器码，运行性能接近原生内核代码。
3. **受限运行时**：程序运行时不能直接访问内核内存，只能调用内核提供的白名单 helper 函数（如 `bpf_map_lookup_elem`、`bpf_probe_read_kernel`），要碰什么数据都要"报备"。

三道关卡合起来就是沙箱的本质：**能力受限、加载可验证、随时可卸载**。

### 全流程：从用户态到内核态再回来
1. **① 编译**：开发者用 C（或 Rust）写 eBPF 程序，`clang/llvm` 编译成 `bpf.o` 字节码；
2. **② 加载**：loader（libbpf、cilium-ebpf 等）通过 `bpf()` 系统调用把字节码送进内核——这是第一次用户态到内核态的穿越；
3. **③ 验证**：Verifier 做静态安全检查，不通过则拒绝；
4. **④ JIT 挂载**：验证通过后 JIT 编译成机器码，挂载到指定 Hook 点（kprobe、tracepoint、XDP 等）；
5. **⑤ 事件触发**：每次有事件命中钩子（某进程调用了 `execve`、某网卡收到包……），就在沙箱里执行一次；
6. **⑥ 写入**：执行过程中把数据写进 eBPF Map；
7. **⑦ 读取**：用户态采集程序从 Map 读走数据——这是数据从内核态回到用户态的第二次穿越，之后再加工输出给 OTel / Grafana。

注意"用户态→内核态→用户态"里的两次穿越是解耦的：加载时一次（`bpf()` 系统调用），运行后数据回流一次（Map）。eBPF 程序本身不会反向调用用户态，它只管把数据放进 Map，什么时候读、谁来读，由用户态决定。
**补充CO-RE**
- 在之前，不同内核版本里的结构体字段布局可能不一样——字段顺序变了、偏移量变了、甚至字段被删了或改名了。eBPF 程序编译时把字段偏移量硬编码进字节码，导致在另一个内核版本的eBPF程序会运行异常。
- 开启BTF后,内核编译时会生成一份记录了所有数据结构体的一些元信息的BTF数据,然后把该数据转成一个`vmlinux.h`c头文件
- 在编写eBPF程序时，包含上面那个头文件，程序编译后，字节码记录的是我要访问xxx字段,而不是硬编码的偏移量,libbpf就会读BTF,计算出该字段的真实偏移量,然后把字节码里的"字段名引用" 重定位 成"实际偏移量"，最后，送进内核。

### eBPFMap
内核态和用户态地址空间隔离，eBPF 程序又没有持久内存可用，Map 就是**两边共享数据的桥梁**，同时也是多个 eBPF 程序之间共享状态的手段。它本质上是内核提供的键值存储，通过 `bpf_map_lookup_elem` / `bpf_map_update_elem` / `bpf_map_delete_elem` 三个 helper 操作，内核态和用户态都能读写同一个 Map。

常用类型：

| 类型                            | 结构                 | 典型用途                                                     |
| ------------------------------- | -------------------- | ------------------------------------------------------------ |
| `BPF_MAP_TYPE_HASH`             | 哈希表               | 聚合统计：按 PID / 五元组聚合延迟、计数                      |
| `BPF_MAP_TYPE_ARRAY`            | 定长数组，key 是下标 | 每 CPU 编号的统计、全局配置                                  |
| `BPF_MAP_TYPE_RINGBUF`          | 环形缓冲区（5.8+）   | 事件流：每次触发产生的明细推给用户态，比 perf event 更省内存 |
| `BPF_MAP_TYPE_PERF_EVENT_ARRAY` | 环形缓冲区（老方案） | 同上，兼容老内核                                             |
| `BPF_MAP_TYPE_PERCPU_HASH`      | 每 CPU 一份副本      | 免锁的高频聚合                                               |
| `BPF_MAP_TYPE_LRU_HASH`         | 带淘汰的哈希         | 连接跟踪这类有上界的场景                                     |

由此衍生出两种数据回流模式：

- **聚合型**（Hash / Array）：eBPF 程序里直接累加，用户态定期读快照——适合**指标**；
- **事件型**（RingBuf / PerfEvent）：每个事件一条记录推给用户态——适合 **Trace / 日志明细**。

举个例子：统计每个进程的系统调用耗时。用一个 Hash Map，以 PID 为 key，value 存时间戳和累计耗时；kprobe 挂在系统调用入口记录时间，kretprobe 处计算差值累加写回。用户态程序每秒读一次 Map，就得到了"每进程系统调用耗时 Top N"——整个过程应用毫无感知。

### XDP
XDP（eXpress Data Path）是 **eBPF 的一个挂载点：网卡驱动收到包之后、进入内核协议栈之前(即分配协议栈的核心数据结构 skb 之前)**。这是内核里最早能碰到包的位置，所以性能天花板最高。

**从网络模型层级来看，XDP挂载点的位置属于数据链路层，此时以太网帧还没有被内核网络协议栈解析**

处理模型很简单：一个包到达，挂载到 XDP 的 eBPF 程序拿到"原始包帧头 + 少量元数据"，直接解析并决定去向，通过返回值告诉驱动：

| 返回码         | 动作                                                   |
| -------------- | ------------------------------------------------------ |
| `XDP_PASS`     | 放行，进入正常协议栈                                   |
| `XDP_DROP`     | 直接丢包——内核里最快的丢弃路径，DDoS 清洗的核心        |
| `XDP_TX`       | 从收到包的同一网卡原路发回                             |
| `XDP_REDIRECT` | 转给另一块网卡或另一个 CPU，配合 AF_XDP 还能直通用户态 |
#### TC（Traffic Control，流量控制）
```text
网卡收包
  ↓
XDP（驱动层，无 skb）
  ↓
协议栈入口
  ↓
TC ingress（收包方向）     ← eBPF 挂载点 ①
  ↓ 路由决策
- 不转发且不是本机：丢弃。 
- 不是本机且开启转发：走转发；  -> FORWARD（路由信息可以查找eBPF的哈希表，然后通过`bpf_redirect_peer`转发） -> TC egress（发包方向）      ← eBPF 挂载点 ②
- 目标 IP 是本机：走 `ip_local_deliver`；                                                                     ↓
                                                                                                          网卡发出
   ↓
iptables规则链条或者或者eBPF hash map
   ↓
传输层:建立TCP或者UDP连接
   ↓
用户进程系统调用，读取应用层信息。
```
只做“进门口”的粗过滤就用 XDP（最快），要做精细的策略判断或观测就用 TC（信息全）
- **TC ingress**： 此时数据包的以太网帧已经被解析，介于数据链路层和网络层之间，后续交给 L3 IP 路由。
- **TC egress**： 由于转发过程可能是走SNAT（DNAT）又或者是直接转发，前者需要改变网络层，后者不需要，所以这个挂载点的位置可能是处于网络层封装完成，以太网未封装完成或者是以太网以封装完成的阶段。

#### XDP eBPF的应用场景
| 场景         | 做法                                                                                                                  | 主要返回码                | 代表                 |
| ------------ | --------------------------------------------------------------------------------------------------------------------- | ------------------------- | -------------------- |
| DDoS 清洗    | 解析五元组比对黑名单，恶意包在协议栈之前就丢，比 iptables（要完整走一遍 netfilter hook 链和 conntrack）快一个数量级。 | `XDP_DROP`                | Cloudflare           |
| L4 负载均衡  | 按一致性哈希把包直接转发给后端机器，每秒处理上亿包                                                                    | `XDP_TX` / `XDP_REDIRECT` | Facebook Katran      |
| 高性能防火墙 | hash Map 存规则一次查表放行/丢弃，比 iptables 逐条匹配快得多                                                          | `XDP_PASS` / `XDP_DROP`   | 各类云厂商安全组     |
| 网络可观测   | 记录流量的五元组、字节数、放行/丢弃结果，生成服务间调用拓扑与策略审计                                                 | `XDP_PASS`（旁路记录）    | Cilium Hubble        |
| 超低延迟抓包 | 重定向到与用户态共享的内存环，应用绕过协议栈直接拿包                                                                  | `XDP_REDIRECT` + AF_XDP   | 高性能代理、流量录制 |

规律很明显：**"让大量包消失"（DDoS、防火墙）和"抢在所有人之前做观测"（拓扑、计时）**，都因为"离协议栈越早，能省的开销越多"而天然适合 XDP。

## eBPF+Falco实时监测K8s安全威胁
Falco 是 CNCF 的运行时威胁检测工具：以 eBPF 探针挂在系统调用层，把每个容器里"谁起了进程、读了什么文件、连了哪个 IP"实时抓出来，和规则库比对后告警。**数据在内核态采集，容器内的攻击者即使是 root 也看不见也绕不过它**——这是和"进容器查日志"这类传统手段的本质区别。
### 工作架构
```text
每个节点一个 Falco Pod（DaemonSet）
  ↓ eBPF 探针采集系统调用（execve、open、connect……）
  ↓ 规则引擎匹配（内置规则库 + 自定义规则）
  ↓ 命中 → 产出告警事件
  → stdout / 日志文件
  → Falcosidekick（事件转发器）→ 通知渠道 / 联动处置
```

### 规则示例：容器内起 shell
自己写的规则放到 values 的 `customRules` 里，格式四要素——`condition`（匹配条件）、`output`（告警内容和字段）、`priority`、`desc`：
```yaml
- rule: Terminal shell in container
  desc: 容器内起了交互式 shell，疑似入侵
  condition: spawned_process and container
             and proc.name in (bash, sh, zsh, ash)
  output: "容器内起 shell (pod=%k8s.pod.name ns=%k8s.ns.name
           image=%container.image.repository user=%user.name
           proc=%proc.name parent=%proc.pname cmdline=%proc.cmdline)"
  priority: WARNING
```
进任意容器执行 `bash`，立刻能看到告警：

```text
WARNING 容器内起 shell (pod=test-7f9c... ns=default image=nginx:latest
         user=root proc=bash parent=sh cmdline=bash)
```

### 配合 Argo Workflows 自动处置（删 Pod）
Falco 本身**只检测不阻断**，自动处置靠联动：Falcosidekick 把告警转发给 Argo Events，由 Sensor 触发一条 Argo Workflow 执行删除
```text
Falco 告警 → Falcosidekick（webhook）
           → Argo Events EventSource（接收）
           → Sensor 触发 Workflow：kubectl delete pod <恶意Pod>
           → Deployment 控制器自动拉起干净的 Pod（止血）
```
Falcosidekick 侧只需把 webhook 指向 Argo Events 的 EventSource：
```bash
helm install falcosidekick falcosecurity/falcosidekick -n falco \
  --set config.webhook.address=http://webhook-eventsource-svc.argo-events:12000/falco
```
> 实践要点：①自动删 Pod 是"止血"不是"治病"——如果镜像本身带毒，重建的 Pod 还是坏的，根治要回溯到镜像构建（这正是 CI 阶段镜像扫描的职责）。② 自动处置有误杀风险，建议先跑"只告警不处置"积累两周规则，确认误报率可接受后，再只对高置信度规则（如容器内起 shell、写 /etc/）开启自动删除。