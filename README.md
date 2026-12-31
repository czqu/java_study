# java_study · Java 后端开源学习资料库

本仓库把 GitHub 上高质量的开源 **Java 后端 / 后端相关** 学习资料系统化收集到本项目，按主题分为 **13 个目录**，覆盖：

> **Java 核心**（基础 / 集合 / IO / 并发 / JVM / 新特性）· **面试题与面经** · **计算机网络 / 操作系统 / Linux / Git** · **算法与数据结构** · **数据库**（MySQL / Redis / PostgreSQL / TiDB / Elasticsearch / 分库分表）· **中间件**（RocketMQ / Kafka / RabbitMQ / Pulsar / ActiveMQ / Dubbo / Nacos / Apollo / Sentinel / ZooKeeper / Netty / Seata / SkyWalking / Prometheus / OpenTelemetry / Istio / APISIX / gRPC 等）· **Spring 生态与设计模式** · **分布式与系统设计** · **Docker / Kubernetes 与实战项目** · **学习路线 / 求职 / 开发工具** · **大数据与数据工程**（Hadoop / Hive / Spark / Flink / ClickHouse / Doris / 数据集成）· **AI 后端**（Spring AI / Spring AI Alibaba / LangChain4j / MCP / RAG）· **工具链与工程化**（Maven / Gradle / JUnit / Mockito / Arthas / Hutool / EasyExcel）

- **文字 + 图片都在仓库里**：Markdown / AsciiDoc / Java 源码文本等 **31,935 个文字文件（约 248 MB）**；文档引用的图片已统一下载、压缩并集中存入 `docs/_assets/`（**约 22517 张、700.1 MB**），正文链接全部改为本地相对路径，离线也能看图。
- **不含视频**：没有 mp4/avi 等视频、音频、PDF 电子书、压缩包或可执行二进制；原文档中的动态徽章（shields.io 等）与上游已失效的 404 图片保留原外链。
- **来源可追溯**：每个目录的 `SOURCES.md` 记录仓库地址、commit SHA、License、拷贝范围；许可证文本在该目录的 `licenses/` 下；图片的原始 URL 见 `docs/_assets/manifest.tsv`。
- **采集时间**：2026-12-31 ~ 2027-01-01（第一批 10 个主题 + 第二批扩充 3 个新主题与大量新来源；各来源版本以 `SOURCES.md` 中的 commit 为准）。

## 目录导航

