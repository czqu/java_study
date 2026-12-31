# 来源清单（学习路线、求职与开发工具）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


> 采集日期：2026-12-31
> 采集范围：仅文字资料（Markdown，另含 `cs-self-learning/requirements.txt`），**不含任何 PDF / 电子书 / 图片 / 站点源码**。
> Markdown 中的相对图片链接已改写为指向原仓库固定 commit 的 `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 链接。
> 所有仓库均以 `git clone --depth 1 --filter=blob:none --sparse` 克隆默认分支后按扩展名或目录筛选检出。

## 已收录来源

| 仓库 | 链接 | commit SHA | License | 拷贝范围（保留原相对路径） | 文件数 | 大小 | 备注 |
| ---- | ---- | ---------- | ------- | -------------------------- | ------ | ---- | ---- |
| PKUFlyingPig/cs-self-learning | https://github.com/PKUFlyingPig/cs-self-learning | `ea99fb127d15cceb553002a81fe3b8a4f38d0b30` | MIT（`LICENSE`） | 全仓文字文件：根 `README.md`、`template.md`、`template.en.md`，`docs/` 下全部 Markdown（前言/使用指南/CS学习规划/好书推荐 + 30 余个方向目录，含 `.en.md` 英文版）及 `requirements.txt` | 274 | 1.5M | 中英双语，英文版为同级 `*.en.md` |
| Tyson0314/Java-learning | https://github.com/Tyson0314/Java-learning | `9690a43241c7d21a77faa0928a27499d46d47c6d` | 未声明（无 LICENSE 文件，见 `licenses/Tyson0314__Java-learning-LICENSE-NOTE.txt`） | 根 `README.md` + `docs/campus-recruit/` 全部（README、简历、职业规划、项目经验、LeetCode 准备、HR/offer、裁员应对、公司招聘信息、`interview/` 面经、`program-language/`、`share/`） | 36 | 312K | 仅收校招/求职指导与面经，未收 leetcode/zsxq/java/database 等面试题库 |
| frank-lam/fullstack-tutorial | https://github.com/frank-lam/fullstack-tutorial | `566d7368741e805bc7e5f4f4e3abfb5f9eecc598` | CC BY-NC-SA 4.0（README 声明，无 LICENSE 文件，见 `licenses/frank-lam__fullstack-tutorial-LICENSE-NOTE.txt`） | 全仓 Markdown：根 `README.md`、`notes/`（JavaArchitecture、Python、MicroService、Docker、Linux、分布式等）、`others/`（interview、Skill-Tree、OVERVIEW、blog、devdoc 等）、`course/`（课程笔记与架构师成长之路）；3 个 0 字节占位文件未收录 | 208 | 3.0M | 全栈学习路线 + 面试/成长资料 |
| yangshun/tech-interview-handbook | https://github.com/yangshun/tech-interview-handbook | `8c005d83f117e1341b30c9bdd377e3d8a80bf086` | MIT（`LICENSE`） | 根 `README.md`、`algorithms/README.md`、`apps/website/contents/**`（50 篇正文）、`apps/website/blog/**`（13 篇博客） | 65 | 692K | 英文；未收前端站点源码（.tsx/.css 等） |
| judasn/IntelliJ-IDEA-Tutorial | https://github.com/judasn/IntelliJ-IDEA-Tutorial | `52832d194e0de3c933c82bcb99570f3bbd7216dd` | GPL-2.0（`LICENSE`） | 全仓 Markdown（根目录 46 篇：README/TOC/SUMMARY 及各章节） | 46 | 364K | IDEA 中文教程（GitBook 结构） |
| akullpp/awesome-java | https://github.com/akullpp/awesome-java | `46bce2a6da3f11dc35bcc68dbf9473b2dc4f8ee0` | 文档 CC BY-SA 4.0（`LICENSE`）；生成脚本 MIT（`LICENSE-CODE`） | `README.md`（生成的清单）与 `CONTRIBUTING.md`；`README_SOURCE.md` 为 README 的源文件、内容重复，未收录 | 2 | 184K | 英文 Java 生态清单（839 项目 / 81 分类） |
| EbookFoundation/free-programming-books | https://github.com/EbookFoundation/free-programming-books | `3cf259b83f08b121a6368ac91f4630c9f1b9ccac` | CC BY 4.0（`LICENSE`） | `README.md`、`books/free-programming-books-zh.md`、`courses/free-courses-zh.md` | 3 | 72K | 仅中文书单/课程**链接索引**，不含电子书文件 |
| kamranahmedse/developer-roadmap | https://github.com/kamranahmedse/developer-roadmap | `07c5e6b16b73ba4120971fdfe9be0a90eb642b26` | **自定义版权许可（非开源，仅允许个人使用）**，见 `licenses/kamranahmedse__developer-roadmap-LICENSE` | 第二批：根 `readme.md`、`contributing.md`、`code_of_conduct.md` + `roadmaps/backend/content/*.md`（158）、`roadmaps/backend-beginner/content/*.md`（27）、`roadmaps/java/content/*.md`（88）、`roadmaps/spring-boot/content/*.md`（46）；未收录其余 90 余个路线图、站点源码、图片资源 | 322 | 0.23M | roadmap.sh 路线图节点文字（英文，含每节点学习资源链接）；正文无图片；**许可证禁止再分发/发布内容，仅个人学习** |
| jwasham/coding-interview-university | https://github.com/jwasham/coding-interview-university | `2399df2f688ba9fafe11c399cc067d7270921bb1` | CC BY-SA 4.0（`LICENSE.txt`，见 `licenses/jwasham__coding-interview-university-LICENSE`） | 第二批：根 `README.md`、`programming-language-resources.md` + `translations/README-cn.md`、`translations/README-tw.md`、`translations/how-to.md`；未收录其余约 28 种语言翻译的 md（原仓库共 33 个 md） | 5 | 0.40M | 英文计算机自学/面试准备计划，含简体、繁体中文翻译 |
| yifeikong/reverse-interview-zh | https://github.com/yifeikong/reverse-interview-zh | `e068b4d3b09c0c0e00fe999c8338371dc7a503a5` | CC BY-SA 4.0（`LICENSE`，见 `licenses/yifeikong__reverse-interview-zh-LICENSE`） | 第二批：根 `README.md`（反向面试中文译本，唯一 md 文件） | 1 | 11.5K | 面试最后向面试官提问的清单（团队/职责/技术/流程/薪资等）；为 viraptor/reverse-interview 的中文译本 |
| geekcompany/ResumeSample | https://github.com/geekcompany/ResumeSample | `9949d983dfa01bc996b10911e792174973c39b5c` | 未声明（无 LICENSE 文件，见 `licenses/geekcompany__ResumeSample-LICENSE-NOTE.txt`） | 第二批：根 `README.md` + 9 份简历模板 md（`java.md`、`architect.md`、`c.md`、`etc.md`、`web.md`、`android.md`、`ios.md`、`node.md`、`php.md`） | 10 | 74K | 中文程序员简历模板合集；原仓库无许可证，仅作个人学习参考，版权归原作者 |
| **合计** | | | | | **972**（第一批 634 + 第二批 338；目录内 Markdown 971 个 + `requirements.txt` 1 个；另 `licenses/` 12 份、目录导航 `README.md`/`SOURCES.md` 2 个，目录共 986 个文件） | **约 5.0M**（文本 4.97 MB，磁盘约 8 MB） | 来源文档 Markdown 971 个、`requirements.txt` 1 个 |

## 未收录 / 剔除说明

- `Tyson0314/Java-learning` 的 `docs/leetcode/`、`docs/zsxq/`、`docs/java/`、`docs/database/`、`docs/redis/`、`docs/framework/`、`docs/advance/` 等主体面试题库未收录（避免与 `01-java` 等目录重复），仅保留 `docs/campus-recruit/` 校招求职指导和根 README；原仓库根 README 中指向外部自学路线网站（topjavaer.cn）的链接保持原样。
- `yangshun/tech-interview-handbook` 的网站工程代码（`apps/website/src/**`、`apps/grind75/**` 等）未收录，仅收正文与博客 Markdown。
- `akullpp/awesome-java` 的 `README_SOURCE.md` 为生成 README 的源文件（内容重复）未收录；其仓库其他语言 README 不存在。
- `PKUFlyingPig/cs-self-learning` 的 `mkdocs.yml`、`overrides/` 等站点配置未收录。
- 原仓库中存在 3 个 0 字节占位 Markdown（`frank-lam/fullstack-tutorial` 的 `notes/分布式锁.md`、`others/blog/20180609 Spring Boot热部署.md`、`course/32 10小时入门大数据.md`），无内容，未收录。
- 所有仓库的图片、PDF、示例代码、构建配置未收录；本目录**没有任何电子书文件**。
- 原任务列出的 B 组候选均已收录，另补充 `EbookFoundation/free-programming-books`（中文书单，纯链接索引）作为可选来源。

### 第二批补充取舍与候选评估（2026-01-01）

- `kamranahmedse/developer-roadmap`：全仓有 90 余个路线图、11000+ 个 md 节点文件及站点源码，本次按要求**只提取 backend / java 相关路线图**文字内容（`backend`、`backend-beginner`、`java`、`spring-boot` 四个路线图共 319 个节点 md + 根 README/贡献指南/行为准则 3 篇），未克隆站点图片、交互配置、组件源码及其余路线图。**许可证提示**：仓库 `license` 为自定义版权条款，允许个人使用，但禁止发布项目文件或内容、禁止将内容抽出用于博客/文章/Newsletter 等，仅允许分享仓库或 roadmap.sh 链接；本目录仅为个人学习保留文字，**不得再分发或商用**。
- `jwasham/coding-interview-university`：共 33 个 md（约 6.1MB，主体为 30 种语言的 README 翻译），为控制体积仅收根 README、`programming-language-resources.md` 及 `translations/README-cn.md`、`README-tw.md`、`how-to.md` 共 5 篇（419KB）；未收其余语言翻译、`extras/` 与 `.github/`。
- `yifeikong/reverse-interview-zh`：仅 1 篇 README；英文原版 `viraptor/reverse-interview`（约 2.87 万 star，CC BY-SA 4.0，18 语言翻译，无中文文件）不再重复收录。
- `geekcompany/ResumeSample`：约 2.8 万 star，10 篇中文 Markdown；无 LICENSE，仅供个人学习参考。
- 未收录候选：`resumejob/awesome-resume`（约 50 行 README + 图片，简历模板在独立仓库/收费模板页，文字价值低）；`simantaturja/Learn-Java-Spring`（仅 1 篇 README，约 172 star）；`Aleksei-Chursin/java_roadmap`（仅 1 篇 README，热度低）；`viraptor/reverse-interview`（见上，已收中文版）。高星 Java 面试题库如 `Snailclimb/JavaGuide` 已在 `docs/01-java/JavaGuide` 收录、`CoderLeixiaoshuai/java-eight-part` 等已在 `docs/02-interview/` 收录，本目录不重复。

## 其他说明

- 图片链接改写后已校验：`cs-self-learning`、`IntelliJ-IDEA-Tutorial`、`tech-interview-handbook` 全部命中；`frank-lam/fullstack-tutorial` 有 18 处因**上游文档本身**引用的是旧路径（图片实际位于 `notes/JavaArchitecture/assets/` 等目录，原仓库 `pics/` 路径不存在）而无法命中，改写后路径与原相对路径一致，属上游既有问题。

## 许可与使用提示

- `licenses/` 下按 `owner__repo-LICENSE` 命名保存原仓库 LICENSE 文本；`awesome-java` 另有 `akullpp__awesome-java-LICENSE-CODE-LICENSE`（代码部分 MIT）；原仓库未提供 LICENSE 文件的，以 `owner__repo-LICENSE-NOTE.txt` 记录 README 中的许可声明或无许可声明的情况。
- 注意：`fullstack-tutorial`、`cs-self-learning` 等仓库为 CC BY-NC-SA / MIT；`IntelliJ-IDEA-Tutorial` 为 GPL-2.0；`awesome-java` 文档为 CC BY-SA 4.0。商用或再分发请遵循各自许可证；无许可证仓库仅作个人学习参考，版权归原作者。
- 第二批新增许可证：`kamranahmedse/developer-roadmap` 为**自定义版权许可（非开源，仅限个人使用，禁止发布/再分发内容）**；`jwasham/coding-interview-university`、`yifeikong/reverse-interview-zh` 为 CC BY-SA 4.0（需署名并以相同方式共享）；`geekcompany/ResumeSample` 无 LICENSE，仅个人学习参考。对应文件：`licenses/kamranahmedse__developer-roadmap-LICENSE`、`licenses/jwasham__coding-interview-university-LICENSE`、`licenses/yifeikong__reverse-interview-zh-LICENSE`、`licenses/geekcompany__ResumeSample-LICENSE-NOTE.txt`。

## 第二批补充处理记录

1. 候选验证：对 `kamranahmedse/developer-roadmap`、`jwasham/coding-interview-university`、`yifeikong/reverse-interview-zh`、`geekcompany/ResumeSample` 及若干候选仓库均先用 `git ls-remote` 验证存在并记录默认分支（developer-roadmap、reverse-interview-zh、ResumeSample 为 master，coding-interview-university 为 main），通过 GitHub 仓库页面 HTML 读取星标数（未使用 `api.github.com`）。
2. 克隆与检出：`git clone --depth 1 --filter=blob:none --sparse --no-checkout` + `git sparse-checkout set --no-cone ...` 指定路径，再 `git checkout` 恢复工作区；developer-roadmap 仅检出 `readme.md`、`contributing.md`、`code_of_conduct.md`、`license` 与四个 `roadmaps/*/content/*` 目录；其余仓库按 `*.md` 检出后人工挑选文件。
3. 拷贝：保留原相对路径；`developer-roadmap` 保留 `roadmaps/<name>/content/*.md` 层级；`coding-interview-university` 保留 `translations/` 目录。无 `.git` 残留、无 0 字节文件。
4. 图片改写：四个新增来源均无仓库内相对图片路径（developer-roadmap 正文无图片；coding-interview-university 与 reverse-interview-zh 仅外链徽章；ResumeSample 无图片），因此无需改写；第二批新增内容未引入任何图片文件。
5. 许可证归档：developer-roadmap 的 `license`、coding-interview-university 的 `LICENSE.txt`、reverse-interview-zh 的 `LICENSE` 分别导出为 `licenses/[owner]__[repo]-LICENSE`；ResumeSample 无 LICENSE，写 `licenses/geekcompany__ResumeSample-LICENSE-NOTE.txt`。
6. 质检：禁用扩展名 0 个、0 字节文件 0 个、>2MB 文件 0 个（最大为 `coding-interview-university/translations/README-tw.md`，约 137 KB）；目录总量 986 个文件 / 文本 4.97 MB（磁盘约 8 MB），远低于 60MB / 9000 文件上限。
