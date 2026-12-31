# 来源清单（05-database）

收集日期：2026-12-31
收集方式：只读克隆各仓库默认分支（`git clone --depth 1 --filter=blob:none --sparse`），仅拷贝 `.md` / `.asciidoc` 等纯文字文件，保留原相对路径；图片、视频、PDF、压缩包等一律未入库，文中的相对图片链接已改写为固定 commit 的 `raw.githubusercontent.com` 链接。
`fallback`：本目录只收录文字资料，**未收录任何 PDF 电子书、付费课程打包文件或盗版书籍**。

## 一、来源总表

| # | 仓库（owner/repo） | 链接 | 默认分支 HEAD commit | License | 拷贝范围 | 文件数 | 大小（字节 / MiB） | 语言 / 备注 |
|---|---|---|---|---|---|---|---|---|
| 1 | Snailclimb/JavaGuide | https://github.com/Snailclimb/JavaGuide | `65aae236c7a03993bee990e087ba316502475a28` | Apache-2.0 | `docs/database/` 下全部 `.md`（MySQL、Redis、SQL、Elasticsearch、MongoDB、数据库基础、NoSQL、字符集） | 46 | 1,107,073 / 1.06 | 中文；只取 database 部分，未取仓库其他章节 |
| 2 | CyC2018/CS-Notes | https://github.com/CyC2018/CS-Notes | `fee5d2f7394c75bd5fb61b110c05a12a1b64c30c` | CC BY-NC-SA 4.0（README 声明，仓库无 LICENSE 文件） | `notes/` 下 8 篇数据库相关笔记（MySQL、Redis、Redis-进阶、Elasticsearch、SQL 语法、SQL 练习、SQL（合并提示）、数据库系统原理） | 8 | 390,016 / 0.37 | 中文；图片（`notes/pics/`）未入库，链接指向原仓库 |
| 3 | redis/redis-doc | https://github.com/redis/redis-doc | `1044224477fceacc5af56a636b0a7495d19e533c` | CC BY-SA 4.0（COPYRIGHT 亦声明） | `docs/`、`commands/` 下全部 `.md`，加根 `README.md`、`COPYRIGHT` | 471（470 md + COPYRIGHT） | 1,952,192 / 1.86 | 英文；Redis 官方旧文档仓库，作者提示已被 `redis/docs` 取代；`clients/`（JSON 列表）未收 |
| 4 | elasticsearch-cn/elasticsearch-definitive-guide | https://github.com/elasticsearch-cn/elasticsearch-definitive-guide | `9a6ce9b6223253002dcf8d0ad02ca3916c8e041b` | CC BY-NC-ND 3.0 | 默认分支 `cn` 下全部 `.asciidoc`（350 个，含 `book.asciidoc`、`Preface.asciidoc` 及 38 个子目录） | 350 | 1,249,218 / 1.19 | 中文译本《Elasticsearch 权威指南》，**原格式为 AsciiDoc（`.asciidoc`）**，非 Markdown；`images/`、`pdf/`、`*.html` 未收 |
| 5 | dunwu/db-tutorial | https://github.com/dunwu/db-tutorial | `47d7d1552f1be6cde030d44b19d976553965886a` | CC BY-NC-SA 4.0 | `docs/12.数据库/` 下全部 `.md` + 根 `README.md` | 88（87 md + README） | 1,328,527 / 1.27 | 中文；覆盖数据库综合、数据库中间件、MySQL、PostgreSQL/H2/Sqlite、MongoDB、Redis、HBase/Cassandra、Elasticsearch/Elastic Stack；目录内 1 个 PDF 已剔除 |
| 6 | crisxuan/bestJavaer | https://github.com/crisxuan/bestJavaer | `8c9caa12616c2220edf3dd6d0d61262eb447acd3` | CC BY-SA 4.0（文档部分；代码部分为 MIT） | `archive-bestjavaer/mysql/*.md`（4 篇）与 `archive-bestjavaer/interview-answer/mysql-interview.md`（1 篇） | 5 | 187,566 / 0.18 | 中文；MySQL 专题（基础、进阶、提高、优化、面试），属于仓库归档区历史内容；归档区图片在原仓库已替换为占位 SVG |
| 7 | apache/shardingsphere-doc | https://github.com/apache/shardingsphere-doc | `ce8fd3fe7502accd3c8a6679db89792228b152ec` | Apache-2.0（Apache ShardingSphere 项目；`document/current/cn/` 为中文文档） | `document/current/cn/` 下全部 `.md`（仅 `current`，不含各历史版本；不含 html/pdf/图片） | 270 | 850,769 / 0.81 | 中文；分库分表 / ShardingSphere 官方中文文档（概念、功能、JDBC/Proxy 配置、DistSQL、开发手册） |
| — | **合计（内容文件）** | — | — | — | — | **1238** | **7,065,361 / 6.74** | 其中 `.md` 887 个、`.asciidoc` 350 个、`COPYRIGHT` 1 个 |
| — | `licenses/` | — | — | — | 各来源许可证文本（7 个文件） | 7 | 84,404 / 0.08 | 见下文“许可证说明” |
| — | **本目录总计** | — | — | — | — | **1247**（内容 1238 + licenses 7 + 导航 README/SOURCES 2） | **7,196,387 / 6.86** | 远低于 40MB / 4000 文件上限 |

