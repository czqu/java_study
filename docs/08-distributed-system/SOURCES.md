# 来源清单（SOURCES）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


本目录收录开源项目中**分布式系统 / 高并发 / 高可用 / 微服务 / 系统设计 / 架构 / 分布式事务**主题的纯文字资料（Markdown）。
所有图片均未下载，Markdown 中的相对图片链接已改写为指向原仓库**固定 commit** 的 `raw.githubusercontent.com` 地址。

- 收录时间：2026-12-31（第一批 8 个来源）；**第二批补充：2027-01-01（新增 5 个来源）**
- 收录方式：`git clone --depth 1 --filter=blob:none --sparse` 稀疏克隆，仅检出 `*.md`
- 语言：中文为主，含部分英文
- 总计：**13 个收录来源**（第一批 8 + 第二批 5）+ 1 个仅登记来源（seata），**852 篇来源 md 文档**，约 **6.13 MiB**（含本目录 README/SOURCES/licenses 共 **867 个文件**，6,582,508 字节 ≈ 6.28 MiB），低于 60MB / 9000 文件上限

## 一、已收录来源

| # | 仓库 | 链接 | commit | License | 拷贝范围 | 文件数 | 大小 | 备注 |
|---|------|------|--------|---------|----------|--------|------|------|
| 1 | Snailclimb/JavaGuide | https://github.com/Snailclimb/JavaGuide | `65aae236c7a03993bee990e087ba316502475a28` (main) | Apache-2.0 | 根 `README.md` + `docs/distributed-system/` + `docs/system-design/` + `docs/high-availability/` + `docs/high-performance/` 下的 md（保留 `docs/` 相对层级） | 91 | 2.0 MB | 只取分布式/系统设计/高可用/高性能四个子目录，未收 Java、数据库、算法、AI 等部分 |
| 2 | CyC2018/CS-Notes | https://github.com/CyC2018/CS-Notes | `fee5d2f7394c75bd5fb61b110c05a12a1b64c30c` (master) | README 声明 CC BY-NC-SA 4.0（仓库无 LICENSE 文件） | 根 `README.md` + `notes/` 下 8 篇：系统设计基础、分布式、微服务、集群、缓存、消息队列、攻击技术、Docker | 9 | 0.6 MB | 仅取系统设计相关篇目；LeetCode/Java/操作系统/网络等未收 |
| 3 | donnemartin/system-design-primer | https://github.com/donnemartin/system-design-primer | `ae9bbd7b02d90b9866215de185217d33f39ab733` (master) | CC BY 4.0（见 LICENSE.txt，版权 Donne Martin） | `README.md`、`README-zh-Hans.md`、`README-zh-TW.md` + `solutions/system_design/**/README*.md`（7 个案例 × 中英双语） | 19 | 0.7 MB | 未收 `README-ja.md`、图片、`.py`、`.ipynb`、`.apkg` 记忆卡 |
| 4 | ByteByteGoHq/system-design-101 | https://github.com/ByteByteGoHq/system-design-101 | `8b7c2856bda8ab4d71a0473d9a13bfe8aecff854` (main) | CC BY-NC-ND 4.0 | `README.md`、`CONTRIBUTING.md` + `data/categories/`（15 个分类）+ `data/guides/`（400 篇短文） | 417 | 1.8 MB | 英文；配图为 `assets.bytebytego.com` 外链，未下载 |
| 5 | checkcheckzz/system-design-interview | https://github.com/checkcheckzz/system-design-interview | `7c1d5d6debd51b0095d80d521bf23e929cab4117` (master) | 未声明许可证（仅供个人学习参考，版权归原作者） | 根 `README.md`（单文件即全书） | 1 | 24 KB | 英文；原仓库只有 README + imgs（图片未收），README 内图片已改写为 raw 链接 |
| 6 | fenixsoft/awesome-fenix（《凤凰架构》） | https://github.com/fenixsoft/awesome-fenix | `0a714b503441ae7d7c82c662744692a3717c1051` (master) | 文档 CC BY-NC-SA 4.0；代码 Apache-2.0（README 声明，仓库无 LICENSE 文件，见 licenses 下的 NOTICE） | 全仓库 md（`README.md`、`SUMMARY.md`、`introduction/`、`architect-perspective/`、`architecture/`、`distribution/`、`methodology/`、`immutable-infrastructure/`、`exploration/`、`appendix/`、`tricks/` 等） | 150 | 2.0 MB | 中文；删除 1 个空文件 `tricks/2021/k3s/kubelet/bootstrap.md`；未收 `.vuepress`、css/js 与图片 |
| 7 | InterviewReady/system-design-resources | https://github.com/InterviewReady/system-design-resources | `4e1e8f468fbbfc01630269e8dac0e1aa9619fe58` (main) | GPL-3.0 | 根 `README.md`、`top-20-questions.md`、`CONTRIBUTING.md`、`CODE_OF_CONDUCT.md`、`SECURITY.md` | 5 | 44 KB | 原仓库文字资料只有这几个 md，其余为 YouTube/PDF/课程等外链，均未下载；`.github/` 模板未收 |
| 8 | shishan100/Java-Interview-Advanced（补充来源） | https://github.com/shishan100/Java-Interview-Advanced | `519a1e865b11fa06b6e012d3464db3c4121d782e` (master) | 未声明许可证（仅供个人学习参考，版权归原作者） | 根 `README.md` + `docs/distributed-system/`（75 篇，其中 1 篇上游为空文件已删）+ `docs/high-availability/`（12 篇）+ `docs/high-concurrency/`（33 篇） | 120 | 0.8 MB | 中文；面试向但内容成体系（分布式锁/事务/一致性、Dubbo、Hystrix、Redis/MySQL/MQ 高并发）。原仓库图片用根绝对路径 `/docs/...`、`/images/...`，已单独改写为固定 commit 的 raw 链接；空文件 `register-high-availability.md` 已删除 |
| 9 | binhnguyennus/awesome-scalability **（第二批）** | https://github.com/binhnguyennus/awesome-scalability | `c9ca9f248d4dbbde63a8460188f6324f00f34ddd` (master) | MIT | 根 `README.md`、`CONTRIBUTING.md`、`CODE_OF_CONDUCT.md`、`SECURITY.md`（4 md）；`.github/` 模板目录未收 | 4 | 129,544 / 0.12 | 英文；可扩展性 / 高并发 / 高可用 阅读清单（900+ 外链：论文、工程博客、开源项目），图片 `![Logo](/logo.png)` 已改写为 raw 链接 |
| 10 | alibaba/COLA **（第二批）** | https://github.com/alibaba/COLA | `352e1a867538d9cd40e1b11e4028fa652fc97557` (master) | LGPL-2.1（**注意：类库代码为 LGPL**；本次只收 md 文档） | 全部 16 个 `.md`：根 `README.md` + `cola-components/*/README.md`（11 篇组件说明）+ `cola-archetypes/`（1 篇）+ `cola-components/dev-util-archetypes/`（1 篇）+ `cola-samples/charge/README.md` + `scripts/maven-deploy.md`；Java 源码/`pom.xml`/测试资源均未收 | 16 | 23,637 / 0.02 | 中文为主；整洁面向对象分层架构（COLA）架构规范与组件文档。`cola-samples/charge/README.md` 与 archetype README 中的 `img_1.png`/`img.png` 相对图片已改写为 raw 链接 |
| 11 | mfornos/awesome-microservices **（第二批）** | https://github.com/mfornos/awesome-microservices | `23401f1ad4a982307c22eb75a215a935ae844947` (master) | CC0 1.0 Universal | 根 `README.md`、`CONTRIBUTING.md`（2 md）；`.github/`（CODE_OF_CONDUCT、PR 模板）、`.404-links.yml`、`LICENSE` 未入库（LICENSE 仅复制到 `licenses/`） | 2 | 20,772 / 0.02 | 英文；微服务资源清单（大量外部链接，无正文长文） |
| 12 | fuxuemingzhu/DDIA-Reading-Notes **（第二批）** | https://github.com/fuxuemingzhu/DDIA-Reading-Notes | `6e4f55629eac94de2b592af31fa7d37df07da1a2` (main) | **无 LICENSE**（README 未声明许可；仅供个人学习参考，版权归原作者） | 全部 13 个 `.md`：`README.md` + `chapter1.md` ~ `chapter12.md` | 13 | 452,324 / 0.43 | 中文；《数据密集型应用系统设计》（DDIA）精华整理（约为原书 1/5 篇幅）。配图为作者腾讯云 COS 外链（未下载、未改写） |
| 13 | OneSizeFitsQuorum/MIT6.824-2021 **（第二批）** | https://github.com/OneSizeFitsQuorum/MIT6.824-2021 | `e6c57b0790cc5177e151dba72bb3e88fd5506792` (master) | **无 LICENSE**（仅供个人学习参考；MIT 课程材料版权归 MIT） | `README.md` + `docs/lab1.md` ~ `docs/lab4.md`（5 md）；Go 实验代码（`src/`）、`Makefile`、`.check-build` 未收 | 5 | 101,060 / 0.10 | 中文；MIT 6.824（2021 版）Lab1 MapReduce / Lab2 Raft / Lab3 KV / Lab4 ShardKV 设计实现笔记。配图为 GitHub user-images 外链 |
| — | **两批合计（内容）** | — | — | — | — | **852** | **6,425,089 / 6.13** | — |
| — | `licenses/` | — | — | — | 许可证文本与说明（13 个文件） | 13 | 106,539 / 0.10 | — |
| — | **本目录总计** | — | — | — | — | **867** | **6,582,508 / 6.28** | 内容 852 + licenses 13 + 导航 2 |