| 目录 | 主题 | 来源数 | 文字文件数 | 文本大小 | 入口 |
|---|---|---:|---:|---:|---|
| `docs/01-java` | Java 核心：基础、集合、IO、并发、JVM、新特性 | 10 | 727 | 11.8 MB | [README](docs/01-java/README.md) |
| `docs/02-interview` | 面试题、面经、八股文、大厂面试指北、面试题库 | 14 | 2,465 | 25.7 MB | [README](docs/02-interview/README.md) |
| `docs/03-cs-basics` | 计算机网络、操作系统、Linux、Git、Shell | 11 | 1,068 | 9.0 MB | [README](docs/03-cs-basics/README.md) |
| `docs/04-algorithms` | 算法与数据结构：教程、题解、Java 实现、高频题统计 | 14 | 7,251 | 30.1 MB | [README](docs/04-algorithms/README.md) |
| `docs/05-database` | MySQL、Redis、PostgreSQL、TiDB、Elasticsearch、NoSQL、分库分表 | 11 | 2,373 | 23.3 MB | [README](docs/05-database/README.md) |
| `docs/06-middleware` | MQ / RPC / 网关 / 注册配置 / 任务调度 / 分布式事务 / 可观测性 / Service Mesh | 32 | 5,309 | 40.1 MB | [README](docs/06-middleware/README.md) |
| `docs/07-spring` | Spring / Boot / Security / Cloud / Data / Batch / Kafka / AMQP、MyBatis、Hibernate、Shiro、Sa-Token、源码分析、设计模式 | 31 | 2,997 | 24.9 MB | [README](docs/07-spring/README.md) |
| `docs/08-distributed-system` | 分布式系统、高并发高可用、微服务、系统设计、架构、DDIA、MIT 6.824 | 13 | 867 | 6.3 MB | [README](docs/08-distributed-system/README.md) |
| `docs/09-devops-practice` | Docker、Kubernetes（含官方中文文档）、商城/脚手架/低代码实战项目 | 21 | 1,938 | 19.9 MB | [README](docs/09-devops-practice/README.md) |
| `docs/10-roadmap-career` | 学习路线、求职、简历、IDEA、Java 生态清单、书单 | 11 | 986 | 5.0 MB | [README](docs/10-roadmap-career/README.md) |
| `docs/11-bigdata` | 大数据与数据工程：Hadoop、Hive、Spark、Flink、ClickHouse、Doris、DataX、SeaTunnel | 10 | 3,921 | 34.1 MB | [README](docs/11-bigdata/README.md) |
| `docs/12-ai-backend` | AI 后端：Spring AI、Spring AI Alibaba、LangChain4j、MCP、RAG / LLM 应用 | 9 | 929 | 9.1 MB | [README](docs/12-ai-backend/README.md) |
| `docs/13-tools` | 工具链：Maven、Gradle、JUnit 5、Mockito、Arthas、Hutool、EasyExcel、IDEA | 11 | 1,104 | 8.7 MB | [README](docs/13-tools/README.md) |
| `docs/_assets` | 全库图片资源（内容哈希命名，WebP 压缩为主）+ `manifest.tsv` 原链接对照 | — | 22517 张图片 | 700.1 MB | [说明](docs/_assets/README.md) |
| **合计** | — | **198** | **31,935** | **248.0 MB** | [SOURCES.md](SOURCES.md) |

> “来源数”为来源目录数；部分仓库（如 JavaGuide、CS-Notes、doocs/advanced-java、shishan100/Java-Interview-Advanced、spring-boot-demo、IntelliJ-IDEA-Tutorial）按主题拆分收进多个目录，同一仓库不同目录内容不同、不重复。文件数包含各目录的 `README.md`、`SOURCES.md`、`licenses/` 文件。

## 各模块速览

### 01 · Java 核心（10 个来源，727 个文件）
覆盖 Java 基础、集合源码、泛型、反射、注解、异常、IO/NIO、Java 8~26 新特性、并发编程（JMM / CAS / AQS / 线程池 / 并发容器 / 虚拟线程）、JVM（内存区域、类加载、GC、字节码、JIT、调优与故障排查）。
主要来源：[JavaGuide](docs/01-java/JavaGuide/docs/java/README.md)、[CS-Notes](docs/01-java/CS-Notes/README.md)、[RedSpider1/concurrent](docs/01-java/concurrent/README.md)（《深入浅出 Java 多线程》）、[hollischuang/toBeTopJavaer](docs/01-java/toBeTopJavaer/docs/README.md)、[itwanger/toBeBetterJavaer](docs/01-java/toBeBetterJavaer/README.md)、[h2pl/Java-Tutorial](docs/01-java/Java-Tutorial/ReadMe.md)、[dunwu/javacore](docs/01-java/javacore/README.md)；第二批新增：[cunyu1943/JavaPark](docs/01-java/JavaPark/README.md)、[crossoverJie/JCSprout](docs/01-java/JCSprout/README.md)、[doocs/jvm](docs/01-java/doocs-jvm/README.md)。详见 [01-java/README.md](docs/01-java/README.md)。

