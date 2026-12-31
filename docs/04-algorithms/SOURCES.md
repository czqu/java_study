# 04-algorithms 来源清单（SOURCES）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


本目录收集的是**文字资料**（Markdown 笔记 / 文档 + Java 源码文本），不含任何图片、视频、动画、PDF 等二进制文件；
Markdown 中的图片链接已统一改写为指向原仓库固定 commit 的 `raw.githubusercontent.com` 链接，可在线查看但不落库。

- 收集日期：2026-12-31（第一批 9 个来源）；**第二批补充：2027-01-01（新增 5 个来源）**
- 来源总数：**14**（第一批 9 个〔任务指定 8 个 + 1 个 WebSearch 补充〕+ 第二批 5 个）
- 合计：**7251 个文件**（Markdown 2497 个〔含各来源 README/说明与本目录导航〕、Java 源码 4738 个、LICENSE/版权文本 16 个），约 **56 MB**（`du -sh`，净大小约 30.1 MB）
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
| 10 | greyireland/algorithm-pattern | https://github.com/greyireland/algorithm-pattern | master | `6c5cb6d4414098a71e2d44d4ab8d6c807f17e995` | MIT | 全仓 `*.md`（`basic_algorithm/`、`advanced_algorithm/`、`data_structure/`、`introduction/`、`practice_algorithm/`、`en/`、根 `README.md`/`README_zh.md`/`SUMMARY.md`/`TODO.md`） | 35（35 md） | 0.26 MB | **第二批**：算法模板（中文 + 英文 `en/`） |
| 11 | halfrost/LeetCode-Go | https://github.com/halfrost/LeetCode-Go | master | `1dde49c8ab37a08f21a4fb249d7bd90af4a9c58e` | MIT | `leetcode/**/README.md`（788 篇题解）、`note/*.md`（2 篇）、根 `README.md`/`README_zh.md`、`LICENSE` | 792（791 md + LICENSE） | 2.18 MB | **第二批**：LeetCode 题解（文字部分）；未收 `website/`、`PDF v1.7.97.md`、Go 源码 |
| 12 | azl397985856/leetcode | https://github.com/azl397985856/leetcode | master | `0edf7df7812b2c1b7935ff8155b834e31fb038ee` | CC BY-SA 4.0 | 全仓 `*.md`（`thinkings/`、`problems/`、`collections/`、`selected/`、`templates/`、`daily/`、`91/`、`backlog/` 与根 `README.md`/`SUMMARY.md`/`introduction.md` 等） | 541（541 md） | 3.44 MB | **第二批**：力扣加加套路总结与题解；英文 `.en.md` 一并保留；已删 1 个上游 0 字节文件 |
| 13 | fishercoder1534/Leetcode | https://github.com/fishercoder1534/Leetcode | master | `58636c06ba8becef146b9fb42adbce7f2116e67d` | Apache-2.0（`LICENSE.md`） | `src/main/java/**/*.java`（1952 个）、`paginated_contents/**/*.md`（8 个索引）、`data_structures_n_algos_summary/*.md`（27 个模板总结）、根 `README.md`、`LICENSE.md` | 1989（1952 java + 37 md） | 3.98 MB | **第二批**：未收 `src/test/java/`（1274 个测试文件） |
| 14 | gouthampradhan/leetcode | https://github.com/gouthampradhan/leetcode | master | `d10c6bca478a38ac71ed32ee73e62fa5bafd64db` | 未声明（见 `licenses/gouthampradhan__leetcode-LICENSE-NOTE.txt`） | `src/main/java/**/*.java`（459 个）、根 `README.md` | 460（459 java + 1 md） | 1.03 MB | **第二批**：按算法类别组织的 Java 题解 |

> 许可证文本见 `licenses/` 目录：
> `TheAlgorithms__Java-LICENSE`、`krahets__hello-algo-LICENSE`、`wangzheng0822__algo-LICENSE`、`doocs__leetcode-LICENSE`、`liweiwei1419__LeetCode-Solution-Well-Formed-LICENSE`、`OI-wiki__OI-wiki-COPYRIGHT.txt`（README 版权声明摘录）、`_NO-LICENSE-NOTES.md`（未声明许可证的来源说明）；
> 第二批新增：`greyireland__algorithm-pattern-LICENSE`、`halfrost__LeetCode-Go-LICENSE`、`azl397985856__leetcode-LICENSE`、`fishercoder1534__Leetcode-LICENSE`、`gouthampradhan__leetcode-LICENSE-NOTE.txt`。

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
| `algorithm-pattern/` | #10 | 35 | 0.26 MB | `basic_algorithm/`（二分/排序/DP）、`advanced_algorithm/`（回溯/递归/滑动窗口/二叉搜索树）、`data_structure/`（二叉树/链表/栈队列/位运算）、`introduction/`、`practice_algorithm/`（B+ 树/跳表/数据索引）、`en/` 英文版、根 `README.md`/`README_zh.md`/`SUMMARY.md`/`TODO.md` |
| `LeetCode-Go/` | #11 | 792 | 2.18 MB | `leetcode/` 下 788 个题号目录各 1 篇 `README.md`（0001~2xxx 按题号排列）、`note/` 2 篇、根 `README.md`/`README_zh.md`（总目录索引）、`LICENSE` |
| `azl-leetcode/` | #12 | 541 | 3.44 MB | `thinkings/` 61、`problems/` 399、`daily/` 46、`selected/` 13、`collections/` 4、`templates/` 2、`91/` 4、`backlog/` 1，根目录 `README.md`/`README.en.md`/`SUMMARY.md`/`introduction.md`/`epilogue.md` 等 11 篇 |
| `fishercoder/` | #13 | 1989 | 3.98 MB | `src/main/java/com/fishercoder/solutions/` 下 1952 个 `.java`（firstthousand~fifththousand 等分段）、`paginated_contents/` 8 篇题号索引、`data_structures_n_algos_summary/` 27 篇模板总结、`README.md`、`LICENSE.md` |
| `gouthampradhan-leetcode/` | #14 | 460 | 1.03 MB | `src/main/java/` 下 26 个算法类别目录（array/dynamic_programming/tree/string/backtracking/greedy/hashing/binary_search/two_pointers 等）共 459 个 `.java`，根 `README.md` 为分类索引 |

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

