# 03 计算机基础：计算机网络 / 操作系统 / Linux / Git
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


本目录收录来自 11 个公开开源仓库的计算机基础**纯文字**学习资料，涵盖：

- **计算机网络**：OSI 与 TCP/IP 五层模型、HTTP/HTTPS、TCP/UDP、Socket、DNS 与常见应用层协议；
- **操作系统**：进程与线程、调度与死锁、内存管理与虚拟内存、文件系统、I/O 与设备管理；
- **Linux 基础与命令**：命令行工具手册、系统运维（systemd / 权限 / 网络 / 日志）、Shell 使用实战；
- **Git**：从入门到原理的系统教程与常用命令速查；
- **C/C++ 与后端基础（可选补充）**：操作系统 / 计算机网络 / 网络编程 / 数据库 / 数据结构等基础知识整理。

所有来源均为公开开源仓库，仅保留 `.md` / `.asc` / `.txt` 文本，未下载任何图片、音视频或 PDF；Markdown/AsciiDoc 中的相对图片链接已统一改写为原仓库固定 commit 的 `raw.githubusercontent.com` 链接（联网可正常显示）。每个来源的许可证见 [`licenses/`](./licenses)，详细来源与 commit 见 [`SOURCES.md`](./SOURCES.md)。

> 第二批补充（2027-01-01）：新增 `billie66/TLCL`《快乐的 Linux 命令行》、`1NiN0/CS-Base`（《小林 x 图解计算机基础》网络/操作系统篇）、`riba2534/TCP-IP-NetworkNote`（《TCP/IP 网络编程》学习笔记）、`huihut/interview`（C/C++ 与后端基础）共 4 个来源，详见下方导航与 [`SOURCES.md`](./SOURCES.md) 的“第二批补充来源”章节。
>
> 本目录当前共 11 个来源、约 9.0MB（纯文本字节数，预算 ≤ 60MB）、1068 个文件（预算 ≤ 9000）。

---

## 一、按主题导航

### 1. 计算机网络

| 资料 | 入口 | 说明 |
| --- | --- | --- |
| CS-Notes 计算机网络系列 | [计算机网络.md](./CS-Notes/notes/计算机网络.md) · [目录](./CS-Notes/notes/计算机网络%20-%20目录.md) | 成体系的图文笔记（图已指向原仓库 raw 链接），按 [概述](./CS-Notes/notes/计算机网络%20-%20概述.md) → [物理层](./CS-Notes/notes/计算机网络%20-%20物理层.md) → [链路层](./CS-Notes/notes/计算机网络%20-%20链路层.md) → [网络层](./CS-Notes/notes/计算机网络%20-%20网络层.md) → [传输层](./CS-Notes/notes/计算机网络%20-%20传输层.md) → [应用层](./CS-Notes/notes/计算机网络%20-%20应用层.md) 组织 |
| CS-Notes HTTP / Socket | [HTTP.md](./CS-Notes/notes/HTTP.md) · [Socket.md](./CS-Notes/notes/Socket.md) | HTTP 报文、状态码、缓存、HTTPS/TLS 握手；Socket 编程基础 |
| Waking-Up 计算机网络 | [Computer Network.md](./Waking-Up/Computer%20Network.md) | 面试问答体：TCP 三次握手/四次挥手、拥塞控制、HTTP/HTTPS、DNS、ARP、Cookie/Session 等常见追问 |
| CS-Xmind-Note 计算机网络 | [计算机网络/README.md](./CS-Xmind-Note/计算机网络/README.md) | 按教材章节（第 1~6 章）整理的思维导图文字大纲，适合快速梳理知识框架；各章 md 在 `计算机网络/第 N 章 …/` 目录下 |
| 图解网络（CS-Base，第二批补充） | [network/README.md](./CS-Base/network/README.md) | 《小林 x 图解计算机基础 · 图解网络》原创文章：基础篇（[TCP/IP 网络模型](./CS-Base/network/1_base/tcp_ip_model.md)、[键入网址到网页显示](./CS-Base/network/1_base/what_happen_url.md)、[Linux 如何收发网络包](./CS-Base/network/1_base/how_os_deal_network_package.md)）、HTTP 篇（[HTTP 面试题](./CS-Base/network/2_http/http_interview.md)、[HTTPS RSA](./CS-Base/network/2_http/https_rsa.md)、[HTTPS ECDHE](./CS-Base/network/2_http/https_ecdhe.md)、[HTTP/2](./CS-Base/network/2_http/http2.md)、[HTTP/3](./CS-Base/network/2_http/http3.md)、[RPC](./CS-Base/network/2_http/http_rpc.md)、[WebSocket](./CS-Base/network/2_http/http_websocket.md)）、TCP 篇（[三次握手与四次挥手面试题](./CS-Base/network/3_tcp/tcp_interview.md)、[重传/滑动窗口/流量控制/拥塞控制](./CS-Base/network/3_tcp/tcp_feature.md)、[抓包分析](./CS-Base/network/3_tcp/tcp_tcpdump.md)、[半连接/全连接队列](./CS-Base/network/3_tcp/tcp_queue.md)、[TCP 优化](./CS-Base/network/3_tcp/tcp_optimize.md)、[QUIC/UDP 可靠传输](./CS-Base/network/3_tcp/quic.md) 等 23 篇）、IP 篇（[IP 基础知识全家桶](./CS-Base/network/4_ip/ip_base.md)、[ping 原理](./CS-Base/network/4_ip/ping.md)、[127.0.0.1 能 ping 通吗](./CS-Base/network/4_ip/ping_lo.md)） |
| TCP/IP 网络编程学习笔记（第二批补充） | [README.md](./TCP-IP-NetworkNote/README.md) | 《TCP/IP 网络编程》（韩 · 尹圣雨）中文学习笔记，共 19 章：从 [第 1 章 理解网络编程和套接字](./TCP-IP-NetworkNote/ch01/README.md)、[第 4 章 基于 TCP 的服务端/客户端](./TCP-IP-NetworkNote/ch04/README.md)、[第 12 章 I/O 复用](./TCP-IP-NetworkNote/ch12/README.md)、[第 17 章 epoll](./TCP-IP-NetworkNote/ch17/README.md) 到 [第 18 章 多线程服务器](./TCP-IP-NetworkNote/ch18/README.md)、[第 24 章 制作 HTTP 服务器](./TCP-IP-NetworkNote/ch24/README.md)；偏 Linux Socket 编程实战（仅笔记文字，示例 C 源码未收） |