### 02 · 面试题 / 面经（14 个来源，2,465 个文件）
综合面经、大厂面试指北、按公司/技术点整理的题库、高并发/分布式/高可用进阶面试题、英文后端面试题。
主要来源：[阿秀 InterviewGuide](docs/02-interview/interviewguide-axiu/README.md)（680 篇）、[敖丙 JavaFamily](docs/02-interview/javafamily/README.md)、[0voice 按公司题库](docs/02-interview/interview-internal-reference/README.md)、[中华石杉 Java-Interview-Advanced](docs/02-interview/java-interview-advanced/README.md)、[doocs/advanced-java](docs/02-interview/advanced-java/README.md)、[3y 笔记](docs/02-interview/3y-notes/README.md)、[大厂面试指北 NotFound9](docs/02-interview/interviewguide-notfound9/README.md)、[hello-java-maker/JavaInterview](docs/02-interview/hello-java-maker-javainterview/README.md)、[crossoverJie/Java-Interview](docs/02-interview/crossoverjie-java-interview/README.md)、[xbox1994/Java-Interview](docs/02-interview/java-interview-xbox1994/README.md)、[kdn251/interviews](docs/02-interview/interviews-kdn251/README.md)；第二批新增：[java-eight-part](docs/02-interview/java-eight-part/README.md)（Java 八股文）、[javaup](docs/02-interview/javaup/README.md)（1,057 篇，含 AI 大模型/RAG 面试）、[Back-End-Developer-Interview-Questions](docs/02-interview/back-end-interview-questions/README.md)（英文后端面试题）。详见 [02-interview/README.md](docs/02-interview/README.md)。

### 03 · 计算机基础（11 个来源，1,068 个文件）
计算机网络（TCP/IP、HTTP/HTTPS、DNS、Socket）、操作系统、Linux 命令与运维、Git、Shell 与命令行工具。
主要来源：CS-Notes 网络/操作系统/Linux/Git 专题、[wolverinn/Waking-Up](docs/03-cs-basics/Waking-Up/README.md)、[linux-command](docs/03-cs-basics/linux-command/README.md)（624 篇 Linux 命令手册）、[Pro Git 中文](docs/03-cs-basics/progit2-zh/README.asc)、[MIT Missing Semester 中文](docs/03-cs-basics/missing-semester-cn/README.md)、[dunwu/linux-tutorial](docs/03-cs-basics/linux-tutorial/README.md)、[408 思维导图大纲](docs/03-cs-basics/CS-Xmind-Note/README.md)；第二批新增：[小林 x 图解计算机基础（CS-Base 镜像）](docs/03-cs-basics/CS-Base/README.md)（图解网络/操作系统）、[《快乐的 Linux 命令行》TLCL](docs/03-cs-basics/TLCL/README.md)、[TCP/IP 网络编程笔记](docs/03-cs-basics/TCP-IP-NetworkNote/README.md)、[huihut/interview](docs/03-cs-basics/huihut-interview/README.md)（C/C++ 后端基础面试知识，含网络/OS/数据库/算法）。详见 [03-cs-basics/README.md](docs/03-cs-basics/README.md)。

### 04 · 算法与数据结构（14 个来源，7,251 个文件）
算法教程、LeetCode 题解、Java 实现源码、大厂高频题统计、算法 Wiki 与模板。
主要来源：[labuladong/fucking-algorithm](docs/04-algorithms/fucking-algorithm/README.md)、[代码随想录 leetcode-master](docs/04-algorithms/leetcode-master/README.md)、[Hello 算法](docs/04-algorithms/hello-algo/README.md)、[TheAlgorithms/Java](docs/04-algorithms/TheAlgorithms-Java/README.md)（858 个 Java 实现）、[liweiwei1419 规范 Java 题解](docs/04-algorithms/LeetCode-Solution-Well-Formed/README.md)（1,382 个）、[OI-wiki](docs/04-algorithms/OI-wiki/README.md)（463 篇）、[LeetcodeTop](docs/04-algorithms/LeetcodeTop/README.md)（高频题统计）、[wangzheng0822/algo](docs/04-algorithms/algo-wangzheng/README.md)、[doocs/leetcode 节选](docs/04-algorithms/doocs-leetcode/README.md)；第二批新增：[algorithm-pattern（算法模板）](docs/04-algorithms/algorithm-pattern/README.md)、[halfrost/LeetCode-Go](docs/04-algorithms/LeetCode-Go/README.md)（788 篇题解）、[azl397985856/leetcode](docs/04-algorithms/azl-leetcode/README.md)（541 篇）、[fishercoder1534/Leetcode](docs/04-algorithms/fishercoder/README.md)（1,952 个 Java 题解）、[gouthampradhan/leetcode](docs/04-algorithms/gouthampradhan-leetcode/README.md)（459 个 Java 题解）。详见 [04-algorithms/README.md](docs/04-algorithms/README.md)。

