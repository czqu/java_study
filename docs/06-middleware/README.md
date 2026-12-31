# 06 · 中间件（Middleware）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


本目录收录开源项目中**中间件**相关的文字资料，覆盖：消息队列（RocketMQ / Kafka / RabbitMQ / Pulsar / ActiveMQ）、RPC（Dubbo / gRPC）、注册中心与配置中心（Nacos / Apollo / ZooKeeper）、网络框架（Netty）、分布式事务（Seata / Hmily）、可观测性（SkyWalking / Prometheus / OpenTelemetry）、服务网格（Istio）、分库分表与数据网关（ShardingSphere）、缓存源码笔记（Redis）、流量治理与限流熔断（Sentinel）、分布式任务调度（XXL-JOB / PowerJob）、数据库 CDC 与增量订阅（Canal）、API 网关与微服务网关（APISIX / ShenYu）、Nginx 等。

- **只含文字**：`.md` / `.txt`（不含图片、视频、PDF、二进制）。
- **图片不落盘**：正文中的图片链接已改写为指向原仓库固定 commit 的 `raw.githubusercontent.com` 链接，需要看图请联网访问。
- **保留原路径**：各来源在 `<repo>/` 下按原仓库相对路径存放，便于与上游对照。
- **中文优先**：官方中文文档优先收录；英文官方文档保留核心章节（见各条目标注）。
- 来源、commit、许可证与裁剪说明见 [`SOURCES.md`](./SOURCES.md)，许可证文本见 [`licenses/`](./licenses/)。

## 统计

| 项目 | 数值 |
|------|------|
| 来源仓库数 | 40 个仓库条目（第一批 16 + 第二批第一波 13 + 第二批第二波 11；第二波归并为 7 个来源目录，含 Pulsar/Pulsar Wiki、Pulsar Site、ActiveMQ Classic/Artemis、Istio、Prometheus/Docs+Server、OpenTelemetry、gRPC/gRPC-Java；累计含 5 个 Wiki 仓库条目） |
| 正文文件数 | 5249（5110 `.md` + 15 `.txt` + 124 `.adoc`） |
| 目录文档（README/SOURCES） | 2 |
| 许可证/声明文件数 | 58（含 7 份无许可声明 NOTE） |
| 文件总数 | 5309 |
| 目录占用（`du -sh`） | 约 58 MB（纯文本实际约 41.4 MB / 39.5 MiB） |
| 语言 | 中文为主，另有英文官方文档（Kafka、SkyWalking、ZooKeeper、RabbitMQ、Pulsar、Pulsar Site、ActiveMQ Classic/Artemis、Prometheus、gRPC；Apollo 与 ShenYu 部分英文文档）；第二批第二波新增 Istio 与 OpenTelemetry 为中文文档 |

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
| `sentinel/` | alibaba/Sentinel（1.8）+ alibaba/Sentinel.wiki | 中/英 | Sentinel 限流熔断/流量治理：仓库 README 与各模块说明 + Wiki 使用文档（流量控制、熔断降级、热点参数、集群流控、网关限流、控制台、动态规则等） | [`wiki/介绍.md`](./sentinel/wiki/介绍.md)、[`doc/README.md`](./sentinel/doc/README.md) |
| `apollo/` | apolloconfig/apollo（master）+ apolloconfig/apollo.wiki | 中/英 | 携程 Apollo 配置中心：仓库内 docs（zh/en：设计、部署、Portal、客户端 SDK、扩展、FAQ、Release Notes）+ Wiki 中文使用/开发指南 | [`docs/zh/design/apollo-introduction.md`](./apollo/docs/zh/design/apollo-introduction.md)、[`wiki/Apollo使用指南.md`](./apollo/wiki/Apollo使用指南.md) |
| `xxl-job/` | xuxueli/xxl-job | 中/英 | XXL-JOB 分布式任务调度：中文官方文档（含架构、调度中心/执行器、路由策略、分片、日志、运维）+ 英文文档 | [`doc/XXL-JOB官方文档.md`](./xxl-job/doc/XXL-JOB官方文档.md) |
| `powerjob/` | PowerJob/PowerJob | 中/英 | PowerJob 分布式任务调度：中文/英文 README（架构、任务类型、部署）+ SQL 升级说明 + 远程通信设计 | [`README_zhCN.md`](./powerjob/README_zhCN.md) |
| `canal/` | alibaba/canal（master）+ alibaba/canal.wiki | 中/英 | MySQL binlog CDC/增量订阅：Wiki 全量文档（QuickStart、AdminGuide、ClientAdapter、Sync-RDB/ES/HBase、Binlog 变更、FAQ、性能）+ 仓库 README/Release Notes | [`wiki/Home.md`](./canal/wiki/Home.md)、[`wiki/QuickStart.md`](./canal/wiki/QuickStart.md) |
| `hmily/` | dromara/hmily（master）+ dromara/hmily.wiki | 中/英 | 分布式事务（TCC/TAC/XA）：仓库 README 与中文说明 + Wiki 配置、启动 Admin、Spring Boot/Cloud/Dubbo 快速开始、TCC 原理 | [`wiki/home.md`](./hmily/wiki/home.md)、[`README_CN.md`](./hmily/README_CN.md) |
| `apisix/` | apache/apisix（master，另核对 apache/apisix-website） | 中 | APISIX 官方中文文档（`docs/zh/latest`）：架构设计、术语、快速开始、Admin API、116 个插件、服务发现、证书/SSL、Stream、可观测、调试、开发指南、FAQ | [`docs/zh/latest/README.md`](./apisix/docs/zh/latest/README.md) |
| `shenyu/` | apache/shenyu-website（main，另核对 apache/shenyu） | 中 | Apache ShenYu 官网中文文档（当前版）：设计与数据同步、快速开始、部署、用户指南（Admin/代理/服务发现/SDK）、插件中心（68+ 插件）、开发者、运维 | [`i18n/zh/docusaurus-plugin-content-docs/current/index.md`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/index.md) |
| `nginx-tutorial/` | dunwu/nginx-tutorial | 中 | Nginx 中文教程：简介、快速开始、配置详解、运维、FAQ（附示例代码说明） | [`docs/README.md`](./nginx-tutorial/docs/README.md)、[`docs/nginx-configuration.md`](./nginx-tutorial/docs/nginx-configuration.md) |
| `pulsar/` | apache/pulsar（master）+ apache/pulsar.wiki | 英 | Pulsar 源码仓库核心文字（README、架构、FAQ、Scalable Topics 设计规范、K8s 部署、模块说明）+ 官方 Wiki（PIP 设计提案、CVE 公告、成熟度评估） | [`README.md`](./pulsar/README.md)、[`ARCHITECTURE.md`](./pulsar/ARCHITECTURE.md)、[`wiki/Home.md`](./pulsar/wiki/Home.md) |
| `pulsar-site/` | apache/pulsar-site（main） | 英 | Pulsar 官方文档站点当前版（概念、架构、部署、客户端、Schema、事务、IO 连接器、安全、运维、K8s/Helm）+ `static/reference/next` 配置/客户端/CLI 参考 | [`docs/getting-started-home.md`](./pulsar-site/docs/getting-started-home.md)、[`docs/concepts-messaging.md`](./pulsar-site/docs/concepts-messaging.md) |
| `activemq/` | apache/activemq-website（main）+ apache/activemq-artemis（main，另核对 apache/activemq） | 英 | ActiveMQ Classic 官方文档（概念、特性、配置、连接 URI、协议、持久化、集群、FAQ 等）+ Artemis 用户手册与迁移指南；`apache/activemq` 仓库仅 README/示例说明，未单独收录 | [`src/components/classic/documentation/index.md`](./activemq/src/components/classic/documentation/index.md)、[`src/components/classic/documentation/user-manual.md`](./activemq/src/components/classic/documentation/user-manual.md)、[`artemis/user-manual/_book.adoc`](./activemq/artemis/user-manual/_book.adoc) |
| `istio/` | istio/istio.io（master） | 中 | Istio 服务网格官方中文文档（`content/zh/docs`）：概念、快速开始、任务、运维、部署安装、Ambient 模式、示例、参考、版本支持 | [`content/zh/docs/_index.md`](./istio/content/zh/docs/_index.md)、[`content/zh/docs/overview/what-is-istio/index.md`](./istio/content/zh/docs/overview/what-is-istio/index.md) |
| `prometheus/` | prometheus/docs（main）+ prometheus/prometheus（main） | 英 | Prometheus 官方网站文档（`docs/`：概览、概念、指南、导出器埋点、最佳实践、规范、可视化）+ Prometheus Server 仓库核心文档（`docs/`：入门、抓取配置、PromQL 查询、告警/记录规则、存储、联邦、HTTP SD、管理 API） | [`docs/introduction/overview.md`](./prometheus/docs/introduction/overview.md)、[`prometheus/docs/getting_started.md`](./prometheus/prometheus/docs/getting_started.md)、[`prometheus/docs/configuration/configuration.md`](./prometheus/prometheus/docs/configuration/configuration.md) |
| `opentelemetry/` | open-telemetry/opentelemetry.io（main） | 中 | OpenTelemetry 官方中文文档（`content/zh/docs`）：概念、信号（Trace/Metrics/Logs/Baggage）、Collector、SDK 与各语言埋点、零代码自动埋点、Demo、K8s、迁移、安全 | [`content/zh/docs/what-is-opentelemetry.md`](./opentelemetry/content/zh/docs/what-is-opentelemetry.md)、[`content/zh/docs/concepts/signals/traces.md`](./opentelemetry/content/zh/docs/concepts/signals/traces.md) |
| `grpc/` | grpc/grpc.io（main）+ grpc/grpc-java（master） | 英 | gRPC 官方英文文档核心（介绍、快速开始、指南：认证/错误/性能/重试/拦截器/超时等、平台、Java 语言指南）+ gRPC-Java 仓库根目录与 `documentation/` 说明 | [`content/en/docs/_index.md`](./grpc/content/en/docs/_index.md)、[`content/en/docs/guides/auth.md`](./grpc/content/en/docs/guides/auth.md)、[`grpc-java/README.md`](./grpc/grpc-java/README.md) |

