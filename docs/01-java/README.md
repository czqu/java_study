# 01 · Java 后端核心知识（开源文字资料合集）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


本目录收录开源中文社区中关于 **Java 后端核心知识** 的系统性文字资料，主题覆盖：
**Java 基础、面向对象、集合容器、泛型/反射/注解/异常、IO/NIO、Java 新特性、并发编程、JVM**。

- 只收录 Markdown 文本（`.md`），不包含图片、PDF、视频、XMind、源码压缩包等二进制文件。
- Markdown 中的相对图片链接已统一改写为原仓库固定 commit 的 `raw.githubusercontent.com` 链接，离线浏览时文字完整、图片需联网。
- 所有来源均保留原仓库相对路径，并在 `SOURCES.md` 记录 commit、许可证、拷贝范围与体积。
- 目录统计：**10 个来源**（第一批 7 个 + 第二批补充 3 个）、**715 篇来源 Markdown**（加上本导航与来源清单共 717 个 md 文件，另有许可证/说明文本 10 个，合计 727 个文件）；整个目录 `du -sh` 约 **14MB**（净大小约 11.8MB），远低于 60MB 上限。

---

## 一、来源列表与入口

| 来源 | 简介 | 入口 |
| ---- | ---- | ---- |
| [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide)（Apache-2.0） | 高星 Java 面试与知识体系指南，本目录只收 `docs/java/`：Java 基础、集合源码、并发、IO、JVM、Java 8~26 新特性，体系完整且持续更新。 | [JavaGuide/docs/java/README.md](JavaGuide/docs/java/README.md) |
| [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes)（CC BY-NC-SA 4.0） | 经典计算机学习笔记，本目录只挑 Java 核心 8 篇：Java 基础、容器（含进阶）、并发、JVM、IO、面向对象思想、Socket，图示丰富、适合快速建立全景。 | [CS-Notes/README.md](CS-Notes/README.md) |
| [RedSpider1/concurrent](https://github.com/RedSpider1/concurrent)（MIT） | 《深入浅出 Java 多线程》全书 21 篇：基础篇、原理篇（JMM/volatile/synchronized/CAS/AQS）、JDK 工具篇（线程池/阻塞队列/并发容器/ForkJoin 等），并发专题最成体系。 | [concurrent/SUMMARY.md](concurrent/SUMMARY.md) |
| [h2pl/Java-Tutorial](https://github.com/h2pl/Java-Tutorial)（未声明许可证） | Java 教程系列，本目录收 `docs/Java/`：基础 23 篇、集合 9 篇、并发 16 篇、JVM 15 篇、网络与 NIO 12 篇、设计模式 6 篇，偏向源码与实践解析。 | [Java-Tutorial/ReadMe.md](Java-Tutorial/ReadMe.md) |
| [hollischuang/toBeTopJavaer](https://github.com/hollischuang/toBeTopJavaer)（README 声明 GPL） | 《Java 工程师成神之路》，知识条目式组织：Java 基础、面向对象、并发、JVM（类加载/内存模型/栈分配等）、设计模式，适合按知识点查漏补缺。 | [toBeTopJavaer/README.md](toBeTopJavaer/README.md) / [docs/menu.md](toBeTopJavaer/docs/menu.md) |
| [itwanger/toBeBetterJavaer](https://github.com/itwanger/toBeBetterJavaer)（未声明许可证） | 《Java 程序员进阶之路》，本目录收 14 个 Java 核心目录：Java 概览、基础语法、基础补充（泛型/反射/注解/枚举等）、面向对象、字符串、数组、集合、异常、IO、NIO、Java 8、并发（35 篇）、JVM（29 篇）、Socket，讲解通俗、例子多。 | [toBeBetterJavaer/README.md](toBeBetterJavaer/README.md) |
| [dunwu/javacore](https://github.com/dunwu/javacore)（CC BY-SA 4.0） | JavaCore 核心技术经验总结：基础、容器、IO、并发、JVM、面试六个分册，结构清晰、偏工程与面试问答。 | [javacore/README.md](javacore/README.md) / [JavaCore/README.md](javacore/docs/01.Java/JavaCore/README.md) |
| [cunyu1943/JavaPark](https://github.com/cunyu1943/JavaPark)（CC BY 4.0，**第二批补充**） | 《JavaPark》Java 自学指南，本目录只收 Java 核心部分：`docs/src/javase/`（31 篇：入门、变量/运算符、流程控制、数组、面向对象、String、ArrayList、IO 流、反射、注解、static/final、抽象/接口/内部类，以及 JDBC、JUnit、Lombok、Fastjson、Mockito、Servlet 等工具入门）、`docs/src/in-action/`（4 个 Java 实战项目）、`docs/src/interview/` 中 4 篇 Java 核心面试笔记（基础/进阶/线程/异常）。偏零基础教学，与已有来源互补的是工具链与实战项目。 | [JavaPark/README.md](JavaPark/README.md) / [javase/index.md](JavaPark/docs/src/javase/index.md) |
| [crossoverJie/JCSprout](https://github.com/crossoverJie/JCSprout)（MIT，**第二批补充**） | 《Java Core Sprout》Java 核心知识库，本目录收 `docs/` 下三个核心专题：`collections/`（ArrayList/LinkedList/HashMap/HashSet/LinkedHashMap 5 篇）、`thread/`（多线程常见问题、synchronized 原理、锁、ReentrantLock、ConcurrentHashMap、线程池、线程通信、阻塞队列、线程事故排查等 11 篇）、`jvm/`（内存划分、类加载、OOM 分析、垃圾回收、对象创建、volatile、OOM 实战、并发问题、CPU 100% 排查 9 篇）。篇幅短、偏生产排查实战。 | [JCSprout/README.md](JCSprout/README.md) |
| [doocs/jvm](https://github.com/doocs/jvm)（CC BY-SA 4.0，**第二批补充**） | Doocs 社区《JVM 底层原理知识总结》，10 篇成体系的 JVM 专题笔记：内存结构、HotSpot 对象探秘、垃圾收集策略与算法、HotSpot 垃圾收集器、内存分配与回收策略、JVM 性能调优、类文件结构、类加载时机/过程/类加载器。适合作为 JVM 专题的精读提纲。 | [doocs-jvm/README.md](doocs-jvm/README.md) / [docs/index.md](doocs-jvm/docs/index.md) |

完整来源信息（commit SHA、许可证、拷贝目录、文件数、大小、未收录候选）见 [SOURCES.md](SOURCES.md)，许可证文本见 `licenses/`。

---

## 二、按主题分类导航

> 各来源覆盖重点不同，同一主题下建议先看「体系/入门」再读「源码/原理」，最后用「面试题」自测。

### 1. Java 基础（语法、面向对象、泛型、反射、注解、异常、序列化）

- **JavaGuide**：[java-basic-questions-01](JavaGuide/docs/java/basis/java-basic-questions-01.md) · [02](JavaGuide/docs/java/basis/java-basic-questions-02.md) · [03](JavaGuide/docs/java/basis/java-basic-questions-03.md) · [关键字总结](JavaGuide/docs/java/basis/java-keyword-summary.md) · [泛型与通配符](JavaGuide/docs/java/basis/generics-and-wildcards.md) · [反射](JavaGuide/docs/java/basis/reflection.md) · [代理](JavaGuide/docs/java/basis/proxy.md) · [序列化](JavaGuide/docs/java/basis/serialization.md) · [SPI](JavaGuide/docs/java/basis/spi.md) · [语法糖](JavaGuide/docs/java/basis/syntactic-sugar.md) · [Unsafe](JavaGuide/docs/java/basis/unsafe.md) · [为什么 Java 只有值传递](JavaGuide/docs/java/basis/why-there-only-value-passing-in-java.md) · [BigDecimal](JavaGuide/docs/java/basis/bigdecimal.md) · [专题入口](JavaGuide/docs/java/basis/README.md)
- **CS-Notes**：[Java 基础](CS-Notes/notes/Java%20基础.md) · [面向对象思想](CS-Notes/notes/面向对象思想.md)
- **javacore**：[基础分册入口](javacore/docs/01.Java/JavaCore/基础/README.md)（基础语法、数据类型、面向对象、String、异常、泛型、反射、注解、枚举、SPI、JDK8、Agent、加密编码等 19 篇）
- **Java-Tutorial**：[面向对象基础](Java-Tutorial/docs/Java/basic/面向对象基础.md) · [继承、封装、多态的实现原理](Java-Tutorial/docs/Java/basic/继承、封装、多态的实现原理.md) · [Java基本数据类型](Java-Tutorial/docs/Java/basic/Java基本数据类型.md) · [string和包装类](Java-Tutorial/docs/Java/basic/string和包装类.md) · [反射](Java-Tutorial/docs/Java/basic/反射.md) · [泛型](Java-Tutorial/docs/Java/basic/泛型.md) · [Java注解和最佳实践](Java-Tutorial/docs/Java/basic/Java注解和最佳实践.md) · [Java异常](Java-Tutorial/docs/Java/basic/Java异常.md) · [枚举类](Java-Tutorial/docs/Java/basic/枚举类.md) · [深入理解内部类](Java-Tutorial/docs/Java/basic/深入理解内部类.md) · [序列化和反序列化](Java-Tutorial/docs/Java/basic/序列化和反序列化.md) · [Java中的Class类和Object类](Java-Tutorial/docs/Java/basic/Java中的Class类和Object类.md)
- **toBeTopJavaer**：[Java 基础条目索引](toBeTopJavaer/docs/basics/java-basic/README.md)（内包含大量单点问答：注解/反射/代理/异常/枚举/序列化/SPI/装箱拆箱等） · [面向对象分册](toBeTopJavaer/docs/basics/object-oriented/object-oriented-vs-procedure-oriented.md)
- **toBeBetterJavaer**：[Java 概览](toBeBetterJavaer/docs/src/overview/what-is-java.md) · [基础语法](toBeBetterJavaer/docs/src/basic-grammar/basic-data-type.md) · [基础补充（泛型/反射/注解/枚举/深浅拷贝等）](toBeBetterJavaer/docs/src/basic-extra-meal/annotation.md) · [面向对象](toBeBetterJavaer/docs/src/oo/encapsulation-inheritance-polymorphism.md) · [字符串](toBeBetterJavaer/docs/src/string/string-source.md) · [数组](toBeBetterJavaer/docs/src/array/array.md) · [异常处理](toBeBetterJavaer/docs/src/exception/gailan.md)
- **JavaPark**（第二批）：[Java 基础目录](JavaPark/docs/src/javase/index.md) —— [变量与数据类型](JavaPark/docs/src/javase/20220704-variable-and-datatype.md) · [操作符](JavaPark/docs/src/javase/20220706-operator.md) · [控制流程](JavaPark/docs/src/javase/20220707-control-process.md) · [数组操作](JavaPark/docs/src/javase/20220708-how-to-operate-array.md) · [面向对象（1）](JavaPark/docs/src/javase/20220709-oop-1.md) · [类的相关知识](JavaPark/docs/src/javase/20220710-oop-2.md) · [包和 jar](JavaPark/docs/src/javase/20220711-oop-3.md) · [String 详解](JavaPark/docs/src/javase/20220713-string.md) · [反射机制](JavaPark/docs/src/javase/20220716-reflection.md) · [注解](JavaPark/docs/src/javase/20220721-annotations.md) · [static 与 final](JavaPark/docs/src/javase/20221203-oop-advance.md) · [抽象、接口和内部类](JavaPark/docs/src/javase/20221211-abstract.md)

### 2. 集合容器

- **JavaGuide**：[集合专题入口](JavaGuide/docs/java/collection/README.md) · [Java 集合常见面试题（上）](JavaGuide/docs/java/collection/java-collection-questions-01.md) · [（下）](JavaGuide/docs/java/collection/java-collection-questions-02.md) · [ArrayList 源码](JavaGuide/docs/java/collection/arraylist-source-code.md) · [LinkedList 源码](JavaGuide/docs/java/collection/linkedlist-source-code.md) · [HashMap 源码](JavaGuide/docs/java/collection/hashmap-source-code.md) · [LinkedHashMap 源码](JavaGuide/docs/java/collection/linkedhashmap-source-code.md) · [ConcurrentHashMap 源码](JavaGuide/docs/java/collection/concurrent-hash-map-source-code.md) · [CopyOnWriteArrayList 源码](JavaGuide/docs/java/collection/copyonwritearraylist-source-code.md) · [ArrayBlockingQueue 源码](JavaGuide/docs/java/collection/arrayblockingqueue-source-code.md) · [PriorityQueue 源码](JavaGuide/docs/java/collection/priorityqueue-source-code.md) · [DelayQueue 源码](JavaGuide/docs/java/collection/delayqueue-source-code.md) · [集合使用注意事项](JavaGuide/docs/java/collection/java-collection-precautions-for-use.md)
- **CS-Notes**：[Java 容器](CS-Notes/notes/Java%20容器.md) · [Java 容器 - 进阶](CS-Notes/notes/Java%20容器%20-%20进阶.md)
- **javacore**：[容器分册入口](javacore/docs/01.Java/JavaCore/容器/README.md)（List / Map / Set / Queue / Stream 共 7 篇）
- **Java-Tutorial**：[Java集合类总结](Java-Tutorial/docs/Java/collection/Java集合类总结.md) · [HashMap和HashTable](Java-Tutorial/docs/Java/collection/Java集合详解：HashMap和HashTable.md) · [TreeMap和红黑树](Java-Tutorial/docs/Java/collection/Java集合详解：TreeMap和红黑树.md) · [ArrayList、Vector与Stack](Java-Tutorial/docs/Java/collection/Java集合详解：一文读懂ArrayList,Vector与Stack使用方法和实现原理.md) · [LinkedHashMap和LRU缓存](Java-Tutorial/docs/Java/collection/Java集合详解：深入理解LinkedHashMap和LRU缓存.md) · [HashSet、TreeSet与LinkedHashSet](Java-Tutorial/docs/Java/collection/Java集合详解：HashSet，TreeSet与LinkedHashSet.md) · [Queue和LinkedList](Java-Tutorial/docs/Java/collection/Java集合详解：Queue和LinkedList.md) · [Iterator、fail-fast机制与比较器](Java-Tutorial/docs/Java/collection/Java集合详解：Iterator，fail-fast机制与比较器.md) · [集合类细节精讲](Java-Tutorial/docs/Java/collection/Java集合详解：Java集合类细节精讲.md)
- **toBeTopJavaer**：[Java 基础条目索引](toBeTopJavaer/docs/basics/java-basic/README.md)（含 `HashMap-HashTable-ConcurrentHashMap.md`、`arraylist-vs-linkedlist-vs-vector.md`、`CopyOnWriteArrayList.md`、`ConcurrentSkipListMap.md`、`fail-fast-vs-fail-safe.md` 等） · [集合专题（toBeBetterJavaer）](toBeBetterJavaer/docs/src/collection/gailan.md)
- **toBeBetterJavaer**：`docs/src/collection/` 下 16 篇：[概览](toBeBetterJavaer/docs/src/collection/gailan.md) · [ArrayList](toBeBetterJavaer/docs/src/collection/arraylist.md) · [LinkedList](toBeBetterJavaer/docs/src/collection/linkedlist.md) · [HashMap](toBeBetterJavaer/docs/src/collection/hashmap.md) · [LinkedHashMap](toBeBetterJavaer/docs/src/collection/linkedhashmap.md) · [TreeMap](toBeBetterJavaer/docs/src/collection/treemap.md) · [WeakHashMap](toBeBetterJavaer/docs/src/collection/WeakHashMap.md) · [PriorityQueue](toBeBetterJavaer/docs/src/collection/PriorityQueue.md) · [ArrayDeque](toBeBetterJavaer/docs/src/collection/arraydeque.md) · [Stack](toBeBetterJavaer/docs/src/collection/stack.md) · [泛型](toBeBetterJavaer/docs/src/collection/generic.md) · [fail-fast](toBeBetterJavaer/docs/src/collection/fail-fast.md) · [迭代器](toBeBetterJavaer/docs/src/collection/iterator-iterable.md)
- **JCSprout**（第二批）：[ArrayList/Vector](JCSprout/docs/collections/ArrayList.md) · [LinkedList](JCSprout/docs/collections/LinkedList.md) · [HashMap](JCSprout/docs/collections/HashMap.md) · [HashSet](JCSprout/docs/collections/HashSet.md) · [LinkedHashMap](JCSprout/docs/collections/LinkedHashMap.md)

### 3. IO / NIO / 网络

- **JavaGuide**：[IO 专题入口](JavaGuide/docs/java/io/README.md) · [IO 基础](JavaGuide/docs/java/io/io-basis.md) · [IO 模型](JavaGuide/docs/java/io/io-model.md) · [NIO 基础](JavaGuide/docs/java/io/nio-basis.md) · [IO 设计模式](JavaGuide/docs/java/io/io-design-patterns.md)
- **CS-Notes**：[Java IO](CS-Notes/notes/Java%20IO.md) · [Socket](CS-Notes/notes/Socket.md)
- **javacore**：[IO 分册入口](javacore/docs/01.Java/JavaCore/IO/README.md)（简介、BIO、NIO、序列化等 5 篇）
- **Java-Tutorial**：[Java网络与NIO总结](Java-Tutorial/docs/Java/network/Java网络与NIO总结.md) · [IO模型与Java网络编程模型](Java-Tutorial/docs/Java/network/Java网络编程与NIO详解：IO模型与Java网络编程模型.md) · [JAVA中原生的socket通信机制](Java-Tutorial/docs/Java/network/Java网络编程与NIO详解：JAVA中原生的socket通信机制.md) · [Buffer、Channel和Selector](Java-Tutorial/docs/Java/network/Java网络编程与NIO详解：浅析NIO包中的Buffer、Channel和Selector.md) · [Java NIO一步步构建IO多路复用](Java-Tutorial/docs/Java/network/Java网络编程与NIO详解：JavaNIO一步步构建IO多路复用的请求模型.md) · [非阻塞IO和异步IO](Java-Tutorial/docs/Java/network/Java网络编程与NIO详解：Java非阻塞IO和异步IO.md) · [mmap和DirectBuffer](Java-Tutorial/docs/Java/network/Java网络编程与NIO详解：浅析mmap和DirectBuffer.md) · [Linux Epoll实现原理](Java-Tutorial/docs/Java/network/Java网络编程与NIO详解：LinuxEpoll实现原理详解.md) · [Linux中Selector的实现原理](Java-Tutorial/docs/Java/network/Java网络编程与NIO详解：浅谈Linux中Selector的实现原理.md) · [Netty 框架](Java-Tutorial/docs/Java/network/Java网络编程与NIO详解：基于NIO的网络编程框架Netty.md)
- **toBeBetterJavaer**：`docs/src/io/`（[IO 概述](toBeBetterJavaer/docs/src/io/shangtou.md)、[字节流与字符流](toBeBetterJavaer/docs/src/io/char-byte.md)、[stream](toBeBetterJavaer/docs/src/io/stream.md)、[reader-writer](toBeBetterJavaer/docs/src/io/reader-writer.md)、[buffer](toBeBetterJavaer/docs/src/io/buffer.md)、[序列化](toBeBetterJavaer/docs/src/io/serialize.md)、[Serializable](toBeBetterJavaer/docs/src/io/Serializbale.md)、[transient](toBeBetterJavaer/docs/src/io/transient.md)、[文件与路径](toBeBetterJavaer/docs/src/io/file-path.md) 等 11 篇）；`docs/src/nio/`（[BIO/NIO/AIO](toBeBetterJavaer/docs/src/nio/BIONIOAIO.md)、[模型](toBeBetterJavaer/docs/src/nio/moxing.md)、[Buffer/Channel](toBeBetterJavaer/docs/src/nio/buffer-channel.md)、[NIO 网络编程](toBeBetterJavaer/docs/src/nio/network-connect.md)、[Paths/Files](toBeBetterJavaer/docs/src/nio/paths-files.md)、[NIO 为什么更好](toBeBetterJavaer/docs/src/nio/nio-better-io.md) 等 6 篇）；`docs/src/socket/`（[socket](toBeBetterJavaer/docs/src/socket/socket.md)、[http](toBeBetterJavaer/docs/src/socket/http.md)、[网络基础](toBeBetterJavaer/docs/src/socket/network-base.md)）
- **toBeTopJavaer**：[Java 基础条目索引](toBeTopJavaer/docs/basics/java-basic/README.md) 中包含 `bio-vs-nio-vs-aio.md`、`block-vs-non-blocking.md`、`byte-stream-vs-character-stream.md`、`convert-bytestream-characterstream.md` 等 IO 单点条目
- **JavaPark**（第二批）：[输入输出流](JavaPark/docs/src/javase/20220715-in-out-stream.md)（另有 [JDBC 入门](JavaPark/docs/src/javase/20220717-jdbc-introduction.md)、[Servlet](JavaPark/docs/src/javase/20200521-servlet.md) 等相邻内容）

### 4. 并发编程（线程、锁、JMM、CAS/AQS、线程池、并发容器、虚拟线程）

- **RedSpider1/concurrent（最体系化，推荐通读）**：[目录 SUMMARY](concurrent/SUMMARY.md)
  - 基础篇：`article/01/1.md` ~ `5.md`（进程与线程、多线程入门、线程组与优先级、线程状态、线程间通信）
  - 原理篇：`article/02/6.md` ~ `11.md`（JMM 基础、重排序与 happens-before、volatile、synchronized 与锁、CAS 与原子操作、AQS）
  - JDK 工具篇：`article/03/12.md` ~ `21.md`（线程池、阻塞队列、锁接口与类、并发集合、CopyOnWrite、通信工具类、Fork/Join、Stream 并行、计划任务、ThreadLocal）
- **JavaGuide**：[并发专题入口](JavaGuide/docs/java/concurrent/README.md) · [并发面试题 01](JavaGuide/docs/java/concurrent/java-concurrent-questions-01.md) · [02](JavaGuide/docs/java/concurrent/java-concurrent-questions-02.md) · [03](JavaGuide/docs/java/concurrent/java-concurrent-questions-03.md) · [JMM](JavaGuide/docs/java/concurrent/jmm.md) · [Java 锁](JavaGuide/docs/java/concurrent/java-lock.md) · [CAS](JavaGuide/docs/java/concurrent/cas.md) · [AQS](JavaGuide/docs/java/concurrent/aqs.md) · [ReentrantLock](JavaGuide/docs/java/concurrent/reentrantlock.md) · [线程池总结](JavaGuide/docs/java/concurrent/java-thread-pool-summary.md) · [线程池最佳实践](JavaGuide/docs/java/concurrent/java-thread-pool-best-practices.md) · [ThreadLocal](JavaGuide/docs/java/concurrent/threadlocal.md) · [原子类](JavaGuide/docs/java/concurrent/atomic-classes.md) · [并发集合](JavaGuide/docs/java/concurrent/java-concurrent-collections.md) · [CompletableFuture](JavaGuide/docs/java/concurrent/completablefuture-intro.md) · [虚拟线程](JavaGuide/docs/java/concurrent/virtual-thread.md) · [乐观锁与悲观锁](JavaGuide/docs/java/concurrent/optimistic-lock-and-pessimistic-lock.md)
- **CS-Notes**：[Java 并发](CS-Notes/notes/Java%20并发.md)
- **javacore**：[并发分册入口](javacore/docs/01.Java/JavaCore/并发/README.md)（简介、线程、线程池、锁、AQS、内存模型、无锁、同步工具、分工工具、并发容器等 11 篇）
- **Java-Tutorial**：[Java并发编程学习总结](Java-Tutorial/docs/Java/concurrency/Java并发编程学习总结.md) · [并发基础与Java多线程](Java-Tutorial/docs/Java/concurrency/Java并发指南：并发基础与Java多线程.md) · [并发三大问题与volatile/CAS](Java-Tutorial/docs/Java/concurrency/Java并发指南：并发三大问题与volatile关键字，CAS操作.md) · [JMM总结](Java-Tutorial/docs/Java/concurrency/Java并发指南：Java内存模型JMM总结.md) · [深入理解JMM](Java-Tutorial/docs/Java/concurrency/Java并发指南：深入理解Java内存模型JMM.md) · [Lock和synchronized](Java-Tutorial/docs/Java/concurrency/Java并发指南：Java中的锁Lock和synchronized.md) · [JUC核心类AQS详解](Java-Tutorial/docs/Java/concurrency/Java并发指南：JUC的核心类AQS详解.md) · [AQS共享模式与并发工具类](Java-Tutorial/docs/Java/concurrency/Java并发指南：AQS共享模式与并发工具类的实现.md) · [AQS公平锁与非公平锁、Condition](Java-Tutorial/docs/Java/concurrency/Java并发指南：AQS中的公平锁与非公平锁，Condtion.md) · [读写锁源码分析](Java-Tutorial/docs/Java/concurrency/Java并发指南：Java读写锁ReentrantReadWriteLock源码分析.md) · [线程池设计思想及源码](Java-Tutorial/docs/Java/concurrency/Java并发指南：深度解读Java线程池设计思想及源码实现.md) · [阻塞队列BlockingQueue](Java-Tutorial/docs/Java/concurrency/Java并发指南：解读Java阻塞队列BlockingQueue.md) · [ConcurrentHashMap全解析](Java-Tutorial/docs/Java/concurrency/Java并发指南：Java中的HashMap和ConcurrentHashMap全解析.md) · [ForkJoin与工作窃取](Java-Tutorial/docs/Java/concurrency/Java并发指南：ForkJoin并发框架与工作窃取算法剖析.md) · [Unsafe与LockSupport](Java-Tutorial/docs/Java/concurrency/Java并发指南：JUC中常用的Unsafe和Locksupport.md)
- **toBeTopJavaer**：[并发编程分册](toBeTopJavaer/docs/basics/concurrent-coding/thread.md)（线程创建、状态、调度、优先级、守护线程、synchronized、volatile、线程安全、死锁、为什么不建议用 Executors 等 20 余篇）
- **toBeBetterJavaer**：[并发专题 readme](toBeBetterJavaer/docs/src/thread/readme.md)（`docs/src/thread/` 共 35 篇：线程基础、ThreadLocal、synchronized、volatile、锁、ReentrantLock、AQS、CAS、原子类、线程池、阻塞队列、并发容器、ForkJoin、CompletableFuture、生产者消费者等）
- **JCSprout**（第二批，`docs/thread/` 11 篇，偏原理与排查）：[多线程常见问题](JCSprout/docs/thread/Thread-common-problem.md) · [synchronized 原理](JCSprout/docs/thread/Synchronize.md) · [多线程三大核心](JCSprout/docs/thread/Threadcore.md) · [对锁的一些认知](JCSprout/docs/thread/Java-lock.md) · [ReentrantLock 原理](JCSprout/docs/thread/ReentrantLock.md) · [ConcurrentHashMap 原理](JCSprout/docs/thread/ConcurrentHashMap.md) · [线程池使用](JCSprout/docs/thread/ThreadPoolExecutor.md) · [线程通信](JCSprout/docs/thread/thread-communication.md) · [线程池细节](JCSprout/docs/thread/thread-gone2.md) · [阻塞队列](JCSprout/docs/thread/ArrayBlockingQueue.md)

### 5. JVM（内存区域、类加载、垃圾回收、字节码、JIT、调优工具与故障排查）

- **JavaGuide**：[JVM 专题入口](JavaGuide/docs/java/jvm/README.md) · [JVM 简介](JavaGuide/docs/java/jvm/jvm-intro.md) · [内存区域](JavaGuide/docs/java/jvm/memory-area.md) · [类加载过程](JavaGuide/docs/java/jvm/class-loading-process.md) · [类加载器](JavaGuide/docs/java/jvm/classloader.md) · [类文件结构](JavaGuide/docs/java/jvm/class-file-structure.md) · [垃圾回收](JavaGuide/docs/java/jvm/jvm-garbage-collection.md) · [JVM 参数](JavaGuide/docs/java/jvm/jvm-parameters-intro.md) · [JVM 实战](JavaGuide/docs/java/jvm/jvm-in-action.md) · [JDK 监控与故障排查工具](JavaGuide/docs/java/jvm/jdk-monitoring-and-troubleshooting-tools.md) · [JVM 面试题](JavaGuide/docs/java/jvm/jvm-interview-questions.md)
- **CS-Notes**：[Java 虚拟机](CS-Notes/notes/Java%20虚拟机.md)
- **javacore**：[JVM 分册入口](javacore/docs/01.Java/JavaCore/JVM/README.md)（简介、内存区域、垃圾收集、类加载、字节码、工具、调优、故障处理等 9 篇）
- **Java-Tutorial**：[JVM总结](Java-Tutorial/docs/Java/JVM/JVM总结.md) · [JVM内存结构与消失的永久代](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：JVM内存的结构与消失的永久代.md) · [JVM垃圾回收基本原理和算法](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：JVM垃圾回收基本原理和算法.md) · [垃圾回收器详解](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：垃圾回收器详解.md) · [再谈四种引用及GC实践](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：再谈四种引用及GC实践.md) · [深入理解类加载机制](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：深入理解JVM类加载机制.md) · [JNDI、OSGI、Tomcat类加载器](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：JNDI，OSGI，Tomcat类加载器实现.md) · [字节码介绍与解析](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：Java字节码介绍与解析实践.md) · [虚拟机字节码执行引擎](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：虚拟机字节码执行引擎.md) · [编译期优化与运行期优化](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：Java的编译期优化与运行期优化.md) · [Java内存异常原理与实践](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：Java内存异常原理与实践.md) · [JVM常用参数及调优实践](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：JVM常用参数以及调优实践.md) · [GC调优思路与常用工具](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：GC调优思路与常用工具.md) · [JVM监控工具与诊断实践](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：JVM监控工具与诊断实践.md) · [VisualVM介绍与实战](Java-Tutorial/docs/Java/JVM/深入理解JVM虚拟机：JVM性能管理神器VisualVM介绍与实战.md)
- **toBeTopJavaer**：[JVM 分册](toBeTopJavaer/docs/basement/jvm/runtime-area.md)（运行时内存区域、内存模型、父子委派类加载机制及打破方式、模块化、栈分配等 14 篇）
- **toBeBetterJavaer**：[JVM 专题 readme](toBeBetterJavaer/docs/src/jvm/readme.md)（`docs/src/jvm/` 共 29 篇：JVM 是什么、内存结构、对象位置、栈帧、字节码、类文件结构、类加载、GC、垃圾回收器、JIT、编译、Arthas、HSDB、OOM、CPU 100%、线上问题工具等）
- **JCSprout**（第二批，`docs/jvm/` 9 篇）：[运行时内存划分](JCSprout/docs/jvm/MemoryAllocation.md) · [类加载机制](JCSprout/docs/jvm/ClassLoad.md) · [OOM 分析](JCSprout/docs/jvm/OOM-analysis.md) · [垃圾回收](JCSprout/docs/jvm/GarbageCollection.md) · [对象的创建与内存分配](JCSprout/docs/jvm/newObject.md) · [volatile 关键字](JCSprout/docs/jvm/volatile.md) · [OOM 排查实战](JCSprout/docs/jvm/OOM-Disruptor.md) · [HashSet 并发问题](JCSprout/docs/jvm/JVM-concurrent-HashSet-problem.md) · [CPU 100% 排查](JCSprout/docs/jvm/cpu-percent-100.md)
- **doocs/jvm**（第二批，10 篇体系化专题）：[JVM 内存结构](doocs-jvm/docs/01-jvm-memory-structure.md) · [HotSpot 虚拟机对象探秘](doocs-jvm/docs/02-hotspot-jvm-object.md) · [垃圾收集策略与算法](doocs-jvm/docs/03-gc-algorithms.md) · [HotSpot 垃圾收集器](doocs-jvm/docs/04-hotspot-gc.md) · [内存分配与回收策略](doocs-jvm/docs/05-memory-allocation-gc.md) · [JVM 性能调优](doocs-jvm/docs/06-jvm-performance-tuning.md) · [类文件结构](doocs-jvm/docs/07-class-structure.md) · [类加载的时机](doocs-jvm/docs/08-load-class-time.md) · [类加载的过程](doocs-jvm/docs/09-load-class-process.md) · [类加载器](doocs-jvm/docs/10-class-loader.md)

### 6. Java 新特性（Java 8 ~ Java 26）

- **JavaGuide**：[新特性专题入口](JavaGuide/docs/java/new-features/README.md) · [Java 8 常见新特性](JavaGuide/docs/java/new-features/java8-common-new-features.md) · [Java 8 教程翻译](JavaGuide/docs/java/new-features/java8-tutorial-translate.md) · [Java 9](JavaGuide/docs/java/new-features/java9.md) · [Java 10](JavaGuide/docs/java/new-features/java10.md) · [Java 11](JavaGuide/docs/java/new-features/java11.md) · [Java 12-13](JavaGuide/docs/java/new-features/java12-13.md) · [Java 14-15](JavaGuide/docs/java/new-features/java14-15.md) · [Java 16](JavaGuide/docs/java/new-features/java16.md) · [Java 17](JavaGuide/docs/java/new-features/java17.md) · [Java 18](JavaGuide/docs/java/new-features/java18.md) · [Java 19](JavaGuide/docs/java/new-features/java19.md) · [Java 20](JavaGuide/docs/java/new-features/java20.md) · [Java 21](JavaGuide/docs/java/new-features/java21.md) · [Java 22-23](JavaGuide/docs/java/new-features/java22-23.md) · [Java 24](JavaGuide/docs/java/new-features/java24.md) · [Java 25](JavaGuide/docs/java/new-features/java25.md) · [Java 26](JavaGuide/docs/java/new-features/java26.md)
- **Java-Tutorial**：[Java8新特性终极指南](Java-Tutorial/docs/Java/basic/Java8新特性终极指南.md)
- **javacore**：[JDK8 新特性](javacore/docs/01.Java/JavaCore/基础/%5BJavaCore%5DJDK8.md)
- **toBeBetterJavaer**：[Lambda 表达式](toBeBetterJavaer/docs/src/java8/Lambda.md) · [Stream](toBeBetterJavaer/docs/src/java8/stream.md) · [Optional](toBeBetterJavaer/docs/src/java8/optional.md) · [Java 14 新特性](toBeBetterJavaer/docs/src/java8/java14.md)
- **toBeTopJavaer**：`docs/basics/java-basic/` 中有 `Java8.md` / `lambda` 等相关单点条目，见 [Java 基础条目索引](toBeTopJavaer/docs/basics/java-basic/README.md)

### 7. 面试题与自测

- **JavaGuide**：基础 [01](JavaGuide/docs/java/basis/java-basic-questions-01.md)/[02](JavaGuide/docs/java/basis/java-basic-questions-02.md)/[03](JavaGuide/docs/java/basis/java-basic-questions-03.md)、集合 [上](JavaGuide/docs/java/collection/java-collection-questions-01.md)/[下](JavaGuide/docs/java/collection/java-collection-questions-02.md)、并发 [01](JavaGuide/docs/java/concurrent/java-concurrent-questions-01.md)/[02](JavaGuide/docs/java/concurrent/java-concurrent-questions-02.md)/[03](JavaGuide/docs/java/concurrent/java-concurrent-questions-03.md)、JVM [面试题](JavaGuide/docs/java/jvm/jvm-interview-questions.md)
- **javacore**：[面试分册入口](javacore/docs/01.Java/JavaCore/面试/README.md)（基础一/二/三、容器一/二/三、并发一/二/三、虚拟机一/二，共 12 篇）
- **toBeTopJavaer**：[menu.md](toBeTopJavaer/docs/menu.md) 为全书知识清单，可按条目自测
- **toBeBetterJavaer**：[字符串常见问题](toBeBetterJavaer/docs/src/string/equals.md) 等各篇多为面试问答体裁
- **JavaPark**（第二批）：[Java 基础面试知识点](JavaPark/docs/src/interview/20240201-java-basic.md) · [Java 进阶面试知识点（异常/集合/泛型等）](JavaPark/docs/src/interview/20240203-java-advanced.md) · [多线程面试](JavaPark/docs/src/interview/20210629-thread.md) · [异常面试](JavaPark/docs/src/interview/20210528-exception.md)
- **JCSprout**（第二批）：以「生产问题排查 + 原理」为主，见上述 `docs/jvm/` 与 `docs/thread/` 各篇

---

## 三、推荐阅读顺序

1. **建立全景（1~2 天）**：先读 [JavaGuide 的 Java 专题导览](JavaGuide/docs/java/README.md) 或 [javacore 的 JavaCore 入口](javacore/docs/01.Java/JavaCore/README.md)，了解各模块之间的关系。
2. **补齐基础**：以 [JavaGuide Java 基础](JavaGuide/docs/java/basis/README.md) 为主线，配合 [CS-Notes Java 基础](CS-Notes/notes/Java%20基础.md) 和 [toBeBetterJavaer 基础补充](toBeBetterJavaer/docs/src/basic-extra-meal/annotation.md) 查漏；泛型、反射、注解、异常、序列化重点看 **javacore 基础分册** 与 **Java-Tutorial basic**。
3. **集合源码**：先读 [JavaGuide 集合面试题](JavaGuide/docs/java/collection/java-collection-questions-01.md)，再按 `ArrayList → HashMap → LinkedHashMap/ConcurrentHashMap → 阻塞队列` 的顺序读源码文章，配合 [Java-Tutorial 集合详解](Java-Tutorial/docs/Java/collection/Java集合类总结.md)。
4. **并发编程**：通读 [RedSpider1《深入浅出 Java 多线程》](concurrent/SUMMARY.md)（21 篇）打牢基础；再用 [JavaGuide 并发专题](JavaGuide/docs/java/concurrent/README.md) 与 [javacore 并发分册](javacore/docs/01.Java/JavaCore/并发/README.md) 补充虚拟线程、CompletableFuture、线程池最佳实践等现代内容；需要源码细节时看 **Java-Tutorial concurrency**。
5. **IO / NIO**：先看 [JavaGuide IO](JavaGuide/docs/java/io/README.md) 与 [CS-Notes Java IO](CS-Notes/notes/Java%20IO.md)，再读 **Java-Tutorial network/NIO**（BIO/NIO/AIO、Selector、epoll、Netty）和 **toBeBetterJavaer io/nio/socket**。
6. **JVM**：以 [JavaGuide JVM](JavaGuide/docs/java/jvm/README.md) 为主线（内存区域 → 类加载 → GC → 工具 → 调优），结合 [CS-Notes Java 虚拟机](CS-Notes/notes/Java%20虚拟机.md) 和 [javacore JVM 分册](javacore/docs/01.Java/JavaCore/JVM/README.md)；想深入字节码、GC、调优和线上排查，看 **Java-Tutorial JVM** 与 **toBeBetterJavaer jvm**。
7. **新特性**：按 [JavaGuide 新特性](JavaGuide/docs/java/new-features/README.md) 从 Java 8 读到 Java 26，重点掌握 Lambda/Stream/CompletableFuture、Record、sealed、模式匹配、虚拟线程、ZGC 演进等。
8. **面试冲刺**：用 **JavaGuide 各专题面试题**、**javacore 面试分册**、**toBeTopJavaer 知识清单** 做自测，回到对应专题补漏。

---

## 四、目录结构

```
01-java/
├── README.md                 # 本导航
├── SOURCES.md                # 来源清单（commit、许可证、拷贝范围、统计）
├── licenses/                 # 各来源许可证/许可声明
├── JavaGuide/                # docs/java/{basis,collection,concurrent,io,jvm,new-features}
├── CS-Notes/                 # README.md + notes/ 下 Java 核心 8 篇
├── concurrent/               # 《深入浅出 Java 多线程》全书（README/SUMMARY/article）
├── Java-Tutorial/            # ReadMe.md + docs/Java/{basic,collection,concurrency,JVM,network,design-parttern}
├── toBeTopJavaer/            # README.md + docs/{basics,basement,advance,menu.md,_sidebar.md,...}
├── toBeBetterJavaer/         # README.md + docs/src/{overview,basic-grammar,...,thread,jvm}
├── javacore/                 # README.md + docs/01.Java/JavaCore/{基础,容器,IO,并发,JVM,面试}
├── JavaPark/                 # 第二批：README.md + docs/src/{javase,in-action,interview}
├── JCSprout/                 # 第二批：README.md + docs/{collections,thread,jvm}
└── doocs-jvm/                # 第二批：README.md + docs/（10 篇 JVM 专题）
```

---

## 五、许可与使用说明

- 各来源许可证/声明见 [SOURCES.md](SOURCES.md) 与 `licenses/` 目录。
- **未声明许可证**的来源（h2pl/Java-Tutorial、itwanger/toBeBetterJavaer，以及仅 README 声明 GPL 的 hollischuang/toBeTopJavaer）版权归原作者所有，**仅供个人学习参考**，不要用于商业用途或二次分发。
- **CyC2018/CS-Notes** 采用 CC BY-NC-SA 4.0（署名-非商业性使用-相同方式共享），引用或演绎需署名并相同方式共享。
- **Snailclimb/JavaGuide** 为 Apache-2.0，**RedSpider1/concurrent** 为 MIT，**dunwu/javacore** 为 CC BY-SA 4.0；使用/转载时请遵守相应许可并保留署名。
- 第二批补充：**cunyu1943/JavaPark** 为 CC BY 4.0，**crossoverJie/JCSprout** 为 MIT，**doocs/jvm** 为 CC BY-SA 4.0（均已在 `licenses/` 保留许可证文本）。
- 图片未下载到本仓库，Markdown 中的图片链接指向原仓库固定 commit 的 raw 地址；如遇图片无法访问，请以对应原仓库为准。
- 部分来源的根 README 是仓库总目录，可能包含未收录主题（如数据库、Spring、分布式等）的链接，属正常现象；请在本目录内按主题导航阅读。
