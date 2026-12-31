# java_study · Java 后端开源学习资料库

本仓库从 GitHub 开源项目中系统化收集 **Java 后端** 学习资料（纯文字版），按主题分为 10 个目录：

> **Java 核心**（基础 / 集合 / IO / 并发 / JVM / 新特性）· **面试题与面经** · **计算机网络 / 操作系统 / Linux / Git** · **算法与数据结构** · **数据库**（MySQL / Redis / Elasticsearch / 分库分表）· **中间件**（RocketMQ / Kafka / RabbitMQ / Dubbo / Nacos / ZooKeeper / Netty / Seata / SkyWalking）· **Spring 生态与设计模式** · **分布式与系统设计** · **Docker / Kubernetes 与实战项目** · **学习路线 / 求职 / 开发工具**

- **只收文字**：Markdown / AsciiDoc / Java 源码文本，**不含任何视频、图片、PDF、压缩包等二进制文件**。
- **图片外链**：文档里的图片不落盘，已统一改写为指向原仓库固定 commit 的 `raw.githubusercontent.com` 链接（查看图片需联网）。
- **来源可追溯**：每个目录的 `SOURCES.md` 记录仓库地址、commit SHA、License、拷贝范围；许可证文本在该目录的 `licenses/` 下。
- **采集时间**：2026-12-31（各来源版本以 `SOURCES.md` 中的 commit 为准）。

## 目录导航

| 目录 | 主题 | 来源数 | 文件数 | Markdown | 文本大小 | 入口 |
|---|---|---:|---:|---:|---:|---|
| `docs/01-java` | Java 核心：基础、集合、IO、并发、JVM、新特性 | 7 | 644 | 637 | 10.8 MB | [README](docs/01-java/README.md) |
| `docs/02-interview` | 面试题、面经、八股文、大厂面试指北、面试题库 | 11 | 1,364 | 1,358 | 13.6 MB | [README](docs/02-interview/README.md) |
| `docs/03-cs-basics` | 计算机网络、操作系统、Linux、Git、Shell | 7 | 909 | 790 | 4.9 MB | [README](docs/03-cs-basics/README.md) |
| `docs/04-algorithms` | 算法与数据结构：教程、题解、Java 实现、高频题统计 | 9 | 3,429 | 1,091 | 19.2 MB | [README](docs/04-algorithms/README.md) |
| `docs/05-database` | MySQL、Redis、Elasticsearch、NoSQL、分库分表 | 7 | 1,247 | 889 | 6.9 MB | [README](docs/05-database/README.md) |
| `docs/06-middleware` | MQ、Dubbo、Nacos、ZooKeeper、Netty、Seata、SkyWalking、ShardingSphere | 16 | 2,719 | 2,682 | 20.7 MB | [README](docs/06-middleware/README.md) |
| `docs/07-spring` | Spring / Boot / Security / Cloud、MyBatis、Shiro、源码分析、设计模式 | 15 | 1,828 | 950 | 15.2 MB | [README](docs/07-spring/README.md) |
| `docs/08-distributed-system` | 分布式系统、高并发高可用、微服务、系统设计、架构 | 8 | 822 | 814 | 5.5 MB | [README](docs/08-distributed-system/README.md) |
| `docs/09-devops-practice` | Docker、Kubernetes、商城/脚手架实战项目文档 | 12 | 1,112 | 1,093 | 7.4 MB | [README](docs/09-devops-practice/README.md) |
| `docs/10-roadmap-career` | 学习路线、求职、简历、IDEA、Java 生态清单、书单 | 7 | 644 | 635 | 4.2 MB | [README](docs/10-roadmap-career/README.md) |
| **合计** | — | **99** | **14,718** | **10,939** | **108.3 MB** | [SOURCES.md](SOURCES.md) |

> “来源数”为来源目录数；同一仓库（如 JavaGuide、CS-Notes、shishan100/Java-Interview-Advanced）按主题拆分收进多个目录，去重后约 **93 个开源仓库**。文件数包含各目录的 `README.md`、`SOURCES.md` 与 `licenses/` 文件。

