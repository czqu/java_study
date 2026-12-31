# 来源清单（SOURCES）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


本目录 `/workspace/docs/02-interview/` 收录开源项目中的 Java 后端面试题 / 面经 / 八股文 / 大厂面试指北文字资料。所有来源均以 `git clone --depth 1 --filter=blob:none --sparse` 稀疏克隆默认分支，只检出 `*.md` 文字文件（不放图片、视频、PDF、源码），保留原相对路径；图片链接改写为指向下表 commit 的 raw 链接。许可证文本统一放在 [`licenses/`](./licenses/)。

## 一、已收录来源

| 目录 | 仓库（owner/repo） | 链接 | Commit | License | 拷贝范围 | 文件数 | 大小 | 备注 |
|---|---|---|---|---|---|---|---|---|
| `javafamily` | AobingJava/JavaFamily | https://github.com/AobingJava/JavaFamily | `015249a6fae7552bb4b3591f1d0a2efb6c77db92` | 未声明 | 根 `README.md` + `docs/`（`all`、`basics`、`coderLife`、`creative`、`idea` 等）全部 `.md`；剔除 `.idea/` | 102 | 0.33 MB | 敖丙 JavaFamily 系列长文；原仓库未声明许可证，仅供个人学习参考，版权归原作者 |
| `crossoverjie-java-interview` | crossoverJie/Java-Interview | https://github.com/crossoverJie/Java-Interview | `fc4c6e5f6d1772c2aec4c0f94cb3c8e7eb04018f` | MIT（见 `licenses/crossoverJie__Java-Interview-LICENSE`） | 根 `README.md` + `docs/` 全部 `.md`（10 个子目录）；**未收录** `MD/`（旧版重复副本）、`src/`（Java 源码）、`.hprof`/`.log` | 60 | 0.46 MB | Java Core Sprout 专题文章；`MD/` 41 篇文件名全部与 `docs/` 重合且为旧版（如 `MD/HashMap.md` 为 2019-05 版，`docs/collections/HashMap.md` 为 2019-06 新版），已去重 |
| `hello-java-maker-javainterview` | hello-java-maker/JavaInterview | https://github.com/hello-java-maker/JavaInterview | `cb1e426145d2df3682eeec922d2052732403e3ab` | 未声明 | 根 `README.md` + `docs/` 全部 `.md`（`java`、`dataStructures-algorithms`、`database`、`network`、`operating-system`、`microservice`、`project`、`interview`、`interview-experience`、`golang`）；未收录 `assets/`、`img.png` 与 `docs` 内 PDF | 63 | 1.91 MB | 含 25+ 篇基础面试题、各大公司面经、面经常见问题汇总；README 仅要求「转载注明原文地址」，无 LICENSE，仅供个人学习参考 |
| `interviewguide-notfound9` | NotFound9/interviewGuide | https://github.com/NotFound9/interviewGuide | `2d117250c7df32ce37fd8f635c37bd221310531d` | 未声明 | 根 `README.md`、`_sidebar.md` + `docs/` 全部 `.md`（37 篇）；未收录 `static/` 图片、`index.html`、js | 39 | 1.28 MB | 《大厂面试指北》Docsify 文档站，仅保留文字与目录；原仓库未声明许可证，仅供个人学习参考 |
| `interviewguide-axiu` | forthespada/InterviewGuide | https://github.com/forthespada/InterviewGuide | `25055ccfa146c11f2ccc986402ad36b34471e6c0` | Apache-2.0（见 `licenses/forthespada__InterviewGuide-LICENSE`） | 根 `README.md`、`notes.md`、`doc.md` + `docs/notes/` 全部 695 篇 `.md`；未收录 `.vuepress/` 配置与图片、`picture/` | 680 | 6.97 MB | 阿秀 InterviewGuide：学习路线、校招/社招面试题、面经、按公司分级的题库；质检删除 18 个 0 字节占位文件（如 LeetCode 分类下空的 hard/medium.md），故文件数少于原 698 |
| `interview-internal-reference` | 0voice/interview_internal_reference | https://github.com/0voice/interview_internal_reference | `a549376da3ff8430a03e00ad7e1878ca00a063ad` | 未声明 | 根 `README.md`、`2023adding.md` + 全部中文专题目录下的 `.md`（`01.阿里篇`、`02.华为篇`、`03.百度篇`、`05.美团篇`、`06.头条篇`、`08.京东篇`、`09.MySQL篇`、`10.Redis篇`、`11.MongoDB篇`、`12.Zookeeper篇`、`21.面经`）；未收录 `arch.jpg`/`contact.jpg`/`sync_link` 与 `12.Zookeeper篇` 下 png | 113 | 1.05 MB | 按公司 + 技术专题整理的面试题与题解；原仓库 22 个 0 字节的 MongoDB 占位题（原仓库即为空文件）与 0 字节 `.gitkeep` 已按质检要求清理；原仓库未声明许可证，仅供个人学习参考 |
| `java-interview-advanced` | shishan100/Java-Interview-Advanced | https://github.com/shishan100/Java-Interview-Advanced | `519a1e865b11fa06b6e012d3464db3c4121d782e` | 未声明（README 声明版权归「狸猫技术窝」） | 根 `README.md` + `docs/` 全部 `.md`（`distributed-system`、`high-concurrency`、`high-availability`）；未收录 `images/` 与 `.idea/`、`.iml` | 120 | 0.44 MB | 中华石杉《互联网 Java 进阶面试训练营》笔记；README 明确「版权归狸猫技术窝所有，侵权将追究法律责任」，仅按公开仓库原样保留并标注出处，**再分发前须确认授权** |
| `advanced-java` | doocs/advanced-java | https://github.com/doocs/advanced-java | `d35a08f60dbec3f803120bdfbb508ad87bbd44bf` | CC BY-SA 4.0（见 `licenses/doocs__advanced-java-LICENSE`） | 根 `README.md` + `docs/` 全部 `.md`（`high-concurrency`、`distributed-system`、`high-availability`、`micro-services`、`big-data`、`extra-page`、`index.md`）；未收录 `images/`、站点源码（`package.json` 等）、`Main.java` | 93 | 0.57 MB | 高并发/分布式/高可用/微服务/海量数据处理面试进阶；README 注明「大部分内容来自中华石杉，版权归作者所有」，采用 CC BY-SA 4.0 需署名并以相同方式共享 |
| `3y-notes` | ZhongFuCheng3y/3y | https://github.com/ZhongFuCheng3y/3y | `a1b9fa47fd6ed027136737f6d5775dffe1f11959` | Apache-2.0（见 `licenses/ZhongFuCheng3y__3y-LICENSE`） | 根 `README.md`（约 101 KB 索引）+ `src/` 全部 `.md`；未收录 `doc/` 下图片 | 47 | 0.34 MB | 3y 的 Java 学习/面试笔记（Java 基础、集合、并发、JVM、MySQL、Redis、MQ、Spring、分布式、网络、OS、设计模式）；质检删除 2 个 0 字节占位文件（`src/book.md`、`src/resource.md`） |
| `interviews-kdn251` | kdn251/interviews | https://github.com/kdn251/interviews | `03fdcb2703ce72dc0606748733d0c13f09d41d21` | MIT（见 `licenses/kdn251__interviews-LICENSE`） | 仅根 `README.md`、`README-zh-cn.md`（英文 + 中文）；未收录 `leetcode/`、`company/`、`uva/`、`cracking-the-coding-interview/` 等 Java 题解源码、`images/` | 2 | 0.04 MB | 英文面试准备指北（数据结构/算法/复杂度/刷题资源导航）；原仓库以算法源码为主，无成篇文字面试题库 |
| `java-interview-xbox1994` | xbox1994/Java-Interview | https://github.com/xbox1994/Java-Interview | `56eba7937bdd9faa878813ed4846dc136ef2a062` | MIT（见 `licenses/xbox1994__Java-Interview-LICENSE`） | 根 `README.md` + `MD/` 全部 36 篇 `.md`；未收录 `images/` | 37 | 0.17 MB | 补充来源：按知识点命名的面试题单篇总结（Java 基础/集合/IO/JVM/多线程、Spring、MySQL/Redis、分布式、微服务、系统设计、算法、通用基础），高星 Java 面试仓库 |
| `java-eight-part` | CoderLeixiaoshuai/java-eight-part | https://github.com/CoderLeixiaoshuai/java-eight-part | `77620444e663d2bd54fc2286678162f473478d35` | 未声明（README 声明文章首发公众号、转载需授权；见 `licenses/CoderLeixiaoshuai__java-eight-part-LICENSE-NOTE.txt`） | 第二批：根 `README.md`、`_sidebar.md` + `docs/` 全部 `.md`（`java/base`、`java/juc`、`java/java8`、`java/annotation`、`java/roadmap`、`redis`、`mq`、`distributed`、`it-hot`、`tools`）；未收录 `.gitignore`/`.nojekyll` 及空 `.git` 目录 | 35 | 0.53 MB | 约 7.3k star 的 Java 八股文仓库；原仓库未声明许可证，仅供个人学习参考，版权归原作者；2 处上游已失效的 `httpsuploader.shimo.im...` 图片引用保持原样 |
| `javaup` | shining-stars-l/javaup | https://github.com/shining-stars-l/javaup | `667016807930a32398ccaa67f2bba4451e4822c6` | Apache-2.0（见 `licenses/shining-stars-l__javaup-LICENSE`） | 第二批：根 `README.md` + `docs/` 全部 1056 篇 `.md`（`01-Java`、`06-基础内功`、`11-数据库`、`16-框架中间件`、`21-进阶设计与性能优化`、`40-技术分享讲解`、`50-黑马点评升级版`、`51-大麦`、`55-超级智能体`、`56-AI大模型面试详解`、`57-AI編程精华系列`、`58-智能体认知引擎`、`65-如何学习` 等）；未收录 Docusaurus 站点源码（`src/`、`static/`、`package.json` 等）、`文档/` 内部说明、SVG/PNG 图片 | 1057 | 11.4 MB | 「码力全开」2026 年持续更新的后端知识库（约 200 万字），含超级八股文、AI 大模型/智能体面试与项目实战；共 1348 处 `/img/...` 图片引用已改写为同 commit `static/img/...` raw 链接；最大单文件约 90 KB |
| `back-end-interview-questions` | arialdomartini/Back-End-Developer-Interview-Questions | https://github.com/arialdomartini/Back-End-Developer-Interview-Questions | `5bcf6e9a7eb9ac0390abc8507a93f563d0e5efee` | GPL-2.0（见 `licenses/arialdomartini__Back-End-Developer-Interview-Questions-LICENSE`） | 第二批：根 `README.md` + `design-patterns/` 4 篇 + `snippets/` 1 篇；未收录 LICENSE 文件本体至来源目录（统一放 `licenses/`） | 6 | 0.06 MB | 约 1.7 万 star 的英文后端面试题清单（设计模式、代码设计、Web、数据库、并发、分布式、安全等开放题）；GPL-2.0 具传染性，转用/再分发需遵循 |