> 第 17~25 行为**第二批补充**来源（Sentinel、Apollo、XXL-JOB、PowerJob、Canal、Hmily、APISIX、ShenYu、Nginx 教程），采集时间 2027-01-01；commit 与许可证见 [`SOURCES.md`](./SOURCES.md) 第二节。
> 第 26~32 行为**第二批第二波补充**来源（Pulsar、Pulsar Site、ActiveMQ Classic/Artemis、Istio、Prometheus、OpenTelemetry、gRPC），同批采集；commit 与许可证见 [`SOURCES.md`](./SOURCES.md) 第一节之三。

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
| **Pulsar** 架构与概念 · 第二批第二波 | 仓库架构/FAQ/Scalable Topics 规范 + 官网概念、消息模型、多租户、事务、分层存储、Broker 负载均衡 | [`pulsar/ARCHITECTURE.md`](./pulsar/ARCHITECTURE.md)、[`pulsar/faq.md`](./pulsar/faq.md)、[`pulsar-site/docs/concepts-overview.md`](./pulsar-site/docs/concepts-overview.md)、[`pulsar-site/docs/concepts-architecture-overview.md`](./pulsar-site/docs/concepts-architecture-overview.md)、[`pulsar-site/docs/concepts-messaging.md`](./pulsar-site/docs/concepts-messaging.md) |
| Pulsar 快速开始与部署 | 独立/Docker/Helm/K8s 部署、升级、监控、元数据存储、BookKeeper/ZK、运维 | [`pulsar-site/docs/getting-started-standalone.md`](./pulsar-site/docs/getting-started-standalone.md)、[`pulsar-site/docs/deploy-kubernetes.md`](./pulsar-site/docs/deploy-kubernetes.md)、[`pulsar-site/docs/administration-stats.md`](./pulsar-site/docs/administration-stats.md) |
| Pulsar 客户端、Schema、事务与 IO | 生产/消费教程、客户端概念、Schema 演进与兼容、事务原理/API/监控、IO 连接器（Kafka/Canal/Debezium/JDBC 等） | [`pulsar-site/docs/tutorials-produce-consume.md`](./pulsar-site/docs/tutorials-produce-consume.md)、[`pulsar-site/docs/schema-overview.md`](./pulsar-site/docs/schema-overview.md)、[`pulsar-site/docs/txn-what.md`](./pulsar-site/docs/txn-what.md)、[`pulsar-site/docs/io-overview.md`](./pulsar-site/docs/io-overview.md) |
| Pulsar 安全、函数与参考 | 认证/授权（JWT/OAuth2/TLS/Kerberos）、Functions、安全与运维、配置/CLI/客户端参考、PIP 设计提案 | [`pulsar-site/docs/security-overview.md`](./pulsar-site/docs/security-overview.md)、[`pulsar-site/docs/functions-overview.md`](./pulsar-site/docs/functions-overview.md)、[`pulsar-site/static/reference/next/README.md`](./pulsar-site/static/reference/next/README.md)、[`pulsar/wiki/Home.md`](./pulsar/wiki/Home.md) |
| **ActiveMQ Classic** 概念与特性 · 第二批第二波 | 概览、特性、用户手册、队列 vs 主题、与 AMQP/Artemis 对比、FAQ | [`activemq/src/components/classic/documentation/index.md`](./activemq/src/components/classic/documentation/index.md)、[`features.md`](./activemq/src/components/classic/documentation/features.md)、[`user-manual.md`](./activemq/src/components/classic/documentation/user-manual.md) |
| ActiveMQ Classic 配置与协议 | Broker/传输/URI 配置、AMQP/STOMP/MQTT/OpenWire、持久化、集群、安全 | [`configuring-brokers.md`](./activemq/src/components/classic/documentation/configuring-brokers.md)、[`broker-configuration-uri.md`](./activemq/src/components/classic/documentation/broker-configuration-uri.md)、[`amqp.md`](./activemq/src/components/classic/documentation/amqp.md) |
| **ActiveMQ Artemis** | 用户手册（地址模型、配置、集群/高可用、联邦、持久化、协议）、经典版迁移指南、开发指南 | [`activemq/artemis/user-manual/_book.adoc`](./activemq/artemis/user-manual/_book.adoc)、[`activemq/artemis/migration-guide/index.adoc`](./activemq/artemis/migration-guide/index.adoc) |

