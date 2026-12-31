# Java 后端面试 / 面经 / 八股文资料合集
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


本目录收录开源社区中成体系的 **Java 后端面试题、面经、八股文、大厂面试指北、面试题库** 文字资料，共 14 个来源、2454 个来源 Markdown 文档（另本目录 `README.md`、`SOURCES.md` 2 个，目录内共 2456 个 `.md`；约 25.7 MB 文本，磁盘占用约 33 MB）。所有资料均按原仓库相对路径保留，图片统一改写为指向原仓库固定 commit 的 `raw.githubusercontent.com` 链接（不放图片文件），许可证文本见 [`licenses/`](./licenses/)。

> 其中 11 个来源为第一批收录，3 个为第二批补充（`java-eight-part`、`javaup`、`back-end-interview-questions`，见文末「第二批补充」说明）。

> 收录原则：只要文字（`.md`），不收视频、图片、PDF 电子书、付费课程 PDF、Web 应用源码。各来源的版本、License、拷贝范围见 [`SOURCES.md`](./SOURCES.md)。

## 来源列表

| 目录 | 来源（owner/repo） | 一句话介绍 | 入口 |
|---|---|---|---|
| `interviewguide-axiu` | forthespada/InterviewGuide | 阿秀《InterviewGuide》：校招/社招学习路线、面试题、480+ 篇笔记（Java/OS/网络/MySQL/Redis/分布式等） | [README.md](./interviewguide-axiu/README.md) |
| `interviewguide-notfound9` | NotFound9/interviewGuide | 《大厂面试指北》：按 Java 基础/集合/JVM/多线程/MySQL/Redis/Spring/系统设计/算法/LeetCode 分章的问答式题库 | [README.md](./interviewguide-notfound9/README.md) |
| `javafamily` | AobingJava/JavaFamily | 敖丙「三太子」JavaFamily：Java 基础、并发、JVM、MQ、缓存、框架、线上排查、学习路线等系列长文 | [README.md](./javafamily/README.md) |
| `advanced-java` | doocs/advanced-java | 互联网 Java 工程师进阶知识完全扫盲：高并发、分布式、高可用、微服务、海量数据处理面试题（源自中华石杉） | [README.md](./advanced-java/README.md) |
| `java-interview-advanced` | shishan100/Java-Interview-Advanced | 中华石杉《互联网 Java 进阶面试训练营》笔记：分布式系统、高并发、高可用三大板块 | [README.md](./java-interview-advanced/README.md) |
| `crossoverjie-java-interview` | crossoverJie/Java-Interview | Java Core Sprout：集合、多线程、JVM、Netty、分布式、数据库、算法等专题深入文章 + 面试经验 | [README.md](./crossoverjie-java-interview/README.md) · [目录](./crossoverjie-java-interview/docs/README.md) |
| `hello-java-maker-javainterview` | hello-java-maker/JavaInterview | 作者备战春招的沉淀：25+ 篇「基础面试题」分类汇总、各大公司面经、Java 知识体系与项目/算法总结 | [README.md](./hello-java-maker-javainterview/README.md) |
| `interview-internal-reference` | 0voice/interview_internal_reference | 按公司（阿里/华为/百度/美团/头条/京东）与专题（MySQL/Redis/MongoDB/Zookeeper 等）整理的面试题及题解，另附面经 | [README.md](./interview-internal-reference/README.md) |
| `java-interview-xbox1994` | xbox1994/Java-Interview | Java 面试知识点总结：Java 基础、集合、JVM、多线程、Spring、数据库、分布式、微服务、系统设计、算法 | [README.md](./java-interview-xbox1994/README.md) |
| `3y-notes` | ZhongFuCheng3y/3y | 「3y」的 Java 学习与面试笔记：Java 基础、集合、并发、JVM、MySQL、Redis、MQ、Spring、分布式、网络、OS、设计模式 | [README.md](./3y-notes/README.md) |
| `interviews-kdn251` | kdn251/interviews | 英文面试准备指北（数据结构、算法、复杂度、题库资源导航；中文版 README 同步保留） | [README.md](./interviews-kdn251/README.md) · [中文版](./interviews-kdn251/README-zh-cn.md) |
| `java-eight-part` | CoderLeixiaoshuai/java-eight-part | 「程序员雷小帅」Java 八股文：Java 基础 80 问、JUC 并发、Java 8、Redis、Kafka、分布式、Git/IDEA 工具等系列文章（第二批） | [README.md](./java-eight-part/README.md) · [目录](./java-eight-part/_sidebar.md) |
| `javaup` | shining-stars-l/javaup | 「码力全开」后端技术知识库（Apache-2.0）：超级八股文 + AI 大模型面试详解（RAG/智能体）+ 中间件/数据库/架构设计与实战项目（2026 年新内容，第二批） | [README.md](./javaup/README.md) · [docs/intro.md](./javaup/docs/intro.md) |
| `back-end-interview-questions` | arialdomartini/Back-End-Developer-Interview-Questions | 英文后端开发者面试问题清单（约 1.7 万 star）：设计模式、代码设计、Web/数据库/并发/分布式等开放式问题（第二批） | [README.md](./back-end-interview-questions/README.md) |

