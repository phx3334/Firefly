---
title:  Ansible 和 Terraform 
published: 2026-09-24T23:11:23+08:00
description: 从 Ansible 配置管理到 Terraform 云资源编排，用一套 K8s 实验集群串起 IaC 的"造机器"与"配机器"
image: './images/a31.avif'
tags: [IaC]
category: '计算机技术'
draft: false
lang: '中文'
---

## IaC
**IaC（Infrastructure as Code，基础设施即代码）**：把服务器、网络、云资源等基础设施的定义写成代码文件来管理，而不是靠人在控制台上点鼠标或登机器敲命令。改配置 = 改代码，机器的状态由代码驱动到期望样子。
传统手工运维的痛点：环境搭一遍还行，搭五遍就开始不一致；出问题没人说得清"这台机器当初是怎么配的"；改动没有记录，误操作无法回退。IaC 针对性地解决这些：
- **代码化**：基础设施定义进 Git，有版本、有评审、可回滚；
- **声明式**：只描述"要什么"（期望状态），不写"怎么做"（操作步骤），由工具算出怎么达成；
- **幂等性**：同一份代码执行一遍和十遍结果一致，已满足的资源自动跳过；
- **可复制**：同一份代码 + 不同变量，就能渲染出测试、生产等各套一致的环境。

按管的对象分两类工具：

| 类型         | 管什么                                   | 代表      | 类比   |
| ------------ | ---------------------------------------- | --------- | ------ |
| 基础设施供给 | 云资产的"生死"：创建、变更、销毁         | Terraform | 造机器 |
| 配置管理     | 机器内部的"状态"：装软件、改配置、起服务 | Ansible   | 配机器 |

本文用一套阿里云上的 K8s 实验集群把两者串起来：

```text
Terraform（阿里云）
  VPC / 交换机 / 安全组 / ECS / SLB / EIP / RAM
        │ terraform apply
        ▼
  ansible/inventory/hosts.ini（自动生成，含节点 IP）
        │ ansible-playbook 00 → 01 → 02 → 03
        ▼
Ansible（节点配置）
  common → containerd → kubelet/kubeadm → kubeadm init/join → 平台组件
        │ 最后一步装 ArgoCD
        ▼
GitOps 接管集群内应用（ArgoCD 同步清单仓库）
```

一句话：**Terraform 把机器"造出来"，Ansible 把机器"配成集群"，集群里的应用交给 GitOps**。

## Ansible

### 是什么：无 Agent 的批量配置工具

Ansible 用 YAML 描述"目标机器应该是什么状态"，由控制机通过 SSH 连过去执行。

- **无 Agent**：目标机不用装客户端，只要开 SSH、有 Python 解释器（很多模块都是py写的，远端需要python解释器才可以执行。控制机也需要装python，因为ansible也是py写的。`raw`模块不依赖py解释器，对于全新的机器，可以先`raw`模块安装，此外`command``shell`模块也不需要py，因为执行他们的都是远端的shell不是py）；
- **模块化**：一条任务对应一个模块（装包、写文件、起服务、执行命令……），模块代码由控制机传到目标机执行，执行完不保留；开了 pipelining 时直接走 SSH 管道，连临时文件都不落盘；
- **幂等**：同一份 playbook 跑一遍和十遍结果一致，已满足的步骤自动跳过。

`ansible.cfg` 是 Ansible 的**控制机全局配置**：`ansible-playbook` 启动时会自动读取当前目录下的这个文件，把 inventory 路径、role 搜索目录、SSH 连接行为、提权方式一次性定好——**不用每条命令都重复敲 `-i`、`-b` 这些参数，改这里就等于改所有 playbook 的默认行为**。这个项目里的配置逐行注释如下：

```ini
# ansible/ansible.cfg
# ===== [defaults]：所有 ansible 命令的默认行为 =====
[defaults]
# inventory 文件路径：由 terraform/inventory.tf 生成，不入 Git
inventory = inventory/hosts.ini
# 告诉 Ansible，去当前目录下的 `roles/` 文件夹里面查找角色
roles_path = roles
# 不校验 SSH host key：机器重装后指纹变化不会阻断连接
host_key_checking = False
# 自动探测目标机 Python 解释器，探测不到时静默降级
interpreter_python = auto_silent
# SSH 连接超时（秒）
timeout = 30

# ===== [privilege_escalation]：提权（sudo）配置 =====
[privilege_escalation]
# 默认对所有任务提权，等价于每条命令都加 -b
become = True
# 提权方式：sudo
become_method = sudo
# 提权后以root执行
become_user = root

# ===== [ssh_connection]：SSH 连接层调优 =====
[ssh_connection]
# 开启管道复用：一次 SSH 连接里连续执行多个模块，减少往返
pipelining = True
```

> 一个容易忽略的点：Ansible 的"无 Agent"不等于"无依赖"——绝大多数模块是被推到目标机上的 Python 代码，所以目标机必须有 Python。这也是 `interpreter_python` 存在的原因。

### 目录结构：playbook / role / task 三层

```text
ansible/
├── ansible.cfg
├── inventory/
│   ├── hosts.ini              # Terraform 生成：分组 + 主机 IP
│   └── group_vars/
│       ├── all.yml            # 全集群变量
│       ├── masters.yml        # 控制节点覆盖
│       └── workers.yml        # 工作节点覆盖
├── playbooks/                 # 入口：按阶段编号
│   ├── 00-preflight.yml
│   ├── 01-provision-nodes.yml
│   ├── 02-bootstrap-kubeadm.yml
│   └── 03-install-bootstrap.yml
├── roles/                     # 可复用单元：一个 role 管一件事
│   ├── common/                # tasks/ templates/ handlers/
│   ├── containerd/
│   ├── kubernetes/
│   ├── kubeadm_master/
│   ├── kubeadm_worker/
│   └── bootstrap/
├── tasks/
│   └── fetch_asset.yml        # 可复用的"离线优先"取包任务
├── files/offline/             # 预下载的 chart/二进制/密钥（不入 Git）
└── scripts/                   # 预下载与镜像分发的辅助脚本
```

三个层次各司其职：**playbook 按阶段编排 → role 按组件封装 → task 是最小执行单元（一次模块调用）**。

### 概念关系：Playbook / Play / Role / Task / Template