### 2. RPC（Dubbo / gRPC）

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
| Nacos 快速开始与运维 | 快速开始、运维（部署、集群、参数、监控）、控制台/API | [`guide/admin/cluster-mode-quick-start.md`](./nacos-website/src/content/docs/latest/zh-cn/guide/admin/cluster-mode-quick-start.md)、[`manual/admin/`](./nacos-website/src/content/docs/latest/zh-cn/manual/admin) |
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

### 9. 流量治理与限流熔断（Sentinel）· 第二批补充

| 主题 | 资料 | 位置 |
|------|------|------|
| 入门与总览 | 介绍、主页、新手指南、如何使用、工作主流程、核心类解析、与 Hystrix 对比 | [`wiki/介绍.md`](./sentinel/wiki/介绍.md)、[`wiki/新手指南.md`](./sentinel/wiki/新手指南.md)、[`wiki/Sentinel工作主流程.md`](./sentinel/wiki/Sentinel工作主流程.md)、[`wiki/Sentinel-核心类解析.md`](./sentinel/wiki/Sentinel-核心类解析.md) |
| 流量控制 | 流控原理、匀速排队、冷启动、Warm-Up、热点参数限流、系统自适应限流 | [`wiki/流量控制.md`](./sentinel/wiki/流量控制.md)、[`wiki/流量控制-匀速排队模式.md`](./sentinel/wiki/流量控制-匀速排队模式.md)、[`wiki/限流---冷启动.md`](./sentinel/wiki/限流---冷启动.md)、[`wiki/热点参数限流.md`](./sentinel/wiki/热点参数限流.md)、[`wiki/系统自适应限流.md`](./sentinel/wiki/系统自适应限流.md) |
| 熔断与治理 | 熔断降级、黑白名单、网关限流、API Gateway Flow Control、Envoy RLS | [`wiki/熔断降级.md`](./sentinel/wiki/熔断降级.md)、[`wiki/黑白名单控制.md`](./sentinel/wiki/黑白名单控制.md)、[`wiki/网关限流.md`](./sentinel/wiki/网关限流.md)、[`wiki/API-Gateway-Flow-Control.md`](./sentinel/wiki/API-Gateway-Flow-Control.md) |
| 集群流控与规则 | 集群流控、集群限流控制台、动态规则扩展、OpenSergo 动态规则源 | [`wiki/集群流控.md`](./sentinel/wiki/集群流控.md)、[`wiki/动态规则扩展.md`](./sentinel/wiki/动态规则扩展.md)、[`wiki/OpenSergo-动态规则源.md`](./sentinel/wiki/OpenSergo-动态规则源.md) |
| 控制台与配置 | 控制台、启动配置项、实时监控、日志、AHAS/MSE 控制台 | [`wiki/控制台.md`](./sentinel/wiki/控制台.md)、[`wiki/启动配置项.md`](./sentinel/wiki/启动配置项.md)、[`wiki/实时监控.md`](./sentinel/wiki/实时监控.md)、[`wiki/日志.md`](./sentinel/wiki/日志.md) |
| 框架适配与生产实践 | 主流框架适配、注解支持、在生产环境中使用、Dashboard 特性 | [`wiki/主流框架的适配.md`](./sentinel/wiki/主流框架的适配.md)、[`wiki/注解支持.md`](./sentinel/wiki/注解支持.md)、[`wiki/在生产环境中使用-Sentinel.md`](./sentinel/wiki/在生产环境中使用-Sentinel.md)、[`sentinel-dashboard/Sentinel_Dashboard_Feature.md`](./sentinel/sentinel-dashboard/Sentinel_Dashboard_Feature.md) |
| 仓库文档 | 仓库 README、文档入口、优秀文章列表、各适配器/数据源模块 README | [`README.md`](./sentinel/README.md)、[`doc/README.md`](./sentinel/doc/README.md)、[`doc/awesome-sentinel.md`](./sentinel/doc/awesome-sentinel.md) |

### 10. 配置中心（Apollo）· 第二批补充

| 主题 | 资料 | 位置 |
|------|------|------|
| 概念与设计 | 配置中心介绍、核心概念 Namespace、整体设计 | [`docs/zh/design/apollo-introduction.md`](./apollo/docs/zh/design/apollo-introduction.md)、[`docs/zh/design/apollo-core-concept-namespace.md`](./apollo/docs/zh/design/apollo-core-concept-namespace.md)、[`docs/zh/design/apollo-design.md`](./apollo/docs/zh/design/apollo-design.md) |
| 部署 | 快速开始、Docker 快速开始、分布式部署指南、部署架构、第三方部署（宝塔/雨洞） | [`docs/zh/deployment/quick-start.md`](./apollo/docs/zh/deployment/quick-start.md)、[`docs/zh/deployment/quick-start-docker.md`](./apollo/docs/zh/deployment/quick-start-docker.md)、[`docs/zh/deployment/distributed-deployment-guide.md`](./apollo/docs/zh/deployment/distributed-deployment-guide.md)、[`docs/zh/deployment/deployment-architecture.md`](./apollo/docs/zh/deployment/deployment-architecture.md) |
| Portal 与开放平台 | 用户指南、实践案例、Open API 平台 | [`docs/zh/portal/apollo-user-guide.md`](./apollo/docs/zh/portal/apollo-user-guide.md)、[`docs/zh/portal/apollo-user-practices.md`](./apollo/docs/zh/portal/apollo-user-practices.md)、[`docs/zh/portal/apollo-open-api-platform.md`](./apollo/docs/zh/portal/apollo-open-api-platform.md) |
| 客户端 SDK | Java/Go/Python/Node.js/PHP/.NET/C++/C/Rust 客户端使用指南、K8s ConfigMap、其他语言接入 | [`docs/zh/client/java-sdk-user-guide.md`](./apollo/docs/zh/client/java-sdk-user-guide.md)、[`docs/zh/client/`](./apollo/docs/zh/client) |
| 扩展与 FAQ | 邮件/会话/Webhook/登录扩展、FAQ、常见问题、开发与发布指南、性能测试 | [`docs/zh/extension/`](./apollo/docs/zh/extension)、[`docs/zh/faq/faq.md`](./apollo/docs/zh/faq/faq.md)、[`docs/zh/misc/apollo-benchmark.md`](./apollo/docs/zh/misc/apollo-benchmark.md) |
| 版本变更 | 1.9.0 ~ 3.1.0 Release Notes（新增 `CHANGES.md`） | [`changes/changes-3.1.0.md`](./apollo/changes/changes-3.1.0.md) |
| Wiki 补充 | 使用指南、开发指南、开放平台、部署指南、核心概念、FAQ、客户端指南 | [`wiki/Apollo使用指南.md`](./apollo/wiki/Apollo使用指南.md)、[`wiki/Apollo开发指南.md`](./apollo/wiki/Apollo开发指南.md)、[`wiki/分布式部署指南.md`](./apollo/wiki/分布式部署指南.md)、[`wiki/FAQ.md`](./apollo/wiki/FAQ.md) |
| 英文文档 | `docs/en/` 与中文同构（design/deployment/portal/client/extension/faq） | [`docs/en/README.md`](./apollo/docs/en/README.md) |