## 推荐阅读顺序

1. **打底 / 校招路线**：先看 [`interviewguide-axiu`](./interviewguide-axiu/README.md) 的 `docs/notes/02-learning_route` 与 `docs/notes/01-guide`（简历、学习路线、校招流程），再按 `docs/notes/03-hunting_job/02-interview` 的 C++/Java/操作系统/计算机网络/MySQL/Redis/分布式 /算法分章刷题。
2. **八股文快速过一遍**：[`interviewguide-notfound9`](./interviewguide-notfound9/README.md) 的分章问答（`docs/JavaBasic.md`、`docs/JavaJVM.md`、`docs/JavaMultiThread.md`、`docs/MySQLNote.md`、`docs/RedisBasic.md`、`docs/Spring.md`、`docs/SystemDesign.md`），配 [`hello-java-maker-javainterview`](./hello-java-maker-javainterview/README.md) 的 [基础面试题](./hello-java-maker-javainterview/docs/java/基础面试题) 与 [面试常见问题分类汇总](./hello-java-maker-javainterview/docs/interview-experience/面试常见问题分类汇总.md)。
3. **专题补强（Java 侧）**：
   - 集合 / 并发 / JVM：[`crossoverjie-java-interview`](./crossoverjie-java-interview/docs/README.md)（`collections`、`thread`、`jvm`、`netty`）
   - Java 基础到框架全景：[`javafamily`](./javafamily/README.md)（`docs/all` 下基础核心、并发与多线程、jvm、mq、缓存、必会框架、线上问题排查）
   - 面试题速查：[`java-interview-xbox1994`](./java-interview-xbox1994/README.md)（`MD/` 下按知识点命名的单篇总结）
   - 系统性笔记：[`3y-notes`](./3y-notes/README.md)（`src/` 下 java/collection/thread/redis/mq/database 等）
