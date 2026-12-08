---
title: 虚拟化技术和镜像
published: 2026-08-06T20:00:21+08:00
description: 初步学习虚拟化技术和镜像相关知识
image: './images/a12.avif'
tags: [镜像，容器]
category: '计算机技术'
draft: false
lang: '中文'
---


## 前置
### 名称空间
内核级资源视图隔离机制，让一组进程「看到」不同的全局资源。类型：`mnt` `net` `pid` `uts` `ipc` `user` `cgroup` `time`。通过 `unshare()` / 容器运行时创建，用 `lsns` 或 `/proc/<pid>/ns/` 查看，以 inode 编号标识，**编号相同即同一命名空间**。决定「进程能看到什么资源」。

### 会话
UNIX 进程关系 / 作业控制机制。一个会话 = 一组进程组，由会话首领经 `setsid()` 创建。典型场景：终端登录、`tmux`、守护进程脱离终端。用 `ps -o sid` 查看。决定「进程在作业控制上归谁管」，与资源视图隔离无关。
> 两者正交：命名空间管「资源视图」，会话管「进程从属」，可叠加但互不相等。

### cgroup
#### 补充
**硬件中断**:  
由 CPU 外部设备通过中断线主动通知，异步、不可预期。中断处理分两步：上半部（top half）只做紧急简短的收尾，耗时的剩余工作推迟执行。
- **网卡中断**：网卡收到数据包后触发中断，CPU 暂停当前任务，把数据从网卡缓冲区拷入内核交给协议栈处理（中断处理完成后用软中断继续）。
- **时钟中断**：定时器周期性触发（Linux 默认 1000 次/秒），是进程调度的基础，负责时间片轮转、系统时间统计、超时与睡眠唤醒。
**软中断**：  
- 内核把硬件中断中耗时的剩余处理延迟到软中断（softirq）执行，保证硬中断快速返回。典型：网络收包后的协议栈处理、时钟中断后的调度统计。
- 意义：硬件中断对cpu占有的优先级最高，硬件中断过程，其他中断进不来，例如网卡又来包了，时钟中断又来了，如果硬中断时间过长，会导致丢包，系统时间紊乱和系统调度异常。而软中断的优先级低于硬中断，但高于用户进程。例如用户正在玩怪猎，后台百度网盘正在下载小电影（ 网卡持续收包），游戏画面可能会有些许掉帧，卡顿，但是下载速度几乎不受影响。
**软件中断**
程序通过特殊指令（`syscall` / `int 0x80`）主动陷入内核，同步、可控。典型：系统调用（`read`、`write`）、异常（缺页、除零）。

#### cpu cgroup
**定义**：  
cpu cgroup顾名思义就是限制进程对cpu的使用（硬件中断和软件中断的时间不计入cpu usage），属于cgroup的一个子系统
......   
**cgroup详情将会放在后面写k8s或者docker深入的文章里面**

## 虚拟化技术简要介绍
- **定义**：虚拟化是在硬件与操作系统之间（或之上）加一层抽象，把一台物理机的计算/存储/网络资源切分、模拟成多台逻辑上独立的「机器」，让多个隔离的环境能共用同一套物理资源。
- **两种部署形态对比**：
  | 维度       | 虚拟机（VM）                   | 容器（Docker 等）                          |
  | ---------- | ------------------------------ | ------------------------------------------ |
  | 隔离单位   | 完整操作系统                   | 进程级隔离                                 |
  | 需要的内核 | **各自带一个完整内核**         | **共享宿主机内核**，只需自己的文件系统     |
  | 需要的内容 | 内核 + 完整文件系统 + 硬件模拟 | 仅文件系统（应用 + 依赖）                  |
  | 启动速度   | 慢（分钟级，要 boot 内核）     | 快（秒级，直接跑进程）                     |
  | 体积       | 大（GB 级）                    | 小（MB~百 MB 级）                          |
  | 隔离强度   | 强（内核级隔离）               | 较弱（共享内核，靠 namespace/cgroup 隔离） |
- **Hypervisor（虚拟机监控器）**：负责创建和管理虚拟机的那层软件，分两类：
  - **Type 1（裸金属 / 原生）**：直接跑在物理硬件上，不依赖宿主 OS。性能好、接近原生，常用于生产服务器。
  - **Type 2（宿主型）**：跑在现有操作系统之上，由宿主 OS 调度硬件。易用、适合桌面开发测试。例：VirtualBox、VMware Workstation。
  > KVM 关键点：它以内核模块形式存在，利用 CPU 的硬件虚拟化扩展让 Guest 指令近乎原生执行；用户态用 QEMU 模拟网卡/磁盘等设备，二者配合才是完整 VM 方案。
