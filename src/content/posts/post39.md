---
title: mysql
published: 2026-10-19T23:11:23+08:00
description: 从 B+ 树与索引、Buffer Pool、日志与事务，到锁、集群、备份与慢查询治理，一次讲透 MySQL 的底层原理与生产实践
image: './images/a39.avif'
tags: [数据库,中间件]
category: '计算机技术'
draft: false
lang: '中文'
---



## 选型定位 【够用】

按数据模型分三大类：

- **关系型**（MySQL）：二维表 + 外键 + SQL，核心承诺是 ACID——要么全成要么全败，断电不丢。订单、账务、用户资料的主存储。
- **NoSQL**：文档型（MongoDB，字段可变、免 DDL）、键值型（Redis，内存微秒级）、图数据库（Neo4j，多跳关系）。
- **时序库**（InfluxDB、Prometheus）：追加写 + 按时间范围扫，靠时间分区和高压缩比换吞吐。

选型的本质是拿业务的数据形状去匹配各家最擅长的部分。MySQL 的优势是生态成熟、运维人才多、中间件和云产品最全，是绝大多数团队的实际选择——本文只讲它。

## MySQL 架构总览 【必掌握】

MySQL 分两层，这条分界线决定了后面所有机制的位置：

- **Server 层**：连接器（握手、认证、权限）、分析器（词法语法）、优化器（成本估算选索引和 join 顺序）、执行器（按计划调引擎接口）。binlog 也在这层。
- **存储引擎层**：数据的存取、索引、事务、锁全部由引擎实现。引擎可插拔、表级指定（`ENGINE=InnoDB`），但生产上基本只有 InnoDB——它是唯一同时具备事务、行锁、MVCC、crash-safe 的通用引擎。

连接模型要记住一条：**MySQL 是每连接一线程**。`max_connections` 打满后新连接直接报 `too many connections`；空闲连接靠 `wait_timeout` 回收，应用侧必须用连接池。

## 数据怎么存：表空间、段、区、页 【够用】

每张表一个 `.ibd` 文件。文件内部不是"一张平铺的表"，而是三级分配：

```text
表空间 .ibd
└─ 段 segment     每个索引 2 个（叶子段 + 非叶子段），另有回滚段
   └─ 区 extent   空间分配单位，1MB = 64 个连续的 16KB 页
      └─ 页 page   读写与缓存的最小单位，16KB
```

- **页（16KB）**：整个体系的地基，磁盘读写、Buffer Pool 缓存、redo、undo 全以页为单位——改一行数据，背后是整页的读写加日志。
- **区（1MB）**：InnoDB 向表空间申请空间的批量分配单位。1MB = 64 个连续的 16KB 页。区内 64 页物理地址连续；**区和区之间，不保证物理连续**。
- **段**：逻辑所有权容器，标记 “这一堆区 / 页属于这棵 B + 树的叶子 / 非叶子”

一个 B + 树索引会拆成独立的两个段分开管理：

1. **索引段（非叶子段 internal segment）**：存放 B + 树上层目录节点。节点数量少、增长慢，很少大范围顺序扫描。
2. **数据段（叶子段 leaf segment）**：存放聚簇索引真实行数据，也就是 B + 树底层有序链表。范围查询、全表扫描主要读取这部分，是顺序 IO 优化的核心。

> 除索引相关段之外，还有 undo 段、LOB 段等其他类型段。

### 段内部构成

段的页来源分为两种，由段内的 `inode entry` 统一管理：

- **碎片页 frag page**：最多 32 个独立零散页，不属于任何区。索引很小、总页数≤32 时优先分配碎片页，避免直接分配 1MB 的区造成空间浪费。
- **区 extent**：当段内页数超过 32 之后，不再分配碎片页，改为按完整 extent 申请空间。一个段可以持有大量区。

`inode entry` 维护该段所有区的三条双向链表：

- `FREE`：空闲区，页全部为空，可以分配写入
- `NOT_FULL`：区内还有空闲槽位，可以继续写入数据
- `FULL`：区已经写满，无法再写入新数据


```text
叶子段（一个索引的所有叶子页）
├─ 区 A：64 个连续页      ← 物理上一块 1MB
├─ 区 K：64 个连续页      ← 与区 A 不相邻，可能隔着几百 MB
└─ 区 Z：64 个连续页
```

所以"用顺序 IO 换随机 IO"的准确含义是：**扫一个区是 64 页连续读，跨区只跳一次**——不是整段连续，但比逐页随机读少几个数量级的寻道。自增主键顺序插入时，新叶子页从当前区里顺序取，物理位置也近似递增，这是"顺序写"在磁盘层面的真实含义。

### 数据页的内部结构

- **页头**：本页内部元数据。记录本页有效行数、B + 树层级 PAGE_LEVEL（叶子页为 0）、归属索引 ID
- **文件头**：页的全局定位信息。记录页号、所属表空间 ID以及上一个和下一个页的地址，串成双向链表
- **空闲空间**：页内尚未分配给行记录的空白区域。
- **用户记录（行）**：存放真实行数据。记录物理上乱序，依靠记录头里 `next_record` 偏移指针串联成按主键升序的单向链表；删除仅打 `deleted_flag`，不会立刻擦除磁盘数据。
- **页目录**：由多个 Slot 槽组成。每个槽对应一组连续有序记录（一般4~8条），槽保存该组内主键最大记录的页内偏移。查询时先二分槽数组定位所在分组，再在组内线性遍历查找。
- **文件尾**：崩溃恢复时和 File Header 信息比对，判断这个页是否完整刷入磁盘

### 目录页的内部结构
这里只写和数据也不同的地方：  
- **页头**：记录本页有效目录项数量、B + 树层级 PAGE_LEVEL（目录页层级大于0）、归属索引 ID
- **文件头**：目录页不会串联成双向链表
- **用户记录（目录项）**：存放路由目录项 `(key, 子页号)`。记录物理上乱序，依靠记录头里 `next_record` 偏移指针串联成按索引 key 升序的单向链表；删除仅打 `deleted_flag`，不会立刻擦除磁盘数据
- **补充**：目录页访问频率高，通常长期留在内存（Buffer Pool），对于数据页用到才加载进 Buffer Pool；很久不访问，会被 LRU 淘汰出去，回到磁盘。这种设计可以减少磁盘io

## B+ 树结构
- **索引**：索引是数据库为了加速查询，额外维护的一套有序数据结构（InnoDB 默认 B + 树），本质是空间换时间。
- **聚簇索引**：InnoDB 里一种索引组织方式，叶子节点：所有行数据。非叶子节点：主键值 + 页号，作为目录；其中主键值作为分界值，页号充当指针，例如（10，页A）即主键值小于10的去页A找(字符串类型是比较字典序)，然后进入页空间，还需要借助slot二分+线性遍历找到最终的行。
- **二级索引**：InnoDB 中除聚簇索引之外的索引，是独立的一棵 B + 树。它的叶子节点存放【索引列的值 + 主键值】，不存储完整行数据。非叶子节点存索引键的值 + 子页号
### 聚簇索引查找过程

![根页与中间目录页各含多条「键+页号」目录项逐层路由，整行数据沉在叶子层，叶子页间双向链表串联，橙色为查询 id=55 的路径](./images/mysql-btree.svg)

一次点查的页访问次数 = **树高**：3 层就是 3 个页——根页 → 中间目录页 → 叶子页。但"访问页"不等于"读磁盘"：

- **根页 + 中间目录页**：所有查询的必经之路，天然是热数据，常驻 Buffer Pool。接近 2000 万行的三层树里，非叶子页总共约 1250 个（≈20MB），再小的实例也装得下——这两次访问基本是纯内存操作。
- **叶子页**：不同 key 落在不同页，冷热不均，只有它可能真的读盘——**1 次随机 IO 读 16KB**；命中 Buffer Pool 就是 0 次。这就是"点查最多 3 次页访问、通常 1 次磁盘 IO"的由来。
- **逻辑读与物理读**要分开记：访问 Buffer Pool 算逻辑读，未命中落盘才算物理读；`Innodb_buffer_pool_reads / read_requests` 量的就是"页访问里有多少次真的到了磁盘"。一次随机读在 SSD 上约 0.1ms、HDD 约 5~10ms，差距全在这里。