> 说明：大小按文件实际字节数统计（`du -sh` 因块对齐会偏大，显示约 11MB）。单文件最大为 `redisdoc/docs/reference/modules/modules-api-ref.md`（约 315KB），不存在超过 2MB 的文件。

## 二、各来源细节

### 1. Snailclimb/JavaGuide（Apache-2.0）
- 仓库：https://github.com/Snailclimb/JavaGuide ，commit `65aae236c7a03993bee990e087ba316502475a28`（main）。
- 拷贝：`docs/database/**` 的 46 个 `.md`，落到 `javaguide/`（即原 `docs/database/` 内容为根）。
- 内容：`README.md`（数据库知识体系导览）、`basis.md`、`nosql.md`、`character-set.md`、`sql/`（7 篇）、`mysql/`（17 篇：索引、事务隔离、MVCC、三大日志、执行计划、备份恢复、优化规范、隐式转换导致索引失效、查询缓存、自增主键、千行 MySQL 学习笔记、MySQL 常见面试题等）、`redis/`（14 篇：数据结构、持久化、集群、缓存基础/读写策略、阻塞问题、内存碎片、跳表、Stream MQ、延迟任务、面试题上下）、`elasticsearch/elasticsearch-questions-01.md`、`mongodb/`（3 篇）。
- 图片：原 `docs/database/**/images/*`（svg/png/drawio）未入库；Markdown 中相对图片链接（152 处引用）已改写为 `https://raw.githubusercontent.com/Snailclimb/JavaGuide/65aae236.../docs/database/...`。
- 注意：`docs/database/mysql/mysql-to-elasticsearch-sync.md` 中有一处图片指向 `docs/ai/rag/images/...`（本仓库其他目录），已按固定 commit 改写，仍可在线访问。

### 2. CyC2018/CS-Notes（CC BY-NC-SA 4.0）
- 仓库：https://github.com/CyC2018/CS-Notes ，commit `fee5d2f7394c75bd5fb61b110c05a12a1b64c30c`（master）。
- 拷贝：`notes/` 下 8 篇与数据库相关的笔记，落到 `csnotes/notes/`：
  `MySQL.md`、`Redis.md`、`Redis - 进阶.md`、`Elasticsearch.md`、`SQL 语法.md`、`SQL 练习.md`、`SQL.md`（仅 80 字节，内容为“已合并到 SQL 语法.md”的提示）、`数据库系统原理.md`。
- 图片：`notes/pics/*` 未入库；HTML `<img src>` 相对路径已改写为 `https://raw.githubusercontent.com/CyC2018/CS-Notes/fee5d2f7.../notes/pics/...`。
- 许可证：仓库根目录**没有 LICENSE 文件**；README “License” 一节以 CC BY-NC-SA 4.0 图标声明“署名、非商业性使用、相同方式共享”，转载需标明页面地址。本目录按该声明处理，版权归作者 CyC2018。

### 3. redis/redis-doc（CC BY-SA 4.0）
- 仓库：https://github.com/redis/redis-doc ，commit `1044224477fceacc5af56a636b0a7495d19e533c`（master）。
- 拷贝：`docs/**`（`about`、`connect`、`data-types`、`get-started`、`install`、`interact`、`management`、`manual`、`reference` 共 98 个 md）、`commands/**`（371 个命令参考 md，含 `commands/_index.md`），以及根 `README.md`、`COPYRIGHT`。
- 未收：`clients/`（412 个客户端 JSON 元数据）、`libraries/`、`modules/`、`tools/`、`resources/`（图片/二进制）等。
- 许可证：根 `LICENSE` 为 CC BY-SA 4.0；`COPYRIGHT` 注明文档版权 (C) 2009-2014 Salvatore Sanfilippo，CC BY-SA 4.0。
- 注意：仓库 `README.md` 顶部提示该仓库已被新仓库 https://github.com/redis/docs 取代、即将归档；内容仍是 Redis 官方命令与运维文档的权威英文版本，命令名与语义仍适用。
- 图片：`docs/` 内 5 处相对图片链接（如 `Data_size.png`、`NUMA_chart.gif`、`lru_comparison.png`）已改写为 `https://raw.githubusercontent.com/redis/redis-doc/10442244.../docs/...`。

