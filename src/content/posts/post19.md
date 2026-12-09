---
title: 入门linux内核
published: 2026-09-18T20:11:23+08:00
description: 大致学习linux内核的一些功能，掌握常见的故障分析
image: './images/a19.avif'
tags: [linux]
category: '计算机技术'
draft: false
lang: '中文'
---


## 进程与调度
### 进程与线程
- **内核只有 task，不区分进程/线程**：它们的结构体是一样的，里面的PID字段就是每个task自己的ID，也就是线程id，tgid就是线程组ID，同一线程组的task里面的指针所指向的资源都是一样的。**所以说，进程只是一个逻辑上的集合，代表整个线程组，没有实体**（`top` 是按时进程汇总）
- **结构体层面**：`task_struct` 里挂着 `mm`（指向目前进程所拥有的虚拟空间地址）、`files`（fd 表）、`fs`（指向一个存放目前文件系统上下文，比如当前所在目录，的结构体）等。
- **fork和clone**: fork实际上就是克隆出一个只有一个线程的线程组（tgid等于pid）,克隆也采取`COW`，clone可以通过CLONE_THREAD 这个标志告诉内核：「新 task 加入调用者的线程组」。（除了这个标志，内核强制要求还需要其他标志，比如共享虚拟地址空间，信号处理表，fd表）
- **页内存转换相关**：地址空间由 `mm_struct` 里的页表（`pgd` 多级页表）把虚拟地址映射到物理页。**进程各有独立页表** → 进程切换要换页表基址，  
- **TLB （地址翻译缓存）被刷掉**，后续访问要重新走页表，开销大；**线程共享同一 `mm`** → 切换不换页表、TLB 不刷，开销小。这正是前面「切进程才切页表」的来由，也是线程比进程轻的核心原因。
### 上下文切换 
CPU 从当前 task 换到下一个 task 时，要**保存旧 task 的寄存器、栈指针**，再**恢复新 task 的**——这套现场保存/恢复就是切换开销，每秒切换次数体现在 `vmstat` 的 `cs` 指标上。  
- **两种切换代价不同**：**线程切换**共享同一 `mm`，只换寄存器/栈，不换页表、不刷 TLB，很轻；**进程切换**要换页表基址并刷 TLB，代价明显更高  
- **什么时候会切换**：时间片用完被抢占、等锁/IO 阻塞、中断打断。频繁阻塞/唤醒或线程数过多 → 切换风暴，`cs` 飙升、CPU `sy` 涨、实际干活时间变少。
- **排障信号**：`vmstat 1` 看 `cs` 是否异常高，然后配合其他命令定位是不是锁竞争或过多线程在抢 CPU。  