#### 补充增删改过程  
过程大致相同吗，只是最后找到目标数据页时不同：  
- **增**：页内还有空闲空间：直接把记录插入页内有序位置。页满了：触发**页分裂**，新开一个索引页，把一部分记录挪到新页，上层非叶子节点要新增一条分界记录。
- **删**：InnoDB 不是立刻物理删除，先打删除标记，purge 线程后期清理。如果删除后数据页数据过少，则会尝试与相邻页合并，或者做**页收缩**（避免大量稀疏空页浪费空间）
- **改**：对于修改的记录里面包含普通二级索引键，那么需要先改变二级索引页，例如删除页A里面的数据，然后在页B新增数据，然后回表到聚簇索引找到对应数据页，修改其中的字段。
#### 哪些查询会走聚簇索引
- **主键等值 / 范围查询**：`WHERE id = 55`、`WHERE id BETWEEN 20 AND 60`、`WHERE id > 100`——从根页按目录项路由到叶子，一步定位。
- **主键排序 / 分页**：`ORDER BY id`、`LIMIT`——叶子层本身就是按主键有序的双向链表，顺序横走即可，不需要额外排序。
- **全表扫描**：没有可用索引时，优化器扫的就是聚簇索引的叶子层。
- **回表查询**：先在二级索引树里找到主键，再拿主键回聚簇索引取整行
- **按主键 UPDATE / DELETE / `FOR UPDATE`**：定位和加锁都发生在聚簇索引的叶子记录上。

#### 为什么单表一般以 2000 万行为界
```text
非叶子页：主键 8B + 子页号 4B + 记录头 ≈ 17B/条 → 一页约 1000 条（扇出 1000）
叶子页  ：16KB ÷ 1KB ≈ 16 行/页（假设一条记录1kb）
三层容量：1000 × 1000 × 16 ≈ 1600 万 ~ 2000 万行

叶子页数：2000 万 ÷ 16 ≈ 125 万个页（≈20GB 数据）
非叶子层：125 万 ÷ 1000 ≈ 1250 个页（≈20MB）→ 全部常驻内存毫无压力
```
一般来说，超过这个量级，树长到第 4 层，代价是两部分：  
- 每次点查多访问一个页；即便它还在内存，Buffer Pool 要扛的非叶子层也从 20MB 级涨到 200MB 级（2 亿行时），冷页开始多出随机 IO；
- 页分裂、DDL、备份、主从重放的体量都随行数线性上涨，行数越多，运维窗口越难做。

#### 数据库的优化
一般来说，绝大部分场景都不会采取**分库分表（复杂度过高，太难维护了）**，即便数据量很大了，也是先采取以下措施：  
1. **SQL 与索引**：慢查询治理、联合/覆盖索引、干掉深分页和索引失效。很多"数据量大"其实是"每次都扫全表"，先把扫描行数降下来，零架构成本。
2. **表结构瘦身**：TEXT/BLOB 等大字段、低频字段垂直拆到扩展表，行变短 → 单页装更多行、Buffer Pool 更省、扫描更快，收益常被低估。
3. **读写分离**：一主多从摊开读流量，主库专注写。只解决读瓶颈，不解决容量和写瓶颈，还要接受主从延迟。
4. **缓存**：Redis 挡热点读（详情、列表、计数），同时守住缓存与库的一致性，别让它变成第二份难维护的数据。
5. **冷热分离 / 归档**：订单、日志、消息只查近 N 个月，历史数据按月归档到归档表、对象存储或数仓，主表从亿级降到千万级，往往立竿见影。
6. **分区表**：逻辑一张表、物理多个文件，按时间 RANGE 分区；能分区裁剪，归档直接 `DROP PARTITION` 秒级完成。代价是跨分区查询、全局唯一索引受限。
7. **垂直扩容**：加内存、换 NVMe——单机还有余量时，这是总成本最低的一步。

这些仍然顶不住（单表几十亿行、写入超过单主 fsync 上限），**优先选分布式数据库**：  
- 例如TiDB内部是分片 + 多副本，但分片路由、跨节点事务、全局索引、扩缩容都由数据库自己完成，应用仍按单库单表写 SQL；
- 不用自己维护中间件、分片规则、数据迁移和一致性校验，出问题时排查链路也短；
- 代价是延迟略高、团队要学新栈，但总成本仍低于"自研分库分表 + 分布式事务 + 迁移平台"这一整套。

一句话：**分库分表解决的是"单机放不下"，不是"查询慢"**——先确认瓶颈是慢 SQL、IO 还是容量，再决定要不要动架构。

### 二级索引

#### 常见类型
- **普通索引** `INDEX idx_name(name)`：只为查询加速，最常见。
- **唯一索引** `UNIQUE INDEX uk_email(email)`：除加速外还承担唯一约束，写入要校验；允许多个 NULL。
- **联合索引** `INDEX idx_name_age(name, age)`：多列按顺序组成一个目录，同时服务多条件、排序和覆盖。
- **前缀索引** `INDEX idx_url(url(20))`：长字符串只索引前 N 个字符，省空间。
- **函数索引**（8.0+）`INDEX idx_month((DATE_FORMAT(created_at,'%Y-%m')))`：按表达式建，查询必须用同一表达式才能命中。
- **降序索引**（8.0）`INDEX idx_a_desc(a DESC)`：8.0 才真正生效，混合排序 `ORDER BY a ASC, b DESC` 才需要。

#### 通过二级索引查数据：两次 B+ 树

```sql
CREATE INDEX idx_name ON users(name);          -- 二级索引必须自己建
SELECT * FROM users WHERE name = '冯三';
```
1. **走 idx_name 树**：根页 → 中间页 → 叶子页，定位 `name='冯三'`。二级索引叶子只存 **(name, 主键)**，所以这一步拿到的是主键 `55`，拿不到整行。
2. **回表**：拿 `55` 回聚簇索引，再走一遍图里的路径：根页 `30 < 55 ≤ 60` → P2，中间页 `55 > 50` → 最右指针，叶子页命中 `(55, 冯三)`。
3. **返回整行**。一次查询 = 两棵 B+ 树各 3 次页访问；两棵树的叶子都不在 Buffer Pool 时，最坏 2 次随机 IO。

作为对比，不建索引只能全表扫（`type=ALL`）：从聚簇索引最左叶子页开始，沿 `FIL_PAGE_NEXT` 扫完整张表，每行判断 `name`。100 万行、1KB 行宽约 6 万个页——**O(N) 的页扫描对 O(log N) 的两棵树**，

但优化器不一定选二级索引：如果 `name='冯三'` 命中 10 万行，就要回表 10 万次随机 IO，比顺序全表扫更贵，优化器会主动放弃——这不是"索引失效"，是成本判断。**覆盖索引**能直接消除回表（见下）。此外，如果要查找的记录数量一个数据页存不下，会沿着数据页之间的双向链表往后面找。

#### 联合索引与最左前缀

```sql
CREATE INDEX idx_name_age_city ON users(name, age, city);
-- 等价于：先按 name 排，name 相同按 age 排，age 再相同按 city 排（联合索引值定分界，是依次字典序比较）
```
必须从最左列开始**连续**匹配：
```sql
SELECT * FROM users WHERE name='张三';                              -- ✅ 定位
SELECT * FROM users WHERE name='张三' AND age=20;                   -- ✅ 定位
SELECT * FROM users WHERE name='张三' AND age=20 AND city='北京';   -- ✅ 三列都用上
SELECT * FROM users WHERE age=20;                                   -- ❌ 直接跳过最左的 name。索引是先按 name 排序，age 的值分散在索引树各个地方，大概率全表扫描。
SELECT * FROM users WHERE name='张三' AND city='北京';              -- ⚠️ 跳过了 age。在 name = 张三 这一堆索引里，数据是按 age 排序的，city 跟着 age 散乱分布，city 无法用来定位缩小范围。
SELECT * FROM users WHERE name='张三' AND age>20 AND city='北京';   -- ⚠️ age>20 的这一大段索引记录内部，city 是无序的，不能用 city 去定位。只能扫 name = 张三、age>20 的全部索引记录，再过滤 city。
```

#### 前缀索引：长字符串的省空间方案