4. **进阶 / 社招（分布式、高并发、高可用、微服务、海量数据）**：先读 [`advanced-java`](./advanced-java/README.md)（`docs/high-concurrency`、`docs/distributed-system`、`docs/high-availability`、`docs/micro-services`、`docs/big-data`），再读 [`java-interview-advanced`](./java-interview-advanced/README.md)（`docs/distributed-system`、`docs/high-concurrency`、`docs/high-availability`，含 BAT 面试、Dubbo/Spring Cloud 经验、分布式锁等）。
5. **按公司 / 冲刺题库**：[`interview-internal-reference`](./interview-internal-reference/README.md)（阿里篇、华为篇、百度篇、美团篇、头条篇、京东篇、MySQL 篇、Redis 篇、MongoDB 篇、Zookeeper 篇；`2023adding.md` 为大合集，`21.面经/2020秋招面经总结.md` 为面经）。
6. **英文 / 算法向**：[`interviews-kdn251`](./interviews-kdn251/README.md) 提供英文面试准备路线与资源导航；算法题解类仓库见 `docs/04-algorithms/`。
7. **第二批补充（2025–2026 新来源）**：
   - Java 八股文短篇速读：[`java-eight-part`](./java-eight-part/README.md)（`docs/java/base`、`docs/java/juc`、`docs/java/java8`、`docs/redis`、`docs/mq`、`docs/distributed`）。
   - 体系化现代后端 + AI 面试：[`javaup`](./javaup/README.md)（`docs/01-Java`、`docs/11-数据库`、`docs/16-框架中间件`、`docs/21-进阶设计与性能优化`、`docs/56-AI大模型面试详解`、`docs/55-超级智能体` 等）。
   - 英文开放式后端面试问题：[`back-end-interview-questions`](./back-end-interview-questions/README.md)（README 汇总全部问题，`design-patterns/`、`snippets/` 为展开说明）。

## 按分类导航

### 一、综合面经 / 校招求职与学习路线
- `interviewguide-axiu`
  - 入门路线：[01-guide](./interviewguide-axiu/docs/notes/01-guide)、[02-learning_route](./interviewguide-axiu/docs/notes/02-learning_route)（简历、实习、校招、offer、考研、IT 职业）
  - 面试准备：[03-hunting_job/02-interview](./interviewguide-axiu/docs/notes/03-hunting_job/02-interview)
  - 面试题合集：[10-interview](./interviewguide-axiu/docs/notes/10-interview)（按大厂/中厂/国企/手机厂/银行/车企/难度分级）
  - 求职经验：[04-experience](./interviewguide-axiu/docs/notes/04-experience)
- `hello-java-maker-javainterview`
  - [各大公司面经](./hello-java-maker-javainterview/docs/interview-experience/各大公司面经.md)
  - [已投公司情况](./hello-java-maker-javainterview/docs/interview/已投公司情况.md)、[自我介绍和项目介绍](./hello-java-maker-javainterview/docs/interview/自我介绍和项目介绍.md)
  - [面试常见问题分类汇总](./hello-java-maker-javainterview/docs/interview-experience/面试常见问题分类汇总.md)
- `crossoverjie-java-interview`
  - [面试经验](./crossoverjie-java-interview/docs/soft-skills/Interview-experience.md)、[如何成为一名优秀的开发者](./crossoverjie-java-interview/docs/soft-skills/how-to-be-developer.md)、[高效使用 Git](./crossoverjie-java-interview/docs/soft-skills/how-to-use-git-efficiently.md)
- `interview-internal-reference`
  - [21.面经/2020秋招面经总结.md](./interview-internal-reference/21.面经/2020秋招面经总结.md)

