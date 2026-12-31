# 来源清单（03-cs-basics）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


本目录收录计算机网络、操作系统、Linux 基础与命令、Git 等计算机基础文字资料，全部来自公开开源仓库，仅收集纯文本（`.md` / `.asc`），不包含任何图片、音视频、PDF 或二进制文件。文中相对图片链接已改写为指向原仓库固定 commit 的 `raw.githubusercontent.com` 链接。

## 汇总表

| 仓库 | 链接 | commit | License | 拷贝范围 | 文件数 | 大小 | 备注 |
| --- | --- | --- | --- | --- | ---: | ---: | --- |
| `CyC2018/CS-Notes` | https://github.com/CyC2018/CS-Notes | `fee5d2f7394c75bd5fb61b110c05a12a1b64c30c` | CC BY-NC-SA 4.0（仅 README 声明，无独立 LICENSE 文件） | `README.md`、`notes/` 下 计算机网络 / 计算机操作系统 / HTTP / Socket / Linux / Git 共 21 篇 | 22 | 548KB | 原仓库其余 notes（Java、算法、数据库等）不在本主题范围，未收录 |
| `wolverinn/Waking-Up` | https://github.com/wolverinn/Waking-Up | `cf692b53e1b3d1b740a97dab0e4e71db801daf33` | GPL-3.0 | 全部 `*.md`（7 篇）+ `LICENSE` | 8 | 248KB | 计算机基础面试问答：计算机网络、操作系统、数据库、设计模式、Git/命令行/REST、Python |
| `SSHeRun/CS-Xmind-Note` | https://github.com/SSHeRun/CS-Xmind-Note | `29ce2c01e05d3a6cb2ed63a132e3b1c5c5d0d638` | Apache-2.0 | `README.md`、`计算机网络/`（7 篇）、`操作系统/`（8 篇）+ `LICENSE` | 17 | 436KB | 原仓库主体是 `.xmind` 思维导图与导出 PNG，但每个导图均附带同名 `.md` 文字大纲，故只收 md；信息安全/数据库/数据结构/计算机组成原理等目录不在本主题范围，未收录 |
| `jaywcjlove/linux-command` | https://github.com/jaywcjlove/linux-command | `6622aa14c85669dc70f372d5bfd05a306afdc965` | MIT | `command/*.md`（624 篇命令手册）、`README.md`、`CONTRIBUTING.md`、`k8s/**/README.md`（2 篇）+ `LICENSE` | 629 | 3.4MB | Linux 命令大全，命令数量在预算内（总量 ≤ 40MB、文件数 ≤ 4000），故全量保留未精简 |
| `progit/progit2-zh` | https://github.com/progit/progit2-zh | `ff9895f47bcf3e90b9ea838adc171e889983d79c` | CC BY-NC-SA 3.0 | 全部 `*.asc`（110 个，含根目录 10 章、附录 A/B/C、`book/` 下各节）+ `CONTRIBUTING.md`、`TRANSLATING.md` | 112 | 1.3MB | 《Pro Git》第二版简体中文，保留 AsciiDoc 原格式；`image::` 相对图片路径已改写为固定 commit 的 raw 链接 |
| `missing-semester-cn/missing-semester-cn.github.io` | https://github.com/missing-semester-cn/missing-semester-cn.github.io | `fa994facd3556a6f1b71a0e844e8a46d75cab7ff` | CC BY-NC-SA 4.0（见 `license.md`） | 全部 `*.md`（43 篇：`_2019/`、`_2020/`、`_2026/` 课程讲义 + 根目录说明） | 43 | 728KB | MIT “Missing Semester” 中文版，覆盖 Shell、命令行环境、版本控制(Git)、调试与性能分析、安全等；为可选项补充来源 |
| `dunwu/linux-tutorial` | https://github.com/dunwu/linux-tutorial | `b672dd04296093c4a525bb6682f3f41b8afcbbd7` | CC BY-SA 4.0 | 全部 `*.md`（68 篇：`docs/linux/`、`docs/docker/`、`docs/mac/`、`codes/**/README.md`）+ `LICENSE` | 69 | 756KB | 中文 Linux 教程：命令行工具、运维（systemd/iptables/crontab/firewalld/vim/zsh）、Docker 等；为可选项补充来源 |
| `licenses/` | — | — | — | 7 份许可证 / 许可说明文件 | 7 | 88KB | 各来源 LICENSE 汇总，命名 `owner__repo-LICENSE` |

**合计**：7 个来源 + `licenses/`，共 907 个文件、约 7.3MB；加上本目录的 `README.md` 与 `SOURCES.md` 后共 909 个文件、约 7.4MB。

