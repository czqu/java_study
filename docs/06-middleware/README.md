# 06 · 中间件（Middleware）

本目录收录开源项目中**中间件**相关的文字资料，覆盖：消息队列（RocketMQ / Kafka / RabbitMQ）、RPC（Dubbo）、注册中心与配置中心（Nacos / ZooKeeper）、网络框架（Netty）、分布式事务（Seata）、可观测性（SkyWalking）、分库分表与数据网关（ShardingSphere）、缓存源码笔记（Redis）等。

- **只含文字**：`.md` / `.txt`（不含图片、视频、PDF、二进制）。
- **图片不落盘**：正文中的图片链接已改写为指向原仓库固定 commit 的 `raw.githubusercontent.com` 链接，需要看图请联网访问。
- **保留原路径**：各来源在 `<repo>/` 下按原仓库相对路径存放，便于与上游对照。
- **中文优先**：官方中文文档优先收录；英文官方文档保留核心章节（见各条目标注）。
- 来源、commit、许可证与裁剪说明见 [`SOURCES.md`](./SOURCES.md)，许可证文本见 [`licenses/`](./licenses/)。

## 统计

| 项目 | 数值 |
|------|------|
| 来源仓库数 | 16 |
| 正文文件数 | 2694（2680 `.md` + 14 `.txt`） |
| 目录文档（README/SOURCES） | 2 |
| 许可证/声明文件数 | 23 |
| 文件总数 | 2719 |
| 目录占用（`du -sh`） | 约 30 MB（纯文本实际约 21.7 MB） |
| 语言 | 中文为主，另有英文官方文档（Kafka、SkyWalking、ZooKeeper、RabbitMQ） |

## 来源一览

| 来源目录 | 原仓库 | 语言 | 一句话说明 | 入口 |
|----------|--------|------|-----------|------|
| `rocketmq/` | apache/rocketmq | 中/英 | RocketMQ 官方设计、架构、特性、运维、最佳实践文档 | [`docs/cn/README.md`](./rocketmq/docs/cn/README.md) |
| `rocketmq-site/` | apache/rocketmq-site | 中 | RocketMQ 新版官网 5.x 文档（概念、收发消息、部署、最佳实践、流/MQTT/EventBridge） | [`docs/00-introduction/01whychoose.md`](./rocketmq-site/docs/00-introduction/01whychoose.md) |
| `kafka-site/` | apache/kafka-site | 英 | Kafka 官方文档 4.4 版（设计、协议、实现、配置、运维、安全、Streams） | [`content/en/44/_index.md`](./kafka-site/content/en/44/_index.md) |
| `rabbitmq-website/` | rabbitmq/rabbitmq-website | 英 | RabbitMQ 官方文档（概念、集群、高可用、确认、死信、 federation 等）与 7 组官方教程 | [`docs/index.md`](./rabbitmq-website/docs/index.md) |
| `dubbo-website/` | apache/dubbo-website | 中 | Dubbo 官方中文文档：Dubbo 3 文档、2.7 文档、多语言 SDK 手册 | [`content/zh-cn/docs/Introduction.md`](./dubbo-website/content/zh-cn/docs/Introduction.md) |
| `netty/` | netty/netty | 英 | Netty 仓库 README 入口（官方文档在 netty.io） | [`README.md`](./netty/README.md) |
| `netty-4-user-guide/` | waylau/netty-4-user-guide | 中 | 《Netty 4.x 用户指南》中文翻译（GitBook 结构） | [`SUMMARY.md`](./netty-4-user-guide/SUMMARY.md) |
| `netty-study/` | huang054/netty-study | 中 | Netty 4.1 源码学习笔记（单篇长文） | [`README.md`](./netty-study/README.md) |
| `zookeeper/` | apache/zookeeper | 英 | ZooKeeper 官网文档（转 md）、Zab 协议规范、recipes/contrib 模块说明 | [`zookeeper-website/docs/index.md`](./zookeeper/zookeeper-website/docs/index.md) |
| `nacos/` | alibaba/nacos | 中 | Nacos 源码仓库 README 与设计草稿 | [`README.md`](./nacos/README.md) |
| `nacos-website/` | nacos-group/nacos-group.github.io | 中 | Nacos 官方中文文档最新版（概念、快速开始、运维、SDK、配置/服务管理、插件） | [`src/content/docs/latest/zh-cn/what-is-nacos.md`](./nacos-website/src/content/docs/latest/zh-cn/what-is-nacos.md) |
| `seata/` | apache/seata | 中/英 | Seata README 与中/英文 Release Notes（官网文档未在 GitHub 维护，见 SOURCES） | [`README.md`](./seata/README.md) |
| `skywalking/` | apache/skywalking | 英 | SkyWalking 官方英文文档（概念与设计、探针、OAP 后端配置、UI、SWIP 提案） | [`docs/README.md`](./skywalking/docs/README.md) |
| `skywalking-website/` | apache/skywalking-website | 中 | SkyWalking 官网中文博客与实践文章（源码解析、告警、Profiling、Service Mesh 等） | [`content/zh/`](./skywalking-website/content/zh) |
| `shardingsphere/` | apache/shardingsphere | 中/英 | ShardingSphere 官方文档（概览、快速开始、特性、参考、用户手册：JDBC/Proxy） | [`docs/document/content/overview/_index.cn.md`](./shardingsphere/docs/document/content/overview/_index.cn.md) |
| `source-code-hunter/` | doocs/source-code-hunter | 中 | 源码赏析：RocketMQ 存储/消费链路、Nacos 服务发现、Redis 数据结构、Spring Cloud 组件笔记 | [`docs/rocketmq/rocketmq-send-message.md`](./source-code-hunter/docs/rocketmq/rocketmq-send-message.md) |

