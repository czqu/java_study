# 来源清单（03-cs-basics）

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