## 各模块速览

### 01 · Java 核心（7 个来源，644 个文件）
覆盖 Java 基础、面向对象、集合源码、泛型、反射、注解、异常、IO/NIO、Java 8~26 新特性、并发编程（JMM / CAS / AQS / 线程池 / 并发容器 / 虚拟线程）、JVM（内存区域、类加载、GC、字节码、JIT、调优与故障排查）。
主要来源：[Snailclimb/JavaGuide](docs/01-java/JavaGuide/docs/java/README.md)（`docs/java/` 80 篇）、[CyC2018/CS-Notes](docs/01-java/CS-Notes/README.md)（Java 8 篇）、[RedSpider1/concurrent](docs/01-java/concurrent/README.md)（《深入浅出 Java 多线程》）、[hollischuang/toBeTopJavaer](docs/01-java/toBeTopJavaer/docs/README.md)、[itwanger/toBeBetterJavaer](docs/01-java/toBeBetterJavaer/README.md)、[h2pl/Java-Tutorial](docs/01-java/Java-Tutorial/ReadMe.md)、[dunwu/javacore](docs/01-java/javacore/README.md)。
详见 [docs/01-java/README.md](docs/01-java/README.md)。

### 02 · 面试题 / 面经（11 个来源，1,364 个文件）
综合面经、大厂面试指北、按公司/技术点整理的题库、高并发/分布式/高可用进阶面试题。
主要来源：[forthespada/InterviewGuide（阿秀）](docs/02-interview/interviewguide-axiu/README.md)（680 篇）、[AobingJava/JavaFamily（敖丙）](docs/02-interview/javafamily/README.md)、[0voice/interview_internal_reference](docs/02-interview/interview-internal-reference/README.md)（按公司题库）、[shishan100/Java-Interview-Advanced](docs/02-interview/java-interview-advanced/README.md)（中华石杉）、[doocs/advanced-java](docs/02-interview/advanced-java/README.md)、[ZhongFuCheng3y/3y](docs/02-interview/3y-notes/README.md)、[NotFound9/interviewGuide（大厂面试指北）](docs/02-interview/interviewguide-notfound9/README.md)、[hello-java-maker/JavaInterview](docs/02-interview/hello-java-maker-javainterview/README.md)、[crossoverJie/Java-Interview](docs/02-interview/crossoverjie-java-interview/README.md)、[xbox1994/Java-Interview](docs/02-interview/java-interview-xbox1994/README.md)、[kdn251/interviews](docs/02-interview/interviews-kdn251/README.md)。
详见 [docs/02-interview/README.md](docs/02-interview/README.md)。

### 03 · 计算机基础（7 个来源，909 个文件）
计算机网络（TCP/IP、HTTP/HTTPS、DNS、Socket）、操作系统、Linux 命令与运维、Git、Shell 与命令行工具。
主要来源：CS-Notes 网络/操作系统/Linux/Git 专题、[wolverinn/Waking-Up](docs/03-cs-basics/Waking-Up/README.md)（基础面试问答）、[jaywcjlove/linux-command](docs/03-cs-basics/linux-command/README.md)（624 篇 Linux 命令手册）、[progit/progit2-zh](docs/03-cs-basics/progit2-zh/README.asc)（《Pro Git》中文）、[missing-semester-cn](docs/03-cs-basics/missing-semester-cn/README.md)（MIT Missing Semester 中文）、[dunwu/linux-tutorial](docs/03-cs-basics/linux-tutorial/README.md)、[SSHeRun/CS-Xmind-Note](docs/03-cs-basics/CS-Xmind-Note/README.md)（408 大纲）。
详见 [docs/03-cs-basics/README.md](docs/03-cs-basics/README.md)。