- **容器为什么不需要 Hypervisor**：容器不虚拟硬件、不跑独立内核，而是用宿主内核的 **namespace**（隔离视图：PID/网络/挂载等）和 **cgroup**（限制 CPU/内存等资源）把进程圈起来，所以比 VM 少了一层内核与硬件模拟的开销
**下面是一段c语言开发的容器引擎demo**
```c
#define _GNU_SOURCE 
#include <sys/types.h>
#include <sys/wait.h>
#include <stdio.h>
#include <sched.h>
#include <signal.h>
#include <unistd.h>
#include <sys/mount.h>
 
// 定义一个给 clone 用的栈，栈大小1M 
#define STACK_SIZE (1024 * 1024) 
static char container_stack[STACK_SIZE];
 
char* const container_args[] = {
    "/bin/bash",
    NULL
};
 
int container_main(void* arg) 
{ 
    printf("Container [%d] - inside the container!\n", getpid()); 
    sethostname("container",10); 
    //本demo实验在linux虚拟机的命令行执行，rootfs文件夹在/根文件夹下面，需要自己手动将根文件下面的重要文件复制到rootfs文件夹下面。
    //rootfs就作为容器内部的根文件。
    if (chdir("./rootfs")!=0 || chroot("./")!=0){
      perror("chdir/chroot");
    }
    //下面是导入虚拟文件系统，这里只举例一个，其他省略。
    if(mount("proc", "rootfs/proc", "proc", 0, NULL))!=0{
      perror("mount proc");
    }
    //......

    //模仿docker的从外向容器内mount相关的配置文件（因为这些配置经常变动，所以单独挂载）
    //conf文件所在目录和rootfs同级
    //这里也只是举例其中一个挂载
    if(mount("conf/resolv.conf","rootfs/etc/resolv.conf","none",MS_BIND,NULL)!=0){
      perror("mount resolv.conf");
    }
    //......
    //container_args[0]作为容器内的一号进程，也就是/bin/bash,它是shell解释器，支持交互模式的命令行界面
    execv(container_args[0], container_args); 
    printf("Something's wrong!\n"); 
    return 1; 
} 
 
int main() 
{ 
    printf("Parent [%d] - start a container!\n", getpid()); 
    /* 启用Mount Namespace - 增加CLONE_NEWNS参数 */ 
    //因为栈向下生长，所以传 container_stack+STACK_SIZE，另外堆向上生长
    //clone(container_main,...)就是创建一个新进程(子进程)，也就是容器内部的第一个进程。
    int container_pid = clone(container_main, container_stack+STACK_SIZE,  
            CLONE_NEWUTS | CLONE_NEWIPC | CLONE_NEWPID | CLONE_NEWNS | SIGCHLD, NULL); 
    waitpid(container_pid, NULL, 0); 
    printf("Parent - container stopped!\n"); 
    return 0; 
    //CLONE_NEWUTS：独立主机名（所以里面 sethostname 不影响宿主机）
    //CLONE_NEWIPC：独立进程间通信通道,保证容器内进程不能和容器外进程通信
    //CLONE_NEWPID：独立 PID 编号（里面从 1 开始数）
    //CLONE_NEWNS：独立挂载点（里面挂 /proc 不影响外面）
    //SIGCHLD：子进程退出时给父进程发 SIGCHLD 信号（当子进程状态变化了，自动通知父进程）
} 
```

## 联合挂载文件系统
- **概念**：联合挂载把多个目录（层）**叠加挂载**到同一个挂载点，上层覆盖下层同名文件，读取时看到的是合并后的统一视图。Docker 镜像/容器正是靠它实现「只读层复用 + 可写层独立」。
- **OverlayFS**：Linux 原生联合文件系统，核心由四部分组成：
  - `lowerdir`：只读的下层文件（可多个，镜像的各层）；
  - `upperdir`：可读写的上层（容器运行时的修改）；
  - `workdir`：内部暂存目录（供写时复制用，用户不可见）；
  - `merged`：最终呈现给用户的统一挂载视图。
  ```bash
  mount -t overlay overlay \
    -o lowerdir=/l1:/l2,upperdir=/upper,workdir=/work \
    /merged
  ```

### 挂载位置：层目录在宿主机，容器根就是 merged

先纠正一个常见误解：**overlay 不是「把宿主机目录挂进容器」**。`lowerdir` / `upperdir` / `workdir` / `merged` 四个路径**全部是宿主机路径**，`mount -t overlay` 的合并动作发生在**宿主机**上；容器的根目录只是**直接站在这个 merged 挂载点里**——runc 挂完之后 `pivot_root`（系统调用，切换整个 mount namespace 的根挂载点） 到 merged，容器的 `/` 就是它。

```text
宿主机磁盘
├── lower1 ... lowerN   只读层目录（镜像各层，多容器共享）
├── upper               可写目录（本容器独有，修改全落这里）
├── work                内部暂存（内核用，别看别动）
└── merged              ← overlay 挂载点（宿主机上的一个真实路径）
      └─ 容器的 /  ──────┘   pivot_root 到这里的视图
```