### 05 · 数据库（11 个来源，2,373 个文件）
MySQL（索引、事务、锁、日志、优化、面试）、Redis（数据结构、持久化、缓存问题、集群、源码/原理）、PostgreSQL、TiDB、Elasticsearch、MongoDB、HBase、ShardingSphere 分库分表。
主要来源：JavaGuide `docs/database/`、CS-Notes 数据库专题、[Redis 官方文档](docs/05-database/redisdoc/README.md)、[《Elasticsearch 权威指南》中文](docs/05-database/esguide/00_Getting_started.asciidoc)、[dunwu/db-tutorial](docs/05-database/dbtutorial/README.md)、[ShardingSphere 官方中文文档](docs/05-database/shardingsphere-doc/document/current/cn/quick-start/shardingsphere-jdbc-quick-start.md)、[MySQL 专题 bestJavaer](docs/05-database/bestjavaer/archive-bestjavaer/mysql/mysql-basicall.md)；第二批新增：[TiDB 中文文档](docs/05-database/tidb-doc/README.md)（1,034 篇）、[PostgreSQL 18 中文手册核心](docs/05-database/pgdoc/README.md)、[《Redis 设计与实现》原稿](docs/05-database/redisbook/README.rst)、[doocs/advanced-java 高并发数据库/缓存专题](docs/05-database/advanced-java/docs/high-concurrency/README.md)。详见 [05-database/README.md](docs/05-database/README.md)。

### 06 · 中间件（32 个来源，5,309 个文件）
消息队列（RocketMQ / Kafka / RabbitMQ / Pulsar / ActiveMQ）、RPC（Dubbo / gRPC）、注册与配置中心（Nacos / Apollo / ZooKeeper）、限流熔断（Sentinel）、API 网关（APISIX / ShenYu / Spring Cloud Gateway）、任务调度（XXL-JOB / PowerJob）、数据同步（Canal）、分布式事务（Seata / Hmily）、网络框架（Netty）、Service Mesh（Istio）、可观测性（SkyWalking / Prometheus / OpenTelemetry）、分库分表（ShardingSphere）、Nginx、源码赏析。
主要来源：[RocketMQ 官方文档](docs/06-middleware/rocketmq/docs/cn/README.md)、[Kafka 官方文档](docs/06-middleware/kafka-site/content/en/44/_index.md)、[RabbitMQ 官方文档](docs/06-middleware/rabbitmq-website/docs/index.md)、[Dubbo 中文文档](docs/06-middleware/dubbo-website/content/zh-cn/docs/Introduction.md)、[Nacos 中文文档](docs/06-middleware/nacos-website/src/content/docs/latest/zh-cn/what-is-nacos.md)、[ZooKeeper](docs/06-middleware/zookeeper/zookeeper-website/docs/index.md)、[Netty 4 用户指南](docs/06-middleware/netty-4-user-guide/SUMMARY.md)、[Netty 源码笔记](docs/06-middleware/netty-study/README.md)、[source-code-hunter](docs/06-middleware/source-code-hunter/README.md)；第二批新增：Sentinel / Apollo / XXL-JOB / PowerJob / Canal / Hmily（含官方 Wiki）、APISIX、ShenYu、Nginx 教程、Pulsar、ActiveMQ（Classic + Artemis）、Istio 中文文档、Prometheus、OpenTelemetry 中文文档、gRPC。详见 [06-middleware/README.md](docs/06-middleware/README.md)。

