# 04-algorithms 来源清单（SOURCES）

本目录收集的是**文字资料**（Markdown 笔记 / 文档 + Java 源码文本），不含任何图片、视频、动画、PDF 等二进制文件；
Markdown 中的图片链接已统一改写为指向原仓库固定 commit 的 `raw.githubusercontent.com` 链接，可在线查看但不落库。

- 收集日期：2026-12-31
- 来源总数：9（任务指定 8 个 + 1 个 WebSearch 补充的 Java 题解仓库）
- 合计：3429 个文件（Markdown 1091 个〔含各来源 README/说明与本目录导航〕、Java 源码 2327 个、LICENSE/版权文本 11 个），约 33 MB（`du -sh`）
- 收集方式：`git clone --depth 1 --filter=blob:none --sparse` 稀疏克隆默认分支，只检出 `*.md` / `*.java` / LICENSE

## 一、来源总表

| # | 仓库 | 链接 | 分支 | commit（完整） | License | 拷贝范围 | 文件数 | 大小 | 备注 |
|---|------|------|------|----------------|---------|----------|--------|------|------|
| 1 | labuladong/fucking-algorithm | https://github.com/labuladong/fucking-algorithm | master | `5e4d13259282bc150a13dc7b1545a149aa904c9d` | 未声明（见 licenses/_NO-LICENSE-NOTES.md） | 全仓 `*.md`（动态规划系列/数据结构系列/算法思维系列/高频面试系列/技术/多语言解法代码） | 79 | 3.30 MB | labuladong 算法笔记（算法小抄） |
| 2 | youngyangyang04/leetcode-master | https://github.com/youngyangyang04/leetcode-master | master | `6fe1571732d41e8f425f8e702992adf7ffae95a0` | 未声明（README 版权说明：原创，引用需注明出处） | 全仓 `*.md`（README + problems/ 等） | 314 | 5.16 MB | 代码随想录（LeetCode 刷题攻略） |
| 3 | krahets/hello-algo | https://github.com/krahets/hello-algo | main | `7d5cd3ef416e3d595e1790ba71c2a2977381a0bf` | CC BY-NC-SA 4.0 | `docs/**/*.md`（中文正文）、`codes/java/**/*.java`、根 `README.md`、`LICENSE` | 209（121 md + 87 java + LICENSE） | 1.37 MB | 《Hello 算法》动画图解教程；未收 en/ja/ko/ru/zh-hant 翻译版与 mkdocs 配置 |
| 4 | TheAlgorithms/Java | https://github.com/TheAlgorithms/Java | master | `00adf3fb1c45940ccde81f650918682e300069cb` | MIT | `src/main/java/**/*.java`、根 `README.md`/`DIRECTORY.md`/`CONTRIBUTING.md`、`LICENSE` | 870（858 java + 11 md + LICENSE） | 5.08 MB | Java 算法与数据结构实现大全（32 个包，含各包 README） |
| 5 | wangzheng0822/algo | https://github.com/wangzheng0822/algo | master | `b2c1228ff915287ad7ebeae4355fa26854ea1557` | Apache-2.0 | 全仓 `*.md`、`LICENSE`（notes/ 等） | 18（17 md + LICENSE） | 0.18 MB | 《数据结构与算法之美》配套代码仓库，文字部分为 notes/ 各章 readme 与根 README |
| 6 | afatcoder/LeetcodeTop | https://github.com/afatcoder/LeetcodeTop | master | `7105c17a4d3f61baa242f8a36a7056b5bbd0baf0` | 未声明（README 要求转载注明仓库地址） | 全仓 `*.md`（10 家公司/部门高频题统计） | 54 | 0.43 MB | 各大厂 LeetCode 高频题频度统计（字节/阿里/腾讯/美团等） |
| 7 | OI-wiki/OI-wiki | https://github.com/OI-wiki/OI-wiki | master | `f20789c1b594dc76073ccfe4e5ecf03d2df62067` | CC BY-SA 4.0 + The Star And Thank Author License（README 版权声明，无独立 LICENSE 文件） | `docs/**/*.md`（基础/数据结构/动态规划/图论/字符串/数学/搜索 等全部中文条目）、根 `README.md` | 463 | 6.27 MB | OI Wiki 算法竞赛百科全量正文；未收 docs 下图片/代码片段/插件配置 |
| 8 | doocs/leetcode | https://github.com/doocs/leetcode | main | `48529ea4cfe7a273fba2bf43747157e0fff9522e` | CC BY-SA 4.0 | **轻量节选**：根 `README.md`/`README_EN.md`/`CONTRIBUTING.md`、`LICENSE`、`basic/**/README*.md` + `basic/summary.md`、`lcci/lcof/lcof2/lcp/lcs` 的 README、`solution/0900-0999/0904.*/README*.md`（样例） | 26（25 md + LICENSE） | 0.43 MB | **未整仓镜像**：原仓 37,781 文件、8,560 个 md、多语言题解（40 万+ 行），远超 40 MB 预算，故只收「基础算法通关」教程与分类索引；完整题解见仓库链接 |
| 9 | liweiwei1419/LeetCode-Solution-Well-Formed | https://github.com/liweiwei1419/LeetCode-Solution-Well-Formed | master | `acc8661338cc7c1ae067915fb16079a9e3e66847` | Apache-2.0 | 全仓 `*.java`（`src` 无，按专题目录组织）与 `README.md`、`LICENSE` | 1387（1382 java + 4 md + LICENSE） | 10.09 MB | 补充来源（WebSearch 发现，原仓库现已更名 LeetCode-Solutions-in-Good-Style）；按算法专题组织的规范 Java 题解与模板，含详细中文注释 |