### 11. 分布式任务调度（XXL-JOB / PowerJob）· 第二批补充

| 主题 | 资料 | 位置 |
|------|------|------|
| **XXL-JOB** 中文官方文档 | 架构与设计、调度中心/执行器、任务配置、路由策略、分片广播、阻塞策略、日志与告警、运维与调度 | [`doc/XXL-JOB官方文档.md`](./xxl-job/doc/XXL-JOB官方文档.md) |
| XXL-JOB 英文文档与入口 | 英文官方文档、仓库 README | [`doc/XXL-JOB-English-Documentation.md`](./xxl-job/doc/XXL-JOB-English-Documentation.md)、[`README.md`](./xxl-job/README.md) |
| **PowerJob** 入口与架构 | 中文 README（架构、任务类型、部署与使用）、英文 README | [`README_zhCN.md`](./powerjob/README_zhCN.md)、[`README.md`](./powerjob/README.md) |
| PowerJob 设计与升级 | 远程通信层设计、SQL 升级说明 | [`powerjob-remote/powerjob-remote-impl-mu/DESIGN.md`](./powerjob/powerjob-remote/powerjob-remote-impl-mu/DESIGN.md)、[`others/sql/upgrade/README.md`](./powerjob/others/sql/upgrade/README.md) |

### 12. 数据库 CDC 与增量订阅（Canal）· 第二批补充

| 主题 | 资料 | 位置 |
|------|------|------|
| 入门与介绍 | Home、简介、Canal 介绍、QuickStart、客户端示例与 API | [`wiki/Home.md`](./canal/wiki/Home.md)、[`wiki/Introduction.md`](./canal/wiki/Introduction.md)、[`wiki/QuickStart.md`](./canal/wiki/QuickStart.md)、[`wiki/ClientAPI.md`](./canal/wiki/ClientAPI.md)、[`wiki/ClientExample.md`](./canal/wiki/ClientExample.md) |
| 运维与 Admin | AdminGuide、Admin 快速开始/部署/指南、Docker 与 ZooKeeper 快速开始 | [`wiki/AdminGuide.md`](./canal/wiki/AdminGuide.md)、[`wiki/Canal-Admin-QuickStart.md`](./canal/wiki/Canal-Admin-QuickStart.md)、[`wiki/Canal-Admin-Guide.md`](./canal/wiki/Canal-Admin-Guide.md)、[`wiki/Zookeeper-QuickStart.md`](./canal/wiki/Zookeeper-QuickStart.md) |
| 客户端适配（同步目标） | ClientAdapter、同步到 RDB/ES/HBase、Kafka/RocketMQ 快速开始、MQ 性能、Prometheus | [`wiki/ClientAdapter.md`](./canal/wiki/ClientAdapter.md)、[`wiki/Sync-RDB.md`](./canal/wiki/Sync-RDB.md)、[`wiki/Sync-ES.md`](./canal/wiki/Sync-ES.md)、[`wiki/Sync-HBase.md`](./canal/wiki/Sync-HBase.md)、[`wiki/Kafka-QuickStart.md`](./canal/wiki/Kafka-QuickStart.md) |
| Binlog 变更与元数据 | MySQL 5.6/8 与 MariaDB 的 Binlog 变更说明、TableMetaTSDB、时序表结构方案 | [`wiki/BinlogChange(MySQL8).md`](./canal/wiki/BinlogChange%28MySQL8%29.md)、[`wiki/BinlogChange(mysql5.6).md`](./canal/wiki/BinlogChange%28mysql5.6%29.md)、[`wiki/BinlogChange(MariaDB).md`](./canal/wiki/BinlogChange%28MariaDB%29.md)、[`wiki/TableMetaTSDB.md`](./canal/wiki/TableMetaTSDB.md) |
| 开发、调优与 FAQ | DevGuide、性能测试、常见问题、阿里云 RDS 快速开始、仓库 Release Notes | [`wiki/DevGuide.md`](./canal/wiki/DevGuide.md)、[`wiki/Performance.md`](./canal/wiki/Performance.md)、[`wiki/常见问题解答.md`](./canal/wiki/常见问题解答.md)、[`wiki/aliyun-RDS-QuickStart.md`](./canal/wiki/aliyun-RDS-QuickStart.md)、[`RELEASE.txt`](./canal/RELEASE.txt) |

### 13. 分布式事务（Hmily，补充）· 第二批补充

| 主题 | 资料 | 位置 |
|------|------|------|
| 概览与原理 | Hmily 中文说明、英文 README、TCC 原理 | [`README_CN.md`](./hmily/README_CN.md)、[`README.md`](./hmily/README.md)、[`wiki/Theory.md`](./hmily/wiki/Theory.md) |
| 快速开始与接入 | 启动 Admin、配置项、Spring Boot Starter、Spring Cloud（含 Druid）、Dubbo | [`wiki/Start-Admin.md`](./hmily/wiki/Start-Admin.md)、[`wiki/Configuration.md`](./hmily/wiki/Configuration.md)、[`wiki/Spring-Boot-Starter.md`](./hmily/wiki/Spring-Boot-Starter.md)、[`wiki/SpringCloud-Quick-Start.md`](./hmily/wiki/SpringCloud-Quick-Start.md)、[`wiki/Dubbo-Quick-Start.md`](./hmily/wiki/Dubbo-Quick-Start.md) |
| 示例 | gRPC / Tars 版 TCC 示例说明 | [`hmily-demo/hmily-demo-tcc/hmily-demo-tcc-grpc/README.md`](./hmily/hmily-demo/hmily-demo-tcc/hmily-demo-tcc-grpc/README.md) |