同一份数据，三个视角：

| 视角 | 路径 |
| --- | --- |
| 容器内看到的 | `/app/config.yaml`（merged 的合并视图） |
| 宿主机 merged 下 | `/var/lib/docker/overlay2/<id>/merged/app/config.yaml` |
| 真正落盘的位置 | 改过的文件在 `.../<id>/diff/app/config.yaml`；没改过的还在镜像层 `.../<layerid>/diff/` 下 |

- **Overlay2（Docker 默认存储驱动）的层级结构**：相比早期 `overlay`（只支持单层 lower），`overlay2` 支持**多层 lowerdir 串联**，更贴合镜像「一层层叠出来」的模型：
  - 镜像层：都是只读 `lowerdir`，按从底到顶顺序 `lower1:lower2:...:lowerN` （导出的新镜像中原来的upperdir会成为lowerdir中的一个放在顶部）串联；
  - 容器层：在最上面加一个可读写 `upperdir`；
  - 修改文件时触发 **CoW（写时复制）**：先把 lower 里的文件复制到 upper，再改 upper 的副本，原只读层不受影响；
  - 删除文件时：`upperdir` 里建一个 `whiteout`（白障文件）遮盖下层同名文件，而非真删底层。
  ```
  视图(merged)
    └─ upperdir(容器可写层, 改动落这里)
       └─ lowerN (镜像层 N, 只读)
          └─ ...
             └─ lower1 (基础镜像层, 只读)
  ```
- **使用原理小结**：
  - **复用**：多个容器可共享同一批只读镜像层，只在最上层各带一个可写层，极大省磁盘与启动时间；
  - **隔离**：每个容器的 `upperdir` 相互独立，互不干扰；
  - **高效**：CoW 保证只读层零拷贝复用，直到真正修改才复制，避免整层复制的开销。
  > 一句话：Overlay2 把「多个只读镜像层 + 一个可写容器层」联合成统一视图，靠 CoW 和白障实现高效复用与隔离——这正是 Docker 镜像轻量、启动飞快的根本原因之一。

### overlayfs 与 fuse-overlayfs 的区别

**两者是同一套模型的两种实现**，不是两种模型：lower / upper / work / merged 四要素、CoW、白障全都一样，唯一区别是「合并」这个动作在内核态还是用户态执行。

| 对比维度 | overlayfs（内核） | fuse-overlayfs（用户态） |
| --- | --- | --- |
| 谁做合并 | 内核 overlay 模块，直接操作目录 | 用户态 `fuse-overlayfs` 进程，经 `/dev/fuse` 冒充一个文件系统 |
| 挂载点类型 | `overlay` | `fuse.fuse-overlayfs` |
| 前提 | 需要 `CAP_SYS_ADMIN` 才能挂载 | 只要能读写 `/dev/fuse`，**不需要特权** |
| 典型场景 | 常规 `docker build`、containerd snapshotter | **rootless buildkit** / podman、无特权 CI |
| 数据落点 | upperdir 是宿主机上的真实目录，可直接 `ls` | 同样是buildkit snapshotter管理的 upperdir，数据不会丢 |
| 性能 | 快，只走内核 | 每次 IO 多一次内核↔用户态切换，明显更慢 |

**正常内核 overlay（原生 overlay）IO 链路：**    
> 容器进程 → 内核 VFS → 内核 overlay 模块 → 直接读写宿主机上 upper/lower 文件  
   
**fuse-overlayfs 的 IO 链路：**  
容器进程发起 write/read → 内核 VFS → FUSE 内核驱动  
→ 把 IO 请求打包，通过 /dev/fuse 发给用户态 fuse-overlayfs 进程（上下文切换：内核→用户态）   
→ fuse-overlayfs 收到请求，去 open/read/write 宿主机上 upperdir 里的真实文件  
→ 结果再通过 /dev/fuse 传回内核（上下文切换：用户态→内核）  
→ 内核返回给容器进程  

