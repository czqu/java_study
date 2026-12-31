# 来源清单（大数据与数据工程）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


> 采集日期：2027-01-01
> 采集范围：仅文字资料（`.md`，另含 `DataX/license.txt`），**不含任何图片 / 视频 / PDF / 电子书 / ipynb / 二进制**。
> Markdown 中的图片链接已改写为指向原仓库固定 commit 的 `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 链接。
> 所有仓库均以 `git clone --depth 1 --filter=blob:none --sparse` 稀疏克隆默认分支后按扩展名或目录筛选检出；未使用 `api.github.com`。
> 新建主题目录 `11-bigdata/`，本批次共 10 个来源仓库（全部为第二批新增）。

## 已收录来源

| 仓库 | 链接 | commit SHA | License | 拷贝范围（保留原相对路径） | 文件数 | 大小 | 备注 |
| ---- | ---- | ---------- | ------- | -------------------------- | ------ | ---- | ---- |
| heibaiying/BigData-Notes | https://github.com/heibaiying/BigData-Notes | `3898939aca387c25b3eb4e51ef49dfccca8543ed`（master） | 未声明（无 LICENSE 文件，见 `licenses/heibaiying__BigData-Notes-LICENSE-NOTE.txt`） | 根 `README.md` + `notes/` 下全部 Markdown（100 篇：Hadoop/Hive/Spark/Flink/HBase/Kafka/Storm/Sqoop/Flume/Azkaban/Scala 及 `notes/installation/` 18 篇安装文档）；未收 `pictures/` 图片 | 101 | 0.99M | 中文大数据入门笔记；正文图片多为 Gitee 外链，无需改写 |
| wangzhiwubigdata/God-Of-BigData | https://github.com/wangzhiwubigdata/God-Of-BigData | `4b83d906ac7b74d3966f2c806bd41ae5215a4fc6`（master） | 未声明（无 LICENSE 文件，见 `licenses/wangzhiwubigdata__God-Of-BigData-LICENSE-NOTE.txt`） | 根 `README.md` + 大数据相关子目录：`Flink/`(17)、`Flink漫谈系列/`(4)、`Hadoop/`(2)、`Kafka/`(8)、`zookeeeper/`(4)、`面试系列/`(33)、`分布式理论/`(11)、`RPC/`(3)、`实战系列文章/`(6)、`WechatArticles/`(1)；未收 `大数据框架学习/`（与 BigData-Notes 重复）、`JVM/`、`Java高级特性增强/`、`NIO/`、`Netty/`、`并发容器/`、`Linux基础/` | 90 | 0.87M | 中文“大数据成神之路”；`.resources/` 内图片（含空格路径）改写为 raw 链接；1 处上游 Evernote 本地 URI 无法改写 |
| apache/flink | https://github.com/apache/flink | `5d9cdeb901338b31da7b459fc92a036d02b4a945`（master） | Apache-2.0（`licenses/apache__flink-LICENSE`） | `docs/content.zh/docs/**` 全部 Markdown（中文官方文档核心章节）：`concepts/`(14)、`getting-started/`(6)、`learn-flink/`(8)、`dev/`(125)、`sql/`(113)、`connectors/`(48)、`deployment/`(54)、`ops/`(29)、`libs/`(3)、`internals/`(8)；未收英文 `docs/content/`、站点模板/主题/静态资源、`release-notes` | 408 | 3.75M | 中文；`/fig/` 根绝对路径图片改写为 `docs/static/fig/` raw 链接 |
| apache/spark | https://github.com/apache/spark | `d80ba28760786597620b65f08e173ab0c9e36db5`（master） | Apache-2.0（`licenses/apache__spark-LICENSE`） | `docs/` 下全部 Markdown（英文官方文档）：`quick-start.md`、RDD/SQL/Streaming/Structured Streaming 编程指南、`sql-ref*`、`mllib-*`、`tuning.md`、`configuration.md`、`cluster-overview.md`、`spark-standalone.md`、`job-scheduling.md`、`monitoring.md`、`security.md`、`api/` 等；未收站点配置（`_config.yml`/`_includes`/`_layouts`）、图片与 html | 252 | 3.60M | 英文；`docs/img/` 相对图片链接已改写为 raw 链接（16 篇） |
| ClickHouse/ClickHouse | https://github.com/ClickHouse/ClickHouse | `65e1ca7fd2f70a614bd15aa24f1c70d92b9c6219`（master） | Apache-2.0（`licenses/ClickHouse__ClickHouse-LICENSE`） | `docs/zh/` 下核心章节：`get-started/`(90)、`concepts/`(175)、`guides/`(148)、`reference/`(268，含 `engines/database-engines`、`engines/table-engines/mergetree-family|log-family|special|integrations`、`statements`、`data-types`)；未收 `integrations`、`products`、`resources`、`clickstack`、`chdb`、`agents`、`_site`（上游 `docs/zh` 约 3027 篇 mdx） | 681 | 7.67M | 中文；上游为 Mintlify `.mdx`，已按纯文本重命名为 `.md`（frontmatter 与 JSX 组件保留）；`/images/...` 改写为 `docs/images/` raw 链接 |
| apache/doris-website | https://github.com/apache/doris-website | `2792bb9e31a020c7191e71579b2d4620c8f9d824`（master） | Apache-2.0（`licenses/apache__doris-website-LICENSE`） | `i18n/zh-CN/docusaurus-plugin-content-docs/current/**` 全部（中文）：`sql-manual/`(1034)、`admin-manual/`(206)、`data-operate/`(107)、`lakehouse/`(89)、`query-acceleration/`(50)、`connection-integration/`(48)、`table-design/`(47)、`install/`(34)、`query-data/`(13)、`observability/`(12)、`compute-storage-decoupled/`(10)、`faq/`(7)、`migration/`(5)、`getting-started/`(4)、`features-architecture/`(4)、`ai/`(2)、`data-governance/`(1)；未收 `version-3.x`/`version-4.x`、`blog`、`community`、`course`、`releases`、英文 `docs/`、`static/` 图片、站点源码 | 1673 | 10.42M | 中文；含 44 个 `.mdx` 已转 `.md`；`/images/...` 改写为 `static/images/` raw 链接。原候选 `apache/doris` 仓库内 `docs/zh-CN/` 仅剩 1 篇 README，中文文档已迁移至本仓库，故改收本仓库 |
| alibaba/DataX | https://github.com/alibaba/DataX | `0dd8de1d53c01097dde6802725a8303d37024eab`（master） | Apache-2.0（`license.txt`，见 `licenses/alibaba__DataX-LICENSE`） | 仓库内全部 Markdown 107 篇（根 `README.md`、`introduction.md`、`userGuid.md`、`dataxPluginDev.md` + 各 Reader/Writer 插件 `*/doc/*.md`）+ `license.txt`；未收 Java 源码、`core/src/main/script` 等非 md 内容 | 108（107 md + `license.txt`） | 0.96M | 中文为主、插件文档含英文；少量相对图片已改写 |
| apache/seatunnel | https://github.com/apache/seatunnel | `e7252a27ff5174d9060369b6855605ccfe477935`（dev） | Apache-2.0（`licenses/apache__seatunnel-LICENSE`） | `docs/zh/**` 中文文档：`connectors/`(366)、`getting-started/`(44)、`engines/`(38)、`transforms/`(33)、`architecture/`(21)、`introduction/`(18)、`developer/`(17)、`edge-agent/`(10)、`tools/`(5)、`ai-cli/`(4)、`changelog/`(1)、`faq.md`(1)，另含根 `README.md`；未收 `docs/en`、图片、源码；上游 44 个 0 字节 `connectors/changelog/connector-*.md` 已删除 | 559 | 5.34M | 中文；图片改写为 raw 链接（含根 README 的 `docs/images/...`） |
| lw-lin/CoolplaySpark | https://github.com/lw-lin/CoolplaySpark | `d4880cfb051d3e03ba8d8189eb3699000628ebdc`（master） | 未声明（无 LICENSE 文件，见 `licenses/lw-lin__CoolplaySpark-LICENSE-NOTE.txt`） | 仓库内全部 Markdown 22 篇：`README.md`、`Spark Streaming 源码解析系列/`、`Structured Streaming 源码解析系列/`、`Spark 样例工程/README.md`、`Spark 资源集合/README.md`；未收 `*.imgs/` 图片、项目源码 | 22 | 0.23M | 中文 Spark Streaming / Structured Streaming 源码解析；相对图片已改写为 raw 链接 |
| JerryLead/SparkInternals | https://github.com/JerryLead/SparkInternals | `86e6a913f6eb763f0371a0e8ecfe9c7d4e8da428`（master） | 未声明（无 LICENSE 文件，见 `licenses/JerryLead__SparkInternals-LICENSE-NOTE.txt`） | `Introduction.md`、`readme.md`、`SUMMARY.md` + `markdown/*.md`（中文正文 8 篇 + `readme.md`）+ `EnglishVersion/*.md`(3)；未收 `markdown/thai/`、`markdown/english/`、`PNGfigures/`、`Graphs/`、`pdf/` | 15 | 0.19M | 中文《Spark 内核剖析》（带英文导读）；相对图片（`PNGfigures/` 等）已改写为 raw 链接 |
| **合计** | | | | | **3909**（3908 md + `DataX/license.txt` 1） | **约 34.1M** | 目录最终共 **3921** 个文件（来源文件 3909 + `licenses/` 10 + `README.md`/`SOURCES.md` 2），文本约 **34.2 MB**（磁盘约 45 MB） |

## 未收录 / 剔除说明

- **候选仓库核验（均用 `git ls-remote` 验证默认分支，未使用 `api.github.com`）**：
  - `apache/doris`（master `b0efc6af3a722ba5a9701dc5ea6cceda66423df0`）：已核验存在，但仓库内 `docs/zh-CN/` 仅剩 `README.md` 1 篇，中文文档已迁至独立仓库 `apache/doris-website`，故改为收录 `apache/doris-website`（master `2792bb9e31a020c7191e71579b2d4620c8f9d824`）。
  - `apache/hive`（master `ed3c9d0853c5fbb8b9176053c93460ae0b5657db`）：已核验，仓库内没有官方参考文档（Markdown/AsciiDoc 仅 dev-support 与 docker 说明），官方文档不在该仓库内，未收录；建议直接查阅官网文档 https://hive.apache.org/ 。
  - `apache/hbase`（master `fda9816a0f1e4863770da2aef044461a08ad38ad`）：已核验，仓库内 `.md`/`.adoc` 仅 24 篇（dev-support 设计与构建说明、`hbase-website` 站点落地页文案），无成体系参考手册，未收录；官方参考指南见 https://hbase.apache.org/book.html 。
  - `MoRan1607/BigDataGuide`（master `f0a07254c590dcd8967f45b30bc8c454bd825a4d`）：已核验，仓库内仅 7 篇 Markdown（大部分为视频/知识星球/面经链接索引），文字内容价值低，未收录。
  - `zhisheng2018/flink-learning`、`AccumulateMore/BigData`、`SmartSi/BigData`：`git ls-remote` 返回 Repository not found（仓库不存在或已更名），未收录。
- **God-Of-BigData 取舍**：`大数据框架学习/` 下的文件（Azkaban、Flume、HDFS、Hive、Spark、Storm 等）与 `BigData-Notes/notes/` 文件名、内容重复，未重复收录；`JVM/`、`Java高级特性增强/`、`NIO/`、`Netty/`、`并发容器/` 属 Java 基础/并发主题（已在 `docs/01-java` 等目录覆盖）、`Linux基础/` 属运维基础，均未收录；`面试系列/pics/` 为图片目录未收录。
- **Spark 官方文档**：`apache/spark` 的 `docs/` 仅有英文文档（252 篇 md，约 3.6 MB），未做语言筛选，全部收录并低于 8 MB 限制；未收 `_config.yml`、`_includes/`、`_layouts/`、`css/`、`js/`、`img/` 等站点资源。
- **Flink 官方文档**：只取中文 `docs/content.zh/docs/**`（408 篇、约 3.75 MB，≤ 20 MB 限制），未收英文 `docs/content/`（体量大且与中文重复）、`release-notes`、Hugo 站点布局与静态图片。
- **ClickHouse / Doris 文档格式说明**：两仓库官方文档已迁移为 `.mdx`（Mintlify / Docusaurus），不属于标准 Markdown 扩展名；按第一批 `apache/zookeeper` 的处理先例，仅保留纯文本内容并重命名为 `.md`（未做 JSX 渲染转换，frontmatter 保留）。ClickHouse 上游 `docs/zh` 约 3027 篇，按“核心”只取 get-started / concepts / guides / engines / statements / data-types 共 681 篇（约 7.67 MB，≤ 15 MB）；Doris 中文文档 `current/` 共 1673 篇约 10.42 MB（≤ 15 MB），全部收录。
- **upstream 已知问题**：
  - `God-Of-BigData/Flink/Flink从入门到放弃(入门篇4)-DataStreamAPI.md` 中有 1 处图片使用 Evernote 本地 URI（`evernotecid://...`），非网络地址，保持原样。
  - `clickhouse-docs/zh/concepts/features/interfaces/web-ui-notebook.md` 及 `.../web-sql/notebook.md` 中的 `images/pic.png` 仅为正文行内代码示例（不是真实图片引用），保持原样。
  - ClickHouse/Doris 文档中指向文档站的绝对链接（如 `/docs/...`、`/zh/...`）保持上游原样，离线不可跳转。
- **0 字节文件**：`apache/seatunnel` 的 `docs/zh/connectors/changelog/connector-*.md` 共 44 个上游为空文件，无内容，未收录；其余来源未发现 0 字节文件。
- **非文字内容**：全部来源的图片、示例工程源码、jar、PDF（如 `SparkInternals/pdf/`）、`*.imgs/`、`.resources/` 图片、ipynb 均未下载。

## 处理记录

1. **克隆与检出**：`git clone --depth 1 --filter=blob:none --sparse --no-checkout` 后 `git sparse-checkout set --no-cone <路径模式>` 再 `git checkout <默认分支>`。BigData-Notes、God-Of-BigData、DataX、CoolplaySpark、SparkInternals 以 `*.md` 全仓检出后人工挑选；Flink 只检出 `docs/content.zh/docs/**/*.md`；Spark 只检出 `docs/**/*.md`；ClickHouse 只检出 `docs/zh/{get-started,concepts,guides,reference/engines,reference/statements,reference/data-types}/**/*.mdx`；Doris 只检出 `i18n/zh-CN/docusaurus-plugin-content-docs/current/**/*.{md,mdx}`；SeaTunnel 只检出 `docs/zh/**/*.md`。
2. **拷贝与路径**：`rsync -a --include='*/' --include='*.md' --exclude='*'` 保留原相对路径；去掉来源仓库前缀后的目录结构：`flink-docs/content.zh/docs/...`（对应 `docs/content.zh/docs/...`）、`spark-docs/*.md`（对应 `docs/*.md`）、`clickhouse-docs/zh/...`（对应 `docs/zh/...`）、`doris-docs/current/...`（对应 `i18n/zh-CN/docusaurus-plugin-content-docs/current/...`）、`seatunnel-docs/zh/...`（对应 `docs/zh/...`），其余来源保留仓库相对路径（`BigData-Notes/README.md`、`DataX/mysqlreader/doc/...` 等）。
3. **图片改写**：用 `/tmp/collect/tools.py rewrite-images` 改写相对图片链接（BigData-Notes 0、God-Of-BigData 23+2、DataX 6、seatunnel 3+1、flink 0、spark 16、CoolplaySpark 21、SparkInternals 24）；另用脚本补改根绝对路径：flink `/fig/`→`docs/static/fig/`（6 篇）、clickhouse `/images/`→`docs/images/`（89 篇）、doris `/images/`→`static/images/`（112 篇），以及 God-Of-BigData 含空格路径的 `.resources/` 图片（2 篇 7 处）。抽检 7 条改写后的 `raw.githubusercontent.com` 链接均返回 HTTP 200。
4. **清理**：删除拷贝带入的空 `.git` 骨架目录（`BigData-Notes`、`DataX`、`CoolplaySpark`、`SparkInternals`）、空目录 `BigData-Notes/pictures`、44 个 0 字节 md；无 .git 残留。
5. **许可证归档**：`licenses/` 下 10 份：`apache__flink-LICENSE`、`apache__spark-LICENSE`、`ClickHouse__ClickHouse-LICENSE`、`apache__doris-website-LICENSE`、`alibaba__DataX-LICENSE`、`apache__seatunnel-LICENSE`（以上 Apache-2.0），以及 4 份无许可证说明 `heibaiying__BigData-Notes-LICENSE-NOTE.txt`、`wangzhiwubigdata__God-Of-BigData-LICENSE-NOTE.txt`、`lw-lin__CoolplaySpark-LICENSE-NOTE.txt`、`JerryLead__SparkInternals-LICENSE-NOTE.txt`。
6. **质检**：禁用扩展名 0 个；0 字节文件 0 个；>2 MB 文件 0 个（最大单文件为 `spark-docs/sql-migration-guide.md`，约 0.30 MB）；README/SOURCES 内相对链接已用脚本校验全部有效；无 `.git` 残留；目录共 3921 个文件 / 文本约 34.2 MB（磁盘约 45 MB），满足总量与文件数上限。

## 许可与使用提示

- `licenses/` 下按 `owner__repo-LICENSE` 命名保存原仓库 LICENSE 文本，无 LICENSE 的以 `owner__repo-LICENSE-NOTE.txt` 说明。
- **Apache-2.0**：`apache/flink`、`apache/spark`、`alibaba/DataX`、`apache/seatunnel`、`ClickHouse/ClickHouse`、`apache/doris-website`（文档内容同样为 Apache-2.0，保留版权与许可声明即可；再分发请遵循 Apache-2.0 条款）。
- **未声明许可证**：`heibaiying/BigData-Notes`、`wangzhiwubigdata/God-Of-BigData`、`lw-lin/CoolplaySpark`、`JerryLead/SparkInternals`。原仓库未声明许可证，仅供个人学习参考，版权归原作者；如需转载/商用请先联系原作者。
- 本目录不含任何盗版电子书、付费课程 PDF 或视频资源；`God-Of-BigData/README.md` 中的大量外链（公众号文章、网站）仅为原文链接索引。
