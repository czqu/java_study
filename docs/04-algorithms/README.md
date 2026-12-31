# 04-algorithms 算法与数据结构资料库

本目录收集开源社区中**算法与数据结构**方向的优质**文字资料**：系统教程、刷题笔记、题解攻略、Java 源码实现、大厂高频题统计与算法 Wiki。
所有内容均来自公开 GitHub 仓库的固定 commit（只收 `.md` / `.java` 等文本），Markdown 中的图片已改写为指向原仓库固定 commit 的在线链接，仓库内不存放任何图片、视频、PDF 等二进制文件。

- 来源数：**9**（8 个指定候选 + 1 个补充 Java 题解仓库）
- 文件数：**3429**（Markdown 1091 篇、Java 源码 2327 个、LICENSE/版权文本 11 个）
- 总大小：**约 33 MB**
- 详细来源、commit、许可证与已知问题见 [`SOURCES.md`](SOURCES.md)，许可证文本见 [`licenses/`](licenses/)

---

## 一、按分类导航

### 1. 算法教程（系统入门 / 成体系学习）

| 资料 | 简介 | 入口 |
|------|------|------|
| **Hello 算法**（`hello-algo/`，中文） | 动画图解、一键运行的数据结构与算法教程，覆盖复杂度分析、数组/链表、栈/队列、哈希、树、堆、图、排序、搜索、回溯、分治、动态规划、贪心等 20 章；附 Java 配套源码 | [`hello-algo/README.md`](hello-algo/README.md)、[`docs/index.md`](hello-algo/docs/index.md)、[`codes/java/`](hello-algo/codes/java) |
| **labuladong 算法笔记**（`fucking-algorithm/`，中文） | 《labuladong 的算法小抄》60+ 篇原创文章，以「框架 + 套路」讲透刷题思维 | [`fucking-algorithm/README.md`](fucking-algorithm/README.md) |
| **liweiwei1419 题解与教程**（`LeetCode-Solution-Well-Formed/`，中文） | 面向零基础/转行的《算法与数据结构》入门教程，按 24 个专题（二分、排序、循环不变量、滑动窗口、双指针、链表、栈队列、堆、并查集、二叉树、回溯、DP、贪心、哈希、前缀和、BFS、图、分治、Trie、字符串）组织，代码规范、注释详细 | [`LeetCode-Solution-Well-Formed/README.md`](LeetCode-Solution-Well-Formed/README.md) |
| **doocs 基础算法通关**（`doocs-leetcode/basic/`，中文） | 排序算法（冒泡/插入/希尔/选择/归并/快速/堆/计数）与二分查找的图文教程 | [`doocs-leetcode/basic/README.md`](doocs-leetcode/basic/README.md)、[`basic/summary.md`](doocs-leetcode/basic/summary.md) |
| **《数据结构与算法之美》笔记**（`algo-wangzheng/`，中文） | 极客时间专栏配套仓库的文字笔记（递归、排序、二分查找、跳表、哈希表等章节）与 50 个代码实现清单 | [`algo-wangzheng/README.md`](algo-wangzheng/README.md)、[`notes/`](algo-wangzheng/notes) |

### 2. 刷题题解（LeetCode 刷题攻略 / 题解）