---

## 四、第二批补充来源（2027-01-01）

第二批新增 5 个来源（#10~#14），共 3817 个文件（md 1405、java 2411、LICENSE 1），约 10.9 MB（净大小）；与第一批合并后全目录 14 个来源、7251 个文件、约 56 MB（`du -sh`）。

### 1. 新增来源处理说明

- **greyireland/algorithm-pattern（#10，MIT）**：全仓 `*.md`（35 篇），含中文与 `en/` 英文翻译版；图片原本即指向 `cdn.jsdelivr.net/gh/greyireland/algorithm-pattern@master/images/...` 外链，无需改写。未收 `images/`、代码片段与站点配置。
- **halfrost/LeetCode-Go（#11，MIT）**：只收文字部分 —— `leetcode/**/README.md`（788 篇题解）、`note/*.md`（2 篇）、根 `README.md`/`README_zh.md`（总目录/题号索引）、`LICENSE`。**未收**：`website/`（Hugo 站点与 1738 篇重复页面，约 5.2 MB）、`PDF v1.7.97.md`（2.5 MB，超过 2 MB 单文件上限）、Go 源码（`leetcode/**/*.go`、`structures/`、`template/`、`topic/`）、`ctl/` 脚本、图片与覆盖统计文件。`README_zh.md` 中 `topic/*.png`、`website/static/*.png` 等图片经脚本改写为固定 commit 的 raw 链接。
- **azl397985856/leetcode（#12，CC BY-SA 4.0）**：全仓 `*.md`（541 篇，含 `.en.md` 英文版）；未收 `.github/`、图片 `assets/` 与其他非 md 文件。已删除 1 个上游 0 字节文件 `problems/206.reverse-linked-list.en.md`（`collections/easy.en.md` 中指向它的一处链接因此失效）。
- **fishercoder1534/Leetcode（#13，Apache-2.0）**：原仓 3226 个 `.java`（含 1274 个测试）超过 3000 文件上限，只收 `src/main/java/**/*.java`（1952 个题解）+ `paginated_contents/**/*.md`（8 篇题号索引）+ `data_structures_n_algos_summary/*.md`（27 篇模板总结）+ 根 `README.md`/`LICENSE.md`；**未收** `src/test/java/`、`ai_assisted_coding_interview/`、Gradle 构建文件与 `.github/`。
- **gouthampradhan/leetcode（#14，未声明许可证）**：`src/main/java/**/*.java`（459 个）+ 根 `README.md`；图片为 `placehold.it` 外链，无需改写。原仓库无 LICENSE 文件，已写 `licenses/gouthampradhan__leetcode-LICENSE-NOTE.txt` 说明「未声明许可证，仅供个人学习参考，版权归原作者」。

### 2. 图片改写与目录清理（第二批）

- 使用 `/tmp/collect/tools.py rewrite-images` 处理第二批 5 个来源：`LeetCode-Go` 改写 2 个文件、`azl-leetcode` 改写 1 个文件（`backlog/精彩预告.md`），`algorithm-pattern`、`fishercoder`、`gouthampradhan-leetcode` 无相对图片需要改写（扫描 35/792/544/37/1 篇）。
- 抽检改写链接：`LeetCode-Go/README_zh.md` 的 `raw.githubusercontent.com/halfrost/LeetCode-Go/1dde49c8.../website/static/logo.png` 返回 HTTP 200。**`azl-leetcode/backlog/精彩预告.md` 中 4 处 `backlog/assets/problems/*.png` 改写后返回 404**——是原仓库 `backlog/assets/` 目录已不存在（上游自身失效），非改写错误。
- `azl-leetcode/thinkings/run-length-encode-and-huffman-encode.en.md` 中一行 `![Huffman-tree](. . /assets/thinkings/huffman-tree. webp)` 为上游原文即损坏的路径（带空格且拆散），保持原样未处理。
- 已删除 rsync 带出的空 `.git/`、`.github/` 目录骨架（`algorithm-pattern/.git`、`azl-leetcode/.git`、`azl-leetcode/.github`）；目录内无 0 字节文件（第二批额外删除 azl 1 个）、无 >2 MB 文件（`LeetCode-Go/PDF v1.7.97.md` 2.5 MB 未收录）、无禁用扩展名文件。

### 3. 第二批未收录说明

- 第二批 5 个候选仓库（`greyireland/algorithm-pattern`、`halfrost/LeetCode-Go`、`azl397985856/leetcode`、`fishercoder1534/Leetcode`、`gouthampradhan/leetcode`）均经 `git ls-remote` 验证存在并已收录，**无整仓放弃的候选**（`gouthampradhan/leetcode` 为可选项，因体量小且为纯 Java 题解，已收录）。
- 部分内容未收：`halfrost/LeetCode-Go` 的 `website/`（Hugo 站点重复页面）与 `PDF v1.7.97.md`（2.5 MB）因体积/重复原因未收；`fishercoder1534/Leetcode` 的 `src/test/java/`（1274 个测试文件）因文件数上限未收；`azl397985856/leetcode` 的图片资源与 `.github/` 未收。