> 说明：本目录**没有**单独的 DNS 专著，DNS 相关内容见 CS-Notes 应用层笔记的“域名系统 DNS”小节、Waking-Up 网络篇的 DNS 问答、CS-Xmind-Note 第 6 章应用层大纲，以及图解网络 [第 8 章 域名及网络地址](./TCP-IP-NetworkNote/ch08/README.md)。

### 2. 操作系统

| 资料 | 入口 | 说明 |
| --- | --- | --- |
| CS-Notes 计算机操作系统系列 | [计算机操作系统.md](./CS-Notes/notes/计算机操作系统.md) · [目录](./CS-Notes/notes/计算机操作系统%20-%20目录.md) | [概述](./CS-Notes/notes/计算机操作系统%20-%20概述.md)、[进程管理](./CS-Notes/notes/计算机操作系统%20-%20进程管理.md)、[进程管理进阶](./CS-Notes/notes/计算机操作系统%20-%20进程管理%20-%20进阶.md)、[死锁](./CS-Notes/notes/计算机操作系统%20-%20死锁.md)、[内存管理](./CS-Notes/notes/计算机操作系统%20-%20内存管理.md)、[设备管理](./CS-Notes/notes/计算机操作系统%20-%20设备管理.md)、[链接](./CS-Notes/notes/计算机操作系统%20-%20链接.md) |
| Waking-Up 操作系统 | [Operating Systems.md](./Waking-Up/Operating%20Systems.md) | 面试问答体：进程/线程、调度算法、死锁、虚拟内存、分页分段、I/O 模型等 |
| CS-Xmind-Note 操作系统 | [操作系统/计算机操作系统.md](./CS-Xmind-Note/操作系统/计算机操作系统.md) | 按教材章节（引论、进程描述与控制、处理机调度与死锁、存储器管理、虚拟存储器、输入输出系统、文件管理）梳理的框架大纲 |
| 图解操作系统（CS-Base，第二批补充） | [os/README.md](./CS-Base/os/README.md) | 《小林 x 图解计算机基础 · 图解操作系统》原创文章：硬件篇（[CPU 如何运行](./CS-Base/os/1_hardware/how_cpu_run.md)、[CPU MESI 缓存一致性](./CS-Base/os/1_hardware/cpu_mesi.md)、[软中断](./CS-Base/os/1_hardware/soft_interrupt.md)、[存储系统](./CS-Base/os/1_hardware/storage.md)）、内存篇（[虚拟内存](./CS-Base/os/3_memory/vmem.md)、[malloc](./CS-Base/os/3_memory/malloc.md)、[内存回收](./CS-Base/os/3_memory/mem_reclaim.md)、[LRU 缓存](./CS-Base/os/3_memory/cache_lru.md)）、进程篇（[进程、线程基础](./CS-Base/os/4_process/process_base.md)、[进程间通信](./CS-Base/os/4_process/process_commu.md)、[多线程同步](./CS-Base/os/4_process/multithread_sync.md)、[死锁](./CS-Base/os/4_process/deadlock.md)、[锁优化](./CS-Base/os/4_process/pessim_and_optimi_lock.md)）、[调度](./CS-Base/os/5_schedule/schedule.md)、[文件系统](./CS-Base/os/6_file_system/file_system.md)、[PageCache](./CS-Base/os/6_file_system/pagecache.md)、设备篇（[设备管理](./CS-Base/os/7_device/device.md)）、网络系统篇（[select/poll/epoll](./CS-Base/os/8_network_system/selete_poll_epoll.md)、[Reactor](./CS-Base/os/8_network_system/reactor.md)、[零拷贝](./CS-Base/os/8_network_system/zero_copy.md)、[Hash](./CS-Base/os/8_network_system/hash.md)） |

