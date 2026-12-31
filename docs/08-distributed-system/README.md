# 08 · 分布式系统与系统设计资料
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


本目录汇集开源项目中关于**分布式系统、系统设计、高并发、高可用、微服务与架构、分布式事务**的文字资料。
只收录 Markdown 正文，不存图片、视频、PDF/电子书；所有图片链接已改写为指向原仓库**固定 commit** 的 raw 地址，因此离线也能看文字、联网即可看图。

- 收录来源：**13 个**（第一批 8 个 + **第二批补充 5 个**；另登记 `apache/seata` 链接，正文见 `docs/06-middleware/seata/`）
- 文件统计：**852 篇来源文档（md）**，约 **6.13 MiB**（含本目录 `README.md`/`SOURCES.md`/`licenses/` 共 867 个文件，6,582,508 字节 ≈ 6.28 MiB）
- 语言：中文为主，另含 system-design-primer / system-design-101 / system-design-interview / awesome-scalability / awesome-microservices 的英文原文
- 详细来源、commit、许可证：见 [`SOURCES.md`](SOURCES.md)；许可证全文见 [`licenses/`](licenses/)

---

## 一、来源目录一览

| 目录 | 来源 | 语言 | 一句话介绍 | 入口文件 |
|------|------|------|-----------|----------|
| [`javaguide/`](javaguide/) | Snailclimb/JavaGuide | 中文 | 互联网大厂面试与后端知识体系，本目录只取分布式/系统设计/高可用/高性能四个子目录 | [`docs/distributed-system/README.md`](javaguide/docs/distributed-system/README.md)、[`docs/system-design/README.md`](javaguide/docs/system-design/README.md) |
| [`cs-notes/`](cs-notes/) | CyC2018/CS-Notes | 中文 | 经典计算机基础笔记，本目录只取“系统设计”相关 8 篇（系统设计基础/分布式/微服务/集群/缓存/消息队列/攻击技术/Docker） | [`notes/系统设计基础.md`](cs-notes/notes/%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E5%9F%BA%E7%A1%80.md)、[`README.md`](cs-notes/README.md) |
| [`system-design-primer/`](system-design-primer/) | donnemartin/system-design-primer | 中/英/繁体 | 系统设计入门圣经：性能/伸缩/可用性基础 + 7 个大型系统设计案例（中英双语） | [`README-zh-Hans.md`](system-design-primer/README-zh-Hans.md)、[`README.md`](system-design-primer/README.md) |
| [`system-design-101/`](system-design-101/) | ByteByteGoHq/system-design-101 | 英文 | 图解系统设计 101：15 个分类、400 篇短文（缓存、云与分布式、架构、支付等） | [`README.md`](system-design-101/README.md)、[`data/categories/cloud-distributed-systems.md`](system-design-101/data/categories/cloud-distributed-systems.md) |
| [`system-design-interview/`](system-design-interview/) | checkcheckzz/system-design-interview | 英文 | 系统设计面试笔记：面试技巧、基础知识、大厂工程博客、经典产品系统、高频题 | [`README.md`](system-design-interview/README.md) |
| [`awesome-fenix/`](awesome-fenix/) | fenixsoft/awesome-fenix | 中文 | 《凤凰架构》全书：架构演进、分布式连接、共识、可观测性、安全、流量治理、不可变基础设施、实战探索 | [`README.md`](awesome-fenix/README.md)、[`SUMMARY.md`](awesome-fenix/SUMMARY.md) |
| [`system-design-resources/`](system-design-resources/) | InterviewReady/system-design-resources | 英文 | 系统设计学习资源清单（多为外链/视频/课程），本目录只收其文字 md | [`README.md`](system-design-resources/README.md)、[`top-20-questions.md`](system-design-resources/top-20-questions.md) |
| [`java-interview-advanced/`](java-interview-advanced/) | shishan100/Java-Interview-Advanced | 中文 | 面试进阶笔记（补充来源）：分布式系统 75 篇、高并发 33 篇、高可用 12 篇，分布式锁/事务/一致性、Dubbo、Hystrix、Redis/MySQL/MQ 高并发 | [`docs/distributed-system/README.md`](java-interview-advanced/docs/distributed-system/README.md)、[`docs/high-concurrency/README.md`](java-interview-advanced/docs/high-concurrency/README.md) |
| [`awesome-scalability/`](awesome-scalability/README.md) | binhnguyennus/awesome-scalability | 英文 | **（第二批）**可扩展性 / 高并发 / 高可用系统设计阅读清单：按主题分类收录大量论文与一线工程博客（数据库、缓存、消息队列、一致性、容错、微服务、运维、云、大数据等） | [`awesome-scalability/README.md`](awesome-scalability/README.md) |
| [`cola/`](cola/README.md) | alibaba/COLA | 中/英 | **（第二批）**整洁面向对象分层架构 COLA（Clean Object-oriented and Layered Architecture）：架构约束（Adapter/App/Client/Domain/Infrastructure）、扩展点 Extension、StateMachine、CQRS、组件与 Archetype 说明 | [`cola/README.md`](cola/README.md)、[`cola-component-extension-starter`](cola/cola-components/cola-component-extension-starter/README.md)、[`cola-component-statemachine`](cola/cola-components/cola-component-statemachine/README.md) |
| [`awesome-microservices/`](awesome-microservices/README.md) | mfornos/awesome-microservices | 英文 | **（第二批）**微服务资源清单：框架与平台、API 网关、服务注册发现、消息队列、可观测性、容器与编排、Serverless 等（以链接清单为主） | [`awesome-microservices/README.md`](awesome-microservices/README.md) |
| [`ddia-notes/`](ddia-notes/README.md) | fuxuemingzhu/DDIA-Reading-Notes | 中文 | **（第二批）**《数据密集型应用系统设计》（DDIA）中文精华整理：可靠/可扩展/可维护 → 数据模型 → 存储与检索 → 编码与演化 → 复制 → 分区 → 事务 → 分布式挑战 → 一致性与共识 → 批处理 → 流处理（12 章全） | [`ddia-notes/README.md`](ddia-notes/README.md)、[第 5 章 数据复制](ddia-notes/chapter5.md)、[第 9 章 一致性与共识](ddia-notes/chapter9.md) |
| [`mit6824-notes/`](mit6824-notes/README.md) | OneSizeFitsQuorum/MIT6.824-2021 | 中文 | **（第二批）**MIT 6.824 分布式系统课程（2021 版）Lab1~Lab4 设计/实现记录：MapReduce、Raft、KV 存储、ShardKV | [`mit6824-notes/README.md`](mit6824-notes/README.md)、[Lab1](mit6824-notes/docs/lab1.md)、[Lab2 Raft](mit6824-notes/docs/lab2.md)、[Lab3](mit6824-notes/docs/lab3.md)、[Lab4](mit6824-notes/docs/lab4.md) |
| （链接登记） | apache/seata | 中/英 | 分布式事务框架 Seata 的 README 与发布变更记录，已由 `docs/06-middleware/seata/` 收录，本目录不重复拷贝 | [`../06-middleware/seata/README.md`](../06-middleware/seata/README.md) |

