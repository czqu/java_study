# 10 · 学习路线、求职与开发工具

> 本目录收录计算机/Java 学习路线与书单、校招求职与面试准备（简历、面经、谈判）、开发工具教程（IntelliJ IDEA、Java 生态清单）等文字资料。
> 全部为纯文字（Markdown），不含任何 PDF 电子书；文中的本地图片链接已改写为指向原仓库固定 commit 的
> `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 地址，在线阅读需联网。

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

## 统计

- 来源仓库：**7** 个
- Markdown 文件：**635** 个（其中来源文档 633 个，本目录 `README.md`、`SOURCES.md` 2 个；`cs-self-learning` 含中英双语文件，`tech-interview-handbook`、`awesome-java` 为英文）
- 总文件数：**644**（含 `licenses/` 8 份许可证/声明文本、`requirements.txt` 1 个），总大小：**约 6.1MB**
- 无 PDF / 电子书 / 图片文件

## 说明与约定

- `Tyson0314/Java-learning` 原仓库主体是 Java 面试题库（与 `01-java` 等目录重复），本目录**只收录**根 `README.md` 与 `docs/campus-recruit/`（校招/求职/简历/面经指导）共 36 个文件，未收录其 leetcode、zsxq、java/database/redis 等题库内容。
- `yangshun/tech-interview-handbook` 仅收录网站正文 `apps/website/contents/`（50 篇）、`apps/website/blog/`（13 篇）及 README，未收录前端站点源码；站点绝对路径图片 `/img/...` 已改写为指向原仓库 `apps/website/static/img/` 的固定 commit 链接。
- `EbookFoundation/free-programming-books` 仅收录中文书单与中文课程索引 Markdown（链接指向各书官方/合法免费来源），**不包含**任何电子书文件。
- 原仓库中 3 个 0 字节占位 Markdown（`fullstack-tutorial` 的 `notes/分布式锁.md`、`others/blog/20180609 Spring Boot热部署.md`、`course/32 10小时入门大数据.md`）无内容，未收录。
- 许可证：详见 [SOURCES.md](SOURCES.md) 与 `licenses/`；`Tyson0314/Java-learning` 未声明许可证，仅作个人学习参考，版权归原作者。