```sql
ALTER TABLE users ADD INDEX idx_email(email(10));   -- 只索引前 10 个字符
```
>不能覆盖（叶子节点只存有数据的前缀值，必须回表取完整值）、不能用于排序（前 10 字符有序 ≠ 完整字符串有序）。

#### 补充（不是二级索引）
- **覆盖索引**：查询要的列全在索引里，直接从二级索引返回。
- **索引下推**：比如联合索引（name,age,city），查询的时候只查询name和city，那么当获得所有张三的行数据后，再根据city决定是否回表，而不是回表之后再判断city

#### 索引失效的六种典型
1. **对索引列做函数/运算**：`WHERE DATE(create_time)='2026-01-01'`、`WHERE id+1=100`，改写成范围查询。
2. **隐式类型转换**：`user_id` 是 varchar 却写 `WHERE user_id=12345`;
3. **sql写错**：例如`LIKE '%abc'`这是后缀模糊查询，用不了前缀索引，`LIKE 'abc%'` 才是前缀模糊。
4. **不满足最左前缀**：见上。
5. **OR 一侧无索引**：整体退化为全表扫。
6. **优化器主动放弃**：区分度太低或回表太多，全表扫更便宜——不是"失效"，是成本判断。

### 用 EXPLAIN 验证索引
```sql
EXPLAIN SELECT name, age FROM users WHERE name = '张三' AND age = 20;
```
`EXPLAIN` 是优化器的"执行计划预览"，以下是重点看的输出字段：  
 **type**:
- `const`：主键 / 唯一索引等值，最多 1 行，最快
- `ref`：普通二级索引等值匹配
- `range`：范围查询 `> < between in`
- `index`：扫整个索引树（覆盖索引但全索引扫描，比全表好，但慢）
- `ALL`：全表扫描，**危险，优先优化**
**key**
- 非 null：用上了这个索引
- null：没走索引（失效 / 优化器放弃）
**rows**
- 预估扫描行数，优化器估算值
- 数值越小越好；本来只查几条，rows 几十万，说明索引有问题、区分度差
**Extra**
看额外信息，例如是否覆盖索引。

**索引不是越多越好**：每个索引都是独立的一份数据，写入时要同步维护，占空间、拖慢写入、干扰优化器。判断标准只有一条——**这条索引是否服务于确定的高频查询**。闲置与冗余索引建议及时删除
```sql
-- 查冗余索引（最左前缀那种，(a,b) 多余的 (a)）
SELECT * FROM sys.schema_redundant_indexes;
-- 查出长时间没被使用的闲置索引
SELECT * FROM sys.schema_unused_indexes;
```
```sql
-- 先记下这个索引怎么建，出事可以快速恢复
SHOW INDEX FROM 表名;
-- 优化器不再走这个索引，主键不能设置为 INVISIBLE，表没有主键时，第一个不为空的唯一索引不能设置为 INVISIBLE
ALTER TABLE t ALTER INDEX idx_a INVISIBLE;
-- 观察一段时间，发现服务没有任何异常就可以执行删除了
-- 显式在线DDL，避免锁
ALTER TABLE t DROP INDEX idx_a, ALGORITHM=INPLACE, LOCK=NONE;
```
如果设置为 `INVISIBLE`后，观察到有异常，则`ALTER TABLE t ALTER INDEX idx_a VISIBLE;`
**上述显式DDL作用**: `ALGORITHM=INPLACE`原地操作，不复制全表到临时表,`LOCK=NONE`即DDL 期间不加排他锁，业务 DML（select/insert/update/delete）正常执行，并不是所有DDL都支持`LOCK=NONE`。

## 内存：Buffer Pool 与两个加速器 【必掌握】

**Buffer Pool** 以页为粒度缓存数据。读先查内存；写只改内存副本变成脏页，由后台线程按 checkpoint 节奏异步刷盘——只要 redo log 在，脏页丢了也能恢复。这是"写内存、慢刷盘"扛高并发的底气。

生产上两个必调项：  
- **大小**：`innodb_buffer_pool_size` 默认 128M，必须调到实例内存的 50%~70%。监控看 `Innodb_buffer_pool_read_requests` 与 `Innodb_buffer_pool_reads` 的比值。
- **容器边界**：K8s 里跑 MySQL，buffer pool 加上连接内存、排序缓冲必须小于容器 memory limit，否则刷脏高峰被 OOMKilled，表现是数据库莫名重启。这是云原生环境最常见的 MySQL 事故。

**淘汰算法**是改造过的 LRU（最近最少使用）：链表分 young（热） / old（冷） 两段，新读入的页先进入 old 区，停留超过 `innodb_old_blocks_time` 后再次被访问才晋升 young。目的是防止一次全表扫描或备份任务把热点页全部冲刷出去。

两个加速器：

- **自适应哈希索引（AHI）**：引擎发现某些索引的页被等值查询反复命中，自动在 Buffer Pool 内建哈希条目（索引键值 -> 数据页位置），按索引聚合（即同一个索引的哈希条目其内部数据结构的标记相同）。当某些索引不再经常被用来查询，AHI会动态删除对应的哈希条目。
- **Change Buffer**：对于普通二级索引的增删改操作（属于盲写，不需要读取页内数据做对比校验），如果对应的索引页还在磁盘、没有加载进 Buffer Pool，不会立刻读取磁盘索引页执行物理修改，而是把这条变更操作记录在 **Change Buffer（属于 Buffer Pool 内部划分出的一块内存区域）**。等到后台 merge 线程空闲，或者后续有查询访问该索引页时，再把 Change Buffer 里缓存的操作合并到索引页。该机制不适用于唯一二级索引和聚簇主键索引：唯一二级索引写入前需要读取索引页校验重复；聚簇索引设计上本身不支持 Change Buffer。

### AHI的代价
1. AHI 需要维护哈希表，并发访问 AHI 要争抢锁；高并发读写场景容易出现自旋竞争，CPU 飙升、吞吐下降，这是最主要问题。
2. 有额外内存开销，哈希条目占用 Buffer Pool 内存。
3. 索引页发生修改（增删改）时，AHI 条目要同步维护、失效清理，增加额外开销。
4. 热点集中在同一个索引分区时，就算调大分区数，锁竞争导致的性能问题依旧突出。
**补充**： 调大`innodb_adaptive_hash_index_parts`分区大小，让请求按哈希值散落到不同分区，减少线程之间锁竞争的概率。但同时也会增加AHI占用的内存，并且如果大量请求还是打到同一个分区，那么AHI的性能问题依旧突出。
**mysql8.4+已默认关闭AHI，说明绝大部分场景不需要开这个，只有某些读多写少、以等值查询为主的特定场景看情况开启**

## 日志：undo、redo、binlog 与两阶段提交 【必掌握】

### Undo Log：回滚与 MVCC 的底座

Undo 记录反向操作，两个用途：事务回滚时改回去；支撑 MVCC——每行通过回滚指针串成版本链，快照读沿链找可见版本。purge 线程延迟清理不再被需要的旧版本。

**运维上最危险的是长事务**：只要事务不提交，它可能读到的旧版本就不能清理，undo 表空间无限膨胀。典型事故：报表功能在一个事务里嵌了半小时的慢查询，期间全库旧版本都无法回收，几百 GB 的盘几小时写满。处置顺序永远是先 kill 长事务止血，再谈清理。监控盯 `information_schema.innodb_trx` 的最长事务时长，不要等磁盘告警：

### Redo Log
**checkpoint**: 把内存里的脏页持久化到磁盘的过程。

Redo 是物理日志，记"某页的某偏移做了什么修改"。写入路径：修改数据 → Log Buffer（MySQL 内存）→ OS page cache → redo log 文件。它顺序写，速度是随机刷数据页的几十倍——业务提交时，只需要保证 redo log 落盘，不需要等待脏页刷盘。脏页交给 Checkpoint 后台慢慢刷。利用顺序写的优势，规避随机 IO 的慢。

落盘深度由 `innodb_flush_log_at_trx_commit` 决定：

| 值 | 行为 | 丢数据风险 | 适用 |
| --- | --- | --- | --- |
| 1（默认） | 每次提交都 fsync 到磁盘 | 不丢 | 生产标准 |
| 2 | 写到 OS page cache 即返回 | 宕机丢约 1 秒 | 可容忍少量丢失的批量导入 |
| 0 | 留在 Log Buffer 即返回 | 进程崩溃就丢 | 几乎不用 |