### 3. Linux 基础与命令

| 资料 | 入口 | 说明 |
| --- | --- | --- |
| CS-Notes Linux 基础 | [Linux.md](./CS-Notes/notes/Linux.md) | Linux 目录结构、文件权限、常用命令、进程与网络、磁盘管理等速览 |
| linux-command 命令手册 | [README.md](./linux-command/README.md)（全量命令索引） | 624 个 Linux 命令的用法详解，按 `command/<命令>.md` 存放。常用入口示例：[ls](./linux-command/command/ls.md)、[cd](./linux-command/command/cd.md)、[grep](./linux-command/command/grep.md)、[sed](./linux-command/command/sed.md)、[awk](./linux-command/command/awk.md)、[find](./linux-command/command/find.md)、[chmod](./linux-command/command/chmod.md)、[chown](./linux-command/command/chown.md)、[tar](./linux-command/command/tar.md)、[ps](./linux-command/command/ps.md)、[top](./linux-command/command/top.md)、[df](./linux-command/command/df.md)、[du](./linux-command/command/du.md)、[free](./linux-command/command/free.md)、[systemctl](./linux-command/command/systemctl.md)、[ip](./linux-command/command/ip.md)、[ping](./linux-command/command/ping.md)、[ss](./linux-command/command/ss.md)、[netstat](./linux-command/command/netstat.md)、[curl](./linux-command/command/curl.md)、[ssh](./linux-command/command/ssh.md)、[scp](./linux-command/command/scp.md)、[rsync](./linux-command/command/rsync.md)、[man](./linux-command/command/man.md) |
| linux-tutorial 中文 Linux 教程 | [README.md](./linux-tutorial/README.md) · [docs/README.md](./linux-tutorial/docs/README.md) | 系统教程：命令行工具（[cli](./linux-tutorial/docs/linux/cli/README.md)：grep/free/top/vmstat/iostat/iotop/scp 等）、运维（[ops](./linux-tutorial/docs/linux/ops/README.md)：systemd、crontab、iptables、firewalld、ntp、samba、vim、zsh）、软件安装与 Docker/K8s 入门 |
| Missing Semester 中文版 | [index.md](./missing-semester-cn/index.md) | MIT 课程中文翻译：Shell 与命令行基本功。重点讲义：[Shell 基础](./missing-semester-cn/_2020/course-shell.md)、[命令行环境](./missing-semester-cn/_2020/command-line.md)、[Shell 工具与脚本](./missing-semester-cn/_2020/shell-tools.md)、[调试与性能分析](./missing-semester-cn/_2020/debugging-profiling.md)、[安全与密钥](./missing-semester-cn/_2020/security.md)；另有 2019/2026 版讲义，2026 版索引见 [\_2026/index.md](./missing-semester-cn/_2026/index.md) |
| 《快乐的 Linux 命令行》TLCL（第二批补充） | [README.md](./TLCL/README.md) · [第 1 章 引言](./TLCL/book/chap01.md) | The Linux Command Line（William E. Shotts, Jr.）中文译本《快乐的 Linux 命令行》，中英对照，共 37 章：Shell 入门（[什么是 shell](./TLCL/book/chap02.md)、[文件系统跳转](./TLCL/book/chap03.md)、[操作文件和目录](./TLCL/book/chap05.md)、[重定向](./TLCL/book/chap07.md)、[权限](./TLCL/book/chap10.md)、[进程](./TLCL/book/chap11.md)）、[vi 简介](./TLCL/book/chap13.md)、[软件包管理](./TLCL/book/chap15.md)、[网络系统](./TLCL/book/chap17.md)、[查找文件](./TLCL/book/chap18.md)、[正则表达式](./TLCL/book/chap20.md)、[文本处理](./TLCL/book/chap21.md)、[编译程序](./TLCL/book/chap24.md)、Shell 脚本编程（[编写第一个 Shell 脚本](./TLCL/book/chap25.md) → [流程控制](./TLCL/book/chap28.md) → [位置参数](./TLCL/book/chap33.md) → [数组](./TLCL/book/chap36.md)） |

