# 来源总索引（SOURCES）

本仓库共 10 个主题目录、**99 个来源目录**，去重后约 **93 个 GitHub 开源仓库**（`Snailclimb/JavaGuide`、`CyC2018/CS-Notes`、`shishan100/Java-Interview-Advanced` 按主题拆分收进了多个目录，内容不重复）。每个来源的**完整 commit SHA、许可证、拷贝范围、文件数、大小、裁剪与去重说明**见各目录自己的 `SOURCES.md`：

| 目录 | 来源数 | 文件数 | 文本大小 | 详细来源清单 |
|---|---:|---:|---:|---|
| `docs/01-java` | 7 | 644 | 10.8 MB | [docs/01-java/SOURCES.md](docs/01-java/SOURCES.md) |
| `docs/02-interview` | 11 | 1,364 | 13.6 MB | [docs/02-interview/SOURCES.md](docs/02-interview/SOURCES.md) |
| `docs/03-cs-basics` | 7 | 909 | 4.9 MB | [docs/03-cs-basics/SOURCES.md](docs/03-cs-basics/SOURCES.md) |
| `docs/04-algorithms` | 9 | 3,429 | 19.2 MB | [docs/04-algorithms/SOURCES.md](docs/04-algorithms/SOURCES.md) |
| `docs/05-database` | 7 | 1,247 | 6.9 MB | [docs/05-database/SOURCES.md](docs/05-database/SOURCES.md) |
| `docs/06-middleware` | 16 | 2,719 | 20.7 MB | [docs/06-middleware/SOURCES.md](docs/06-middleware/SOURCES.md) |
| `docs/07-spring` | 15 | 1,828 | 15.2 MB | [docs/07-spring/SOURCES.md](docs/07-spring/SOURCES.md) |
| `docs/08-distributed-system` | 8 | 822 | 5.5 MB | [docs/08-distributed-system/SOURCES.md](docs/08-distributed-system/SOURCES.md) |
| `docs/09-devops-practice` | 12 | 1,112 | 7.4 MB | [docs/09-devops-practice/SOURCES.md](docs/09-devops-practice/SOURCES.md) |
| `docs/10-roadmap-career` | 7 | 644 | 4.2 MB | [docs/10-roadmap-career/SOURCES.md](docs/10-roadmap-career/SOURCES.md) |
| **合计** | **99** | **14,718** | **108.3 MB** | — |

> 采集时间：2026-12-31。全部来源以 `git clone --depth 1 --filter=blob:none --sparse` 稀疏克隆默认分支后只检出文字文件；commit 以各目录 `SOURCES.md` 为准。

## 一、已收录来源（按主题）