### 二、大厂面试指北 / 体系化八股文
- `interviewguide-notfound9`（《大厂面试指北》）：[JavaBasic](./interviewguide-notfound9/docs/JavaBasic.md)、[HashMap](./interviewguide-notfound9/docs/HashMap.md)、[ArrayList](./interviewguide-notfound9/docs/ArrayList.md)、[JavaJVM](./interviewguide-notfound9/docs/JavaJVM.md)、[JVMBook](./interviewguide-notfound9/docs/JVMBook.md)、[JavaMultiThread](./interviewguide-notfound9/docs/JavaMultiThread.md)、[Lock](./interviewguide-notfound9/docs/Lock.md)、[MySQLNote](./interviewguide-notfound9/docs/MySQLNote.md)、[MySQLWork](./interviewguide-notfound9/docs/MySQLWork.md)、[MySQLOptimize](./interviewguide-notfound9/docs/MySQLOptimize.md)、[MySQLBook1](./interviewguide-notfound9/docs/MySQLBook1.md)、[RedisBasic](./interviewguide-notfound9/docs/RedisBasic.md)、[RedisStore](./interviewguide-notfound9/docs/RedisStore.md)、[RedisDataStruct](./interviewguide-notfound9/docs/RedisDataStruct.md)、[RedisBook1](./interviewguide-notfound9/docs/RedisBook1.md)、[RedisBook2](./interviewguide-notfound9/docs/RedisBook2.md)、[RedisUserful](./interviewguide-notfound9/docs/RedisUserful.md)、[Spring](./interviewguide-notfound9/docs/Spring.md)、[Kafka](./interviewguide-notfound9/docs/Kafka.md)、[ZooKeeper](./interviewguide-notfound9/docs/ZooKeeper.md)、[Nginx](./interviewguide-notfound9/docs/Nginx.md)、[HTTP](./interviewguide-notfound9/docs/HTTP.md)、[linux](./interviewguide-notfound9/docs/linux.md)、[Git](./interviewguide-notfound9/docs/Git.md)、[SystemDesign](./interviewguide-notfound9/docs/SystemDesign.md)、[idgenerator](./interviewguide-notfound9/docs/idgenerator.md)、[BATInterview](./interviewguide-notfound9/docs/BATInterview.md)、[Rule](./interviewguide-notfound9/docs/Rule.md)、[bookRecommend](./interviewguide-notfound9/docs/bookRecommend.md)、[algorithm](./interviewguide-notfound9/docs/algorithm.md)、[LeetCode](./interviewguide-notfound9/docs/LeetCode.md)、[LeetCode1](./interviewguide-notfound9/docs/LeetCode1.md)、[CodingInterviews](./interviewguide-notfound9/docs/CodingInterviews.md)、[Coding_Array](./interviewguide-notfound9/docs/Coding_Array.md)、[Coding_BinaryTree](./interviewguide-notfound9/docs/Coding_BinaryTree.md)、[Coding_LinkedList](./interviewguide-notfound9/docs/Coding_LinkedList.md)
  - 章节目录见 [_sidebar.md](./interviewguide-notfound9/_sidebar.md)
- `interviewguide-axiu`：`docs/notes` 下按 `02-learning_route` / `03-hunting_job` / `04-experience` / `05-xiustar` / `09-backend_camp` / `10-interview` 组织，Java 后端面试题集中在 `03-hunting_job/02-interview`
- `javafamily`：[docs/all](./javafamily/docs/all) 下有 [基础核心](./javafamily/docs/all/基础核心)、[并发与多线程](./javafamily/docs/all/并发与多线程)、[jvm](./javafamily/docs/all/jvm)、[mq](./javafamily/docs/all/mq)、[缓存](./javafamily/docs/all/缓存)、[db](./javafamily/docs/all/db)、[必会框架](./javafamily/docs/all/必会框架)、[线上问题排查](./javafamily/docs/all/线上问题排查.md)、[学习路线](./javafamily/docs/all/学习路线.md)
- `java-interview-xbox1994`：`MD/` 下单篇速查（Java基础-集合/IO/JVM原理/多线程、Web框架-Spring、数据库-MySQL/Redis、分布式-*、微服务-*、系统设计-*、算法-*、通用基础-*）
- `3y-notes`：`src/` 下 `javabasic.md`、`collection.md`、`thread.md`、`redis.md`、`mq.md`、`spring&springmvc.md`、`database.md`、`distributed.md`、`net.md`、`os.md`、`designmode.md`、`interview.md` 等
- `java-eight-part`：[Java 基础入门 80 问](./java-eight-part/docs/java/base/Java基础入门80问.md)、[并发编程（JUC）系列](./java-eight-part/docs/java/juc)、[Java 8 函数式编程](./java-eight-part/docs/java/java8)、[Redis 系列](./java-eight-part/docs/redis)、[Kafka 系列](./java-eight-part/docs/mq)、[分布式系列](./java-eight-part/docs/distributed)、[Java 学习路线图](./java-eight-part/docs/java/roadmap)
- `javaup`：`docs/` 下按编号组织：[01-Java](./javaup/docs/01-Java)、[06-基础内功](./javaup/docs/06-基础内功)、[11-数据库](./javaup/docs/11-数据库)、[16-框架中间件](./javaup/docs/16-框架中间件)、[21-进阶设计与性能优化](./javaup/docs/21-进阶设计与性能优化)、[40-技术分享讲解](./javaup/docs/40-技术分享讲解)、[56-AI大模型面试详解](./javaup/docs/56-AI大模型面试详解)、[55-超级智能体](./javaup/docs/55-超级智能体)、[65-如何学习](./javaup/docs/65-如何学习)，另有 `50-黑马点评升级版`、`51-大麦` 等项目实战章节

