# 来源清单（Java 核心资料）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


> 采集日期：2026-12-31（第一批 7 个来源）；**第二批补充：2027-01-01（新增 3 个来源）**
> 采集范围：仅文字资料（`.md`）。图片未下载，Markdown 中的相对图片链接已改写为指向原仓库固定 commit 的
> `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 链接。
> 所有仓库均通过 `git clone --depth 1 --filter=blob:none --sparse` 克隆默认分支后筛选目录。
> **全目录合计**：10 个来源、727 个文件（Markdown 717 篇、许可证/说明文本 10 个），`du -sh` 约 14MB（净大小约 11.8MB），无 0 字节文件、无超过 2MB 的文件。

## 已收录来源

| 仓库 | 链接 | commit SHA | License | 拷贝范围（保留原相对路径） | 文件数 | 大小 |
| ---- | ---- | ---------- | ------- | -------------------------- | ------ | ---- |
| Snailclimb/JavaGuide | https://github.com/Snailclimb/JavaGuide | `65aae236c7a03993bee990e087ba316502475a28` | Apache-2.0 | `docs/java/`（`basis/`、`collection/`、`concurrent/`、`io/`、`jvm/`、`new-features/` 及 `README.md`） | 80 | 2.1M |
| CyC2018/CS-Notes | https://github.com/CyC2018/CS-Notes | `fee5d2f7394c75bd5fb61b110c05a12a1b64c30c` | CC BY-NC-SA 4.0（README 声明，无独立 LICENSE 文件） | `notes/` 下 Java 相关 8 篇（Java 基础、Java 容器、Java 容器 - 进阶、Java 并发、Java 虚拟机、Java IO、面向对象思想、Socket）及根 `README.md` | 9 | 620K |
| RedSpider1/concurrent | https://github.com/RedSpider1/concurrent | `573cea97fe83ddaa91c7918ba367dcaf70a3e804` | MIT（`LICENSE.txt`） | 仓库全部 Markdown：根目录 `README.md`/`SUMMARY.md`/`Author.md`/`RedSpider.md` 与 `article/01~03/`（不含 `.github/`） | 25 | 444K |
| h2pl/Java-Tutorial | https://github.com/h2pl/Java-Tutorial | `f7dc65e3b5d850b64807727cda99edb54103211e` | 未声明（无 LICENSE 文件） | `docs/Java/`（`basic/`、`collection/`、`concurrency/`、`JVM/`、`network/`、`design-parttern/`）及根 `ReadMe.md` | 82 | 2.4M |
| hollischuang/toBeTopJavaer | https://github.com/hollischuang/toBeTopJavaer | `4173f8a806c130d2ae6c71b678a06bb63c9213bb` | GPL（README 声明，无 LICENSE 文件） | `docs/`（`basics/`、`basement/`、`advance/`、`menu.md`、`_sidebar.md`、`_coverpage.md`、`README.md`）及根 `README.md` | 196 | 1.4M |
| itwanger/toBeBetterJavaer | https://github.com/itwanger/toBeBetterJavaer | `7ca2c01e6af48673d65e85c6fc8a26e742511ff4` | 未声明（无 LICENSE 文件） | 根 `README.md` 与 `docs/src/` 下 14 个 Java 核心目录：`overview/`、`basic-grammar/`、`basic-extra-meal/`、`oo/`、`string/`、`array/`、`collection/`、`exception/`、`io/`、`nio/`、`java8/`、`thread/`、`jvm/`、`socket/` | 178 | 3.4M |
| dunwu/javacore | https://github.com/dunwu/javacore | `27ab902df3ccea8b4850abdacce0659b9a25fc9e` | CC BY-SA 4.0（`LICENSE`） | `docs/01.Java/JavaCore/`（`基础/`、`容器/`、`IO/`、`并发/`、`JVM/`、`面试/` 及 `README.md`）及根 `README.md` | 65 | 2.4M |
| **合计** | | | | | **635** | **约 13M** |

> 说明：目录整体 `du -sh` 约 13M（含 Markdown 与许可证等文件），Markdown 正文净大小约 11.3MB；无单文件超过 2MB（最大约 190KB）。
> 上表为第一批 7 个来源（2026-12-31）；第二批 3 个来源见文末「第二批补充来源」，合并后全目录 10 个来源 / 727 个文件 / 约 14MB。

## 各来源备注

- **Snailclimb/JavaGuide**：只收 `docs/java/`，未收数据库、分布式、计算机基础、AI、工具等主题目录；入口为 `JavaGuide/docs/java/README.md`。图片多托管于 `oss.javaguide.cn`（外链）或已改写为固定 commit 的 raw 链接。
- **CyC2018/CS-Notes**：仓库已重组为 `notes/*.md` 平铺结构，只挑选 Java 核心的 8 篇；未收算法、计算机网络、操作系统、数据库、设计模式、其他主题及 `docs/` 站点资源。入口 `CS-Notes/README.md` 是仓库总目录（含上述未收主题的链接，属正常现象）。
- **RedSpider1/concurrent**：《深入浅出 Java 多线程》（RedSpider 社区）全书，默认分支为 `develop`；共 21 篇正文 + 4 篇说明。原 `README.md` 中指向 `book.pdf` 的链接因不收 PDF 而失效，建议按 `SUMMARY.md` 阅读在线版或本地 md。
- **h2pl/Java-Tutorial**：只收 `docs/Java/`（Java 基础、集合、并发、JVM、网络/NIO、设计模式）及根 `ReadMe.md`；未收 Spring 全家桶、数据库、分布式、面试等目录。原仓库无许可证声明，仅限个人学习参考。
- **hollischuang/toBeTopJavaer**：收 `docs/` 全部（基础、并发、JVM、设计模式等）及根 `README.md`。已删除原仓库中的空文件 `docs/basics/java-basic/jms.md`；已修正 `docs/README.md` 中一条被改写脚本多拼了一层 `docs/` 的图片链接。README 声明 GPL，但仓库无 LICENSE 文件。
- **itwanger/toBeBetterJavaer**：只收 14 个 Java 核心目录，未收 `sidebar/`（523 篇第三方/专栏合集）、`springboot/`、`mysql/`、`redis/`、`mq/`、`interview/`、`nice-article/`、`pdf/` 等目录。根 `README.md` 是全书目录，指向未收录章节的相对链接可能失效，仅作入口参考。
- **dunwu/javacore**：收 `docs/01.Java/JavaCore/`（基础、容器、IO、并发、JVM、面试题）及根 `README.md`；图片本身即指向 `dunwu/images` 仓库外链，无本地相对图片需要改写。许可证为 CC BY-SA 4.0（`LICENSE` 中为 Attribution-ShareAlike 4.0 International）。

## 许可证文件

`licenses/` 目录：

- `licenses/Snailclimb__JavaGuide-LICENSE` — 原仓库 `LICENSE`（Apache License 2.0）
- `licenses/RedSpider1__concurrent-LICENSE` — 原仓库 `LICENSE.txt`（MIT）
- `licenses/dunwu__javacore-LICENSE` — 原仓库 `LICENSE`（CC BY-SA 4.0）
- `licenses/CyC2018__CS-Notes-LICENSE` — 原仓库无 LICENSE 文件，摘录 README 的 License 声明（CC BY-NC-SA 4.0）
- `licenses/h2pl__Java-Tutorial-LICENSE` — 原仓库无 LICENSE 文件，说明：“未声明许可证，仅供个人学习参考，版权归原作者”
- `licenses/hollischuang__toBeTopJavaer-LICENSE` — 原仓库无 LICENSE 文件，说明：README 声明 GPL，版权归原作者
- `licenses/itwanger__toBeBetterJavaer-LICENSE` — 原仓库无 LICENSE 文件，说明：“未声明许可证，仅供个人学习参考，版权归原作者”

## 未收录候选

| 仓库 | 链接 | commit SHA | License | 原因 |
| ---- | ---- | ---------- | ------- | ---- |
| SmartKeyerror/Psyduck | https://github.com/SmartKeyerror/Psyduck | `8466cee388551e223edd9499fe1f43f548296d80` | 未声明 | 已稀疏克隆检查：仓库内容以 XMind 源文件与导出的 PDF 为主（C++、MySQL、Linux 等主题），仅 9 个 Markdown 且为网络/HTTP 基础题，几乎没有 Java 核心文字资料，故不收录。 |
| CoderLeixiaoshuai/java-eight-part | https://github.com/CoderLeixiaoshuai/java-eight-part | `77620444e663d2bd54fc2286678162f473478d35` | 未声明 | 候选补充仓库，GitHub 未检测到许可证，按“优先 MIT/Apache/CC 许可”原则未收录。 |

## 补充来源说明

- 在 7 个指定候选中，SmartKeyerror/Psyduck 无 Java 文字资料，实际收录 6 个指定来源；另通过 WebSearch 补充收录了高星仓库 `dunwu/javacore`（CC BY-SA 4.0，Java 核心技术经验总结，覆盖基础、容器、IO、并发、JVM、面试），共 7 个来源。
- 所有来源均只收 Markdown 文本，未下载任何图片、PDF、视频、XMind 或二进制文件。

---

## 第二批补充来源（2027-01-01）

| # | 仓库 | 链接 | 分支 | commit（完整） | License | 拷贝范围（保留原相对路径） | 文件数 | 大小 |
| - | ---- | ---- | ---- | -------------- | ------- | -------------------------- | ------ | ---- |
| 8 | cunyu1943/JavaPark | https://github.com/cunyu1943/JavaPark | main | `d25b283eadf88fc377bc46223b5cb7110d347424` | CC BY 4.0（`LICENSE`） | 根 `README.md`、`docs/src/javase/`（31 篇）、`docs/src/in-action/`（5 篇）、`docs/src/interview/` 下 4 篇 Java 核心（`20240201-java-basic.md`、`20240203-java-advanced.md`、`20210629-thread.md`、`20210528-exception.md`） | 41 | 0.68 MB |
| 9 | crossoverJie/JCSprout | https://github.com/crossoverJie/JCSprout | master | `fc4c6e5f6d1772c2aec4c0f94cb3c8e7eb04018f` | MIT（`LICENSE`） | 根 `README.md` + `docs/collections/`（5 篇）、`docs/thread/`（11 篇）、`docs/jvm/`（9 篇） | 26 | 0.15 MB |
| 10 | doocs/jvm | https://github.com/doocs/jvm | main | `5578eb580cde5af3e12790b92c38798988d252bf` | CC BY-SA 4.0（`LICENSE`） | 根 `README.md` + `docs/`（`index.md` 与 10 篇 JVM 正文） | 13 | 0.08 MB |
| **第二批合计** | | | | | | | **80** | **约 0.91 MB** |

> 第二批新增 3 个来源、80 个文件（均为 Markdown），与第一批 7 个来源合并后：**10 个来源、727 个文件**（Markdown 717 篇含本导航/清单，许可证与说明文本 10 个），`du -sh` 约 **14MB**（净大小约 11.8MB）。

### 第二批来源备注

- **cunyu1943/JavaPark**：原仓 137 篇 Markdown，覆盖 Spring/SpringBoot/MyBatis/MySQL/Redis/Nginx/Maven/效率工具/博客搭建等，本目录**只收 Java 核心部分**（`javase/` 31 篇 + `in-action/` 5 篇 + `interview/` 4 篇）。未收 `docs/src/{spring,springboot,mybatis,mybatis-plus,redis,maven,nginx,blog,efficiency,rookie,software-designer,faq}` 及 `interview/` 下 Spring/MyBatis/MySQL/网络 4 篇（不属本目录主题）。
- **JavaPark 已知问题**：① 根 `README.md` 中教程链接写作 `docs/src/java-tutorial/javase/...`，而上游目录已更名为 `docs/src/javase/`，这些链接在原仓库即已失效；② `docs/src/javase/index.md` 采用 VitePress 无扩展名相对链接（如 `20220701-intro-to-java`），纯 Markdown 浏览时需自行补 `.md`；③ 30 处相对图片（webp/gif）已用 `rewrite-images` 改写为固定 commit 的 raw 链接（抽检返回 200）。
- **crossoverJie/JCSprout**：仓库同时存在 `docs/`（docsify 站点）与 `MD/`（旧版平铺副本，内容与 `docs/` 基本重复，仅少数文件字节级差异），本次只收 `docs/` 三个 Java 核心专题，**未收 `MD/` 重复副本**；未收 `docs/` 下 `netty/`、`frame/`、`distributed/`、`db/`、`algorithm/`、`architecture-design/`、`soft-skills/` 及 `_coverpage.md`/`_sidebar.md`/`contactme.md`（非 Java 核心主题或站点配置）。正文图片均为外部图床（`i.loli.net` 等），无需改写。
- **doocs/jvm**：仅 10 篇 JVM 正文（0.08 MB），体量小但体系完整、与已有来源（JavaGuide/toBeBetterJavaer/javacore/Java-Tutorial）的 JVM 部分互补，适合精读。已将 README 中原本的根绝对路径链接 `/docs/*.md` 改为相对路径 `docs/*.md`（共 10 处），便于本仓库内直接跳转；`docs/index.md` 为 VitePress 首页配置（frontmatter）。正文无本地图片。

### 第二批许可证文件

- `licenses/cunyu1943__JavaPark-LICENSE` — 原仓库 `LICENSE`（Creative Commons Attribution 4.0 International）
- `licenses/crossoverJie__JCSprout-LICENSE` — 原仓库 `LICENSE`（MIT）
- `licenses/doocs__jvm-LICENSE` — 原仓库 `LICENSE`（CC BY-SA 4.0）

### 第二批未收录候选

| 仓库 | 链接 | commit SHA | License | 原因 |
| ---- | ---- | ---------- | ------- | ---- |
| ZhongFuCheng3y/3y | https://github.com/ZhongFuCheng3y/3y | `a1b9fa47fd6ed027136737f6d5775dffe1f11959` | Apache-2.0 | 稀疏克隆检查：Java 核心相关文件（`javabasic.md`、`collection.md`、`thread.md` 等各约 1.3~1.7KB）只是指向 segmentfault/公众号的外链清单，没有正文，信息量低，故不收录。 |
| ipipman/JavaKnowledge | https://github.com/ipipman/JavaKnowledge | `f58b9393984132824074012803ebb6b813d41ec8` | 未声明（无 LICENSE） | 未声明许可证，按优先 MIT/Apache/CC 原则未收录。 |
| shining-stars-l/javaup | https://github.com/shining-stars-l/javaup | `667016807930a32398ccaa67f2bba4451e4822c6` | 未声明（无 LICENSE） | 未声明许可证，未收录。 |
| Fwenhao/JUCS | https://github.com/Fwenhao/JUCS | `2bbfc1057b6b3f8884daf1b52db9f31d5cf8ed8c` | 未声明（无 LICENSE） | 候选 JUC 学习笔记，未声明许可证且体量/体系化不足，未收录。 |