## 分类导航

### 1. 消息队列

| 主题 | 资料 | 位置 |
|------|------|------|
| **RocketMQ** 架构与概念 | 架构、概念、特性、设计文档 | [`rocketmq/docs/cn/architecture.md`](./rocketmq/docs/cn/architecture.md)、[`design.md`](./rocketmq/docs/cn/design.md)、[`concept.md`](./rocketmq/docs/cn/concept.md)、[`features.md`](./rocketmq/docs/cn/features.md) |
| RocketMQ 存储/通信/事务设计（英文专题） | Design_Store、Design_Remoting、Design_Transaction、Design_Filter、Design_LoadBalancing、Design_Query | [`rocketmq/docs/en/design.md`](./rocketmq/docs/en/design.md)、[`Design_Store.md`](./rocketmq/docs/en/Design_Store.md)、[`Design_Transaction.md`](./rocketmq/docs/en/Design_Transaction.md) |
| RocketMQ 使用与运维 | 最佳实践、部署、运维、FAQ、ACL、Controller、Proxy、DLedger | [`rocketmq/docs/cn/best_practice.md`](./rocketmq/docs/cn/best_practice.md)、[`operation.md`](./rocketmq/docs/cn/operation.md)、[`FAQ.md`](./rocketmq/docs/cn/FAQ.md) |
| RocketMQ 官网 5.x 文档 | 快速开始、Producer、Consumer、部署、最佳实践、Streams/MQTT/EventBridge | [`rocketmq-site/docs/01-quickstart/01quickstart.md`](./rocketmq-site/docs/01-quickstart/01quickstart.md)、[`02-producer/01concept1.md`](./rocketmq-site/docs/02-producer/01concept1.md)、[`03-consumer/01concept2.md`](./rocketmq-site/docs/03-consumer/01concept2.md)、[`05-bestPractice/01bestpractice.md`](./rocketmq-site/docs/05-bestPractice/01bestpractice.md) |
| RocketMQ 源码分析（中文） | 发送/存储/CommitLog/ConsumeQueue/拉取消费/IndexFile | [`source-code-hunter/docs/rocketmq/rocketmq-send-message.md`](./source-code-hunter/docs/rocketmq/rocketmq-send-message.md)、[`rocketmq-commitlog.md`](./source-code-hunter/docs/rocketmq/rocketmq-commitlog.md)、[`rocketmq-consumequeue.md`](./source-code-hunter/docs/rocketmq/rocketmq-consumequeue.md)、[`rocketmq-pullmessage.md`](./source-code-hunter/docs/rocketmq/rocketmq-pullmessage.md) |
| **Kafka** 设计与协议 | 设计文档（英文，Kafka 核心长文）+ 协议 | [`kafka-site/content/en/44/design/design.md`](./kafka-site/content/en/44/design/design.md)、[`protocol.md`](./kafka-site/content/en/44/design/protocol.md) |
| Kafka 实现原理 | 日志存储、消息格式、网络层、消息与分区 | [`content/en/44/implementation/log.md`](./kafka-site/content/en/44/implementation/log.md)、[`message-format.md`](./kafka-site/content/en/44/implementation/message-format.md)、[`network-layer.md`](./kafka-site/content/en/44/implementation/network-layer.md) |
| Kafka 运维/安全/Streams | 监控、KRaft、副本、SASL/SSL/ACL、Streams DSL | [`content/en/44/operations/_index.md`](./kafka-site/content/en/44/operations/_index.md)、[`security-overview.md`](./kafka-site/content/en/44/security/security-overview.md)、[`streams/_index.md`](./kafka-site/content/en/44/streams/_index.md) |
| **RabbitMQ** 核心概念 | 入门、AMQP、交换机、队列、确认、死信、TTL、优先级 | [`rabbitmq-website/docs/index.md`](./rabbitmq-website/docs/index.md)、[`amqp.md`](./rabbitmq-website/docs/amqp.md)、[`confirms.md`](./rabbitmq-website/docs/confirms.md)、[`dlx.md`](./rabbitmq-website/docs/dlx.md) |
| RabbitMQ 集群与高可用 | 集群组建、网络分区、quorum queue、联邦、shovel | [`clustering.md`](./rabbitmq-website/docs/clustering.md)、[`cluster-formation.md`](./rabbitmq-website/docs/cluster-formation.md)、[`partitions.md`](./rabbitmq-website/docs/partitions.md)、[`quorum-queues/index.md`](./rabbitmq-website/docs/quorum-queues/index.md) |
| RabbitMQ 教程 | 1~7 号官方教程（Java/Python/Go/JS 等多语言版本） | [`rabbitmq-website/tutorials/index.md`](./rabbitmq-website/tutorials/index.md) |
| MQ 横向对比 | RabbitMQ 官方对比 Kafka 等 | [`rabbitmq-website/docs/compare/index.md`](./rabbitmq-website/docs/compare/index.md)、[`compare/kafka.md`](./rabbitmq-website/docs/compare/kafka.md) |