---

## 二、按主题导航

### 1. 系统设计基础

系统设计 interview 的通用方法论、性能与伸缩估算、通用组件选型。

| 资料 | 位置 | 说明 |
|------|------|------|
| CS-Notes《系统设计基础》 | [`cs-notes/notes/系统设计基础.md`](cs-notes/notes/%E7%B3%BB%E7%BB%9F%E8%AE%BE%E8%AE%A1%E5%9F%BA%E7%A1%80.md) | 性能、伸缩、缓存、消息队列、分布式等总览，中文 |
| system-design-primer 中文主文 | [`system-design-primer/README-zh-Hans.md`](system-design-primer/README-zh-Hans.md) | 性能指标、伸缩原则、可用性、一致性、负载均衡、数据库/缓存/异步等 |
| primer 案例：Twitter | [`system-design-primer/solutions/system_design/twitter/README-zh-Hans.md`](system-design-primer/solutions/system_design/twitter/README-zh-Hans.md) | 经典设计题拆解（案例共 7 个，见 `solutions/system_design/`） |
| primer 案例：限流/短链/查询缓存/销量排行/社交图谱/爬虫/上云 | [`solutions/system_design/`](system-design-primer/solutions/system_design/) | 每个案例含 `README.md` + `README-zh-Hans.md` |
| system-design-101 分类入口 | [`system-design-101/data/categories/`](system-design-101/data/categories/) | 先看 `software-architecture.md`、`caching-performance.md`、`api-web-development.md`、`cloud-distributed-systems.md`，再按 `data/guides/` 单篇深入 |
| 系统设计面试笔记 | [`system-design-interview/README.md`](system-design-interview/README.md) | 面试答题步骤、基础概念、大厂工程博客与经典系统清单 |
| JavaGuide 系统设计 | [`javaguide/docs/system-design/README.md`](javaguide/docs/system-design/README.md) | RESTful、命名与重构、单元测试、安全（JWT/SSO/权限/加密）、定时任务、状态机、实时消息推送等 |
| JavaGuide 系统设计题 | [`javaguide/docs/system-design/system-design-questions.md`](javaguide/docs/system-design/system-design-questions.md) | 以题带点：秒杀、短链、幂等、分布式等场景设计 |
| 高频 20 题 | [`system-design-resources/top-20-questions.md`](system-design-resources/top-20-questions.md) | 系统设计高频问题清单 |