redo log 在事务提交时会刷到磁盘日志文件，保证日志本身持久化；但日志对应的脏数据页仍然留在 Buffer Pool，没有刷入磁盘数据文件。在脏页完成 Checkpoint 刷盘之前，这段 redo 日志不能被覆盖，否则宕机后丢失修改记录。当 redo 日志空间快要耗尽，就需要主动推进 Checkpoint 刷脏页，释放日志空间。redo log 设置过小，高写入下频繁触发刷脏，大量随机 IO 造成写入抖动，出现 CPU 空闲、TPS 上不去的现象。

### Binlog：Server 层的逻辑日志

与 redo 的物理记法相对：redo 记"某页某字节改成什么"（给自己崩溃恢复用），binlog 记"哪行数据变成了什么"（给别人用）。默认 `ROW` 格式，记录变更前后镜像；

三个关键参数：

- `sync_binlog=1`：每次提交 fsync binlog，配合 `innodb_flush_log_at_trx_commit=1` 确保数据不丢。
- `binlog_format=ROW`：不记录原始 SQL 语句，直接记录变更行的数据
- `binlog_expire_logs_seconds`：binlog 保留时长，**必须大于最长的从库断线恢复时间 + 备份周期**。

两个用途：**主从复制**和 **CDC（变更数据捕获）**。

```text
主库 dump 线程发出 binlog
   ↓
从库 IO 线程：原样接收，写成 relay log（不解码，只搬运）
   ↓
从库 SQL 线程：解析 relay log → 还原成行变更事件 → 执行
```

```text
MySQL 主库
  │ binlog dump（Canal 伪装成从库）
  ▼
Canal Server：二进制 binlog → 结构化行变更事件（表名、操作、前后镜像、位点）
  ▼
Kafka：变更消息进 topic
  ▼
下游：同步程序写 ES / 刷 Redis / 写其他库；Flink 做实时计算
```

### 两阶段提交：redo 与 binlog 的一致性

提交时：redo 进入 prepare → 写 binlog 并落盘 → redo 改为 commit。

崩溃恢复的裁决规则：redo 处于 prepare 且 binlog 完整 → 提交；binlog 不完整 → 回滚。如果没有两阶段提交，先写 redo 后写 binlog，崩溃时可能主库有新数据、binlog 没有，从库和备份就永远缺这一笔——主从数据分叉。

```sql
SET GLOBAL innodb_flush_log_at_trx_commit = 1;   
SET GLOBAL sync_binlog = 1;                     

START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- 底层：写 undo（反向"加回 100"）→ 改 Buffer Pool 里的页（页变脏）→ redo 追加进 Log Buffer
COMMIT;
-- 底层：redo prepare → binlog 写盘并 fsync → redo commit（两阶段提交）→ 此刻才返回成功
-- 所以提交只付两份顺序写的代价；.ibd 里的页仍是旧值，崩了靠 redo 重放，主从一致靠 binlog
```

## MVCC 是什么

MVCC是多版本并发控制，是 InnoDB 用来实现**快照读无锁、读写不阻塞**的一套机制。

> 核心定位：MVCC 的首要目标是提升并发性能，让读不阻塞写、写不阻塞读；同时借助 ReadView 可见性规则，实现 RC、RR 两种事务隔离级别。
> 注意：隔离级别是 SQL 标准，MVCC 是实现方案；不用 MVCC，单纯靠锁也能实现隔离，但是并发极低。

MVCC 只作用于**快照读**：普通不加锁 `SELECT`。
`UPDATE / DELETE / SELECT ... FOR UPDATE` 属于**当前读**，不走 MVCC，直接加锁读取最新版本。

### 三大核心组件：Undo Log + 版本链 + ReadView

#### 1. Undo Log

Undo Log 记录数据修改前的反向快照，有两个核心作用：

1. 事务回滚：事务失败时，用 undo 里的旧数据恢复；
2. 支撑 MVCC：保存历史版本，用来构建版本链，给快照读查询。

InnoDB 聚簇索引记录自带 3 个隐藏列：

- `trx_id`：最后修改这条记录的事务 ID
- `roll_pointer`：回滚指针，指向 undo log 中上一个旧版本
- `row_id`：无主键时自动生成的隐式主键

**版本链生成流程**
事务修改一行数据：

1. 先把修改前的数据拷贝写入 undo log；
2. 在原数据页写入新版本，新版本的 `trx_id` 设置为当前事务 ID；
3. 新版本的 `roll_pointer` 指向 undo 里的旧版本；
4. 多次修改同一行，不断生成新版本，依靠 `roll_pointer` 串联，形成单向版本链。

> 
> 最新版本在数据页，更早的历史版本依次串在 undo log 中。

#### 2. ReadView

ReadView 是快照读那一刻生成的逻辑视图，是一份逻辑快照，只记录快照时刻的事务状态，用来判断某个版本对当前事务是否可见。
四个字段：

- `m_ids`：生成快照时，所有活跃未提交读写事务的集合
- `min_trx_id`：m_ids 里最小的事务 ID
- `max_trx_id`：下一个将要分配的事务 ID（快照上限）
- `creator_trx_id`：创建这个 ReadView 的事务 ID

**可见性判断规则**（拿记录版本的 `trx_id` 和 ReadView 对比）

1. `trx_id == creator_trx_id`：自己修改的数据，可见；
2. `trx_id < min_trx_id`：事务在快照前已经提交，可见；
3. `trx_id >= max_trx_id`：快照开启之后才启动的事务，不可见；

#### 3. MVCC、Undo Log、ReadView 三者配合流程

快照读（普通 SELECT）完整流程：

1. 根据隔离级别生成 ReadView：
   - RC：**每一条 SELECT 执行时，新建一个 ReadView（语句级快照）**
   - RR：**事务中第一条 SELECT 生成 ReadView，整个事务复用（事务级快照）**
2. 读取聚簇索引上最新版本，取出它的 `trx_id`，走上面的可见性规则校验；
3. 如果版本可见 → 直接返回；
4. 如果版本不可见 → 通过 `roll_pointer` 跳到 undo log 里上一个历史版本，再次校验；
5. 沿着版本链向前循环查找，直到找到第一条符合可见规则的版本返回；整条链都不可见则返回空。

> 
> 一句话协作关系：
> **Undo Log 提供历史版本，搭建版本链；ReadView 提供可见性判断标准；MVCC 就是这套 “沿着版本链 + ReadView 筛选” 的整套机制。**

#### 4. 隔离级别

| 级别 | 脏读 | 不可重复读 | 幻读 |
| --- | --- | --- | --- |
| 读未提交 RU | 会 | 会 | 会 |
| 读已提交 RC | 不会 | 会 | 会 |
| 可重复读 RR（默认） | 不会 | 不会 | 快照读不会，当前读靠 Next-Key Lock 解决 |
| 串行化 | 不会 | 不会 | 不会 |

**读未提交（RU）**
不使用 ReadView、不做版本可见性校验，事务直接读取别的事务**还没有提交**的数据。别的事务回滚后，读到的数据就失效，也就是脏读。并发最高，但数据一致性完全没有保障，生产几乎不用。

**串行化（Serializable）**

放弃 MVCC 快照读，所有普通 SELECT 自动升级为当前读，全程加 Next-Key 锁，读写互相阻塞。事务只能串行执行，不存在并发带来的三类异常；代价是并发性能最差，适合强一致性、低并发场景。

**RC（读已提交）**  
同一个事务里先后两次查询，是两个不同时间点的快照。中间如果其他事务提交了修改 / 新增数据，第二次 SELECT 生成的新 ReadView 就能看见新数据 → **不可重复读**。
同时 RC 默认关闭间隙锁，其他事务可以在间隙插入新记录，所以**幻读也会发生**。
优点：快照生命周期短，undo 回收更快、并发比 RR 高；缺点是同一个事务内多次查询结果不一致。

**RR（可重复读）**
同事务多次快照读使用同一套可见性标尺，别的事务提交的修改对这个快照不可见，所以**不可重复读被解决**。
但 MVCC 的快照只能约束 “已经存在的行版本”，它拦不住别的事务**插入新行**：