### 内核调度 
**调度策略（算法）**：Linux 把任务按调度类排出优先级梯队 `stop > deadline > rt > cfs > idle`，高类有可运行任务就抢占低类。普通进程走 CFS，实时/硬实时走 rt / deadline。
- **CFS（完全公平调度，普通进程）**：核心是「按 `vruntime`（虚拟运行时间）排序的红黑树」。每次都挑 vruntime 最小（即跑得最少）的 task 上 CPU，于是大家雨露均沾。真实运行时间会按权重换算成 vruntime——权重越大，同样真实时间 vruntime 涨得越慢，拿到的 CPU 越多。
- **rt（实时，SCHED_FIFO / RR）**：严格优先级（1–99），高优先级永远抢低优先级；该优先级进程一旦上cpu,不遵循时间片轮转，只有自己阻塞，或者被更高优先级进程抢走。才会停止占用cpu。优先级整体高于 CFS，一个失控 RT 任务会饿死普通服务。
- **nice 值（调 CFS 权重）**：`nice` 范围 -20（最优先）~ 19（最逊），默认 0。它不直接等于 CPU 份额，而是映射到 CFS 的**权重**：nice 越小权重越大，同样真实运行时间 vruntime 涨得越慢 → 抢到越多 CPU。`nice` / `renice` 命令调整；容器内还会被 cgroup `cpu.shares` 再限一层。
- **CPU 亲和度（任务绑核）**：默认调度器可在任意核间迁移 task，亲和度是给这份自由加约束——限定某 task 只能跑在哪些核。好处：长期待同一核，缓存/TLB 不被冲掉。  
- **NUMA** :非一致性内存访问。在多cpu插槽服务器里，内存不是一块共享池，而是分区的，每块内存就近挂在某颗cpu上。当一个task跑在一个cpu1上，但它的内存是在cpu0附近的内存上。这样task处理速度就会很慢。**补充**：我们自己用的笔记本，台式机虽然也是多核，但是是一个cpu插槽塞多个核，属于UMA。像那种多cpu插槽，每个插槽附近有一块对应内存，这种才叫NUMA节点,对于这种服务器，一个进程的运行和内存应该都在一个节点上。
```bash
#查看某一个进程允许运行的核
taskset -c -p <pid> 
```
### cgroup cpu配额
cgroup 把一组 task 圈成一个「组」，对这组整体设 CPU 使用上限（quota）或权重（shares）。**原理**：按固定周期（period，如 100ms）发放 CPU 时间额度（quota，如 50ms）；组内任务在周期内累计用光额度后就被**限流（throttle）**暂停，到下个周期才重新发放——所以即便宿主机还有空闲 CPU，该组也用不到更多，表现为「CPU 用不满却变慢」。  
容器内查看cpu配额：`cat /sys/fs/cgroup/cpu.max`输出50000 100000代表 100 毫秒一个周期，有50毫秒给该容器使用。  
宿主机起容器：docker run --cpus=0.5   给某容器50%额度

## 内存管理
### 虚拟内存
虚拟内存给每个进程一套独立、连续的「虚拟地址」,让程序以为自己独占整块连续的内存；实际访问时由 CPU 的 MMU（内存管理单元，负责将虚拟地址翻译为物理地址） + 页表把虚拟地址翻译成物理地址才真正读写 RAM。程序只跟虚拟地址打交道,永远不直接碰物理内存。  
#### 大页表和小页表
大页表可以有效提高TLB命中率，页表项也会少很多。但是细粒度不够，如果一个进程所需要的内存本身只要几MB，但是一个大页表中的一项可能就对应了500MB的物理内存，这样会浪费大量内存。并且大页要求大块连续物理内存,分配难。
小页表则相反，假设一个进程需要的内存为1GB，那么理论上要几万条 TLB 才装得下,必然频繁 TLB miss,每次 miss 都要走多级页表访存,性能掉。  
#### THP
THP是透明大页，平时还是普通 4KB 小页,内核后台线程扫着扫着,发现一段地址空间连续且空闲,就自动把它升级成 2MB 大页;应用该咋跑咋跑,白嫖了大页的 TLB/页表收益。    
**静态大页**：开机就预留一大块连续内存专供大页,应用得主动 mmap 去申请。好处是确定性强、绝不临时卡顿;坏处是死板——预留了不用就浪费,用超了就申请不到。  
**为什么数据库类应用常关THP**:  
- **写时复制（COW）放大**：数据库常 `fork()` 做快照/备份（Redis 的 RDB/AOF、MongoDB 后台刷盘、PostgreSQL 大量 fork。`fork` 用 COW——父子共享物理页，谁写才复制。小页（4KB）下改 1 字节只复制那一个 4KB 页；大页（2MB）下改 1 字节，**整个 2MB 物理页都得复制一份** → 快照期间内存可能瞬间翻倍、CPU 尖峰、延迟抖动，对追求稳定 p99 的数据库是灾难。  
- **正确姿势**：关 `THP=never`，但可用**静态大页 hugetlbfs** 给共享内存区——静态大页是预留好的、不被后台回收/合并/拆分，确定性强。所以 Oracle/PostgreSQL 推荐静态大页，Redis/MongoDB 直接关 THP 用普通小页。  
#### 缺页中断
程序访问虚拟地址，但是对应的物理页面没有在内存中，需要从磁盘读取，这个过程称为缺页中断。
### 排障场景
**当机器卡，但内存看着还有一些空闲内存时**：  
`free -h`查看时free这一行显示的内存是完全没被用的内存，但linux其实默认会尽可能使用你的空闲内存作为缓存，所以有的时候哪怕机器开的进程很少，但是free依旧不高。反过来，你看到机器的free还有那么一点，认为内存没问题也是错误的。而available这行才是真正应该看的，因为它把可回收的页缓存也算进去了。  
`vmstat 1` 看si和so指标，si是每秒从交换区读回内存的页数，so是每秒换出到交换区的页数。若长期大于0或者偏高，那么系统就会卡，因为进程访问的内存其实在磁盘和内存之间来回倒腾,每次都是主要缺页+磁盘 I/O,延迟爆表。看bi/bo指标，它们代表读盘和写盘的次数。