### 说明与注意

- **JavaGuide 目录内链接**：保留原 `docs/` 层级，因此 `docs/distributed-system/README.md` 等入口文件内部指向 JavaGuide 其他目录（如 `docs/java/`、`docs/database/`）的链接在本目录中会失效，可对照上游仓库阅读。
- **awesome-fenix** 的 `introduction/_private/cv.md`、`cv-ppt.md` 是作者公开的个人简介页（原书正文的一部分），已原样保留。
- **system-design-primer** 的 README 有大量图片链接，已全部改写为固定 commit 的 raw 链接（原图在 `images/` 目录，本仓库不存图）。
- **CS-Notes / JavaGuide** 在两处可能与其他目录重叠：JavaGuide 也在 `01-java`、`05-database`，CS-Notes 也在 `01-java`、`03-cs-basics`、`05-database`；本目录只取分布式/系统设计相关篇目，内容不重复。

### 第二批补充来源细节

#### 9. binhnguyennus/awesome-scalability（MIT）
- 仓库：https://github.com/binhnguyennus/awesome-scalability ，commit `c9ca9f248d4dbbde63a8460188f6324f00f34ddd`（master）。
- 拷贝：仓库全部 md —— `README.md`（约 125KB，900+ 外链，按 Principles / 0-1 数据基础 / 数据库 / 缓存 / 消息队列 / 一致性 / 容错 / 微服务 / 运维 / 数据中心 / 云 / 大数据等分类）、`CONTRIBUTING.md`、`CODE_OF_CONDUCT.md`、`SECURITY.md`。`.github/`（issue/PR 模板）未收。
- 图片：`![Logo](/logo.png)` 为根绝对路径，已改写为 `https://raw.githubusercontent.com/binhnguyennus/awesome-scalability/c9ca9f24.../logo.png`。
- 定位：清单型仓库，正文为链接列表，外链的论文/博客/视频均未下载（也非本目录收录范围）。

