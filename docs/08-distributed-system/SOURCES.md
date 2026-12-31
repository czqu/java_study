# 来源清单（SOURCES）

本目录收录开源项目中**分布式系统 / 高并发 / 高可用 / 微服务 / 系统设计 / 架构 / 分布式事务**主题的纯文字资料（Markdown）。
所有图片均未下载，Markdown 中的相对图片链接已改写为指向原仓库**固定 commit** 的 `raw.githubusercontent.com` 地址。

- 收录时间：2026-12-31
- 收录方式：`git clone --depth 1 --filter=blob:none --sparse` 稀疏克隆，仅检出 `*.md`
- 语言：中文为主，含部分英文
- 总计：8 个收录来源 + 1 个仅登记来源（seata），812 篇来源 md 文档，约 7.9 MB（含本目录 README/SOURCES/licenses 共 822 个文件）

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

### 说明与注意

- **JavaGuide 目录内链接**：保留原 `docs/` 层级，因此 `docs/distributed-system/README.md` 等入口文件内部指向 JavaGuide 其他目录（如 `docs/java/`、`docs/database/`）的链接在本目录中会失效，可对照上游仓库阅读。
- **awesome-fenix** 的 `introduction/_private/cv.md`、`cv-ppt.md` 是作者公开的个人简介页（原书正文的一部分），已原样保留。
- **system-design-primer** 的 README 有大量图片链接，已全部改写为固定 commit 的 raw 链接（原图在 `images/` 目录，本仓库不存图）。
- **CS-Notes / JavaGuide** 在两处可能与其他目录重叠：JavaGuide 也在 `01-java`、`05-database`，CS-Notes 也在 `01-java`、`03-cs-basics`、`05-database`；本目录只取分布式/系统设计相关篇目，内容不重复。

## 二、仅登记、未收录的来源

| 仓库 | 链接 | commit | License | 说明 |
|------|------|--------|---------|------|
| apache/seata | https://github.com/apache/seata （分支 `2.x`） | `fcb94c7eb423c27c1709cab5e6be10a3792e2c8c` | Apache-2.0 | 仓库共有 60 个 md（`README.md`、`changes/`、各模块 README），**已由 `docs/06-middleware/seata/` 收录**（36 篇），本目录不再重复拷贝，仅在此登记链接。分布式事务原理与实现请参见本目录导航中 JavaGuide《分布式事务》、awesome-fenix 分布式事务章节及 06-middleware 的 seata 资料 |

## 三、未收录的候选

- 无。任务给出的 8 个候选均已处理（7 个收录文字，seata 由 06-middleware 收录）。
- 额外用 WebSearch/`git ls-remote` 验证过的补充仓库：`aalansehaiyang/technology-talk`（以链接汇总为主，原创正文密度低）、`systemdesign42/system-design`（与已收的 system-design-101 / primer 内容定位重复），二者未收录；最终补充收录 `shishan100/Java-Interview-Advanced`。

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