> 分工建议：`linux-command` 当“字典”按需查单个命令；`linux-tutorial` 当“教程”系统学习命令行与运维；`missing-semester-cn` 当“课程”跟着练 Shell 与工具链；`TLCL` 当“书”从零通读 Linux 命令行与 Shell 脚本。

### 4. Git

| 资料 | 入口 | 说明 |
| --- | --- | --- |
| Pro Git 第二版（中文） | [README.asc](./progit2-zh/README.asc) · [第 1 章 起步](./progit2-zh/ch01-getting-started.asc) ~ [第 10 章 Git 内部原理](./progit2-zh/ch10-git-internals.asc) | 最权威的 Git 中文系统教程（AsciiDoc 原格式）：[ch02 基础](./progit2-zh/ch02-git-basics-chapter.asc)、[ch03 分支](./progit2-zh/ch03-git-branching.asc)、[ch04 服务器](./progit2-zh/ch04-git-on-the-server.asc)、[ch05 分布式](./progit2-zh/ch05-distributed-git.asc)、[ch06 GitHub](./progit2-zh/ch06-github.asc)、[ch07 工具](./progit2-zh/ch07-git-tools.asc)、[ch08 自定义](./progit2-zh/ch08-customizing-git.asc)、[ch09 其他系统](./progit2-zh/ch09-git-and-other-systems.asc)、[ch10 内部原理](./progit2-zh/ch10-git-internals.asc)，附录见 [A](./progit2-zh/A-git-in-other-environments.asc)、[B](./progit2-zh/B-embedding-git-in-your-applications.asc)、[C 命令速查](./progit2-zh/C-git-commands.asc) |
| CS-Notes Git 速览 | [Git.md](./CS-Notes/notes/Git.md) | 常用命令、分支与远程操作、Git 工作流速查 |
| Waking-Up Git 与命令行 | [Git-ComdLine-REST.md](./Waking-Up/Git-ComdLine-REST.md) | 面试向的 Git 命令/REST 常见问答 |
| Missing Semester 版本控制 | [version-control.md](./missing-semester-cn/_2020/version-control.md) | 从零讲解 Git 的数据模型与日常操作，适合配合 Pro Git 入门；2026 版见 [\_2026/version-control.md](./missing-semester-cn/_2026/version-control.md) |

### 5. C/C++ 与后端基础（可选补充，第二批新增）

| 资料 | 入口 | 说明 |
| --- | --- | --- |
| huihut/interview | [README.md](./huihut-interview/README.md) | 面向 C/C++ 方向校招的基础知识总结（CC BY-NC-SA 4.0）：C/C++ 语言（const / static / 内存 / 多态等）、[STL 容器速查](./huihut-interview/STL/README.md)、[STL 详细文档](./huihut-interview/STL/STL.md)、数据结构、算法与 [经典问题](./huihut-interview/Problems/KnapsackProblem/README.md)、**操作系统**、**计算机网络**、**网络编程**、**数据库**、[设计模式](./huihut-interview/DesignPattern/README.md)、链接装载库（编译链接、内存布局）等章节均在同一 README 内；另含 [English 版](./huihut-interview/README_en.md) |