## 详细说明

### 1. CyC2018/CS-Notes
- 克隆时间：2026-12-31（收集时 HEAD 如上）
- 收录文件（`CS-Notes/notes/`）：
  - 计算机网络：`计算机网络.md`、`计算机网络 - 目录.md`、`计算机网络 - 概述.md`、`计算机网络 - 物理层.md`、`计算机网络 - 链路层.md`、`计算机网络 - 网络层.md`、`计算机网络 - 传输层.md`、`计算机网络 - 应用层.md`
  - 操作系统：`计算机操作系统.md`、`计算机操作系统 - 目录.md`、`计算机操作系统 - 概述.md`、`计算机操作系统 - 进程管理.md`、`计算机操作系统 - 进程管理 - 进阶.md`、`计算机操作系统 - 死锁.md`、`计算机操作系统 - 内存管理.md`、`计算机操作系统 - 设备管理.md`、`计算机操作系统 - 链接.md`
  - 其他：`HTTP.md`、`Socket.md`、`Linux.md`、`Git.md`
- 图片：原笔记中的 `notes/pics/*.png` 等相对路径已改写为 `https://raw.githubusercontent.com/CyC2018/CS-Notes/fee5d2f7394c75bd5fb61b110c05a12a1b64c30c/...`，不下载图片。
- 关于许可证：仓库根目录无独立 LICENSE 文件，README 的 “License” 小节声明为 CC BY-NC-SA 4.0，详见 `licenses/CyC2018__CS-Notes-LICENSE.md`。

### 2. wolverinn/Waking-Up
- 收录：`README.md`、`Computer Network.md`、`Operating Systems.md`、`Database.md`、`Design Pattern.md`、`Git-ComdLine-REST.md`、`Python Handbook.md`、`LICENSE`。
- 其中 `Database.md`、`Design Pattern.md`、`Python Handbook.md` 虽非本目录四大主题，但属于同一份计算机基础面试笔记，且体量很小（合计 < 100KB），一并保留便于上下文阅读；如不需要可直接忽略。
- README 中的 `_v_images/...` 图片引用已改写为固定 commit 的 raw 链接。

### 3. SSHeRun/CS-Xmind-Note
- 说明：原仓库主要载体是 `.xmind` 思维导图及其导出的 `.png`、少量 `.pdf`（数据结构）。按“只要文字”的约束，不收录 xmind/png/pdf，只收录同名 `.md` 文字大纲（Markdown 层级列表），内容为教材知识点提纲，可读性尚可，适合快速梳理框架。
- 收录：根 `README.md`、`计算机网络/`（README + 6 章）、`操作系统/`（计算机操作系统.md + 7 章）、`LICENSE`。
- 未收录：`信息安全/`、`数据库/`、`数据结构/`、`计算机组成原理/`（超出本主题范围，且数据结构仅有 PDF 无 md）。
- 原 markdown 内的图片引用为 GitHub 绝对链接，未做改动。

### 4. jaywcjlove/linux-command
- 收录：`command/` 下 624 个命令说明 md、`README.md`（命令索引表）、`CONTRIBUTING.md`、`k8s/README.md`、`k8s/helm/charts/linux-command/README.md`、`LICENSE`。
- 取舍：全部命令 md 总计约 3.4MB，远低于 40MB 预算、文件数也在 4000 以内，故未精简；`README.md` 中即为全部命令的索引，可按需查阅。

### 5. progit/progit2-zh
- 收录：根目录 `ch01-getting-started.asc` ~ `ch10-git-internals.asc`、`A/B/C` 附录、`index.asc`、`progit.asc`、`LICENSE.asc`、`README.asc`、`TRANSLATION_NOTES.asc`，以及 `book/` 下 92 个章节片段 `.asc`、`CONTRIBUTING.md`、`TRANSLATING.md`。
- 格式说明：本书使用 **AsciiDoc（`.asc`）** 而非 Markdown，原样保留。章节文件通过 `include::book/...` 引用片段，若用本地 Asciidoctor 构建可直接阅读；也可直接按 `chXX-*.asc` + 对应 `book/` 片段阅读。
- 图片：189 处 `image::images/...` / `image::book/cover.png` 相对路径已替换为 `https://raw.githubusercontent.com/progit/progit2-zh/ff9895f47bcf3e90b9ea838adc171e889983d79c/...`，未下载图片。
- 许可证：CC BY-NC-SA 3.0（原 `LICENSE.asc` 已复制为 `licenses/progit__progit2-zh-LICENSE`），非商业使用、署名、相同方式共享。