## 网络协议栈
### socket 对象
- **不只是缓冲区**：socket 是内核里的一个完整对象——`struct socket` 加上协议相关的 `struct sock`，绑着 fd、五元组、连接状态、收发队列、socket 选项、等待队列和错误状态；发送/接收缓冲只是其中两个队列字段。
- **生命周期与 orphan**：`close()` 只减引用计数，若内核还在收尾（未发完的数据、被其他结构引用），socket 会进入 orphan 状态继续存活。`ss -s` 看 orphan 数量，`/proc/net/sockstat` 看各协议的 socket 数和内存占用；orphan 堆积会报 `Out of socket memory`，表现为**建不了新连接，但 free 看着还有内存**。
- **内存记账**：单个 socket 用 `ss -m` 看 skmem（接收/发送队列各占多少），全局受 `tcp_mem` 三档水位控制（低于 low 正常、到 pressure 开始回收、超过 high 丢包），`tcp_rmem`/`tcp_wmem` 管单个连接的默认值与上下限。回答"内存去哪了""send 为什么阻塞"都看这里。
- **常用选项**：
  - `SO_REUSEADDR`：TIME_WAIT 期间还能重新 bind 同一地址，服务重启不报 `address already in use`；
  - `SO_REUSEPORT`：多个进程各自 listen 同一端口，内核按四元组哈希分流，Nginx/Envoy 多 worker 的基础；
  - `TCP_NODELAY`：关掉 Nagle，避免小包 + 延迟 ACK 拼出来的 40ms 延迟；
  - `SO_KEEPALIVE`：开启内核保活探测，周期由 `tcp_keepalive_time/intvl/probes` 决定。