```text
Playbook（一个 YAML 文件，ansible-playbook 的执行入口）
└── Play（一次编排：对哪批主机、做什么）
    ├── hosts: masters              # 选中 inventory 里的一组主机
    ├── vars: ...                   # 这次编排用到的变量
    └── roles / tasks               # 真正要执行的内容
        └── Role（可复用的组件包）
            ├── tasks/main.yml       # 任务列表入口
            │   ├── Task             # 一个模块调用，最小执行单元
            │   ├── Task: template   # 调用 template 模块 → 渲染 templates/*.j2
            │   └── include_tasks    # 运行时展开一组子任务
            └── handlers/main.yml    # 被 notify 触发的任务
```
**template**：是 `template` 模块消费的 **Jinja2 模板文件**——放在 role 的 `templates/` 目录下（如 `templates/config.toml.j2`），任务里通过 `template: src=config.toml.j2 dest=...` 调用。执行时 Ansible 在控制机用当前主机的变量、facts、`groups`/`hostvars` 渲染出最终内容，再复制到目标机；同一份模板配合不同的 `group_vars`，就能给 master 和 worker 生成不同配置。它和 Task 的关系是"Task 调用模块 → 模块读取模板 → 渲染后落地"：模板本身不会被执行，真正干活的是调用它的 Task。与 `copy` 的区别也只有一句：`copy` 原样复制，`template` 先渲染再复制。

一句话记：**Playbook 是剧本，Play 是其中一幕（指定演哪批机器），Role 是可复用的道具箱，Task 是每个动作，Template 是动作要用的参数化道具**。

### Inventory：机器清单不是手写的

`inventory/hosts.ini` 由 Terraform 的 `inventory.tf` 渲染，结构如下：

```ini
# ansible/inventory/hosts.ini（由 terraform/inventory.tf 生成）
[masters]
k8s-master-1 ansible_host=<节点公网IP> private_ip=10.0.1.10
k8s-master-2 ansible_host=<节点公网IP> private_ip=10.0.1.11
k8s-master-3 ansible_host=<节点公网IP> private_ip=10.0.1.12

[workers]
k8s-worker-1 ansible_host=<节点公网IP> private_ip=10.0.1.20
k8s-worker-2 ansible_host=<节点公网IP> private_ip=10.0.1.21
k8s-worker-3 ansible_host=<节点公网IP> private_ip=10.0.1.22

[all:vars]
ansible_user=root
ansible_python_interpreter=/usr/bin/python3
apiserver_endpoint=<CLB>:6443
entry_ip=<EIP>
```

三个概念：

- **组（group）**：`masters` / `workers`，playbook 的 `hosts` 匹配的就是组名；`all` 是内置的全量组；
- **主机变量**：`ansible_host` 是 SSH 连哪，`private_ip` 是集群内部通信用（kubeadm、/etc/hosts 都靠它）；
- **组变量**：`[all:vars]` 里的变量对该组所有主机生效。

`group_vars/` 下的文件按组名自动加载，**优先级高于 inventory 文件里的 `[all:vars]`**——项目里正是靠这一点覆盖 Terraform 写进来的默认值：

> 这是 Ansible 最常见的坑：同一个变量出现在 inventory 文件、`group_vars/`、play 的 `vars` 里，最终谁生效取决于优先级。变量不符合预期时

### Playbook：一次 Play = 一批主机 + 一组任务

一个 Play 至少要有 `hosts` 和 `tasks`/`roles`，其余关键词按需加，多个 Play 按书写顺序依次执行。项目里的 `02-bootstrap-kubeadm.yml` 是最典型的多 Play 编排：

```yaml
# ansible/playbooks/02-bootstrap-kubeadm.yml（节选）
- name: 控制面
  hosts: masters
  become: true                    #全部命令采取sudo提权
  any_errors_fatal: true          # 任意一台失败，整批立即停止
  vars:
    infra_repo: "{{ playbook_dir | dirname | dirname }}"        #playbook_dir为当前目录，dirname为上一级目录
  roles:
    - kubeadm_master    #加载 kubeadm_master 角色，完成控制面初始化

- name: 工作节点加入
  hosts: workers
  become: true
  any_errors_fatal: true
  roles:
    - kubeadm_worker

- name: 等待全部节点 Ready
  hosts: masters
  become: true
  tasks:
    - name: 等待节点 Ready
      command: kubectl wait --for=condition=Ready nodes --all --timeout=900s
      when: inventory_hostname == groups['masters'][0]         #只在第一个master执行上面那个命令
      changed_when: false
```

### 变量：配置值的几种来源

项目里实际用到的变量来源：

| 来源 | 项目里的例子 | 作用域 |
| ---- | ---- | ---- |
| `group_vars` | `all.yml` 的 `containerd_root`、`chart_versions` | 组内所有主机，自动加载 |
| Play 的 `vars` | `infra_repo: "{{ playbook_dir \| dirname \| dirname }}"` | 当前 Play |
| `register` | `data_disk_fs`、`k8s_sysctl_file`、`master_admin_conf` | 保存任务结果，供 `when` 判断 |
| `set_fact` | `join_token`、`harbor_ca_pem`、`cert_manager_src_dir` | 运行时生成的变量，可被其他主机通过 `hostvars` 读取 |
| 内置变量 | `inventory_hostname`、`groups`、`playbook_dir` | Ansible 自带 |

几个真实用法：

**① 组变量做差异化**：worker 有 80G 数据盘，就把 containerd 和 kubelet 的数据目录改到 `/data`：

```yaml
# ansible/inventory/group_vars/masters.yml
containerd_root: /var/lib/containerd
kubelet_root_dir: /var/lib/kubelet

# ansible/inventory/group_vars/workers.yml
worker_data_disk_device: /dev/vdb
containerd_root: /data/containerd
kubelet_root_dir: /data/kubelet
```

同一份 role 不用写 if/else，换个组就换一套目录——这就是"变量层 + 模板层"分离的价值。

**② `register` 保存结果，后续任务据此决策**：

```yaml
# ansible/roles/common/tasks/main.yml（节选）
- name: 写入 Kubernetes 需要的 sysctl
  copy:
    dest: /etc/sysctl.d/99-kubernetes.conf
    content: |
      net.bridge.bridge-nf-call-iptables = 1
      net.ipv4.ip_forward = 1
  register: k8s_sysctl_file

- name: 应用 sysctl
  command: sysctl --system
  when: k8s_sysctl_file.changed      # 文件没变就不执行
```

**③ `set_fact`把变量写到`hostvars` 跨主机传参**：第一个 master 生成 join token 后，其他 master/worker 通过 `hostvars` 读取：