### 14. API 网关与微服务网关（APISIX / ShenYu）· 第二批补充

| 主题 | 资料 | 位置 |
|------|------|------|
| **APISIX** 入门与架构 | 文档首页、术语、架构设计、Router Radixtree、快速开始（路由/鉴权/负载均衡/限流） | [`docs/zh/latest/README.md`](./apisix/docs/zh/latest/README.md)、[`architecture-design/apisix.md`](./apisix/docs/zh/latest/architecture-design/apisix.md)、[`terminology/`](./apisix/docs/zh/latest/terminology)、[`getting-started/configure-routes.md`](./apisix/docs/zh/latest/getting-started/configure-routes.md)、[`getting-started/rate-limiting.md`](./apisix/docs/zh/latest/getting-started/rate-limiting.md) |
| APISIX 插件 | 官方插件目录（116 篇插件文档）与插件开发、外部插件 | [`plugins/`](./apisix/docs/zh/latest/plugins)、[`plugin-develop.md`](./apisix/docs/zh/latest/plugin-develop.md)、[`external-plugin.md`](./apisix/docs/zh/latest/external-plugin.md) |
| APISIX 管理与运维 | Admin API、Control API、Status API、安装与构建、Dashboard、证书/mTLS/SSL 协议、Stream Proxy、HTTP3、自定义 Nginx 配置 | [`admin-api.md`](./apisix/docs/zh/latest/admin-api.md)、[`control-api.md`](./apisix/docs/zh/latest/control-api.md)、[`installation-guide.md`](./apisix/docs/zh/latest/installation-guide.md)、[`certificate.md`](./apisix/docs/zh/latest/certificate.md)、[`stream-proxy.md`](./apisix/docs/zh/latest/stream-proxy.md) |
| APISIX 服务发现与教程 | Nacos/Eureka/K8s/DNS/控制面发现、缓存/健康检查/可观测/API 暴露等教程、调试与基准测试 | [`discovery/nacos.md`](./apisix/docs/zh/latest/discovery/nacos.md)、[`discovery/kubernetes.md`](./apisix/docs/zh/latest/discovery/kubernetes.md)、[`tutorials/`](./apisix/docs/zh/latest/tutorials)、[`debug-function.md`](./apisix/docs/zh/latest/debug-function.md)、[`benchmark.md`](./apisix/docs/zh/latest/benchmark.md) |
| **ShenYu** 设计与快速开始 | 中文文档首页、数据同步/流控/注册中心/SPI/WASM 插件设计、HTTP/Dubbo/gRPC/Spring Cloud 等快速开始 | [`current/index.md`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/index.md)、[`design/data-sync.md`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/design/data-sync.md)、[`design/flow-control.md`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/design/flow-control.md)、[`quick-start/quick-start-springcloud.md`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/quick-start/quick-start-springcloud.md) |
| ShenYu 用户指南与部署 | 部署（本地/Docker/Docker Compose/Helm/K8s/集群）、Admin 使用、代理、服务发现、SDK 使用、K8s Controller、属性配置 | [`deployment/`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/deployment)、[`user-guide/admin-usage/`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/user-guide/admin-usage)、[`user-guide/proxy/`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/user-guide/proxy)、[`user-guide/discovery/`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/user-guide/discovery)、[`user-guide/sdk-usage/`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/user-guide/sdk-usage) |
| ShenYu 插件中心与开发 | 插件中心（代理、HTTP 处理、容错、缓存、安全、可观测、Mock、AI、MCP、Agent Gateway）、开发者文档与 SPI、运维诊断 | [`plugin-center/`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/plugin-center)、[`developer/spi/`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/developer/spi)、[`operations/diagnostics.md`](./shenyu/i18n/zh/docusaurus-plugin-content-docs/current/operations/diagnostics.md) |

### 15. Nginx（中文教程）· 第二批补充

| 主题 | 资料 | 位置 |
|------|------|------|
| Nginx 入门 | Nginx 简介、快速开始、教程目录 | [`docs/README.md`](./nginx-tutorial/docs/README.md)、[`docs/nginx-introduction.md`](./nginx-tutorial/docs/nginx-introduction.md)、[`docs/nginx-quickstart.md`](./nginx-tutorial/docs/nginx-quickstart.md) |
| 配置详解与运维 | 配置详解（配置段、指令、反向代理、负载均衡、HTTPS、gzip 等）、运维命令与问题排查、FAQ | [`docs/nginx-configuration.md`](./nginx-tutorial/docs/nginx-configuration.md)、[`docs/nginx-ops.md`](./nginx-tutorial/docs/nginx-ops.md)、[`docs/nginx-faq.md`](./nginx-tutorial/docs/nginx-faq.md) |

### 16. 服务网格（Istio）· 第二批第二波补充

| 主题 | 资料 | 位置 |
|------|------|------|
| 入门与核心概念 | 什么是 Istio、为何选择 Istio、数据面模式、流量管理/安全/可观测性概念、术语表 | [`overview/what-is-istio/index.md`](./istio/content/zh/docs/overview/what-is-istio/index.md)、[`overview/why-choose-istio/index.md`](./istio/content/zh/docs/overview/why-choose-istio/index.md)、[`concepts/traffic-management/index.md`](./istio/content/zh/docs/concepts/traffic-management/index.md)、[`concepts/security/index.md`](./istio/content/zh/docs/concepts/security/index.md)、[`reference/glossary/index.md`](./istio/content/zh/docs/reference/glossary/index.md) |
| 快速开始与安装部署 | 快速开始、平台安装、部署架构与模型、平台要求、性能与可扩展性 | [`setup/getting-started/index.md`](./istio/content/zh/docs/setup/getting-started/index.md)、[`ops/deployment/architecture/index.md`](./istio/content/zh/docs/ops/deployment/architecture/index.md)、[`ops/deployment/deployment-models/index.md`](./istio/content/zh/docs/ops/deployment/deployment-models/index.md)、[`ops/deployment/performance-and-scalability/index.md`](./istio/content/zh/docs/ops/deployment/performance-and-scalability/index.md) |
| 任务：流量、安全与可观测性 | 任务总览、可观测性指标、分布式追踪（OpenTelemetry/Jaeger/Zipkin/SkyWalking）、Wasm/Lua 扩展 | [`tasks/_index.md`](./istio/content/zh/docs/tasks/_index.md)、[`tasks/observability/metrics/_index.md`](./istio/content/zh/docs/tasks/observability/metrics/_index.md)、[`tasks/observability/distributed-tracing/overview/index.md`](./istio/content/zh/docs/tasks/observability/distributed-tracing/overview/index.md) |
| 运维与排障 | 常见问题（注入/网络/可观测性/安全/升级/校验）、最佳实践（安全/流量/部署/可观测）、配置（安全/遥测/流量） | [`ops/_index.md`](./istio/content/zh/docs/ops/_index.md)、[`ops/common-problems/_index.md`](./istio/content/zh/docs/ops/common-problems/_index.md)、[`ops/best-practices/security/index.md`](./istio/content/zh/docs/ops/best-practices/security/index.md)、[`ops/best-practices/traffic-management/index.md`](./istio/content/zh/docs/ops/best-practices/traffic-management/index.md) |
| Ambient 模式与示例 | Ambient 架构与使用、Bookinfo 示例、虚拟机示例、参考与版本支持 | [`ambient/overview/index.md`](./istio/content/zh/docs/ambient/overview/index.md)、[`examples/bookinfo/index.md`](./istio/content/zh/docs/examples/bookinfo/index.md)、[`examples/virtual-machines/index.md`](./istio/content/zh/docs/examples/virtual-machines/index.md)、[`releases/supported-releases/index.md`](./istio/content/zh/docs/releases/supported-releases/index.md) |