#### 10. alibaba/COLA（LGPL-2.1，仅收 md）
- 仓库：https://github.com/alibaba/COLA ，commit `352e1a867538d9cd40e1b11e4028fa652fc97557`（master）。
- 拷贝：仓库共 16 个 `.md`，全部收下（保留原路径于 `cola/`）：根 `README.md`（分层架构、模块划分、与 DDD/经典分层对比、快速开始）、`cola-components/` 下 11 篇组件 README（`catchlog-starter`、`domain-starter`、`dto`、`exception`、`extension-starter`、`job`、`ruleengine`、`statemachine`、`test-container`、`unittest`、`dev-util-archetypes`）、`cola-archetypes/cola-archetype-light/.../archetype-resources/README.md`、`cola-components/dev-util-archetypes/cola-starter-component-archetype/.../README.md`、`cola-samples/charge/README.md`、`scripts/maven-deploy.md`。
- 未收：Java 源码、`pom.xml`、Maven wrapper、`cola-samples` 代码、测试资源；仓库无独立 `docs/` 目录，文档主要在根 README 与各模块 README。
- 图片：`cola-samples/charge/README.md`、archetype README 中的 `img_1.png`、`img.png` 相对图片已改写为 raw 链接（4 处 / 2 个文件）；其余为 shields.io 徽章外链。
- 许可：根 `LICENSE` 为 **LGPL-2.1**（类库代码的许可证；本目录只收文档，复用文档时亦请遵守并注明来源）。`licenses/alibaba__COLA-LICENSE` 已保存。