- 快照读：查询只看快照，新插入的行不在快照范围内，快照读看不到，表现为无幻读；
- 当前读（update/for update）：走锁机制，没有快照保护，如果只有记录锁，别的事务依然可以插入，因此 InnoDB 引入 **Next-Key Lock（记录锁 + 间隙锁）** 锁住整个区间，阻止插入，才在当前读场景下消除幻读。

> 
> 一句话区分：RR 的快照读靠 MVCC 规避幻读现象；当前读没有快照保护，靠 Next-Key 锁防止幻读。
## 锁【必掌握】
### MDL（元数据锁）
每个 DML 操作都会给表加 MDL 读锁，DDL 要加 MDL 写锁。读锁和写锁都可以支持并发，但是读锁和写锁互斥，也就是对于同一张表，DML和DDL不能同时执行，为了避免DDL时，表不会发生更改。

```sql
-- 会话 A（忘了提交的长事务）
START TRANSACTION;
SELECT * FROM orders WHERE user_id = 1;   -- 拿到 orders 的 MDL 读锁，不提交就一直持有

-- 会话 B（DBA 改表）
ALTER TABLE orders ADD COLUMN remark VARCHAR(255);
-- 要 MDL 写锁 → 卡住等 A；同时 B 之后的所有 SELECT 也要 MDL 读锁 → 全排在 B 后面
```
### 行锁

**定义**：行锁是 InnoDB 加在**索引记录**上的锁，粒度是某条索引项，作用是并发事务修改同一行时互不覆盖。其生命周期是**整个事务**。核心认知：**行锁锁的是索引，不是数据行**——只有走索引才能精确加锁；SQL 没有可用索引时，InnoDB 只能全表扫描逐条加锁，实际等于锁住整张表，表现为"行锁变表锁"，这是生产上最隐蔽的一类锁等待来源。

```sql
-- user_name 无索引：聚簇索引上每条记录都会被加 X 锁，效果等同锁表
UPDATE orders SET status = 1 WHERE user_name = 'tom';
```

**当前读**：读取记录最新已提交版本，并且读取时就加锁的读方式。不走 MVCC 快照，直接读聚簇索引上的最新版本。

- 触发语句：`UPDATE / DELETE / INSERT`、`SELECT ... FOR UPDATE / FOR SHARE`
- 所有写操作本质都是当前读——必须先读到最新值才能算新值，否则会丢失更新
- 锁模式只有两种：**S 锁**（共享，`FOR SHARE`）和 **X 锁**（排他，`FOR UPDATE` /INSERT/ UPDATE / DELETE）

行锁分两个维度看：**锁多大范围**（记录锁 / 间隙锁 / 临键锁，行级）和**锁的意图与模式**（意向锁是表级标记，S / X 是行级模式）。

#### 1. 记录锁、间隙锁、临键锁（按锁定范围）

InnoDB 的锁加在索引上，按锁住的索引区间分三种：

| 类型 | 锁住的范围 | 出现条件 |
| --- | --- | --- |
| 记录锁 Record Lock | 单条索引记录 | 唯一索引（含主键）等值查询且记录存在 |
| 间隙锁 Gap Lock | 两条记录之间的**开区间** `(a, b)`，不锁记录本身 | 等值未命中；非唯一索引等值命中后锁住最后一条匹配记录之后的间隙 |
| 临键锁 Next-Key Lock | 记录锁 + 记录之前的间隙，**左开右闭** `(a, b]` | RR 下范围查询、非唯一索引扫描的默认形态 |

假设表里 id = 5、10、15、20：

```sql
-- 唯一索引等值且命中 → 退化成记录锁，只锁 id=10 这一条
SELECT * FROM t WHERE id = 10 FOR UPDATE;

-- 唯一索引等值但未命中 → 退化成间隙锁 (10,15)，防止别人插入 12
SELECT * FROM t WHERE id = 12 FOR UPDATE;

-- 范围查询 → 全部是临键锁：(5,10]、(10,15]、(15,20]、(20,+∞)
SELECT * FROM t WHERE id >= 10 FOR UPDATE;
```

- **记录锁**：只锁一条索引记录。唯一索引等值命中时临键锁退化为记录锁——唯一值不可能重复插入，没必要再锁间隙。
- **间隙锁**：只锁 `(a, b)` 这段空隙，**不锁任何已存在的记录**，唯一作用是拦住往间隙里的 INSERT，所以它不阻塞读，也不阻塞其他间隙锁（两个事务可以同时持有同一个间隙锁）。防幻读靠的正是它；副作用是"间隙锁不互斥、却都挡插入"，互相等待就成了间隙锁死锁（见后文死锁二）。
  - 插入意向锁（Insert Intention Lock）是间隙锁的特殊形态：INSERT 前对插入位置加的锁，多个插入意向锁只要位置不同就互不冲突，但和别人的间隙锁范围重叠就会被挡住。
- **临键锁**：`记录锁 + 记录左边的间隙`，即 `(a, b]`，既锁已有记录、又锁间隙。它是 RR 下范围查询的默认形态，也是当前读能防幻读的根本原因。RC 下间隙锁关闭、只加记录锁，所以 RC 的当前读拦不住幻读。

> 记忆锚点：**记录锁锁记录、间隙锁锁空隙、临键锁两样都锁**；等值命中唯一索引 → 记录锁，等值未命中 → 间隙锁，范围查询 → 临键锁。

#### 2. 意向锁（表级标记）

意向锁是**表级锁**，不是行锁，只是行锁的附属标记。存在的唯一目的：**让想加表锁的事务不用逐行检查行锁**。

- 给某行加 S 锁之前，先在表上加 **IS（意向共享锁，Intention Shared）**
- 给某行加 X 锁之前，先在表上加 **IX（意向排他锁，Intention Exclusive）**
- 意向锁之间**全部兼容**，只和表级 S / X 锁冲突

```text
事务 A: UPDATE t SET ... WHERE id = 5;   -- 行上加 X 锁，同时表上加 IX 标记
事务 B: LOCK TABLES t WRITE;             -- 请求表级 X 锁 → 看到表上有 IX → 直接阻塞
```

如果没有意向锁，B 判断"这张表能不能加表锁"就得逐行扫描确认有没有行锁——千万行的表根本无法接受。有 IX 后，一次表级检查即可。

#### 3. 共享锁 S / 排他锁 X（按锁模式）

- **S 锁（共享锁）**：读锁。多个事务可对同一行同时持有 S；但多个事务不能同时持有X锁，持 S 期间不能改这一行。来源：`SELECT ... FOR SHARE`
- **X 锁（排他锁）**：写锁。持有 X 时其他事务的 S、X 请求全部阻塞。来源：`SELECT ... FOR UPDATE`、所有 `INSERT / UPDATE / DELETE`

兼容性只在**同一行**上判断，不同行的 S / X 互不影响。

生产上的典型坑——S 升级 X 死锁：

```sql
-- 事务 A: SELECT * FROM stock WHERE sku_id = 1 FOR SHARE;    -- 持 S
-- 事务 B: SELECT * FROM stock WHERE sku_id = 1 FOR SHARE;    -- 持 S，S 之间兼容
-- 事务 A: UPDATE stock SET num = num - 1 WHERE sku_id = 1;   -- 申请 X，等 B 释放 S
-- 事务 B: UPDATE stock SET num = num - 1 WHERE sku_id = 1;   -- 申请 X，等 A 释放 S → 死锁
```

所以"先共享读、再写"的悲观锁写法不如一步到位 `FOR UPDATE`；高冲突场景更该用乐观锁（版本号 / CAS）或 Redis 预扣。

**表级锁兼容矩阵**（IS / IX 是意向锁，S / X 是表级共享 / 排他锁）：

| 已持有 \ 请求 | IS | IX | S | X |
| --- | --- | --- | --- | --- |
| IS | 兼容 | 兼容 | 兼容 | 冲突 |
| IX | 兼容 | 兼容 | 冲突 | 冲突 |
| S | 兼容 | 冲突 | 兼容 | 冲突 |
| X | 冲突 | 冲突 | 冲突 | 冲突 |

> 一句话串起来：**意向锁是表级的"占位提示"，S / X 是行级的"通行规则"，记录锁 / 间隙锁 / 临键锁是 S 或 X 真正落在索引上的范围**。