### 17. 可观测性（Prometheus / OpenTelemetry）· 第二批第二波补充

| 主题 | 资料 | 位置 |
|------|------|------|
| **Prometheus** 入门与概念 | 概览、首步、设计文档、FAQ、数据模型、指标类型、Jobs/Instances、术语表 | [`docs/introduction/overview.md`](./prometheus/docs/introduction/overview.md)、[`docs/introduction/first_steps.md`](./prometheus/docs/introduction/first_steps.md)、[`docs/concepts/data_model.md`](./prometheus/docs/concepts/data_model.md)、[`docs/concepts/metric_types.md`](./prometheus/docs/concepts/metric_types.md)、[`docs/concepts/jobs_instances.md`](./prometheus/docs/concepts/jobs_instances.md) |
| Prometheus 配置、抓取与查询 | 入门、安装、配置参考、抓取配置（HTTP SD）、PromQL 基础/操作符/函数/示例、管理 API | [`prometheus/docs/getting_started.md`](./prometheus/prometheus/docs/getting_started.md)、[`prometheus/docs/configuration/configuration.md`](./prometheus/prometheus/docs/configuration/configuration.md)、[`prometheus/docs/http_sd.md`](./prometheus/prometheus/docs/http_sd.md)、[`prometheus/docs/querying/basics.md`](./prometheus/prometheus/docs/querying/basics.md)、[`prometheus/docs/querying/functions.md`](./prometheus/prometheus/docs/querying/functions.md)、[`prometheus/docs/management_api.md`](./prometheus/prometheus/docs/management_api.md) |
| Prometheus 告警、规则与存储 | 告警概览、告警规则、记录规则、模板参考、存储、联邦、远程读写 API、Prometheus Agent | [`docs/alerting/index.md`](./prometheus/docs/alerting/index.md)、[`prometheus/docs/configuration/alerting_rules.md`](./prometheus/prometheus/docs/configuration/alerting_rules.md)、[`prometheus/docs/configuration/recording_rules.md`](./prometheus/prometheus/docs/configuration/recording_rules.md)、[`prometheus/docs/storage.md`](./prometheus/prometheus/docs/storage.md)、[`prometheus/docs/federation.md`](./prometheus/prometheus/docs/federation.md) |
| Prometheus 运维、导出器与可视化 | 安全、集成、最佳实践（指标命名/直方图/规则/告警/远程写）、Grafana/Perses/Console、埋点与 OpenTelemetry 指南、规范 | [`docs/operating/security.md`](./prometheus/docs/operating/security.md)、[`docs/practices/rules.md`](./prometheus/docs/practices/rules.md)、[`docs/visualization/grafana.md`](./prometheus/docs/visualization/grafana.md)、[`docs/guides/opentelemetry.md`](./prometheus/docs/guides/opentelemetry.md)、[`docs/specs/index.md`](./prometheus/docs/specs/index.md) |
| **OpenTelemetry** 概念与信号 | 什么是 OTel、概念/组件/术语、可观测性入门、Trace/Metrics/Logs、采样、资源、上下文传播 | [`content/zh/docs/what-is-opentelemetry.md`](./opentelemetry/content/zh/docs/what-is-opentelemetry.md)、[`concepts/signals/traces.md`](./opentelemetry/content/zh/docs/concepts/signals/traces.md)、[`concepts/signals/metrics.md`](./opentelemetry/content/zh/docs/concepts/signals/metrics.md)、[`concepts/signals/logs.md`](./opentelemetry/content/zh/docs/concepts/signals/logs.md)、[`concepts/sampling/index.md`](./opentelemetry/content/zh/docs/concepts/sampling/index.md)、[`concepts/resources/index.md`](./opentelemetry/content/zh/docs/concepts/resources/index.md) |
| OpenTelemetry Collector | 架构、安装、配置、部署（Agent/Gateway）、扩缩容、容错、转换、管理、排障 | [`collector/_index.md`](./opentelemetry/content/zh/docs/collector/_index.md)、[`collector/architecture.md`](./opentelemetry/content/zh/docs/collector/architecture.md)、[`collector/configuration.md`](./opentelemetry/content/zh/docs/collector/configuration.md)、[`collector/deploy/agent.md`](./opentelemetry/content/zh/docs/collector/deploy/agent.md)、[`collector/deploy/gateway/index.md`](./opentelemetry/content/zh/docs/collector/deploy/gateway/index.md)、[`collector/scaling.md`](./opentelemetry/content/zh/docs/collector/scaling.md) |
| OpenTelemetry SDK 与自动埋点 | 各语言 SDK（Java/Go/Python/JS 等）、零代码自动埋点、Demo、Kubernetes、迁移、安全 | [`languages/java/_index.md`](./opentelemetry/content/zh/docs/languages/java/_index.md)、[`languages/java/getting-started.md`](./opentelemetry/content/zh/docs/languages/java/getting-started.md)、[`zero-code/_index.md`](./opentelemetry/content/zh/docs/zero-code/_index.md)、[`kubernetes/_index.md`](./opentelemetry/content/zh/docs/kubernetes/_index.md)、[`migration/_index.md`](./opentelemetry/content/zh/docs/migration/_index.md) |

### 18. RPC（gRPC）· 第二批第二波补充