**汇总**：14 个来源（第一批 11 + 第二批 3），2454 个来源 Markdown 文档（第一批 1356 + 第二批 1098），文本约 25.66 MB（`du -sh` 磁盘占用约 33 MB）；另 `README.md`、`SOURCES.md` 与 `licenses/` 下 9 份许可证/声明文本（8 份 LICENSE + 1 份 NOTE），目录内共 2465 个文件。

## 二、未收录 / 评估后放弃的来源

| 仓库（owner/repo） | 链接 | Commit（评估时） | 情况说明 |
|---|---|---|---|
| liyupi/mianshiya（面试鸭） | https://github.com/liyupi/mianshiya | `51a125dea47463416b6b72e5cf184535685a47f9` | 为 Web 应用源码仓库（`src/`、`server/`、`cloudfunctions/` 等 422 个文件），其中文本仅 `README.md`、`CODE_OF_CONDUCT.md`、`cloudfunctions/README.md`、`server/README.md`、`public/robots.txt`，**没有成体系的 Markdown 题库文档**（题库内容在其线上网站与云端数据库）。按要求不克隆整站资源，仅在此记录链接说明；如需刷题请访问 https://www.mianshiya.com |
| DuGuQiuBai/Java（补充候选） | https://github.com/DuGuQiuBai/Java | `f7aa7398c6e0e856125d4c7f3446a9406198ca3d` | 稀疏查看后发现为「Java 基础学习每天一份」的教学笔记 + 大量源码（`day01`~`day25`，97 个 txt 多为课堂练习/总结），并非面试题/面经体系，与主题不符，放弃 |
| h2pl/Java-Tutorial（补充候选） | https://github.com/h2pl/Java-Tutorial | `f7dc65e3b5d850b64807727cda99edb54103211e` | 353 个 md，主体是 Java/Spring 教程与源码分析，面试内容仅 `docs/interview/` 小部分（约 10 篇），与 `docs/01-java/` 等其他目录的 Java 教程资料重叠度高，仅作候选评估未收录 |
| 0voice/Campus_recruitment_interview_questions（第二批候选） | https://github.com/0voice/Campus_recruitment_interview_questions | `8b9539fbe3b9239fd512ffb63faa705897db51b1` | 约 4.1k star，LICENSE 为 CC BY-NC-SA 4.0；但 69 个 md 中绝大部分为「XX面试题视频讲解/readme.md」，内容仅为公司/专题面试题的 B 站视频外链清单（无文字题解），属视频课程汇总，按要求不收，放弃 |
| x-wuxl/java-interview-qa（第二批候选） | https://github.com/x-wuxl/java-interview-qa | `8ac1e527d053d66020c64dfa5544357f86a091f8` | 2025 年末新建，含 643 篇 `_posts` 与约 660 篇 `docs/` 结构化问答，但仅 15 star、无 LICENSE 文件、站点源码与发布流程混合（Jekyll + scripts），热度与许可均不满足优先条件，未收录 |
| gaufung/Backend-Interview（第二批候选） | https://github.com/gaufung/Backend-Interview | `37f49dbf4d188c48fac7631757b4f1a974b9af96` | 中文后端面试题库（约 20 篇 md，含设计模式/系统设计/数据库/并发等），但约 170 star 热度较低且无 LICENSE，评估后未收录 |
| Snailclimb/JavaGuide（避免重复） | https://github.com/Snailclimb/JavaGuide | 未重新克隆（第一批已收录） | 高星 Java 面试指南，但第一批已收录至 `docs/01-java/JavaGuide`（并在 `docs/05-database/javaguide`、`docs/08-distributed-system/javaguide` 有分册），本目录不重复收录 |
| Shining/其他低星候选（第二批） | — | — | `BigDataInterviewHub/JavaInterview` / `fayjack/JavaInterview`（约 22–27 篇 md，与他库内容重复且星数很低）、`chenhaoma/interview-questions`（仅 1 篇 README）、`menglbai/interview-guide`（13 篇、0 star）、`xiaijiangxue/JavaInterview`（14 篇，与 hello-java-maker/JavaInterview 目录高度重复）均未收录 |