> 该来源主线是 C/C++ 校招，网络/OS/数据库为其章节之一，故作为**可选补充**放在此处；纯网络/OS 系统学习建议优先用 `CS-Base`、`CS-Notes`、`Waking-Up`。

---

## 二、来源列表

| 来源 | 语言 | 简介 | 入口 | 文件数 | 大小 | License |
| --- | --- | --- | --- | ---: | ---: | --- |
| [CyC2018/CS-Notes](./CS-Notes/README.md) | 中文 | 高星计算机基础笔记，本目录只收网络/OS/Linux/HTTP/Socket/Git 部分 | [CS-Notes/README.md](./CS-Notes/README.md) | 22 | 482KB | CC BY-NC-SA 4.0（README 声明，无独立 LICENSE） |
| [wolverinn/Waking-Up](./Waking-Up/README.md) | 中文 | 计算机基础校招面试问答（网络/OS/DB/设计模式/Git/Python） | [Waking-Up/README.md](./Waking-Up/README.md) | 8 | 228KB | GPL-3.0 |
| [SSHeRun/CS-Xmind-Note](./CS-Xmind-Note/README.md) | 中文 | 思维导图配套文字大纲（网络、操作系统） | [CS-Xmind-Note/README.md](./CS-Xmind-Note/README.md) | 17 | 344KB | Apache-2.0 |
| [jaywcjlove/linux-command](./linux-command/README.md) | 中文 | Linux 命令手册（624 个命令） | [linux-command/README.md](./linux-command/README.md) | 629 | 1.74MB | MIT |
| [progit/progit2-zh](./progit2-zh/README.asc) | 中文 | 《Pro Git》第二版简体中文（AsciiDoc） | [progit2-zh/README.asc](./progit2-zh/README.asc) | 112 | 907KB | CC BY-NC-SA 3.0 |
| [missing-semester-cn/missing-semester-cn.github.io](./missing-semester-cn/README.md) | 中文 | MIT Missing Semester 中文版（Shell/命令行/Git/调试） | [missing-semester-cn/index.md](./missing-semester-cn/index.md) | 43 | 620KB | CC BY-NC-SA 4.0 |
| [dunwu/linux-tutorial](./linux-tutorial/README.md) | 中文 | 中文 Linux 教程（命令、运维、软件、Docker/K8s） | [linux-tutorial/README.md](./linux-tutorial/README.md) | 69 | 537KB | CC BY-SA 4.0 |
| [billie66/TLCL](./TLCL/README.md)（第二批） | 中英对照 | 《快乐的 Linux 命令行》中文译本（37 章，gh-pages 分支） | [TLCL/README.md](./TLCL/README.md) | 39 | 1.37MB | 未声明许可证（仅供个人学习，版权归原作者） |
| [1NiN0/CS-Base](./CS-Base/README.md)（第二批） | 中文 | 小林coding《图解网络》《图解操作系统》文章源文件（镜像仓库） | [CS-Base/network/README.md](./CS-Base/network/README.md) | 79 | 1.47MB | 未声明许可证（原作者原创文章，转载需授权） |
| [riba2534/TCP-IP-NetworkNote](./TCP-IP-NetworkNote/README.md)（第二批） | 中文 | 《TCP/IP 网络编程》19 章学习笔记（Socket / epoll / 多线程） | [TCP-IP-NetworkNote/README.md](./TCP-IP-NetworkNote/README.md) | 20 | 552KB | README 标注 MIT（仓库无 LICENSE 文件） |
| [huihut/interview](./huihut-interview/README.md)（第二批，可选） | 中文 | C/C++ 校招知识总结（含 OS / 网络 / 数据库 / 数据结构章节） | [huihut-interview/README.md](./huihut-interview/README.md) | 17 | 758KB | CC BY-NC-SA 4.0 |

> 入口列的链接为各来源在自己目录内的入口文件（README/索引）；原仓库地址、commit SHA、拷贝范围与取舍说明见 [`SOURCES.md`](./SOURCES.md)。

---

## 三、阅读顺序建议