### 07 · Spring 生态与设计模式（31 个来源，2,997 个文件）
Spring Framework / Boot / Security / Cloud / Cloud Alibaba / Gateway / Netflix / Data（Commons、JPA、Redis）/ Batch / AMQP / Kafka / Session / Modulith / GraphQL 官方文档；Spring 源码阅读、Spring Boot 教程；MyBatis、MyBatis-Plus、Hibernate ORM、Shiro、Sa-Token；设计模式。
主要来源：[xuchengsheng/spring-reading](docs/07-spring/spring-reading/README.md)（139 篇）、[Spring Framework](docs/07-spring/spring-framework/framework-docs/modules/ROOT/pages/index.adoc)、[Spring Boot](docs/07-spring/spring-boot/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/index.adoc)、[Spring Security](docs/07-spring/spring-security/docs/modules/ROOT/pages/index.adoc)、[MyBatis](docs/07-spring/mybatis-3/README.md)、[SpringBoot-Labs](docs/07-spring/SpringBoot-Labs/README.md)、[spring-boot-demo](docs/07-spring/spring-boot-demo/README.md)、[springboot-guide](docs/07-spring/springboot-guide/README.md)、[java-design-patterns](docs/07-spring/java-design-patterns/README.md)、[CodeGuide《重学 Java 设计模式》](docs/07-spring/CodeGuide/docs/md/develop/design-pattern/)；第二批新增：dunwu/spring-tutorial、MyBatis-Plus 官方文档、Spring Cloud Alibaba Wiki、Spring Cloud Gateway、Spring Cloud Netflix、Spring Data Commons/JPA/Redis、Spring Batch、Spring AMQP、Spring Kafka、Spring Session、Spring Modulith、Spring GraphQL、Hibernate ORM、Sa-Token。详见 [07-spring/README.md](docs/07-spring/README.md)。

### 08 · 分布式系统与系统设计（13 个来源，867 个文件）
分布式理论、高并发/高可用、微服务、系统设计入门与面试、架构、DDIA、MIT 6.824。
主要来源：JavaGuide `docs/{distributed-system,system-design,high-availability,high-performance}`、CS-Notes 系统设计、[system-design-primer（中/英）](docs/08-distributed-system/system-design-primer/README.md)、[ByteByteGo system-design-101](docs/08-distributed-system/system-design-101/README.md)、[《凤凰架构》](docs/08-distributed-system/awesome-fenix/README.md)、[shishan100 分布式/高并发/高可用篇](docs/08-distributed-system/java-interview-advanced/README.md)、[checkcheckzz/system-design-interview](docs/08-distributed-system/system-design-interview/README.md)、[InterviewReady 系统设计资源](docs/08-distributed-system/system-design-resources/README.md)；第二批新增：[awesome-scalability](docs/08-distributed-system/awesome-scalability/README.md)、[Alibaba COLA（整洁架构/DDD）](docs/08-distributed-system/cola/README.md)、[awesome-microservices](docs/08-distributed-system/awesome-microservices/README.md)、[DDIA 读书笔记](docs/08-distributed-system/ddia-notes/README.md)、[MIT 6.824 实验笔记](docs/08-distributed-system/mit6824-notes/README.md)。分布式事务 Seata 文档见 [06-middleware/seata](docs/06-middleware/seata/README.md)。详见 [08-distributed-system/README.md](docs/08-distributed-system/README.md)。