#### 11. mfornos/awesome-microservices（CC0 1.0）
- 仓库：https://github.com/mfornos/awesome-microservices ，commit `23401f1ad4a982307c22eb75a215a935ae844947`（master）。
- 拷贝：根 `README.md`（微服务框架/平台/网关/注册发现/消息/可观测性/编排等资源清单，全部为外链）与 `CONTRIBUTING.md`；未收 `.github/`（CODE_OF_CONDUCT、PR 模板）、`.404-links.yml`。
- 图片：无相对图片（仅有 shields.io 徽章外链）。
- 许可：根 `LICENSE` 为 CC0 1.0 Universal（公有领域贡献）；`licenses/mfornos__awesome-microservices-LICENSE` 已保存。

#### 12. fuxuemingzhu/DDIA-Reading-Notes（无许可证）
- 仓库：https://github.com/fuxuemingzhu/DDIA-Reading-Notes ，commit `6e4f55629eac94de2b592af31fa7d37df07da1a2`（main）。
- 拷贝：全部 13 个 `.md`（`README.md` 目录 + `chapter1.md` ~ `chapter12.md`，约 452KB），落到 `ddia-notes/`。
- 内容：《数据密集型应用系统设计》逐章中文精华整理（约原书 1/5 篇幅），含大量自绘/引用图；图片均为作者腾讯云 COS 图床外链（`picture-bed-1251805293.file.myqcloud.com`），未下载、未改写，若无网络/图床失效则只显示文字。
- 取舍说明：**未收录 `Vonng/ddia`（约 24k⭐）** —— 该仓库是 DDIA 全书的中文翻译，属未经授权的图书翻译，按“不收盗版电子书/图书内容”原则放弃；本仓库只是读书笔记（作者自述为原书 1/5 的整理），故收录并保留许可提示。
- 许可：仓库**无 LICENSE 文件**，README 亦未声明许可证；已在 `licenses/fuxuemingzhu__DDIA-Reading-Notes-LICENSE-NOTE.txt` 记录“仅供个人学习，版权归原作者”。

#### 13. OneSizeFitsQuorum/MIT6.824-2021（无许可证）
- 仓库：https://github.com/OneSizeFitsQuorum/MIT6.824-2021 ，commit `e6c57b0790cc5177e151dba72bb3e88fd5506792`（master）。
- 拷贝：`README.md` + `docs/lab1.md`（8.8KB）、`lab2.md`（29KB，Raft）、`lab3.md`（19.6KB）、`lab4.md`（43.3KB，ShardKV 含 2 个 Challenge），共 5 md；Go 实验代码与构建脚本未收。
- 图片：配图为 `user-images.githubusercontent.com` 外链，未下载。
- 许可：仓库**无 LICENSE**；实验记录文字版权归作者，MIT 6.824 课程材料版权归 MIT。已在 `licenses/OneSizeFitsQuorum__MIT6.824-2021-LICENSE-NOTE.txt` 记录。

## 二、仅登记、未收录的来源

| 仓库 | 链接 | commit | License | 说明 |
|------|------|--------|---------|------|
| apache/seata | https://github.com/apache/seata （分支 `2.x`） | `fcb94c7eb423c27c1709cab5e6be10a3792e2c8c` | Apache-2.0 | 仓库共有 60 个 md（`README.md`、`changes/`、各模块 README），**已由 `docs/06-middleware/seata/` 收录**（36 篇），本目录不再重复拷贝，仅在此登记链接。分布式事务原理与实现请参见本目录导航中 JavaGuide《分布式事务》、awesome-fenix 分布式事务章节及 06-middleware 的 seata 资料 |

## 三、未收录的候选