### 04 · 算法与数据结构（9 个来源，3,429 个文件）
算法教程、LeetCode 题解、Java 实现源码、大厂高频题统计、算法 Wiki。
主要来源：[labuladong/fucking-algorithm](docs/04-algorithms/fucking-algorithm/README.md)、[youngyangyang04/leetcode-master（代码随想录）](docs/04-algorithms/leetcode-master/README.md)、[krahets/hello-algo（Hello 算法）](docs/04-algorithms/hello-algo/README.md)、[TheAlgorithms/Java](docs/04-algorithms/TheAlgorithms-Java/README.md)（858 个 Java 实现）、[liweiwei1419/LeetCode-Solution-Well-Formed](docs/04-algorithms/LeetCode-Solution-Well-Formed/README.md)（1,382 个规范 Java 题解）、[OI-wiki/OI-wiki](docs/04-algorithms/OI-wiki/README.md)（463 篇）、[afatcoder/LeetcodeTop](docs/04-algorithms/LeetcodeTop/README.md)（高频题统计）、[wangzheng0822/algo](docs/04-algorithms/algo-wangzheng/README.md)、[doocs/leetcode 节选](docs/04-algorithms/doocs-leetcode/README.md)。
详见 [docs/04-algorithms/README.md](docs/04-algorithms/README.md)。

### 05 · 数据库（7 个来源，1,247 个文件）
MySQL（索引、事务、锁、日志、优化、面试）、Redis（数据结构、持久化、缓存问题、集群）、Elasticsearch、MongoDB、ShardingSphere 分库分表。
主要来源：JavaGuide `docs/database/`、CS-Notes 数据库专题、[redis/redis-doc](docs/05-database/redisdoc/README.md)（Redis 官方文档）、[elasticsearch-definitive-guide](docs/05-database/esguide/00_Getting_started.asciidoc)（《ES 权威指南》中文）、[dunwu/db-tutorial](docs/05-database/dbtutorial/README.md)（MySQL/Redis/ES/MongoDB/HBase/ShardingSphere/PG）、[apache/shardingsphere-doc](docs/05-database/shardingsphere-doc/document/current/cn/quick-start/shardingsphere-jdbc-quick-start.md)（分库分表官方中文文档）、[crisxuan/bestJavaer](docs/05-database/bestjavaer/archive-bestjavaer/mysql/mysql-basicall.md)（MySQL 专题）。
详见 [docs/05-database/README.md](docs/05-database/README.md)。

### 06 · 中间件（16 个来源，2,719 个文件）
消息队列（RocketMQ / Kafka / RabbitMQ）、RPC（Dubbo）、注册与配置中心（Nacos / ZooKeeper）、Netty、分布式事务（Seata）、可观测性（SkyWalking）、分库分表（ShardingSphere）、源码赏析。
主要来源：[RocketMQ 官方文档（中/英）](docs/06-middleware/rocketmq/docs/cn/README.md)、[Kafka 官方文档](docs/06-middleware/kafka-site/content/en/44/_index.md)、[RabbitMQ 官方文档](docs/06-middleware/rabbitmq-website/docs/index.md)、[Dubbo 中文文档](docs/06-middleware/dubbo-website/content/zh-cn/docs/Introduction.md)、[Nacos 中文文档](docs/06-middleware/nacos-website/src/content/docs/latest/zh-cn/what-is-nacos.md)、[ZooKeeper 文档](docs/06-middleware/zookeeper/zookeeper-website/docs/index.md)、[Netty 4 用户指南](docs/06-middleware/netty-4-user-guide/SUMMARY.md)、[Netty 源码笔记](docs/06-middleware/netty-study/README.md)、[Seata](docs/06-middleware/seata/README.md)、[SkyWalking](docs/06-middleware/skywalking/docs/README.md)、[ShardingSphere](docs/06-middleware/shardingsphere/docs/document/content/overview/_index.cn.md)、[doocs/source-code-hunter](docs/06-middleware/source-code-hunter/README.md)。
详见 [docs/06-middleware/README.md](docs/06-middleware/README.md)。