### 2. RPC（Dubbo）

| 主题 | 资料 | 位置 |
|------|------|------|
| 入门与概念 | 简介、快速开始、Dubbo 3 新特性、核心概念 | [`content/zh-cn/docs/Introduction.md`](./dubbo-website/content/zh-cn/docs/Introduction.md)、[`quick-start.md`](./dubbo-website/content/zh-cn/docs/quick-start.md)、[`new-in-dubbo3.md`](./dubbo-website/content/zh-cn/docs/new-in-dubbo3.md)、[`concepts/_index.md`](./dubbo-website/content/zh-cn/docs/concepts/_index.md) |
| 高级特性 | 服务治理、路由、限流、泛化、异步、推空保护等 | [`content/zh-cn/docs/advanced/`](./dubbo-website/content/zh-cn/docs/advanced) |
| 参考手册 | 配置、协议（Triple/Dubbo）、注册中心、路由规则、SPI、XML 配置 | [`content/zh-cn/docs/references/`](./dubbo-website/content/zh-cn/docs/references) |
| Dubbo 2.7 文档 | 2.7 用户文档、开发指南、运维手册 | [`content/zh-cn/docsv2.7/_index.md`](./dubbo-website/content/zh-cn/docsv2.7/_index.md) |
| 多语言 SDK 手册 | Java/Go/Erlang/Node.js/Python/Rust/Web SDK 手册 | [`content/zh-cn/overview/mannual/_index.md`](./dubbo-website/content/zh-cn/overview/mannual/_index.md) |
| 相关服务调用与网关源码 | Spring Cloud OpenFeign / Gateway / Commons 源码笔记 | [`spring-cloud-openfeign-source-note.md`](./source-code-hunter/docs/SpringCloud/spring-cloud-openfeign-source-note.md)、[`spring-cloud-gateway-source-note.md`](./source-code-hunter/docs/SpringCloud/spring-cloud-gateway-source-note.md) |

### 3. 注册中心与配置中心