| 资料 | 简介 | 入口 |
|------|------|------|
| **代码随想录**（`leetcode-master/`，中文） | 按「数论/数组/链表/哈希表/字符串/双指针/栈与队列/二叉树/回溯/贪心/动态规划/图论」编排的 LeetCode 刷题攻略，223 篇题目题解 | [`leetcode-master/README.md`](leetcode-master/README.md)、[`problems/`](leetcode-master/problems) |
| **labuladong 高频面试系列**（`fucking-algorithm/高频面试系列/`，中文） | 面试场景下的题目模板与讲解（链表、区间、括号、滑动窗口、区间交集等） | [`高频面试系列/README.md`](fucking-algorithm/高频面试系列/README.md) |
| **liweiwei1419 专题题解**（`LeetCode-Solution-Well-Formed/`，中文注释 Java 题解） | 按算法专题归档的规范 Java 题解（含多种解法），可用于对照学习「怎么写对、写清楚」 | [`LeetCode-Solution-Well-Formed/README.md`](LeetCode-Solution-Well-Formed/README.md) |
| **doocs 题单索引**（`doocs-leetcode/`，中文） | 《程序员面试金典》《剑指 Offer》《剑指 Offer II》《力扣杯》《力扣题目》题单 README（完整题解未镜像，见 SOURCES.md） | [`doocs-leetcode/README.md`](doocs-leetcode/README.md)、[`lcci/README.md`](doocs-leetcode/lcci/README.md)、[`lcof/README.md`](doocs-leetcode/lcof/README.md) |

### 3. Java 源码实现（可运行、可查阅的代码库）

| 资料 | 简介 | 入口 |
|------|------|------|
| **TheAlgorithms/Java**（`TheAlgorithms-Java/`，英文注释） | 最受欢迎的 Java 算法实现合集之一，858 个 `.java` 文件，32 个包：`sorts`、`searches`、`datastructures`、`dynamicprogramming`、`graph`、`maths`、`strings`、`backtracking`、`greedyalgorithms`、`matrix`、`prefixsum`、`slidingwindow` 等 | [`TheAlgorithms-Java/README.md`](TheAlgorithms-Java/README.md)、[`DIRECTORY.md`](TheAlgorithms-Java/DIRECTORY.md)（全量索引）、[`src/main/java/com/thealgorithms/`](TheAlgorithms-Java/src/main/java/com/thealgorithms) |
| **Hello 算法 Java 代码**（`hello-algo/codes/java/`，中文注释） | 《Hello 算法》各章配套 Java 源码（数组、链表、栈队列、哈希、树、堆、图、排序、搜索、回溯、分治、DP、贪心等） | [`hello-algo/codes/java/`](hello-algo/codes/java) |
| **liweiwei1419 专题题解源码**（`LeetCode-Solution-Well-Formed/`） | 1382 个 Java 题解文件，按专题目录组织，注释详尽 | [`LeetCode-Solution-Well-Formed/README.md`](LeetCode-Solution-Well-Formed/README.md) |

### 4. 高频题统计（面试刷题优先级）

| 资料 | 简介 | 入口 |
|------|------|------|
| **LeetcodeTop**（`LeetcodeTop/`，中文） | 互联网大厂技术岗 LeetCode 考察频度统计，按公司/部门/岗位分文件：字节 `bytedance/`（algorithm/backend/client/data/frontend/test/latest）、阿里 `alibaba/`、腾讯 `tencent/`、美团 `meituan/`、快手 `kuaishou/`、百度 `baidu/`、虾皮 `shopee/`、猿辅导 `yuanfudao/`、微软 `microsoft/`、亚马逊 `amazon/` | [`LeetcodeTop/README.md`](LeetcodeTop/README.md)、[`bytedance/algorithm.md`](LeetcodeTop/bytedance/algorithm.md) |

### 5. 算法 Wiki（竞赛 / 系统知识参考）

| 资料 | 简介 | 入口 |
|------|------|------|
| **OI Wiki**（`OI-wiki/`，中文） | 面向算法竞赛的中文百科，共 463 篇：数学 112、图论 61、数据结构 57、语言基础 41、工具 36、杂项 32、基础算法 26、动态规划 22、字符串 22、几何 14、比赛相关 12、搜索 12、入门 9、专题 4 | [`OI-wiki/README.md`](OI-wiki/README.md)、[`OI-wiki/docs/index.md`](OI-wiki/docs/index.md)、[基础](OI-wiki/docs/basic)、[数据结构](OI-wiki/docs/ds)、[动态规划](OI-wiki/docs/dp)、[图论](OI-wiki/docs/graph)、[字符串](OI-wiki/docs/string)、[数学](OI-wiki/docs/math)、[搜索](OI-wiki/docs/search) |