### 死锁一：交叉更新（AB-BA）

最经典的一类。两个事务按相反顺序更新两行：

```text
事务 A: UPDATE accounts SET ... WHERE id=1;   -- 持有 id=1 的行锁
事务 B: UPDATE accounts SET ... WHERE id=2;   -- 持有 id=2 的行锁
事务 A: UPDATE accounts SET ... WHERE id=2;   -- 等 B
事务 B: UPDATE accounts SET ... WHERE id=1;   -- 等 A → 成环，死锁
```

InnoDB 检测到环后立刻回滚代价小的一方，报 `Deadlock found when trying to get lock`。生产上的典型场景：**批量转账/批处理任务没有约定加锁顺序**，并发跑两个批次就死锁。

解法：
- **约定全局加锁顺序**：批量操作按主键从小到大处理，从源头消灭环。这是最有效的办法。
- **拆小事务**：大事务持有锁时间长，更容易撞上。
- **应用侧重试**：死锁是正常现象，捕获错误码 1213 后重试（带随机退避），不要当成 bug 上报。
- 必要时降 RC 减少间隙锁参与。

### 死锁二：间隙锁 / 插入意向锁冲突

RR 隔离级别下，`UPDATE ... WHERE age=25`（age 无索引或非唯一索引）会锁住整个范围甚至全表间隙。两个事务各自持有一个间隙锁，然后都想插入同一个间隙：

```text
事务 A: SELECT * FROM t WHERE age BETWEEN 20 AND 30 FOR UPDATE;  -- 锁住间隙
事务 B: SELECT * FROM t WHERE age BETWEEN 20 AND 30 FOR UPDATE;  -- 也拿到间隙锁（间隙锁之间不互斥）
事务 A: INSERT INTO t(age) VALUES(25);  -- 插入意向锁，等 B 的间隙锁
事务 B: INSERT INTO t(age) VALUES(26);  -- 插入意向锁，等 A 的间隙锁 → 死锁
```

另一条高频路径是**唯一键冲突**：并发 `INSERT ... ON DUPLICATE KEY UPDATE` 或 `INSERT IGNORE` 同一批唯一键，先拿 S 锁再升级 X 锁，互相等待。还有 `REPLACE INTO` 在唯一索引冲突时的锁升级。

解法：

- **能用 RC 就用 RC**：没有间隙锁，第二类死锁基本消失。
- **避免无索引条件的大范围 UPDATE**：这是间隙锁死锁的温床。
- 唯一键冲突场景：改为"先查后插 + 捕获唯一键异常重试"，或串行化同一业务键的写入。
- 监控 `Innodb_deadlocks`，定期拉 `SHOW ENGINE INNODB STATUS` 的 `LATEST DETECTED DEADLOCK` 段分析。

### 死锁的检测与取舍

- `innodb_deadlock_detect=ON`（默认）：实时检测环，立刻回滚一方，代价是每次加锁都要做环检测，高并发下 CPU 开销可观。
- 关掉检测后靠 `innodb_lock_wait_timeout`（默认 50 秒）兜底——不推荐，等于把死锁变成慢等待。
- 超高并发热点行场景（如秒杀扣库存），关检测 + 短超时是一种极端取舍，但更该做的是把热点行拆开（库存分段）或改用 Redis 预扣。

### 排查手段

```sql
-- 当前事务与锁等待
SELECT * FROM information_schema.innodb_trx ORDER BY trx_started;
SELECT * FROM performance_schema.data_locks;      -- 8.0
SELECT * FROM performance_schema.data_waits;      -- 8.0 谁等谁
SHOW ENGINE INNODB STATUS\G                       -- 最近一次死锁现场
```

`SHOW ENGINE INNODB STATUS` 只看 `LATEST DETECTED DEADLOCK` 段，里面逐行列出两个事务各自持有什么锁、在等什么锁：

```text
*** (1) TRANSACTION: ... UPDATE accounts WHERE id=2      ← A 正在等的语句
*** (1) WAITING FOR THIS LOCK TO BE GRANTED: RECORD LOCK ... id=2
*** (2) TRANSACTION: ... UPDATE accounts WHERE id=1      ← B 正在等的语句
*** (2) WE HOLDS: RECORD LOCK ... id=1
-- 读法：A 等 id=2、B 等 id=1，而两条锁都已互持 → 成环，谁被 rollback 看 (2) TRANSACTION ... rolled back
-- 拿到"哪两条 SQL、哪两行"就能直接去改代码里的加锁顺序
```

线上处置顺序：找到持锁最长的事务 → 确认是否可 kill → `KILL <thread_id>` 止血 → 再分析 SQL 和索引。

## 一个写请求的完整链路 【必掌握】

以 `UPDATE users SET age = 21 WHERE id = 5;` 串起所有机制：

1. **连接器**：从连接池复用，只做权限确认。
2. **Server 层**：分析器解析，优化器发现 id 是主键、走聚簇索引，执行器拿计划。
3. **定位页**：B+ 树上找到叶子页，在 Buffer Pool 直接用，不在则从 `.ibd` 读入。
4. **加锁**：对 id=5 的索引记录加 X 锁（当前读）。
5. **写内存**：页内 age 从 20 改为 21，页变脏；同时写 undo（反向"改回 20"）。
6. **写 redo**：记入 Log Buffer；提交时按 `innodb_flush_log_at_trx_commit` fsync 到 redo 文件。
7. **两阶段提交**：redo prepare → binlog 落盘 → redo commit，客户端收到成功。
8. **此刻磁盘**：只有 redo 和 binlog 是新的，`.ibd` 还是旧值，脏页留在内存。
9. **后台刷脏**：Page Cleaner 按 checkpoint 节奏写回 `.ibd`。
10. **分发**：dump 线程把 binlog 推给从库和 Canal。

看懂这条链，所有结论各就各位：提交快因为只顺序写两份日志；断电不丢因为 redo/binlog 已落盘；数据页敢慢刷因为 redo 兜底；长事务危险因为 undo 版本链和 MDL 都被拖住。

## 慢查询治理 【必掌握】

慢查询难防的根源：SQL 是逻辑描述，快不快取决于优化器估算出的执行路径，估算错了就慢。所以排查顺序不是"上来加索引"，而是**找出最贵的 → 看它为什么走错路 → 纠正原因**。

### 第一步：把慢 SQL 捞出来

```ini
slow_query_log = ON
long_query_time = 1                  # 超过 1 秒记录，按业务 SLA 定
log_queries_not_using_indexes = ON   # 记录未走索引的（小表也会刷屏，慎开）
log_slow_admin_statements = ON
```

大库必上 `pt-query-digest` 做聚合分析：按"总耗时 = 次数 × 单次耗时"排序，**先治总耗时最高的，而不是单次最慢的**——一条 0.5 秒执行 10 万次的 SQL，危害远大于一条 10 秒执行 1 次的。

```bash
pt-query-digest /var/lib/mysql/*.slow.log > report.txt
# 输出三个关键段：Profile（按总耗时排序的 Top 10）、Header（整体统计）、每条 SQL 的
# 频次/平均耗时/扫描行数。先看 Profile 第一名，那就是本周的治理目标
```

### 第二步：看执行计划

`EXPLAIN` 的概念和四列读法见索引一章的"用 EXPLAIN 验证索引"，这里只对号入座到四类慢因：

### 四类慢因与对应解法

| 慢因 | 表现 | 解法 |
| --- | --- | --- |
| 无路可走 | type=ALL，key=NULL | 建索引；检查索引失效（函数、隐式转换、前导模糊、OR） |
| 有路估错 | rows 估算与实际差几个数量级 | `ANALYZE TABLE` 刷新统计信息；检查是否索引选择性问题 |
| 内存不够 | 时快时慢，排序/临时表溢出磁盘 | 调 `sort_buffer_size`、`tmp_table_size`；优先改 SQL 去掉排序 |
| 深分页 | `LIMIT 100000, 20` 越翻越慢 | 游标翻页（记住上页最大 id）；或延迟关联 |

深分页的两种写法：