| 主题 | 资料 | 位置 |
|------|------|------|
| **Nacos** 概念与架构 | 什么是 Nacos、概念、架构、总览 | [`what-is-nacos.md`](./nacos-website/src/content/docs/latest/zh-cn/what-is-nacos.md)、[`concepts.md`](./nacos-website/src/content/docs/latest/zh-cn/concepts.md)、[`architecture.md`](./nacos-website/src/content/docs/latest/zh-cn/architecture.md) |
| Nacos 快速开始与运维 | 快速开始、运维（部署、集群、参数、监控）、控制台/API | [`quickstart/`](./nacos-website/src/content/docs/latest/zh-cn/quickstart)、[`manual/admin/`](./nacos-website/src/content/docs/latest/zh-cn/manual/admin) |
| Nacos 配置与服务管理 | 配置管理、服务发现与命名、SDK（Java/Go/Python） | [`manual/user/config/`](./nacos-website/src/content/docs/latest/zh-cn/manual/user/config)、[`manual/user/naming/`](./nacos-website/src/content/docs/latest/zh-cn/manual/user/naming)、[`manual/user/java-sdk/`](./nacos-website/src/content/docs/latest/zh-cn/manual/user/java-sdk) |
| Nacos 插件与生态 | 鉴权、控制台、配置插件；Spring Cloud/Dubbo/K8s 集成 | [`plugin/`](./nacos-website/src/content/docs/latest/zh-cn/plugin)、[`ecology/`](./nacos-website/src/content/docs/latest/zh-cn/ecology) |
| Nacos 源码笔记 | 服务发现源码解析 | [`source-code-hunter/docs/nacos/nacos-discovery.md`](./source-code-hunter/docs/nacos/nacos-discovery.md) |
| **ZooKeeper** 入门与数据模型 | 概述、快速开始、数据模型、会话、Watch、一致性保证 | [`zookeeper-website/docs/index.md`](./zookeeper/zookeeper-website/docs/index.md)、[`overview/quick-start.md`](./zookeeper/zookeeper-website/docs/overview/quick-start.md)、[`developer/programmers-guide/`](./zookeeper/zookeeper-website/docs/developer/programmers-guide) |
| ZooKeeper 运维 | 管理指南、动态重配置、配额、JMX、监控审计、快照恢复、通信（Netty） | [`admin-ops/administrators-guide/administration.md`](./zookeeper/zookeeper-website/docs/admin-ops/administrators-guide/administration.md)、[`admin-ops/administrators-guide/communication-using-the-netty-framework.md`](./zookeeper/zookeeper-website/docs/admin-ops/administrators-guide/communication-using-the-netty-framework.md) |
| ZooKeeper 原理与协议 | 内部原理、Zab 协议 TLA+ 规范、系统规范 | [`miscellaneous/internals.md`](./zookeeper/zookeeper-website/docs/miscellaneous/internals.md)、[`zookeeper-specifications/protocol-spec/doc.md`](./zookeeper/zookeeper-specifications/protocol-spec/doc.md)、[`system-spec/doc.md`](./zookeeper/zookeeper-specifications/system-spec/doc.md) |
| ZooKeeper 典型用法 | Recipes（选举、锁、队列）与 contrib 模块说明 | [`zookeeper/zookeeper-recipes/`](./zookeeper/zookeeper-recipes)、[`zookeeper/zookeeper-contrib/`](./zookeeper/zookeeper-contrib) |

### 4. Netty 网络框架

| 主题 | 资料 | 位置 |
|------|------|------|
| 官方入口 | Netty README、HTTP/3、QUIC、Docker 子模块说明 | [`netty/README.md`](./netty/README.md) |
| 中文入门（官方用户指南翻译） | 问题与方案、架构总览（Bootstrap/Channel/Pipeline/ByteBuf/事件模型）、入门示例（Echo/Discard/Time） | [`netty-4-user-guide/SUMMARY.md`](./netty-4-user-guide/SUMMARY.md)、[`Architectural-Overview/Architectural-Overview.md`](./netty-4-user-guide/Architectural-Overview/Architectural-Overview.md)、[`Getting-Started/Writing-a-Discard-Server.md`](./netty-4-user-guide/Getting-Started/Writing-a-Discard-Server.md) |
| 源码级笔记（中文长文） | EventLoop、Pipeline、ByteBuf、启动流程、空轮询 bug 等 | [`netty-study/README.md`](./netty-study/README.md) |

### 5. 分布式事务