## 数据卷挂载和docker commit
### 数据卷挂载
容器启动后产生的新数据写在 Overlay2 的 `UpperDir`（可写层），该层随容器销毁而被清除。为持久化关键数据，需把宿主机目录（或 Docker 管理卷）关联到容器内的某个路径——容器向该路径写入的数据**直接落到宿主机**，容器删除后数据依然保留。    
**Bind Mount（宿主机目录映射）**：`-v /宿主机目录:/容器内目录`，两边共享同一存储空间。容器内对该目录的读写直接作用于宿主机目录，容器销毁后宿主机目录及数据仍在，重启容器重新关联即可恢复。
> 背景补充：Docker 诞生早于 Kubernetes，自带完备的挂载卷能力；但 K8S 作为容器编排平台提供了重叠的存储管理模块，生产中多以 K8S 方式管理存储，Docker 原生挂载卷操作了解即可，基础命令仍需掌握。
```bash
docker run -p 8888:80 -d -v /test:/aaa --name test centos:7 tail -f /dev/null
```
### docker commit
`docker commit` 将**正在运行的容器整个 rootfs**（初始镜像的 `LowerDir` + 修改后的 `UpperDir`）导出为一个新镜像，用于把"装好软件/改好配置"的容器固化成定制镜像。
它与数据卷挂载的目的不同：  
- **docker commit**：导出整个文件系统状态，包含不必要的初始镜像内容，无法只保存部分关键数据。
- **数据卷挂载**：仅针对 `UpperDir` 中的部分关键数据做持久化，不导出整体文件系统。
因此，commit 适合"定制镜像"，挂载卷适合"持久化数据"，二者不可互相替代。更高效的定制镜像方式是用 **Dockerfile** 编写构建流程，而非手动 commit 这种"笨方法"（下载基础镜像 → 安装修改 → commit）

## 镜像与容器：镜像里到底有什么

### 镜像的四个组成部分

**一个镜像不是一个大文件，而是一组按内容寻址的blob + 两个 JSON**：

| 组成 | 内容 | 作用 |
| --- | --- | --- |
| layer（层） | 每层一个 tar（通常 gzip/zstd 压缩），保存**相对上一层**的文件增删改（删除用 whiteout 记录） | 真正承载文件系统 |
| image config | JSON：`Env` / `Cmd` / `Entrypoint` / `WorkingDir` / `ExposedPorts` / `User` / `Labels`，以及 `rootfs.diff_ids`（每层**未压缩**内容的 sha256，用于解压后校验） | 定义容器怎么启动 |
| manifest | JSON：一个 config descriptor + layers 数组，每项含 `mediaType` / `digest` / `size` | 把 config 和各层绑成一个镜像 |
| index（manifest list） | JSON：若干 manifest descriptor，每个带 `platform`（os / architecture / variant） | 多架构入口 |

关键点：**layer 是差量，不是全量快照**。`FROM ubuntu` 那层是 ubuntu 的全套文件，后面 `apt install nginx` 那层只有新增和改动的文件。`docker history` 看到的每一行就是一层，层越多、层内文件越大，镜像越大。

**多架构是怎么工作的**：`nginx:latest` 在 registry 里其实是一个 index，分别指向 amd64、arm64 等平台的 manifest。x86 节点和 M 系列 Mac 拉到的是不同的 manifest，但 tag 一样——这就是 `--platform` 参数会影响拉取结果的原因。

### tag、ref、digest、annotation

结论先行：**镜像的可信身份锚点是 digest，不是 tag。**

| 概念 | 例子 | 本质 | 可变性 |
| --- | --- | --- | --- |
| tag | `nginx:1.27` | registry 里人类可读的名字 | **可变**，可被重新 push 覆盖 |
| digest | `sha256:9b2f...` | 内容的 sha256 摘要（一般指 manifest digest） | 不可变，内容变则值变 |
| ref | `harbor.corp.local/library/nginx:1.27@sha256:9b2f...` | 完整拉取地址：registry + repository + tag/digest | — |
| annotation | `org.opencontainers.image.revision=abc123` | OCI 定义的元数据键值对 | 不影响层内容，但会改变承载它的 manifest/index 的 digest |

- **tag 无内容约束**：`docker push` 同名 tag 直接覆盖，registry 不做校验，所以 "v1.2.3 被重新覆盖" 完全可能发生。`latest` 尤其危险，K8s 对 latest 默认 `imagePullPolicy: Always` 就是为了缓解这个问题，但不同节点在不同时间仍可能拉到不同内容。
- **digest 内容派生**：manifest 中任一字节（任一层 digest、任一 config 字段、annotation）变化，manifest digest 全变。所以 **用 digest 部署 = 内容锁死**，这是生产环境唯一可靠的版本锁定方式。
- **ref 的完整语法**：`[registry[:port]/]repository[:tag][@digest]`。tag 和 digest 可以并存（`nginx:1.27@sha256:...`），解析时 **digest 优先**，tag 只是给人看的。
- **annotation**：OCI 规范约定的元数据，buildkit/buildx 会自动写入 `org.opencontainers.image.created`（构建时间）、`.source`（源码仓库）、`.revision`（git commit）、`.version` 等。生产用途是**溯源**：线上跑着的镜像能直接查到对应 commit，SBOM、签名验证、自动升级判断也都依赖这些元数据。

```bash
# 查看本地镜像的 digest（只有从 registry 拉下来或推上去过的才有 RepoDigests，本地 build 的为空）
docker inspect nginx:1.27 --format '{{json .RepoDigests}}'
# 查看多架构 index 里各平台的 manifest digest
docker buildx imagetools inspect nginx:1.27
```