```yaml
# ansible/roles/kubeadm_master/tasks/join_facts.yml（节选）：只在第一个 master 上执行
- name: 记录 join 参数
  set_fact:          
    join_token: "{{ join_token_raw.stdout | trim }}"   #`.stdout` 是命令输出；`trim` 去掉换行、空格。
    join_ca_hash: "{{ join_ca_hash_raw.stdout | trim }}"
    join_certificate_key: "{{ join_cert_key_raw.stdout | trim }}"
```

```yaml
# ansible/roles/kubeadm_worker/tasks/main.yml（节选）
- name: 加入集群
  command: >-
    kubeadm join {{ apiserver_endpoint }}
    --token {{ hostvars[groups['masters'][0]].join_token }}
    --discovery-token-ca-cert-hash sha256:{{ hostvars[groups['masters'][0]].join_ca_hash }}
    --cri-socket unix:///run/containerd/containerd.sock
  args:
    creates: /etc/kubernetes/kubelet.conf
```

**④ Facts：Ansible 自动采集的目标机信息**：比如 `ansible_swaptotal_mb` 判断是否需要关 swap：

```yaml
# ansible/roles/common/tasks/main.yml（节选）
- name: 关闭 swap（当前会话）
  command: swapoff -a
  when: ansible_swaptotal_mb | int > 0
  changed_when: ansible_swaptotal_mb | int > 0
```

### 任务、角色与处理器

**Task（任务）** 是最小执行单元：一个 `name` + 一个模块调用，可以附带 `when`、`loop`、`register`、`notify`。

**Role（角色）** 把一组任务按目录封装起来，项目里用到的结构只有三块：

```text
ansible/roles/containerd/
├── tasks/main.yml      # 入口：任务列表
├── templates/          # Jinja2 模板（config.toml.j2）
└── handlers/main.yml   # 处理器：被 notify 触发
```

一个 role 只干一件事，项目里的分工：

| Role | 负责什么 |
| ---- | ---- |
| `common` | 主机名、/etc/hosts、swap、内核模块、sysctl、基础包、worker 数据盘挂载 |
| `containerd` | 装 containerd、渲染 config.toml、配镜像加速、启动服务 |
| `kubernetes` | 配 K8s apt 源、装指定版本的 kubelet/kubeadm/kubectl 并 hold |
| `kubeadm_master` | 第一个 master 初始化、其余 master 加入控制面、Helm、Cilium、etcd 备份 |
| `kubeadm_worker` | 配 kubelet 数据目录、加入集群 |
| `bootstrap` | 命名空间、存储、CSI、metrics-server、KEDA、cert-manager、Istio、Harbor、Tekton、ArgoCD |

复杂 role 内部用 `include_tasks` 拆子任务，并按条件决定是否执行：

```yaml
# ansible/roles/kubeadm_master/tasks/main.yml（节选）
- name: 安装 Helm
  include_tasks: helm.yml
  when: inventory_hostname == groups['masters'][0]

- name: 安装 Cilium CNI
  include_tasks: cilium.yml
  when:
    - inventory_hostname == groups['masters'][0]
    - install_cilium | default(true) | bool
```

`include_tasks` 和 `roles` 解决的是不同粒度的复用：

- **role 按组件打包**：一整套任务、模板、handler 跟着组件走（containerd 的安装、配置、重启都在一个 role 里）；
- **include_tasks 按需展开任务片段**：执行到这一行时才加载子文件，所以可以挂 `when`/`loop`/`vars`，条件不满足就整段跳过——项目里 `helm.yml`、`cilium.yml` 只在第一个 master（且开关打开）时执行，就是这个用法；
- 它还承担**跨角色复用**：`tasks/fetch_asset.yml` 被 containerd、kubernetes、helm、cilium 等多处 include，调用方只传 `asset_url`/`asset_dest`，下载逻辑只维护一份。

因为展开发生在运行时，子任务能看到前面 `register`/`set_fact` 产生的最新值；排障时输出里的 `included: .../helm.yml` 就是它展开的位置。

**Handler（处理器）** 是被 `notify` 触发的特殊任务，默认在**当前 Play 的所有任务执行完之后**才统一运行，而且只有"通知它的任务确实发生了变化"才会触发。项目里用它解决"改配置才重启服务"：

```yaml
# ansible/roles/containerd/tasks/main.yml（节选）
- name: 渲染 containerd 配置
  template:
    src: config.toml.j2
    dest: /etc/containerd/config.toml
    mode: "0644"
  notify: restart containerd
```

```yaml
# ansible/roles/containerd/handlers/main.yml
- name: restart containerd
  systemd:
    name: containerd
    state: restarted
```

模板内容没变 → 任务 `changed=false` → handler 不触发 → containerd 不重启。

### 模板：一份配置，按主机渲染

`copy` 是原样复制，`template` 是先用 Jinja2 渲染再复制。项目里的 `config.toml.j2`：

```ini
# ansible/roles/containerd/templates/config.toml.j2
# 由 ansible 渲染，不要手工改（改 group_vars 后重跑 playbook）
version = 2
root = "{{ containerd_root }}"
state = "{{ containerd_state }}"

[plugins."io.containerd.grpc.v1.cri"]
  sandbox_image = "{{ sandbox_image }}"

[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true

[plugins."io.containerd.grpc.v1.cri".registry]
  config_path = "/etc/containerd/certs.d"
```

同一份模板，master 渲染出 `/var/lib/containerd`，worker 渲染出 `/data/containerd`——因为变量来自各自的 `group_vars`。模板里还能引用 `groups` / `hostvars`，比如生成 `/etc/hosts`：

```jinja
{# ansible/roles/common/templates/hosts.j2 #}
127.0.1.1 {{ inventory_hostname }}

{% for h in groups['masters'] %}
{{ hostvars[h]['private_ip'] }} {{ h }}
{% endfor %}
{% for h in groups['workers'] %}
{{ hostvars[h]['private_ip'] }} {{ h }}
{% endfor %}
```

### 条件、循环与块

- **`when`**：按开关和身份决定是否执行。bootstrap 里每个组件都有 `install_*` 开关，只想验证控制面时可以全部关掉：

```yaml
# ansible/roles/bootstrap/tasks/main.yml（节选）
- name: 安装 Istio
  include_tasks: istio.yml
  when: install_istio | bool
```

- **`loop`**：一个任务跑一组值。加载内核模块、遍历 registry 目录、批量 hold 三个 K8s 组件：