### 2. 分布式理论

CAP/BASE、共识算法、一致性、哈希与最终一致性。

| 资料 | 位置 | 说明 |
|------|------|------|
| 分布式系统入门 | [`javaguide/docs/distributed-system/distributed-system-intro.md`](javaguide/docs/distributed-system/distributed-system-intro.md) | 分布式基础概念与演进 |
| CAP 与 BASE | [`javaguide/docs/distributed-system/protocol/cap-and-base-theorem.md`](javaguide/docs/distributed-system/protocol/cap-and-base-theorem.md) | CAP/PACELC/ACID-BASE 权衡 |
| 共识算法：Paxos / Raft / ZAB | [`protocol/paxos-algorithm.md`](javaguide/docs/distributed-system/protocol/paxos-algorithm.md)、[`raft-algorithm.md`](javaguide/docs/distributed-system/protocol/raft-algorithm.md)、[`zab.md`](javaguide/docs/distributed-system/protocol/zab.md) | 三者逐一对比 |
| 一致性哈希 | [`javaguide/docs/distributed-system/protocol/consistent-hashing.md`](javaguide/docs/distributed-system/protocol/consistent-hashing.md) | 数据分片与虚拟节点 |
| Gossip 协议 | [`javaguide/docs/distributed-system/protocol/gossip-protocol.md`](javaguide/docs/distributed-system/protocol/gossip-protocol.md) | 去中心化扩散协议 |
| 拜占庭将军问题 | [`javaguide/docs/distributed-system/protocol/byzantine-generals-problem.md`](javaguide/docs/distributed-system/protocol/byzantine-generals-problem.md) | 容错模型 |
| 集中式与去中心化 | [`javaguide/docs/distributed-system/protocol/centralized-and-decentralized.md`](javaguide/docs/distributed-system/protocol/centralized-and-decentralized.md) | 架构形态对比 |
| 分布式锁（原理与实现） | [`javaguide/docs/distributed-system/distributed-lock.md`](javaguide/docs/distributed-system/distributed-lock.md)、[`distributed-lock-implementations.md`](javaguide/docs/distributed-system/distributed-lock-implementations.md) | Redis/ZooKeeper/etcd 实现，fencing token、看门狗租约 |
| 分布式 ID | [`javaguide/docs/distributed-system/distributed-id.md`](javaguide/docs/distributed-system/distributed-id.md)、[`distributed-id-design.md`](javaguide/docs/distributed-system/distributed-id-design.md) | UUID、雪花与号段方案 |
| 一致性、可用性、分布式锁专题 | [`java-interview-advanced/docs/distributed-system/`](java-interview-advanced/docs/distributed-system/README.md) | `eventual-consistency.md`、`distributed-lock*.md`（淘宝/京东/ZooKeeper/Redis 方案）、`zookeeper-distribute-lock-split-brain.md` 等 75 篇 |
| 一致性理论体系 | [`awesome-fenix/distribution/consensus/README.md`](awesome-fenix/distribution/consensus/README.md) | Paxos/Raft/Gossip 的工程视角讲解 |
| 分布式事务理论（拜占庭 → 分布式事务） | [`awesome-fenix/architect-perspective/general-architecture/transaction/`](awesome-fenix/architect-perspective/general-architecture/transaction/README.md) | `local.md` / `global.md` / `share.md` / `distributed.md` 四篇讲透事务从本地到分布式的演化 |
| CS-Notes《分布式》 | [`cs-notes/notes/分布式.md`](cs-notes/notes/%E5%88%86%E5%B8%83%E5%BC%8F.md) | 分布式事务、锁、ID、一致性哈希、限流算法等 |

### 3. 高并发与高可用

限流熔断、幂等重试、冗余降级、缓存/消息队列/分库分表、性能测试。