### 07 · Spring 生态与设计模式（15 个来源，1,828 个文件）
Spring Framework / Spring Boot / Spring Security 官方文档，Spring Cloud Alibaba，MyBatis，Shiro，Spring 源码阅读、Spring Boot 教程、设计模式。
主要来源：[xuchengsheng/spring-reading](docs/07-spring/spring-reading/README.md)（Spring 源码阅读 139 篇）、官方 [Spring Framework](docs/07-spring/spring-framework/framework-docs/modules/ROOT/pages/index.adoc) / [Spring Boot](docs/07-spring/spring-boot/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/index.adoc) / [Spring Security](docs/07-spring/spring-security/docs/modules/ROOT/pages/index.adoc) 参考文档（AsciiDoc）、[MyBatis 文档](docs/07-spring/mybatis-3/README.md)、[SpringBoot-Labs（芋道）](docs/07-spring/SpringBoot-Labs/README.md)、[spring-boot-demo](docs/07-spring/spring-boot-demo/README.md)、[Snailclimb/springboot-guide](docs/07-spring/springboot-guide/README.md)、[SpringAll](docs/07-spring/SpringAll/readme.md)、[SpringCloudLearning](docs/07-spring/SpringCloudLearning/README.md)、[iluwatar/java-design-patterns](docs/07-spring/java-design-patterns/README.md)（含中文）、[fuzhengwei/CodeGuide《重学 Java 设计模式》](docs/07-spring/CodeGuide/docs/md/develop/design-pattern/)。
详见 [docs/07-spring/README.md](docs/07-spring/README.md)。

### 08 · 分布式系统与系统设计（8 个来源，822 个文件）
分布式理论、高并发/高可用、微服务、系统设计入门与面试、架构。
主要来源：JavaGuide `docs/{distributed-system,system-design,high-availability,high-performance}`、CS-Notes 系统设计、[system-design-primer（中/英）](docs/08-distributed-system/system-design-primer/README.md)、[ByteByteGo system-design-101](docs/08-distributed-system/system-design-101/README.md)、[《凤凰架构》](docs/08-distributed-system/awesome-fenix/README.md)、[shishan100/Java-Interview-Advanced 分布式/高并发/高可用篇](docs/08-distributed-system/java-interview-advanced/README.md)、[checkcheckzz/system-design-interview](docs/08-distributed-system/system-design-interview/README.md)、[InterviewReady/system-design-resources](docs/08-distributed-system/system-design-resources/README.md)。分布式事务 Seata 文档见 [06-middleware/seata](docs/06-middleware/seata/README.md)。
详见 [docs/08-distributed-system/README.md](docs/08-distributed-system/README.md)。

### 09 · DevOps 与实战项目（12 个来源，1,112 个文件）
Docker、Kubernetes 中文教程与速查，商城/脚手架项目文档（mall、mall-learning、mall-swarm、litemall、newbee-mall、Springboot-Notebook 等）。
主要来源：[yeasy/docker_practice](docs/09-devops-practice/docker_practice/README.md)（《Docker 从入门到实践》）、[Kubernetes 指南（feiskyer）](docs/09-devops-practice/kubernetes-handbook/README.md)、[Kubernetes 手册（rootsongjc）](docs/09-devops-practice/kubernetes-handbook-rootsongjc/README.md)、[macrozheng/mall-learning](docs/09-devops-practice/mall-learning/README.md)、[litemall](docs/09-devops-practice/litemall/README.md)、[newbee-mall](docs/09-devops-practice/newbee-mall/README.md)、[chengxy-nds/Springboot-Notebook](docs/09-devops-practice/Springboot-Notebook/README.md)。
详见 [docs/09-devops-practice/README.md](docs/09-devops-practice/README.md)。

### 10 · 学习路线与求职（7 个来源，644 个文件）
CS 自学指南、Java 学习路线、全栈学习路线、求职面试手册、IDEA 教程、Java 生态清单、免费书单。
主要来源：[PKUFlyingPig/cs-self-learning](docs/10-roadmap-career/cs-self-learning/README.md)（《CS 自学指南》）、[Tyson0314/Java-learning](docs/10-roadmap-career/Java-learning/README.md)、[frank-lam/fullstack-tutorial](docs/10-roadmap-career/fullstack-tutorial/README.md)、[yangshun/tech-interview-handbook](docs/10-roadmap-career/tech-interview-handbook/README.md)、[judasn/IntelliJ-IDEA-Tutorial](docs/10-roadmap-career/IntelliJ-IDEA-Tutorial/README.md)、[akullpp/awesome-java](docs/10-roadmap-career/awesome-java/README.md)、[free-programming-books 中文书单](docs/10-roadmap-career/free-programming-books/README.md)。
详见 [docs/10-roadmap-career/README.md](docs/10-roadmap-career/README.md)。

