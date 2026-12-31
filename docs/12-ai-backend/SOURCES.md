# 来源清单（AI 后端与 LLM 应用开发资料）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


> 采集日期：2027-01-01
> 采集范围：仅文字资料（`.md` / `.adoc`）；图片、源码、构建脚本、ipynb、PDF、音视频等二进制均未拷贝。Markdown 中的相对/根绝对图片链接与 AsciiDoc 的 `image::` 图片宏已改写为指向原仓库固定 commit 的 `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 外链（图片文件本身未下载）。
> 所有仓库均以 `git clone --depth 1 --filter=blob:none --sparse` 稀疏克隆默认分支后筛选文件，未使用 `api.github.com`。

## 已收录来源

| 仓库 | 链接 | 默认分支 | commit SHA | License | 拷贝范围（保留原相对路径） | 文件数 | 大小 |
| ---- | ---- | -------- | ---------- | ------- | -------------------------- | ------ | ---- |
| spring-projects/spring-ai | https://github.com/spring-projects/spring-ai | main | `20a97634cd2973035514b075207d171fbbce0312` | Apache-2.0 | `spring-ai-docs/src/main/antora/modules/ROOT/pages/**` 与 `partials/**` 下 217 篇 Antora `.adoc`（含 `nav.adoc`）；根 `README.md`、`CONTRIBUTING.md`；`models/*`（12 篇）与 `vector-stores/*`（17 篇）模块 README.md；排除 `spring-ai-docs/src/main/diagrams/**`、各模块源码与测试资源（`src/test/**` 下的 prompt/adoc 测试数据已删） | 247 | 2.4M |
| alibaba/spring-ai-alibaba | https://github.com/alibaba/spring-ai-alibaba | main | `3fe0fe7ea38216f61608dca2714f6fa227547da8` | Apache-2.0 | 全部 `*.md` 精选 61 篇：根 `README.md`/`CHANGELOG.md`/`CONTRIBUTING*.md`/`GOVERNANCE.md`/`SECURITY.md`/`CODE_OF_CONDUCT.md`/`COMMITTERS.md`/`PMC_MEMBERS.md`；`docs/`（graph-engineering、postgres-checkpoint-operations、streaming-events、tool-permissions-plan）；`examples/**/README.md` 与 `USAGE.md`；admin / agent-framework / graph-core / sandbox / studio / spring-boot-starters 各 README；排除 `.github/`、`AGENTS.md`、`CLAUDE.md`、`**/src/test/**`、`**/src/main/resources/**`（技能样例 SKILL.md、子智能体模板等测试夹具）、admin 前端 `src/legacy` 页面文档 | 61 | 280K |
| spring-ai-alibaba/website | https://github.com/spring-ai-alibaba/website | main | `6f28c4a45210b4dbe7e7380c7f17837bcb3a3d93` | Apache-2.0 | Spring AI Alibaba 官方中文文档站（java2ai.com）**当前版本 2.1.x** 的 Docusaurus 源文件 238 篇：`docs/**`（58：overview/quick-start/versions/release-highlights、frameworks/agent-framework、frameworks/graph-core、frameworks/studio、multimodality）、`agents-docs/**`（26）、`ecosystem/**`（1）、`integration/**`（123：chatmodels/rag/embeddings/vectordbs/mcps/multimodals/decision-models/toolcalls）、`blog/**`（28）、根 `README.md`/`README-zh.md`；排除 `versioned_docs`、`agents_versioned_docs`、`integration_versioned_docs`、`ecosystem_versioned_docs`（历史版本重复）与 `i18n/en`（英文译文）、`static/`（图片） | 238 | 2.4M |
| langchain4j/langchain4j | https://github.com/langchain4j/langchain4j | main | `68c40fcf15f731665588ce838c5dc97bb56c7583` | Apache-2.0 | `docs/docs/**` 193 篇（intro / get-started / when-to-use-what / latest-release-notes / stability-and-versioning、tutorials 39 篇、integrations 152 篇）；`docs/README.md`；根 `README.md`、`CONTRIBUTING.md`、`SECURITY.md`、`CODE_OF_CONDUCT.md`；排除 `docs/versioned_docs/**`（与当前版重复的 193 篇历史版）、`docs/blog`、`docs/static`（图片）、各 Java 模块源码与 `src/test` 资源中的 md | 198 | 2.5M |
| langchain4j/langchain4j-examples | https://github.com/langchain4j/langchain4j-examples | main | `ab1faa7a167544a4c69868640346eeacbfb7e23a` | Apache-2.0 | 16 篇示例模块 README（agentic-tutorial、tutorials、mcp-github-example、google-ai-gemini、gpullama3.java、jlama、dbpedia、helidon、jakartaee-microprofile、javafx、payara-micro、wildfly、vespa 等）；排除 `.github/` 模板与 `other-examples/.../example-files/story-about-happy-carrot.md`（RAG 示例语料数据） | 16 | 45K |
| modelcontextprotocol/java-sdk | https://github.com/modelcontextprotocol/java-sdk | main | `5249165a597dec1b85e60dab7f33361eb79162fa` | MIT | 全部 `*.md` 30 篇（去掉 `.github/` 模板与 `AGENTS.md`）：根 README / CHANGELOG / MIGRATION-1.0 / MIGRATION-2.0 / RELEASE / ROADMAP / VERSIONING / DEPENDENCY_POLICY / SECURITY / CONTRIBUTING / CODE_OF_CONDUCT；`docs/**`（index、quickstart、overview、client、client-modern、server、server-modern、contribute、development、blog）；`conformance-tests/**` 6 篇；`mcp/README.md` 与 `mcp/src/main/javadoc/README.md` | 30 | 297K |
| liuyueyi/spring-ai-demo | https://github.com/liuyueyi/spring-ai-demo | master | `45b68a12ff725d2e0bf4dac358daa9f6cab6da30` | 未声明（无 LICENSE 文件） | 全部 `*.md` 82 篇：根 `README.md`、`docs/` 24 篇系统教程（01~17、A01~A05、D01、wechat-gen）、`S01~S20` 各模块 readme、`advance-projects/`、`app-projects/`、`agent-scope/`、`ali/`（Spring AI Alibaba L01~L08）、`v2/`（T01~T05）示例 README 与少量提示词/技能示例 md | 82 | 336K |
| NingNing0111/spring-ai-zh-tutorial | https://github.com/NingNing0111/spring-ai-zh-tutorial | master | `a23244afbe201c773dd23d03e47de73b0c75da2c` | 未声明（无 LICENSE 文件） | 全部 `*.md` 17 篇：根 `README.md` + `doc/` 下 15 篇中文教程（Spring AI 概述、2.x Chat 系列、3.x 图像系列、4.x Embedding/RAG 系列）+ 1 篇示例资源 README；未收 Java 源码 | 17 | 83K |
| datawhalechina/llm-universe | https://github.com/datawhalechina/llm-universe | main | `a1d24dd38f70521e0537a4aac1e91709d3795b1b` | 未声明（无 LICENSE 文件） | 全部 `*.md` 27 篇：根 `README.md`、`docs/`（README、_sidebar、C1~C6 共 11 篇）、`data_base/knowledge_db/prompt_engineering/` 9 篇 Prompt 指南、`notebook/` 下 5 篇说明/正文 md；原仓库主体为 ipynb（未收）、`figures/` 图片（未收）、`data_base` 下 Chroma 索引与 PDF/视频（未收） | 27 | 734K |
| **合计** | | | | | **9 个来源** | **916 篇来源文档** | **约 9.1M** |

> 说明：目录整体含本导航、来源清单与 `licenses/` 共 **929 个文件**，纯文本净大小约 **9.1MB**（`du -sb` 9,512,xxx 字节，`du -sh` 约 13MB 含 4K 块对齐）；无单文件超过 2MB（最大为 `langchain4j/docs/docs/tutorials/agents.md` 约 405KB，其次 `spring-ai-alibaba-website/blog/spring-ai-mcp-desc.md` 约 212KB）。

## 各来源备注

- **spring-projects/spring-ai**：Spring AI 官方参考文档（main，2.x 世代，Spring Boot 4 / Java 17+ 世代）。保留 Antora 目录结构 `spring-ai-docs/src/main/antora/modules/ROOT/{nav.adoc,pages,partials}`，入口 `pages/index.adoc`。图片（`images/*.svg` 等 81 个）未下载，`.adoc` 中 95 处 `image::`/`image:` 宏已改写为指向 `spring-ai-docs/src/main/antora/modules/ROOT/images/` 的 raw 外链（逐个校验存在于源仓库）。`xref:` 交叉引用指向同目录其它 `.adoc`，路径保留完整可对应。另收 30 篇模块 README（模型与向量库），未收 `spring-ai-docs/src/main/diagrams/`、源码与测试资源。
- **alibaba/spring-ai-alibaba**：主仓库以源码与示例工程为主，完整中文文档在官方文档站（见下一条 `spring-ai-alibaba/website`）。本条目保留根 README（版本矩阵：Spring AI 2.1.0 / Spring Boot 4.2.0 / MCP Java SDK 2.2.0 / Nacos 3.3.0）、`docs/` 5 篇 Graph 工程与 checkpoint 运维文档、`examples/` 各示例 README、admin/studio/starters 模块 README。未收 AI 编码助手指令（`AGENTS.md`、`CLAUDE.md`）、测试夹具（`src/test/**`、`src/main/resources` 下的 SKILL.md 与 agent 模板）与 admin 前端 `src/legacy` 页面文档。
- **spring-ai-alibaba/website**：**本目录中文资料的核心来源**。官方文档站（java2ai.com）源码，`README-zh.md` 说明 `2.1.x` 为当前默认版本，分别维护在 `docs`、`agents-docs`、`integration`、`ecosystem`；历史版本在 `*_versioned_docs`（未收），英文译文在 `i18n/en`（未收）。站内图片 `/img/...` 共 202 处，均改写为 `https://raw.githubusercontent.com/spring-ai-alibaba/website/<sha>/static/img/...`；站内路由链接 `/docs/...`、`/integration/...` 共 123 处补全为 `https://java2ai.com/...`（保持可直接点击）。部分相对链接由 Docusaurus 按插件路由解析（如 `../frameworks/...`、`../chatmodels/...`），本地为原样保留、可能无法直接跳转，需查在线站点。
- **langchain4j/langchain4j**：官方文档 Docusaurus 源文件。`docs/versioned_docs` 与 `docs/docs` 篇目一一对应（193 篇历史版），为控制体积只收当前版本 `docs/docs`。照片/示意图 `/img/...` 13 处改写为 `docs/static/img/...` 的 raw 外链。文档中部分链接指向 Docusaurus 分类页（`../category/...`）与未收录的示例源码，属原站写法。未收 `docs/blog`（28 篇，发布博客）与 `docs/versioned_inputs`。
- **langchain4j/langchain4j-examples**：仅收 README（16 篇），示例 Java 源码未收；README 中指向 `src/main/java/...` 的链接因此不会命中本地文件。
- **modelcontextprotocol/java-sdk**：MCP 官方 Java SDK（MIT）。`docs/` 为 mkdocs 源文件，含 modern client/server API 与 1.0/2.0 迁移文档；conformance-tests 说明与性能基准博客一并收录。
- **liuyueyi/spring-ai-demo**：中文，作者一灰灰（ppai.top / 一灰灰 Blog）。覆盖 Spring AI 1.1.2 → 2.x（`v2/` 目录）与 Spring AI Alibaba Agent Framework（`ali/` 目录）示例；README 与各模块 readme 中指向 `pom.xml`、`src/main/java/...`、`.env.example` 等源码/配置文件的链接未命中本地（源码未收录）。原仓库无 LICENSE，仅个人学习参考。
- **NingNing0111/spring-ai-zh-tutorial**：中文轻量教程（`doc/` 15 篇）。`doc/3.1`、`doc/3.2` 中 Java 代码块里的 `<img src='%s' alt='%s'>` 模板字符串已保持原样（未被误改写为外链）。教程中的图片 `doc/images/*.png` 未下载，正文图片链接已改写为 raw 外链。原仓库无 LICENSE，仅个人学习参考。
- **datawhalechina/llm-universe**：中文，Datawhale「动手学大模型应用开发」。原仓库正文在 `docs/`（VuePress 风格，`_sidebar.md` 为目录），另有 `notebook/` 下 ipynb（**未收**，仅收其中同名 `.md` 说明）。图标/流程图 245 张未收，正文图片链接已改写为 raw 外链；其中 4 处为**原仓库本身即失效**的图片路径（`docs/figures\C6-1-...` 使用反斜杠、以及 `data_base/knowledge_db/figures/C1/*` 在仓库中不存在），改写后仍指向不存在的文件，属上游问题。README 中指向 `./notebook/C2 .../` 等 ipynb 目录的链接本地不命中。原仓库无 LICENSE，仅个人学习参考。

## 许可证文件

`licenses/` 目录（11 个文件）：

- `spring-projects__spring-ai-LICENSE` / `spring-projects__spring-ai-NOTICE` — Apache-2.0
- `alibaba__spring-ai-alibaba-LICENSE` — Apache-2.0
- `spring-ai-alibaba__website-LICENSE` — Apache-2.0
- `langchain4j__langchain4j-LICENSE` — Apache-2.0；`langchain4j__langchain4j-LOGO_LICENSE.md` — Logo 商标使用声明
- `langchain4j__langchain4j-examples-LICENSE` — Apache-2.0
- `modelcontextprotocol__java-sdk-LICENSE` — MIT
- `liuyueyi__spring-ai-demo-LICENSE-NOTE.txt` — 原仓库未声明许可证，仅供个人学习参考，版权归原作者
- `NingNing0111__spring-ai-zh-tutorial-LICENSE-NOTE.txt` — 原仓库未声明许可证，仅供个人学习参考，版权归原作者
- `datawhalechina__llm-universe-LICENSE-NOTE.txt` — 原仓库未声明许可证，仅供个人学习参考，版权归原作者

## 未收录 / 候选评估

- **datawhalechina/happy-llm**（中文 LLM 入门教程）：已验证仓库存在，但与已收 `llm-universe` 主题重叠（LLM 基础 / 训练与部署为主，且含大量 notebook 与图片），本目录聚焦 AI 后端开发，未收。
- **langgenius/dify-docs**（Dify 中文文档，AI 应用 / 工作流 / RAG 平台）：已验证仓库存在，但其定位是低代码 LLM 应用平台的使用文档，与 Java 后端开发主线关联较弱，且多语言 / 多版本目录体积大；本目录以「代码级框架文档 + 实战」为主，未收，如需可在「AI 平台」类主题补充。
- **langchain4j/langchain4j 的 `docs/versioned_docs`、`docs/blog`**：与当前版本重复 / 非教程正文，未收。
- **spring-ai-alibaba/website 的 `*_versioned_docs`、`i18n/en`**：历史版本重复与英文译文，未收；当前中文版已覆盖全部主题。
- 其它候选（WebSearch 检索时出现的 `wyrmjin/spring-ai-study`、`java-ai-tech/spring-ai-summary`、`Juncai22/spring-ai-agent-learning`、`x-PiXiu/LangChain4jTestDemo` 等）：规模或文档体系不及已选的 `liuyueyi/spring-ai-demo` 与 `NingNing0111/spring-ai-zh-tutorial`，且多为示例代码仓库，未收。
- 许可证提醒：`liuyueyi/spring-ai-demo`、`NingNing0111/spring-ai-zh-tutorial`、`datawhalechina/llm-universe` 均未声明 LICENSE；其余均为宽松许可（Apache-2.0 / MIT），可用于学习与二次整理（Apache-2.0 需保留 NOTICE / 版权声明）。