### OCI 是什么

**OCI（Open Container Initiative）是一个标准化组织**，2015 年由 Docker 牵头成立、现隶属 Linux 基金会。它要解决的核心问题只有一个：**容器的镜像格式和运行时不能被某一家公司的实现绑死**。

落地为三份规范：

| 规范 | 定义了什么 | 典型实现 |
| --- | --- | --- |
| image-spec | 镜像格式：manifest / config / layer / index 的 schema 和 mediaType | docker build、buildkit、podman build、kaniko |
| runtime-spec | 运行时行为：如何把 rootfs + `config.json` 变成一个运行中的容器 | runc、crun、youki |
| distribution-spec | registry 的 HTTP API：`/v2/...` 的 pull / push / 发现接口 | Docker Registry、Harbor、ECR/GCR/ACR |

意义直接体现在 Kubernetes 上：K8s 1.24 移除 dockershim 后直接对接 containerd，业务镜像完全不受影响，靠的是 image-spec；Harbor 和云厂商 registry 之间能自由搬运镜像，靠的是 distribution-spec；runc 能无缝替换成 crun，靠的是 runtime-spec。

一个容易困惑的细节：Docker 早期用自己的 mediaType（`application/vnd.docker.distribution.manifest.v2+json`），OCI 是 `application/vnd.oci.image.manifest.v1+json`。现代 registry 两套都兼容，Docker 24+ 默认也开始产出 OCI 格式，所以现在两者基本可以混用。

### OCI layout / oci-archive / docker-archive

这三个是**把镜像从 registry 拿出来、变成离线文件**的不同格式，生产离线交付必用。

| 格式 | 结构 | 特点 |
| --- | --- | --- |
| OCI image layout | 一个目录：`oci-layout` + `index.json` + `blobs/sha256/*` | 标准、保真，可容纳多 tag、多架构 |
| **oci-archive** | 把上述目录打成单个 tar 包 | 同 layout 的全部优点，便于传输 |
| docker-archive | `docker save` 的产物：`manifest.json` + `repositories` + 各层 `layer.tar` | 老格式，**只保留单平台**，index 和部分 annotation 丢失 |

OCI layout 的磁盘结构：

```text
oci-layout                 # {"imageLayoutVersion": "1.0.0"}
index.json                 # 入口：指向各 manifest（可多平台、多 tag）
blobs/sha256/
├── <manifest digest>      # manifest：layers + config 的指针
├── <config digest>        # image config
└── <layer digests>        # 各层 tar
```

生产离线场景（内网、边缘、隔离网）的标准操作：

```bash
# 外网侧：跨 registry 直接复制，不经过 docker daemon，--all 带走所有架构
skopeo copy --all docker://registry.k8s.io/pause:3.10 oci-archive:pause-3.10.tar

# 内网侧：导入自建 Harbor
skopeo copy oci-archive:pause-3.10.tar docker://harbor.corp.local/library/pause:3.10
```

为什么不用 `docker save/load`：skopeo 不依赖 docker daemon（CI 里不用起 dockerd）、多架构保真、可以直接在两个 registry 之间搬运而不落地本地存储。`docker save` 出来的包拿进 K8s 还得走 `ctr images import`，而且多架构信息已经丢了。

### 镜像与容器的关系

文章前面讲了 upperdir 和持久化，但没有单独把这条关系点透，这里补上：

**镜像是只读的静态模板，容器是镜像的一个运行实例，一对多（1:N）。**

拆成公式：

```text
容器 = 镜像（若干只读层）+ 一个可写层 upperdir + 一组 namespace（视图隔离）+ cgroup（资源限制）+ 1 号进程（runc 启动）
```

| 维度 | 镜像 | 容器 |
| --- | --- | --- |
| 可变性 | 不可变，任何修改都产生新镜像（新 digest） | 可写层随时变，但只属于自己 |
| 数量关系 | 1 个 | N 个（共享同一批只读层） |
| 删除影响 | 只要还有引用，层数据不会被删 | 删除只销毁 upperdir 和运行时元数据，镜像层不动 |
| 修改回写 | 不接收回写 | 容器内所有写入只落 upperdir |

运行时实际发生的事（接前面 overlay2）：
1. snapshotter 把镜像各层解压到 `.../<layerid>/diff/`，作为 lowerdir（同节点所有容器共享）；
2. 新建空目录作为 upperdir + workdir；
3. `mount -t overlay` 挂到 merged；
4. runc 在这个视图里 `pivot_root`，启动 1 号进程。

所以「容器里改了文件」= 写 upperdir，容器删除后 upperdir 消失，镜像层原样不动。想让修改固化，才需要 `docker commit`——也正是前面说的「笨方法」：它把整个 upperdir 原封不动变成新的一层，日志、缓存、临时文件全都会进镜像。

