# 来源清单（Java 开发工具链与工程化）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


> 采集日期：2027-01-01
> 采集范围：仅文字资料（`.md` Markdown 与 `.adoc` AsciiDoc）。图片、视频、PDF、二进制、源码均未下载，Markdown/AsciiDoc 中的相对图片链接已改写为指向原仓库固定 commit 的
> `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 外链。
> 所有仓库均以 `git clone --depth 1 --filter=blob:none --sparse` 克隆默认分支后按扩展名筛选检出（未使用 `api.github.com`）。

## 已收录来源

| 仓库 | 链接 | commit SHA | License | 拷贝范围（保留原相对路径） | 文件数 | 大小 | 备注 |
| ---- | ---- | ---------- | ------- | -------------------------- | ------ | ---- | ---- |
| apache/maven-site（Apache Maven 官方文档） | https://github.com/apache/maven-site | `faa8fe18df387b40d5137d4974efeea6ba76faf6` | Apache-2.0（ASF 项目，仓库根目录无独立 LICENSE 文件，仅有 `.asf.yaml` 与带许可证头的 README；见 `licenses/apache__maven-site-LICENSE-NOTE.txt`） | `content/markdown/` 下全部 `.md`（映射为 `maven-site/`）：`guides/`（getting-started、introduction、mini、plugins、development）、`plugins/`、`pom/`、`pom.md`、`repositories/`、`repository/`、`repository-management.md`、`settings.md`、`run.md`、`security.md`、`faq-unoffical.md`、`project-faq.md`、`glossary.md`、`doxia/`、`developers/`、`plugin-developers/`、`examples/`、`extensions/`、`docs/`（Maven 2.x/3.x/4.x 各版本 release notes）；排除 Velocity 模板 `*.md.vm` | 398 | 3.6M | 英文；Maven 官网 maven.apache.org 正文源文件。原仓库 419 个文本文件中 21 个为 `.md.vm` 模板，未收录 |
| gradle/gradle（Gradle User Manual） | https://github.com/gradle/gradle | `74205001706194bb6051f4b71443cffd86dccaae` | Apache-2.0（`LICENSE`） | `platforms/documentation/docs/src/docs/userguide/` 下全部 `.adoc`（映射为 `gradle/userguide/`）：`overview/`、`fundamentals/`（running-builds / authoring-builds / developing-plugins）、`tutorials/`、`how-to/`、`best-practices/`、`reference/`（core-plugins、dependency-management、dsl-apis、gradle-types、platforms、plugin-development、runtime-configuration、task-development）、`optimizing-builds/`、`securing-builds/`、`structuring-builds/`、`integration/`、`on-ci/`、`releases/`、`userguide_single.adoc` | 343 | 5.3M | 英文；全仓文本 696 个，仅收用户手册（AsciiDoc）。`include::{snippetsPath}/...` 代码片段与 `img/` 图片未收（图片已改写为 raw 外链） |
| junit-team/junit5（JUnit 5 用户指南） | https://github.com/junit-team/junit5 | `2768a843eb39d73ef3c6ec46542a1caad3d9d83b` | EPL-2.0（`LICENSE.md`，Eclipse Public License v2.0） | `documentation/` 下全部 `.adoc` 与 `README.md`（映射为 `junit5/`）：`modules/ROOT/pages/`（overview、writing-tests、running-tests、extensions、advanced-topics、migrating-from-junit4、release-notes、appendix、api-evolution）、`nav.adoc`、`extra-site-nav.adoc`、`partials/release-notes/*.adoc` | 71 | 640K | 英文；Antora 结构。`include::example$...` 示例源码、`images/`（含 `_source/` demo 源码）未收 |
| mockito/mockito | https://github.com/mockito/mockito | `660f57630fd3e2e8c11115e97832bf6d4cd1f7ba` | MIT（`LICENSE`） | `README.md`、`SECURITY.md`、`doc/design-docs/custom-argument-matching.md`、`doc/release-notes/official.md` | 4 | 248K | 英文；仓库内文档仅此 4 篇有实质内容，其余 Markdown 为各子模块 README/`.github/` 模板，未收 |
| mockito/mockito.wiki | https://github.com/mockito/mockito.wiki | `64d2d9f395f153a222f5849142a772260491ce2c` | MIT（Wiki 自带 `License.md`，见 `licenses/mockito__mockito-wiki-LICENSE`） | 全部 `.md`（33 篇，映射为 `mockito-wiki/`）：Home、Using、Using Spies、FAQ、What's new in Mockito 2、FAQ/Mockito 5 草案、How to write good tests、Mockito-for-Kotlin/Python/JVM-1.4、Mockito vs EasyMock/RMock、Mocking Object Creation、Semantic Versioning、User Base、Quotes、Videos、_Sidebar 等 | 33 | 224K | 英文；`images/` 未收（图片已在正文中为外链或改写为 raw 外链） |
| alibaba/arthas | https://github.com/alibaba/arthas | `583fb45726236bc3b2a5ce914c175e81650e78fd` | Apache-2.0（`LICENSE`） | `README.md`、`README_CN.md`、`README_EN.md`、`CONTRIBUTING.md` + `site/docs/` 下全部 `.md`（中文 `doc/` 77 篇、英文 `en/doc/` 76 篇、`README.md`、`doc/README.md`、`en/README.md`） | 159 | 1.2M | 中文为主 + 英文；官方文档源（VuePress 站点）。`site/docs/.vuepress/` 配置/图片、`skills/`、`labs/` 等子模块 README 未收 |
| alibaba/arthas.wiki | https://github.com/alibaba/arthas.wiki | `93b6e1432368f226e2a59a9a7e838c4ad73092bd` | 未声明（Wiki 无 LICENSE 文件；主仓库为 Apache-2.0，见 `licenses/alibaba__arthas-wiki-LICENSE-NOTE.txt`） | 全部 3 篇 `.md`（`Home.md`、`Arthas-3.4.2-Release-Notes.md`、`arthas‐attach.md`） | 3 | 16K | 中英；Wiki 已基本废弃，正文已迁移至仓库 `site/docs`，Wiki 仅剩文档入口索引与 1 篇旧版说明 |
| dromara/hutool | https://github.com/dromara/hutool | `41b60c11a6a5f4e92ebe8f1bf8b0061497f1c3e1` | MulanPSL-2.0（`LICENSE`，木兰宽松许可证第 2 版） | `README.md`、`README-EN.md`、`CHANGELOG.md`、`CHANGELOG_5.0-5.7.md`、`SECURITY.md`、`CONTRIBUTING.md` | 6 | 264K | 中文（附英文 README）；默认分支为 `v5-master`（Hutool 5.x）。仓库内无独立文档目录，完整文档在官网 doc.hutool.cn |
| dromara/hutool.wiki | https://github.com/dromara/hutool.wiki | `3b66fb0f432701b4db0dde294d3e8c6331ff4f0e` | 未声明（Wiki 无 LICENSE 文件；主仓库为 MulanPSL-2.0，见 `licenses/dromara__hutool-wiki-LICENSE-NOTE.txt`） | 全部 18 篇 `.md`（映射为 `hutool-wiki/`）：Home、_Sidebar、_Footer、前言、StrUtil、CollectionUtil（2 篇）、ClassUtil、DateUtil、Conver、FileUtil、ReUtil、CronUtil、Setting、Hutool-db、Hutool-Log、Singleton、BoundedPriorityQueue | 18 | 100K | 中文；早期版本 Wiki（内容较旧） |
| alibaba/easyexcel | https://github.com/alibaba/easyexcel | `aae9c61ab603c04331333782eedd2896d7bc5386` | Apache-2.0（`LICENSE`） | `README.md`、`README_EN.md`、`easyexcel_en.md`、`quickstart.md`、`update.md`、`CONTRIBUTING.md`、`docs/API.md`、`docs/LARGEREAD.md`、`style/STYLE.md` | 9 | 84K | 中文为主 + 英文；`easyexcel.wiki` 仅 4 字节占位页 `Home`，未收录（见下节） |
| judasn/IntelliJ-IDEA-Tutorial | https://github.com/judasn/IntelliJ-IDEA-Tutorial | `52832d194e0de3c933c82bcb99570f3bbd7216dd` | **GPL-2.0**（`LICENSE`，GNU General Public License v2，限制性许可） | 仓库根目录全部 46 篇 `.md`（`README.md`、`SUMMARY.md`、`TOC.md` 及安装/设置/快捷键/Maven 项目/Debug/远程调试/VCS/插件开发等各章节） | 46 | 364K | 中文；`images/`（271 个截图）未收，图片链接已改写为 raw 外链 |
| **合计** | | | | | **1090**（另 `licenses/` 12 份、目录导航 `README.md`/`SOURCES.md` 2 个，目录共 1104 个文件） | **约 12M** | 来源文档中 Markdown 677 个、AsciiDoc 413 个（`gradle/userguide` 343 + `junit5` 70） |

## 未收录 / 剔除说明

- **apache/tomcat**（`a2a7cb70041d733d566dfe6dc8c8aaa76f51c545`，默认分支 `main`）：`webapps/docs/` 下文档为 XML（`*.xml`）与少量 `*.txt` 示例（`appdev/build.xml.txt`、`web.xml.txt`、`README.txt`）以及 JSP/HTML/图片/War，没有可读的 Markdown/AsciiDoc 正文，按任务要求**跳过**。需要时查阅官网文档：<https://tomcat.apache.org/tomcat-10.1-doc/>（或 11.0 文档）。
- **apache/maven**（主仓库，`0f78a423cac1d0b2740f2d9a2b41cbc7e1321a63`）：仓库以源码为主，`src/site` 下仅 3 篇用户相关 Markdown（`aggregator-goals.md`、`cache-configuration.md`、`configuring.md`，多为 Maven 自身构建说明），其余 110 个文本文件为 `its/`、`impl/` 等源码模块文档；Maven 用户文档统一由 `apache/maven-site` 提供，故只收 `maven-site`。
- **alibaba/easyexcel.wiki**（`fc874fc56155f9a31703df668ed089c22ae1441a`）：全仓库仅 1 篇 `Home.md`，内容为 4 字节字符串 `Home`（纯占位），无文档价值，未收录；许可说明仍保留在 `licenses/alibaba__easyexcel-wiki-LICENSE-NOTE.txt`。
- **`.md.vm` Velocity 模板**（`apache/maven-site` 的 `content/markdown/index.md.vm`、`guides/index.md.vm`、`guides/mini/index.md.vm`、`guides/plugin/*.md.vm` 等 21 个）与 `guides/mini/index.txt`、`non-standard-directories.txt`：不属于任务允许的纯文档扩展名（模板需渲染），未收录；如需站点首页/指南列表页请访问 maven.apache.org。
- **AsciiDoc 片段与示例**：`gradle` 的 `include::{snippetsPath}/...`（取自 `samples/`）、`junit5` 的 `include::example$...`（取自 `documentation/src/test/java|kotlin` 等示例模块）未收录，本地渲染时片段处会缺失，属预期取舍。
- **JUnit 5 `appendix.adoc`** 引用的 `component-diagram.svg`、`launcher-api-diagram.svg`、`junit-platform-suite-engine-diagram.svg`、`junit-platform-suite-engine-duplicate-test-execution-diagram.svg` 4 张图在仓库 `documentation/modules/ROOT/images/` 中不存在（上游文档缺失），保持原引用未改写。
- **Gradle 文档中的 `image: {website}/images/gradle-256x256.png`** 使用 AsciiDoc 属性指向官网模板图片，无法定位到仓库文件，保持原样。
- 各来源的源码（`.java`/`.kt`/`.xml`/`.gradle`）、构建脚本、`images/`、`.github/`、LICENSE 文件本体（统一放 `licenses/`）均未在来源目录中重复收录。
- 旧版 `dromara/Sa-Token` 已收录于 `../07-spring/sa-token/`，本目录不重复收录。

## 其他说明

- **图片链接改写**：Markdown 用 `rewrite-images` 批量改写后，另对 2 类脚本未覆盖的情况补改：
  1. 以 `/` 开头的根绝对路径图片（`apache/maven-site` 的 `/images/icon_*_sml.gif` → `content/resources/images/...`；`alibaba/arthas` 的 `/images/*.png` → `site/docs/.vuepress/public/images/...`），共 121 + 17 个文件；
  2. AsciiDoc 的 `image::` / `image:` 指令（`gradle` 222 处、`junit5` 6 处），按仓库实际路径改写为 raw 外链。
  抽检 6 条 raw 链接（maven-site / gradle / junit5 / arthas / IntelliJ-IDEA-Tutorial / easyexcel 各 1 条），`curl -I` 均返回 200。
- **残留引用**：`IntelliJ-IDEA-Tutorial` 中 `plugins-develop.md` 存在上游原文遗留的 `![Untitled2](TODO /Untitled2.gif)`（原仓库即为无效路径），未改动。
- **空文件/空目录/`.git`**：本目录无 0 字节文件、无空目录、无残留 `.git`、无 >2MB 单文件；最大的 3 个文件为 `mockito/doc/release-notes/official.md`（约 215KB）、`gradle/userguide/releases/upgrading/upgrading_version_9.adoc`（约 210KB）、`gradle/userguide/releases/upgrading/upgrading_version_8.adoc`（约 135KB）。

## 许可与使用提示

- `licenses/` 下按 `owner__repo-LICENSE` 命名保存原仓库 LICENSE 文本；原仓库未提供 LICENSE 文件的，以 `owner__repo-LICENSE-NOTE.txt` 记录其许可声明情况（`apache/maven-site` 为 ASF 项目按 Apache-2.0；三个 Wiki 仓库无独立许可）。
- 许可证分布：Apache-2.0（maven-site、gradle、arthas、easyexcel）、EPL-2.0（junit5）、MIT（mockito、mockito.wiki）、MulanPSL-2.0（hutool）、**GPL-2.0（IntelliJ-IDEA-Tutorial，限制性许可）**、Wiki 无独立声明（arthas.wiki、hutool.wiki）。
- 无许可证或未声明许可的来源，仅供个人学习参考，版权归原作者；GPL/EPL 等限制性许可如需再分发请遵循对应条款；如需商用请逐一确认各仓库 LICENSE。
