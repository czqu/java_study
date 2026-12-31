# 来源清单（学习路线、求职与开发工具）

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
| **合计** | | | | | **634**（另 `licenses/` 8 份、目录导航 `README.md`/`SOURCES.md` 2 个，目录共 644 个文件） | **约 6.1M** | 来源文档中 Markdown 633 个、`requirements.txt` 1 个 |

## 未收录 / 剔除说明

- `Tyson0314/Java-learning` 的 `docs/leetcode/`、`docs/zsxq/`、`docs/java/`、`docs/database/`、`docs/redis/`、`docs/framework/`、`docs/advance/` 等主体面试题库未收录（避免与 `01-java` 等目录重复），仅保留 `docs/campus-recruit/` 校招求职指导和根 README；原仓库根 README 中指向外部自学路线网站（topjavaer.cn）的链接保持原样。
- `yangshun/tech-interview-handbook` 的网站工程代码（`apps/website/src/**`、`apps/grind75/**` 等）未收录，仅收正文与博客 Markdown。
- `akullpp/awesome-java` 的 `README_SOURCE.md` 为生成 README 的源文件（内容重复）未收录；其仓库其他语言 README 不存在。
- `PKUFlyingPig/cs-self-learning` 的 `mkdocs.yml`、`overrides/` 等站点配置未收录。
- 原仓库中存在 3 个 0 字节占位 Markdown（`frank-lam/fullstack-tutorial` 的 `notes/分布式锁.md`、`others/blog/20180609 Spring Boot热部署.md`、`course/32 10小时入门大数据.md`），无内容，未收录。
- 所有仓库的图片、PDF、示例代码、构建配置未收录；本目录**没有任何电子书文件**。
- 原任务列出的 B 组候选均已收录，另补充 `EbookFoundation/free-programming-books`（中文书单，纯链接索引）作为可选来源。

## 其他说明

- 图片链接改写后已校验：`cs-self-learning`、`IntelliJ-IDEA-Tutorial`、`tech-interview-handbook` 全部命中；`frank-lam/fullstack-tutorial` 有 18 处因**上游文档本身**引用的是旧路径（图片实际位于 `notes/JavaArchitecture/assets/` 等目录，原仓库 `pics/` 路径不存在）而无法命中，改写后路径与原相对路径一致，属上游既有问题。

## 许可与使用提示

- `licenses/` 下按 `owner__repo-LICENSE` 命名保存原仓库 LICENSE 文本；`awesome-java` 另有 `akullpp__awesome-java-LICENSE-CODE-LICENSE`（代码部分 MIT）；原仓库未提供 LICENSE 文件的，以 `owner__repo-LICENSE-NOTE.txt` 记录 README 中的许可声明或无许可声明的情况。
- 注意：`fullstack-tutorial`、`cs-self-learning` 等仓库为 CC BY-NC-SA / MIT；`IntelliJ-IDEA-Tutorial` 为 GPL-2.0；`awesome-java` 文档为 CC BY-SA 4.0。商用或再分发请遵循各自许可证；无许可证仓库仅作个人学习参考，版权归原作者。