还有个易错点：**同一个镜像起的多个容器之间不共享任何可写数据**。共享的只是下层只读文件，各自的 upperdir 完全独立——这就是为什么容器内不能存业务数据，上层容器一重建，upperdir 就没了。

## 生产环境怎么拉镜像

### 官方源和免费加速源为什么不能用

**国外官方源**（`registry-1.docker.io`、`ghcr.io`、`quay.io`）：
- 跨境链路抖动 + 限速，pull 几百 MB 到 GB 的镜像失败率高，拉取失败直接导致 Pod 起不来；
- Docker Hub 有速率限制（匿名 100 次 / 6 小时），几百节点的滚动更新一次就能打爆；
- 供应链上没有内部审批、扫描、签名环节，公网上什么东西都直接进生产。

**国内免费加速源**：
- **本质是 MITM 代理**：它能看、能改返回给你的镜像。镜像里任何一个二进制被替换，就是整条生产链的后门，而且你无法审计内容是否与上游一致；
- 无 SLA：免费服务随时停（2024-2025 年已有一大批关停），节点就卡在拉取失败上；
- 缓存不可控：可能返回旧 tag、缓存策略不透明、镜像被静默更新；
- 无合规能力：没有拉取审计、没有权限粒度、没有漏洞扫描结果。

结论很直接：**免费加速源只适合个人本地开发临时用，生产环境不能碰**。

### 生产标准方案

核心原则一句话：**集群只从一个「内部可信源」拉镜像，外部镜像统一经过同步链路进来。**

**方案一：自建私有 Registry / Harbor 作为唯一可信源（最主流）**

- 外网镜像进入内网：Harbor 的 **Proxy Cache**（按需回源、首次拉取时缓存上游内容）或 **Replication**（定时/手动把上游仓库同步过来）；
- 业务镜像：CI 构建后直接 `push` 到 Harbor（build → scan → sign → push 是标准流水线）；
- 集群只配置 Harbor 地址，通过 `imagePullSecrets` 拿只读凭证；
- Harbor 上叠安全能力：项目级 RBAC、Trivy 扫描（高危阻断）、cosign/Notation 签名、tag 不可变规则、保留策略、拉取审计。

```text
公网 registry ──(proxy cache / replication)──> 内网 Harbor ──pull──> 集群节点
CI ────────────(build / scan / sign / push)───> 内网 Harbor
```

**方案二：节点侧 registry mirror**

不改业务 YAML 里的镜像名，节点把 `docker.io` 的请求重定向到内网缓存：

- Docker daemon：`/etc/docker/daemon.json` 的 `"registry-mirrors": ["https://harbor.corp.local"]`；
- containerd 2.x：`/etc/containerd/certs.d/docker.io/hosts.toml`

```toml
server = "https://harbor.corp.local/dockerhub-proxy"
```

所有 `docker.io/<repo>` 的拉取请求都重定向到 Harbor 的 proxy-cache 项目，命中直接返回，未命中由 Harbor 回源并缓存。注意 mirror 只解决「网络路径」问题，**安全仍然要落在 mirror 背后的私有仓库上**——mirror 指向一个免费加速源，等于什么都没解决。

**方案三：云厂商 registry 的 VPC 内网 endpoint**

- ACK 节点配 `registry-vpc.<region>.aliyuncs.com`、ECR 配 VPC Endpoint、GCR 走 Private Google Access；
- 流量不出 VPC、不消耗公网带宽和 NAT，速度和稳定性最好；
- 超大集群（1000+ 节点）滚动更新时还会叠 P2P 分发（Dragonfly、Nydus、stargz）削峰，避免同时回源把 registry 打挂。

**方案四：完全隔离环境（内网 / 边缘 / 军工）**

用前面的 oci-archive 离线导入，或者 `ctr -n k8s.io images import` / `nerdctl load`。

### 拉取策略与安全细节

这几个点在事故里出现频率很高：

- **`imagePullPolicy`**：`IfNotPresent`（tag 固定时）或 `Always`；更彻底的做法是 **用 digest 部署**（`image: repo@sha256:...`），从根上避免 tag 漂移。
- **`imagePullSecrets`**：Secret 类型 `kubernetes.io/dockerconfigjson`；多租户集群用 Kyverno/OPA 自动把 secret 复制到新 namespace，避免每个团队手工维护。
- **`AlwaysPullImages` 准入**：开启后每次创建 Pod 都强制重新鉴权拉取，防止集群内任何 Pod 直接使用别人已拉下来的私有镜像（默认关闭）。
- **镜像 GC**：kubelet 的 `imageGCHighThresholdPercent` / `imageGCLowThresholdPercent`（默认 85/80），镜像层多、磁盘小的节点容易触发 ImageGCFailed 甚至磁盘压力驱逐。
- **签名校验**：cosign + Kyverno `verifyImages`（或 Connaisseur）在准入阶段验证镜像签名，配合 Harbor 的签名策略实现「未签名镜像无法部署」。