## 推荐学习路线

1. **Java 基础打牢**：`01-java` → `03-cs-basics` → `05-database` → `06-middleware` → `07-spring` → `08-distributed-system` → `09-devops-practice`
2. **校招 / 社招面试冲刺**：`01-java` → `03-cs-basics` → `05-database` → `02-interview` → `04-algorithms`（先 `LeetcodeTop` 看高频题）→ `08-distributed-system`
3. **算法专项**：`04-algorithms` 内 `labuladong` / `代码随想录` / `Hello 算法` 入门 → `LeetCode-Solution-Well-Formed` / `doocs/leetcode` 查题解 → `TheAlgorithms/Java` 看实现 → `LeetcodeTop` 按公司刷
4. **架构进阶**：`08-distributed-system`（`system-design-primer`、`凤凰架构`）→ `06-middleware`（MQ / Dubbo / Netty 设计文档与源码）→ `07-spring`（`spring-reading` + 官方 reference）→ `09-devops-practice`（mall 系列实战）

各目录 `README.md` 还给出了更细的分类导航与阅读顺序。

## 使用说明

- **入口**：每个主题目录先看 `README.md`（按主题/来源分类导航），来源清单与 commit 见同目录 `SOURCES.md`，许可证见 `licenses/`。
- **图片**：文档内的图片统一改写为 `https://raw.githubusercontent.com/<owner>/<repo>/<commit>/<path>`，需要联网才能显示；部分原仓库本身已有失效图片路径，已在各目录 `SOURCES.md` 注明。
- **对原文的改动**：仅（1）把相对图片路径改写为固定 commit 的 raw 链接；（2）删除上游 0 字节占位文件、`.git`/`.github` 空目录与二进制文件；（3）遇到重复版本（如 `crossoverJie/Java-Interview` 的旧版 `MD/`）保留新版并去重。文档正文保持原样。
- **许可证与版权**：本仓库仅为个人学习整理，版权归各原作者所有。部分来源采用 **CC BY-NC-SA / CC BY-NC-ND**（署名-非商业性使用-相同方式共享/禁止演绎，如 CS-Notes、Pro Git 中文、Docker 从入门到实践、fullstack-tutorial、ByteByteGo system-design-101），部分仓库**未声明许可证**（如 JavaFamily、hello-java-maker/JavaInterview、0voice、labuladong、代码随想录、shishan100 等）；`shishan100/Java-Interview-Advanced` 的 README 明示版权归「狸猫技术窝」所有。**请勿商用或公开再分发，如需引用请回到原仓库并遵守其许可证**。详见 [SOURCES.md](SOURCES.md) 与各目录 `licenses/`。
- **采集方式**：9 个并行子代理按主题收集；统一使用 `git clone --depth 1 --filter=blob:none --sparse` 稀疏克隆并只检出文字文件（`.md` / `.adoc` / `.asciidoc` / `.asc` / `.txt` / 必要的 `.java`），不下载图片、视频、PDF 与前端资源；每个来源固定到具体 commit，可复现。

## 仓库统计

| 项目 | 数值 |
|---|---|
| 主题目录 | 10 |
| 来源目录 | 99（去重后约 93 个开源仓库） |
| 文件总数 | 14,718 |
| Markdown | 10,939 |
| Java 源码 | 2,327（`04-algorithms` 的算法实现与题解） |
| AsciiDoc（`.adoc` / `.asciidoc` / `.asc`） | 1,318 |
| 纯文本 / 许可证 / 其他文本 | 134 |
| 文本总大小 | 约 108.3 MB |
| 视频 / 图片 / PDF / 压缩包 / 二进制 | 0 |

完整来源清单见 [SOURCES.md](SOURCES.md)。