- **Unix domain socket**：本机进程间通信，不经过 TCP/IP 协议栈，kubelet ↔ containerd、Docker daemon、systemd 全走它，比 loopback TCP 少一层协议处理。
- **UDP 的差异**：无连接、无重传、无流控，接收缓冲满了直接丢，`netstat -su` 的 `RcvbufErrors`/`SndbufErrors` 就是它；没有 TIME_WAIT 和 TCP 那套状态机。
### socket 缓冲
- **sk_buff**：内核里每个数据包的结构体，从应用到网卡整条路径上只被传递、就地加/剥协议头（不每层拷贝），省内存拷贝。
- **发送缓冲 wmem**：`send()` 把数据放进发送缓冲（内核内存）→ TCP 负责分段/重传/拥塞控制再发网卡；缓冲满（对端 ACK 慢/拥塞）→ `send()` 阻塞或返回 EAGAIN。
- **接收缓冲 rmem**：收包进接收缓冲 → app `recv()` 读走；缓冲满（app 读慢）→ TCP 通告窗口缩到 0（零窗口）→ 对端降速。TCP 接收窗口直接来自接收缓冲剩余空间。
- **netdev_max_backlog**：网卡收包走硬中断→软中断 NET_RX，软中断处理不过来时包先进每 CPU 积压队列（默认 1000），满了丢包→重传。高 PPS 场景可调大或上 RPS/RFS。
- **坑**：缓冲过大→bufferbloat 延迟暴涨；BDP 大的长肥链路缓冲不够→吞吐上不去；零窗口→对端被掐；backlog 溢出→丢包。查 `ss -m`(缓冲占用)。
### TCP 状态机   
- **TIME_WAIT（2MSL）**：主动关闭方最后发 ACK 后进入，等 2 倍报文最大生存时间（默认 60s）才释放，确保最后 ACK 到达、旧报文消亡。危害：高并发短连接（压测、微服务互调）堆积大量 TIME_WAIT
- **CLOSE_WAIT（连接泄漏关键）**：被动关闭方收到对端 FIN、自己还没发 FIN 时处于此态，卡着说明本端应用没调 `close()`（代码 bug / 连接池没释放）。CLOSE_WAIT 一直涨=连接泄漏，最终 fd 耗尽。
- 补充：**SYN_RECV** 半连接多→可能 SYN flood；**ESTABLISHED** 异常多→连接没及时释放。
### TCP 重传、拥塞与 keepalive
- **cwnd 与 rwnd**：rwnd 是接收方通告的"我还能收多少"（流控，防接收方被淹）；cwnd 是发送方维护的"网络还能塞多少"（拥塞控制，防网络被淹）。实际可发窗口 = `min(cwnd, rwnd)`，前面只讲了 rwnd 这一半。
- **重传**：RTO 超时重传、收到 3 个重复 ACK 触发快速重传、SACK 告诉对端缺了哪段避免全量重传。偶发超时先看 `nstat -az | grep -i retrans` 的重传率，再用 `ss -ti` 看单条连接的 rtt、cwnd、retrans。
- **拥塞算法**：默认 CUBIC；高丢包、长肥链路可以评估 BBR，通过 `net.ipv4.tcp_congestion_control` 切换。
- **keepalive 与中间设备**：内核 keepalive 默认 7200s 才发第一个探测，管不了分钟级故障，真正保活靠应用层心跳。链路中间有 LB/NAT 时，空闲连接会被中间设备按自己的 idle timeout 静默清掉，两端却都以为连接还在——表现为**偶发 connection reset / 请求超时**。对策：心跳间隔小于中间设备超时，或调小 `tcp_keepalive_time/intvl/probes`。
- **端口耗尽**：主动发起连接要占一个临时端口（`ip_local_port_range`，常见 32768~60999），断开的连接还会被 TIME_WAIT 占 60s。短连接风暴先看 `ss -s` 的 timewait 数，别上来就调 `tcp_tw_reuse`：它只对主动连接方有效、依赖 timestamps；`tcp_tw_recycle` 已在内核 4.12 删除。
### backlog
- **两个队列**：服务端 `listen()` 后内核为监听 socket 维护两个队列——**半连接队列**（收到 SYN、三次握手未完成，大小由 `tcp_max_syn_backlog` 控制）和**全连接队列**（握手完成、等应用 `accept()` 取走，大小 = min(应用传的 backlog, `net.core.somaxconn`)。
- **溢出后果**：全连接队列满时新完成的握手连接被丢弃（`tcp_abort_on_overflow=0` 默认静默丢，客户端重传 SYN；=1 则直接 RST）→ 业务表现为**连接偶发超时/失败，但 CPU 内存都正常**，根因往往是应用 accept 慢（卡慢查询、GC、事件循环阻塞）。
- **半连接队列**：被 SYN flood 塞满 → 后续 SYN 全丢；内核靠 `tcp_syncookies=1` 应对：不进队列、用带cookie的 SYN-ACK 直接应答。
- **排查**：`ss -lnt` 看 Recv-Q（当前全连接队列堆积数）/Send-Q（队列上限），Recv-Q 持续 >0 就是 accept 跟不上，调大 somaxconn/应用 backlog 治标，优化应用 accept 治本。
### 收包路径与丢包观测
一个包从网卡到应用要经过多个环节，任何一环处理不过来就丢在那里：
```text
网卡收包 → 硬中断 → 软中断 / NAPI → 协议栈 → socket 接收队列 → recv()
                          │               │             │
                          └ budget 耗尽   └ backlog 满  └ rmem 满
```
- **多队列与分流**：网卡多队列（RSS）按哈希把包分到不同 CPU；RPS 用软件模拟多队列，让单队列网卡也能多核处理；RFS 让包落到应用所在 CPU。中断/软中断都压在单核时，`ksoftirqd` 会先把一个核打满。
- **先看计数器，再调参数**：
  - `/proc/net/softnet_stat`：第二列是 backlog 丢弃（`netdev_max_backlog` 溢出），第三列 `time_squeeze` 是软中断达到预算上限、没处理完的次数；
  - `nstat -az` / `netstat -s`：`TCPBacklogDrop`（socket 接收队列满丢包）、`ListenOverflows` / `ListenDrops`（accept 队列满）、`TCPRetransSegs`（重传）、`RcvbufErrors`（UDP 接收缓冲满）；
  - `ss -lnt` 看 accept 队列堆积，`ss -m` 看单个 socket 队列占用。
