# 13 · Java 开发工具链与工程化
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


> 本目录为第二批新建主题目录，收录 **Java 开发工具链与工程化** 方向的官方文档与中文教程：
> 构建工具（Maven / Gradle）、测试框架（JUnit 5 / Mockito）、线上诊断工具（Arthas）、
> 常用工具库（Hutool / EasyExcel），以及 IDE 与开发效率（IntelliJ IDEA 中文教程）。
> 全部为纯文字资料（Markdown `.md` 与 AsciiDoc `.adoc`），**未下载任何图片/视频/PDF/二进制**；
> 正文中的本地图片链接已改写为指向原仓库固定 commit 的
> `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 外链，在线阅读需联网。
> 中文资料优先；Maven / Gradle / JUnit 5 / Mockito 等官方文档以英文原文收录核心章节（见各条目标注）。

## 目录结构

```
13-tools/
├── maven-site/                 Apache Maven 官方站点文档（英文，Markdown）
├── gradle/userguide/           Gradle User Manual 用户手册（英文，AsciiDoc）
├── junit5/                     JUnit 5 官方用户指南（英文，AsciiDoc，Antora 结构）
├── mockito/                    Mockito 仓库文档（README、设计文档、发布说明）
├── mockito-wiki/               Mockito 官方 Wiki（英文）
├── arthas/                     Arthas 中文/英文用户文档（site/docs）+ README
├── arthas-wiki/                Arthas 旧版 Wiki（索引与发布说明）
├── hutool/                     Hutool README / CHANGELOG
├── hutool-wiki/                Hutool 官方中文 Wiki（工具类使用说明）
├── easyexcel/                  EasyExcel README、快速入门、API 文档
├── IntelliJ-IDEA-Tutorial/     IntelliJ IDEA 中文专题教程
├── licenses/                   各来源许可证文本与许可声明说明
├── SOURCES.md                  来源清单（仓库、commit、License、范围、文件数、大小）
└── README.md                   本文件
```

## 分类导航

### 一、构建工具

| 来源 | 语言 | 介绍 | 目录内入口 |
| ---- | ---- | ---- | ---------- |
| **apache/maven-site**（Apache Maven 官方文档） | 英文 | Maven 官网（maven.apache.org）的 Markdown 源文档：入门（5 分钟上手）、POM 与坐标、构建生命周期与插件、依赖机制与调解、Profile、仓库与镜像、多模块工程、资源过滤、发布与部署、插件开发、FAQ、术语表，以及 Maven 2.x/3.x/4.x 各版本 Release Notes | [5 分钟上手](maven-site/guides/getting-started/maven-in-five-minutes.md) · [POM 介绍](maven-site/guides/introduction/introduction-to-the-pom.md) · [生命周期](maven-site/guides/introduction/introduction-to-the-lifecycle.md) · [插件](maven-site/guides/introduction/introduction-to-plugins.md) · [依赖机制](maven-site/guides/introduction/introduction-to-dependency-mechanism.md) · [Profile](maven-site/guides/introduction/introduction-to-profiles.md) · [仓库](maven-site/guides/introduction/introduction-to-repositories.md) · [多模块](maven-site/guides/mini/guide-multiple-modules.md) · [pom.md](maven-site/pom.md) · [settings.md](maven-site/settings.md) · [仓库管理](maven-site/repository-management.md) · [插件索引](maven-site/plugins/index.md) · [FAQ](maven-site/faq-unoffical.md) · [术语表](maven-site/glossary.md) |
| **gradle/gradle**（Gradle User Manual） | 英文 | Gradle 官方用户手册 AsciiDoc 源文件：构建脚本与任务编写、插件与生命周期、依赖管理与版本目录、多项目/复合构建、Java/Web/JVM 生态插件参考、增量构建与构建缓存、配置缓存、CI 集成、测试与最佳实践 | [用户手册总览](gradle/userguide/overview/userguide.adoc) · [快速入门](gradle/userguide/overview/getting_started.adoc) · [构建脚本基础](gradle/userguide/fundamentals/running-builds/build_file_basics.adoc) · [任务基础](gradle/userguide/fundamentals/running-builds/task_basics.adoc) · [插件基础](gradle/userguide/fundamentals/running-builds/plugin_basics.adoc) · [依赖管理基础](gradle/userguide/fundamentals/running-builds/dependency_management_basics.adoc) · [Java 插件参考](gradle/userguide/reference/core-plugins/java_plugin.adoc) · [最佳实践](gradle/userguide/best-practices/best_practices.adoc) · [教程](gradle/userguide/tutorials/authoring-builds/part1_gradle_init_project.adoc) · [合订入口 userguide_single.adoc](gradle/userguide/userguide_single.adoc) |

### 二、测试框架

| 来源 | 语言 | 介绍 | 目录内入口 |
| ---- | ---- | ---- | ---------- |
| **junit-team/junit5**（JUnit 5 用户指南） | 英文 | JUnit 5（JUnit Jupiter / Platform）官方用户指南 AsciiDoc 源：编写测试（注解、断言、假设、条件执行、参数化、嵌套、动态测试、重复测试、并发、生命周期）、运行测试（构建工具支持、控制台启动器、选择器、Tag 过滤、监听器）、扩展模型（Extensions）、高级主题（Launcher API、引擎、Suite 引擎、报告、TestKit）、JUnit 4 迁移 | [指南总览](junit5/modules/ROOT/pages/overview.adoc) · [章节目录 nav.adoc](junit5/modules/ROOT/nav.adoc) · [编写测试](junit5/modules/ROOT/pages/writing-tests/intro.adoc) · [断言](junit5/modules/ROOT/pages/writing-tests/assertions.adoc) · [运行测试](junit5/modules/ROOT/pages/running-tests/intro.adoc) · [扩展模型](junit5/modules/ROOT/pages/extensions/overview.adoc) · [Launcher API](junit5/modules/ROOT/pages/advanced-topics/launcher-api.adoc) · [从 JUnit 4 迁移](junit5/modules/ROOT/pages/migrating-from-junit4.adoc) |
| **mockito/mockito** | 英文 | Mockito 仓库内文档：README（核心用法与示例）、设计文档（自定义参数匹配器）、正式发布说明（各版本特性与破坏性变更） | [README.md](mockito/README.md) · [发布说明 official.md](mockito/doc/release-notes/official.md) · [设计文档](mockito/doc/design-docs/custom-argument-matching.md) |
| **mockito/mockito.wiki** | 英文 | Mockito 官方 Wiki：使用方式（Using / Using Spies / Declaring dependency）、FAQ、Mockito 2/5 新特性与发布说明草案、最佳实践（How to write good tests）、与 EasyMock/RMock 对比、Kotlin/Python 等语言支持、相关项目 | [Home.md](mockito-wiki/Home.md) · [Using.md](mockito-wiki/Using.md) · [FAQ.md](mockito-wiki/FAQ.md) · [What's new in Mockito 2](mockito-wiki/What%27s-new-in-Mockito-2.md) · [Mockito for Kotlin](mockito-wiki/Mockito-for-Kotlin.md) |

### 三、诊断与性能工具

| 来源 | 语言 | 介绍 | 目录内入口 |
| ---- | ---- | ---- | ---------- |
| **alibaba/arthas** | 中文 + 英文 | Java 线上诊断利器 Arthas 官方文档（已迁移至仓库 `site/docs`）：安装启动、快速入门、进阶使用、命令参考（dashboard / thread / jad / sc / sm / trace / watch / tt / stack / profiler / ognl / logger / mbean / heapdump / vmoption 等 40+ 命令）、Web Console、Tunnel 远程管理、Spring Boot Starter、MCP Server、Docker 部署、FAQ | [中文文档索引](arthas/site/docs/doc/README.md) · [快速入门](arthas/site/docs/doc/quick-start.md) · [进阶使用](arthas/site/docs/doc/advanced-use.md) · [命令列表](arthas/site/docs/doc/commands.md) · [FAQ](arthas/site/docs/doc/faq.md) · [英文文档](arthas/site/docs/en/doc/README.md) · [仓库 README（中文）](arthas/README_CN.md) |
| **alibaba/arthas.wiki** | 中英 | Arthas 旧版 GitHub Wiki：中英文档入口索引、3.4.2 发布说明、arthas attach 说明（现官方文档已迁移到仓库 `site/docs`，见上一行） | [Home.md](arthas-wiki/Home.md) · [Release Notes](arthas-wiki/Arthas-3.4.2-Release-Notes.md) |

### 四、常用工具库

| 来源 | 语言 | 介绍 | 目录内入口 |
| ---- | ---- | ---- | ---------- |
| **dromara/hutool** | 中文（附英文 README） | Hutool 国产 Java 工具库：仓库 README（模块与依赖坐标介绍、使用示例）、CHANGELOG（5.x / 5.0-5.7 变更记录）、CONTRIBUTING、SECURITY | [README.md](hutool/README.md) · [英文 README](hutool/README-EN.md) · [CHANGELOG](hutool/CHANGELOG.md) |
| **dromara/hutool.wiki** | 中文 | Hutool 官方中文 Wiki（历史版本，工具类用法教程）：前言、StrUtil 字符串、CollectionUtil 集合、ClassUtil 类处理、DateUtil 时间、Conver 类型转换、FileUtil 文件、ReUtil 正则、CronUtil 定时任务、Setting 配置、Hutool-db ORM、Hutool-Log 日志、Singleton、BoundedPriorityQueue 等 | [Home.md](hutool-wiki/Home.md) |
| **alibaba/easyexcel** | 中文（附英文文档） | 阿里巴巴 EasyExcel（Java Excel 读写库）仓库文档：README（特性、注解、读写快速上手、常见问题）、quickstart.md、docs/API.md（API 说明）、docs/LARGEREAD.md（大文件读取）、update.md（版本更新记录）、easyexcel_en.md / README_EN.md 英文版 | [README.md](easyexcel/README.md) · [快速入门](easyexcel/quickstart.md) · [API.md](easyexcel/docs/API.md) · [大文件读取](easyexcel/docs/LARGEREAD.md) · [更新日志](easyexcel/update.md) · [英文 README](easyexcel/README_EN.md) |

### 五、IDE 与开发效率

| 来源 | 语言 | 介绍 | 目录内入口 |
| ---- | ---- | ---- | ---------- |
| **judasn/IntelliJ-IDEA-Tutorial** | 中文 | 《IntelliJ IDEA 简体中文专题教程》：安装（Windows/macOS/Ubuntu）、首次配置与界面、设置与快捷键（Win/Mac 对照）、主题与字体、项目结构、Maven 项目导入与使用技巧、Eclipse 项目迁移、Debug 与远程调试、版本控制、热部署 JRebel、Live Template / Postfix Completion / Emmet、插件安装与插件开发、重构等 | [README.md](IntelliJ-IDEA-Tutorial/README.md) · [目录 TOC.md](IntelliJ-IDEA-Tutorial/TOC.md) · [章节目录 SUMMARY.md](IntelliJ-IDEA-Tutorial/SUMMARY.md) · [Maven 项目导入](IntelliJ-IDEA-Tutorial/maven-project-introduce.md) · [Debug 调试](IntelliJ-IDEA-Tutorial/debug-introduce.md) · [远程调试](IntelliJ-IDEA-Tutorial/remote-debugging.md) · [插件开发](IntelliJ-IDEA-Tutorial/plugins-develop.md) |

## 收录说明与取舍

- **Maven**：`apache/maven` 主仓库以源码为主、用户文档仅 `src/site` 下 3 篇（聚合/缓存配置），故用户文档改收 `apache/maven-site` 仓库 `content/markdown/` 全部 398 篇 Markdown（即 maven.apache.org 站点正文源）。原仓库使用 Velocity 模板的 `.md.vm`（如 `index.md.vm`、`guides/index.md.vm`、`guides/plugin/*.md.vm`）不属于纯 Markdown，未收录，因此部分目录下的站点首页/列表页缺失。
- **Gradle**：`gradle/gradle` 仓库庞大（全仓文本约 696 个），仅收录 User Manual 目录 `platforms/documentation/docs/src/docs/userguide/` 全部 343 个 `.adoc`（保留原相对目录结构，5.3MB）。AsciiDoc 中的 `include::{snippetsPath}/...` 代码片段取自仓库 `samples/` 等目录，未收录（打开时会缺片段）；`image::` 图片已改写为 raw 外链。
- **JUnit 5**：收录 `documentation/` 下全部 70 个 `.adoc`（用户指南全部章节）+ `nav.adoc` + `README.md`，保留 Antora 结构（`modules/ROOT/pages/...`）。`include::example$...` 示例代码、`partials/release-notes` 下的 release-notes 片段未收录；`appendix.adoc` 中引用的 4 张 `.svg` 图（component-diagram 等）在上游仓库 `documentation/modules/ROOT/images/` 中并不存在，保持原样。
- **Arthas**：官方文档已从 Wiki 迁移到 `alibaba/arthas` 仓库的 `site/docs/`（中文 `doc/` 77 篇、英文 `en/doc/` 76 篇），故以仓库文档为主，Wiki 仅 3 篇（Home 索引、3.4.2 发布说明、attach 说明）一并收录并保留在 `arthas-wiki/`。
- **Hutool**：Wiki 为早期版本，仅 18 篇工具类说明；完整最新文档在官网 <https://doc.hutool.cn/>（未在 GitHub 提供对应文档仓库）。仓库侧收录 README / README-EN / CHANGELOG / SECURITY / CONTRIBUTING。
- **EasyExcel**：`alibaba/easyexcel.wiki` 仅有一个 4 字节占位页（内容为 `Home`，无实质文档），故未收录；有效文档在仓库 README、`quickstart.md`、`docs/` 下，已收录。
- **Apache Tomcat**：`apache/tomcat` 的文档在 `webapps/docs/` 下为 XML（`*.xml`）与少量 `*.txt` 构建脚本片段，无可读 Markdown/AsciiDoc 正文，本批**未收录**，需要时请查阅官网 <https://tomcat.apache.org/tomcat-10.1-doc/>。
- 所有来源的源码、pom.xml/build.gradle、图片、二进制、`.github/` 模板均未收录；`licenses/` 下保存各来源 LICENSE 或（无 LICENSE 时）许可说明。
- 旧版 `dromara/Sa-Token` 已收录于 `../07-spring/sa-token/`，本目录不重复收录。

## 统计

- 来源仓库：**11 个**（另跳过 3 个候选，见 `SOURCES.md`）
- 文档文件：**1090 个**（Markdown 677 + AsciiDoc 413），约 **12MB**
- 目录总文件数：**1104 个**（含 `licenses/` 12 份、本 `README.md` 与 `SOURCES.md`），总大小约 12MB（远低于 40MB / 5000 文件上限）
- 无 0 字节文件、无 >2MB 单文件、无残留 `.git`、无图片/视频/PDF 等禁用类型

## 下载与阅读建议

- Markdown 可用任意 Markdown 阅读器（推荐支持目录树与 Mermaid 的 Typora、Obsidian、VS Code）。
- AsciiDoc（`gradle/`、`junit5/`）建议用 VS Code AsciiDoc 插件或 `asciidoctor` 本地渲染；`gradle/userguide/userguide_single.adoc` 是手册的合订入口（通过 `include::` 汇聚各章节），可作全书目录使用。
- 图片均为外链，需联网；`https://raw.githubusercontent.com/...` 若访问缓慢可替换为 `https://cdn.jsdelivr.net/gh/<owner>/<repo>@<sha>/...`。

## 许可与使用提示

- 各来源许可证（Apache-2.0 / EPL-2.0 / MIT / MulanPSL-2.0 / GPL-2.0 / Wiki 无独立许可）详见 [SOURCES.md](SOURCES.md) 与 `licenses/`。
- 其中 **judasn/IntelliJ-IDEA-Tutorial 为 GPL-2.0**，属限制性许可，转载/再分发需遵守 GPL 条款；**Wiki 类来源（mockito.wiki 除外，其自带 MIT 声明）无独立许可**，仓主仓库许可不自动覆盖 Wiki 文本，仅供个人学习参考。
- 部分中文教程（CC BY-NC-SA 等非商用许可）如其原仓库另有声明，以其为准；版权归各原作者所有。