一个真实的事故模式：用 tag `v1.2.3` 部署，之后重新覆盖 push，滚动更新时部分节点因 `IfNotPresent` 命中旧缓存 → 同一个 Deployment 的不同 Pod 跑着不同代码，排查时看到的版本号还都一样，极难定位。**解法只有两条：tag 不可变 + 生产用 digest 部署。**

## 容器内网络
本质：四种模式 = 容器网络命名空间与宿主机网络栈的不同组合方式。
#### None模式
- 容器拥有独立网络命名空间，但**只有回环接口 `lo`**，无 eth0、无 IP。
- 无法访问外网，也无法被外部访问。
- 适合：完全不需要网络的隔离任务（批处理、敏感计算）。
- k8s中containerd创建 Pod 网络命名空间时就采用的None模式，后续CNI会填充这个网络名称空间，塞入veth，配ip等等
#### Bridge模式（默认）
- Docker 创建虚拟网桥（虚拟交换机） `docker0`，每个容器分配一对 veth 虚拟网卡：一端是容器内 `eth0`（分配 IP），另一端连上 `docker0`。
- **容器间通信**：经 docker0 二层直接互访，速度快。
- **访问外网**：经 iptables/nftables NAT把容器 IP 伪装成宿主机 IP。
- **暴露服务**：`-p 8080:80` 用 DNAT 把宿主机端口转发到容器。
- 优点：隔离好、可自定义网段；缺点：多一层转发，性能略低。
- **补充**：
  **veth 是什么**：veth pair = 一对连在一起的虚拟网卡，可看作一根"虚拟网线"，一端收的包必然从另一端出。Docker 为每个容器创建一对：宿主机侧叫 `veth+随机编号`（插在 docker0 上），容器侧叫 `eth0`。**同一根网线的两头，MAC 地址相同**。
  ```bash
  # 宿主机看 veth 接口
  ip link                    # veth9a2b3c4d@if3  ← @if3 是容器侧 eth0 的编号
  # 容器里找对端 veth 编号（sysfs，无需 ip 命令）
  cat /sys/class/net/eth0/iflink   # 12345（宿主机上 veth 的接口编号）
  # 宿主机按编号反查接口名
  ip -o link | awk -F'[ :]+' '$2==12345{print $2}'   # veth9a2b3c4d
  ```
  **数据包传递过程**：
  ```
  ① 容器A访问容器B：A进程 → A的eth0 → 虚拟网线 → vethA → docker0查转发表 → vethB → 网线 → B的eth0 → B进程
  ② 容器访问外网：容器 → eth0 → veth → docker0 → iptables NAT(MASQUERADE，源IP伪装成宿主机IP) → 物理网卡 → 外网
  ③ 外部访问容器(-p 8080:80)：外部 → 宿主机:8080 → DNAT(目标改写成172.17.0.x:80) → docker0 → veth → eth0 → 容器
  ```
  **tcpdump 抓包位置选择**：
  ```bash
  # 容器内抓 eth0（NAT 前，原始目标地址）——但精简镜像常无 tcpdump
  # 宿主机抓对应 veth（效果等同容器内，不用进容器）
  VETH=$(ip -o link | awk -F'[ :]+' '$2==$(cat /sys/class/net/eth0/iflink){print $2}')
  sudo tcpdump -i $VETH -nn
  # 宿主机抓 docker0：看到所有容器间流量；In=容器发出的包，Out=发给容器的包
  sudo tcpdump -i docker0 -nn
  # 宿主机抓物理网卡：看到 NAT 后流量（源 IP 已是宿主机 IP）
  sudo tcpdump -i eth0 -nn
  ```
  > 要点：NAT 前后源 IP 不同，想看清容器原始请求抓 veth/docker0，想确认外网链路抓物理网卡。
#### container模式
- 新容器与指定容器**共享同一个网络命名空间**：IP、MAC、端口完全一致。
- 彼此通过 `localhost` 即可访问。
- 适合：紧密协作的容器对（如 sidecar：日志采集、网络代理）。
- 命令：`--network container:<容器名>`
#### host模式
- 容器**直接使用宿主机网络命名空间**：没有独立 IP，直接用宿主机 IP 和端口。
- 优点：性能最好，无网桥/NAT 转发开销；缺点：端口易与宿主机冲突，隔离性最差。
- 命令：`--network host`