| 资料 | 位置 | 说明 |
|------|------|------|
| 高可用系统设计总览 | [`javaguide/docs/high-availability/high-availability-system-design.md`](javaguide/docs/high-availability/high-availability-system-design.md) | 高可用的层次化设计 |
| 限流 | [`javaguide/docs/high-availability/limit-request.md`](javaguide/docs/high-availability/limit-request.md) | 固定/滑动窗口、漏桶、令牌桶 |
| 降级与熔断 | [`javaguide/docs/high-availability/fallback-and-circuit-breaker.md`](javaguide/docs/high-availability/fallback-and-circuit-breaker.md) | Sentinel 等实践 |
| 超时与重试 | [`javaguide/docs/high-availability/timeout-and-retry.md`](javaguide/docs/high-availability/timeout-and-retry.md) | 重试风暴与退避 |
| 幂等 | [`javaguide/docs/high-availability/idempotency.md`](javaguide/docs/high-availability/idempotency.md) | token、唯一索引、去重表 |
| 冗余与性能测试 | [`redundancy.md`](javaguide/docs/high-availability/redundancy.md)、[`performance-test.md`](javaguide/docs/high-availability/performance-test.md) | 高可用面试题见 [`high-availability-system-interview-questions.md`](javaguide/docs/high-availability/high-availability-system-interview-questions.md) |
| 高性能系统设计 | [`javaguide/docs/high-performance/README.md`](javaguide/docs/high-performance/README.md) | 入口，含负载均衡、CDN、读写分离与分库分表、深分页优化、冷热分离、SQL 优化 |
| 负载均衡 | [`javaguide/docs/high-performance/load-balancing.md`](javaguide/docs/high-performance/load-balancing.md) | 四层/七层与算法 |
| 消息队列 | [`javaguide/docs/high-performance/message-queue/README.md`](javaguide/docs/high-performance/message-queue/README.md) | 消息队列基础 + RabbitMQ/RocketMQ/Kafka/Disruptor 高频题 |
| 高并发设计 / 消息队列 / 缓存 / 分库分表 / ES | [`java-interview-advanced/docs/high-concurrency/README.md`](java-interview-advanced/docs/high-concurrency/README.md) | 33 篇：`high-concurrency-design.md`、`why-cache.md`、`redis-*`、`mq-*`、`database-shard-*`、`es-*` |
| Hystrix 熔断隔离系列 | [`java-interview-advanced/docs/high-availability/README.md`](java-interview-advanced/docs/high-availability/README.md) | 12 篇：线程池/信号量隔离、熔断、fallback、请求缓存、超时、限流 |
| CS-Notes《缓存》 | [`cs-notes/notes/缓存.md`](cs-notes/notes/%E7%BC%93%E5%AD%98.md) | 缓存穿透/击穿/雪崩、一致性、Redis 缓存 |
| CS-Notes《消息队列》 | [`cs-notes/notes/消息队列.md`](cs-notes/notes/%E6%B6%88%E6%81%AF%E9%98%9F%E5%88%97.md) | 消息丢失/重复/顺序、Kafka、RocketMQ |
| CS-Notes《集群》 | [`cs-notes/notes/集群.md`](cs-notes/notes/%E9%9B%86%E7%BE%A4.md) | 负载均衡、会话管理、高可用架构 |
| 流量治理（《凤凰架构》） | [`awesome-fenix/distribution/traffic-management/README.md`](awesome-fenix/distribution/traffic-management/README.md) | 流量控制、服务降级、超时、失败、QoS、故障注入 |
| 分布式安全与可观测性 | [`awesome-fenix/distribution/observability/README.md`](awesome-fenix/distribution/observability/README.md)、[`distribution/secure/README.md`](awesome-fenix/distribution/secure/README.md) | 日志/指标/链路追踪、零信任与服务安全 |

### 4. 微服务与架构

架构演进史、微服务治理、服务发现/注册/网关/RPC、容器与云原生。