```sql
-- 差：扫 100020 行扔掉 100000 行
SELECT * FROM orders ORDER BY id LIMIT 100000, 20;

-- 好一：游标翻页，代价与页深无关
SELECT * FROM orders WHERE id > 100000 ORDER BY id LIMIT 20;

-- 好二：延迟关联，先在索引上分页再回表
SELECT o.* FROM orders o
JOIN (SELECT id FROM orders ORDER BY id LIMIT 100000, 20) t ON o.id = t.id;
```

### 统计信息与优化器

优化器靠统计信息（索引基数 `cardinality`、数据分布）估算成本。`innodb_stats_persistent=ON` 时统计信息持久化，但大表在大量增删后仍会失真，表现为"昨天还好好的 SQL 今天走了全表扫"。处置：`ANALYZE TABLE` 手动刷新，或调整 `innodb_stats_auto_recalc`。MySQL 8.0 支持直方图（`ANALYZE TABLE ... UPDATE HISTOGRAM ON col`），对数据倾斜的列（状态、城市）效果明显。

```sql
-- 看优化器眼里这张表的"印象"：rows 是估算行数，cardinality 是索引区分度
SHOW TABLE STATUS LIKE 'orders'\G
SELECT * FROM information_schema.STATISTICS WHERE table_name = 'orders';

-- 印象失真（刚灌了 500 万行还没触发自动重算）就手动刷新
ANALYZE TABLE orders;
-- 底层：重采样叶子页更新统计信息，秒级完成、不锁表；之后优化器重新算成本，
-- 原本被误判成"全表扫更便宜"的 SQL 会自己走回索引
```

## 集群模式与高可用 【必掌握】

单机 MySQL 三个天花板：**容量**（数据/索引超过单盘）、**写入吞吐**（单主 fsync 上限）、**可用性**（主机挂了就没了）。集群解决的顺序也是这个顺序——先高可用，再容量和吞吐。

### 异步主从：一切的基础

主库把 binlog 推给从库，从库重放。三个线程：主库 dump 线程、从库 IO 线程（写 relay log）、从库 SQL 线程（重放）。

**异步复制的本质缺陷**：主库提交即返回，不等从库确认。主库宕机瞬间，未传出的 binlog 直接丢失——这是 RPO > 0 的来源。

复制延迟的来源要能背出来：

- 大事务（一次删百万行）要整段重放完才可见；
- 从库 SQL 线程单线程重放（并行复制可解，见下）；
- 从库硬件弱于主库、或从库还在跑报表；
- 无主键表的 ROW 复制，从库重放要全表扫描，一条 UPDATE 能卡几小时；
- 网络抖动、大表 DDL。

**并行复制**：5.6 按库并行，5.7 基于组提交（`slave_parallel_type=LOGICAL_CLOCK`），8.0 基于 write set（`binlog_transaction_dependency_tracking=WRITESET`）——按"事务修改的行是否冲突"并行重放，冲突的才串行，是效果最好的一档。前提是主库 `binlog_format=ROW`、表有主键。

**复制格式与参数基线**：`binlog_format=ROW`、`binlog_row_image=FULL`（CDC 需要前镜像）、`gtid_mode=ON`（切换的基础，不再依赖 binlog 文件名+位点）、`log_slave_updates=ON`（级联复制和切换必需）。

一套最小可用的搭建与验证：

```sql
-- 主库：开 GTID、建复制账号
SET GLOBAL gtid_mode = ON;
CREATE USER 'repl'@'%' IDENTIFIED BY 'StrongPass123';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';

-- 从库：指向主库（8.0 语法，SOURCE_* 取代了 MASTER_*）
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST = '10.0.0.11', SOURCE_USER = 'repl', SOURCE_PASSWORD = 'StrongPass123',
  SOURCE_AUTO_POSITION = 1;    -- GTID 自动找位点，不再手工记 mysql-bin.000003:154
START REPLICA;

-- 验证：两个 Running 都是 Yes 才算通，延迟看 Seconds_Behind_Source
SHOW REPLICA STATUS\G
```

底层对应开头那张三线程图：`SOURCE_AUTO_POSITION=1` 让从库把自己已执行的 GTID 集合报给主库，主库 dump 线程从差集开始发——断线重连、切换主库都靠这个机制，不再依赖"文件名+偏移量"这种易错的人工记法。

### 半同步复制：把 RPO 压到 0

`rpl_semi_sync_master_enabled` 打开后，主库提交事务要等至少一个从库确认收到 binlog 才返回。两种模式：

- `AFTER_COMMIT`（5.7 默认）：主库先提交，等确认。主库故障时客户端已收到成功的写可能丢失。
- `AFTER_SYNC`（8.0 推荐）：主库先等确认再提交，**无损复制**，RPO=0。

代价：从库全部失联时，主库在 `rpl_semi_sync_master_timeout`（默认 10 秒）后**降级为异步**继续写——可用性优先，这是半同步的隐藏妥协。严格无损要配合 `rpl_semi_sync_master_wait_for_slave_count=1` 并接受写阻塞。

开关与验证：

```sql
-- 主库（8.0 插件名从 master 改叫 source）
INSTALL PLUGIN rpl_semi_sync_master SONAME 'semisync_master.so';
SET GLOBAL rpl_semi_sync_master_enabled = 1;
SET GLOBAL rpl_semi_sync_master_timeout = 3000;   -- 从库 3 秒没确认就降级，别用默认 10 秒

-- 验证是否真在等从库：Rpl_semi_sync_master_tx_yes 应随提交增长
SHOW STATUS LIKE 'Rpl_semi_sync_master%';
```

底层：提交路径从"写完 binlog 就返回"变成"写完 binlog → 等某个从库回 ACK → 才返回"，多出来的一段就是网络 RTT——这就是写延迟上升的全部原因，也是 RPO=0 的全部成本。

### MGR：MySQL 原生组复制

MySQL 5.7.17 引入的官方高可用方案，基于 Paxos 变体（XCom）：

- 3 或 5 个节点组成组，**多数派可用**，少数派分区自动停止写入（防脑裂）。
- 事务在组内认证（certify）后广播，多数派确认即提交——**强一致**，RPO=0。
- 支持单主模式（默认，一个 PRIMARY 多个 SECONDARY）和多主模式（冲突检测，写冲突会回滚）。
- 内建故障检测与自动选主，不需要外部仲裁组件。
- InnoDB Cluster = MGR + MySQL Shell（部署管理）+ MySQL Router（读写路由）。

代价：**写放大**——每个事务要发到所有节点认证；网络延迟直接计入提交延迟，跨可用区部署时比单机慢一个量级；节点数建议 3/5，2 节点没有容错意义。

底层：所有写先在组内广播、拿到多数派（2/3）投票才返回——所以**任一节点宕机不丢已提交事务（RPO=0）**，但也意味着提交延迟 = 最慢的那次网络往返，这就是写放大的来源。

### PXC / Galera：同步多主

Percona XtraDB Cluster 基于 Galera，也是同步复制、多数派提交：

- 写可以在任意节点发起（多主），适合读多写少、需要就近写的场景。
- 认证在提交时做，冲突的事务直接失败（报 deadlock），应用必须能重试。
- 代价与 MGR 类似：写放大、对网络敏感、大事务会拖慢整个集群（流控 `flow_control` 频繁触发）。
- DDL 是"全节点同步执行"，大表改结构风险高。

### 切换与脑裂：比选型更重要的是纪律

自动切换的危险不在"提升从库"，而在两个裁决：**旧主真的死了吗**（网络分区下它可能还活着）和**什么时候切**（切早了误伤，切错了脑裂）。

脑裂后果：旧主和新主同时接受写入，数据永久分叉且无法自动合并。所以所有方案的守则都一样——**先确认旧主下线（关机/断网/fencing），再提升新主**。MGR 靠多数派投票天然防脑裂；传统主从靠 Orchestrator 的共识 + 外部 fencing。

应用侧配套：**永远只连 VIP / Service / Proxy，不写死实例地址**。切换换的是入口指向，应用无感——这一条是所有自动切换能落地的前提。

## 连接池与容量 【必掌握】

**为什么必须池化**：MySQL 每连接一线程，握手、认证、权限加载都是真实开销；连接数无节制增长会吃光内存和线程调度能力。池的本质是"少量真实连接 + 应用侧复用"。

**池不是越大越好**。总账 = 连接数 × 每连接内存，`max_connections` 打满时新连接直接报错。经验公式：