### 09 · DevOps 与实战项目（21 个来源，1,938 个文件）
Docker、Kubernetes（两本中文指南 + 官方中文文档）、商城/脚手架/微服务/低代码项目文档（mall 系列、litemall、newbee-mall、mall4j 等 + ruoyi-vue-pro、yudao-cloud、JeecgBoot、pig、eladmin、halo、miaosha、Springboot-Notebook、spring-boot-demo）。
主要来源：[Docker 从入门到实践](docs/09-devops-practice/docker_practice/README.md)、[Kubernetes 指南（feiskyer）](docs/09-devops-practice/kubernetes-handbook/README.md)、[Kubernetes 手册（rootsongjc）](docs/09-devops-practice/kubernetes-handbook-rootsongjc/README.md)、[Kubernetes 官方中文文档](docs/09-devops-practice/kubernetes-website/_index.md)、[mall-learning](docs/09-devops-practice/mall-learning/README.md)、[litemall](docs/09-devops-practice/litemall/README.md)、[newbee-mall](docs/09-devops-practice/newbee-mall/README.md)、[Springboot-Notebook](docs/09-devops-practice/Springboot-Notebook/README.md)、[ruoyi-vue-pro](docs/09-devops-practice/ruoyi-vue-pro/README.md)、[yudao-cloud](docs/09-devops-practice/yudao-cloud/README.md)、[JeecgBoot](docs/09-devops-practice/JeecgBoot/README.md)、[miaosha](docs/09-devops-practice/miaosha/README.md)。详见 [09-devops-practice/README.md](docs/09-devops-practice/README.md)。

### 10 · 学习路线与求职（11 个来源，986 个文件）
CS 自学指南、Java 学习路线、全栈学习路线、开发者路线图（backend/java/spring-boot）、求职面试手册、简历模板、反向面试、IDEA 教程、Java 生态清单、免费书单。
主要来源：[CS 自学指南](docs/10-roadmap-career/cs-self-learning/README.md)、[Java-learning](docs/10-roadmap-career/Java-learning/README.md)、[fullstack-tutorial](docs/10-roadmap-career/fullstack-tutorial/README.md)、[tech-interview-handbook](docs/10-roadmap-career/tech-interview-handbook/README.md)、[IntelliJ-IDEA-Tutorial](docs/10-roadmap-career/IntelliJ-IDEA-Tutorial/README.md)、[awesome-java](docs/10-roadmap-career/awesome-java/README.md)、[free-programming-books](docs/10-roadmap-career/free-programming-books/README.md)；第二批新增：[developer-roadmap（backend/java/spring-boot 路线图文字）](docs/10-roadmap-career/developer-roadmap/readme.md)、[coding-interview-university](docs/10-roadmap-career/coding-interview-university/README.md)、[reverse-interview-zh](docs/10-roadmap-career/reverse-interview-zh/README.md)、[ResumeSample 简历模板](docs/10-roadmap-career/resume-sample/README.md)。详见 [10-roadmap-career/README.md](docs/10-roadmap-career/README.md)。

### 11 · 大数据与数据工程（10 个来源，3,921 个文件）
Hadoop / Hive / Spark / Flink / HBase / Kafka / ClickHouse / Doris / SeaTunnel / DataX、大数据笔记、Spark 源码剖析、大数据面试。
主要来源：[heibaiying/BigData-Notes](docs/11-bigdata/BigData-Notes/README.md)、[God-Of-BigData](docs/11-bigdata/God-Of-BigData/README.md)、[Flink 官方中文文档](docs/11-bigdata/flink-docs/content.zh/docs/getting-started/_index.md)、[Spark 官方文档](docs/11-bigdata/spark-docs/README.md)、[ClickHouse 中文文档](docs/11-bigdata/clickhouse-docs/zh/get-started/README.md)、[Doris 中文文档](docs/11-bigdata/doris-docs/current/getting-started/what-is-apache-doris.md)、[DataX](docs/11-bigdata/DataX/README.md)、[SeaTunnel 中文文档](docs/11-bigdata/seatunnel-docs/README.md)、[CoolplaySpark 源码解析](docs/11-bigdata/CoolplaySpark/README.md)、[SparkInternals](docs/11-bigdata/SparkInternals/readme.md)。详见 [11-bigdata/README.md](docs/11-bigdata/README.md)。