### 三、互联网 Java 进阶面试（高并发 / 分布式 / 高可用 / 微服务 / 海量数据）
- `advanced-java`（doocs）：`docs/high-concurrency`、`docs/distributed-system`、`docs/high-availability`、`docs/micro-services`、`docs/big-data`、`docs/extra-page`
- `java-interview-advanced`（中华石杉训练营笔记）：`docs/distributed-system`（含 [BAT-interview-fire](./java-interview-advanced/docs/distributed-system/BAT-interview-fire.md)、[Dubbo-SpringCloud-experience](./java-interview-advanced/docs/distributed-system/Dubbo-SpringCloud-experience.md)、分布式锁、分布式事务、分库分表、ES 等）、`docs/high-concurrency`、`docs/high-availability`

### 四、面试题库（按公司 / 按技术点）
- `interview-internal-reference`：[01.阿里篇](./interview-internal-reference/01.阿里篇)、[02.华为篇](./interview-internal-reference/02.华为篇)、[03.百度篇](./interview-internal-reference/03.百度篇)、[05.美团篇](./interview-internal-reference/05.美团篇)、[06.头条篇](./interview-internal-reference/06.头条篇)、[08.京东篇](./interview-internal-reference/08.京东篇)、[09.MySQL篇](./interview-internal-reference/09.MySQL篇)、[10.Redis篇](./interview-internal-reference/10.Redis篇)、[11.MongoDB篇](./interview-internal-reference/11.MongoDB篇)、[12.Zookeeper篇](./interview-internal-reference/12.Zookeeper篇)、[21.面经](./interview-internal-reference/21.面经)、[2023adding.md](./interview-internal-reference/2023adding.md)
- `hello-java-maker-javainterview`：[docs/java/基础面试题](./hello-java-maker-javainterview/docs/java/基础面试题)（Java 基础/集合/并发/异常/虚拟机/IO、Spring/SpringBoot/SpringCloud、MySQL/Redis/Kafka/RabbitMQ/RocketMQ/Dubbo/MyBatis/Netty/Zookeeper/Nginx/ES/Tomcat、计算机网络、Linux、设计模式）、[docs/project](./hello-java-maker-javainterview/docs/project)、[docs/database](./hello-java-maker-javainterview/docs/database)、[docs/network](./hello-java-maker-javainterview/docs/network)、[docs/operating-system](./hello-java-maker-javainterview/docs/operating-system)、[docs/microservice](./hello-java-maker-javainterview/docs/microservice)、[docs/golang](./hello-java-maker-javainterview/docs/golang)

### 五、专题深入（非单纯 Q&A，适合逐篇精读）
- `crossoverjie-java-interview`：[docs/collections](./crossoverjie-java-interview/docs/collections)、[docs/thread](./crossoverjie-java-interview/docs/thread)、[docs/jvm](./crossoverjie-java-interview/docs/jvm)、[docs/netty](./crossoverjie-java-interview/docs/netty)、[docs/db](./crossoverjie-java-interview/docs/db)、[docs/distributed](./crossoverjie-java-interview/docs/distributed)、[docs/architecture-design](./crossoverjie-java-interview/docs/architecture-design)、[docs/frame](./crossoverjie-java-interview/docs/frame)、[docs/algorithm](./crossoverjie-java-interview/docs/algorithm)、[docs/soft-skills](./crossoverjie-java-interview/docs/soft-skills)