### 6. missing-semester-cn（补充来源）
- 说明：MIT “The Missing Semester of Your CS Education” 中文翻译站点源码，课程讲义为 md，覆盖 Shell、命令行环境、Git/版本控制、数据整理、调试与性能分析、元编程、安全、打包发布等，是 Linux 命令行与 Git 实践的最佳入门补充。
- 收录：`README.md`、`index.md`、`about.md`、`past.md`、`license.md`，以及 `_2019/`、`_2020/`、`_2026/` 三个年份的全部讲义 md。
- 许可证：CC BY-NC-SA 4.0（原 `license.md` 复制为 `licenses/missing-semester-cn__missing-semester-cn-LICENSE.md`）。
- 说明：页面含 Jekyll front matter，直接阅读 md 不影响正文；原相对链接极少，均为站内讲义链接。

### 7. dunwu/linux-tutorial（补充来源）
- 收录：根 `README.md`、`LICENSE`、`docs/` 下全部 md（`docs/linux/cli`、`docs/linux/ops`、`docs/linux/soft`、`docs/docker`、`docs/mac`）及 `codes/**/README.md`。
- 内容：Linux 常用命令（grep/top/vmstat/iostat/iotop/free/scp 等）、运维（systemd、crontab、iptables、firewalld、ntp、samba、vim、zsh）、软件安装（JDK/Maven/MySQL/Redis/Kafka/Elasticsearch 等）、Docker 与 Kubernetes 入门。与 `linux-command` 的命令手册形成“手册字典 + 系统教程”的互补。
- 许可证：CC BY-SA 4.0。

## 未收录 / 放弃的候选

| 候选 | 原因 |
| --- | --- |
| CS-Notes 的其他目录（Java、算法、数据库、Redis、MySQL、Spring、系统设计、工具等） | 超出本目录“计算机基础（网络/OS/Linux/Git）”主题，交由其他主题目录负责 |
| CS-Xmind-Note 的 `信息安全/`、`数据库/`、`数据结构/`、`计算机组成原理/` | 超出本主题；`数据结构/` 仅提供 `.pdf` 与 `.xmind`、`.png`，无文字版 |
| 各类 PDF 电子书 / 视频课程 | 按约束不收录任何 PDF、音视频、二进制 |

## 版权与使用提醒

- 各来源版权归原作者所有；其中 `progit2-zh`（CC BY-NC-SA 3.0）、`CS-Notes`（CC BY-NC-SA 4.0）、`missing-semester-cn`（CC BY-NC-SA 4.0）为**非商业性**许可，`linux-tutorial` 为 CC BY-SA 4.0，`Waking-Up` 为 GPL-3.0，`CS-Xmind-Note` 为 Apache-2.0，`linux-command` 为 MIT。
- 本目录仅为个人学习整理之用，转载/引用请保留署名并遵守对应许可证；`CyC2018/CS-Notes` 原仓库无独立 LICENSE 文件，仅在 README 中声明许可，版权归原作者。

---

# 第二批补充来源（2027-01-01）

本批次新增 4 个来源，仍只收纯文本（`.md` / `.txt`），不下载图片与二进制；收集时均以 `git clone --depth 1 --filter=blob:none --sparse` 克隆默认分支后筛选，未使用 `api.github.com`。

## 新增汇总表