| 主题 | 资料 | 位置 |
|------|------|------|
| 入门与概念 | 文档首页、快速开始、What is gRPC（Core concepts/FAQ/Introduction）、安装 protoc、教程 | [`content/en/docs/_index.md`](./grpc/content/en/docs/_index.md)、[`quickstart.md`](./grpc/content/en/docs/quickstart.md)、[`what-is-grpc/core-concepts.md`](./grpc/content/en/docs/what-is-grpc/core-concepts.md)、[`protoc-installation.md`](./grpc/content/en/docs/protoc-installation.md) |
| 核心指南 | 认证、错误处理、状态码、性能与基准测试、重试与对冲、超时与取消、拦截器、元数据、压缩、健康检查、反射、Keepalive、流控、负载均衡、可观测指标 | [`guides/auth.md`](./grpc/content/en/docs/guides/auth.md)、[`guides/error.md`](./grpc/content/en/docs/guides/error.md)、[`guides/status-codes.md`](./grpc/content/en/docs/guides/status-codes.md)、[`guides/performance.md`](./grpc/content/en/docs/guides/performance.md)、[`guides/retry.md`](./grpc/content/en/docs/guides/retry.md)、[`guides/interceptors.md`](./grpc/content/en/docs/guides/interceptors.md) |
| Java 语言指南与 grpc-java | Java 快速开始、基础教程、生成代码、API、ALTS；gRPC-Java 仓库 README、编译/贡献说明与 `documentation/` | [`languages/java/_index.md`](./grpc/content/en/docs/languages/java/_index.md)、[`languages/java/quickstart.md`](./grpc/content/en/docs/languages/java/quickstart.md)、[`languages/java/basics.md`](./grpc/content/en/docs/languages/java/basics.md)、[`grpc-java/README.md`](./grpc/grpc-java/README.md)、[`grpc-java/documentation/server-reflection-tutorial.md`](./grpc/grpc-java/documentation/server-reflection-tutorial.md) |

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
9. **流量治理（第二批）**：Sentinel `wiki/介绍.md` → `wiki/新手指南.md` → `wiki/流量控制.md` + `wiki/流量控制-匀速排队模式.md` + `wiki/限流---冷启动.md` → `wiki/熔断降级.md` → `wiki/热点参数限流.md`、`wiki/系统自适应限流.md` → `wiki/集群流控.md` → `wiki/控制台.md`、`wiki/启动配置项.md` → `wiki/动态规则扩展.md`、`wiki/主流框架的适配.md`。
10. **配置中心（第二批）**：Apollo `docs/zh/design/apollo-introduction.md` → `apollo-core-concept-namespace.md` → `apollo-design.md` → `docs/zh/deployment/quick-start.md` → `distributed-deployment-guide.md` → `docs/zh/portal/apollo-user-guide.md` → `docs/zh/client/java-sdk-user-guide.md` → `docs/zh/extension/`、`docs/zh/faq/faq.md`；可对照 `wiki/Apollo使用指南.md`。
11. **任务调度（第二批）**：XXL-JOB 先读 `doc/XXL-JOB官方文档.md`（架构 → 执行器 → 路由/分片/阻塞策略 → 日志与告警）；PowerJob 读 `README_zhCN.md`（架构与任务类型）→ `powerjob-remote/.../DESIGN.md`（远程通信设计）。
12. **数据库 CDC（第二批）**：Canal `wiki/Introduction.md` → `wiki/QuickStart.md` → `wiki/AdminGuide.md` → `wiki/ClientAdapter.md` → `wiki/Sync-RDB.md`/`Sync-ES.md` → `wiki/BinlogChange(MySQL8).md` → `wiki/FAQ.md`/`常见问题解答.md`。
13. **分布式事务（第二批）**：Hmily `README_CN.md` → `wiki/home.md` → `wiki/Theory.md` → `wiki/Start-Admin.md` → `wiki/Configuration.md` → `wiki/Spring-Boot-Starter.md` / `SpringCloud-Quick-Start.md` / `Dubbo-Quick-Start.md`。
14. **网关（第二批）**：APISIX `docs/zh/latest/README.md` → `getting-started/` 4 篇 → `architecture-design/`、`terminology/` → `admin-api.md` → `plugins/` 按需查阅 → `plugin-develop.md`；ShenYu `shenyu/i18n/zh/docusaurus-plugin-content-docs/current/index.md` → `design/data-sync.md` → `quick-start/` → `user-guide/` → `plugin-center/`。
15. **Nginx（第二批）**：`nginx-tutorial/docs/nginx-introduction.md` → `nginx-quickstart.md` → `nginx-configuration.md`（重点）→ `nginx-ops.md`、`nginx-faq.md`。
16. **Pulsar 与 ActiveMQ（第二批第二波）**：Pulsar 先读 `pulsar/ARCHITECTURE.md`、`pulsar-site/docs/concepts-overview.md` → `concepts-architecture-overview.md`、`concepts-messaging.md` → `getting-started-standalone.md` → `deploy-kubernetes.md` → `tutorials-produce-consume.md`、`schema-overview.md`、`txn-what.md`、`io-overview.md` → `security-overview.md`、`administration-*` → `static/reference/next/`；进一步设计可看 `pulsar/wiki/` 的 PIP 提案。ActiveMQ Classic 读 `activemq/src/components/classic/documentation/index.md` → `features.md` → `user-manual.md` → `configuring-brokers.md`/`broker-configuration-uri.md`/`amqp.md`；Artemis 读 `activemq/artemis/user-manual/_book.adoc` 与 `migration-guide/index.adoc`。
17. **Istio（第二批第二波）**：`istio/content/zh/docs/_index.md` → `overview/what-is-istio/` → `setup/getting-started/` → `concepts/traffic-management`/`concepts/security`/`concepts/observability` → `tasks/`（按需）→ `ambient/overview/` → `ops/common-problems/` 与 `ops/best-practices/`。
18. **Prometheus 与 OpenTelemetry（第二批第二波）**：Prometheus 读 `prometheus/prometheus/docs/getting_started.md` → `prometheus/docs/configuration/configuration.md` → `prometheus/docs/querying/basics.md`/`functions.md`/`operators.md` → `configuration/alerting_rules.md`、`recording_rules.md` → `storage.md`、`federation.md`，再读 `prometheus/docs/practices/`（命名/直方图/规则）与 `visualization/`。OpenTelemetry 读 `opentelemetry/content/zh/docs/what-is-opentelemetry.md` → `concepts/` → `concepts/signals/` → `collector/`（架构/配置/部署）→ 对应语言的 `languages/` 与 `zero-code/`。
19. **gRPC（第二批第二波）**：`grpc/content/en/docs/_index.md` → `quickstart.md` → `what-is-grpc/core-concepts.md` → `guides/`（auth / error / status-codes / performance / retry / interceptors）→ `languages/java/`（quickstart/basics/generated-code/api）→ `grpc-java/README.md` 与 `documentation/`。

## 说明与注意事项

