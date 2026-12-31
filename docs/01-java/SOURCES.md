# 来源清单（Java 核心资料）

> 采集日期：2026-12-31
> 采集范围：仅文字资料（`.md`）。图片未下载，Markdown 中的相对图片链接已改写为指向原仓库固定 commit 的
> `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 链接。
> 所有仓库均通过 `git clone --depth 1 --filter=blob:none --sparse` 克隆默认分支后筛选目录。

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