```yaml
# ansible/roles/common/tasks/main.yml（节选）
- name: 加载内核模块
  modprobe:
    name: "{{ item }}"
    state: present
  loop:
    - overlay
    - br_netfilter
```

- **`block`**：把一组任务打包，共享一个 `when`。比如"Helm 没装才执行下载、解压、安装"整段逻辑：

```yaml
# ansible/roles/kubeadm_master/tasks/helm.yml（节选）
- name: 下载并安装 Helm
  when: not helm_binary.stat.exists
  block:
    - name: 下载 Helm 压缩包（优先离线）
      include_tasks: "{{ playbook_dir }}/../tasks/fetch_asset.yml"
      vars:
        asset_url: "{{ helm_download_url }}"
        asset_dest: /tmp/helm.tar.gz
    - name: 解压 Helm
      unarchive:
        src: /tmp/helm.tar.gz
        dest: /tmp
        remote_src: true
```

### 模块：真正执行任务的单元

Ansible 的模块（module）本质上是**一段带标准接口的可执行代码**（多数是 Python）。执行一条 task 时，Ansible 把模块代码和参数送到目标机运行；模块自己检查当前状态，决定"改还是不改"，最后以 JSON 返回结果（`changed`、`failed`、`rc`、`stdout`……）。task 里 `name:` 下面那个键就是模块名，换一个模块就换一种干活方式。

以装 nginx 为例：

```yaml
# 示例：任意 playbook 里的一条 task
- name: 安装 nginx
  apt:
    name: nginx
    state: present
```

它和 `command: apt-get install -y nginx` 的本质区别：

- `apt` 模块知道"nginx 是否已安装、版本对不对"，已满足就返回 `changed: false` 并跳过；
- `command` 是黑盒，只负责执行，Ansible 不知道它改了什么，默认每次 `changed: true`；
- 所以**能用专用模块就不要用 command/shell**；必须用时，用 `creates`（文件存在 → 跳过执行）/`changed_when`/`when + stat` 把幂等补回来。

模块返回的 JSON 大致长这样（示意，实际字段更多）：

```json
{
  "changed": false,
  "name": "nginx",
  "state": "present"
}
```

前文的 `register` 就是接住这份 JSON 的变量；`changed_when` 改的也是其中 `changed` 字段的判定。

### 本文例子中出现过的模块

| 模块 | 干什么 | 本文里的位置 |
| ---- | ---- | ---- |
| `template` | 渲染 Jinja2 模板并复制到目标机 | `config.toml.j2`、`hosts.j2` |
| `copy` | 原样复制文件或写静态内容 | 写 sysctl 配置 |
| `command` | 执行命令（不经过 shell） | `kubectl wait`、`sysctl --system`、`swapoff`、`kubeadm join` |
| `systemd` | 管理 systemd 服务 | handler 重启 containerd |
| `modprobe` | 加载内核模块 | `overlay`、`br_netfilter` |
| `unarchive` | 解压归档文件 | 解压 Helm 安装包 |
| `apt` | 包管理（模块示例） | 安装 nginx |

### 插件：在幕后扩展 Ansible

模块是"在目标机上干活"的代码；插件（plugin）是"扩展 Ansible 自身机制"的代码，大多跑在控制机，不需要显式调用，而是被配置或语法间接使用。常见的几类：

| 插件类型 | 干什么 | 你其实已经在用 |
| ---- | ---- | ---- |
| become | 决定怎么提权 | `sudo`（`become_method = sudo`） |
| vars | 决定变量从哪加载 | `group_vars/`、`host_vars/` 自动加载 |
| filter | 扩展 Jinja2 表达式 | `install_cilium \| default(true)`、`trim` |
| lookup | 在控制机读取外部数据 | `lookup('file', ...)`、`lookup('env', ...)` |
| callback | 控制输出/日志/告警 | 默认输出格式、JSON 输出、日志落盘 |

一句话区分：**模块是"干活的"，插件是"改规则的"**——模块以 task 键的形式出现，插件通常藏在 `ansible.cfg`、变量表达式和 inventory 配置里。