### 12 · AI 后端（9 个来源，929 个文件）
Spring AI 官方文档、Spring AI Alibaba 中文文档站、LangChain4j、MCP Java SDK、中文实战教程、LLM 应用开发（RAG / 向量库 / Agent / Prompt）。
主要来源：[Spring AI 官方文档](docs/12-ai-backend/spring-ai/README.md)（217 篇 adoc）、[Spring AI Alibaba 官网中文文档](docs/12-ai-backend/spring-ai-alibaba-website/README.md)、[Spring AI Alibaba](docs/12-ai-backend/spring-ai-alibaba/README.md)、[LangChain4j 文档](docs/12-ai-backend/langchain4j/README.md)、[MCP Java SDK](docs/12-ai-backend/mcp-java-sdk/README.md)、[spring-ai-demo 实战](docs/12-ai-backend/spring-ai-demo/README.md)、[spring-ai-zh-tutorial](docs/12-ai-backend/spring-ai-zh-tutorial/README.md)、[llm-universe](docs/12-ai-backend/llm-universe/README.md)。详见 [12-ai-backend/README.md](docs/12-ai-backend/README.md)。

### 13 · 工具链与工程化（11 个来源，1,104 个文件）
Maven、Gradle、JUnit 5、Mockito、Arthas（Java 线上诊断）、Hutool、EasyExcel、IntelliJ IDEA。
主要来源：[Maven 官方文档](docs/13-tools/maven-site/guides/getting-started/maven-in-five-minutes.md)、[Gradle 用户手册](docs/13-tools/gradle/userguide/userguide_single.adoc)、[JUnit 5 用户指南](docs/13-tools/junit5/README.md)、[Mockito](docs/13-tools/mockito/README.md)、[Arthas 官方文档](docs/13-tools/arthas/README.md)、[Hutool](docs/13-tools/hutool/README.md)、[EasyExcel](docs/13-tools/easyexcel/README.md)、[IntelliJ IDEA 中文教程](docs/13-tools/IntelliJ-IDEA-Tutorial/README.md)。详见 [13-tools/README.md](docs/13-tools/README.md)。

## 图片资源（docs/_assets）

- 所有文档中的图片（含原本已改写为 raw 链接的图片、以及原文中的外链图床图片）均已下载到 `docs/_assets/`，按内容 SHA-256 去重、以内容哈希命名；正文中的图片链接已从网络地址改写为相对路径（如 `../../../_assets/xxxx.webp`），**离线打开即可看图**。
- 为控制仓库体积：常规位图（PNG/JPG/WebP/BMP）统一转为 **WebP**（最大宽度 1600px、质量 75；若转换后更大则保留原图），动图 GIF 转为动画 WebP / 保留原图，SVG 保留矢量原文件。
- 仅保留一个全局图片目录（约 22517 张，700.1 MB）；`docs/_assets/manifest.tsv` 记录了“图片文件 → 原始 URL”的对应关系（便于核对来源与许可证）。
- 未能入库的图片：上游仓库本身 404 / 403 / 防盗链 / 非图片响应的链接（约 3743 个 URL），以及 shields.io 等动态徽章（757 个），正文中保留原外链。若个别图片无法显示，多属上游原图已失效。

## 推荐学习路线