### 4. elasticsearch-cn/elasticsearch-definitive-guide（CC BY-NC-ND 3.0）
- 仓库：https://github.com/elasticsearch-cn/elasticsearch-definitive-guide ，默认分支 `cn`，commit `9a6ce9b6223253002dcf8d0ad02ca3916c8e041b`。
- 拷贝：仓库全部 `.asciidoc`（350 个，约 1.19 MiB），保留原目录结构；入口 `book.asciidoc`（总目录，include 各章），另有 `Preface.asciidoc`、`foreword.asciidoc`、`LICENSE.asciidoc` 以及 `010_Intro/`、`030_Data/`、`100_Full_Text_Search/`、`300_Aggregations/`、`410_Scaling/`、`500_Cluster_Admin/`、`stash/` 等章节。
- 未收：`images/`（57 png + 45 svg）、`pdf/`（11 个 PDF）、`*.html`、`scripts/`、`theme/`、测试 JSON 等。
- 图片：原文 `image::images/xxx.png[...]` 共 52 处（29 个文件）已改写为 `image::https://raw.githubusercontent.com/elasticsearch-cn/elasticsearch-definitive-guide/9a6ce9b6.../images/xxx.png[...]`。
- 许可证：`LICENSE.asciidoc` 声明 CC BY-NC-ND 3.0（署名-非商业性使用-禁止演绎），仅适合个人学习，请勿商用或改编再分发。原书为 Elastic 官方 *Elasticsearch: The Definitive Guide*，中文社区翻译。

### 5. dunwu/db-tutorial（CC BY-NC-SA 4.0）
- 仓库：https://github.com/dunwu/db-tutorial ，commit `47d7d1552f1be6cde030d44b19d976553965886a`（master）。
- 拷贝：`docs/12.数据库/` 下 87 个 `.md` + 根 `README.md`，保留原目录层级（`dbtutorial/docs/12.数据库/...`）。
- 内容分区：`01.数据库综合`（NoSQL 技术选型、数据结构与数据库索引）、`02.数据库中间件`（ShardingSphere 简介/JDBC、Flyway）、`03.关系型数据库`（综合面试/SQL 语法基础与高级/扩展 SQL/SqlCheatSheet、MySQL 10 篇、PostgreSQL/H2/Sqlite）、`04.文档数据库/MongoDB`（11 篇）、`05.KV数据库/Redis`（10 篇）、`06.列式数据库`（HBase 12 篇 + Cassandra）、`07.搜索引擎数据库`（Elasticsearch 16 篇 + Elastic Stack/Filebeat/Kibana/Logstash 8 篇）。
- 未收：`docs/12.数据库/` 下 1 个 PDF 文件（按要求剔除）；`codes/`、`assets/` 等代码/资源目录未收。
- 图片：正文图片均为外链（`raw.githubusercontent.com/dunwu/images/...` 或图床），无需改写；改写脚本扫描 88 个文件，0 处本地图片引用。

### 6. crisxuan/bestJavaer（文档 CC BY-SA 4.0）
- 仓库：https://github.com/crisxuan/bestJavaer ，commit `8c9caa12616c2220edf3dd6d0d61262eb447acd3`。
- 拷贝：`archive-bestjavaer/mysql/mysql-basicall.md`（约 66KB）、`mysql-develop.md`（约 18KB）、`mysql-improve.md`（约 42KB）、`mysql-optimization.md`（约 34KB），以及 `archive-bestjavaer/interview-answer/mysql-interview.md`（约 28KB），共 5 个文件。
- 说明：该仓库主线内容已迁移为站点（`works/` 与 `ai-articles/` 等），`archive-bestjavaer/` 是归档的历史系统文章；这 5 篇是成体系的 MySQL 专题（基础 → 进阶 → 提高 → 优化 → 面试），因此单独收录。归档区正文中的图片在原仓库已被统一替换为 `assets/archive-image-unavailable.svg` 占位图，本目录保留原样并改写为固定 commit 链接。
- 许可证：根 `LICENSE` 为 CC BY-SA 4.0（文档、文章、图片等）；`LICENSE-MIT` 仅适用于代码/脚本，本目录只收文档，故只复制 CC BY-SA 4.0。