> 许可证文本见 `licenses/` 目录：
> `TheAlgorithms__Java-LICENSE`、`krahets__hello-algo-LICENSE`、`wangzheng0822__algo-LICENSE`、`doocs__leetcode-LICENSE`、`liweiwei1419__LeetCode-Solution-Well-Formed-LICENSE`、`OI-wiki__OI-wiki-COPYRIGHT.txt`（README 版权声明摘录）、`_NO-LICENSE-NOTES.md`（未声明许可证的来源说明）。

## 二、目录与文件构成明细

| 目录 | 来源 | 文件数 | 大小 | 主要内容 |
|------|------|--------|------|----------|
| `fucking-algorithm/` | #1 | 79 | 3.30 MB | `README.md`（总目录）；`动态规划系列/` 19、`算法思维系列/` 18、`数据结构系列/` 16、`高频面试系列/` 16、`技术/` 7、`多语言解法代码/` 2 |
| `leetcode-master/` | #2 | 314 | 5.16 MB | `README.md`（刷题攻略总目录与顺序）；`problems/` 下 223 篇题目题解（另有 `problems/前序`、`qita`、`周总结`、`kamacoder` 等分类） |
| `hello-algo/` | #3 | 209 | 1.37 MB | `docs/chapter_*/`（20 个章节共 120 篇 md）、`codes/java/chapter_*/`（87 个 Java 文件）、`README.md` |
| `TheAlgorithms-Java/` | #4 | 870 | 5.08 MB | `src/main/java/com/thealgorithms/` 下 32 个包（sorts/searches/datastructures/dynamicprogramming/graph/maths/strings 等）858 个 `.java`；`README.md`、`DIRECTORY.md`（全量类索引） |
| `algo-wangzheng/` | #5 | 18 | 0.18 MB | `README.md`（50 个代码实现清单）；`notes/10_recursion` ~ `notes/20_hashtable` 共 11 篇章节笔记（该仓库以多语言代码为主，文字笔记较少） |
| `LeetcodeTop/` | #6 | 54 | 0.43 MB | `README.md`；`bytedance/` 11、`alibaba/` 6、`kuaishou/` 6、`meituan/` 6、`shopee/` 6、`yuanfudao/` 6、`baidu/` 5、`tencent/` 5、`amazon/` 1、`microsoft/` 1 |
| `OI-wiki/` | #7 | 463 | 6.27 MB | `docs/`：math 112、graph 61、ds 57、lang 41、tools 36、misc 32、basic 26、dp 22、string 22、geometry 14、contest 12、search 12、intro 9、topic 4；根 `README.md` |
| `LeetCode-Solution-Well-Formed/` | #9 | 1387 | 10.09 MB | `README.md`（学习路线）；`02-Binary-Search` ~ `28-string` 共 24 个专题目录，1382 个 `.java` |
| `doocs-leetcode/` | #8 | 26 | 0.43 MB | `README.md`/`README_EN.md`、`basic/README.md`、`basic/summary.md`、排序（8 种）与二分查找 README、`lcci`/`lcof`/`lcof2`/`lcp`/`lcs` README、0904 题示例 |