| 资料 | 位置 | 说明 |
|------|------|------|
| 《凤凰架构》架构演进 | [`awesome-fenix/architecture/architect-history/README.md`](awesome-fenix/architecture/architect-history/README.md) | 单体 → 原始分布式 → SOA → 微服务 → 后微服务 → 无服务，共 7 篇 |
| 《凤凰架构》架构框架 | [`awesome-fenix/architecture/architect-framework/README.md`](awesome-fenix/architecture/architect-framework/README.md) | Spring Boot / Spring Cloud / J2EE / Kubernetes / ServiceMesh / Serverless 六种落地方案 |
| 《凤凰架构》分布式连接 | [`awesome-fenix/distribution/connect/README.md`](awesome-fenix/distribution/connect/README.md) | 服务发现、服务路由、负载均衡、配置、服务组合 |
| 《凤凰架构》正本清源与模式 | [`awesome-fenix/methodology/forward-msa/README.md`](awesome-fenix/methodology/forward-msa/README.md)、[`methodology/pattern/orchestration.md`](awesome-fenix/methodology/pattern/orchestration.md) | 微服务拆分/目标/治理、编排、CQRS、事件溯源 |
| 《凤凰架构》不可变基础设施 | [`awesome-fenix/immutable-infrastructure/`](awesome-fenix/immutable-infrastructure/) | 容器、存储、网络等 |
| 《凤凰架构》实战探索 | [`awesome-fenix/exploration/projects/README.md`](awesome-fenix/exploration/projects/README.md) | 单体/Spring Cloud/Kubernetes/ServiceMesh/Serverless 五套架构实战 |
| JavaGuide 微服务与 RPC | [`javaguide/docs/distributed-system/microservices-interview-questions.md`](javaguide/docs/distributed-system/microservices-interview-questions.md)、[`rpc/README.md`](javaguide/docs/distributed-system/rpc/README.md) | RPC 原理、Dubbo |
| API 网关与配置中心 | [`api-gateway.md`](javaguide/docs/distributed-system/api-gateway.md)、[`spring-cloud-gateway-questions.md`](javaguide/docs/distributed-system/spring-cloud-gateway-questions.md)、[`distributed-configuration-center.md`](javaguide/docs/distributed-system/distributed-configuration-center.md) | 网关与配置中心选型 |
| ZooKeeper 篇 | [`javaguide/docs/distributed-system/distributed-process-coordination/zookeeper/README.md`](javaguide/docs/distributed-system/distributed-process-coordination/zookeeper/README.md) | 入门、实战、进阶 |
| JavaGuide 框架专题 | [`javaguide/docs/system-design/framework/`](javaguide/docs/system-design/framework/spring/README.md) | Spring IoC/AOP、事务、Boot 自动装配与源码、MyBatis、Netty |
| Dubbo / Spring Cloud / 网关 / 注册中心 | [`java-interview-advanced/docs/distributed-system/`](java-interview-advanced/docs/distributed-system/README.md) | `dubbo-*.md`、`springCloud-*.md`、`gateway-*.md`、`service-register-*.md`、`gray-environment.md`（灰度） |
| CS-Notes《微服务》 | [`cs-notes/notes/微服务.md`](cs-notes/notes/%E5%BE%AE%E6%9C%8D%E5%8A%A1.md) | 服务注册发现、API 网关、配置中心、熔断、链路追踪 |
| system-design-101 架构与云 | [`system-design-101/data/categories/software-architecture.md`](system-design-101/data/categories/software-architecture.md)、[`cloud-distributed-systems.md`](system-design-101/data/categories/cloud-distributed-systems.md) | 云原生、微服务、消息队列、容器等图解短文 |
| system-design-primer 上云案例 | [`system-design-primer/solutions/system_design/scaling_aws/README-zh-Hans.md`](system-design-primer/solutions/system_design/scaling_aws/README-zh-Hans.md) | 从单机到 AWS 的伸缩演进 |

### 5. 分布式事务

本地事务 → 全局事务 → 分布式事务（2PC/3PC/TCC/Saga/可靠消息/最最终一致）。

| 资料 | 位置 | 说明 |
|------|------|------|
| JavaGuide《分布式事务》 | [`javaguide/docs/distributed-system/distributed-transaction.md`](javaguide/docs/distributed-system/distributed-transaction.md) | 2PC/3PC、TCC、Saga、本地消息表、MQ 事务消息、Seata AT（含 undo log 图） |
| JavaGuide《分布式事务》面试题 | [`javaguide/docs/distributed-system/distributed-system-interview-questions.md`](javaguide/docs/distributed-system/distributed-system-interview-questions.md) | 分布式系统综合高频题 |
| 《凤凰架构》事务专题 | [`awesome-fenix/architect-perspective/general-architecture/transaction/README.md`](awesome-fenix/architect-perspective/general-architecture/transaction/README.md) | 本地事务 → 全局事务（XA/2PC/3PC）→ 共享事务 → 分布式事务（可靠消息/最大努力/TCC/SAGA） |
| 分布式事务与 TCC 落地 | [`java-interview-advanced/docs/distributed-system/distributed-transaction.md`](java-interview-advanced/docs/distributed-system/distributed-transaction.md)、[`distributed-transaction-tcc.md`](java-interview-advanced/docs/distributed-system/distributed-transaction-tcc.md)、[`tcc-framework-principle.md`](java-interview-advanced/docs/distributed-system/tcc-framework-principle.md)、[`tcc-high-concurrence.md`](java-interview-advanced/docs/distributed-system/tcc-high-concurrence.md) | TCC 原理、高并发与落地 |
| 最终一致性与事务消息 | [`eventual-consistency.md`](java-interview-advanced/docs/distributed-system/eventual-consistency.md)、[`rocketmq-transaction.md`](java-interview-advanced/docs/distributed-system/rocketmq-transaction.md)、[`rocketmq-eventual-consistency.md`](java-interview-advanced/docs/distributed-system/rocketmq-eventual-consistency.md)、[`work-eventual-consistency.md`](java-interview-advanced/docs/distributed-system/work-eventual-consistency.md) | 可靠消息、RocketMQ 事务消息 |
| 幂等（事务另一半） | [`javaguide/docs/high-availability/idempotency.md`](javaguide/docs/high-availability/idempotency.md)、[`distributed-system-idempotency.md`](java-interview-advanced/docs/distributed-system/distributed-system-idempotency.md) | 接口幂等与去重 |
| CS-Notes 分布式事务章节 | [`cs-notes/notes/分布式.md`](cs-notes/notes/%E5%88%86%E5%B8%83%E5%BC%8F.md) | 2PC、TCC、本地消息表等综述 |
| Seata 官方资料 | [`../06-middleware/seata/README.md`](../06-middleware/seata/README.md) | 由 06-middleware 收录，本目录仅登记链接（Apache-2.0） |