### 7. apache/shardingsphere-doc（Apache-2.0）
- 仓库：https://github.com/apache/shardingsphere-doc ，commit `ce8fd3fe7502accd3c8a6679db89792228b152ec`。
- 拷贝：`document/current/cn/` 下 270 个 `.md`，保留原路径 `shardingsphere-doc/document/current/cn/...`。
  - `quick-start/`（JDBC / Proxy 快速开始）
  - `features/`（`sharding`、`readwrite-splitting`、`encrypt`、`mask`、`shadow`、`transaction`、`migration`、`management`、`observability`、`db-gateway`、`sql-federation` 的概念、限制、附录）
  - `user-manual/shardingsphere-jdbc/`（Java API、YAML 配置、算法）、`user-manual/shardingsphere-proxy/`（启动、YAML 配置、CDC、迁移）、`user-manual/distsql/`（RQL/RAL/RDL 语法，142 篇）、`user-manual/common-config/`（内置算法：分片、加密、脱敏、影子库、负载均衡、分布式事务等 + props + SQL Hint，共 12 篇）、`user-manual/shardingsphere-mcp/`（18 篇）、`user-manual/error-code/`、`reference/sharding/`（解析、路由、改写、执行、归并，5 篇）、`reference/transaction/`（2 篇）、`dev-manual/`（内核开发手册，10 篇）、`test-manual/`（4 篇）。
- 未收：`document/` 下的历史版本目录（1.0.0 ~ 5.5.3 及 `legacy`）、`document/current/en`（英文版）、全部 HTML/PDF/图片/字体/站点资源，以及 `old_version_*` 等。
- 许可证：`document/current/cn/` 内容随 Apache ShardingSphere 项目以 Apache-2.0 发布（`.asf.yaml` 带 ASF 许可头）；但该文档仓库根目录的 `LICENSE.txt` 实际是内置字体 Source 的 SIL OFL 1.1 许可。为清晰起见，`licenses/` 下同时保存了：
  - `apache__shardingsphere-doc-LICENSE-Apache-2.0.txt`：取自 apache/shardingsphere 主仓库 commit `b65733816d4401106a87f000b8b67cbf187e1491` 的 `LICENSE`；
  - `apache__shardingsphere-doc-LICENSE-font-OFL.txt`：文档仓库根 `LICENSE.txt`（字体 OFL）。

## 三、许可证文件对照（`licenses/`）

| 文件 | 对应来源 | 许可证 |
|---|---|---|
| `Snailclimb__JavaGuide-LICENSE` | Snailclimb/JavaGuide | Apache License 2.0 |
| `redis__redis-doc-LICENSE` | redis/redis-doc | CC BY-SA 4.0 |
| `elasticsearch-cn__elasticsearch-definitive-guide-LICENSE` | elasticsearch-cn/elasticsearch-definitive-guide | CC BY-NC-ND 3.0（`LICENSE.asciidoc` 原文） |
| `dunwu__db-tutorial-LICENSE` | dunwu/db-tutorial | CC BY-NC-SA 4.0 |
| `crisxuan__bestJavaer-LICENSE` | crisxuan/bestJavaer | CC BY-SA 4.0（文档部分） |
| `apache__shardingsphere-doc-LICENSE-Apache-2.0.txt` | apache/shardingsphere-doc（内容） | Apache License 2.0 |
| `apache__shardingsphere-doc-LICENSE-font-OFL.txt` | apache/shardingsphere-doc（根 LICENSE.txt） | SIL Open Font License 1.1 |
| —（无文件） | CyC2018/CS-Notes | 原仓库未放置 LICENSE 文件，README 声明 CC BY-NC-SA 4.0；版权归原作者，仅供个人学习参考 |

> 所有收录内容版权归原作者/社区所有；各来源许可证条款（尤其 NC 非商业、ND 禁止演绎、SA 相同方式共享）请在再利用前自行确认。

## 四、未收录的候选与说明

| 候选 | 处理 | 原因 |
|---|---|---|
| PostgreSQL 官方文档 / MongoDB 官方文档 | 未独立收录 | 体积大且多为 HTML 站点；`dunwu/db-tutorial` 已含 PostgreSQL、MongoDB 中文入门。需要官方原文可访问：https://www.postgresql.org/docs/ 、https://www.mongodb.com/docs/manual/ |
| apache/shardingsphere 主仓库文档目录 | 未收 | 改由官方文档仓库 `apache/shardingsphere-doc` 的 `document/current/cn` 收录，避免重复与体积膨胀（文档仓库全量 11.6 万文件、`document/current/cn` 含 HTML 时达 434MB） |
| apache/shardingsphere-doc 的 HTML/PDF/历史版本/英文版 | 未收 | 非纯文字 md 或体积/重复考虑 |
| elasticsearch-definitive-guide 的 `images/`、`pdf/` | 未收 | 图片改写为 raw 外链；PDF 按规则不收 |
| 其他“MySQL 是怎样运行的 / MySQL 实战 45 讲”个人笔记仓库（如 `rentianle2025/Tyler-Study-Note`、`JaycefuH/myNotes`、`shejunyu/mysql_note` 等） | 未收 | 多为个人低星仓库、内容零散且部分含盗版课程配套资料/PDF；改收高星且成体系的 `dunwu/db-tutorial` 与 `crisxuan/bestJavaer` MySQL 专题 |
| PDF 电子书、讲座 PPT、付费课程材料 | 一律未收 | 版权与任务规则禁止 |