## 三、处理说明与已知问题

1. **图片链接改写**：使用 `/tmp/collect/tools.py rewrite-images`，把 Markdown/HTML 中的相对图片路径改写为
   `https://raw.githubusercontent.com/<owner>/<repo>/<commit>/<原相对路径>`，共扫描 9 个来源、命中约 1220 条链接（hello-algo 509、OI-wiki 656、labuladong 49、leetcode-master 4、doocs 3）。
   - 抽检 `hello-algo`、`OI-wiki`、`leetcode-master`、`doocs` 的改写链接返回 HTTP 200。
   - `hello-algo/README.md` 中 5 处根相对路径（`/docs/index.assets/...`）脚本不会处理，已手工改为固定 commit 的 raw 链接。
   - `leetcode-master/problems/前序/程序员写文档工具.md` 中一行行内代码示例 `![名字](图片地址)` 曾被脚本误改写，已恢复原文。
2. **原仓库本身失效的图片链接**（非本次处理引入，未做修改）：
   - `labuladong/fucking-algorithm`：约 26 处老图片路径（如 `pictures/丑数/1.jpg`、`pictures/中位数/*.jpeg`、`pictures/二叉树系列*/...`）在 master 中已不存在；`多语言解法代码/solution_code.md` 引用的 `pictures/slidingwindow/*.png` 也不存在。
   - `youngyangyang04/leetcode-master`：`problems/递归算法的时间与空间复杂度分析.md` 引用的 `pics/1.jpg`、`problems/.vuepress/public/images/personal/encourage.png` 在原仓库中不存在。
   - `OI-wiki/docs/ds/treap.md` 第 408 行 `<img src="../images/treap-search-tree-chain.svg">` 在原仓库中即为错误相对路径（正确位置应为 `docs/ds/images/`）。
3. **大文件**：`fucking-algorithm/多语言解法代码/solution_code.md` 大小 2,002,020 字节（约 1.91 MB），超过 2 MB 阈值来自 labuladong 仓库自带的「多语言解法代码汇总」单文件，内含各题 C++/Java/Python/Go 等多语言代码，内容完整且有价值，故保留未拆分。
4. **空文件清理**：OI-wiki 上游有三个 0 字节占位文件（`docs/math/game-theory/partizan-game.md`、`docs/ds/persistent-block-array.md`、`docs/ds/seg-in-balanced.md`），已删除。
5. **目录瘦身**：已删除各来源随 `*.md` 一并被 rsync 带出的空 `.git/` 目录骨架与 `.github/` 模板目录；未收录任何图片、mp4、gif、pdf、pptx 等二进制文件（`doocs/leetcode` 原仓中的 pptx/pdf 也未收）。
6. **未声明许可证的来源**（#1、#2、#6）：原仓库未声明许可证，仅供个人学习参考，版权归原作者；详见 `licenses/_NO-LICENSE-NOTES.md`。
7. **doocs/leetcode 未整仓镜像**：原仓 37,781 个文件、8,560 个 md（含多语言题解），即使只取中文 README 也远超预算；完整题解请访问 https://github.com/doocs/leetcode 。本目录仅保留其基础算法教程与分类索引（目录 `doocs-leetcode/`）。