### 六、英文资料
- `interviews-kdn251`：[README.md](./interviews-kdn251/README.md)（Data Structures / Algorithms / Complexity / Online Judges / Live Coding Practice / Articles，简体中文版见 [README-zh-cn.md](./interviews-kdn251/README-zh-cn.md)）
- `back-end-interview-questions`：[README.md](./back-end-interview-questions/README.md)（Back-End Developer Interview Questions：设计模式、代码设计、Web 开发、数据库、并发、分布式、安全等分类问题清单；`design-patterns/` 4 篇、`snippets/` 1 篇为详细展开，英文，GPL-2.0）

## 使用说明与注意事项

- **图片外链化**：所有 Markdown 中原本指向仓库内图片的相对链接已改写为 `https://raw.githubusercontent.com/<owner>/<repo>/<commit>/<原路径>`，因此无需把图片下载进本仓库；外链图片需联网加载。原生外链（图床、shields 徽章等）保持原样。另对两个仓库中原以根绝对路径书写的图片（kdn251 的 `/images/...`、shishan100 的 `/docs/.../images/...`，共 131 处）也做了同样的改写；第二批 `shining-stars-l/javaup` 中 1348 处 `/img/...` 站点绝对路径图片同样改写为同一 commit 的 `static/img/...` raw 地址。
- **LICENSE 引用**：各来源的 `LICENSE` 文件统一放在 [`licenses/`](./licenses/)，仓库目录内不再重复保留；因此原 README 中形如 `./LICENSE` 的相对链接在本地不再指向文件，请到 `licenses/` 下查看对应文本。
- **原文中的绝对链接**：部分仓库（如 doocs/advanced-java、AobingJava/JavaFamily、0voice）的 README 目录使用了指向 GitHub 仓库的绝对链接，在本目录内点击会跳到 GitHub 原仓库，属正常现象；本地文件均按原相对路径保留，可直接按目录浏览。
- **目录命名**：本目录文件夹按来源重命名（如 `interviewguide-axiu` = forthespada/InterviewGuide，`interviewguide-notfound9` = NotFound9/interviewGuide，`interviews-kdn251` = kdn251/interviews），对应关系见 [`SOURCES.md`](./SOURCES.md)。
- **裁剪与去重**：
  - crossoverJie/Java-Interview 只保留 `docs/` 与根 README；其 `MD/` 目录为旧版同主题副本（41 篇文件名与 `docs/` 全部重合，内容为旧版本），已去重；`src/` 为 Java 源码示例，不在本次文字资料范围。
  - 0voice/interview_internal_reference 中 22 个 0 字节的 MongoDB 占位题（原仓库即为空文件）已按质检要求剔除，其余题目完整保留。
  - forthespada/InterviewGuide、hello-java-maker/JavaInterview、3y、0voice 等仓库中 0 字节的空占位文件已一并清理。
  - kdn251/interviews 原仓库以 Java 算法题源代码为主（`leetcode/`、`company/`、`uva/`、`cracking-the-coding-interview/`），无成篇面试文字题库，因此仅收录其根 README（英文 + 中文）。