- 本目录仅收录文字资料；上游仓库的代码、脚本、图片、构建产物均未拷贝。图片链接指向 `raw.githubusercontent.com` 固定 commit，可长期访问。
- 部分来源为官网风格仓库（`rocketmq-site`、`nacos-website`、`skywalking-website`、`dubbo-website`、`rabbitmq-website`），正文中可能残留站点内部路由链接（如 `/blog/...`、`/screenshots/...`），阅读时忽略或以官网在线版本为准。
- `source-code-hunter/README.md` 保留原样，其中指向 Spring/Netty/Dubbo 等未收录目录的链接在本目录内不存在（当前上游 main 分支仅剩本目录收录的 RocketMQ/Nacos/Redis 等部分）。
- `seata` 与 `netty` 的官方文档不在代码仓库内，如需完整文档请访问各自官网；`kafka-site` 仅收最新 4.4 版，历史版本文档请见上游仓库。
- 许可证与署名信息见 [`SOURCES.md`](./SOURCES.md)；`rocketmq-site` 与 `waylau/netty-4-user-guide` 原仓库未声明许可证，仅供个人学习参考。
- **第二批补充（2027-01-01）**：新增 `sentinel/`、`apollo/`、`xxl-job/`、`powerjob/`、`canal/`、`hmily/`、`apisix/`、`shenyu/`、`nginx-tutorial/` 共 9 个来源；Wiki 仓库内容统一放在各来源下的 `wiki/` 子目录（`sentinel/wiki/`、`apollo/wiki/`、`canal/wiki/`、`hmily/wiki/`）。
- Wiki 仓库（`*.wiki.git`）中的图片不经 `raw.githubusercontent.com/<owner>/<repo>/...` 提供，已统一改写为 `https://raw.githubusercontent.com/wiki/<owner>/<repo>/<路径>`（如 Sentinel、Canal 的示意图）。
- `shenyu/` 为 Docusaurus 站点仓库的中文文档，正文中站点绝对路径图片（`/img/...`）已改写为 `apache/shenyu-website` 仓库 `static/img/...` 的 raw 链接；`apisix/README.md` 根相对资源（`docs/assets/...`、`logos/...`）亦已改写为 raw 链接。
- `xxl-job` 为 **GPL-3.0**（附 NOTICE），`nginx-tutorial` 为 **CC BY-SA 4.0**，其余第二批来源为 Apache-2.0；4 个 Wiki 仓库未单独声明许可证，见 `licenses/*-LICENSE-NOTE.txt`。
- `xxl-job`、`PowerJob`、`nacos` 的 Wiki 仓库当前仅有 `Home.md`（空壳/跳转页），未收录；PowerJob 完整文档托管在官网 powerjob.cn，仓库内仅 README/设计文档。
- `sentinel/wiki/限流.md.txt` 上游为空文件（0 字节），已按规约删除；另清理了稀疏克隆产生的空目录。
- **第二批第二波补充（2027-01-01）**：新增 `pulsar/`、`pulsar-site/`、`activemq/`、`istio/`、`prometheus/`、`opentelemetry/`、`grpc/` 共 7 个来源目录（对应 11 个仓库条目：`apache/pulsar` + `apache/pulsar.wiki`、`apache/pulsar-site`、`apache/activemq-website` + `apache/activemq-artemis`、`istio/istio.io`、`prometheus/docs` + `prometheus/prometheus`、`open-telemetry/opentelemetry.io`、`grpc/grpc.io` + `grpc/grpc-java`）。
- `apache/pulsar` 仓库本身没有 `docs/` 目录（官方文档已迁至 `apache/pulsar-site`），故 `pulsar/` 收录其仓库内 README/ARCHITECTURE/FAQ/Scalable Topics 设计规范/K8s 部署与模块说明，并附 `wiki/`（130 篇 PIP 提案与安全公告）；官方文档正文在 `pulsar-site/`，两者不重复。
- `apache/pulsar-site` 仅收当前版 `docs/`（260 篇）与 `static/reference/next/`（64 篇），未收 35 个历史版本 `versioned_docs/`、`blog/` 与 `static/api`（javadoc 生成 HTML）；`pulsar-site` 仓库根目录无 LICENSE 文件，已写 NOTE。
- `apache/activemq` 源码仓库仅含 README 与示例 readme（无文档），官方 Classic 文档在 `activemq-website` 的 `src/components/classic/documentation/`（505 篇，已收），未收 `src/components/classic/documentation/maven/` 生成文档与 `cms/nms` 的 API 文档；Artemis 官方用户手册来自 `apache/activemq-artemis` 的 `docs/`（124 篇 `.adoc` + 3 篇 md），`activemq-website` 未含 Artemis 完整文档。`activemq-website` 根目录无 LICENSE 文件，已写 NOTE。
- `prometheus/docs` 是官网 Next.js 站点仓库，Prometheus Server 核心文档（配置、PromQL 查询、规则、存储、联邦、管理 API 等 30 篇）实际在 `prometheus/prometheus` 的 `docs/`，已将后者作为补充来源收在 `prometheus/prometheus/docs/`，两者合并构成 Prometheus 官方文档核心。
- `istio/` 仅收 `content/zh/docs/**` 中文文档（436 篇），未收 `content/en/es/uk` 多语言、`news/`、`blog/`、`about/`、`archive/` 与站点源码/图片。
- `opentelemetry/` 仅收 `content/zh/docs/**` 中文文档（186 篇），未收英文及其他语言文档、`blog/`、`ecosystem/`、站点源码；中文文档引用的示意图按对应英文文档/仓库 `iconography/` 路径改写为 raw 外链。
- `grpc/` 收 `content/en/docs/` 核心（`what-is-grpc`、`guides`、平台、Java 语言指南，共 52 篇；该仓库无中文文档）与 `grpc/grpc-java` 的根目录 md + `documentation/`（11 篇）；未收其他语言指南与 `blog/`。
- `activemq-website` 上游存在 2 处图片缺失（`apollo-project-logo.png`、`/images/module-deps-graph.png`），保留原链接未改写；`pulsar/wiki/PIP-21` 的 3 张图片已改写为 GitHub Wiki raw 链接。
- 第二批第二波许可证：`apache/activemq-website`、`apache/pulsar-site`、`apache/pulsar.wiki` 原仓库无 LICENSE 文件，已写 NOTE 说明；`prometheus/docs`、`prometheus/prometheus`、`istio/istio.io`、`grpc/grpc-java`、`apache/pulsar`、`apache/activemq`、`apache/activemq-artemis` 为 Apache-2.0；`open-telemetry/opentelemetry.io` 为内容 CC BY 4.0 + 代码 Apache-2.0（双许可）；`grpc/grpc.io` 为内容 CC BY 4.0 + 代码 Apache-2.0。