### 路线 A：校招 / 面试速成（约 1~2 周）

1. **搭建框架**：`CS-Xmind-Note` 网络 6 章 + 操作系统 7 章大纲，先知道每章考什么（[网络 README](./CS-Xmind-Note/计算机网络/README.md)、[OS 总览](./CS-Xmind-Note/操作系统/计算机操作系统.md)）。
2. **逐章补细节**：`CS-Notes` [计算机网络](./CS-Notes/notes/计算机网络.md)（概述→物理层→链路层→网络层→传输层→应用层）与 [计算机操作系统](./CS-Notes/notes/计算机操作系统.md)（概述→进程→进阶→死锁→内存→设备→链接）。
3. **面试问答打磨**：`Waking-Up` [Computer Network](./Waking-Up/Computer%20Network.md) 与 [Operating Systems](./Waking-Up/Operating%20Systems.md)，以“问题 + follow-up”自测。
4. **图解加深（第二批）**：`CS-Base` [图解网络 HTTP 面试题](./CS-Base/network/2_http/http_interview.md)、[TCP 三次握手四次挥手](./CS-Base/network/3_tcp/tcp_interview.md)、[图解 OS 虚拟内存](./CS-Base/os/3_memory/vmem.md)、[select/poll/epoll](./CS-Base/os/8_network_system/selete_poll_epoll.md) 与 [零拷贝](./CS-Base/os/8_network_system/zero_copy.md)，把高频追问串起来。
5. **专项收尾**：[HTTP.md](./CS-Notes/notes/HTTP.md)（HTTPS、缓存、状态码）、[Socket.md](./CS-Notes/notes/Socket.md)；随时查 [linux-command README](./linux-command/README.md)。
6. **Git 速查**：[CS-Notes Git.md](./CS-Notes/notes/Git.md) → [Waking-Up Git 篇](./Waking-Up/Git-ComdLine-REST.md)。

### 路线 B：从零系统打基础（约 3~4 周）

1. **Linux / 命令行入门**：Missing Semester 中文版 [Shell 基础](./missing-semester-cn/_2020/course-shell.md) → [命令行环境](./missing-semester-cn/_2020/command-line.md) → [Shell 工具](./missing-semester-cn/_2020/shell-tools.md) → [调试与性能分析](./missing-semester-cn/_2020/debugging-profiling.md)；想系统读“书”可配 `TLCL` [第 1 章 引言](./TLCL/book/chap01.md) → [第 2 章 什么是 shell](./TLCL/book/chap02.md) → … → [第 24 章 编译程序](./TLCL/book/chap24.md)（Shell 脚本部分见 [第 25 章](./TLCL/book/chap25.md) 起）。
2. **Linux 系统教程**：`linux-tutorial` 的命令行工具（[cli](./linux-tutorial/docs/linux/cli/README.md)）与运维（[ops](./linux-tutorial/docs/linux/ops/README.md)），遇到不认识的命令查 [linux-command](./linux-command/README.md)。
3. **Git 系统学习**：Missing Semester [版本控制](./missing-semester-cn/_2020/version-control.md) → Pro Git [ch01 起步](./progit2-zh/ch01-getting-started.asc) → [ch02 基础](./progit2-zh/ch02-git-basics-chapter.asc) → [ch03 分支](./progit2-zh/ch03-git-branching.asc) → 按需阅读 ch05~ch10 与 [附录 C 命令速查](./progit2-zh/C-git-commands.asc)。
4. **计算机网络**：`CS-Notes` 网络系列通读 → `CS-Base` [图解网络](./CS-Base/network/README.md) 按“基础 → HTTP → TCP → IP”推进 → `CS-Xmind-Note` 对照复习 → `Waking-Up` 自测；想练 Socket 编程再读 `TCP-IP-NetworkNote`（[第 1 章](./TCP-IP-NetworkNote/ch01/README.md) 起）。
5. **操作系统**：`CS-Xmind-Note` 大纲 → `CS-Notes` OS 系列 → `CS-Base` [图解操作系统](./CS-Base/os/README.md)（硬件 → 内存 → 进程 → 调度 → 文件系统 → 网络系统）→ `Waking-Up` OS 篇自测。
6. **C/C++ 基础（可选）**：`huihut/interview` [README](./huihut-interview/README.md) 的系统/网络/数据库章节。