### dockerfile编写
```Dockerfile
ARG GO_VERSION=1.26
ARG GOPROXY=https://goproxy.cn,direct
ARG GOSUMDB=sum.golang.google.cn

FROM golang:${GO_VERSION} AS builder
ARG GOPROXY
ARG GOSUMDB
ENV GOPROXY=${GOPROXY} \
  GOSUMDB=${GOSUMDB}

WORKDIR /src/server

COPY server/go.mod server/go.sum ./
# target=/go/pkg/mod是容器内路径，挂载卷类型为缓存卷
# 缓存卷保存在本地机器某一个文件路径下，这样除了第一次构建后，每次构建时都可以复用前一次下载在本地的缓存卷（将缓存卷挂载到容器内指定路径）
RUN --mount=type=cache,target=/go/pkg/mod \
  go mod download

COPY server ./

#禁止调用c语言接口，让镜像更小
#-trimpath隐藏二进制文件中构建机器路径，(二进制文件中不止有机器码，还有字符串)，如/server/cmd/api。
#-ldflags 是传给 Go 链接器的参数，-s 和 -w 是去掉两类调试信息，让镜像更小
#go编译器就是把每一个go文件编译成机器码，然后go链接器，就把以main.go为中心，依次寻找每一个文件的引用，将它们都链接成一个可执行文件
ENV CGO_ENABLED=0
RUN --mount=type=cache,target=/go/pkg/mod \
  --mount=type=cache,target=/root/.cache/go-build \  
  #/out/api这种中间临时文件不手动删除，最终都是存留在构建机本地某处文件夹
  go build -trimpath -ldflags="-s -w" -o /out/api ./cmd/api
RUN --mount=type=cache,target=/go/pkg/mod \
  --mount=type=cache,target=/root/.cache/go-build \
  go build -trimpath -ldflags="-s -w" -o /out/worker ./cmd/worker

FROM alpine:3.21 AS base
RUN apk add --no-cache ca-certificates tzdata
WORKDIR /app
RUN mkdir -p ./.run/uploads

FROM base AS api
COPY --from=builder /src/server/configs /app/configs
COPY --from=builder /out/api /app/api
ENTRYPOINT ["/app/api"]

FROM base AS worker
RUN apk add --no-cache ffmpeg
COPY --from=builder /src/server/configs /app/configs
COPY --from=builder /out/worker /app/worker
ENTRYPOINT ["/app/worker"]
```
我们来看看这段dockerfile  
- ARG是构建参数的关键字，每一个FROM后面都是一个新世界，需要重新声明一下变量。  
- WORKDIR /src/server表示后续所有的操作都是在这个目录下进行
- RUN是在临时容器内运行的命令，每次RUN结束后，临时容器就销毁。
- 多次FROM即多阶段构建，这样可以大幅减少镜像体积，比如说构建go可执行文件需要下载go环境，但是构建完成后其实只需要可执行文件就行，多阶段构建只引用之前构建的有用的东西
- “COPY --from=builder /src/server/configs /app/configs”实际上最终的镜像也只会保存/app/configs这一份文件，最终阶段前构建的文件都会自动删除
- ENTRYPOINT ["/app/api"]表示用exec（shell的内置命令）的方式运行容器内的第一个进程，如果不采用[]形式，而是ENTRYPOINT /app/api那么会隐式地转交给shell解释器执行，第一个进程就是shell解释器。也可以ENTRYPOINT ["sh", "-c", "exec /app/api --port $PORT"]这样既可以用shell解释器能够执行的变量展开（比如$HOME），管道符，第一个进程又是/app/api。信号可以不经过shell解释器直达/app/api

## FAQ
### sh、bin/bash、exec三者执行命令的区别
**sh 与 /bin/bash**：是两种 shell 解释器。`sh` 在多数镜像里是 POSIX shell 的软链接（alpine 里指向 ash），只支持 POSIX 语法子集，轻量；`/bin/bash` 功能更全（数组、`[[ ]]`、进程替换等），但体积大且 alpine 镜像默认不带。bash 能跑 sh 脚本，反之不一定。Dockerfile 里 `RUN sh -c "..."` 和 `RUN bash -c "..."` 的区别就在这里——镜像里没有 bash 时后者直接报错。

**exec**：是 shell 的**内置命令**，作用是「用目标程序顶替当前 shell 进程」——PID 不变，但 shell 已经被替换掉了，不再存在父子关系。

在容器里这是关键差异，对照上面的 ENTRYPOINT：

| 启动方式                        | PID 1 是谁                   | 信号（docker stop 的 SIGTERM）                                          |
| ------------------------------- | ---------------------------- | ----------------------------------------------------------------------- |
| `sh -c "/app/api"`（不用 exec） | sh，`/app/api` 是它的子进程  | 先到 sh，sh 默认不转发 → 应用收不到优雅退出信号，10 秒后被 SIGKILL 强杀 |
| `sh -c "exec /app/api"`         | `/app/api` 本身（顶替了 sh） | 直达应用，可以正常做清理后退出                                          |

这也解释了正文里 ENTRYPOINT 的两种写法：`["/app/api"]` 的 exec 形式本身就以 `/app/api` 为 PID 1；而 shell 形式想拿到同样的信号行为，就得在中间加 `exec`。