| 仓库 | 链接 | 分支 | commit | License | 拷贝范围 | 文件数 | 大小 | 备注 |
| --- | --- | --- | --- | --- | --- | ---: | ---: | --- |
| `billie66/TLCL` | https://github.com/billie66/TLCL | `gh-pages` | `f4d81b3ce24b14b80ca5c689a8be58338d728bda` | 未声明许可证（无 LICENSE 文件） | 全部 `*.md`（39 篇：根 `README.md`、`book/chap01.md`~`chap37.md`、`tools/README.md`） | 39 | 1.4MB | 《快乐的 Linux 命令行》（The Linux Command Line）中英对照译本，共 37 章；`.html` 站点布局、`.css`、`.png`、`.rb` 工具脚本均未收录 |
| `1NiN0/CS-Base` | https://github.com/1NiN0/CS-Base | `main` | `e8a871ed2f17d0cd5ca7af718ef3c4a1156c50d7` | 未声明许可证（无 LICENSE 文件；文章为原作者原创） | `README.md` + `network/`（41 篇）+ `os/`（33 篇）+ `cs_learn/`（4 篇） | 79 | 1.5MB | 小林coding《小林 x 图解计算机基础》镜像仓库，收录《图解网络》《图解操作系统》全文与学习路线；`mysql/`（22 篇）、`redis/`（13 篇）、`reader_nb/` 不在本主题范围未收 |
| `riba2534/TCP-IP-NetworkNote` | https://github.com/riba2534/TCP-IP-NetworkNote | `master` | `62437b6886d0665df12813d92b0c023a53ba35fc` | README 徽章标注 MIT（仓库内无独立 LICENSE 文件） | 根 `README.md` + `ch01/`~`ch18/`、`ch24/` 各 `README.md`（共 19 篇章节笔记） | 20 | 552KB | 《TCP/IP 网络编程》（韩 · 尹圣雨）中文学习笔记；示例 C 源码（96 个 `.c`）、图片（110 个 `.png`）、`site/` 电子书站与 `.claude/`、`CLAUDE.md` 未收 |
| `huihut/interview` | https://github.com/huihut/interview | `master` | `7a7166804a0ffc8f156e906bf4c1a94bb9f6a94b` | CC BY-NC-SA 4.0 | 全部 `*.md`（16 篇，含根 `README.md`、`README_en.md`、`docs/` 下 Docsify 副本、`STL/README.md`、`STL/STL.md`、`DesignPattern/**/README.md`、`Problems/**/README.md`）+ `LICENSE` | 17 | 758KB | C/C++ 校招基础知识总结，含操作系统、计算机网络、网络编程、数据库、数据结构与算法、链接装载库等章节；C/C++ 源码、`images/` 未收；作为可选的后端基础补充 |

**第二批合计**：4 个来源，共 155 个文件、约 4.1MB；新增 4 份许可 / 许可说明文件。
**全目录合计**（并入第一批）：11 个来源 + `licenses/`（11 份），共 1068 个文件、约 9.0MB 纯文本（`du -sh` 约 13MB，含文件系统块开销）。

## 新增来源详细说明

### 8. billie66/TLCL（第二批）
- 分支：默认分支为 `master`（仅 `README.md` 一句说明），正文与章节全部在 `gh-pages` 分支，故按任务要求克隆 `gh-pages`。
- 收录：`README.md`、`book/chap01.md`~`book/chap37.md`（共 37 章，中英对照段落，YAML front matter 中带 `title`）、`tools/README.md`（翻译辅助脚本说明，仅文字）。
- 未收：`_layouts/*.html`、`*.css`、`images/*.png`（7 个，含书封面 / 徽标）、`.rb` 脚本、`.gitignore`。
- 图片改写：`book/chap03/10/23.md` 中 5 处 `![](images/*.png)` 已改写为 `https://raw.githubusercontent.com/billie66/TLCL/f4d81b3ce24b14b80ca5c689a8be58338d728bda/book/images/*.png`（原仓库 `book/images/` 下存在同名图片）。
- 许可证：原仓库无 LICENSE 文件、README 亦未声明许可；按“原仓库未声明许可证，仅供个人学习参考，版权归原作者”记录，见 `licenses/billie66__TLCL-LICENSE-NOTE.txt`。

### 9. 1NiN0/CS-Base（第二批）
- 背景：WebSearch 找到的《小林 x 图解计算机基础》(`xiaolincoding.com`) 镜像仓库；原账号 `xiaolincoding/CS-Base` 已不可访问（`git ls-remote` 报 Repository not found），故选用可验证存在的镜像 `1NiN0/CS-Base`（`main` 分支，最近提交 `e8a871ed`）。
- 收录：根 `README.md`（官方文章目录索引，均外链 xiaolincoding.com）、`network/`（`README.md` + 1_base 3 篇 + 2_http 9 篇 + 3_tcp 23 篇 + 4_ip 3 篇 + 5_learn 2 篇）、`os/`（`README.md` + 1_hardware 7 篇 + 2_os_structure 1 篇 + 3_memory 5 篇 + 4_process 7 篇 + 5_schedule 1 篇 + 6_file_system 2 篇 + 7_device 1 篇 + 8_network_system 4 篇 + 9_linux_cmd 2 篇 + 10_learn 2 篇）、`cs_learn/`（学习路线 4 篇）。
- 未收：`mysql/`（22 篇）、`redis/`（13 篇）、`reader_nb/`（9 篇）——属于数据库/中间件主题（见 `docs/05-database`、`06-middleware`），避免与本目录“网络 / 操作系统 / Linux / Git”主题重复；原始仓库无图片文件（文中图片均为 `cdn.xiaolincoding.com` 等绝对外链，未改写）。
- 与已有来源的区别：`CS-Notes` / `CS-Xmind-Note` 为教材体系笔记，`Waking-Up` 为面试问答，本来源为专题讲解 + 大量原理图解文章（每篇独立 md），可作为“为什么”层面的加深。
- 许可证：仓库无 LICENSE 文件；README 明确文章为作者“小林coding”公众号原创，转载/商用需授权，见 `licenses/1NiN0__CS-Base-LICENSE-NOTE.txt`。

