# 10 · 学习路线、求职与开发工具
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


> 本目录收录计算机/Java 学习路线与书单、校招求职与面试准备（简历、面经、谈判）、开发工具教程（IntelliJ IDEA、Java 生态清单）等文字资料。
> 全部为纯文字（Markdown），不含任何 PDF 电子书；文中的本地图片链接已改写为指向原仓库固定 commit 的
> `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 地址，在线阅读需联网。
>
> 目录内共 11 个来源仓库（第一批 7 个 + 第二批 4 个）；第二批新增来源的许可证、提取范围与取舍见 [SOURCES.md](SOURCES.md)。特别提示：`developer-roadmap` 为非开源的自定义版权许可（仅限个人使用），`resume-sample` 无 LICENSE。

## 目录结构

```
10-roadmap-career/
├── cs-self-learning/          《CS 自学指南》（csdiy）—— 计算机全栈自学路线与课程推荐（中/英双语）
├── Java-learning/             Java 校招/求职指导（简历、职业规划、刷题路线、公司面经分享）
├── fullstack-tutorial/        全栈学习路线（Java/Python/前端/数据库/分布式/机器学习）+ 面试与架构师成长
├── tech-interview-handbook/   Tech Interview Handbook（英文）—— 算法/行为面/系统设计/简历/谈薪准备
├── IntelliJ-IDEA-Tutorial/    IntelliJ IDEA 中文教程（安装、设置、快捷键、Maven/Git/Debug、插件开发等）
├── awesome-java/              Java 生态框架、库、工具清单（英文，839 个项目 / 81 分类）
├── free-programming-books/    免费编程书籍中文书单 + 免费中文课程清单（仅链接索引，无电子书文件）
├── developer-roadmap/         roadmap.sh 官方路线图文字内容（backend / backend-beginner / java / spring-boot 四个路线图节点说明，英文）【第二批】
├── coding-interview-university/ 英文计算机自学与面试准备计划（含中文/繁体中文翻译）【第二批】
├── reverse-interview-zh/      反向面试（面试时向面试官提问的清单，中文）【第二批】
├── resume-sample/             程序员简历模板（Java/前端/后端/架构师等中文模板）【第二批】
├── licenses/                  各来源许可证文本与许可声明说明
├── SOURCES.md                 来源清单（仓库、commit、License、范围、文件数、大小）
└── README.md                  本文件
```

## 来源列表

| 来源 | 介绍（语言） | 目录内入口 |
| ---- | ------------ | ---------- |
| PKUFlyingPig/cs-self-learning | 《CS 自学指南》：使用指南、CS 学习规划、必学工具、好书推荐，以及编程入门/体系结构/操作系统/计算机网络/数据库/编译原理/机器学习/深度学习/Web 开发/系统安全等 30 余个方向的课程汇总与自学建议；`*.en.md` 为英文版（中英） | [cs-self-learning/README.md](cs-self-learning/README.md) · [docs/index.md](cs-self-learning/docs/index.md) · [docs/使用指南.md](cs-self-learning/docs/使用指南.md) · [docs/CS学习规划.md](cs-self-learning/docs/CS学习规划.md) · [docs/好书推荐.md](cs-self-learning/docs/好书推荐.md) |
| Tyson0314/Java-learning | 程序员大彬的校招/求职专栏：简历写法、职业规划、项目经验包装、LeetCode 准备、公司招聘信息与大厂面经分享（中文） | [Java-learning/README.md](Java-learning/README.md) · [docs/campus-recruit/README.md](Java-learning/docs/campus-recruit/README.md) · [resume.md](Java-learning/docs/campus-recruit/resume.md) · [career-plan.md](Java-learning/docs/campus-recruit/career-plan.md) |
| frank-lam/fullstack-tutorial | 全栈学习路线与笔记：数据结构与算法、Java 核心、Python、前端、数据库、分布式系统、微服务、机器学习、工具链，附 `course/` 课程笔记、`others/` 面试与技能树（中文） | [fullstack-tutorial/README.md](fullstack-tutorial/README.md) · [others/Skill-Tree.md](fullstack-tutorial/others/Skill-Tree.md) · [others/OVERVIEW.md](fullstack-tutorial/others/OVERVIEW.md) · [notes/LEARNLIST.md](fullstack-tutorial/notes/LEARNLIST.md) |
| yangshun/tech-interview-handbook | 英文求职面试手册：编程面试准备/技巧/评分表、行为面试、系统设计、简历、自述、谈薪与 offer 选择、职业成长，含 13 篇博客（英文） | [tech-interview-handbook/README.md](tech-interview-handbook/README.md) · [software-engineering-interview-guide.md](tech-interview-handbook/apps/website/contents/software-engineering-interview-guide.md) · [resume.md](tech-interview-handbook/apps/website/contents/resume.md) · [coding-interview-prep.md](tech-interview-handbook/apps/website/contents/coding-interview-prep.md) |
| judasn/IntelliJ-IDEA-Tutorial | IntelliJ IDEA 中文教程：安装与首次使用、界面、设置、快捷键（Win/Mac）、Maven/Java Web 项目、Debug、重构、版本控制、JRebel、插件开发等（中文） | [IntelliJ-IDEA-Tutorial/README.md](IntelliJ-IDEA-Tutorial/README.md) · [SUMMARY.md](IntelliJ-IDEA-Tutorial/SUMMARY.md) · [TOC.md](IntelliJ-IDEA-Tutorial/TOC.md) |
| akullpp/awesome-java | Java 生态清单：框架、库、工具、资源分类索引，附贡献指南（英文） | [awesome-java/README.md](awesome-java/README.md) · [CONTRIBUTING.md](awesome-java/CONTRIBUTING.md) |
| EbookFoundation/free-programming-books | free-programming-books 中文区书单：按语言/主题分类的免费编程书籍链接；`courses/` 下为免费中文课程清单（中文索引，仅链接，无电子书文件） | [free-programming-books/README.md](free-programming-books/README.md) · [books/free-programming-books-zh.md](free-programming-books/books/free-programming-books-zh.md) · [courses/free-courses-zh.md](free-programming-books/courses/free-courses-zh.md) |
| kamranahmedse/developer-roadmap | roadmap.sh 官方路线图文字内容（英文）：`backend`（158 篇）、`backend-beginner`（27 篇）、`java`（88 篇）、`spring-boot`（46 篇）各节点说明与学习资源链接，另含仓库 README、贡献指南、行为准则（第二批；**非开源许可证，仅限个人使用**） | [developer-roadmap/readme.md](developer-roadmap/readme.md) · [roadmaps/backend/content](developer-roadmap/roadmaps/backend/content) · [roadmaps/java/content](developer-roadmap/roadmaps/java/content) · [roadmaps/spring-boot/content](developer-roadmap/roadmaps/spring-boot/content) |
| jwasham/coding-interview-university | 英文计算机自学与面试准备计划（CS 自学清单、学习进度表、资源推荐），含简体/繁体中文翻译（第二批） | [coding-interview-university/README.md](coding-interview-university/README.md) · [translations/README-cn.md](coding-interview-university/translations/README-cn.md) · [translations/README-tw.md](coding-interview-university/translations/README-tw.md) · [programming-language-resources.md](coding-interview-university/programming-language-resources.md) |
| yifeikong/reverse-interview-zh | 《反向面试》中文版：面试最后可以向面试官提问的问题清单（团队、职责、技术、流程、薪资福利、休假等）（第二批；CC BY-SA 4.0） | [reverse-interview-zh/README.md](reverse-interview-zh/README.md) |
| geekcompany/ResumeSample | 程序员简历模板合集：Java/架构师/C/C++/Web 前端/Android/iOS/NodeJS/PHP/通用程序员等 9 份中文 Markdown 简历模板与说明（第二批；无 LICENSE） | [resume-sample/README.md](resume-sample/README.md) · [java.md](resume-sample/java.md) · [architect.md](resume-sample/architect.md) |

## 推荐阅读顺序

1. **先定向：怎么学计算机**
   - `cs-self-learning/docs/使用指南.md` → `cs-self-learning/docs/CS学习规划.md` → `cs-self-learning/docs/好书推荐.md`
   - 按 `cs-self-learning/docs/<方向>/` 逐门课展开（如 `编程入门/`、`数据结构与算法/`、`操作系统/`、`计算机网络/`、`数据库系统/`、`机器学习/`、`Web开发/`）。
2. **确定技术栈与全栈地图**：`fullstack-tutorial/README.md`（总目录）→ `others/Skill-Tree.md`（技能树）→ 按需读 `notes/` 下 Java / Python / 数据库 / 分布式 / 微服务 / Docker 等章节，再读 `course/` 课程笔记。
3. **补齐 Java 生态与开发工具**：`IntelliJ-IDEA-Tutorial/README.md`（工具入门）→ `awesome-java/README.md`（按分类选型、找库）。
4. **求职准备（算法/简历/面试）**
   - 中文校招：`Java-learning/docs/campus-recruit/resume.md`、`career-plan.md`、`project-experience.md`、`leetcode-guide.md`、`interview/`（各公司面经）。
   - 英文/通用方法论：`tech-interview-handbook/apps/website/contents/resume.md` → `coding-interview-prep.md` → `behavioral-interview.md` → `system-design.md` → `negotiation.md`、`choosing-between-companies.md`。
   - 面经与面试话术：`fullstack-tutorial/others/interview/`、`fullstack-tutorial/notes/面试话术.md`、`notes/超简版面试清单.md`。
5. **长期成长与书单**：`fullstack-tutorial/course/`（架构师成长之路）→ `free-programming-books/books/free-programming-books-zh.md`（书单）、`free-programming-books/courses/free-courses-zh.md`（课程）。
6. **第二批补充路线图与求职实战**：
   - **技术路线图**：`developer-roadmap/roadmaps/java/content/`（Java 学习路线各节点：OOP、集合、JVM、并发、构建工具、Spring 等）→ `developer-roadmap/roadmaps/spring-boot/content/` → `developer-roadmap/roadmaps/backend/content/`（后端通用：数据库、缓存、消息队列、分布式、安全等）；入门可先读 `roadmaps/backend-beginner/content/`。
   - **自学计划（英文/中译）**：`coding-interview-university/translations/README-cn.md`（中文）→ `coding-interview-university/README.md`（英文原版）→ `programming-language-resources.md`。
   - **简历模板**：`resume-sample/java.md`、`resume-sample/architect.md`、`resume-sample/etc.md` 等（中文模板样例），配合 `tech-interview-handbook/.../resume.md` 的写法指南。
   - **面试反向提问**：`reverse-interview-zh/README.md`（收到 offer/终面前反向考察团队的提问清单）。

## 统计

- 来源仓库：**11** 个（第一批 7 个 + 第二批 4 个：`developer-roadmap`、`coding-interview-university`、`reverse-interview-zh`、`resume-sample`）
- Markdown 文件：**973** 个（其中来源文档 971 个，本目录 `README.md`、`SOURCES.md` 2 个；`cs-self-learning` 含中英双语文件，`tech-interview-handbook`、`awesome-java`、`developer-roadmap`、`coding-interview-university` 为英文）
- 总文件数：**986**（含 `licenses/` 12 份许可证/声明文本、`requirements.txt` 1 个），文本总大小：**约 5.0 MB**（磁盘占用约 8 MB）
- 无 PDF / 电子书 / 图片文件

## 说明与约定

- `Tyson0314/Java-learning` 原仓库主体是 Java 面试题库（与 `01-java` 等目录重复），本目录**只收录**根 `README.md` 与 `docs/campus-recruit/`（校招/求职/简历/面经指导）共 36 个文件，未收录其 leetcode、zsxq、java/database/redis 等题库内容。
- `yangshun/tech-interview-handbook` 仅收录网站正文 `apps/website/contents/`（50 篇）、`apps/website/blog/`（13 篇）及 README，未收录前端站点源码；站点绝对路径图片 `/img/...` 已改写为指向原仓库 `apps/website/static/img/` 的固定 commit 链接。
- `EbookFoundation/free-programming-books` 仅收录中文书单与中文课程索引 Markdown（链接指向各书官方/合法免费来源），**不包含**任何电子书文件。
- 原仓库中 3 个 0 字节占位 Markdown（`fullstack-tutorial` 的 `notes/分布式锁.md`、`others/blog/20180609 Spring Boot热部署.md`、`course/32 10小时入门大数据.md`）无内容，未收录。
- 许可证：详见 [SOURCES.md](SOURCES.md) 与 `licenses/`；`Tyson0314/Java-learning` 未声明许可证，仅作个人学习参考，版权归原作者。
- **第二批补充说明**：
  - `kamranahmedse/developer-roadmap`：原仓库 `license` **不是开源许可证**，声明全部文字与图片受版权法保护，仅允许**个人使用**；不得将项目文件或内容以数字/非数字、文字/图形等任何形式发布，亦不得将内容抽出用于博客、文章、Newsletter 等（只允许分享仓库或 roadmap.sh 网站链接，且仅允许 GitHub 上为贡献项目而创建的只读 fork）。因此本目录仅收录 `backend`、`backend-beginner`、`java`、`spring-boot` 四个路线图 `roadmaps/<name>/content/*.md` 节点说明及 `readme.md`、`contributing.md`、`code_of_conduct.md` 供个人学习，**请勿再分发或商用**；未收站点源码、图片与交互配置。该路线图节点正文为英文，含大量外部学习资源链接；正文无本地图片引用（无需改写图片）。
  - `jwasham/coding-interview-university`（CC BY-SA 4.0）：原仓库共 33 个 md（含约 30 种语言翻译），为控制体积与聚焦中文/英文，仅收录根 `README.md`、`programming-language-resources.md` 及 `translations/` 下的 `README-cn.md`、`README-tw.md`、`how-to.md`（其余语言翻译未收录）。
  - `yifeikong/reverse-interview-zh`（CC BY-SA 4.0）：为 viraptor/reverse-interview 的中文译本，仅 1 篇 `README.md`（约 11.5 KB）。
  - `geekcompany/ResumeSample`：原仓库无 LICENSE，仅 10 篇中文 Markdown（README + 9 份简历模板），版权归原作者，仅供个人学习参考。
  - 第二批另评估未收录：`resumejob/awesome-resume`（仅 1 篇 README + 图片，简历模板均在站外/收费页）、`viraptor/reverse-interview`（英文原版，已收其中文译本 `reverse-interview-zh`）、`simantaturja/Learn-Java-Spring`（仅 1 篇 README，约 170 star）、`Aleksei-Chursin/java_roadmap`（仅 1 篇 README，热度低）。