- **定位顺序**：先确认哪个计数在涨，再决定是调 backlog / somaxconn / socket 缓冲，还是回去优化应用 accept、read 的速度。调内核参数永远只能治标。
### conntrack
- **是什么**：内核 netfilter 的**连接追踪表**——每条经过本机的连接（TCP/UDP/ICMP 都算）记一条表项，记录"这条连接的两个方向各自长什么样"。**它本身不做任何转发，只是登记处**；NAT、iptables 有状态匹配、K8s Service 转发全依赖它。
- **表项记什么**：每条 = 一个"连接五元组 + 状态 + NAT 映射"。例：
  ```text
  tcp 6 431999 ESTABLISHED src=10.244.1.2 dst=10.96.0.10 sport=51000 dport=80
      src=172.17.0.3 dst=10.244.1.2 sport=8080 dport=51000
  # 第一行：请求方向（谁访问谁）；第二行：回程期望的方向；431999 是该条目的剩余存活秒数
  ```
- **它解决的问题**：
  1. **NAT 记账**：DNAT/SNAT 改了地址，内核得记住"改前什么样"，回程包才能改回去（K8s 里 Pod 回包能把源 IP 从 Pod IP 还原成 ClusterIP，全靠这条映射）
  2. **有状态匹配**：`iptables -A INPUT -m conntrack --ctstate ESTABLISHED -j ACCEPT` 一条规则放行所有已有连接的回包——不用为回程写第二份规则，防火墙规则量减半
- **坑**：表容量 `nf_conntrack_max` 有限（默认按内存估算，如 262144），**每条连接占一条、正常挥手断开会等待`TIME_WAIT`后才释放**——established 超时默认竟长达 5 天，高并发短连接场景下表会被撑满；表满后**新连接直接丢**（dmesg 报 `table full, dropping packet`）→ 新建连接失败/偶发超时。SNAT 网关、K8s 节点（Service 转发每条连接都进表）最易翻车。排查：`conntrack -C` 对比 count 和 max；解法：调大 `nf_conntrack_max`、调低 established 超时    
**排障场景**
- 偶发超时 → 先看重传率（`nstat`），再看 backlog 溢出。  
- 偶发丢包 → `nstat` / `softnet_stat` 定位丢在 backlog、accept 队列还是 socket 缓冲。  
- 大量 TIME_WAIT → 短连接风暴，先查端口耗尽，再考虑长连接/端口范围。  
- 新连接失败 → 先排除 conntrack 表满，再看 orphan socket 与 `tcp_mem` 水位。  
- 连接偶发 reset → 查 keepalive 与中间 LB/NAT 的 idle timeout 是否匹配。  