| 主题 | 资料 | 位置 |
|------|------|------|
| **Seata** 入口 | 项目介绍、模块结构、快速开始链接 | [`seata/README.md`](./seata/README.md) |
| Seata 版本变更（中文） | 1.4.2 起各版本特性、Bugfix、兼容性说明（AT/TCC/Saga/XA） | [`seata/changes/zh-cn/`](./seata/changes/zh-cn)（新版：[`2.1.0.md`](./seata/changes/zh-cn/2.1.0.md)） |
| Seata 版本变更（英文） | 同上英文版 | [`seata/changes/en-us/`](./seata/changes/en-us) |
| 说明 | Seata 原理/使用文档托管在官网（https://seata.apache.org/zh-cn/docs/overview/what-is-seata ），GitHub 上无对应文档仓库，未镜像 | — |

### 6. 可观测性（SkyWalking）

| 主题 | 资料 | 位置 |
|------|------|------|
| 概念与设计（英文） | 总览、探针、OAP 后端、指标/日志/事件、Service Hierarchy、Profiling、eBPF | [`skywalking/docs/en/concepts-and-designs/overview.md`](./skywalking/docs/en/concepts-and-designs/overview.md)、[`backend-overview.md`](./skywalking/docs/en/concepts-and-designs/backend-overview.md)、[`scope-definitions.md`](./skywalking/docs/en/concepts-and-designs/scope-definitions.md) |
| 数据模型与规则 | OAL、MAL、LAL、TAL（日志/指标/追踪解析语言） | [`skywalking/docs/en/concepts-and-designs/oal.md`](./skywalking/docs/en/concepts-and-designs/oal.md)、[`mal.md`](./skywalking/docs/en/concepts-and-designs/mal.md)、[`lal.md`](./skywalking/docs/en/concepts-and-designs/lal.md)、[`tal.md`](./skywalking/docs/en/concepts-and-designs/tal.md) |
| 后端部署与配置 | 后端配置项大全、存储（BanyanDB/ES）、告警、集群、监控 | [`skywalking/docs/en/setup/backend/`](./skywalking/docs/en/setup/backend)（配置大全：[`configuration-vocabulary.md`](./skywalking/docs/en/setup/backend/configuration-vocabulary.md)） |
| API / UI / FAQ | GraphQL/查询协议、UI 指南、常见问题 | [`skywalking/docs/en/api/`](./skywalking/docs/en/api)、[`skywalking/docs/en/ui/`](./skywalking/docs/en/ui)、[`skywalking/docs/en/FAQ/`](./skywalking/docs/en/FAQ) |
| 中文实践文章 | 入门、源码解析、告警、Profiling、Service Mesh、K8s 等博客 | [`skywalking-website/content/zh/`](./skywalking-website/content/zh)（如 [`2019-03-29-introduction-of-skywalking-and-simple-practice/`](./skywalking-website/content/zh/2019-03-29-introduction-of-skywalking-and-simple-practice)） |
| 提案（SWIP） | 设计提案（采样、指标、日志、Meter 体系等） | [`skywalking/docs/en/swip/`](./skywalking/docs/en/swip) |

### 7. 分库分表与数据网关（ShardingSphere）

| 主题 | 资料 | 位置 |
|------|------|------|
| 概览与快速开始 | 简介、JDBC 快速开始、Proxy 快速开始 | [`overview/_index.cn.md`](./shardingsphere/docs/document/content/overview/_index.cn.md)、[`quick-start/_index.cn.md`](./shardingsphere/docs/document/content/quick-start/_index.cn.md)、[`shardingsphere-jdbc-quick-start.cn.md`](./shardingsphere/docs/document/content/quick-start/shardingsphere-jdbc-quick-start.cn.md) |
| 核心特性 | 分片（sharding）、读写分离、数据加密、脱敏、影子库、分布式事务、SQL 联邦、DB 网关、迁移、可观测性 | [`features/_index.cn.md`](./shardingsphere/docs/document/content/features/_index.cn.md)、[`features/sharding/`](./shardingsphere/docs/document/content/features/sharding)、[`features/transaction/`](./shardingsphere/docs/document/content/features/transaction) |
| 用户手册（JDBC） | 配置、YAML、Java API、特殊 API、可选插件、不支持的 SQL | [`user-manual/shardingsphere-jdbc/_index.cn.md`](./shardingsphere/docs/document/content/user-manual/shardingsphere-jdbc/_index.cn.md) |
| 用户手册（Proxy） | Proxy 配置、DistSQL、运维与部署 | [`user-manual/shardingsphere-proxy/_index.cn.md`](./shardingsphere/docs/document/content/user-manual/shardingsphere-proxy/_index.cn.md) |
| 参考与 FAQ | 架构、DB 兼容性、错误码、FAQ | [`reference/_index.cn.md`](./shardingsphere/docs/document/content/reference/_index.cn.md)、[`faq/`](./shardingsphere/docs/document/content/faq) |