未使用 `api.github.com`；仅用 `git ls-remote` / `git clone` 验证仓库存在性。

## 三、许可证文件对照

| 文件 | 对应来源 | 许可证 |
|---|---|---|
| `licenses/crossoverJie__Java-Interview-LICENSE` | crossoverJie/Java-Interview | MIT License（Copyright (c) 2017 crossoverJie） |
| `licenses/forthespada__InterviewGuide-LICENSE` | forthespada/InterviewGuide | Apache License 2.0 |
| `licenses/doocs__advanced-java-LICENSE` | doocs/advanced-java | Creative Commons Attribution-ShareAlike 4.0 International |
| `licenses/ZhongFuCheng3y__3y-LICENSE` | ZhongFuCheng3y/3y | Apache License 2.0 |
| `licenses/kdn251__interviews-LICENSE` | kdn251/interviews | MIT License（Copyright (c) 2018 Kevin Naughton Jr.） |
| `licenses/xbox1994__Java-Interview-LICENSE` | xbox1994/Java-Interview | MIT License（Copyright (c) 2018 Tianyi Wang） |
| `licenses/shining-stars-l__javaup-LICENSE` | shining-stars-l/javaup | Apache License 2.0 |
| `licenses/arialdomartini__Back-End-Developer-Interview-Questions-LICENSE` | arialdomartini/Back-End-Developer-Interview-Questions | GNU General Public License v2.0（GPL-2.0） |
| `licenses/CoderLeixiaoshuai__java-eight-part-LICENSE-NOTE.txt` | CoderLeixiaoshuai/java-eight-part | 无 LICENSE 文件；README 声明文章首发作者公众号、转载需联系授权 |