### 6. 第二批补充：DDIA 笔记 / MIT 6.824 / 可扩展性与微服务清单 / COLA 架构

**DDIA 中文读书笔记（`ddia-notes/`，12 章全，450KB）**，入口 [`ddia-notes/README.md`](ddia-notes/README.md)：

| 章 | 文件 | 主题 |
|---|---|---|
| 1 | [`chapter1.md`](ddia-notes/chapter1.md) | 可靠性、可扩展性、可维护性 |
| 2 | [`chapter2.md`](ddia-notes/chapter2.md) | 数据模型与查询语言 |
| 3 | [`chapter3.md`](ddia-notes/chapter3.md) | 存储与检索 |
| 4 | [`chapter4.md`](ddia-notes/chapter4.md) | 数据编码与演化 |
| 5 | [`chapter5.md`](ddia-notes/chapter5.md) | 数据复制 |
| 6 | [`chapter6.md`](ddia-notes/chapter6.md) | 数据分区 |
| 7 | [`chapter7.md`](ddia-notes/chapter7.md) | 事务 |
| 8 | [`chapter8.md`](ddia-notes/chapter8.md) | 分布式系统的挑战（网络、时钟、一致性与共识的边界） |
| 9 | [`chapter9.md`](ddia-notes/chapter9.md) | 一致性与共识（线性一致、可串行化、共识算法） |
| 10 | [`chapter10.md`](ddia-notes/chapter10.md) | 批处理 |
| 11 | [`chapter11.md`](ddia-notes/chapter11.md) | 流处理 |
| 12 | [`chapter12.md`](ddia-notes/chapter12.md) | 数据系统的未来 |

**MIT 6.824 分布式系统实验笔记（`mit6824-notes/`）**：入口 [`README.md`](mit6824-notes/README.md)，按实验顺序：

| Lab | 文件 | 说明 |
|---|---|---|
| Lab1 | [`docs/lab1.md`](mit6824-notes/docs/lab1.md) | MapReduce（Coordinator / Worker、RPC 与并发控制） |
| Lab2 | [`docs/lab2.md`](mit6824-notes/docs/lab2.md) | Raft（Leader 选举、日志复制、持久化、快照，约 29KB） |
| Lab3 | [`docs/lab3.md`](mit6824-notes/docs/lab3.md) | 基于 Raft 的容错 KV 服务 |
| Lab4 | [`docs/lab4.md`](mit6824-notes/docs/lab4.md) | ShardKV（分片迁移与配置变更，约 43KB） |

**可扩展性 / 微服务阅读清单**：
- [`awesome-scalability/README.md`](awesome-scalability/README.md)：按 0-1 数据基础、数据库、缓存、消息队列、一致性、容错、微服务、运维、数据中心、云、大数据等主题分类的论文 + 工程博客清单（英文，900+ 链接）
- [`awesome-microservices/README.md`](awesome-microservices/README.md)：微服务框架、API 网关、服务注册发现、消息队列、可观测性、容器编排等资源清单（英文，以链接为主）
- 配套一起看：[`system-design-resources/top-20-questions.md`](system-design-resources/top-20-questions.md)、[`system-design-interview/README.md`](system-design-interview/README.md)

**COLA 分层架构规范（`cola/`，中文为主）**：
- 总览：[`cola/README.md`](cola/README.md)（架构分层、模块划分、快速开始、与经典分层/DDD 的差别）
- 组件文档：[`cola-component-dto`](cola/cola-components/cola-component-dto/README.md)、[`cola-component-exception`](cola/cola-components/cola-component-exception/README.md)、[`cola-component-extension-starter`](cola/cola-components/cola-component-extension-starter/README.md)（扩展点）、[`cola-component-ruleengine`](cola/cola-components/cola-component-ruleengine/README.md)、[`cola-component-statemachine`](cola/cola-components/cola-component-statemachine/README.md)（状态机）、[`cola-component-job`](cola/cola-components/cola-component-job/README.md)、[`cola-component-catchlog-starter`](cola/cola-components/cola-component-catchlog-starter/README.md)、[`cola-component-domain-starter`](cola/cola-components/cola-component-domain-starter/README.md)、[`cola-component-test-container`](cola/cola-components/cola-component-test-container/README.md)、[`cola-component-unittest`](cola/cola-components/cola-component-unittest/README.md)
- 示例与脚手架：[`cola-samples/charge/README.md`](cola/cola-samples/charge/README.md)（充电宝示例）、[`cola-archetypes/.../README.md`](cola/cola-archetypes/cola-archetype-light/src/main/resources/archetype-resources/README.md)

