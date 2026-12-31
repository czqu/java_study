# 来源清单（DevOps 实践与 Java 实战项目）

> 采集日期：2026-12-31
> 采集范围：仅文字资料（`.md`，少量 `.txt` 示例清单）。图片未下载，Markdown 中的相对图片链接已改写为指向原仓库固定 commit 的
> `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 链接。
> 所有仓库均以 `git clone --depth 1 --filter=blob:none --sparse` 克隆默认分支后按扩展名筛选检出。

## 已收录来源

| 仓库 | 链接 | commit SHA | License | 拷贝范围（保留原相对路径） | 文件数 | 大小 | 备注 |
| ---- | ---- | ---------- | ------- | -------------------------- | ------ | ---- | ---- |
| yeasy/docker_practice | https://github.com/yeasy/docker_practice | `f3c640e77949023d80cd9dcdb82ec499829acfd0` | CC BY-NC-SA 4.0（README 声明，无独立 LICENSE 文件，见 `licenses/yeasy__docker_practice-LICENSE-NOTE.txt`） | 全仓文字文件（根目录 README/SUMMARY/LANGS/CHANGELOG/CONTRIBUTING、01~21 章中文正文、appendix/、examples/、tools/、`en/` 英文版），排除 `.github/` | 401 | 2.7M | 中文全书 + 完整英文版（英文版位于 `en/`） |
| wsargent/docker-cheat-sheet | https://github.com/wsargent/docker-cheat-sheet | `5b1b6d7738d7abf44bdc04eb8c4635359f2f909d` | CC BY 4.0（`LICENSE`） | 根 `README.md`（英文）与 `zh-cn/`、`es-es/`、`pt-br/`、`ru/` 下 `README.md`，排除 `images/` | 5 | 252K | Docker 命令速查，中文译文在 `zh-cn/README.md` |
| feiskyer/kubernetes-handbook | https://github.com/feiskyer/kubernetes-handbook | `fb0f78606726e1d06083f0c866d930e5078c82ca` | CC BY-NC-SA 4.0（`LICENSE`，短声明文本） | 全仓 Markdown（README/SUMMARY/CHANGELOG/CODE_OF_CONDUCT/CONTRIBUTING、introduction/ concepts/ setup/ extension/ network/ plugins/ addons/ manifests/ apps/ practice/ troubleshooting/ appendix/ examples/ en/ 等）及 7 个 `.txt` 示例清单；3 个 0 字节占位 index.md 未收录 | 238 | 2.2M | 《Kubernetes 指南》经典版 |
| rootsongjc/kubernetes-handbook | https://github.com/rootsongjc/kubernetes-handbook | `de5d27d9ea7562a1c0181258a5aef559e94857ce` | CC BY-NC-SA 4.0（README 声明，无 LICENSE 文件，见 `licenses/rootsongjc__kubernetes-handbook-LICENSE-NOTE.txt`） | 全仓 Markdown（`README.md`、`_index.md`、`summary.md` 及 access/ ai-native/ architecture/ auth/ cloud-native/ cluster/ controllers/ develop/ devops/ edge-computing/ extend/ interfaces/ multi-cluster/ networking/ observability/ operation/ pod/ scheduling/ security/ serverless/ service-discovery/ service-mesh/ storage/ 等目录） | 234 | 3.4M | 《Kubernetes 手册》更新版；与 feiskyer 版内容定位不同，均已保留 |
| macrozheng/mall-learning | https://github.com/macrozheng/mall-learning | `cd02c000e57c693e49f1f72986dbfa6e4c952e09` | 未声明（无 LICENSE 文件，见 `licenses/macrozheng__mall-learning-LICENSE-NOTE.txt`） | 根 `README.md` + `docs/` 全部（README/_coverpage/_navbar/_sidebar 及 architect/ cloud/ database/ deploy/ foreword/ mine/ reference/ technology/） | 145 | 1.9M | mall 项目官方学习教程，涵盖架构、数据库、技术栈、部署与中间件实操 |
| macrozheng/mall | https://github.com/macrozheng/mall | `dcaa93b3150352e5044708d7211b5bed0af4509f` | Apache-2.0（`LICENSE`） | 根 `README.md` + `document/` 下全部 Markdown（reference/ 8 篇） | 9 | 76K | 仅文档，不含源码 |
| macrozheng/mall-swarm | https://github.com/macrozheng/mall-swarm | `04c442fe318356bae4445a109dde7af297ce1e84` | Apache-2.0（`LICENSE`） | 根 `README.md` + `document/` 下全部 Markdown（3 篇） | 4 | 52K | 仅文档，不含源码 |
| linlinjava/litemall | https://github.com/linlinjava/litemall | `a1ef964a718b7277925b19ea26afe78ea3a1d325` | MIT（`LICENSE`） | `README.md`/`CHANGELOG.md`/`CONTRIBUTE.md`/`SECURITY.md`，`doc/` 12 篇，`deploy/README.md`、`docker/README.md`、`litemall-db/sql/README.md` | 19 | 340K | 仅文档，不含源码 |
| newbee-ltd/newbee-mall | https://github.com/newbee-ltd/newbee-mall | `a069069b07027613bf0e7f571736be86f431faee` | GPL-3.0（`LICENSE`） | 根 `README.md` + `docs/`（API.md、DEVELOPMENT.md、FAQ.md）；已剔除第三方前端插件 `chartjs2` 下的 vendor Markdown | 4 | 116K | 仅文档，不含源码 |
| chengxy-nds/Springboot-Notebook | https://github.com/chengxy-nds/Springboot-Notebook | `c6dded9d533f5d1ba324c2f8d2aa7255c3bf97ad` | 未声明（无 LICENSE 文件，见 `licenses/chengxy-nds__Springboot-Notebook-LICENSE-NOTE.txt`） | 全仓 Markdown：根 `README.md`、`springboot101/`（各案例 README）、`shardingsphere101/`（各案例 README）、`springboot-demo/README.md`；2 个 0 字节占位 README 未收录 | 29 | 304K | 每个案例以 README 为教程正文 |
| ityouknow/spring-boot-examples | https://github.com/ityouknow/spring-boot-examples | `53c8c8d6d0b957e9d4ae02f99d5993d5e699d522` | MPL-2.0（README 徽章声明，无 LICENSE 文件，见 `licenses/ityouknow__spring-boot-examples-LICENSE-NOTE.txt`） | 根 `README.md` + `1.x/`、`2.x/` 下中文与英文 README | 5 | 52K | 示例说明文档，不含示例源码 |
| dyc87112/SpringBoot-Learning | https://github.com/dyc87112/SpringBoot-Learning | `4212d163da816c6fa5b28d59130318dac2379a73` | 未声明（无 LICENSE 文件，见 `licenses/dyc87112__SpringBoot-Learning-LICENSE-NOTE.txt`） | 根 `README.md`/`README_zh.md`、`1.x/README*.md`、`2.x/README.md`；已剔除 Swagger 自动生成的 asciidoc/markdown 产物 | 6 | 96K | 教程索引文档，不含源码 |
| **合计** | | | | | **1099**（另 `licenses/` 12 份、目录导航 `README.md`/`SOURCES.md` 2 个，目录共 1113 个文件） | **约 12M** | 来源文档中 Markdown 1092 个、`.txt` 7 个 |

## 未收录 / 剔除说明

- `newbee-ltd/newbee-mall` 的 `src/main/resources/static/admin/dist/js/plugins/chartjs2/docs/general/device-pixel-ratio.md`：第三方前端插件自带的 vendor 文档，与主题无关，未收录。
- `dyc87112/SpringBoot-Learning` 的 `2.x/chapter2-5/src/docs/asciidoc|markdown/generated*`：构建插件自动生成的 Swagger API 文档，未收录。
- 原仓库中存在 5 个 0 字节占位 Markdown（`feiskyer/kubernetes-handbook` 的 `network/canal|kope|nuage/index.md`；`chengxy-nds/Springboot-Notebook` 的 `springboot-work-flowable/README.md`、`springboot-banner/README.md`），无内容，未收录。
- 所有仓库的源码（`.java`/`.xml`/`.sql`/`.js` 等）、图片、SQL 脚本、`pom.xml` 等未收录。
- 未发现需要放弃的候选；原任务列出的 A 组候选均已收录，另补充 `wsargent/docker-cheat-sheet`（Docker 速查）作为可选来源。

## 其他说明

- 全目录图片链接已改写为固定 commit 的 raw 地址，并校验了其中指向本来源仓库的 raw 链接：`docker_practice`、`kubernetes-handbook-rootsongjc`、`mall`、`mall-swarm`、`litemall`、`Springboot-Notebook`、`docker-cheat-sheet`、`spring-boot-examples`、`SpringBoot-Learning` 全部命中；`feiskyer/kubernetes-handbook` 有 12 处、`mall-learning` 有 1 处（`docs/reference/linux_command.md` 末尾一处）因**上游文档本身**写的是旧路径（如图片已迁移到 `.gitbook/assets/`）而无法命中，改写后的路径与原相对路径一致，属上游既有问题。

## 许可与使用提示

- `licenses/` 下按 `owner__repo-LICENSE` 命名保存原仓库 LICENSE 文本；原仓库未提供 LICENSE 文件的，以 `owner__repo-LICENSE-NOTE.txt` 记录 README 中的许可声明或无许可声明的情况。
- 无许可证或明确声明未开源的仓库，仅作个人学习参考，版权归原作者；如需商用请遵循各仓库许可证（部分为 CC BY-NC-SA 4.0，禁止商业使用）。