### 10. riba2534/TCP-IP-NetworkNote（第二批）
- 收录：根 `README.md`（全书目录、在线阅读地址、本地编译示例代码说明）、`ch01`~`ch18` 与 `ch24` 共 19 章笔记 `README.md`。
- 未收：`*.c`（96 个示例源码，按“只要文字”约束不收）、`images/`（110 个 `.png`）、`site/`（VitePress 电子书站源码）、`.claude/`、`CLAUDE.md`（仓库维护用 AI 配置）。
- 图片改写：章节中 110 处 `![](images/*.png)` 原为相对章节目录的路径（原仓库图片实际位于根 `images/`，在 GitHub 上亦是坏链），已统一改写为 `https://raw.githubusercontent.com/riba2534/TCP-IP-NetworkNote/62437b68.../images/*.png`；根 `README.md` 中 110 处相对图片同步改写。共 220 处。
- 许可证：README 顶部徽章标注 MIT 并链接仓库首页，但仓库内无 LICENSE 文件，未复制正文全文，见 `licenses/riba2534__TCP-IP-NetworkNote-LICENSE-NOTE.txt`。

### 11. huihut/interview（第二批，可选）
- 收录：根 `README.md`（中文主文档，约 152KB，含 C/C++、Effective、STL、数据结构、算法、Problems、操作系统、计算机网络、网络编程、数据库、设计模式、链接装载库等章节）、`README_en.md`（英文版）、`docs/README.md`、`docs/en.md`、`docs/_navbar.md`（Docsify 站点副本，与根 README 内容基本一致）、`STL/README.md`、`STL/STL.md`、`DesignPattern/README.md`、`DesignPattern/SingletonPattern/README.md`、`Problems/**/README.md`（7 篇）+ `LICENSE`。
- 未收：C/C++ 源码（`.c`/`.cpp`/`.h`）、`images/`（20 个 `.png`）、`.exe` 等二进制。
- 图片：原文使用 `https://gitee.com/huihut/interview/raw/master/images/...` 绝对外链，未改写。
- 定位：主线为 C/C++ 校招知识总结，操作系统/网络/数据库为其中章节，故作为“后端基础补充”收录，不作为本目录网络/OS 主力资料。
- 许可证：CC BY-NC-SA 4.0（**非商业**），`LICENSE` 已复制为 `licenses/huihut__interview-LICENSE`。

## 第二批未收录候选与评估

| 候选 | 评估与原因 |
| --- | --- |
| `xiaolincoding/CS-Base`（小林coding 原仓库） | `git ls-remote` 返回 Repository not found（原账号仓库已不可访问），改用可验证的镜像 `1NiN0/CS-Base` |
| `huihut/interview` 的 C/C++ 源码与图片 | 按“只要文字”约束仅收 md 与 LICENSE；如需源码示例请查原仓库 |
| `Bujiatong/TCP-IP-NetworkNote`、`WanQingGao/TCP-IP-NetworkNote` 等《TCP/IP 网络编程》笔记 | 与已收 `riba2534/TCP-IP-NetworkNote` 为同一本书的笔记，内容重复，未收 |
| `Gaojie0621/Computer_Network`、`ZeirSor/OS_notes` 等 WebSearch 候选 | 星标与体系化程度不及 CS-Base / CS-Notes，且与已收内容重叠，未收 |
| `CS-Base` 的 `mysql/`、`redis/`、`reader_nb/` | 属数据库 / 中间件主题，未收 |
| 各书 PDF（TLCL PDF、xv6 中文版等） | 按约束不收录 PDF / 二进制 |

## 第二批许可证与使用提醒

- `huihut/interview` 为 CC BY-NC-SA 4.0（**非商业**）；`billie66/TLCL`、`1NiN0/CS-Base` 原仓库未声明许可证，`riba2534/TCP-IP-NetworkNote` 仅 README 标注 MIT 而无 LICENSE 文件，均仅限个人学习参考，版权归原作者，转载/商用请先联系原作者授权。
- 新增许可说明文件：`licenses/billie66__TLCL-LICENSE-NOTE.txt`、`licenses/1NiN0__CS-Base-LICENSE-NOTE.txt`、`licenses/riba2534__TCP-IP-NetworkNote-LICENSE-NOTE.txt`、`licenses/huihut__interview-LICENSE`。