其余 6 个来源（AobingJava/JavaFamily、hello-java-maker/JavaInterview、NotFound9/interviewGuide、0voice/interview_internal_reference、shishan100/Java-Interview-Advanced、CoderLeixiaoshuai/java-eight-part）在原仓库中未提供 LICENSE/COPYING 文件：**原仓库未声明许可证，仅供个人学习参考，版权归原作者**；其中 shishan100/Java-Interview-Advanced 的 README 另有「版权归狸猫技术窝所有，侵权将追究法律责任」的声明；CoderLeixiaoshuai/java-eight-part 的 README 声明文章首发于作者微信公众号、转载需联系授权。

## 四、处理记录（保证可复现）

1. 克隆：每个仓库 `git clone --depth 1 --filter=blob:none --sparse`，默认分支（master/main，见上表）。
2. 检出：`git sparse-checkout set --no-cone '*.md' '*.txt' '*.adoc' '*.rst'`（实际各仓库文字文件均为 `.md`）。
3. 拷贝：`rsync -a --include='*/' --include='*.md' --include='*.txt' --include='*.adoc' --include='*.rst' --exclude='*'`，保留原相对路径；随后清理目标目录中空洞的 `.git/` 目录与 45 个 0 字节文件（interviewguide-axiu 18、0voice 22、hello-java-maker 2、3y 2、shishan100 1）。
4. 图片改写：`python3 /tmp/collect/tools.py rewrite-images --repo-dir <clone> --dst-dir <target> --github <owner/repo> --sha <commit>`（未改目录层级，`--src-subdir` 为空即仓库根）。改写统计：javafamily 0、crossoverjie 1、hello-java-maker 1、notfound9 31、axiu 182、0voice 2、java-interview-advanced 0（仅外链徽章）、advanced-java 53、3y 1、kdn251 0（仅外链）、xbox1994 16 个文件发生改写。
5. 补充改写：`tools.py` 会跳过以 `/` 开头的根绝对路径，故对 kdn251/interviews（`/images/...?raw=true`，39 处/2 文件，含带 `"title"` 的写法）与 shishan100/Java-Interview-Advanced（`/docs/.../images/...`，92 处/52 文件）另行脚本改写为同 commit 的 raw 链接并去掉 `?raw=true`；全目录共 1815 条 raw 图片链接、覆盖 344 个 md 文件。
6. 抽检：`advanced-java/README.md`、`interviewguide-axiu/README.md`、`java-interview-xbox1994/MD/Java基础-集合.md`、`hello-java-maker-javainterview/README.md`、`3y-notes/README.md` 中的相对图片均已变为 `https://raw.githubusercontent.com/<owner>/<repo>/<commit>/...`；实测 5 条 raw 链接（doocs、forthespada、xbox1994、shishan100、kdn251）均返回 HTTP 200；`interviews-kdn251`、`java-interview-advanced` 中不再残留绝对路径图片链接。