## 系统调用与态切换
**核心概念**
`用户态/内核态`：read/write/epoll 触发陷入，切换有开销。  
`调用开销`：高频小调用会放大 CPU sy。  
`epoll`：高并发服务器基石，水平/边缘触发。  

### I/O 多路复用与 epoll
- **先破除误解：多路复用 ≠ 多线程/多进程（一个连接一个线程）**。它是**一个线程同时监视大量 fd**，内核只告诉它"哪些就绪"，它只处理就绪的那批——所以少量线程就能扛上万连接，网关的并发上限从来不等于线程数（这就是 C10K 的标准答案）。
- **epoll 是 Linux 的实现**，同类还有 select/poll——解决同一个问题，差别在效率。
- **select/poll 的痛点（O(n)）**：每次调用都要把**全量 fd 集合从用户态拷进内核**，内核**线性遍历**所有 fd 查谁就绪，返回后应用还得再遍历一遍找出是哪个；fd 到几千条就是纯无用功，select 还有 `FD_SETSIZE=1024` 的硬上限。
- **epoll 的三步**：
  - `epoll_create`：内核里建一个 eventpoll 对象（一张监视名单）
  - `epoll_ctl(ADD/MOD/DEL)`：fd 只注册一次、常驻内核，**后续调用不用重传**
  - `epoll_wait`：只返回**就绪链表**里的 fd，复杂度 O(就绪数)，与总连接数无关
  - 底层是**事件驱动**：fd 挂进内核等待队列，数据到达时协议栈回调直接把它塞进就绪链表并唤醒 `epoll_wait`——不是应用在轮询
- **LT 与 ET（一句话区分）**：
  - **水平触发 LT（默认）**：缓冲区还有数据就一直通知——"还有就提醒"
  - **边缘触发 ET（`EPOLLET`）**：只在状态变化那一刻通知一次——"变了才提醒"，必须循环 read 到 `EAGAIN` 读干净，漏读就再也不会通知
  - 取舍：LT 安全省心；ET 少唤醒、性能略高，但写错就是"连接假死"这类隐性 bug

**举例：Envoy 就是这个模型**——每个 worker 线程一个事件循环（libevent 封装的 epoll），一个线程管几千连接，`--concurrency` 配的是**核数**而不是连接数：

```text
accept 新连接 → epoll_ctl(ADD, fd, EPOLLIN) 挂进事件循环
数据到达     → 协议栈回调 → fd 进就绪链表 → epoll_wait 返回
worker 处理  → 读请求 → filter 链（路由 / 限流 / mTLS）→ 转发上游
```

**epoll 排障信号**
- 连接数上万但 CPU 不高 → 正常：空闲连接躺在 epoll 里不耗 CPU，真正吃资源的是**活跃连接数**和**事件频率**。
- fd 逼近上限（`ls /proc/<pid>/fd | wc -l` 对比 `ulimit -n`）→ 调 `nofile`，否则 `accept` 直接失败，表现为新连接进不来。
- **单核 100%、其他核空闲** + 延迟抖动 → 事件循环被慢回调阻塞（一个连接的慢处理卡住整条 loop），这也是 Envoy 强调 filter 里不能做阻塞操作的原因。
- ET 模式漏读 → 连接假死：TCP 还是 ESTABLISHED 但请求无响应，抓包能看到对端已发数据、本端不回 ACK。

**排障场景**
- sy 高 → perf top 看内核热点，strace -c 统计调用次数。  
- 上下文切换风暴 → 线程数过多或锁竞争。  

## eBpf
后续单独一章