- **许可证与版权**：
  - 有明确 LICENSE 的来源：crossoverJie/Java-Interview（MIT）、xbox1994/Java-Interview（MIT）、kdn251/interviews（MIT）、ZhongFuCheng3y/3y（Apache-2.0）、forthespada/InterviewGuide（Apache-2.0）、doocs/advanced-java（CC BY-SA 4.0）；第二批新增：shining-stars-l/javaup（Apache-2.0）、arialdomartini/Back-End-Developer-Interview-Questions（GPL-2.0）。
  - 未声明 LICENSE 的来源（AobingJava/JavaFamily、hello-java-maker/JavaInterview、NotFound9/interviewGuide、0voice/interview_internal_reference、CoderLeixiaoshuai/java-eight-part）：原仓库未声明许可证，仅供个人学习参考，版权归原作者；其中 java-eight-part 的 README 明确声明文章首发于作者公众号、转载需联系授权。
  - **特别提示**：shishan100/Java-Interview-Advanced 的 README 明确声明其为课程《互联网 Java 进阶面试训练营》笔记，「版权归狸猫技术窝所有，侵权将追究法律责任」；doocs/advanced-java 亦注明「大部分内容来自中华石杉，版权归作者所有」。二者在本目录中仅作为公开仓库镜像保留并标注出处，转用或再分发前请自行确认授权。
  - 本次收录不包含任何付费课程 PDF、电子书或盗版资料。
- **未收录来源**：liyupi/mianshiya（面试鸭）为 Web 应用源码仓库，无成体系 Markdown 题库（仅 README/协作文档），按要求未克隆入目录，仅记录于 [`SOURCES.md`](./SOURCES.md)。
- **第二批补充说明**：
  - `CoderLeixiaoshuai/java-eight-part`：原仓库无 LICENSE，README 声明文章首发于作者微信公众号、转载需联系授权，故**仅供个人学习参考**，版权归原作者；仓库内 2 处上游已失效的图片链接（`httpsuploader.shimo.im...`，原仓库即已损坏）保持原样未改写。
  - `shining-stars-l/javaup`（Apache-2.0）：共 1057 篇 Markdown，正文中指向站点静态目录 `/img/...` 的 1348 处图片/HTML 图片引用已统一改写为 `https://raw.githubusercontent.com/shining-stars-l/javaup/<commit>/static/img/...`（中文路径已 URL 编码，实测 raw 链接返回 200）；因原文既含 Markdown 图片语法也含 `<img src="/img/...">`，采用专用脚本批量改写并抽检无残留 `/img/`。
  - `arialdomartini/Back-End-Developer-Interview-Questions`：GPL-2.0（见 `licenses/arialdomartini__Back-End-Developer-Interview-Questions-LICENSE`），仅收根 README 与 `design-patterns/`、`snippets/`；注意 GPL 的传染性条款，转用需遵循。
  - 本批评估但未收录的候选：`0voice/Campus_recruitment_interview_questions`（约 4000 star，但 67 篇 md 内容均为 B 站视频讲解外链，属视频课程链接合集）、`x-wuxl/java-interview-qa`（15 star、无 LICENSE，内容虽成体系但热度低且许可不明）、`gaufung/Backend-Interview`（约 170 star，20 篇中文，热度较低）、`Snailclimb/JavaGuide`（高星但已收录于 `docs/01-java/JavaGuide`，避免重复）。详见 [`SOURCES.md`](./SOURCES.md)。

## 统计

- 来源数：14 个已收录（第一批 11 个 + 第二批 3 个；另有前述仅记录未收录/评估放弃的候选，见 [`SOURCES.md`](./SOURCES.md)）
- Markdown 文件：2454 个来源文档（另本目录 `README.md`、`SOURCES.md` 2 个，目录内 `.md` 共 2456 个）
- 许可证/声明文本：9 个（8 份 LICENSE + 1 份无许可证说明 NOTE）
- 文本总大小：约 25.7 MB（磁盘占用约 33 MB，远低于 60MB 上限）
- 单个最大文件：`interview-internal-reference/2023adding.md`（约 692 KB，为 0voice 2023 年新增面试题大合集，单文件无拆分，故略大但内容完整）；其次为 `interview-internal-reference/README.md`（约 278 KB，超长目录）、`interviewguide-axiu/docs/notes/03-hunting_job/03-algorithm/02-sword-offer/剑指offer全集.md`（约 241 KB）；第二批新增中最大为 `javaup/docs/57-AI編程精华系列/5-Codex相关系列/02-Codex接入DeepSeek超详细介绍.md`（约 90 KB），无 >2MB 文件