---

## 二、来源表

| # | 仓库 | 语言 | 许可证 | 目录 | 文件数 | 大小 | 内容概要 |
|---|------|------|--------|------|--------|------|----------|
| 1 | [labuladong/fucking-algorithm](https://github.com/labuladong/fucking-algorithm) | 中文 | 未声明（供学习） | [`fucking-algorithm/`](fucking-algorithm) | 79 | 3.30 MB | 算法笔记（DP/数据结构/算法思维/高频面试/多语言解法代码） |
| 2 | [youngyangyang04/leetcode-master](https://github.com/youngyangyang04/leetcode-master) | 中文 | 未声明（供学习） | [`leetcode-master/`](leetcode-master) | 314 | 5.16 MB | 代码随想录：LeetCode 刷题攻略与题解 |
| 3 | [krahets/hello-algo](https://github.com/krahets/hello-algo) | 中文 | CC BY-NC-SA 4.0 | [`hello-algo/`](hello-algo) | 209 | 1.37 MB | 《Hello 算法》教程 + Java 配套源码 |
| 4 | [TheAlgorithms/Java](https://github.com/TheAlgorithms/Java) | 英文 | MIT | [`TheAlgorithms-Java/`](TheAlgorithms-Java) | 870 | 5.08 MB | Java 算法/数据结构实现合集（858 个 .java） |
| 5 | [wangzheng0822/algo](https://github.com/wangzheng0822/algo) | 中文 | Apache-2.0 | [`algo-wangzheng/`](algo-wangzheng) | 18 | 0.18 MB | 《数据结构与算法之美》章节笔记与代码清单 |
| 6 | [afatcoder/LeetcodeTop](https://github.com/afatcoder/LeetcodeTop) | 中文 | 未声明（供学习） | [`LeetcodeTop/`](LeetcodeTop) | 54 | 0.43 MB | 各大厂高频题频度统计 |
| 7 | [OI-wiki/OI-wiki](https://github.com/OI-wiki/OI-wiki) | 中文 | CC BY-SA 4.0 | [`OI-wiki/`](OI-wiki) | 463 | 6.27 MB | 算法竞赛百科（全量正文 md） |
| 8 | [doocs/leetcode](https://github.com/doocs/leetcode) | 中文/英文 | CC BY-SA 4.0 | [`doocs-leetcode/`](doocs-leetcode) | 26 | 0.43 MB | 轻量节选：基础算法教程 + 题单索引（未整仓镜像） |
| 9 | [liweiwei1419/LeetCode-Solution-Well-Formed](https://github.com/liweiwei1419/LeetCode-Solution-Well-Formed) | 中文 | Apache-2.0 | [`LeetCode-Solution-Well-Formed/`](LeetCode-Solution-Well-Formed) | 1387 | 10.09 MB | 按专题组织的规范 Java 题解教程（补充来源） |

> commit SHA、拷贝范围、图片改写与已知问题详见 [`SOURCES.md`](SOURCES.md)。

---

## 三、推荐阅读与刷题顺序

**阶段 0 · 打基础（1~2 周）**
1. [`hello-algo/docs/index.md`](hello-algo/docs/index.md)：从「复杂度分析」→「数组与链表」→「栈与队列」→「哈希表」→「树」→「堆」→「图」→「排序与搜索」，每章配合 [`codes/java/`](hello-algo/codes/java) 动手敲。
2. 配合 [`algo-wangzheng/notes/`](algo-wangzheng/notes) 与 [`algo-wangzheng/README.md`](algo-wangzheng/README.md) 的 50 题清单巩固基础数据结构实现；排序/二分可参考 [`doocs-leetcode/basic/summary.md`](doocs-leetcode/basic/summary.md)。

**阶段 1 · 分专题刷题（4~8 周）**
1. 以 [`leetcode-master/README.md`](leetcode-master/README.md)（代码随想录）为主线，按官方顺序推进：数组 → 链表 → 哈希表 → 字符串 → 双指针 → 栈与队列 → 二叉树 → 回溯 → 贪心 → 动态规划 → 单调栈 → 图论。
2. 每刷一个专题，对照 [`fucking-algorithm/README.md`](fucking-algorithm/README.md) 的「算法思维系列」「动态规划系列」「数据结构系列」理解套路框架。
3. 写代码时参考 [`LeetCode-Solution-Well-Formed/`](LeetCode-Solution-Well-Formed/README.md) 对应专题（二分 `02-Binary-Search`、滑动窗口 `06-1-Sliding-Window`、双指针 `06-two-pointers`、链表 `07-Linked-List`、堆 `09-Priority-Queue(Heap)`、并查集 `10-Union-Find`、二叉树 `11-Binary-Tree`、回溯 `12-Backtracking-And-DFS`、DP `13/14-Dynamic-Programming`、贪心 `15-Greedy-Algorithm`、图 `20-graph`、Trie `23-trie`、字符串 `28-string` 等），学习规范写法与多解法对比。

**阶段 2 · 面试冲刺（2~4 周）**
1. 先按目标公司/岗位查 [`LeetcodeTop/README.md`](LeetcodeTop/README.md) 的高频题清单（如 [`bytedance/algorithm.md`](LeetcodeTop/bytedance/algorithm.md)、[`alibaba/algorithm.md`](LeetcodeTop/alibaba/algorithm.md)、[`tencent/algorithm.md`](LeetcodeTop/tencent/algorithm.md)），按频度从高到低二刷。
2. 用 [`fucking-algorithm/高频面试系列/README.md`](fucking-algorithm/高频面试系列/README.md) 补面试高频套路（区间、链表、滑动窗口、括号、区间交集等）。
3. 需要查冷门/进阶算法（数论、字符串算法、图论高级结构、计算几何、多项式等）时，查 [`OI-wiki/docs/`](OI-wiki/docs)。

**阶段 3 · 深入与扩展（按需）**
- 算法竞赛向：系统通读 [`OI-wiki/docs/`](OI-wiki/docs) 中 `basic/`、`ds/`、`dp/`、`graph/`、`string/`、`math/`。
- 工程实现向：按包查阅 [`TheAlgorithms-Java/DIRECTORY.md`](TheAlgorithms-Java/DIRECTORY.md)（排序 `sorts`、查找 `searches`、数据结构 `datastructures`、动态规划 `dynamicprogramming`、图 `graph`、数学 `maths`、字符串 `strings` 等）。
- 题目扩展：[`doocs-leetcode/`](doocs-leetcode) 的题单索引（《程序员面试金典》`lcci/`、《剑指 Offer》`lcof/`、`lcof2/`、力扣杯 `lcp/` 等）。

---

## 四、统计与说明

- 来源数 9；文件总数 3429（Markdown 1091 篇、Java 源码 2327 个、LICENSE/版权文本 11 个，其中 `licenses/` 目录 7 个文件）；总计约 33 MB，满足 ≤ 40 MB，文件数 ≤ 4000。
- 单个文件超 2 MB 的仅 1 个：`fucking-algorithm/多语言解法代码/solution_code.md`（1.91 MB，原仓库自带的多语言解法汇总）。
- `doocs/leetcode` 因体量过大（37,781 文件 / 8,560 个 md）未整仓镜像，仅保留基础算法教程与题单索引，完整内容见其仓库链接。
- 图片均未落库，统一的 raw 图片链接格式：`https://raw.githubusercontent.com/<owner>/<repo>/<commit>/<路径>`。
- 部分原仓库已失效的图片相对链接保持原样，清单见 [`SOURCES.md`](SOURCES.md) 第三节。
- 未声明许可证的来源（#1、#2、#6）仅供个人学习参考，版权归原作者；各来源许可证文本见 [`licenses/`](licenses/)。