- 第一批：任务给出的 8 个候选均已处理（7 个收录文字，seata 由 06-middleware 收录）。额外用 WebSearch/`git ls-remote` 验证过的补充仓库：`aalansehaiyang/technology-talk`（以链接汇总为主，原创正文密度低）、`systemdesign42/system-design`（与已收的 system-design-101 / primer 内容定位重复），二者未收录；最终补充收录 `shishan100/Java-Interview-Advanced`。
- 第二批（08 方向）考察但未收的仓库：

| 候选 | 星数 | 未收原因 |
|---|---|---|
| `Vonng/ddia` | 约 24k⭐ | 为 DDIA 全书中文翻译，属未经授权翻译的图书正文，按“不收盗版电子书”原则放弃（DDIA 笔记改用 `fuxuemingzhu/DDIA-Reading-Notes`） |
| `chaozh/MIT-6.824` | 约 3.3k⭐（MIT） | 仓库只有 1 个 `README.md`，正文笔记全部写在 GitHub Issues 中，无法作为 md 收录 |
| `dyweb/papers-notebook` | 约 2.2k⭐（Apache-2.0） | 仓库只有 `README.md`（约 63KB 的目录/链接清单），正文已迁移到 Issues，文字密度低 |
| `doocs/advanced-java` | 约 79k⭐（CC BY-SA 4.0） | 其 `docs/high-concurrency/` 已作为数据库/缓存/分库分表部分收录进 **`05-database/advanced-java/`**；本目录已有 `shishan100/Java-Interview-Advanced` 覆盖分布式/高并发/高可用面试向内容，为避免重复未在此再收 |
| `xingshaocheng/architect-awesome` | 约 61k⭐ | 架构师技能图谱，以链接清单为主，与 `awesome-scalability` / `system-design-resources` 定位重复 |
| `InterviewMap/CS-Interview-Knowledge-Map` | 约 18k⭐ | 偏前端/JS 面试体系，分布式与系统设计内容薄弱 |
| `0voice/interview_internal_reference` | 约 37k⭐ | 按公司归类的面经合集，非体系化分布式笔记 |
| `AobingJava/JavaFamily` | 约 37k⭐ | 无许可证，内容偏面试八股，分布式/高并发篇幅有限 |
| `hollischuang/toBeTopJavaer` | 约 25k⭐ | 以 Java 基础为主，分布式章节为入门级，且无 LICENSE |
| `libp2p`、`dapr` 等开源项目文档 | — | 与“笔记/清单/教程”定位不同，且体量大、非中文，未纳入 |

## 四、许可证文件

`licenses/` 目录：

| 文件 | 说明 |
|------|------|
| `Snailclimb__JavaGuide-LICENSE` | Apache-2.0 全文 |
| `CyC2018__CS-Notes-LICENSE-NOTICE.txt` | 原仓库无 LICENSE 文件，摘录 README 的 License 说明（CC BY-NC-SA 4.0） |
| `donnemartin__system-design-primer-LICENSE` | CC BY 4.0（原作者声明） |
| `ByteByteGoHq__system-design-101-LICENSE` | CC BY-NC-ND 4.0 |
| `checkcheckzz__system-design-interview-LICENSE-NOTICE.txt` | 原仓库未声明许可证 |
| `fenixsoft__awesome-fenix-LICENSE-NOTICE.txt` | 原仓库无 LICENSE 文件，摘录 README“协议”一节（文档 CC BY-NC-SA 4.0 / 代码 Apache-2.0） |
| `InterviewReady__system-design-resources-LICENSE` | GPL-3.0 全文 |
| `apache__seata-LICENSE` | Apache-2.0 全文（seata 未拷贝文件，保留许可证以备查） |
| `binhnguyennus__awesome-scalability-LICENSE`（第二批） | MIT 全文 |
| `mfornos__awesome-microservices-LICENSE`（第二批） | CC0 1.0 Universal 全文 |
| `alibaba__COLA-LICENSE`（第二批） | **LGPL-2.1** 全文 |
| `fuxuemingzhu__DDIA-Reading-Notes-LICENSE-NOTE.txt`（第二批） | 原仓库无 LICENSE 文件，说明无许可证、仅供个人学习 |
| `OneSizeFitsQuorum__MIT6.824-2021-LICENSE-NOTE.txt`（第二批） | 原仓库无 LICENSE 文件，说明无许可证与 MIT 课程材料版权归属 |