参考：[Ansible 学习总结](https://www.cnblogs.com/kqdssheng/p/19432562)

## Terraform

### 为什么用 Terraform 管云资产

- **声明式**：写"我要一个 VPC、3 台 master、1 个 SLB"，不写"先调哪个 API 再调哪个"；
- **有状态**：`terraform.tfstate` 记录"代码里的资源 ↔ 云上的真实 ID"，下次执行才能算出差异；
- **依赖图**：资源之间靠引用建立依赖，Terraform 自己排执行顺序，不用人肉排脚本；
- **可销毁**：`terraform destroy` 按依赖反序删干净，实验环境不留垃圾。

### Terraform 和 Provider

一句话：**Terraform 是编排引擎，Provider 是云的驱动**——引擎不懂任何云 API，驱动不懂依赖图和状态管理，两者合起来才能把 HCL 变成真实的云资源。

- **Terraform Core（引擎）**：解析 `*.tf`、建依赖图、维护 state、计算 plan/diff、按顺序调用 provider。它只认"资源类型 + 属性"，不认阿里云、AWS 的具体接口。
- **Provider（驱动/翻译官）**：一个独立插件（独立二进制），由云厂商或社区维护，负责认证、调用云 API、把远端真实状态读回来、执行增删改。`alicloud` provider 对应阿里云 OpenAPI，`local` provider给 Terraform 操作自己所在机器本地文件、本地命令的能力。

执行时两者的分工：

```text
terraform plan/apply（Core）
  ├─ 解析 *.tf，建依赖图
  ├─ 调 alicloud provider ──→ 阿里云 OpenAPI（Describe/Create/Update/Delete）
  │                             └─ 返回真实 ID 与属性 → 写入 terraform.tfstate
  └─ 调 local provider    ──→ 写 ansible/inventory/hosts.ini
```

三个容易混的点：

- **资源前缀对应 provider**：`alicloud_vpc`、`alicloud_instance` 来自 `alicloud` provider，`local_file` 来自 `local` provider；没在 `required_providers` 里声明，`terraform init` 或 plan 会直接报错。
- **provider 版本要锁**：`required_providers` 的 `source`（如 `aliyun/alicloud`）指向 registry，`terraform init` 下载后把版本写进 `.terraform.lock.hcl`；provider 独立升级，字段和行为可能随版本变化，团队必须锁同一个版本。
- **认证在 provider 层，不在资源层**：`provider "alicloud"` 里配 region 和凭证（本项目用本机 aliyun CLI 的 profile），资源块只描述"要什么"，不关心用哪个账号、调哪个 API。

### 项目结构：一个根模块，按职责拆文件

```text
terraform/
├── versions.tf            # Terraform 与 provider 版本
├── variables.tf           # 输入变量 + 校验
├── terraform.tfvars       # 本次环境的取值（不入 Git）
├── main.tf                # provider、locals、data source
├── network.tf             # VPC / 交换机 / 安全组
├── instances.tf           # ECS、数据盘、密钥对
├── eip.tf                 # 固定公网 EIP
├── slb.tf                 # 内网 apiserver CLB + 公网 SLB
├── ram.tf                 # CSI 的 RAM 角色与授权
├── inventory.tf           # 生成 Ansible inventory
├── outputs.tf             # 输出（给人和 CI 看）
├── terraform.tfstate      # 状态文件（不入 Git）
├── terraform.tfstate.backup  # 上一次 apply 成功之前的旧状态备份
└── .terraform.lock.hcl    # provider 版本锁（入 Git）
```

最关键的一条认知：**Terraform 把当前目录下所有 `*.tf` 当成同一个模块**。拆文件只是为了人读和维护，跟执行顺序无关；真正的顺序由资源之间的引用决定。

#### module介绍

**什么时候用模块**：不是"文件多了就拆模块"，而是满足下面任一条件才值得：

- 同一组资源要在多套环境/多个项目重复（测试/生产、多地域、多客户）；
- 需要稳定接口和封装边界：调用方只传变量、拿输出，不关心里面建了什么；
- 有团队分工：平台团队维护网络/数据库模块，业务团队只调用；

**目录结构**（把现有网络/机器资源抽成子模块）：

```text
terraform/
├── main.tf                  # 根模块：调用子模块、组合环境
├── variables.tf
├── outputs.tf
└── modules/
    └── k8s-infra/
        ├── main.tf          # VPC/ECS/SLB 等资源
        ├── variables.tf     # 模块输入（接口）
        ├── outputs.tf       # 模块输出（接口）
        └── versions.tf      # provider 版本约束
```

**怎么用**：根模块通过 `module` 块调用，传输入、取输出：

```hcl
# terraform/main.tf
module "prod" {
  source = "./modules/k8s-infra"

  name_prefix          = "prod"
  vpc_cidr             = "10.0.0.0/16"
  master_count         = 3
  worker_instance_type = "ecs.c7.2xlarge"
}

output "prod_entry_eip" {
  value = module.prod.entry_eip
}
```

子模块用 `variable` 定义输入、`output` 暴露输出：

```hcl
# terraform/modules/k8s-infra/variables.tf
variable "name_prefix" { type = string }

variable "master_count" {
  type    = number
  default = 3
}

# terraform/modules/k8s-infra/outputs.tf
output "entry_eip" {
  value = alicloud_eip.entry.ip_address
}
```

#### backend介绍

Backend 决定 **state 存哪、怎么加锁**。它写在根模块的 `terraform {}` 块里，通常放在 `terraform/versions.tf`，也可以单独建 `terraform/backend.tf`；

```hcl
terraform {
  backend "oss" {
    bucket              = "micro-bl-tfstate"
    key                 = "k8s/prod/terraform.tfstate"
    region              = "cn-hangzhou"
    encrypt             = true
    acl                 = "private"
    tablestore_endpoint = "https://micro-bl-lock.cn-hangzhou.ots.aliyuncs.com"
    tablestore_table    = "terraform_state_lock"   #用这张表存锁
  }
}
```
前置条件：

- OSS bucket 已存在，开启版本控制、服务端加密、私有 ACL；
- TableStore 实例和表已存在，**表的主键必须叫 `LockID`、类型 String**；
- 执行 Terraform 的身份对该 bucket/表有读写权限（最小权限，见下一节）。

**锁的机制**：而是跑命令时先在 **TableStore** 里写一条 `LockID` 记录：

```text
terraform plan/apply
  ├─ 1. 向 TableStore 申请锁（写入 LockID）
  ├─ 2. 锁成功 → 从 OSS 读取 state，执行 plan/apply
  ├─ 3. 把新 state 写回 OSS
  └─ 4. 释放锁（删除 LockID）
```

- 锁已存在 → 第二个 `apply` 直接报 `Error acquiring the state lock`，阻止并发写坏 state；
- 锁信息包含谁、什么时候、哪台机器获取的；确认没有正在运行的任务后，才能 `terraform force-unlock <lock-id>`；

#### RAM角色权限配置

阿里云上的生产配置，核心是四句话：**不用主账号 AK、最小权限、临时凭证优先、执行身份与业务身份分离**。

**① 身份分层**

| 身份 | 用途 | 生产做法 |
| ---- | ---- | ---- |
| 主账号（root） | 只做账号级配置 | 不创建 AK，控制台登录开 MFA |
| Terraform 执行身份 | CI/运维跑 plan/apply | 专用 RAM 用户或 RAM 角色，只授该环境所需权限 |
| 业务实例角色 | ECS 上的 CSI/应用访问云 API | 实例 RAM 角色 + STS，不在集群放 AK（本项目 `ram.tf`） |
| 人工运维 | 登录控制台/CLI | 独立 RAM 用户，按组授权，开 MFA |

**② 最小权限**

- 优先自定义策略，按 **Action + Resource + Condition** 收窄；不要图省事挂 `AliyunECSFullAccess`、`AdministratorAccess`；
- 只授本环境、本资源：尽量把 `Resource` 限到具体 VPC/ECS/SLB 的 ARN，确实不支持资源级授权的 API 才用 `"Resource": "*"`；
- 删除类动作（`Delete*`、`Release*`）单独评估，必要时拆成两个角色/两套策略；
- 给角色加 **PermissionsBoundary**，即使策略写宽了也有上限兜底。

**③ 临时凭证优先**

- CI（GitHub Actions、K8s）用 OIDC / AssumeRole 换 STS，不落长期 AK；
- ECS 上用实例 RAM 角色，Pod 通过元数据拿 STS（本项目 CSI 就是这么做的）；
- 必须用 AK 的场景：专用 RAM 用户 + 定期轮转 + 只存 CI secret，绝不进 Git、不进 `.tfvars`、不写进 provider 块。

**④ 可审计**

- 开 ActionTrail，记录所有 OpenAPI 调用；
- 定期用 RAM 的权限审计/策略模拟检查"实际用了哪些权限、授了哪些多余权限"；
- 分环境/分账号：prod 与 test 用不同账号或至少不同角色，state 与凭证隔离。

本项目的 `ram.tf` 是一个具体例子：CSI 角色只允许 `ecs.aliyuncs.com` 来 assume，策略只给云盘创建/挂载/卸载/删除等动作，再绑定到 worker 实例——**集群里没有任何 AK**。细节见后文「ram.tf」一节。

### HCL 语法速览：块、参数与引用

#### 常见的顶级块

| 顶级块 | 作用 |
| ---- | ---- |
| `terraform {}` | Terraform 本体设置：版本、provider 依赖、backend |
| `provider "name" {}` | 配置某个 provider：region、凭证、endpoint |
| `resource "type" "name" {}` | 创建并管理一个云资源，进入 state |
| `data "type" "name" {}` | 只读查询已有资源，不管理生命周期 |
| `variable "name" {}` | 定义输入变量 |
| `output "name" {}` | 导出值给人和 CI |
| `locals {}` | 定义模块内局部值 |
| `module "name" {}` | 调用子模块（source/version/输入） |

#### 块的结构：标签、参数、嵌套块

```hcl
resource "alicloud_instance" "worker" {   # 资源类型 + 资源本地名字
  count = var.worker_count                # 参数：键 = 表达式

  data_disks {                            # 嵌套块：值是结构化配置
    size     = var.worker_data_disk_size
    category = "cloud_essd"
  }
}
```

- **参数**：`键 = 表达式`。字符串加引号，数字/布尔不加；列表 `[...]`、对象 `{...}`；
- **嵌套块**：块里再套块，表示一组结构化配置，如 `data_disks`、`variable` 里的 `validation`；
- **表达式**：引用（`var.*`、`local.*`、`data.*`、资源属性）、字符串插值 `${...}`、函数（`cidrhost`（网段内算出主机 IP）、`merge`、`toset`、`templatefile`（读取外部模板文件渲染））、条件与 `for` 表达式。

#### 元参数详解：控制"怎么创建"

元参数（meta-argument）是 **Terraform 核心定义的参数**，不发给云平台api

| 元参数 | 作用 | 实例地址形态 |
| ---- | ---- | ---- |
| `count` | 按数量创建 N 个实例 | `alicloud_instance.master[0]` |
| `for_each` | 按 key 创建，每个 key 一个实例 | `...entry_slb_health_check["22"]` |
| `depends_on` | 显式声明"引用表达不了"的依赖 | — |
| `lifecycle` | 生命周期行为（嵌套块） | - |

**`count`：按数量复制**

```hcl
resource "alicloud_instance" "master" {
  count         = var.master_count
  instance_name = "${local.name_prefix}-master-${count.index + 1}"
}
```
- `count`：设置为 `var.master_count`，代表循环创建这么多台 master 节点。
- `count.index`：当前这一个实例的下标，**从 0 开始**。

例子：`master_count = 3`

- 第 1 台：`count.index = 0` → `+1` 之后名字是 `xxx-master-1`
- 第 2 台：`count.index = 1` → `xxx-master-2`
- 第 3 台：`count.index = 2` → `xxx-master-3`

**`for_each`：按 key 复制**

```hcl
resource "alicloud_security_group_rule" "entry_slb_health_check" {
  for_each   = toset(["22", "30003", "30080"])
  port_range = "${each.value}/${each.value}"
}
```

- 接受 map 或"字符串集合"；集合里 `each.key == each.value`；
- key 必须在 plan 阶段已知，不能依赖 apply 之后才出现的值。

**`depends_on`：显式依赖，最后手段**

大多数依赖已经由引用自动建立（`vpc_id = alicloud_vpc.this.id`）。只有"看不见的依赖"才需要它。

```hcl
resource "alicloud_instance" "worker" {
  # 显式依赖：必须等 ram 角色绑定完成后，再创建 ECS 实例
  # 保证实例启动时已经挂载好 RAM 角色，具备对应权限
  depends_on = [alicloud_ecs_ram_role_attachment.csi]
}#
```

**`lifecycle`：生命周期行为，最后手段**
```hcl
resource "alicloud_instance" "master" {
  # ...
  lifecycle {
    ignore_changes = [tags]
    create_before_destroy = true
    prevent_destroy = true
  }
}
```
1. **`ignore_changes`**：线上被外部改了某些字段，TF 不要把它改回去
2. **`create_before_destroy`**：先新建，成功之后再删旧（适合尽量不停服务）
3. **`prevent_destroy`**：保险锁，阻止意外 destroy（删库、删实例）,但是依旧可以在控制台删除

#### `id` 是什么，为什么处处都用它

每个 resource 实例都有一个 `id`，由 provider 在创建后写入 state，是云上资源的唯一标识（VPC 是 `vpc-xxx`、ECS 是 `i-xxx`、EIP 是 `eip-xxx`；有些资源是 provider 拼的复合 ID）。

它的作用

1. **建立引用与依赖**：`vpc_id = alicloud_vpc.this.id` 让 Terraform 知道"先建 VPC 再建交换机"，销毁时反序；
2. **管理真实资源**：refresh/plan/apply/destroy 都靠 state 里的 `id` 找到云上对象，调 API 读取、更新或删除；
3. **导入存量资源**：`terraform import <资源地址> <id>` 把已存在的资源纳入 state 管理。

### State：代码与真实资源之间的账本

`terraform.tfstate` 是 Terraform 的"记忆"：它把配置里的资源地址（如 `alicloud_vpc.this`）映射到云上的真实 ID（如 `vpc-bp1...`）和属性（IP、状态等）。没有它，Terraform 只知道"你想要什么"，不知道"现在已经有什么"，就算不出差异。

它至少干四件事：

- **映射**：知道 `alicloud_vpc.this` 对应云上哪个 VPC；
- **算 diff**：plan 时用刷新后的 state 和配置对比，得出要创建/修改/删除什么；
- **存计算属性**：`id`、`public_ip`、`address` 这类云上返回的值存在 state 里，供其他资源引用；
- **协作**：远端 backend 统一存 state 并加锁，避免两个人同时 apply。

#### state 和真实资源对不上怎么办

先跑 `terraform plan`，看它想干什么，再按现象处理：

| 现象 | 常见原因 | 处理 |
| ---- | ---- | ---- |
| 云上资源还在，plan 却要重建 | state 丢失、资源地址变了 | 地址变了用 `terraform state mv old new`；state 里没有它用 `terraform import <资源地址> <id>` |
| 云上有资源，plan 完全不认识 | 资源是手工/别人创建的，未纳管 | `terraform import` 纳入 state，再 plan 对齐 |

### 逐文件拆解

#### versions.tf：先把版本钉死

```hcl
# terraform/versions.tf
terraform {
  required_version = ">= 1.6.0" 

  required_providers {
    alicloud = {
      source  = "aliyun/alicloud"
      version = "1.294.0"            #阿里云provider，固定用 `1.294.0`
    }
    local = {
      source  = "hashicorp/local"
      version = "2.5.2"
    }
  }

}
```

#### variables.tf + terraform.tfvars：所有可变项集中

变量层是这套代码的"参数面板"：规格、数量、网段、计费方式全在 `variables.tf`，具体取值在 `terraform.tfvars`

**validation：把错误挡在 plan 之前**：

```hcl
# terraform/variables.tf（节选）
variable "master_count" {
  description = "控制节点数量（etcd 要求奇数，3 为最小高可用）"
  type        = number
  default     = 3

  validation {
    condition     = var.master_count % 2 == 1 && var.master_count >= 3
    error_message = "master_count 必须是 >= 3 的奇数。"
  }
}
```

#### main.tf：provider、locals、data source
**基础配置层 ，不放任何资源。配置 provider、定义全局 locals、声明只读的 data source。**
```hcl
# terraform/main.tf（节选）
provider "alicloud" {
  region                  = var.region
  shared_credentials_file = "<本机 aliyun CLI 凭证文件>"
  profile                 = "default"
}

locals {
  name_prefix = "micro-bl"
  az          = var.availability_zone != "" ? var.availability_zone : data.alicloud_zones.this.zones[0].id

  # 固定私网 IP：master 从 .10 起、worker 从 .20 起
  master_private_ips = [for i in range(var.master_count) : cidrhost(var.vswitch_cidr, 10 + i)]
  worker_private_ips = [for i in range(var.worker_count) : cidrhost(var.vswitch_cidr, 20 + i)]

  common_tags = merge(var.tags, { managed-by = "terraform" })
}

# 同可用区选型：按 worker 规格 + ESSD + 可建交换机过滤
data "alicloud_zones" "this" {
  available_instance_type     = var.worker_instance_type
  available_disk_category     = "cloud_essd"
  available_resource_creation = "VSwitch"
}

data "alicloud_images" "ubuntu" {
  owners      = "system"
  name_regex  = var.image_name_regex            #正则匹配镜像名称，例如匹配 ubuntu。
  most_recent = true
}
```

#### network.tf：网络与安全组

资源链：`VPC → 交换机 → 安全组 → 安全组规则`，后一个直接引用前一个的 `.id`，依赖关系由引用自动建立。

```hcl
# terraform/network.tf（节选）
resource "alicloud_vpc" "this" {
  vpc_name   = "${local.name_prefix}-vpc"
  cidr_block = var.vpc_cidr
  tags       = local.common_tags
}

resource "alicloud_vswitch" "this" {
  vswitch_name = "${local.name_prefix}-vsw"
  vpc_id       = alicloud_vpc.this.id
  cidr_block   = var.vswitch_cidr
  zone_id      = local.az
  tags         = local.common_tags
}
```

规则用 `for_each = toset([...])` 批量生成，避免复制粘贴：

```hcl
# terraform/network.tf（节选）
resource "alicloud_security_group_rule" "entry_slb_health_check" {
  for_each = toset(["22", "30003", "30080", "30081", "30082", "30300", "30333", "30400", "30900"])

  type              = "ingress"
  ip_protocol       = "tcp"
  port_range        = "${each.value}/${each.value}"
  priority          = 6
  security_group_id = alicloud_security_group.this.id
  cidr_ip           = "100.64.0.0/10"         #这是阿里云官方的 SLB 健康检查源地址段，放行这个网段，CLB负载均衡才可以发健康探测包进来，判断后端服务是否正常
}
```

#### instances.tf：造机器

master 和 worker 各一个 `alicloud_instance` 资源，用 `count` 控制数量：

```hcl
# terraform/instances.tf（节选）
resource "alicloud_instance" "master" {
  count = var.master_count

  instance_name   = "${local.name_prefix}-master-${count.index + 1}"
  host_name       = "k8s-master-${count.index + 1}"
  image_id        = data.alicloud_images.ubuntu.images[0].id
  instance_type   = var.master_instance_type
  vswitch_id      = alicloud_vswitch.this.id
  security_groups = [alicloud_security_group.this.id]
  private_ip      = local.master_private_ips[count.index]
  key_name        = alicloud_key_pair.this.key_pair_name

  spot_strategy    = var.master_spot_strategy
  spot_price_limit = var.master_spot_strategy == "SpotWithPriceLimit" ? var.spot_price_limit : null

  system_disk_category = "cloud_essd"
  system_disk_size     = var.master_system_disk_size
  tags                 = merge(local.common_tags, { role = "control-plane" })
}
```

```hcl
# terraform/instances.tf（节选）
resource "alicloud_instance" "worker" {
  count = var.worker_count
  # ...
  private_ip = local.worker_private_ips[count.index]

  spot_strategy = var.worker_spot_strategy   

  system_disk_category = "cloud_essd"
  system_disk_size     = var.worker_system_disk_size

  data_disks {
    name                 = "${local.name_prefix}-data-${count.index + 1}"
    size                 = var.worker_data_disk_size
    category             = "cloud_essd"
    encrypted            = true
    delete_with_instance = true
  }

  tags = merge(local.common_tags, { role = "worker" })
}
```

#### eip.tf + slb.tf：入口怎么组织

入口有两套，职责不同：

- **内网 apiserver CLB**：三台 master 做后端，kubeadm 的 `controlPlaneEndpoint` 指向它；EIP 绑在它上面，对外提供 `EIP:6443`（kubectl）、`EIP:22`（SSH）
- **公网 SLB**：`443 → 30443`，后端是所有节点，TLS 在 Istio Gateway 终结，浏览器和 Cloudflare 回源走这里。

```hcl
# terraform/slb.tf（节选）
locals {
  apiserver_endpoint = "${alicloud_slb_load_balancer.apiserver.address}:6443"
}

resource "alicloud_slb_listener" "apiserver" {
  load_balancer_id          = alicloud_slb_load_balancer.apiserver.id
  protocol                  = "tcp"
  frontend_port             = 6443
  backend_port              = 6443
  scheduler                 = "wrr"
  health_check              = "on"
  health_check_type         = "tcp"
  health_check_connect_port = 6443
}

resource "alicloud_slb_backend_server" "apiserver" {
  load_balancer_id = alicloud_slb_load_balancer.apiserver.id

  dynamic "backend_servers" {
    for_each = alicloud_instance.master[*].id
    content {
      server_id = backend_servers.value
      weight    = 100
    }
  }
}
```

```hcl
# terraform/eip.tf（节选）
resource "alicloud_eip_association" "entry" {
  allocation_id = alicloud_eip.entry.id
  instance_id   = alicloud_slb_load_balancer.apiserver.id
}
```

#### ram.tf：云上身份，别把 AK 放进集群

阿里云 CSI 要调 ECS OpenAPI 创建/挂载云盘。做法不是把 AccessKey 塞进 Secret，而是给 worker 绑定 RAM 角色，Pod 通过实例元数据拿 STS：

```hcl
# terraform/ram.tf（节选）
resource "alicloud_ram_role" "csi" {
  role_name   = "${local.name_prefix}-csi"
  description = "RAM role for Alibaba Cloud CSI disk driver"

  assume_role_policy_document = jsonencode({
    Version = "1"
    Statement = [{
      Effect = "Allow"
      Action = "sts:AssumeRole"
      Principal = { Service = ["ecs.aliyuncs.com"] }
    }]
  })

  force = true
}

resource "alicloud_ecs_ram_role_attachment" "csi" {
  count = var.worker_count

  instance_id   = alicloud_instance.worker[count.index].id
  ram_role_name = alicloud_ram_role.csi.role_name
}
```

> 这里用 `count` 而不是 `for_each`：`for_each` 的键必须在 plan 阶段确定，而实例 ID 要 apply 之后才知道；`count` 按下标引用就没这个问题。

#### inventory.tf：把机器交给 Ansible

这是整套代码里唯一的"跨工具接口"——用 `local_file` + `templatefile` 渲染 Ansible inventory：

```hcl
# terraform/inventory.tf（节选）
resource "local_file" "ansible_inventory" {
  filename = "${path.module}/../ansible/inventory/hosts.ini"

  content = templatefile("${path.module}/templates/inventory.tpl", {
    masters = [
      for i in range(var.master_count) : {
        name       = "k8s-master-${i + 1}"
        public_ip  = alicloud_instance.master[i].public_ip
        private_ip = local.master_private_ips[i]
      }
    ]
    workers = [
      for i, ip in alicloud_instance.worker[*].public_ip : {
        name       = "k8s-worker-${i + 1}"
        public_ip  = ip
        private_ip = local.worker_private_ips[i]
      }
    ]
    apiserver_endpoint = local.apiserver_endpoint
    entry_ip           = alicloud_eip.entry.ip_address
  })
}
```

模板本身是带循环的 INI：

```jinja
{# terraform/templates/inventory.tpl（节选） #}
[masters]
%{ for m in masters ~}
${m.name} ansible_host=${m.public_ip} private_ip=${m.private_ip}
%{ endfor ~}

[workers]
%{ for w in workers ~}
${w.name} ansible_host=${w.public_ip} private_ip=${w.private_ip}
%{ endfor ~}

[all:vars]
ansible_user=root
ansible_python_interpreter=/usr/bin/python3
apiserver_endpoint=${apiserver_endpoint}
entry_ip=${entry_ip}
```

#### outputs.tf：人/CI 的出口

```hcl
# terraform/outputs.tf（节选）
output "entry_eip" {
  description = "统一公网入口 EIP（SSH/kubectl/NodePort、证书 IP SAN 都指向它）"
  value       = alicloud_eip.entry.ip_address
}

output "apiserver_endpoint" {
  description = "控制面入口（内网 CLB host:port）"
  value       = local.apiserver_endpoint
}
```

output 不是给 Terraform 自己用的，是给 `terraform output`、CI 流水线和人看的——比如证书 IP SAN、Harbor externalURL、`REPLACE_WITH_SERVER_IP` 的替换值，都从这些输出取。

### 文件之间怎么配合：变量流 + 依赖图

```mermaid
flowchart LR
    TFV[terraform.tfvars] --> VAR[variables.tf]
    VAR --> MAIN[main.tf<br/>locals + data source]
    MAIN --> NET[network.tf<br/>VPC / 交换机 / 安全组]
    NET --> INS[instances.tf<br/>ECS / 数据盘 / 密钥对]
    INS --> ENTRY[eip.tf + slb.tf<br/>EIP / CLB / SLB]
    INS --> RAM[ram.tf<br/>RAM 角色]
    INS --> INV[inventory.tf]
    ENTRY --> INV
    INV --> ANS[ansible/inventory/hosts.ini]
    INS --> OUT[outputs.tf]
```

三条规则看懂这张图：

1. **变量从 `variables.tf` 流向资源**：`terraform.tfvars` 只负责填值，不参与逻辑；
2. **跨文件引用靠资源地址**：`instances.tf` 用 `alicloud_vswitch.this.id`，`slb.tf` 用 `alicloud_instance.master[*].id`，`inventory.tf` 用实例的 `public_ip`——引用即依赖，Terraform 据此建 DAG，**跟文件名和书写顺序无关**；
3. **改一处，全链路联动**：`worker_count` 从 3 改成 4 → 新建 worker + 更新 SLB 后端组 + 重新渲染 inventory + 更新 outputs，一次 `apply` 全完成。

### 常用命令

```bash
cd project-infra/terraform

terraform init                 # 下载 provider、初始化 backend
terraform validate             # 语法/变量校验
terraform plan                 # 预览变更 -+~代表资源的变更
terraform apply                # 按计划创建/修改资源
terraform output               # 查看 EIP/SLB/IP 等输出
```

排障/运维常用：

```bash
terraform show                                # 查看 state 中的资源详情
terraform destroy                             # 释放全部云资源（演示结束必做）
```

## 小结
- **Terraform 造机器**：声明式描述云资产，state 记录真实世界，apply 按依赖图落地，destroy 干净收尾；
- **Ansible 配机器**：inventory 定义"对谁做"，playbook 定义"按什么顺序做"，role/task 定义"做什么"，变量和模板让同一份代码适配不同节点；
- **两者的接口只有一个 inventory 文件**：Terraform 生成它，Ansible 消费它；。

一句话：**IaC 不是"把命令写成脚本"，而是把"期望状态"和"真实世界"的差异交给工具去收敛——Terraform 收敛云资源，Ansible 收敛机器配置。**