---

## 三、学习顺序建议

**路线 A：系统设计入门（1~2 周）**
1. [`system-design-primer/README-zh-Hans.md`](system-design-primer/README-zh-Hans.md) —— 建立性能/伸缩/可用性的整体框架；
2. [`cs-notes/notes/系统设计基础.md`](cs-notes/notes/系统设计基础.md) —— 用中文把概念对齐；
3. [`system-design-interview/README.md`](system-design-interview/README.md) —— 学答题套路与经典系统；
4. 做 2~3 个案例：[`twitter`](system-design-primer/solutions/system_design/twitter/README-zh-Hans.md)、[`web_crawler`](system-design-primer/solutions/system_design/web_crawler/README-zh-Hans.md)、[`pastebin`](system-design-primer/solutions/system_design/pastebin/README-zh-Hans.md)；
5. 用 [`system-design-101/data/guides/`](system-design-101/data/guides/) 按需查漏补缺（先看 `data/categories/` 分类）。

**路线 B：分布式与高可用体系（2~4 周）**
1. [`javaguide/docs/distributed-system/distributed-system-intro.md`](javaguide/docs/distributed-system/distributed-system-intro.md) → [`protocol/`](javaguide/docs/distributed-system/protocol/README.md)（CAP → 一致性哈希 → Paxos/Raft/ZAB → Gossip）；
2. [`cs-notes/notes/分布式.md`](cs-notes/notes/%E5%88%86%E5%B8%83%E5%BC%8F.md) 与 [`分布式.md` 的锁/事务部分](cs-notes/notes/%E5%88%86%E5%B8%83%E5%BC%8F.md) 交叉复习；
3. [`javaguide/docs/high-availability/`](javaguide/docs/high-availability/README.md) → [`high-performance/`](javaguide/docs/high-performance/README.md)（限流、熔断、幂等、重试 → 负载均衡、缓存、MQ、分库分表）；
4. [`java-interview-advanced/docs/high-concurrency/`](java-interview-advanced/docs/high-concurrency/README.md) 按 Redis / MQ / MySQL / ES 主题加深；
5. 面试冲刺看两份面试题：[`javaguide/docs/distributed-system/distributed-system-interview-questions.md`](javaguide/docs/distributed-system/distributed-system-interview-questions.md)、[`system-design-resources/top-20-questions.md`](system-design-resources/top-20-questions.md)。

**路线 C：架构与微服务实战（3~4 周）**
1. [`awesome-fenix/architecture/architect-history/README.md`](awesome-fenix/architecture/architect-history/README.md) 读架构演进；
2. [`awesome-fenix/distribution/`](awesome-fenix/distribution/connect/README.md)（连接、共识、观测、安全、流量治理）；
3. [`awesome-fenix/architect-perspective/general-architecture/transaction/`](awesome-fenix/architect-perspective/general-architecture/transaction/README.md) 事务专题 + [`javaguide/.../distributed-transaction.md`](javaguide/docs/distributed-system/distributed-transaction.md)；
4. [`awesome-fenix/exploration/projects/`](awesome-fenix/exploration/projects/README.md) 对照五套架构落地方案；
5. 回到 [`java-interview-advanced/docs/distributed-system/`](java-interview-advanced/docs/distributed-system/README.md) 看 Dubbo / Spring Cloud / 网关 / 注册中心的实现细节。

**路线 D：理论精读与动手（第二批补充，3~4 周）**
1. [`ddia-notes/README.md`](ddia-notes/README.md) 从第 1 章读到第 12 章（建议先读 5/6/7/8/9 章：复制、分区、事务、分布式挑战、一致性与共识）；
2. 对照 [`awesome-fenix/distribution/consensus/README.md`](awesome-fenix/distribution/consensus/README.md) 与 [`javaguide/docs/distributed-system/protocol/`](javaguide/docs/distributed-system/protocol/README.md) 补齐 Paxos/Raft/ZAB 的工程视角；
3. 动手做 [`mit6824-notes/`](mit6824-notes/README.md) 的 Lab2（Raft）→ Lab3（KV）→ Lab4（ShardKV）；
4. 工程规范参考 [`cola/README.md`](cola/README.md) 的分层与扩展点设计；
5. 按 [`awesome-scalability/README.md`](awesome-scalability/README.md) 的专题挑论文/博客深挖，微服务选型查 [`awesome-microservices/README.md`](awesome-microservices/README.md)。

