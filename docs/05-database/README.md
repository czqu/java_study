# 05 - 数据库（MySQL / Redis / Elasticsearch / NoSQL / 分库分表）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


本目录收录开源社区中成体系的**数据库文字资料**：MySQL（索引、事务、锁、日志、优化、面试）、SQL 基础与优化、Redis（数据结构、持久化、缓存问题、集群、官方文档）、Elasticsearch（《Elasticsearch 权威指南》中文译本 + 面试与实战）、NoSQL（MongoDB、HBase、Cassandra、PostgreSQL 等）、分库分表与数据库中间件（ShardingSphere）。**第二批补充**了 TiDB 官方中文文档、PostgreSQL 18 中文手册核心章节、《Redis 设计与实现》第一版原稿、`doocs/advanced-java` 高并发数据库/缓存专题。只收文字资料（Markdown / AsciiDoc / DocBook SGML / reStructuredText），不含图片、视频、PDF 电子书与二进制文件。

- **来源数**：11 个（第一批 7 个 + 第二批补充 4 个；另有 `licenses/` 许可证目录）
- **内容文件数**：2360 个（1957 个 `.md` + 350 个 `.asciidoc` + 28 个 `.sgml` + 23 个 `.rst` + 2 个 `COPYRIGHT`），加许可证、导航共 2373 个文件
- **总大小**：约 23.3 MiB（24,467,648 字节，低于 60MB / 9000 文件上限）
- **语言**：以中文为主；`redisdoc/` 为 Redis 官方英文文档
- **格式**：以 Markdown 为主；`esguide/` 为 AsciiDoc；第二批新增 `pgdoc/`（DocBook **SGML**，PostgreSQL 官方文档原格式）与 `redisbook/`（**reStructuredText**，Sphinx 书稿）
- 图片来源：所有相对图片链接已改写为固定 commit 的 `raw.githubusercontent.com` 外链（需联网查看）；原图未入库。

---

## 一、来源一览