### 8. 缓存

| 主题 | 资料 | 位置 |
|------|------|------|
| Redis 源码笔记 | Redis 整体结构、SDS 字符串实现 | [`source-code-hunter/docs/Redis/Redis.md`](./source-code-hunter/docs/Redis/Redis.md)、[`redis-sds.md`](./source-code-hunter/docs/Redis/redis-sds.md) |
| 说明 | Redis 官方文档仓库未纳入本目录（常归入数据库/缓存方向的其他目录） | — |

## 推荐学习顺序

1. **消息队列（先 MQ 基础，再深入源码）**
   1) RocketMQ：`rocketmq-site` 快速开始 → `rocketmq/docs/cn/` 的 concept/architecture/features → best_practice → `rocketmq/docs/en/Design_Store.md`、`Design_Remoting.md`、`Design_Transaction.md` → `source-code-hunter/docs/rocketmq/`（发送→CommitLog→ConsumeQueue→拉取消费）。
   2) Kafka：`kafka-site/content/en/44/getting-started/introduction.md` → `design/design.md`（核心）→ `implementation/log.md` → `operations/`、`security/`。
   3) RabbitMQ：`rabbitmq-website/tutorials/` 1~7 教程 → `docs/` 的 amqp/exchanges/queues/confirms/ack → 集群与高可用（clustering/quorum queues）→ `docs/compare/kafka.md` 做横向对比。
2. **RPC 与服务治理**：Dubbo `content/zh-cn/docs/Introduction.md` → quick-start → concepts → advanced → references（协议/注册中心/SPI）→ 需要时对照 2.7 文档。
3. **注册中心与配置中心**：Nacos `what-is-nacos` → concepts → quickstart → manual/user（配置、命名、Java SDK）→ plugin；ZooKeeper 作为经典 CP 协调服务，读 `overview/quick-start` → `programmers-guide`（数据模型/会话/Watch/一致性）→ `internals` 与 Zab 协议规范 → admin-ops 运维。
4. **Netty**：`netty-4-user-guide/SUMMARY.md`（动手写 Echo/Discard/Time）→ `netty-study/README.md`（源码视角）→ 回看 ZooKeeper `communication-using-the-netty-framework.md` 了解真实系统如何用 Netty。
5. **分库分表**：ShardingSphere `overview` → `quick-start` → `features/sharding` + `features/readwrite-splitting` → `user-manual/shardingsphere-jdbc` / `shardingsphere-proxy`（DistSQL）。
6. **分布式事务**：先看 Seata `README.md` 了解 AT/TCC/Saga/XA 模式与模块，再读 `changes/zh-cn` 最新版本说明；原理细节以官网文档为准。
7. **可观测性**：SkyWalking `docs/en/concepts-and-designs/overview.md` → 探针/数据模型（OAL/MAL/LAL/TAL）→ 后端部署与配置 → `skywalking-website/content/zh/` 的中文实践与源码解析文章 → SWIP 了解设计演进。
8. **缓存**：`source-code-hunter/docs/Redis/` 两篇作为源码切入点。

## 说明与注意事项

- 本目录仅收录文字资料；上游仓库的代码、脚本、图片、构建产物均未拷贝。图片链接指向 `raw.githubusercontent.com` 固定 commit，可长期访问。
- 部分来源为官网风格仓库（`rocketmq-site`、`nacos-website`、`skywalking-website`、`dubbo-website`、`rabbitmq-website`），正文中可能残留站点内部路由链接（如 `/blog/...`、`/screenshots/...`），阅读时忽略或以官网在线版本为准。
- `source-code-hunter/README.md` 保留原样，其中指向 Spring/Netty/Dubbo 等未收录目录的链接在本目录内不存在（当前上游 main 分支仅剩本目录收录的 RocketMQ/Nacos/Redis 等部分）。
- `seata` 与 `netty` 的官方文档不在代码仓库内，如需完整文档请访问各自官网；`kafka-site` 仅收最新 4.4 版，历史版本文档请见上游仓库。
- 许可证与署名信息见 [`SOURCES.md`](./SOURCES.md)；`rocketmq-site` 与 `waylau/netty-4-user-guide` 原仓库未声明许可证，仅供个人学习参考。