### 路线 C：日常查阅

- 查命令：[linux-command/README.md](./linux-command/README.md)（索引）→ 对应 `command/<命令>.md`。
- 查 HTTP 细节：[CS-Notes/notes/HTTP.md](./CS-Notes/notes/HTTP.md)。
- 查 Git 操作：[Pro Git 附录 C](./progit2-zh/C-git-commands.asc)、[CS-Notes Git.md](./CS-Notes/notes/Git.md)。
- 查 Linux 运维配置：[linux-tutorial/docs/linux/ops/README.md](./linux-tutorial/docs/linux/ops/README.md)。
- 查“为什么是这样”的图解原理：[CS-Base/network/README.md](./CS-Base/network/README.md) · [CS-Base/os/README.md](./CS-Base/os/README.md)。
- 查 Socket 函数与 I/O 模型：[TCP-IP-NetworkNote/README.md](./TCP-IP-NetworkNote/README.md)。

---

## 四、目录结构与文件统计

```text
03-cs-basics/
├── README.md                 # 本导航
├── SOURCES.md                # 来源清单（commit / license / 范围 / 取舍）
├── licenses/                 # 各来源许可证文本 / 许可说明（11 份）
├── CS-Notes/                 # CyC2018/CS-Notes（仅网络/OS/Linux/HTTP/Socket/Git）
├── Waking-Up/                # wolverinn/Waking-Up
├── CS-Xmind-Note/            # SSHeRun/CS-Xmind-Note（仅网络/操作系统 md）
├── linux-command/            # jaywcjlove/linux-command（command/*.md 全量）
├── progit2-zh/               # progit/progit2-zh（AsciiDoc 原格式）
├── missing-semester-cn/      # MIT Missing Semester 中文版
├── linux-tutorial/           # dunwu/linux-tutorial
├── TLCL/                     # billie66/TLCL《快乐的 Linux 命令行》（第二批）
├── CS-Base/                  # 1NiN0/CS-Base 图解网络 + 图解操作系统 + cs_learn 学习路线（第二批）
├── TCP-IP-NetworkNote/       # riba2534/TCP-IP-NetworkNote 19 章笔记（第二批）
└── huihut-interview/         # huihut/interview C/C++ 与后端基础（第二批，可选）
```

| 项目 | 数值 |
| --- | --- |
| 来源数 | 11（第一批 7 + 第二批 4） |
| Markdown 文件 | 944（含本 README、SOURCES.md 及 `licenses/` 下 1 篇 `.md` 许可说明） |
| AsciiDoc 文件 | 110（Pro Git） |
| 许可证文本 / 说明 | 19（`licenses/` 11 份 + 各来源目录内 8 份：Waking-Up、CS-Xmind-Note、huihut-interview、linux-command、linux-tutorial、missing-semester-cn/license.md、progit2-zh 的 `LICENSE.asc` 与 `book/license.asc`） |
| 总文件数 | 1068（预算 ≤ 9000） |
| 总大小 | 约 9.0MB 纯文本（预算 ≤ 60MB） |

## 五、使用与版权提醒

- 本目录仅为个人学习整理，不包含任何图片、音视频、PDF 或二进制文件；引用/转载内容请保留原作者署名。
- 第一批：`CS-Notes`（CC BY-NC-SA 4.0）、`progit2-zh`（CC BY-NC-SA 3.0）、`missing-semester-cn`（CC BY-NC-SA 4.0）为**非商业**许可；`Waking-Up` 为 GPL-3.0；`CS-Xmind-Note` 为 Apache-2.0；`linux-command` 为 MIT；`linux-tutorial` 为 CC BY-SA 4.0。
- 第二批：`TLCL`（原仓库未声明许可证，译本版权归译者/原作者）、`CS-Base`（原仓库未声明许可证，文章为小林coding 公众号原创，转载需授权）、`TCP-IP-NetworkNote`（README 标注 MIT，无独立 LICENSE 文件）、`huihut/interview`（CC BY-NC-SA 4.0，**非商业**）。详见 [`licenses/`](./licenses) 下对应说明。
- 文本中的图片链接指向原仓库固定 commit 的 raw 地址（CS-Base 与 huihut/interview 原文本身使用 CDN / Gitee 绝对链接），离线时无法显示图片，不影响文字阅读。