| 来源目录 | 仓库 | 语言 | 许可证 | 入口文件 | 一句话介绍 |
|---|---|---|---|---|---|
| `javaguide/` | [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide) | 中文 | Apache-2.0 | [javaguide/README.md](javaguide/README.md) | JavaGuide 的“数据库知识体系”全部文章：MySQL 索引/事务/MVCC/日志/执行计划/优化、Redis 数据结构/持久化/集群/缓存问题、SQL、Elasticsearch、MongoDB、数据库基础与 NoSQL |
| `csnotes/` | [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) | 中文 | CC BY-NC-SA 4.0（README 声明） | [csnotes/notes/MySQL.md](csnotes/notes/MySQL.md) | CS-Notes 的 8 篇数据库笔记：MySQL（超长面试总结）、Redis、Redis-进阶、Elasticsearch、SQL 语法/练习、数据库系统原理 |
| `redisdoc/` | [redis/redis-doc](https://github.com/redis/redis-doc) | 英文 | CC BY-SA 4.0 | [redisdoc/README.md](redisdoc/README.md) | Redis 官方旧文档仓库：数据类型、持久化、复制、哨兵、集群、运维优化、客户端编程、事务与 371 个命令参考 |
| `esguide/` | [elasticsearch-cn/elasticsearch-definitive-guide](https://github.com/elasticsearch-cn/elasticsearch-definitive-guide) | 中文 | CC BY-NC-ND 3.0 | [esguide/book.asciidoc](esguide/book.asciidoc) | 《Elasticsearch 权威指南》中文全本（**AsciiDoc 格式**，350 个 `.asciidoc` 文件），从入门、搜索、聚合、地理、建模到集群运维 |
| `dbtutorial/` | [dunwu/db-tutorial](https://github.com/dunwu/db-tutorial) | 中文 | CC BY-NC-SA 4.0 | [dbtutorial/README.md](dbtutorial/README.md) | 成体系的数据库教程：数据库综合/索引、ShardingSphere 与 Flyway、MySQL 应用/工作流/事务/锁/索引/优化/运维、PostgreSQL/H2/SQLite、MongoDB、Redis、HBase/Cassandra、Elasticsearch 与 Elastic Stack |
| `bestjavaer/` | [crisxuan/bestJavaer](https://github.com/crisxuan/bestJavaer) | 中文 | CC BY-SA 4.0（文档） | [bestjavaer/archive-bestjavaer/mysql/mysql-basicall.md](bestjavaer/archive-bestjavaer/mysql/mysql-basicall.md) | bestJavaer 归档区中的 MySQL 专题：基础、进阶、提高、优化 + MySQL 面试题（共 5 篇，成体系、篇幅厚） |
| `shardingsphere-doc/` | [apache/shardingsphere-doc](https://github.com/apache/shardingsphere-doc) | 中文 | Apache-2.0 | [shardingsphere-doc/document/current/cn/quick-start/shardingsphere-jdbc-quick-start.md](shardingsphere-doc/document/current/cn/quick-start/shardingsphere-jdbc-quick-start.md) | Apache ShardingSphere 官方中文文档 `current` 版：分片/读写分离/加密/脱敏/影子库/分布式事务/迁移/CDC/DB 网关、JDBC 与 Proxy 配置、DistSQL 语法、内核开发手册 |
| `tidb-doc/` **（第二批）** | [pingcap/docs-cn](https://github.com/pingcap/docs-cn) | 中文 | CC BY-SA 3.0 | [tidb-doc/README.md](tidb-doc/README.md) | TiDB 官方中文文档（`master` 开发版，单一版本）：架构（TiDB/TiKV/PD、存储计算分离）、SQL 语句（167 篇）、函数与操作符、数据类型、索引/执行计划/优化器、事务（乐观/悲观、隔离级别）、部署与运维（TiUP、K8s、扩缩容、备份恢复、监控告警、故障排查）、TiCDC / DM / TiFlash / BR / TiProxy 等生态组件、FAQ |
| `pgdoc/` **（第二批）** | [postgres-cn/pgdoc-cn](https://github.com/postgres-cn/pgdoc-cn) | 中文 | 上游 PostgreSQL License；中文翻译由社区志愿者完成（仓库无 LICENSE，见 `licenses/` 说明） | [pgdoc/docs/18/postgres.sgml](pgdoc/docs/18/postgres.sgml) | PostgreSQL 18 中文手册**核心章节**（DocBook **SGML** 原格式，28 章）：SQL 语法 / 数据类型 / DDL / DML / 查询、索引、事务管理与并发控制（MVCC、隔离级别、锁）、性能提示与并行查询、存储与 WAL、备份 / 高可用 / 日常维护、运行时与服务器配置、监控、安装部署、系统架构 |
| `redisbook/` **（第二批）** | [huangzworks/redisbook](https://github.com/huangzworks/redisbook) | 中文 | 无开源许可证（README 声明“作者保留所有权利”，**仅供个人学习**） | [redisbook/index.rst](redisbook/index.rst) | 《Redis 设计与实现》（第一版，网络版）书稿原稿（**reStructuredText**）：SDS / 链表 / 字典 / 跳表 / 整数集合 / 压缩列表、Redis 对象（字符串 / 列表 / 哈希 / 集合 / 有序集合）、RDB 与 AOF 持久化、事件循环、数据库与服务器实现、事务、发布订阅、Lua 脚本、慢查询 |
| `advanced-java/` **（第二批）** | [doocs/advanced-java](https://github.com/doocs/advanced-java) | 中文 | CC BY-SA 4.0 | [advanced-java/docs/high-concurrency/README.md](advanced-java/docs/high-concurrency/README.md) | 只取 `docs/high-concurrency/`（35 篇）：MySQL 读写分离与分库分表（分片策略 / 动态扩容 / 全局 ID / 主键）、Redis（数据结构 / 单线程模型 / 持久化 / 主从 / 哨兵 / 集群 / 一致性 / 缓存穿透雪崩 / 内存淘汰 / 生产实践）、Elasticsearch（架构 / 写入查询 / 优化 / 生产集群）、缓存与消息队列高并发专题 |

各来源的 commit、拷贝范围、文件数、大小、许可证细节与未收录候选见 [SOURCES.md](SOURCES.md)；许可证原文在 `licenses/`。

---

## 二、按主题导航

### 1. MySQL（索引 / 事务 / 锁 / 日志 / 优化 / 面试）

**系统学习（推荐路线）**
- `dbtutorial`（主题化、成体系）：
  [MySQL 目录](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/README.md) →
  [01.Mysql应用指南](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/01.Mysql应用指南.md)、
  [02.MySQL工作流](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/02.MySQL工作流.md)、
  [03.Mysql事务](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/03.Mysql事务.md)、
  [04.Mysql锁](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/04.Mysql锁.md)、
  [05.Mysql索引](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/05.Mysql索引.md)、
  [06.Mysql性能优化](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/06.Mysql性能优化.md)、
  [20.Mysql运维](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/20.Mysql运维.md)、
  [21.Mysql配置](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/21.Mysql配置.md)、
  [99.Mysql常见问题](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/99.Mysql常见问题.md)
- `bestjavaer` MySQL 专题（由浅入深）：
  [mysql-basicall.md](bestjavaer/archive-bestjavaer/mysql/mysql-basicall.md)（基础）、
  [mysql-develop.md](bestjavaer/archive-bestjavaer/mysql/mysql-develop.md)（进阶）、
  [mysql-improve.md](bestjavaer/archive-bestjavaer/mysql/mysql-improve.md)（提高）、
  [mysql-optimization.md](bestjavaer/archive-bestjavaer/mysql/mysql-optimization.md)（优化）
- `javaguide` MySQL 专栏：
  [mysql/README.md](javaguide/mysql/README.md)、
  [mysql-index.md](javaguide/mysql/mysql-index.md)、
  [transaction-isolation-level.md](javaguide/mysql/transaction-isolation-level.md)、
  [innodb-implementation-of-mvcc.md](javaguide/mysql/innodb-implementation-of-mvcc.md)、
  [mysql-logs.md](javaguide/mysql/mysql-logs.md)、
  [how-sql-executed-in-mysql.md](javaguide/mysql/how-sql-executed-in-mysql.md)、
  [mysql-query-execution-plan.md](javaguide/mysql/mysql-query-execution-plan.md)、
  [mysql-backup-and-restore.md](javaguide/mysql/mysql-backup-and-restore.md)、
  [mysql-high-performance-optimization-specification-recommendations.md](javaguide/mysql/mysql-high-performance-optimization-specification-recommendations.md)
- `csnotes`：[MySQL.md](csnotes/notes/MySQL.md)（索引、锁、事务、存储引擎、优化、面试题汇总，约 125KB）

**深入/专题**
- 索引失效与隐式转换（JavaGuide）：
  [mysql-index-invalidation.md](javaguide/mysql/mysql-index-invalidation.md)、
  [index-invalidation-caused-by-implicit-conversion.md](javaguide/mysql/index-invalidation-caused-by-implicit-conversion.md)
- 查询缓存与自增主键：[mysql-query-cache.md](javaguide/mysql/mysql-query-cache.md)、[mysql-auto-increment-primary-key-continuous.md](javaguide/mysql/mysql-auto-increment-primary-key-continuous.md)
- 更底层的存储/时间字段思考：[some-thoughts-on-database-storage-time.md](javaguide/mysql/some-thoughts-on-database-storage-time.md)
- 长文速查：[a-thousand-lines-of-mysql-study-notes.md](javaguide/mysql/a-thousand-lines-of-mysql-study-notes.md)
- 字符集：[character-set.md](javaguide/character-set.md)
- 面试题：[javaguide/mysql/mysql-questions-01.md](javaguide/mysql/mysql-questions-01.md)、[bestjavaer mysql-interview.md](bestjavaer/archive-bestjavaer/interview-answer/mysql-interview.md)、“[MySQL面试总结](dbtutorial/docs/12.数据库/03.关系型数据库/01.综合/01.关系型数据库面试.md)”

**运行原理与数据结构背景**
- [01.数据库综合/02.数据结构与数据库索引.md](dbtutorial/docs/12.数据库/01.数据库综合/02.数据结构与数据库索引.md)
- [03.关系型数据库/01.综合/](dbtutorial/docs/12.数据库/03.关系型数据库/01.综合/README.md)：SQL 语法基础/高级特性、扩展 SQL、SqlCheatSheet
- [javaguide/basis.md](javaguide/basis.md)：数据库基础（事务、范式、存储引擎等）
- [csnotes/notes/数据库系统原理.md](csnotes/notes/数据库系统原理.md)

### 2. SQL 基础与优化

- `javaguide/sql/`：[README](javaguide/sql/README.md)、[SQL 语法基础知识总结](javaguide/sql/sql-syntax-summary.md)、[sql-questions-01](javaguide/sql/sql-questions-01.md) / [02](javaguide/sql/sql-questions-02.md) / [03](javaguide/sql/sql-questions-03.md) / [04](javaguide/sql/sql-questions-04.md) / [05](javaguide/sql/sql-questions-05.md)（窗口函数、排名、TopN、去重等 SQL 笔试题）
- `csnotes`：[SQL 语法.md](csnotes/notes/SQL%20语法.md)、[SQL 练习.md](csnotes/notes/SQL%20练习.md)（[SQL.md](csnotes/notes/SQL.md) 仅为合并提示）
- `dbtutorial`：[SQL 语法基础特性](dbtutorial/docs/12.数据库/03.关系型数据库/01.综合/02.SQL语法基础特性.md)、[SQL 语法高级特性](dbtutorial/docs/12.数据库/03.关系型数据库/01.综合/03.SQL语法高级特性.md)、[扩展 SQL](dbtutorial/docs/12.数据库/03.关系型数据库/01.综合/03.扩展SQL.md)、[SqlCheatSheet](dbtutorial/docs/12.数据库/03.关系型数据库/01.综合/99.SqlCheatSheet.md)
- 优化与执行计划：[MySQL 性能优化](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/06.Mysql性能优化.md)、[执行计划](javaguide/mysql/mysql-query-execution-plan.md)、[优化规范建议](javaguide/mysql/mysql-high-performance-optimization-specification-recommendations.md)、[MySQL 优化篇](bestjavaer/archive-bestjavaer/mysql/mysql-optimization.md)

### 3. Redis（数据结构 / 持久化 / 缓存问题 / 集群）

**中文**
- `javaguide/redis/`：[Redis 目录](javaguide/redis/README.md)
  - 数据结构：[redis-data-structures-01.md](javaguide/redis/redis-data-structures-01.md)、[redis-data-structures-02.md](javaguide/redis/redis-data-structures-02.md)、[redis-skiplist.md](javaguide/redis/redis-skiplist.md)
  - 持久化：[redis-persistence.md](javaguide/redis/redis-persistence.md)（RDB/AOF/混合持久化）
  - 集群：[redis-cluster.md](javaguide/redis/redis-cluster.md)（主从、哨兵、Cluster）
  - 缓存：[cache-basics.md](javaguide/redis/cache-basics.md)、[3-commonly-used-cache-read-and-write-strategies.md](javaguide/redis/3-commonly-used-cache-read-and-write-strategies.md)（Cache-Aside/Read-Through/Write-Through、缓存穿透/击穿/雪崩、一致性）
  - 进阶问题：[redis-common-blocking-problems-summary.md](javaguide/redis/redis-common-blocking-problems-summary.md)、[redis-memory-fragmentation.md](javaguide/redis/redis-memory-fragmentation.md)、[redis-stream-mq.md](javaguide/redis/redis-stream-mq.md)、[redis-delayed-task.md](javaguide/redis/redis-delayed-task.md)
  - 面试：[redis-questions-01.md](javaguide/redis/redis-questions-01.md)、[redis-questions-02.md](javaguide/redis/redis-questions-02.md)
- `csnotes`：[Redis.md](csnotes/notes/Redis.md)、[Redis - 进阶.md](csnotes/notes/Redis%20-%20进阶.md)（客户端缓存、LFU/LRU、BigKey/HotKey、集群与一致性等）
- `dbtutorial`：[Redis 目录](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/README.md) — [面试总结](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/01.Redis面试总结.md)、[应用指南](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/02.Redis应用指南.md)、[数据类型和应用](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/03.Redis数据类型和应用.md)、[持久化](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/04.Redis持久化.md)、[复制](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/05.Redis复制.md)、[哨兵](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/06.Redis哨兵.md)、[集群](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/07.Redis集群.md)、[实战](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/08.Redis实战.md)、[运维](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/20.Redis运维.md)
- `bestjavaer` 未单独收 Redis 章节；如需补充，可参考其在线站点（本目录只收 MySQL 专题）

**英文官方文档（`redisdoc/`，仓库 README 提示已由 `redis/docs` 取代）**
- 入口：[redisdoc/README.md](redisdoc/README.md)
- 数据类型：[docs/data-types/_index.md](redisdoc/docs/data-types/_index.md)（strings / lists / hashes / sets / sorted sets / bitmaps / bitfields / geospatial / HyperLogLog / streams）
- 持久化与高可用：[persistence.md](redisdoc/docs/management/persistence.md)、[replication.md](redisdoc/docs/management/replication.md)、[sentinel.md](redisdoc/docs/management/sentinel.md)、[scaling.md](redisdoc/docs/management/scaling.md)（Redis Cluster）
- 运维与优化：[memory-optimization.md](redisdoc/docs/management/optimization/memory-optimization.md)、[latency.md](redisdoc/docs/management/optimization/latency.md)、[debugging.md](redisdoc/docs/management/debugging.md)、[config.md](redisdoc/docs/management/config.md)、[troubleshooting.md](redisdoc/docs/management/troubleshooting.md)、[security/acl.md](redisdoc/docs/management/security/acl.md)
- 使用模式：[client-side-caching.md](redisdoc/docs/manual/client-side-caching.md)、[distributed-locks.md](redisdoc/docs/manual/patterns/distributed-locks.md)、[transactions.md](redisdoc/docs/interact/transactions.md)、[pipelining](redisdoc/docs/manual/pipelining/index.md)、[programmability/Lua](redisdoc/docs/interact/programmability/lua-api.md)
- 命令参考：[commands/_index.md](redisdoc/commands/_index.md)（371 个命令页面，如 [GET](redisdoc/commands/get.md)）
- 参考：[docs/reference/_index.md](redisdoc/docs/reference/_index.md)

**中文深入实现（第二批新增 `redisbook/`，《Redis 设计与实现》第一版网络版原稿，reStructuredText）**
- 入口：目录 [index.rst](redisbook/index.rst)、说明 [README.rst](redisbook/README.rst)
- 数据结构实现：[SDS 简单动态字符串](redisbook/internal-datastruct/sds.rst)、[链表 adlist](redisbook/internal-datastruct/adlist.rst)、[字典 dict](redisbook/internal-datastruct/dict.rst)、[跳表 skiplist](redisbook/internal-datastruct/skiplist.rst)、[整数集合 intset](redisbook/compress-datastruct/intset.rst)、[压缩列表 ziplist](redisbook/compress-datastruct/ziplist.rst)
- 对象系统：[对象与编码](redisbook/datatype/object.rst)、[字符串](redisbook/datatype/string.rst)、[列表](redisbook/datatype/list.rst)、[哈希](redisbook/datatype/hash.rst)、[集合](redisbook/datatype/set.rst)、[有序集合](redisbook/datatype/sorted_set.rst)
- 持久化与服务器：[RDB](redisbook/internal/rdb.rst)、[AOF](redisbook/internal/aof.rst)、[数据库实现](redisbook/internal/db.rst)、[事件循环 ae](redisbook/internal/ae.rst)、[Redis 服务器](redisbook/internal/redis.rst)
- 功能实现：[事务](redisbook/feature/transaction.rst)、[发布订阅](redisbook/feature/pubsub.rst)、[Lua 脚本](redisbook/feature/scripting.rst)、[慢查询日志](redisbook/feature/slowlog.rst)
- 高并发实践补充（`advanced-java`，中文）：[Redis 单线程模型](advanced-java/docs/high-concurrency/redis-single-thread-model.md)、[数据结构](advanced-java/docs/high-concurrency/redis-data-types.md)、[持久化](advanced-java/docs/high-concurrency/redis-persistence.md)、[主从](advanced-java/docs/high-concurrency/redis-master-slave.md)、[哨兵](advanced-java/docs/high-concurrency/redis-sentinel.md)、[集群](advanced-java/docs/high-concurrency/redis-cluster.md)、[一致性](advanced-java/docs/high-concurrency/redis-consistence.md)、[缓存穿透/击穿/雪崩](advanced-java/docs/high-concurrency/redis-caching-avalanche-and-caching-penetration.md)、[过期策略与 LRU](advanced-java/docs/high-concurrency/redis-expiration-policies-and-lru.md)、[CAS](advanced-java/docs/high-concurrency/redis-cas.md)、[rehash](advanced-java/docs/high-concurrency/redis-rehash.md)、[生产环境问题](advanced-java/docs/high-concurrency/redis-production-environment.md)、[如何保证 Redis 高并发与高可用](advanced-java/docs/high-concurrency/how-to-ensure-high-concurrency-and-high-availability-of-redis.md)、[为什么用缓存](advanced-java/docs/high-concurrency/why-cache.md)

### 4. Elasticsearch

- **《Elasticsearch 权威指南》中文全本（AsciiDoc）**：入口 [esguide/book.asciidoc](esguide/book.asciidoc)（总目录，include 各章）；章节目录见 `esguide/*.asciidoc`：
  [00_Getting_started](esguide/00_Getting_started.asciidoc)（[入门索引](esguide/010_Intro.asciidoc)）→
  [01_Search_in_depth](esguide/01_Search_in_depth.asciidoc)（深入搜索）→
  [02_Dealing_with_language](esguide/02_Dealing_with_language.asciidoc)（分词/语言处理）→
  [03_Aggregations](esguide/03_Aggregations.asciidoc)（聚合）→
  [04_Geolocation](esguide/04_Geolocation.asciidoc)（地理位置）→
  [06_Modeling_your_data](esguide/06_Modeling_your_data.asciidoc)（数据建模）→
  [07_Admin](esguide/07_Admin.asciidoc)（集群运维与部署）。前言见 [Preface.asciidoc](esguide/Preface.asciidoc)。
  > 注：本来源原始格式为 AsciiDoc（`.asciidoc`），不是 Markdown；可用 AsciiDoc 阅读器/预览插件查看，图片链接已指向原仓库固定 commit。
- `javaguide`：[elasticsearch-questions-01.md](javaguide/elasticsearch/elasticsearch-questions-01.md)（ES 面试题）、[mysql-to-elasticsearch-sync.md](javaguide/mysql/mysql-to-elasticsearch-sync.md)（MySQL→ES 数据同步）
- `csnotes`：[Elasticsearch.md](csnotes/notes/Elasticsearch.md)（倒排索引、分片、查询 DSL、聚合、集群等）
- `dbtutorial`：[Elasticsearch 目录](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/README.md)（[面试总结](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/01.Elasticsearch面试总结.md)、[快速入门](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/02.Elasticsearch快速入门.md)、[索引](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/04.Elasticsearch索引.md)、[映射](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/05.Elasticsearch映射.md)、[查询](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/05.Elasticsearch查询.md)、[聚合](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/08.Elasticsearch聚合.md)、[分析器](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/09.Elasticsearch分析器.md)、[性能优化](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/10.Elasticsearch性能优化.md)、[集群和分片](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/13.Elasticsearch集群和分片.md)、[运维](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/20.Elasticsearch运维.md)）；Elastic Stack：[Elastic 目录](dbtutorial/docs/12.数据库/07.搜索引擎数据库/02.Elastic/README.md)（Filebeat / Kibana / Logstash 快速入门与运维）

### 5. NoSQL / MongoDB / 列式数据库 / 其他关系型数据库

- 选型与总览：[javaguide/nosql.md](javaguide/nosql.md)、[dbtutorial 01.Nosql技术选型.md](dbtutorial/docs/12.数据库/01.数据库综合/01.Nosql技术选型.md)
- **MongoDB**：
  - `dbtutorial`：[MongoDB 目录](dbtutorial/docs/12.数据库/04.文档数据库/01.MongoDB/README.md)、[应用指南](dbtutorial/docs/12.数据库/04.文档数据库/01.MongoDB/01.MongoDB应用指南.md)、[CRUD](dbtutorial/docs/12.数据库/04.文档数据库/01.MongoDB/02.MongoDB的CRUD操作.md)、[聚合](dbtutorial/docs/12.数据库/04.文档数据库/01.MongoDB/03.MongoDB的聚合操作.md)、[事务](dbtutorial/docs/12.数据库/04.文档数据库/01.MongoDB/04.MongoDB事务.md)、[建模](dbtutorial/docs/12.数据库/04.文档数据库/01.MongoDB/05.MongoDB建模.md)、[索引](dbtutorial/docs/12.数据库/04.文档数据库/01.MongoDB/07.MongoDB索引.md)、[复制](dbtutorial/docs/12.数据库/04.文档数据库/01.MongoDB/08.MongoDB复制.md)、[分片](dbtutorial/docs/12.数据库/04.文档数据库/01.MongoDB/09.MongoDB分片.md)、[运维](dbtutorial/docs/12.数据库/04.文档数据库/01.MongoDB/20.MongoDB运维.md)
  - `javaguide`：[mongodb/README.md](javaguide/mongodb/README.md)、[mongodb-questions-01.md](javaguide/mongodb/mongodb-questions-01.md)、[mongodb-questions-02.md](javaguide/mongodb/mongodb-questions-02.md)
- **HBase / Cassandra（列式）**：`dbtutorial` [HBase 目录](dbtutorial/docs/12.数据库/06.列式数据库/01.HBase/README.md)（[快速入门](dbtutorial/docs/12.数据库/06.列式数据库/01.HBase/01.HBase快速入门.md)、[数据模型](dbtutorial/docs/12.数据库/06.列式数据库/01.HBase/02.HBase数据模型.md)、[架构](dbtutorial/docs/12.数据库/06.列式数据库/01.HBase/04.HBase架构.md)、[Java API](dbtutorial/docs/12.数据库/06.列式数据库/01.HBase/10.HBaseJavaApi基础特性.md) 等 12 篇）、[Cassandra.md](dbtutorial/docs/12.数据库/06.列式数据库/02.Cassandra.md)
- **PostgreSQL / H2 / SQLite**：`dbtutorial` [其他关系型数据库](dbtutorial/docs/12.数据库/03.关系型数据库/99.其他/README.md) — [PostgreSQL.md](dbtutorial/docs/12.数据库/03.关系型数据库/99.其他/01.PostgreSQL.md)、[H2.md](dbtutorial/docs/12.数据库/03.关系型数据库/99.其他/02.H2.md)、[Sqlite.md](dbtutorial/docs/12.数据库/03.关系型数据库/99.其他/03.Sqlite.md)；**PostgreSQL 官方中文手册核心章节见下文第 8 节 `pgdoc/`**（第二批新增）
- **数据库系统原理**：[csnotes/notes/数据库系统原理.md](csnotes/notes/数据库系统原理.md)

### 6. 分库分表 / 数据库中间件 / 分布式与集群

- `shardingsphere-doc`（Apache ShardingSphere 官方中文文档，`current` 版）：
  - 快速开始：[ShardingSphere-JDBC 快速开始](shardingsphere-doc/document/current/cn/quick-start/shardingsphere-jdbc-quick-start.md)、[ShardingSphere-Proxy 快速开始](shardingsphere-doc/document/current/cn/quick-start/shardingsphere-proxy-quick-start.md)
  - 核心功能：[分片（概念）](shardingsphere-doc/document/current/cn/features/sharding/concept.md)、[分片限制](shardingsphere-doc/document/current/cn/features/sharding/limitation.md)、[分片附录](shardingsphere-doc/document/current/cn/features/sharding/appendix.md)、[读写分离](shardingsphere-doc/document/current/cn/features/readwrite-splitting/concept.md)、[数据加密](shardingsphere-doc/document/current/cn/features/encrypt/concept.md)、[数据脱敏](shardingsphere-doc/document/current/cn/features/mask/concept.md)、[影子库](shardingsphere-doc/document/current/cn/features/shadow/concept.md)、[分布式事务](shardingsphere-doc/document/current/cn/features/transaction/concept.md)、[数据迁移](shardingsphere-doc/document/current/cn/features/migration/concept.md)、[DB 网关](shardingsphere-doc/document/current/cn/features/db-gateway/concept.md)
  - 使用手册：[JDBC Java API](shardingsphere-doc/document/current/cn/user-manual/shardingsphere-jdbc/java-api/data-source.md)、[JDBC YAML 配置](shardingsphere-doc/document/current/cn/user-manual/shardingsphere-jdbc/yaml-config/data-source.md)、[Proxy YAML 规则](shardingsphere-doc/document/current/cn/user-manual/shardingsphere-proxy/yaml-config/rules.md)、[内置分片算法](shardingsphere-doc/document/current/cn/user-manual/common-config/builtin-algorithm/sharding.md)、[DistSQL 分片规则用法](shardingsphere-doc/document/current/cn/user-manual/distsql/usage/sharding-rule.md)、[DistSQL 保留字](shardingsphere-doc/document/current/cn/user-manual/distsql/syntax/reserved-word.md)
  - 内核与参考：[分片路由（参考）](shardingsphere-doc/document/current/cn/reference/sharding/route.md)、[分片内核开发（dev-manual）](shardingsphere-doc/document/current/cn/dev-manual/sharding.md)
  - 更细目录：`document/current/cn/` 下 `features/`、`user-manual/`（`shardingsphere-jdbc`、`shardingsphere-proxy`、`distsql`、`common-config`、`shardingsphere-mcp`）、`reference/`、`dev-manual/`、`test-manual/`
- `dbtutorial` 数据库中间件：[中间件目录](dbtutorial/docs/12.数据库/02.数据库中间件/README.md) — [ShardingSphere 简介](dbtutorial/docs/12.数据库/02.数据库中间件/01.Shardingsphere/01.ShardingSphere简介.md)、[ShardingSphere JDBC](dbtutorial/docs/12.数据库/02.数据库中间件/01.Shardingsphere/02.ShardingSphereJdbc.md)、[Flyway（数据库版本管理）](dbtutorial/docs/12.数据库/02.数据库中间件/02.Flyway.md)
- 集群与分片相关：
  - MongoDB 分片：[09.MongoDB分片.md](dbtutorial/docs/12.数据库/04.文档数据库/01.MongoDB/09.MongoDB分片.md)
  - ES 集群与分片：[13.Elasticsearch集群和分片.md](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/13.Elasticsearch集群和分片.md)、`esguide/410_Scaling.asciidoc`（[扩展章节](esguide/410_Scaling.asciidoc)）、`esguide/500_Cluster_Admin.asciidoc`
  - Redis 集群：[javaguide/redis/redis-cluster.md](javaguide/redis/redis-cluster.md)、[dbtutorial 07.Redis集群.md](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/07.Redis集群.md)、[redisdoc scaling.md](redisdoc/docs/management/scaling.md)
- `advanced-java` 分库分表与读写分离专题（第二批新增，中文）：
  [分库分表概述](advanced-java/docs/high-concurrency/database-shard.md)、[分库分表方法](advanced-java/docs/high-concurrency/database-shard-method.md)、[分库分表动态扩容](advanced-java/docs/high-concurrency/database-shard-dynamic-expand.md)、[分布式全局 ID](advanced-java/docs/high-concurrency/database-shard-global-id-generate.md)、[MySQL 读写分离](advanced-java/docs/high-concurrency/mysql-read-write-separation.md)、[高并发系统设计](advanced-java/docs/high-concurrency/high-concurrency-design.md)

### 7. TiDB / 分布式 NewSQL 数据库（第二批新增 `tidb-doc/`）

TiDB 官方中文文档（`pingcap/docs-cn` 仓库 `master` 开发版，单一版本；未收 `releases/` 发布说明，也不含 `release-*` 分支的其他版本）。入口：[tidb-doc/README.md](tidb-doc/README.md)（仓库说明与版本对照）、[tidb-doc/TOC.md](tidb-doc/TOC.md)（总目录）。

- **架构与内核**：[TiDB 架构](tidb-doc/tidb-architecture.md)、[TiDB 计算层](tidb-doc/tidb-computing.md)、[TiDB 存储层](tidb-doc/tidb-storage.md)、[TiKV 概述](tidb-doc/tikv-overview.md)、[存储计算分离](tidb-doc/tidb-distributed-execution-framework.md)、[分区 Raft KV](tidb-doc/partitioned-raft-kv.md)、[TSO](tidb-doc/tso.md)、[RocksDB 存储引擎](tidb-doc/storage-engine/rocksdb-overview.md)、[Titan 存储引擎](tidb-doc/storage-engine/titan-overview.md)、元数据/系统表 `tidb-doc/mysql-schema/`（3 篇）
- **SQL 与数据类型**：[SQL 基本操作](tidb-doc/basic-sql-operations.md)、[数据类型概述](tidb-doc/data-type-overview.md)（[数值](tidb-doc/data-type-numeric.md)、[日期时间](tidb-doc/data-type-date-and-time.md)、[字符串](tidb-doc/data-type-string.md)、[JSON](tidb-doc/data-type-json.md)、[默认值](tidb-doc/data-type-default-values.md)）、[表达式语法](tidb-doc/expression-syntax.md)、[字面值](tidb-doc/literal-values.md)、[函数与操作符总览](tidb-doc/functions-and-operators/functions-and-operators-overview.md)、[SQL 语句总览](tidb-doc/sql-statements/sql-statement-overview.md)（`sql-statements/` 下 167 篇）、[约束](tidb-doc/constraints.md)、[视图](tidb-doc/views.md)、[外键](tidb-doc/foreign-key.md)、[分区表](tidb-doc/partitioned-table.md)、[临时表](tidb-doc/temporary-tables.md)、[时区](tidb-doc/configure-time-zone.md)、[SQL mode](tidb-doc/sql-mode.md)、[与 MySQL 兼容性](tidb-doc/mysql-compatibility.md)、[使用限制](tidb-doc/tidb-limitations.md)
- **事务与 MVCC**：[事务概述](tidb-doc/transaction-overview.md)、[乐观事务](tidb-doc/optimistic-transaction.md)、[悲观事务](tidb-doc/pessimistic-transaction.md)、[隔离级别](tidb-doc/transaction-isolation-levels.md)、[非事务 DML](tidb-doc/non-transactional-dml.md)、[元数据锁](tidb-doc/metadata-lock.md)、[管道化 DML](tidb-doc/pipelined-dml.md)
- **索引与优化器**：[聚类索引](tidb-doc/clustered-indexes.md)、[全局索引](tidb-doc/global-indexes.md)、[索引选择](tidb-doc/choose-index.md)、[索引建议](tidb-doc/index-advisor.md)、[统计信息](tidb-doc/statistics.md)、[代价模型](tidb-doc/cost-model.md)、[SQL 优化概念](tidb-doc/sql-optimization-concepts.md)、[逻辑优化](tidb-doc/sql-logical-optimization.md)、[物理优化](tidb-doc/sql-physical-optimization.md)、[执行计划总览](tidb-doc/explain-overview.md)（[索引](tidb-doc/explain-indexes.md)、[聚合](tidb-doc/explain-aggregation.md)、[Join](tidb-doc/explain-joins.md)、[MPP](tidb-doc/explain-mpp.md)、[子查询](tidb-doc/explain-subqueries.md)、[分区](tidb-doc/explain-partitions.md)）、[执行计划管理（SPM）](tidb-doc/sql-plan-management.md)、[优化器 Hint](tidb-doc/optimizer-hints.md)、[谓词下推](tidb-doc/predicate-push-down.md)、[子查询优化](tidb-doc/subquery-optimization.md)、[TopN/LIMIT 下推](tidb-doc/topn-limit-push-down.md)
- **性能调优**：[调优总览](tidb-doc/performance-tuning-overview.md)、[方法](tidb-doc/performance-tuning-methods.md)、[实践](tidb-doc/performance-tuning-practices.md)、[慢查询排查](tidb-doc/identify-slow-queries.md)、[高开销查询](tidb-doc/identify-expensive-queries.md)、[延迟拆解](tidb-doc/latency-breakdown.md)、[TiKV 内存/线程/Region 调优](tidb-doc/tune-tikv-memory-performance.md)、[操作系统调优](tidb-doc/tune-operating-system.md)、[资源控制（RU/前台任务/逃逸查询）](tidb-doc/tidb-resource-control-ru-groups.md)、[负载仓库](tidb-doc/workload-repository.md)、[最佳实践目录](tidb-doc/best-practices/_index.md)（[高并发](tidb-doc/best-practices/high-concurrency-best-practices.md)、[索引管理](tidb-doc/best-practices/index-management-best-practices.md)、[DDL](tidb-doc/best-practices/ddl-introduction.md) 等）
- **部署与运维**：[快速上手](tidb-doc/quick-start-with-tidb.md)、[最小部署拓扑](tidb-doc/minimal-deployment-topology.md)、[TiUP 部署](tidb-doc/production-deployment-using-tiup.md)、[硬件环境需求](tidb-doc/hardware-and-software-requirements.md)、[Kubernetes 部署](tidb-doc/tidb-in-kubernetes.md)、[TiUP 扩缩容](tidb-doc/scale-tidb-using-tiup.md)、[升级](tidb-doc/upgrade-tidb-using-tiup.md)、[备份与恢复概述](tidb-doc/br/backup-and-restore-overview.md)、[TiCDC 概述](tidb-doc/ticdc/ticdc-overview.md)、[DM 概述](tidb-doc/dm/dm-overview.md)、[TiFlash 概述](tidb-doc/tiflash/tiflash-overview.md)、[TiProxy 概述](tidb-doc/tiproxy/tiproxy-overview.md)、[TiDB Lightning 概述](tidb-doc/tidb-lightning/tidb-lightning-overview.md)、[Dumpling](tidb-doc/dumpling-overview.md)、[监控与 Grafana](tidb-doc/tidb-monitoring-framework.md)、[TiDB Dashboard 概览](tidb-doc/dashboard/dashboard-overview.md)、[TiDB 配置](tidb-doc/tidb-configuration-file.md)、[系统变量](tidb-doc/system-variables.md)、[故障排查地图](tidb-doc/tidb-troubleshooting-map.md)（[热点](tidb-doc/troubleshoot-hot-spot-issues.md)、[锁冲突](tidb-doc/troubleshoot-lock-conflicts.md)、[OOM](tidb-doc/troubleshoot-tidb-oom.md) 等）、[FAQ 总览](tidb-doc/faq/faq-overview.md)
- **对比 MySQL 视角**：[与 MySQL 兼容性](tidb-doc/mysql-compatibility.md)、[自增主键](tidb-doc/auto-increment.md)、[自增 ID 失控](tidb-doc/auto-random.md)、[字符集与排序规则](tidb-doc/character-set-and-collation.md)、[字符集 GBK/GB18030](tidb-doc/character-set-gbk.md)、[权限管理](tidb-doc/privilege-management.md)、[用户账号](tidb-doc/user-account-management.md)、[错误码](tidb-doc/error-codes.md)

### 8. PostgreSQL 中文手册（第二批新增 `pgdoc/`）

PostgreSQL 18 中文手册核心章节（`postgres-cn/pgdoc-cn`，**DocBook SGML 原格式**，共有 4 个版本文档目录 15/16/17/18，本目录只取最新的 `docs/18`）。

- 总目录（DocBook 主文件，include 各章）：[docs/18/postgres.sgml](pgdoc/docs/18/postgres.sgml)；翻译项目说明：[pgdoc/README.md](pgdoc/README.md)；许可与版权：[pgdoc/COPYRIGHT](pgdoc/COPYRIGHT)
- **教程与 SQL**：[query.sgml](pgdoc/docs/18/query.sgml)（SQL 语言入门）、[advanced.sgml](pgdoc/docs/18/advanced.sgml)（高级特性）、[syntax.sgml](pgdoc/docs/18/syntax.sgml)（词法语法）、[datatype.sgml](pgdoc/docs/18/datatype.sgml)（数据类型）、[ddl.sgml](pgdoc/docs/18/ddl.sgml)（数据定义）、[dml.sgml](pgdoc/docs/18/dml.sgml)（数据操作）、[queries.sgml](pgdoc/docs/18/queries.sgml)（查询）、[typeconv.sgml](pgdoc/docs/18/typeconv.sgml)（类型转换）、[xact.sgml](pgdoc/docs/18/xact.sgml)（事务管理）、[plpgsql.sgml](pgdoc/docs/18/plpgsql.sgml)（PL/pgSQL 过程语言）
- **索引**：[indices.sgml](pgdoc/docs/18/indices.sgml)
- **并发控制**：[mvcc.sgml](pgdoc/docs/18/mvcc.sgml)（MVCC、事务隔离级别、显式锁、串行化失败）
- **性能**：[perform.sgml](pgdoc/docs/18/perform.sgml)（性能提示与 EXPLAIN）、[parallel.sgml](pgdoc/docs/18/parallel.sgml)（并行查询）
- **存储与日志**：[storage.sgml](pgdoc/docs/18/storage.sgml)（数据库物理存储）、[wal.sgml](pgdoc/docs/18/wal.sgml)（预写日志）、[arch-dev.sgml](pgdoc/docs/18/arch-dev.sgml)（系统架构与内部结构）
- **管理**：[installation.sgml](pgdoc/docs/18/installation.sgml)（安装）、[runtime.sgml](pgdoc/docs/18/runtime.sgml)（运行时配置）、[config.sgml](pgdoc/docs/18/config.sgml)（服务器配置参数）、[user-manag.sgml](pgdoc/docs/18/user-manag.sgml)（角色与权限）、[manage-ag.sgml](pgdoc/docs/18/manage-ag.sgml)（数据库管理）、[maintenance.sgml](pgdoc/docs/18/maintenance.sgml)（日常维护 / VACUUM / 统计信息）、[backup.sgml](pgdoc/docs/18/backup.sgml)（备份与恢复）、[high-availability.sgml](pgdoc/docs/18/high-availability.sgml)（高可用与复制）、[monitoring.sgml](pgdoc/docs/18/monitoring.sgml)（监控与统计收集）
- > 注：`.sgml` 为 DocBook 标记语言（可用支持 DocBook 的编辑器/转换工具显示）；`pgdoc-cn` 仓库本身不含图片，`storage.sgml` 中 1 处 `imagedata fileref` 保持原相对路径。更完整的 PostgreSQL 教程可对照 `dbtutorial` 的 [PostgreSQL.md](dbtutorial/docs/12.数据库/03.关系型数据库/99.其他/01.PostgreSQL.md)。

---

## 三、推荐学习顺序

1. **数据库基础与 SQL**（1 周）：[javaguide/basis.md](javaguide/basis.md) → [javaguide/sql/sql-syntax-summary.md](javaguide/sql/sql-syntax-summary.md) + [sql-questions-01~05](javaguide/sql/sql-questions-01.md) → [csnotes/notes/SQL 语法.md](csnotes/notes/SQL%20语法.md) / [SQL 练习.md](csnotes/notes/SQL%20练习.md)。目标是能熟练写查询、连接、聚合、子查询与窗口函数。
2. **MySQL 原理主线**（2~3 周）：先读 [dbtutorial MySQL 篇](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/README.md) 建立“架构 → 事务 → 锁 → 索引 → 优化 → 运维”的框架；再读 [bestjavaer MySQL 四篇](bestjavaer/archive-bestjavaer/mysql/mysql-basicall.md) 加深；重点精读 JavaGuide 的 [索引](javaguide/mysql/mysql-index.md)、[事务隔离](javaguide/mysql/transaction-isolation-level.md)、[MVCC](javaguide/mysql/innodb-implementation-of-mvcc.md)、[日志](javaguide/mysql/mysql-logs.md)、[执行计划](javaguide/mysql/mysql-query-execution-plan.md)；最后用 [CS-Notes MySQL.md](csnotes/notes/MySQL.md) 收口。
3. **SQL 优化与线上问题**（3~5 天）：[MySQL 性能优化](dbtutorial/docs/12.数据库/03.关系型数据库/02.Mysql/06.Mysql性能优化.md)、[优化规范建议](javaguide/mysql/mysql-high-performance-optimization-specification-recommendations.md)、[索引失效](javaguide/mysql/mysql-index-invalidation.md)、[隐式转换](javaguide/mysql/index-invalidation-caused-by-implicit-conversion.md)、[执行计划](javaguide/mysql/mysql-query-execution-plan.md)、[备份恢复](javaguide/mysql/mysql-backup-and-restore.md)。
4. **Redis**（1~2 周）：先读 [dbtutorial Redis 篇](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/README.md) 或 [JavaGuide Redis](javaguide/redis/README.md) 的数据结构/持久化/集群；再读 [缓存基础](javaguide/redis/cache-basics.md) 与 [缓存读写策略](javaguide/redis/3-commonly-used-cache-read-and-write-strategies.md)（穿透/击穿/雪崩、双写一致性）；进阶看 [阻塞问题](javaguide/redis/redis-common-blocking-problems-summary.md)、[内存碎片](javaguide/redis/redis-memory-fragmentation.md)、[跳表](javaguide/redis/redis-skiplist.md)、[CS-Notes Redis 进阶](csnotes/notes/Redis%20-%20进阶.md)；需要权威细节时对照 `redisdoc/docs/` 与 `redisdoc/commands/`。
5. **分库分表与数据库中间件**（1 周）：[dbtutorial ShardingSphere 简介/JDBC](dbtutorial/docs/12.数据库/02.数据库中间件/01.Shardingsphere/01.ShardingSphere简介.md) → `shardingsphere-doc` 的 [快速开始](shardingsphere-doc/document/current/cn/quick-start/shardingsphere-jdbc-quick-start.md)、[分片概念](shardingsphere-doc/document/current/cn/features/sharding/concept.md)、[读写分离](shardingsphere-doc/document/current/cn/features/readwrite-splitting/concept.md)、[分布式事务](shardingsphere-doc/document/current/cn/features/transaction/concept.md)、[JDBC YAML 配置](shardingsphere-doc/document/current/cn/user-manual/shardingsphere-jdbc/yaml-config/data-source.md)、[内置算法](shardingsphere-doc/document/current/cn/user-manual/common-config/builtin-algorithm/sharding.md)、[DistSQL](shardingsphere-doc/document/current/cn/user-manual/distsql/usage/sharding-rule.md)。
6. **Elasticsearch / NoSQL**（1~2 周）：先读 [JavaGuide ES 面试题](javaguide/elasticsearch/elasticsearch-questions-01.md) 与 [CS-Notes Elasticsearch.md](csnotes/notes/Elasticsearch.md) 建立概念；再按 [esguide/book.asciidoc](esguide/book.asciidoc) 从 `00_Getting_started` 读起，重点看搜索、聚合、建模、扩容与集群运维；实战与面试看 [dbtutorial Elasticsearch 篇](dbtutorial/docs/12.数据库/07.搜索引擎数据库/01.Elasticsearch/README.md)。NoSQL 选型看 [javaguide/nosql.md](javaguide/nosql.md)、[MongoDB](dbtutorial/docs/12.数据库/04.文档数据库/01.MongoDB/README.md) 与 [HBase](dbtutorial/docs/12.数据库/06.列式数据库/01.HBase/README.md)。
7. **面试冲刺**（考前 1 周）：[JavaGuide MySQL 面试题](javaguide/mysql/mysql-questions-01.md)、[Redis 面试题上下](javaguide/redis/redis-questions-01.md)、[SQL 面试题](javaguide/sql/sql-questions-01.md)、[ES 面试题](javaguide/elasticsearch/elasticsearch-questions-01.md)、[MongoDB 面试题](javaguide/mongodb/mongodb-questions-01.md)、[bestJavaer MySQL 面试](bestjavaer/archive-bestjavaer/interview-answer/mysql-interview.md)、[CS-Notes MySQL](csnotes/notes/MySQL.md) / [Redis](csnotes/notes/Redis.md)、[dbtutorial 关系型数据库面试](dbtutorial/docs/12.数据库/03.关系型数据库/01.综合/01.关系型数据库面试.md)、[Redis 面试总结](dbtutorial/docs/12.数据库/05.KV数据库/01.Redis/01.Redis面试总结.md)。

**第二批补充路线（按需选读）**
8. **Redis 原理深读**（1 周）：先读 `dbtutorial` / JavaGuide 的 Redis 篇章建立整体认识，再按 [redisbook/index.rst](redisbook/index.rst) 从 [SDS](redisbook/internal-datastruct/sds.rst) → [字典](redisbook/internal-datastruct/dict.rst) → [跳表](redisbook/internal-datastruct/skiplist.rst) → [对象系统](redisbook/datatype/object.rst) → [RDB](redisbook/internal/rdb.rst) / [AOF](redisbook/internal/aof.rst) 顺序读源码级实现；高并发实践补 [advanced-java Redis 专题](advanced-java/docs/high-concurrency/README.md)。
9. **PostgreSQL 与 TiDB（NewSQL）**（1~2 周）：PostgreSQL 从 [query.sgml](pgdoc/docs/18/query.sgml) → [datatype.sgml](pgdoc/docs/18/datatype.sgml) → [indices.sgml](pgdoc/docs/18/indices.sgml) → [mvcc.sgml](pgdoc/docs/18/mvcc.sgml) → [perform.sgml](pgdoc/docs/18/perform.sgml) 逐章对照官方中文手册；TiDB 从 [TiDB 架构](tidb-doc/tidb-architecture.md) → [TiDB 计算层](tidb-doc/tidb-computing.md) → [TiDB 存储层](tidb-doc/tidb-storage.md) → [事务概述](tidb-doc/transaction-overview.md) → [SQL 优化概念](tidb-doc/sql-optimization-concepts.md) → [性能调优总览](tidb-doc/performance-tuning-overview.md) 建立分布式数据库视角，并对照 [与 MySQL 兼容性](tidb-doc/mysql-compatibility.md)。

---

## 四、目录结构与统计

```text
docs/05-database/
├── README.md                 # 本导航
├── SOURCES.md                # 来源清单（commit / license / 拷贝范围 / 文件数 / 大小）
├── licenses/                 # 各来源许可证文本与说明（11 个文件）
├── javaguide/                # Snailclimb/JavaGuide - docs/database（46 md）
├── csnotes/notes/            # CyC2018/CS-Notes - 数据库相关笔记（8 md）
├── redisdoc/                 # redis/redis-doc - docs + commands（470 md + COPYRIGHT）
├── esguide/                  # elasticsearch-cn/... - 权威指南全本（350 asciidoc）
├── dbtutorial/               # dunwu/db-tutorial - docs/12.数据库（88 md）
├── bestjavaer/               # crisxuan/bestJavaer - archive MySQL 专题（5 md）
├── shardingsphere-doc/       # apache/shardingsphere-doc - document/current/cn（270 md）
├── tidb-doc/                 # [第二批] pingcap/docs-cn - 中文文档（1034 md，不含 releases/）
├── pgdoc/                    # [第二批] postgres-cn/pgdoc-cn - docs/18 核心章节（28 sgml + README + COPYRIGHT）
├── redisbook/                # [第二批] huangzworks/redisbook - 全书原稿（23 rst）
└── advanced-java/            # [第二批] doocs/advanced-java - docs/high-concurrency（35 md）
```

| 来源 | 内容文件数 | 大小（字节 / MiB） | 说明 |
|---|---:|---:|---|
| Snailclimb/JavaGuide | 46 | 1,107,073 / 1.06 | 仅 `docs/database/` |
| CyC2018/CS-Notes | 8 | 390,016 / 0.37 | 仅数据库相关 8 篇 |
| redis/redis-doc | 471 | 1,952,192 / 1.86 | 470 md + COPYRIGHT，英文 |
| elasticsearch-cn/elasticsearch-definitive-guide | 350 | 1,249,218 / 1.19 | AsciiDoc 中文全本 |
| dunwu/db-tutorial | 88 | 1,328,527 / 1.27 | `docs/12.数据库/` + 根 README |
| crisxuan/bestJavaer | 5 | 187,566 / 0.18 | MySQL 专题 4 篇 + 面试 1 篇 |
| apache/shardingsphere-doc | 270 | 850,769 / 0.81 | `document/current/cn` 全部 md |
| pingcap/docs-cn（第二批） | 1034 | 10,034,993 / 9.57 | `master` 全部 md，不含 `releases/` |
| postgres-cn/pgdoc-cn（第二批） | 30 | 6,628,955 / 6.32 | `docs/18` 28 章 sgml + README + COPYRIGHT |
| huangzworks/redisbook（第二批） | 23 | 297,354 / 0.28 | 第一版网络版书稿全本 rst |
| doocs/advanced-java（第二批） | 35 | 233,825 / 0.22 | 仅 `docs/high-concurrency/` |
| **内容合计** | **2360** | **24,260,488 / 23.14** | 第二批新增 1122 个文件 / 约 16.4 MiB |
| `licenses/` | 11 | 128,805 / 0.12 | 9 份许可证文本（含字体 OFL）+ 2 份无 LICENSE 情况说明 |
| 导航文件（`README.md`、`SOURCES.md`） | 2 | 78,355 / 0.07 | 本导航与来源清单 |
| **本目录总计** | **2373** | **24,467,648 / 23.33** | 低于 60MB / 9000 文件上限 |

> 统计口径：按文件实际字节数计算（`du -sh` 因块对齐会偏大）。单文件最大为 `pgdoc/docs/18/config.sgml`（1,323,768 字节 ≈ 1.26 MiB），全部文件均 < 2MB。

---

## 五、使用说明与注意事项

- **图片**：原图一律未入库，Markdown / AsciiDoc 中的相对图片链接已改写为指向原仓库固定 commit 的 `raw.githubusercontent.com` 链接，离线无法显示属正常现象。第二批来源补充说明：`tidb-doc/` 原文图片为根绝对路径（`/media/...`，约 570 处，涉及 128 个文件），已统一改写为固定 commit 的 raw 链接；`pgdoc-cn` 仓库本身不含图片（`storage.sgml` 中 1 处 `imagedata fileref` 保留原样）；`redisbook/` 的 `.. image::` 已改写为 raw 链接。
- **许可证**：各来源许可不同，尤其注意 `elasticsearch-definitive-guide` 为 **CC BY-NC-ND 3.0（禁止商用、禁止演绎）**，`CS-Notes`、`dunwu/db-tutorial` 为 **CC BY-NC-SA 4.0（非商用、相同方式共享）**；第二批中 `tidb-doc/` 为 **CC BY-SA 3.0**，`advanced-java/` 为 **CC BY-SA 4.0**，**`redisbook/` 无开源许可证（作者声明保留所有权利，仅限个人学习，勿再分发）**，`pgdoc/` 上游为 PostgreSQL License、中文翻译归社区志愿者。版权归原作者/社区所有，仅用于个人学习；再利用前请核对 [SOURCES.md](SOURCES.md) 与 `licenses/`。
- **格式**：`esguide/` 为 AsciiDoc（`.asciidoc`）；`pgdoc/docs/18/*.sgml` 为 DocBook SGML；`redisbook/` 为 reStructuredText（`.rst`）；其余均为 Markdown（`.md`）。AsciiDoc / SGML / rst 可用对应编辑器或预览插件阅读。
- **时效性**：`redis/redis-doc` 已被官方新仓库 `redis/docs` 取代（仍在归档中）；`crisxuan/bestJavaer` 的 MySQL 文章位于归档区（`archive-bestjavaer/`），部分插图在原仓库已被替换为占位图；`Apache ShardingSphere` 文档为 `current` 快照；`tidb-doc/` 为 `master` 开发版快照（commit 固定于 f6df7d27，官方对应 dev 最新开发版，`release-*` 分支的 LTS 版本未收）；`pgdoc/` 对应 PostgreSQL 18（原仓库维护 15/16/17/18 四个版本，仅取 18，大模型翻译+人工校对为主，质量见原仓库 README）。
- **未收录**：MongoDB 官方文档（体积大，仅在 `dbtutorial` / `javaguide` 中收录中文入门）、TiDB 的 `releases/` 发布说明、PostgreSQL 的 15/16/17 版本、`pgdoc` 中 `func.sgml`（2.8MB，函数与操作符参考），以及任何 PDF 电子书/课程资料、图片/视频/二进制文件。详见 [SOURCES.md](SOURCES.md) 第四节。
