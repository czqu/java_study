# 11 · 大数据与数据工程
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


> 本目录收录大数据与数据工程相关的中文/英文文字资料：大数据入门笔记（Hadoop / Hive / Spark / Flink / HBase / Kafka / Storm / 数仓）、
> Apache 官方文档核心章节（Flink 中文、Spark、ClickHouse 中文、Doris 中文、SeaTunnel 中文）、数据集成工具文档（DataX / SeaTunnel）、
> Spark 内核/源码剖析中文系列，以及大数据面试题。
> 全部为纯文字（`.md` / `.txt`），不含图片、视频、PDF、ipynb 或任何二进制文件；文中的图片链接已改写为指向原仓库固定 commit 的
> `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 地址，在线阅读需联网。
>
> 目录内共 10 个来源仓库；各来源的 commit、许可证、拷贝范围与取舍说明见 [SOURCES.md](SOURCES.md)。
> 特别提示：`BigData-Notes`、`God-Of-BigData`、`CoolplaySpark`、`SparkInternals` **未声明许可证**（仅限个人学习参考，版权归原作者）；
> `ClickHouse/ClickHouse` 文档为 Apache-2.0（原 MDX 文档已转为 `.md`）；`apache/doris-website` 中文文档同样为 Apache-2.0。

## 目录结构

```
11-bigdata/
├── BigData-Notes/          大数据入门指南（heibaiying，中文）：Hadoop/Hive/Spark/Flink/HBase/Kafka/Storm/Sqoop/Flume/Azkaban/Scala 全套笔记
├── God-Of-BigData/         大数据成神之路（wangzhiwubigdata，中文）：Flink 系列、Hadoop/Kafka/Zookeeper、分布式理论、大数据面试题
├── flink-docs/             Apache Flink 官方文档中文版（docs/content.zh/docs 核心章节：概念/快速开始/DataStream/Table SQL/部署/运维/Connectors/Internals）
├── spark-docs/             Apache Spark 官方文档（英文 docs/*.md：快速开始/RDD/Spark SQL/Structured Streaming/调优/配置/集群/MLlib）
├── clickhouse-docs/        ClickHouse 官方文档中文版（get-started/concepts/guides/表引擎/SQL 语句/数据类型；原 MDX 已转为 md）
├── doris-docs/             Apache Doris 官方文档中文版（current：架构/安装/建表与数据模型/导入导出/查询/查询加速/管理手册/SQL 手册/Lakehouse）
├── DataX/                  Alibaba DataX 数据同步工具文档（README、introduction、userGuid、插件开发指南 + 各 Reader/Writer 插件文档）
├── seatunnel-docs/         Apache SeaTunnel 官方文档中文版（架构/快速开始/引擎/Connectors/Transforms/工具/开发者文档）
├── CoolplaySpark/          Spark Streaming / Structured Streaming 源码解析系列（中文）
├── SparkInternals/         《Spark 内核剖析》中文正文（架构、Job 逻辑/物理计划、Shuffle、Cache/Checkpoint、Broadcast）
├── licenses/               各来源许可证文本与许可声明说明（10 份）
├── SOURCES.md              来源清单（仓库、commit、License、范围、文件数、大小、取舍）
└── README.md               本文件
```

## 分类导航

### 0. 入门路线与中文体系笔记

| 入口 | 内容 |
| ---- | ---- |
| [BigData-Notes/README.md](BigData-Notes/README.md) | 《大数据入门指南》总目录：按 Hadoop / Hive / Spark / Storm / Flink / HBase / Kafka / Zookeeper / Flume / Sqoop / Azkaban / Scala 组织 |
| [BigData-Notes/notes/大数据学习路线.md](BigData-Notes/notes/大数据学习路线.md) · [notes/大数据技术栈思维导图.md](BigData-Notes/notes/大数据技术栈思维导图.md) · [notes/大数据常用软件安装指南.md](BigData-Notes/notes/大数据常用软件安装指南.md) | 学习路线、技术栈全景、各组件安装指南（安装文档在 `notes/installation/`） |
| [God-Of-BigData/README.md](God-Of-BigData/README.md) | 《大数据成神之路》总目录：Flink / Spark / Hadoop / HBase / Hive / Kafka 面试与实战文章索引 |

### 1. Hadoop（HDFS / MapReduce / YARN）

- 中文笔记：[Hadoop-HDFS.md](BigData-Notes/notes/Hadoop-HDFS.md) · [Hadoop-MapReduce.md](BigData-Notes/notes/Hadoop-MapReduce.md) · [Hadoop-YARN.md](BigData-Notes/notes/Hadoop-YARN.md)
- 实操：[HDFS常用Shell命令.md](BigData-Notes/notes/HDFS常用Shell命令.md) · [HDFS-Java-API.md](BigData-Notes/notes/HDFS-Java-API.md) · [大数据应用常用打包方式.md](BigData-Notes/notes/大数据应用常用打包方式.md)
- 精简版：[Hadoop极简入门.md](God-Of-BigData/Hadoop/Hadoop极简入门.md) · [MapReduce编程模型和计算框架架构原理.md](God-Of-BigData/Hadoop/MapReduce编程模型和计算框架架构原理.md)
- 面试：[Hadoop面试题总结（一）.md](God-Of-BigData/面试系列/Hadoop面试题总结/Hadoop面试题总结（一）.md) · [（二）——HDFS](God-Of-BigData/面试系列/Hadoop面试题总结/Hadoop面试题总结（二）——HDFS.md) · [（三）——MapReduce](God-Of-BigData/面试系列/Hadoop面试题总结/Hadoop面试题总结（三）——MapReduce.md) · [（四）——YARN](God-Of-BigData/面试系列/Hadoop面试题总结/Hadoop面试题总结（四）——YARN.md) · [（五）——优化问题](God-Of-BigData/面试系列/Hadoop面试题总结/Hadoop面试题总结（五）——优化问题.md)

### 2. Hive

- 核心概念：[Hive简介及核心概念.md](BigData-Notes/notes/Hive简介及核心概念.md)
- 操作与 SQL：[HiveCLI和Beeline命令行的基本使用.md](BigData-Notes/notes/HiveCLI和Beeline命令行的基本使用.md) · [Hive常用DDL操作.md](BigData-Notes/notes/Hive常用DDL操作.md) · [Hive常用DML操作.md](BigData-Notes/notes/Hive常用DML操作.md) · [Hive数据查询详解.md](BigData-Notes/notes/Hive数据查询详解.md)
- 表设计：[Hive分区表和分桶表.md](BigData-Notes/notes/Hive分区表和分桶表.md) · [Hive视图和索引.md](BigData-Notes/notes/Hive视图和索引.md)
- 面试：[Hive（一）.md](God-Of-BigData/面试系列/Hive面试题总结/Hive（一）.md) · [Hive（二）.md](God-Of-BigData/面试系列/Hive面试题总结/Hive（二）.md)

### 3. Spark（含内核剖析）

- **官方文档（英文）**：[quick-start.md](spark-docs/quick-start.md)（快速开始）→ [cluster-overview.md](spark-docs/cluster-overview.md)（集群模式）· [spark-standalone.md](spark-docs/spark-standalone.md) · [submitting-applications.md](spark-docs/submitting-applications.md) · [job-scheduling.md](spark-docs/job-scheduling.md)
- **RDD 与核心 API**：[rdd-programming-guide.md](spark-docs/rdd-programming-guide.md)
- **Spark SQL / DataFrame**：[sql-programming-guide.md](spark-docs/sql-programming-guide.md)（含数据源、Hive 表、JDBC、聚合、联结等 `sql-*` 子章节；另有 [sql-ref.md](spark-docs/sql-ref.md) 及 `api/` 下编程指南）
- **流处理**：[streaming-programming-guide.md](spark-docs/streaming-programming-guide.md)（DStream）· [structured-streaming-programming-guide.md](spark-docs/structured-streaming-programming-guide.md)（Structured Streaming）
- **调优与运维**：[tuning.md](spark-docs/tuning.md) · [configuration.md](spark-docs/configuration.md) · [monitoring.md](spark-docs/monitoring.md) · [hardware-provisioning.md](spark-docs/hardware-provisioning.md) · [security.md](spark-docs/security.md)
- **MLlib**：[mllib-guide.md](spark-docs/mllib-guide.md)（分类/回归、聚类、协同过滤、决策树、集成、特征抽取、评估等 `mllib-*.md`）
- **中文笔记**：[Spark简介.md](BigData-Notes/notes/Spark简介.md) · [Spark_RDD.md](BigData-Notes/notes/Spark_RDD.md) · [Spark_Transformation和Action算子.md](BigData-Notes/notes/Spark_Transformation和Action算子.md) · [Spark累加器与广播变量.md](BigData-Notes/notes/Spark累加器与广播变量.md) · [Spark部署模式与作业提交.md](BigData-Notes/notes/Spark部署模式与作业提交.md)
- **Spark SQL（中文）**：[SparkSQL_Dataset和DataFrame简介.md](BigData-Notes/notes/SparkSQL_Dataset和DataFrame简介.md) · [SparkSQL常用聚合函数.md](BigData-Notes/notes/SparkSQL常用聚合函数.md) · [SparkSQL联结操作.md](BigData-Notes/notes/SparkSQL联结操作.md) · [SparkSQL外部数据源.md](BigData-Notes/notes/SparkSQL外部数据源.md)
- **Spark Streaming（中文）**：[Spark_Streaming与流处理.md](BigData-Notes/notes/Spark_Streaming与流处理.md) · [Spark_Streaming基本操作.md](BigData-Notes/notes/Spark_Streaming基本操作.md) · [Spark_Structured_API的基本使用.md](BigData-Notes/notes/Spark_Structured_API的基本使用.md) · [Spark_Streaming整合Kafka.md](BigData-Notes/notes/Spark_Streaming整合Kafka.md) · [Spark_Streaming整合Flume.md](BigData-Notes/notes/Spark_Streaming整合Flume.md)
- **内核剖析（中文）**：[SparkInternals/readme.md](SparkInternals/readme.md)（总目录）→ [1-Overview.md](SparkInternals/markdown/1-Overview.md) · [2-JobLogicalPlan.md](SparkInternals/markdown/2-JobLogicalPlan.md) · [3-JobPhysicalPlan.md](SparkInternals/markdown/3-JobPhysicalPlan.md) · [4-shuffleDetails.md](SparkInternals/markdown/4-shuffleDetails.md) · [5-Architecture.md](SparkInternals/markdown/5-Architecture.md) · [6-CacheAndCheckpoint.md](SparkInternals/markdown/6-CacheAndCheckpoint.md) · [7-Broadcast.md](SparkInternals/markdown/7-Broadcast.md)
- **源码解析（中文）**：[CoolplaySpark/README.md](CoolplaySpark/README.md) → [Spark Streaming 源码解析系列/readme.md](CoolplaySpark/Spark%20Streaming%20源码解析系列/readme.md) · [Structured Streaming 源码解析系列/README.md](CoolplaySpark/Structured%20Streaming%20源码解析系列/README.md) · [Spark 资源集合/README.md](CoolplaySpark/Spark%20资源集合/README.md)
- 面试：[Spark（一）.md](God-Of-BigData/面试系列/Spark面试题整理/Spark（一）.md) · [Spark（二）.md](God-Of-BigData/面试系列/Spark面试题整理/Spark（二）.md) · [Spark（三）.md](God-Of-BigData/面试系列/Spark面试题整理/Spark（三）.md) · [Spark（四）.md](God-Of-BigData/面试系列/Spark面试题整理/Spark（四）.md)

### 4. Flink

- **官方中文文档**：[flink-docs/content.zh/docs/getting-started/datastream.md](flink-docs/content.zh/docs/getting-started/datastream.md) · [quickstart-sql.md](flink-docs/content.zh/docs/getting-started/quickstart-sql.md) · [local_installation.md](flink-docs/content.zh/docs/getting-started/local_installation.md) · [flink-operations-playground.md](flink-docs/content.zh/docs/getting-started/flink-operations-playground.md)
- **概念**：[concepts/overview.md](flink-docs/content.zh/docs/concepts/overview.md) · [flink-architecture.md](flink-docs/content.zh/docs/concepts/flink-architecture.md) · [stateful-stream-processing.md](flink-docs/content.zh/docs/concepts/stateful-stream-processing.md) · [time.md](flink-docs/content.zh/docs/concepts/time.md) · [glossary.md](flink-docs/content.zh/docs/concepts/glossary.md)
- **入门教程（learn-flink）**：[learn-flink/overview.md](flink-docs/content.zh/docs/learn-flink/overview.md) · [datastream_api.md](flink-docs/content.zh/docs/learn-flink/datastream_api.md) · [event_driven.md](flink-docs/content.zh/docs/learn-flink/event_driven.md) · [streaming_analytics.md](flink-docs/content.zh/docs/learn-flink/streaming_analytics.md) · [etl.md](flink-docs/content.zh/docs/learn-flink/etl.md) · [fault_tolerance.md](flink-docs/content.zh/docs/learn-flink/fault_tolerance.md) · [table_api.md](flink-docs/content.zh/docs/learn-flink/table_api.md)
- **DataStream API 与库**：`flink-docs/content.zh/docs/libs/`（事件时间、窗口、算子、状态、Checkpoint、容错、Watermark 等）、`flink-docs/content.zh/docs/dev/`（数据类型、序列化、算子、执行模式等）
- **Table API / SQL**：[sql/overview.md](flink-docs/content.zh/docs/sql/overview.md) · [sql/function-basics.md](flink-docs/content.zh/docs/sql/function-basics.md) · [sql/catalogs.md](flink-docs/content.zh/docs/sql/catalogs.md)（另有 `sql/reference`、`sql/hive-compatibility`、`sql/materialized-table`）
- **部署**：`flink-docs/content.zh/docs/deployment/`（Standalone / YARN / K8s / 高可用 / 资源提供者）
- **运维与状态**：[ops/state/checkpoints.md](flink-docs/content.zh/docs/ops/state/checkpoints.md)（另有 `ops/` 下 Metrics、配置、升级/迁移、REST API 等）
- **Connectors 与内部原理**：`flink-docs/content.zh/docs/connectors/`、`flink-docs/content.zh/docs/internals/`（Job 调度、内存管理、Task 执行等）
- **中文笔记**：[Flink核心概念综述.md](BigData-Notes/notes/Flink核心概念综述.md) · [Flink_Data_Source.md](BigData-Notes/notes/Flink_Data_Source.md) · [Flink_Data_Transformation.md](BigData-Notes/notes/Flink_Data_Transformation.md) · [Flink_Data_Sink.md](BigData-Notes/notes/Flink_Data_Sink.md) · [Flink_Windows.md](BigData-Notes/notes/Flink_Windows.md) · [Flink状态管理与检查点机制.md](BigData-Notes/notes/Flink状态管理与检查点机制.md) · [Flink开发环境搭建.md](BigData-Notes/notes/Flink开发环境搭建.md)
- **实战系列（中文）**：[God-Of-BigData/Flink/](God-Of-BigData/Flink)（时间戳和水印、Broadcast 广播变量、重启策略、分布式缓存、Kafka Connector、Table & SQL、Redis Sink 等）、[God-Of-BigData/Flink漫谈系列/](God-Of-BigData/Flink漫谈系列)

### 5. HBase

- 基础与架构：[Hbase简介.md](BigData-Notes/notes/Hbase简介.md) · [Hbase系统架构及数据结构.md](BigData-Notes/notes/Hbase系统架构及数据结构.md) · [Hbase_Shell.md](BigData-Notes/notes/Hbase_Shell.md) · [Hbase_Java_API.md](BigData-Notes/notes/Hbase_Java_API.md)
- 进阶：[Hbase过滤器详解.md](BigData-Notes/notes/Hbase过滤器详解.md) · [Hbase协处理器详解.md](BigData-Notes/notes/Hbase协处理器详解.md) · [Hbase容灾与备份.md](BigData-Notes/notes/Hbase容灾与备份.md) · [Hbase的SQL中间层_Phoenix.md](BigData-Notes/notes/Hbase的SQL中间层_Phoenix.md) · [Spring+Mybtais+Phoenix整合.md](BigData-Notes/notes/Spring+Mybtais+Phoenix整合.md)
- 面试：[HBase.md](God-Of-BigData/面试系列/HBase面试题整理/HBase.md)

### 6. Kafka 与流式数据管道

- Kafka：[Kafka简介.md](BigData-Notes/notes/Kafka简介.md) · [Kafka生产者详解.md](BigData-Notes/notes/Kafka生产者详解.md) · [Kafka消费者详解.md](BigData-Notes/notes/Kafka消费者详解.md) · [Kafka深入理解分区副本机制.md](BigData-Notes/notes/Kafka深入理解分区副本机制.md) · [Flume整合Kafka.md](BigData-Notes/notes/Flume整合Kafka.md)
- Kafka 系列（中文）：[Apache-Kafka简介.md](God-Of-BigData/Kafka/Apache-Kafka简介.md) · [Apache-Kafka核心概念.md](God-Of-BigData/Kafka/Apache-Kafka核心概念.md) · [Apache-Kafka安装和使用.md](God-Of-BigData/Kafka/Apache-Kafka安装和使用.md) · [Apache-Kafka编程实战.md](God-Of-BigData/Kafka/Apache-Kafka编程实战.md)（另有核心组件与流程：控制器/协调器/副本管理器/日志管理器）
- Storm：[Storm和流处理简介.md](BigData-Notes/notes/Storm和流处理简介.md) · [Storm核心概念详解.md](BigData-Notes/notes/Storm核心概念详解.md) · [Storm编程模型详解.md](BigData-Notes/notes/Storm编程模型详解.md) · [Storm集成Kakfa.md](BigData-Notes/notes/Storm集成Kakfa.md) · [Storm集成HBase和HDFS.md](BigData-Notes/notes/Storm集成HBase和HDFS.md) · [Storm集成Redis详解.md](BigData-Notes/notes/Storm集成Redis详解.md)
- 面试：[Kafka（一）.md](God-Of-BigData/面试系列/Kafka面试题整理/Kafka（一）.md) · [Kafka（二）.md](God-Of-BigData/面试系列/Kafka面试题整理/Kafka（二）.md) · [Flume.md](God-Of-BigData/面试系列/Flume面试题整理/Flume.md)

### 7. ClickHouse（中文官方文档）

- **快速开始**：[clickhouse-docs/zh/get-started/index.md](clickhouse-docs/zh/get-started/index.md) · [quickstarts/home.md](clickhouse-docs/zh/get-started/quickstarts/home.md) · [create-your-first-mergetree-table.md](clickhouse-docs/zh/get-started/quickstarts/create-your-first-mergetree-table.md) · [creating-tables.md](clickhouse-docs/zh/get-started/quickstarts/creating-tables.md) · [writing-queries.md](clickhouse-docs/zh/get-started/quickstarts/writing-queries.md)
- **核心概念**：[concepts/index.md](clickhouse-docs/zh/concepts/index.md) · [core-concepts/index.md](clickhouse-docs/zh/concepts/core-concepts/index.md)（parts/partitions/merges/primary-indexes/query-parallelism）· [academic-overview.md](clickhouse-docs/zh/concepts/core-concepts/academic-overview.md) · [features/index.md](clickhouse-docs/zh/concepts/features/index.md)
- **表引擎**：[reference/engines/table-engines/mergetree-family/mergetree.md](clickhouse-docs/zh/reference/engines/table-engines/mergetree-family/mergetree.md) · [mergetree-family/index.md](clickhouse-docs/zh/reference/engines/table-engines/mergetree-family/index.md)（Replacing/Aggregating/Collapsing/Coalescing/Graphite 等 MergeTree 变体）· `reference/engines/database-engines/` · `reference/engines/table-engines/log-family|special|integrations/`
- **SQL 语句**：`clickhouse-docs/zh/reference/statements/`（DDL：`create/`、`alter/`、`drop`；DML：`insert`、`update`；系统与运维：`system`、`show`、`explain`、`backup` 等）
- **数据类型**：`clickhouse-docs/zh/reference/data-types/`
- **指南**：`clickhouse-docs/zh/guides/`（use-cases、clickhouse、oss），`concepts/features/` 下按主题分 backup-restore、configuration、interfaces、materialized-views、operations、performance、projections、security、tools-and-utilities 等

### 8. Apache Doris（中文官方文档）

- **了解 Doris**：[what-is-apache-doris.md](doris-docs/current/getting-started/what-is-apache-doris.md) · [intro.md](doris-docs/current/getting-started/intro.md) · [quick-start.md](doris-docs/current/getting-started/quick-start.md) · [before-you-start-the-poc.md](doris-docs/current/getting-started/before-you-start-the-poc.md)
- **架构与版本**：[system-architecture.md](doris-docs/current/features-architecture/system-architecture.md) · [product-concepts.md](doris-docs/current/features-architecture/product-concepts.md) · [versioning.md](doris-docs/current/features-architecture/versioning.md)
- **安装部署**：[install/intro.md](doris-docs/current/install/intro.md) · [choosing-deployment-mode.md](doris-docs/current/install/choosing-deployment-mode.md)（另有 `deploy-manually/`、`deploy-on-kubernetes/`、`deploy-on-cloud/`、`preparation/`）
- **建表与数据模型**：[table-design/overview.md](doris-docs/current/table-design/overview.md) · [data-model/intro.md](doris-docs/current/table-design/data-model/intro.md) · [duplicate.md](doris-docs/current/table-design/data-model/duplicate.md) · [aggregate.md](doris-docs/current/table-design/data-model/aggregate.md) · [unique.md](doris-docs/current/table-design/data-model/unique.md) · [merge-on-write.md](doris-docs/current/table-design/data-model/merge-on-write.md) · [data-type.md](doris-docs/current/table-design/data-type.md) · `data-partitioning/`、`tiered-storage/`、`index/`
- **数据导入与导出**：[data-operate/overview.md](doris-docs/current/data-operate/overview.md) · [import/load-manual.md](doris-docs/current/data-operate/import/load-manual.md) · [export/export-overview.md](doris-docs/current/data-operate/export/export-overview.md) · `update/`、`delete/`、`incremental/`、`transaction.md`
- **查询与查询加速**：[query-data/querying-overview.md](doris-docs/current/query-data/querying-overview.md) · [query-data/join.md](doris-docs/current/query-data/join.md) · `query-acceleration/`（物化视图、索引、缓存、JOIN 优化、性能调优、Query Profile）
- **运维与管理**：`admin-manual/`（集群管理、配置、日志、鉴权、审计、监控、workload 管理、trouble-shooting）、`observability/`、`compute-storage-decoupled/`（存算分离）
- **SQL 手册**：`sql-manual/`（`sql-statements/` DDL/DML/管理语句 + `sql-functions/` 聚合/窗口/标量/表函数等）
- **连接与生态**：`connection-integration/`（Arrow Flight SQL、MySQL 协议、数据集成）、`lakehouse/`（Catalog、外部存储、文件格式、Hive/Iceberg/Hudi 等）、`migration/`、`faq/`

### 9. 数据集成与调度（DataX / SeaTunnel / Sqoop / Flume / Azkaban）

- **DataX（阿里开源离线同步工具）**：[DataX/README.md](DataX/README.md) · [introduction.md](DataX/introduction.md) · [userGuid.md](DataX/userGuid.md) · [dataxPluginDev.md](DataX/dataxPluginDev.md)；各插件文档在对应插件目录 `doc/*.md`（如 [mysqlreader/doc/mysqlreader.md](DataX/mysqlreader/doc/mysqlreader.md)、[hdfswriter/doc/hdfswriter.md](DataX/hdfswriter/doc/hdfswriter.md)、[clickhousewriter/doc/clickhousewriter.md](DataX/clickhousewriter/doc/clickhousewriter.md)、[doriswriter/doc/doriswriter.md](DataX/doriswriter/doc/doriswriter.md) 等）
- **SeaTunnel（Apache 数据集成引擎，中文官方文档）**：[seatunnel-docs/zh/introduction/about.md](seatunnel-docs/zh/introduction/about.md) · [how-it-works.md](seatunnel-docs/zh/introduction/how-it-works.md) · [getting-started/overview.md](seatunnel-docs/zh/getting-started/overview.md) · [getting-started/job-configuration-guide.md](seatunnel-docs/zh/getting-started/job-configuration-guide.md)
  - Connectors：[connectors/source-overview.md](seatunnel-docs/zh/connectors/source-overview.md) · [connectors/sink-overview.md](seatunnel-docs/zh/connectors/sink-overview.md) · [connectors/overview.md](seatunnel-docs/zh/connectors/overview.md)（`source/`、`sink/` 下数百个 Source/Sink 插件文档）
  - Transforms 与引擎：[transforms/overview.md](seatunnel-docs/zh/transforms/overview.md) · [engines/overview.md](seatunnel-docs/zh/engines/overview.md)（Zeta / Flink / Spark 引擎） · [engines/spark.md](seatunnel-docs/zh/engines/spark.md)、[engines/flink.md](seatunnel-docs/zh/engines/flink.md)
  - 架构：[architecture/overview.md](seatunnel-docs/zh/architecture/overview.md) · [architecture/engine/engine-architecture.md](seatunnel-docs/zh/architecture/engine/engine-architecture.md) · [architecture/fault-tolerance/checkpoint-mechanism.md](seatunnel-docs/zh/architecture/fault-tolerance/checkpoint-mechanism.md) · [architecture/fault-tolerance/exactly-once.md](seatunnel-docs/zh/architecture/fault-tolerance/exactly-once.md)
  - 其他：`tools/`、`developer/`、`changelog/`、`ai-cli/`、`edge-agent/`、[faq.md](seatunnel-docs/zh/faq.md)
- **Sqoop / Flume / Azkaban（中文笔记）**：[Sqoop简介与安装.md](BigData-Notes/notes/Sqoop简介与安装.md) · [Sqoop基本使用.md](BigData-Notes/notes/Sqoop基本使用.md) · [Flume简介及基本使用.md](BigData-Notes/notes/Flume简介及基本使用.md) · [Flume整合Kafka.md](BigData-Notes/notes/Flume整合Kafka.md) · [Azkaban简介.md](BigData-Notes/notes/Azkaban简介.md) · [Azkaban_Flow_1.0_的使用.md](BigData-Notes/notes/Azkaban_Flow_1.0_的使用.md) · [Azkaban_Flow_2.0_的使用.md](BigData-Notes/notes/Azkaban_Flow_2.0_的使用.md)

### 10. 数据仓库、OLAP 与实战

- 实战系列：[Flink实战.md](God-Of-BigData/实战系列文章/Flink实战.md) · [Spark实战.md](God-Of-BigData/实战系列文章/Spark实战.md) · [Kafka实战.md](God-Of-BigData/实战系列文章/Kafka实战.md) · [数据仓库.md](God-Of-BigData/实战系列文章/数据仓库.md) · [OLAP.md](God-Of-BigData/实战系列文章/OLAP.md)
- 列式 OLAP 引擎：ClickHouse（见第 7 节）、Apache Doris（见第 8 节）、DataX/SeaTunnel 同步（见第 9 节）
- 调度与工作流：[Azkaban简介.md](BigData-Notes/notes/Azkaban简介.md) 及 Flow 1.0/2.0 使用

### 11. 分布式理论与大数据面试

- 分布式理论（中文）：[分布式系统的一些基本概念.md](God-Of-BigData/分布式理论/分布式系统的一些基本概念.md) · [分布式系统理论基础一： 一致性、2PC和3PC.md](God-Of-BigData/分布式理论/分布式系统理论基础一：%20一致性、2PC和3PC.md) · [分布式系统理论基础二-CAP.md](God-Of-BigData/分布式理论/分布式系统理论基础二-CAP.md) · [分布式系统理论进阶 - Paxos.md](God-Of-BigData/分布式理论/分布式系统理论进阶%20-%20Paxos.md) · [分布式系统理论进阶 - Raft、Zab.md](God-Of-BigData/分布式理论/分布式系统理论进阶%20-%20Raft、Zab.md) · [分布式锁的解决方案.md](God-Of-BigData/分布式理论/分布式锁的解决方案.md) · [分布式事务的解决方案.md](God-Of-BigData/分布式理论/分布式事务的解决方案.md) · [分布式ID生成器解决方案.md](God-Of-BigData/分布式理论/分布式ID生成器解决方案.md)
- Zookeeper 与 RPC：[Zookeeper简介及核心概念.md](BigData-Notes/notes/Zookeeper简介及核心概念.md) · [Zookeeper常用Shell命令.md](BigData-Notes/notes/Zookeeper常用Shell命令.md) · [Zookeeper_Java客户端Curator.md](BigData-Notes/notes/Zookeeper_Java客户端Curator.md) · [Zookeeper_ACL权限控制.md](BigData-Notes/notes/Zookeeper_ACL权限控制.md) · [Zookeeper面试题总结/Zookeeper.md](God-Of-BigData/面试系列/Zookeeper面试题总结/Zookeeper.md) · [RPC的原理和框架.md](God-Of-BigData/RPC/RPC的原理和框架.md)
- 面试题汇总：[面试系列.md](God-Of-BigData/实战系列文章/面试系列.md)；分组件面试题在 [God-Of-BigData/面试系列/](God-Of-BigData/面试系列)（Hadoop / Hive / Spark / Kafka / HBase / Flume / Zookeeper）；`BigData-Notes` 各组件章节末尾也有对应总结

## 推荐阅读顺序

1. **先建立全景**：`BigData-Notes/README.md`（按组件扫一遍）→ `BigData-Notes/notes/大数据学习路线.md` → `God-Of-BigData/README.md`。
2. **存储与计算底座**：Hadoop（`Hadoop-HDFS.md` → `Hadoop-MapReduce.md` → `Hadoop-YARN.md`）→ Hive（`Hive简介及核心概念.md` → DDL/DML → 分区/分桶）→ HBase（`Hbase简介.md` → `Hbase系统架构及数据结构.md`）。
3. **离线计算**：`Spark简介.md` → `spark-docs/quick-start.md` → `rdd-programming-guide.md` → `sql-programming-guide.md` → `BigData-Notes` 的 SparkSQL/Streaming 笔记 → 进阶读 `SparkInternals/readme.md`（内核）与 `CoolplaySpark`（源码解析）。
4. **实时计算**：`BigData-Notes/notes/Flink核心概念综述.md` → `flink-docs/content.zh/docs/getting-started/datastream.md` → `learn-flink/` → `concepts/stateful-stream-processing.md` → `sql/overview.md` → `ops/state/checkpoints.md` → `God-Of-BigData/Flink/` 实战系列。
5. **OLAP 分析**：`clickhouse-docs/zh/get-started/index.md` → `quickstarts/create-your-first-mergetree-table.md` → `reference/engines/table-engines/mergetree-family/mergetree.md` → `reference/statements/`；`doris-docs/current/getting-started/quick-start.md` → `table-design/data-model/intro.md` → `data-operate/import/load-manual.md` → `query-data/querying-overview.md` → `query-acceleration/`。
6. **数据集成**：`DataX/introduction.md` → `userGuid.md` → 对应 Reader/Writer 插件文档；`seatunnel-docs/zh/introduction/about.md` → `getting-started/overview.md` → `connectors/source-overview.md` / `sink-overview.md`。
7. **面试冲刺**：`God-Of-BigData/面试系列/` 分组件刷题（Hadoop/Hive/Spark/Kafka/HBase/Flume/Zookeeper）→ `实战系列文章/面试系列.md` → `BigData-Notes` 各组件笔记查漏补缺。

## 统计

- 来源仓库：**10** 个
- Markdown 文件：**3910** 个（来源文档 3908 个 + 本目录 `README.md`、`SOURCES.md` 2 个）
- 其他文本：**1** 个（`DataX/license.txt`）；`licenses/` 下 **10** 份许可证/许可声明
- 总文件数：**3921**；文本总大小：**约 34.2 MB**（磁盘占用约 45 MB，主要为 4K 文件块开销）
- 无图片 / 视频 / PDF / 电子书 / ipynb 文件；无 0 字节文件；无单文件 > 2 MB
- 语言分布：中文为主（`BigData-Notes`、`God-Of-BigData`、`flink-docs`、`clickhouse-docs`、`doris-docs`、`seatunnel-docs`、`CoolplaySpark`、`SparkInternals`）；英文为 `spark-docs`（Spark 官方文档）及 `DataX` 部分插件文档

## 说明与约定

- **只收文字**：仅拷贝 `.md`（及 `DataX/license.txt`、各来源 LICENSE）；不下载图片、示例代码、构建脚本、jar、PDF/ipynb 等。
- **图片改写**：文中相对图片链接已改写为 `raw.githubusercontent.com` 固定 commit 链接；`flink-docs` 的 `/fig/...`、`clickhouse-docs` 的 `/images/...`、`doris-docs` 的 `/images/...` 根绝对路径分别改写为 `apache/flink` 的 `docs/static/fig/`、`ClickHouse/ClickHouse` 的 `docs/images/`、`apache/doris-website` 的 `static/images/`。已抽检 7 条链接均返回 200。
- **MDX 转 MD**：`ClickHouse/ClickHouse` 中文文档与 `apache/doris-website` 中文文档上游均为 Mintlify/Docusaurus 的 `.mdx` 文件，已按纯文本重命名为 `.md` 保存（frontmatter 与 `<Tabs>`/`<Note>`/`<Frame>` 等 JSX 标签保留原样，未做渲染转换），个别文档内指向其他文档站的绝对路径链接（如 `/docs/...`）保持原样、离线不可跳转。
- **去重与取舍**：`God-Of-BigData` 未收录 `大数据框架学习/`（与 `BigData-Notes/notes/` 内容重复）、`JVM/`、`Java高级特性增强/`、`NIO/`、`Netty/`、`并发容器/`、`Linux基础/`（与 `01-java`、`03-cs-basics` 等目录重叠），只保留大数据相关目录与面试/分布式/实战文章。`SparkInternals` 未收录 `markdown/thai/`、`markdown/english/` 翻译目录、`EnglishVersion/`（仅 3 篇，已收录）以外的图片与 PDF。
- **0 字节文件**：`apache/seatunnel` 的 `docs/zh/connectors/changelog/connector-*.md` 共 44 个上游为空文件，已删除未收录。
- **上游已知问题**：`God-Of-BigData/Flink/Flink从入门到放弃(入门篇4)-DataStreamAPI.md` 中 1 处图片使用 Evernote 本地 URI（`evernotecid://...`），无法改写为网络地址，属上游原文遗留。
- **许可证提示**：详见 [SOURCES.md](SOURCES.md) 与 `licenses/`。`heibaiying/BigData-Notes`、`wangzhiwubigdata/God-Of-BigData`、`lw-lin/CoolplaySpark`、`JerryLead/SparkInternals` 均**未声明许可证**，仅作个人学习参考，版权归原作者；`apache/flink`、`apache/spark`、`alibaba/DataX`、`apache/seatunnel`、`ClickHouse/ClickHouse`、`apache/doris-website` 为 Apache-2.0。
- **未收录的官方文档仓库**：`apache/doris` 仓库内 `docs/zh-CN/` 仅剩 1 篇 README（中文文档已迁至 `apache/doris-website`，故改收该仓库）；`apache/hive`、`apache/hbase` 仓库内没有成体系的官方参考文档 Markdown/AsciiDoc（仅 dev-support 说明与网站落地页），未收录，详见 SOURCES.md。