## 五、第二批补充处理记录

1. 候选发现：用 WebSearch 检索「Java 后端面试题 / 八股文 / 2025 新仓库」等关键词，再逐个用 `git ls-remote` 验证存在并读取 `stargazerCount`（直接抓 GitHub 仓库页面 HTML，未使用 `api.github.com`）；候选评估结论见第二节。
2. 克隆：`java-eight-part`（master）、`javaup`（master）、`back-end-interview-questions`（master）均用 `git clone --depth 1 --filter=blob:none --sparse` + `git sparse-checkout set --no-cone '*.md'`（等价于带 `--no-checkout` 后再 `git checkout` 恢复工作区），只检出文字文件。
3. 拷贝：`rsync -a --include='*/' --include='*.md' --exclude='*'`。`javaup` 仅拷贝根 `README.md` 与 `docs/`；`eight-part` 拷贝根 README/`_sidebar.md` 与 `docs/`；`back-end-interview-questions` 拷贝全部 md。随后清理了 rsync 带出的 2 个空 `.git/` 目录（`java-eight-part/.git`、`back-end-interview-questions/.git`），未发现 0 字节文件。
4. 图片改写：
   - `javaup`：原文含三种以 `/img/...` 开头的站点绝对路径（Markdown 图片语法、普通 Markdown 链接、HTML img 标签，`tools.py` 会跳过根绝对路径），改用临时脚本 `/tmp/collect2-interview/fix_javaup.py` 批量改写为 `https://raw.githubusercontent.com/shining-stars-l/javaup/667016807930a32398ccaa67f2bba4451e4822c6/static/img/...`，中文路径按 UTF-8 百分号编码；共扫描 1057 个文件、改写 248 个文件、1348 处引用，改后目录中残留以 `/img/` 开头的图片引用为 0 处；实测改写后的 raw 图片链接返回 HTTP 200。
   - `java-eight-part`：59 处图片为原生外链或 `cdn.jsdelivr.net` 地址，另 2 处为上游已损坏的 `httpsuploader.shimo.im...` 非标准地址，均保持原样（无本地相对图片）。
   - `back-end-interview-questions`：无仓库内图片引用，未改写。
5. 许可证归档：`shining-stars-l__javaup-LICENSE`（Apache-2.0）、`arialdomartini__Back-End-Developer-Interview-Questions-LICENSE`（GPL-2.0）从 `git show HEAD:LICENSE` 导出（稀疏检出未包含 LICENSE 文件）；`CoderLeixiaoshuai__java-eight-part-LICENSE-NOTE.txt` 记录无许可证及 README 授权声明。
6. 质检：禁用扩展名 0 个、0 字节文件 0 个、>2MB 文件 0 个、残留 `.git` 0 个；`javaup` 最大单文件约 90 KB。目录总量 2465 个文件 / 文本 25.66 MB（磁盘约 33 MB），低于 60MB / 9000 文件上限。