```text
连接数 ≈ CPU 核数 × 2 + 磁盘数
```

一个 8 核库配 20~30 个应用连接往往比配 200 个吞吐更高——连接多了，锁竞争和上下文切换反而拖慢。

**三个必须对齐的参数**：

- 应用池的 `maxLifetime` 要小于服务端 `wait_timeout`，否则拿到的是服务端已断开的死连接，报 `Communications link failure`。
- 池的 `minimumIdle` 不要太低，避免流量突增时大量新建连接。
- 服务端 `max_connections` 永远留余量给监控、备份和 DBA 登录——连接真打满时，你连诊断用的客户端都进不去。

**连接打满的排查**：

```sql
SHOW PROCESSLIST;   -- 看每条连接在干嘛：Sleep=空闲占坑，Query=正在执行，Locked=等锁
SELECT * FROM performance_schema.threads WHERE TYPE='FOREGROUND';
SELECT COUNT(*) FROM information_schema.processlist GROUP BY user, command;
```

典型现场与命令解读：

```text
mysql> SELECT count(*) FROM information_schema.processlist WHERE command='Sleep';
+----------+
| count(*) |
+----------+
|      198 |          ← 200 个连接里 198 条 Sleep：连接池配大了，不是查询慢
+----------+

mysql> SHOW PROCESSLIST;
| id | user | db   | command | time | state  | info |
| 21 | app  | shop | Query   | 302  | Sending data | SELECT ... WHERE age=25 |  ← 单条慢查询占了 5 分钟
```

`time` 列是关键：Sleep 很大 → 池开太多或泄漏；Query 的 time 很大 → 慢 SQL 占着连接。前者调池，后者治慢查询——**连接不够几乎从来不是连接数的问题**。

常见原因不是"连接不够"，而是慢查询占住连接不放、应用侧连接泄漏（忘了 close）、或事务未提交。

## 主从延迟与读写分离 【必掌握】

**为什么会有延迟**：复制是异步推送——主库提交成功就返回客户端，不等于从库已经收完并重放完。延迟来源是重放追不上写入：大事务、从库串行重放、网络抖动、从库硬件弱。

现场确认延迟在哪一环：

```sql
-- 主库：binlog 是否还在往外推（Position 一直在涨说明 IO 线程没断）
SHOW MASTER STATUS;

-- 从库：两个 Running + 秒数
SHOW REPLICA STATUS\G
-- Replica_IO_Running=Yes、Replica_SQL_Running=Yes 但 Seconds_Behind_Source 持续涨
--   → 不是断了，是 SQL 线程重放追不上，去主库查有没有大事务
-- Replica_IO_Running=No → 网络/账号问题，先修链路
```

**读写分离把延迟暴露给业务**：写完立刻读从库，可能读到旧值——"刚改完头像刷新还是旧的"这类工单多半是它。处理按场景分层：

- 能容忍旧值的（排行榜、列表页、历史查询）走从库；
- 不能容忍的（写后立刻读、支付结果、库存）强制走主库；
- 要彻底消除窗口用半同步（RPO=0），代价是写延迟上升。

工程实现上，**强制走主库**通常用注解或上下文标记（如 ShardingSphere 的 Hint），不要靠"延迟小于 X 秒就读从库"这类猜测——延迟是波动的，猜不准。

**一条边界必须记住**：复制不是备份。误删的数据会被原样同步到所有从库，恢复只能靠备份 + 日志回放。

## 备份与恢复 【必掌握】

### 四层备份，各管各的

| 层 | 手段 | 能恢复什么 | 代价 |
| --- | --- | --- | --- |
| 逻辑备份 | `mysqldump` | 单表、单库；可跨版本、可改结构 | 慢，大库小时级；恢复即重放 SQL |
| 物理备份 + 日志归档 | XtraBackup + binlog 归档 | **任意时间点（PITR）**、整实例 | 需持续归档，占对象存储 |
| 卷快照 | CSI VolumeSnapshot / 云盘快照 | 整卷，秒级，对业务影响小 | 一致性靠冻结，跨区受限 |
| K8s 资源 | Velero | 命名空间、工作负载、PVC、Secret | 不保证数据库内部一致性 |

分层用法：**日常误删靠 PITR，跨版本迁移用逻辑备份，卷级快速回滚用快照，集群灾难用 Velero**。四层不重叠，缺一层就有一种事故无解。

MySQL 侧的实操要点：

- `mysqldump --single-transaction` 用一致性快照，不锁表，但只对 InnoDB 有效；大库恢复是"重放 SQL"，慢到不可接受。
- **XtraBackup 是生产标准**：物理热备、不锁库、增量备份、支持流式传到对象存储。备份完要 `--prepare` 才能恢复。
- **PITR = 全量备份 + binlog 归档**：恢复到"误删前一秒"，靠 `mysqlbinlog --stop-datetime` 回放。binlog 保留时长必须覆盖备份周期。
- 从库备份可以减少主库压力，但要注意从库延迟导致的数据滞后。

一次完整的备份与"误删恢复"命令级示例：

```bash
# 1) 每天全量（走从库，主库零压力）
xtrabackup --backup --target-dir=/backup/full-$(date +%F) --host=slave1

# 2) 持续归档 binlog（保留 14 天，大于备份周期）
mysqlbinlog --read-from-remote-server --raw --stop-never repl@10.0.0.11 \
  --result-file=/backup/binlog/

# 3) 事故：14:05 误删了订单，恢复到 14:03:07（误删前一秒）
xtrabackup --prepare --target-dir=/backup/full-$(date -d yesterday +%F)
xtrabackup --copy-back --target-dir=/backup/full-$(date -d yesterday +%F)
mysqlbinlog --stop-datetime="2026-11-27 14:03:07" /backup/binlog/mysql-bin.000123 | mysql
```

`--prepare` 是 XtraBackup 特有的一步：备份拿到的是"当时各文件不一致的拷贝"，prepare 过程用 redo 把它推进到一致状态，才能 copy-back。缺了这步，恢复出来的库打不开。

### 几条不能省的纪律

- **备份必须演练**。没恢复过的备份等于没有备份——凭证过期、归档断档、备份文件是空壳，只有真恢复一次才暴露。至少季度一次，恢复到隔离环境验数据。
- **备份与数据分离**。不同盘、不同可用区、不同账号——集群级事故常常把存储一起带走。
- **复制不是备份**。一条 `DROP TABLE` 一秒内同步到所有从库。
- **必须答得出两个数**：RPO（最多丢多久数据，由归档频率决定）、RTO（恢复要多久，由备份方式和演练决定）。答不上，等于没有方案。

## 监控落地 【必掌握】

MySQL 走 exporter + Prometheus：

| | MySQL |
| --- | --- |
| exporter | `mysqld_exporter`（9104） |
| 采集方式 | `SHOW GLOBAL STATUS` / `VARIABLES` |
| 账号 | 只读监控账号 |

核心指标（每个都对应前文一种故障）：

```text
# 连接数水位：打满报 too many connections
mysql_global_status_threads_connected / mysql_global_variables_max_connections

# Buffer Pool 命中率：跌破 99% 说明随机读开始穿透磁盘
1 - mysql_global_status_innodb_buffer_pool_reads
  / mysql_global_status_innodb_buffer_pool_read_requests

# 主从延迟（版本不同前缀可能是 mysql_slave_status_ / mysql_replica_status_）
mysql_slave_status_seconds_behind_master

# 锁等待与死锁：突增说明有热点行或长事务
mysql_global_status_innodb_row_lock_waits
rate(mysql_global_status_innodb_deadlocks[5m])

# 长事务：undo 膨胀和 MDL 堵塞的源头，查 information_schema.innodb_trx
# 慢查询数：结合 slow_query_log 定位
```

告警排序按爆炸半径：**先接会让库停写的三条**——连接数打满、磁盘剩余天数、长事务堆积；**再接会让业务变慢的四条**——主从延迟、锁等待与死锁、Buffer Pool 命中率、慢查询数。阈值按自己的容量基线定，别抄网上的绝对值。

采集侧两个坑：exporter 自己也占一条连接，监控账号别配成超级用户；`information_schema` 的全表统计在大库上很贵，采集间隔别设太密。