1. **Java 基础打牢**：`01-java` → `03-cs-basics` → `05-database` → `06-middleware` → `07-spring` → `08-distributed-system` → `09-devops-practice` → `13-tools`
2. **校招 / 社招面试冲刺**：`01-java` → `03-cs-basics` → `05-database` → `02-interview` → `04-algorithms`（先看 `LeetcodeTop` 高频题）→ `08-distributed-system`
3. **算法专项**：`04-algorithms` 内 `labuladong` / `代码随想录` / `Hello 算法` / `algorithm-pattern` 入门 → `LeetCode-Go` / `LeetCode-Solution-Well-Formed` / `fishercoder` 查题解 → `TheAlgorithms/Java` 看实现 → `LeetcodeTop` 按公司刷
4. **架构进阶**：`08-distributed-system`（`system-design-primer`、`凤凰架构`、`DDIA`）→ `06-middleware`（MQ / Dubbo / Netty / 网关 / 调度 / 可观测性）→ `07-spring`（`spring-reading` + 官方 reference）→ `09-devops-practice`（mall 系列 / ruoyi / yudao 实战）
5. **大数据方向**：`11-bigdata`（Flink / Spark / ClickHouse / Doris / DataX / SeaTunnel）→ `06-middleware`（Kafka / Pulsar）→ `05-database`
6. **AI 后端方向**：`12-ai-backend`（Spring AI / Spring AI Alibaba / LangChain4j / MCP）→ `07-spring` → `06-middleware` → `08-distributed-system`

各目录 `README.md` 还给出了更细的分类导航与阅读顺序。

## 使用说明

- **入口**：每个主题目录先看 `README.md`（按主题/来源分类导航），来源清单与 commit 见同目录 `SOURCES.md`，许可证见 `licenses/`。
- **图片**：本地相对路径（见 `docs/_assets/`）；`manifest.tsv` 可查原图 URL。
- **对原文的改动**：仅（1）把相对图片路径改写为 raw 链接（第一批）；（2）第二批将图片下载压缩到 `docs/_assets/` 并把链接改为本地相对路径；（3）删除上游 0 字节占位文件、空 `.git`/`.github` 目录与二进制文件；（4）重复版本去重。文档正文保持原样。
- **许可证与版权**：本仓库仅为个人学习整理，版权归各原作者所有。部分来源采用 **CC BY-NC-SA / CC BY-NC-ND**（禁止商用/演绎，如 CS-Notes、Pro Git 中文、Docker 从入门到实践、fullstack-tutorial、ByteByteGo system-design-101、huihut/interview 等）；部分仓库**未声明许可证**（如 JavaFamily、hello-java-maker/JavaInterview、0voice、labuladong、代码随想录、shishan100、redisbook 等）；`developer-roadmap` 为非开源自定义许可（仅个人使用，禁止再分发其内容）；`xxl-job`、`halo`、`IntelliJ-IDEA-Tutorial` 等为 GPL 许可；`COLA` 为 LGPL-2.1。**请勿商用或公开再分发，如需引用请回到原仓库并遵守其许可证**。详见 [SOURCES.md](SOURCES.md) 与各目录 `licenses/`。
- **采集方式**：两批共 14 个并行子代理按主题收集；统一使用 `git clone --depth 1 --filter=blob:none --sparse` 稀疏克隆并只检出文字文件，每个来源固定到具体 commit；图片由专门的下载/压缩/改写脚本处理（`docs/_assets/manifest.tsv` 可核对）。

## 仓库统计

| 项目 | 数值 |
|---|---|
| 主题目录 | 13 |
| 来源目录 | 198（部分仓库按主题拆分收录） |
| 文字文件总数 | 31,935 |
| Markdown | 24,037 |
| Java 源码 | 4,738（算法实现/题解与示例） |
| AsciiDoc（`.adoc` / `.asciidoc` / `.asc`） | 2,769 |
| 其他文字（SGML / RST / MDX / TXT / 许可证等） | 391 |
| 文本总大小 | 约 248.0 MB |
| 图片文件（`docs/_assets/`） | 22517（700.1 MB；以 WebP 为主） |
| 视频 / 音频 / PDF / 压缩包 / 可执行二进制 | 0 |

完整来源清单见 [SOURCES.md](SOURCES.md)。