---

## 四、目录结构与统计

```text
docs/08-distributed-system/
├── README.md                      # 本导航
├── SOURCES.md                     # 来源清单（commit / license / 范围 / 文件数 / 大小）
├── licenses/                      # 许可证文本与说明（13 个文件）
├── javaguide/                     # Snailclimb/JavaGuide（91 md）
├── cs-notes/                      # CyC2018/CS-Notes（9 md）
├── system-design-primer/          # donnemartin/system-design-primer（19 md）
├── system-design-101/             # ByteByteGoHq/system-design-101（417 md）
├── system-design-interview/       # checkcheckzz/system-design-interview（1 md）
├── awesome-fenix/                 # fenixsoft/awesome-fenix（《凤凰架构》，150 md）
├── system-design-resources/       # InterviewReady/system-design-resources（5 md）
├── java-interview-advanced/       # shishan100/Java-Interview-Advanced（120 md）
├── awesome-scalability/           # [第二批] binhnguyennus/awesome-scalability（4 md）
├── cola/                          # [第二批] alibaba/COLA（16 md）
├── awesome-microservices/         # [第二批] mfornos/awesome-microservices（2 md）
├── ddia-notes/                    # [第二批] fuxuemingzhu/DDIA-Reading-Notes（13 md）
└── mit6824-notes/                 # [第二批] OneSizeFitsQuorum/MIT6.824-2021（5 md）
```

| 来源 | 文件数（md） | 大小（字节 / MiB） |
|---|---:|---:|
| Snailclimb/JavaGuide | 91 | 1,810,929 / 1.73 |
| CyC2018/CS-Notes | 9 | 579,942 / 0.55 |
| donnemartin/system-design-primer | 19 | 620,462 / 0.59 |
| ByteByteGoHq/system-design-101 | 417 | 714,467 / 0.68 |
| checkcheckzz/system-design-interview | 1 | 17,981 / 0.02 |
| fenixsoft/awesome-fenix | 150 | 1,456,472 / 1.39 |
| InterviewReady/system-design-resources | 5 | 26,409 / 0.03 |
| shishan100/Java-Interview-Advanced | 120 | 471,090 / 0.45 |
| binhnguyennus/awesome-scalability（第二批） | 4 | 129,544 / 0.12 |
| alibaba/COLA（第二批） | 16 | 23,637 / 0.02 |
| mfornos/awesome-microservices（第二批） | 2 | 20,772 / 0.02 |
| fuxuemingzhu/DDIA-Reading-Notes（第二批） | 13 | 452,324 / 0.43 |
| OneSizeFitsQuorum/MIT6.824-2021（第二批） | 5 | 101,060 / 0.10 |
| **内容合计** | **852** | **6,425,089 / 6.13** |
| `licenses/` | 13 | 106,539 / 0.10 |
| 导航文件（`README.md`、`SOURCES.md`） | 2 | 50,880 / 0.05 |
| **本目录总计** | **867** | **6,582,508 / 6.28** |

---

## 五、使用说明与限制

- **图片**：全部以固定 commit 的 `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/<path>` 形式引用，需要联网；若某图 404，多为原仓库已删除该文件。第二批中 `awesome-scalability` 的 `/logo.png` 已改写为 raw 链接；`ddia-notes` 与 `mit6824-notes` 的配图原本就是外部图床（腾讯云 COS / GitHub user-images），未改写。
- **跨目录链接**：`javaguide/` 保留了原 `docs/` 层级，其中指向 JavaGuide 其他主题（Java/数据库/AI 等）的链接不在本目录范围内，会失效；`java-interview-advanced/` 中 `/docs/xx.md` 形式的站内链接同理。
- **未收内容**：视频、图片、PDF/PPT、`.apkg` 记忆卡、`.drawio` 源文件、`.vuepress` 站点资源、仓库代码（`COLA` 只收 md，其 Java 源码与 `pom.xml` 未收；`MIT6.824-2021` 只收文档，Go 实验代码未收）；`awesome-scalability` / `awesome-microservices` 仅文字清单，外链的博客/论文/视频未下载。
- **时效性**：`awesome-scalability`、`awesome-microservices` 为清单型仓库，外链可能随时间失效；`ddia-notes` 为个人读书笔记（约原书 1/5 篇幅），**无许可证、仅供个人学习**；`mit6824-notes` 为个人实验记录（**无许可证**），与 MIT 课程官方材料版权分离。
- 各来源的许可证与署名见 [`SOURCES.md`](SOURCES.md) 与 [`licenses/`](licenses/)；使用（尤其是商用/再分发）前请遵守各自许可条款。