### 01-java（7）
- [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide) — `docs/java/` 下 Java 基础、集合、并发、JVM、IO、新特性（80 篇）
- [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) — Java 基础、容器、并发、JVM（8 篇）
- [RedSpider1/concurrent](https://github.com/RedSpider1/concurrent) — 《深入浅出 Java 多线程》21 篇
- [h2pl/Java-Tutorial](https://github.com/h2pl/Java-Tutorial) — `docs/Java/` 基础、集合、并发、JVM、NIO、设计模式
- [hollischuang/toBeTopJavaer](https://github.com/hollischuang/toBeTopJavaer) — Java 基础、并发、JVM、设计模式
- [itwanger/toBeBetterJavaer](https://github.com/itwanger/toBeBetterJavaer) — 《Java 程序员进阶之路》Java 核心 14 个目录
- [dunwu/javacore](https://github.com/dunwu/javacore) — Java 基础、容器、IO、并发、JVM 与面试

### 02-interview（11）
- [AobingJava/JavaFamily](https://github.com/AobingJava/JavaFamily) — 敖丙 JavaFamily 系列
- [crossoverJie/Java-Interview](https://github.com/crossoverJie/Java-Interview) — Java Core Sprout 专题
- [hello-java-maker/JavaInterview](https://github.com/hello-java-maker/JavaInterview) — 基础面试题、公司面经
- [NotFound9/interviewGuide](https://github.com/NotFound9/interviewGuide) — 《大厂面试指北》
- [forthespada/InterviewGuide](https://github.com/forthespada/InterviewGuide) — 阿秀 InterviewGuide（680 篇）
- [0voice/interview_internal_reference](https://github.com/0voice/interview_internal_reference) — 按公司/专题整理的内推面试题
- [shishan100/Java-Interview-Advanced](https://github.com/shishan100/Java-Interview-Advanced) — 中华石杉进阶面试笔记
- [doocs/advanced-java](https://github.com/doocs/advanced-java) — 高并发/分布式/高可用/微服务/海量数据进阶
- [ZhongFuCheng3y/3y](https://github.com/ZhongFuCheng3y/3y) — 3y 学习/面试笔记
- [kdn251/interviews](https://github.com/kdn251/interviews) — 英文/中文面试准备 README
- [xbox1994/Java-Interview](https://github.com/xbox1994/Java-Interview) — 按知识点整理的面试速查

### 03-cs-basics（7）
- [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) — 计算机网络、操作系统、HTTP/Socket、Linux、Git
- [wolverinn/Waking-Up](https://github.com/wolverinn/Waking-Up) — 计算机基础面试问答（网络/OS/DB/Git）
- [SSHeRun/CS-Xmind-Note](https://github.com/SSHeRun/CS-Xmind-Note) — 408 思维导图配套文字大纲（网络/OS）
- [jaywcjlove/linux-command](https://github.com/jaywcjlove/linux-command) — Linux 命令手册 624 篇
- [progit/progit2-zh](https://github.com/progit/progit2-zh) — 《Pro Git》中文（AsciiDoc）
- [missing-semester-cn/missing-semester-cn.github.io](https://github.com/missing-semester-cn/missing-semester-cn.github.io) — MIT Missing Semester 中文版
- [dunwu/linux-tutorial](https://github.com/dunwu/linux-tutorial) — Linux 教程（命令、运维、Docker/K8s 入门）

### 04-algorithms（9）
- [labuladong/fucking-algorithm](https://github.com/labuladong/fucking-algorithm) — labuladong 算法笔记
- [youngyangyang04/leetcode-master](https://github.com/youngyangyang04/leetcode-master) — 代码随想录
- [krahets/hello-algo](https://github.com/krahets/hello-algo) — 《Hello 算法》文档 + Java 代码
- [TheAlgorithms/Java](https://github.com/TheAlgorithms/Java) — 858 个 Java 算法实现
- [wangzheng0822/algo](https://github.com/wangzheng0822/algo) — 《数据结构与算法之美》笔记
- [afatcoder/LeetcodeTop](https://github.com/afatcoder/LeetcodeTop) — 各大厂高频题统计
- [OI-wiki/OI-wiki](https://github.com/OI-wiki/OI-wiki) — OI Wiki 中文算法百科（463 篇）
- [doocs/leetcode](https://github.com/doocs/leetcode) — 轻量节选（教程/题单索引/样例，整仓未镜像）
- [liweiwei1419/LeetCode-Solution-Well-Formed](https://github.com/liweiwei1419/LeetCode-Solution-Well-Formed) — 1,382 个规范 Java 题解

### 05-database（7）
- [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide) — `docs/database/`（MySQL/Redis/ES/MongoDB/SQL/NoSQL）
- [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) — 数据库系统、MySQL、Redis、ES、SQL
- [redis/redis-doc](https://github.com/redis/redis-doc) — Redis 官方文档（英文）
- [elasticsearch-cn/elasticsearch-definitive-guide](https://github.com/elasticsearch-cn/elasticsearch-definitive-guide) — 《Elasticsearch 权威指南》中文（AsciiDoc）
- [dunwu/db-tutorial](https://github.com/dunwu/db-tutorial) — MySQL/Redis/ES/MongoDB/HBase/ShardingSphere/PostgreSQL
- [crisxuan/bestJavaer](https://github.com/crisxuan/bestJavaer) — MySQL 基础/进阶/优化/面试
- [apache/shardingsphere-doc](https://github.com/apache/shardingsphere-doc) — ShardingSphere 官方中文文档（分片/读写分离/加密/事务/Proxy）

### 06-middleware（16）
- [apache/rocketmq](https://github.com/apache/rocketmq) — RocketMQ 官方设计/架构/运维文档（中/英）
- [apache/rocketmq-site](https://github.com/apache/rocketmq-site) — RocketMQ 5.x 官网文档
- [apache/kafka-site](https://github.com/apache/kafka-site) — Kafka 官方文档（设计/协议/实现/运维/Streams）
- [rabbitmq/rabbitmq-website](https://github.com/rabbitmq/rabbitmq-website) — RabbitMQ 官方文档与教程
- [apache/dubbo-website](https://github.com/apache/dubbo-website) — Dubbo 官方中文文档（3.x / 2.7 / 多语言 SDK）
- [netty/netty](https://github.com/netty/netty) — Netty 仓库 README
- [waylau/netty-4-user-guide](https://github.com/waylau/netty-4-user-guide) — 《Netty 4.x 用户指南》中文
- [huang054/netty-study](https://github.com/huang054/netty-study) — Netty 4.1 源码学习笔记
- [apache/zookeeper](https://github.com/apache/zookeeper) — ZooKeeper 官网文档、Zab 协议规范
- [alibaba/nacos](https://github.com/alibaba/nacos) — Nacos README 与设计草稿
- [nacos-group/nacos-group.github.io](https://github.com/nacos-group/nacos-group.github.io) — Nacos 官方中文文档
- [apache/seata](https://github.com/apache/seata) — Seata README 与中英文 Release Notes
- [apache/skywalking](https://github.com/apache/skywalking) — SkyWalking 官方英文文档
- [apache/skywalking-website](https://github.com/apache/skywalking-website) — SkyWalking 中文博客与实践
- [apache/shardingsphere](https://github.com/apache/shardingsphere) — ShardingSphere 中文文档（概览/特性/用户手册）
- [doocs/source-code-hunter](https://github.com/doocs/source-code-hunter) — RocketMQ/Nacos/Redis/Spring Cloud 源码笔记

### 07-spring（15）
- [xuchengsheng/spring-reading](https://github.com/xuchengsheng/spring-reading) — Spring 源码阅读教程（139 篇）
- [wuyouzhuguli/SpringAll](https://github.com/wuyouzhuguli/SpringAll) — Spring 全家桶教程目录与 JWT 文档
- [yudaocode/SpringBoot-Labs](https://github.com/yudaocode/SpringBoot-Labs) — Spring Boot/Cloud/Alibaba/Dubbo/MQ/分布式事务教程（106 篇）
- [forezp/SpringCloudLearning](https://github.com/forezp/SpringCloudLearning) — Spring Cloud 教程目录
- [xkcoding/spring-boot-demo](https://github.com/xkcoding/spring-boot-demo) — 58 个 Spring Boot 示例 README
- [spring-projects/spring-framework](https://github.com/spring-projects/spring-framework) — 官方 reference（AsciiDoc，470 篇）
- [spring-projects/spring-boot](https://github.com/spring-projects/spring-boot) — 官方 reference/how-to（AsciiDoc，191 篇）
- [spring-projects/spring-security](https://github.com/spring-projects/spring-security) — 官方文档（Servlet/Reactive/OAuth2 等，197 篇）
- [mybatis/mybatis-3](https://github.com/mybatis/mybatis-3) — MyBatis 官方文档（英文 + 繁体/简体中文）
- [apache/shiro](https://github.com/apache/shiro) — Shiro README
- [alibaba/spring-cloud-alibaba](https://github.com/alibaba/spring-cloud-alibaba) — README 与示例说明
- [fuzhengwei/itstack-demo-design](https://github.com/fuzhengwei/itstack-demo-design) — 重学 Java 设计模式仓库目录与简介
- [fuzhengwei/CodeGuide](https://github.com/fuzhengwei/CodeGuide) — 《重学 Java 设计模式》22 篇正文
- [iluwatar/java-design-patterns](https://github.com/iluwatar/java-design-patterns) — 设计模式文档（含中文 62 篇）
- [Snailclimb/springboot-guide](https://github.com/Snailclimb/springboot-guide) — Spring Boot 中文笔记（30 篇）

### 08-distributed-system（8）
- [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide) — `docs/{distributed-system,system-design,high-availability,high-performance}`（91 篇）
- [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) — 系统设计基础、分布式、微服务、集群、缓存、消息队列
- [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) — 系统设计入门（中/繁/英）
- [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) — 系统设计 101（英文，417 篇）
- [checkcheckzz/system-design-interview](https://github.com/checkcheckzz/system-design-interview) — 系统设计面试笔记
- [fenixsoft/awesome-fenix](https://github.com/fenixsoft/awesome-fenix) — 《凤凰架构》全书（150 篇）
- [InterviewReady/system-design-resources](https://github.com/InterviewReady/system-design-resources) — 系统设计资源README
- [shishan100/Java-Interview-Advanced](https://github.com/shishan100/Java-Interview-Advanced) — 分布式 75 篇、高并发 33 篇、高可用 12 篇

> 分布式事务 `apache/seata` 的文档收录在 [`docs/06-middleware/seata/`](docs/06-middleware/seata/README.md)，`docs/08-distributed-system/SOURCES.md` 仅登记链接与许可证，未重复拷贝。

### 09-devops-practice（12）
- [yeasy/docker_practice](https://github.com/yeasy/docker_practice) — 《Docker 从入门到实践》中文全书
- [wsargent/docker-cheat-sheet](https://github.com/wsargent/docker-cheat-sheet) — Docker 速查表
- [feiskyer/kubernetes-handbook](https://github.com/feiskyer/kubernetes-handbook) — 《Kubernetes 指南》
- [rootsongjc/kubernetes-handbook](https://github.com/rootsongjc/kubernetes-handbook) — 《Kubernetes 手册》
- [macrozheng/mall-learning](https://github.com/macrozheng/mall-learning) — mall 官方学习教程（145 篇）
- [macrozheng/mall](https://github.com/macrozheng/mall) — README + document
- [macrozheng/mall-swarm](https://github.com/macrozheng/mall-swarm) — README + document
- [linlinjava/litemall](https://github.com/linlinjava/litemall) — README 与 doc
- [newbee-ltd/newbee-mall](https://github.com/newbee-ltd/newbee-mall) — README 与 docs
- [chengxy-nds/Springboot-Notebook](https://github.com/chengxy-nds/Springboot-Notebook) — Spring Boot 整合中间件教程
- [ityouknow/spring-boot-examples](https://github.com/ityouknow/spring-boot-examples) — Spring Boot 示例说明
- [dyc87112/SpringBoot-Learning](https://github.com/dyc87112/SpringBoot-Learning) — Spring Boot 教程目录

### 10-roadmap-career（7）
- [PKUFlyingPig/cs-self-learning](https://github.com/PKUFlyingPig/cs-self-learning) — 《CS 自学指南》
- [Tyson0314/Java-learning](https://github.com/Tyson0314/Java-learning) — Java 校招路线/简历/面经
- [frank-lam/fullstack-tutorial](https://github.com/frank-lam/fullstack-tutorial) — 全栈学习路线与笔记
- [yangshun/tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) — 英文求职面试手册
- [judasn/IntelliJ-IDEA-Tutorial](https://github.com/judasn/IntelliJ-IDEA-Tutorial) — IntelliJ IDEA 中文教程
- [akullpp/awesome-java](https://github.com/akullpp/awesome-java) — Java 生态工具清单
- [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) — 免费编程书单（中文/课程清单，仅链接索引）

## 二、评估 / 登记但未收录

| 仓库 | 原因 |
|---|---|
| [liyupi/mianshiya](https://github.com/liyupi/mianshiya)（面试鸭） | 为 Web 应用源码仓库，无成体系的 Markdown 题库，仅在 `02-interview/SOURCES.md` 记录线上地址 |
| [SmartKeyerror/Psyduck](https://github.com/SmartKeyerror/Psyduck) | 内容以 XMind / PDF 为主，文字 md 很少且不含 Java 核心，未收 |
| [CoderLeixiaoshuai/java-eight-part](https://github.com/CoderLeixiaoshuai/java-eight-part) | 未声明许可证，按“优先开源许可”原则未收 |
| [DuGuQiuBai/Java](https://github.com/DuGuQiuBai/Java) | day01~day25 教学笔记 + 源码，非面试体系 |
| [redis/docs](https://github.com/redis/docs) | `redis/redis-doc` 的后续官方文档仓库，当前收录 `redis-doc` 并在 `05-database/SOURCES.md` 注明 |
| [aalansehaiyang/technology-talk](https://github.com/aalansehaiyang/technology-talk) | 以链接聚合为主，文字资料少，未收 |
| [systemdesign42/system-design](https://github.com/systemdesign42/system-design) | 与已收内容重复，未收 |
| [h2pl/Java-Tutorial](https://github.com/h2pl/Java-Tutorial) | 已收录于 `01-java`；`02-interview` 评估其面试内容占比小，未重复收录 |

## 三、许可证与版权提示

- 每个来源的许可证原文/声明保存在对应主题目录的 `licenses/` 下，对照表见各目录 `SOURCES.md`。
- **CC BY-NC-SA（署名-非商业性使用-相同方式共享）**：CyC2018/CS-Notes、krahets/hello-algo、dunwu/db-tutorial、yeasy/docker_practice、feiskyer/kubernetes-handbook、rootsongjc/kubernetes-handbook、progit/progit2-zh（3.0）、missing-semester-cn、frank-lam/fullstack-tutorial、fenixsoft/awesome-fenix 等。
- **CC BY-NC-ND（禁止演绎）**：elasticsearch-cn/elasticsearch-definitive-guide（3.0）、ByteByteGoHq/system-design-101（4.0）。
- **CC BY-SA**：doocs/advanced-java、doocs/leetcode、doocs/source-code-hunter、OI-wiki、redis/redis-doc、crisxuan/bestJavaer、akullpp/awesome-java（文档）等。
- **GPL**：wolverinn/Waking-Up（GPL-3.0）、newbee-ltd/newbee-mall（GPL-3.0）、InterviewReady/system-design-resources（GPL-3.0）、judasn/IntelliJ-IDEA-Tutorial（GPL-2.0）；hollischuang/toBeTopJavaer 在 README 声明 GPL。
- **MPL-2.0**：ityouknow/spring-boot-examples、rabbitmq/rabbitmq-website（MPL-2.0 + Apache-2.0 双许可）。
- **无显式许可证（仅供个人学习，版权归原作者）**：AobingJava/JavaFamily、hello-java-maker/JavaInterview、NotFound9/interviewGuide、0voice/interview_internal_reference、shishan100/Java-Interview-Advanced（README 声明版权归「狸猫技术窝」所有）、h2pl/Java-Tutorial、itwanger/toBeBetterJavaer、labuladong/fucking-algorithm、youngyangyang04/leetcode-master、afatcoder/LeetcodeTop、yudaocode/SpringBoot-Labs、forezp/SpringCloudLearning、macrozheng/mall-learning、chengxy-nds/Springboot-Notebook、dyc87112/SpringBoot-Learning、apache/rocketmq-site、waylau/netty-4-user-guide、checkcheckzz/system-design-interview 等。
- 其余多数为 MIT 或 Apache-2.0（如 Snailclimb/JavaGuide、forthespada/InterviewGuide、ZhongFuCheng3y/3y、spring-projects/*、apache/*、mybatis/mybatis-3、TheAlgorithms/Java、linux-command 等）。

**本仓库仅作个人学习整理，不对收录内容主张任何权利；请勿商用或公开再分发。引用、转载前请回到原仓库确认最新许可证与授权。**

## 四、采集与复现说明

1. 使用 9 个并行子代理按主题分工收集，统一规范：只收 `.md` / `.markdown` / `.adoc` / `.asciidoc` / `.asc` / `.txt` 及少量必要的 `.java` 源码；**不下载**视频、图片、PDF、压缩包、class/jar、字体等二进制。
2. 克隆：`git clone --depth 1 --filter=blob:none --sparse https://github.com/<owner>/<repo>.git`，随后 `git sparse-checkout set --no-cone '<文字文件模式>'`，避免拉取整仓图片与前端资源。
3. 拷贝：`rsync -a --include='*/' --include='*.md' --include='*.adoc' --include='*.txt' ... --exclude='*'`，保留原相对路径；记录 `git rev-parse HEAD` 作为 commit。
4. 图片链接：用统一脚本将 Markdown/AsciiDoc 中的相对图片路径改写为 `https://raw.githubusercontent.com/<owner>/<repo>/<commit>/<路径>`（路径 URL 编码），因此文档可读且仓库不存图片；部分根绝对路径图片由各子代理单独补改。原仓库本身失效的图片链接保留并在 `SOURCES.md` 注明。
5. 清理：删除上游 0 字节占位文件、空 `.git` / `.github` 目录、无效二进制文件；同名旧版副本去重；`crossoverJie/Java-Interview` 等重复目录只保留新版。
6. 质检：全仓禁用扩展名扫描为 0（无视频/图片/PDF/压缩包/二进制）；无 0 字节文件；无 >2MB 文件；生成目录 `README.md` / `SOURCES.md` 的相对链接全部校验有效。
