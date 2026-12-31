# 来源清单（DevOps 实践与 Java 实战项目）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


> 采集日期：第一批 2026-12-31；第二批补充 2027-01-01
> 采集范围：仅文字资料（`.md`，少量 `.txt` 示例清单）。图片未下载，Markdown 中的相对图片链接已改写为指向原仓库固定 commit 的
> `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 链接。
> 所有仓库均以 `git clone --depth 1 --filter=blob:none --sparse` 克隆默认分支后按扩展名筛选检出。

## 已收录来源（第一批，2026-12-31）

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

## 第二批补充来源（2027-01-01）

> 第二批新增 9 个来源（1 个 Kubernetes 官方中文文档 + 6 个 Java 企业级项目 + 2 个 Java 实战教程仓库）。
> 仍只收文字资料：项目仓库只取 README 与文档类 Markdown，源码/前端资源/图片/PDF 等一律不收；图片按第 6 条同样改写为固定 commit 的 raw 链接。

| 仓库 | 链接 | commit SHA | License | 拷贝范围（保留原相对路径） | 文件数 | 大小 | 备注 |
| ---- | ---- | ---------- | ------- | -------------------------- | ------ | ---- | ---- |
| kubernetes/website | https://github.com/kubernetes/website | `7e299f07554187bc46c7d46b854190d8d90c74e8` | CC BY 4.0（`LICENSE`，Attribution 4.0 International） | `content/zh-cn/docs/` 下 `_index.md` 与 `concepts/`（189）、`tasks/`（223）、`tutorials/`（45）、`setup/`（22）、`reference/kubectl/`（120）、`reference/access-authn-authz/`（20）的 Markdown；输出时去掉 `content/zh-cn/docs/` 前缀（与官网 URL 路径一致） | 620 | 10.9M | Kubernetes 官方中文文档精选。未收英文与其他语言、站点源码/模板/脚本、`reference/kubernetes-api` 等自动生成 API 参考、图片；站点绝对路径图片已映射为仓库内真实路径的 raw 链接（详见下"其他说明"） |
| YunaiV/ruoyi-vue-pro | https://github.com/YunaiV/ruoyi-vue-pro | `9a1afe74880f51ca84771b4b04f7f6ca660b76b4` | MIT（`LICENSE`） | 根 `README.md`、`script/` 下 7 篇（docker-compose、seata、sentinel、sharding、livekit-poc 等）、`sql/` 下 3 篇（db2、dm、tools）、`yudao-ui/` 下 5 篇前端模块 README | 16 | 120K | 芋道企业级项目（单体版）文档；不含源码/前端资源；`yudao-framework/`、`yudao-module-*/` 下《芋道 Spring Boot xxx 入门》.md 仅为一行外部文章跳转链接（约 50 字节，无正文），未收录 |
| YunaiV/yudao-cloud | https://github.com/YunaiV/yudao-cloud | `7755861b633ab63d47eebd68a2c360289e2b1ce0` | MIT（`LICENSE`） | 根 `README.md`、`script/` 下 7 篇、`sql/` 下 3 篇、`yudao-ui/` 下 5 篇 | 16 | 132K | 芋道微服务版文档；同上跳过跳转桩文件；`yudao-module-iot/.../src/test/**` 下 4 个协议报文样例 Markdown 属测试夹具，未收录 |
| jeecgboot/JeecgBoot | https://github.com/jeecgboot/JeecgBoot | `909c80430912d03b9ebd090b64919a3e187cf183` | Apache-2.0（`LICENSE`） | 根 `README.md`、`README-AI.md`、`README.en-US.md`、`README.ja-JP.md`；`jeecg-boot/README.md`、`jeecg-boot/db/版本升级说明.md`、`jeecg-boot/db/其他数据库脚本/其他数据库转换方法.md`；`jeecg-module-system/jeecg-system-start/README.md`；`jeecg-server-cloud/` 下网关、Nacos、demo/system 云启动、monitor、sentinel、xxljob、ShardingSphere 说明 8 篇；`jeecgboot-vue3/` 下 `README.md`、`PWA-README.md`、`electron.md` | 19 | 162K | 低代码平台核心文档；未收 `CLAUDE.md`/`AGENTS.md`、issue 模板、CKEditor 内置 readme、flyway 迁移脚本说明、图表/表单组件 README、`tests/server/README.md` |
| pig-mesh/pig | https://github.com/pig-mesh/pig | `05dae6b43e9f48382fc2898a46eaa3e7143647b4` | Apache-2.0（`LICENSE`） | 根 `README.md` | 1 | 5.2K | Spring Cloud 微服务平台；仓库中除 README 外仅有 `SECURITY.md`、`AGENTS.md`、`.gogs` issue 模板，非文档未收 |
| elunez/eladmin | https://github.com/elunez/eladmin | `61727252970ec18de32e42579abba85bc4db5eee` | Apache-2.0（`LICENSE`） | 根 `README.md`/`README.en.md`、`eladmin/README.md`/`README.en.md`、`eladmin-web/README.md`/`README.en.md` | 6 | 36K | 前后端分离后台管理；`SECURITY.md` 未收 |
| halo-dev/halo | https://github.com/halo-dev/halo | `ee52cd97d6c9ed4f012c2e9d6300acb32dcd84c3` | GPL-3.0（`LICENSE`） | 根 `README.md`、`CONTRIBUTING.md`、`docs/` 全部 18 篇（认证、备份恢复、缓存、全文搜索、通知、插件事件/CSS 层/WebSocket、扩展点、索引、开发者指南）、`ui/docs/` 19 篇（扩展点、组件、设计令牌、路由生成等）、`ui/packages/*/README.md` 7 篇、`ui/packages/editor/docs/` 2 篇 | 48 | 307K | 开源博客/建站系统开发者文档（`docs/` 为中文，`ui/` 下多为英文）；未收 `openspec/` 变更规格流水、`.claude/`、`.codex/`、`.github/` 的 AI Agent 配置与各级 `AGENTS.md`/`CLAUDE.md`、`SECURITY.md`、`CODE_OF_CONDUCT.md`。**GPL-3.0，注意开源义务** |
| qiurunze123/miaosha | https://github.com/qiurunze123/miaosha | `e58017658e549b63fc4db2160d2325ccd7f8435b` | 未声明（无 LICENSE 文件，见 `licenses/qiurunze123__miaosha-LICENSE-NOTE.txt`） | 根 `README.md`、`CHANGELOG.md`、`docs/` 23 篇（Redis/Lua、MySQL 主从与 MVCC、Netty、Dubbo/ZK、分布式事务、JVM、Tomcat、Nginx、Maven、JMeter、Linux、秒杀方案等）、`miaosha-order/README.md` | 26 | 140K | 《互联网 Java 秒杀系统设计与架构》实战笔记；根 `old.md` 与 `docs/old.md` 重复仅留后者；第三方 JS 插件与 `src/main/java` 下 README 未收 |
| xkcoding/spring-boot-demo | https://github.com/xkcoding/spring-boot-demo | `87a142f9604c1a5365b4d24d22c2c11c26a9d5ab` | MIT（`LICENSE`） | 根 `README.md`/`README.en.md`/`TODO.md`/`TODO.en.md` + 全部 `demo-*/README.md`（含 `demo-admin`、`demo-dubbo` 子模块） | 65 | 554K | 高星 Spring Boot 集成案例合集，每个 `demo-*` 的 README 即教程；原仓库 `demo-mq-rocketmq/README.md`、`demo-pay/README.md` 为 0 字节空文件未收（根 README 中标注"待完成"）；`jd.md` 为招聘信息未收 |
| **第二批合计** | | | | | **817** | **约 12.4M** | 第二批 9 个来源 |

### 全目录合计（第一 + 第二批，2026-12-31 / 2027-01-01 实测）

- 来源仓库：**21** 个（第一批 12 + 第二批 9）
- 来源文档 Markdown：**1908** 篇（第一批实测 1091 + 第二批 817）；另本目录导航 `README.md`、`SOURCES.md` 2 篇，Markdown 共 **1910** 篇
- 其他文字文件：`.txt` 14 个（7 个示例清单 + 7 份 `licenses/*-LICENSE-NOTE.txt`）
- `licenses/`：21 份（14 份 `LICENSE` 原文 + 7 份许可声明 NOTE）
- 目录总文件数：**1938**，总大小：**19.85MB**（`du` 约 27MB）
- 上限核对：文件数 ≤ 9000、体积 ≤ 60MB，均满足；无 0 字节文件、无 >2MB 文件、无禁用扩展名、无残留 `.git`

> 注：第一批来源的表格统计为采集当时记录（合计 1099 / 约 12M），本次实地复核为 1091 篇来源 Markdown，差异 1 篇以内属早前统计口径，实际文件均已保留、未做删改。

## 未收录 / 剔除说明

- `newbee-ltd/newbee-mall` 的 `src/main/resources/static/admin/dist/js/plugins/chartjs2/docs/general/device-pixel-ratio.md`：第三方前端插件自带的 vendor 文档，与主题无关，未收录。
- `dyc87112/SpringBoot-Learning` 的 `2.x/chapter2-5/src/docs/asciidoc|markdown/generated*`：构建插件自动生成的 Swagger API 文档，未收录。
- 原仓库中存在 5 个 0 字节占位 Markdown（`feiskyer/kubernetes-handbook` 的 `network/canal|kope|nuage/index.md`；`chengxy-nds/Springboot-Notebook` 的 `springboot-work-flowable/README.md`、`springboot-banner/README.md`），无内容，未收录。
- 所有仓库的源码（`.java`/`.xml`/`.sql`/`.js` 等）、图片、SQL 脚本、`pom.xml` 等未收录。
- 未发现需要放弃的候选；原任务列出的 A 组候选均已收录，另补充 `wsargent/docker-cheat-sheet`（Docker 速查）作为可选来源。
- **第二批**：`kubernetes/website` 未收英文及其他语言文档、站点源码（layouts/shortcodes/config/脚本）与图片；`content/zh-cn/docs/reference/kubernetes-api/`（143 篇自动生成的 API 参考）、`reference/command-line-tools-reference/`（492 篇 kubeadm/kubelet 命令行参考）、`reference/glossary/`（163 篇术语表）因体量/生成性质未收，以控制该来源 ≤ 18MB 并聚焦核心（concepts/tasks/tutorials/setup + kubectl/鉴权参考）。
- **第二批**：`YunaiV/ruoyi-vue-pro`、`YunaiV/yudao-cloud` 中《芋道 Spring Boot xxx 入门》.md（共 44 个，含各模块重复副本）经检查均为一行的外部文章跳转链接（47~60 字节、无正文），未收录；`yudao-cloud` 的 `yudao-module-iot` 测试协议样例 Markdown 属测试夹具，未收录。
- **第二批**：`jeecgboot/JeecgBoot` 未收 `CLAUDE.md`、`AGENTS.md`、`.github` issue 模板、`SECURITY.md`、CKEditor 内置 readme、flyway 迁移脚本说明、`jeecgboot-vue3` 组件/表单/测试 README，避免模块 README 噪音。
- **第二批**：`halo-dev/halo` 未收 `openspec/`（110+ 篇规格与归档流水）、`.claude/`、`.codex/`、`.github/` 下的 AI Agent 技能/提示词、各级 `AGENTS.md`/`CLAUDE.md`、`SECURITY.md`、`CODE_OF_CONDUCT.md`。
- **第二批**：`qiurunze123/miaosha` 根 `old.md` 与 `docs/old.md` 内容重复，只保留 `docs/old.md`；未收 `js/plugins` 下第三方插件 README 与 `miaosha-v1`、`miaosha-v2` 源码目录内 README。
- **第二批**：`xkcoding/spring-boot-demo` 的 `demo-mq-rocketmq/README.md`、`demo-pay/README.md` 为 0 字节空文件，未收录；`jd.md` 为招聘信息未收录；`demo-tio`、`demo-oauth` 的 README 仅有一行标题（原仓库如此，非空文件），保留。
- **第二批**：`pig-mesh/pig`、`elunez/eladmin` 除 README 外仅有 `SECURITY.md`、`AGENTS.md`、issue 模板等，未收录。

## 其他说明

- 全目录图片链接已改写为固定 commit 的 raw 地址，并校验了其中指向本来源仓库的 raw 链接：`docker_practice`、`kubernetes-handbook-rootsongjc`、`mall`、`mall-swarm`、`litemall`、`Springboot-Notebook`、`docker-cheat-sheet`、`spring-boot-examples`、`SpringBoot-Learning` 全部命中；`feiskyer/kubernetes-handbook` 有 12 处、`mall-learning` 有 1 处（`docs/reference/linux_command.md` 末尾一处）因**上游文档本身**写的是旧路径（如图片已迁移到 `.gitbook/assets/`）而无法命中，改写后的路径与原相对路径一致，属上游既有问题。
- **第二批 · 站点绝对路径图片改写（`kubernetes/website`）**：官方文档写的是站点路径而非仓库相对路径，已按仓库真实布局映射为 `https://raw.githubusercontent.com/kubernetes/website/7e299f07554187bc46c7d46b854190d8d90c74e8/<真实路径>`：
  - `/zh-cn/...` → `content/zh-cn/...`（如 `/zh-cn/docs/images/ingress.svg` → `content/zh-cn/docs/images/ingress.svg`）；
  - `/images/...`、`/docs/...` → 依次尝试 `static/...` → `content/zh-cn/...` → `content/en/...`（如 `/images/docs/pod.svg` → `static/images/docs/pod.svg`；`/docs/images/kubernetes-cluster-network.svg` → `content/zh-cn/docs/images/kubernetes-cluster-network.svg`；`/docs/concepts/extend-kubernetes/extension-points.png` → `content/en/docs/concepts/extend-kubernetes/extension-points.png`；`/docs/tutorials/kubernetes-basics/public/images/module_01.svg` → `content/en/docs/tutorials/kubernetes-basics/public/images/module_01.svg`）。
  - 覆盖 Markdown 图片 `![]()`、HTML `<img src>` 以及 Hugo 短代码 `{{< figure src="..." >}}`、`image="..."`（`tutorials/kubernetes-basics/` 等）；共 20 个去重后的图片路径全部命中，无残留 `](/...)` 站点路径（正文中的 `/docs/...` **页面链接**保留原样，因为它们指向官网页面）。
  - 抽检 5 条改写结果（`static/images/docs/pod.svg`、`content/zh-cn/docs/images/ingress.svg`、`content/en/docs/tutorials/kubernetes-basics/public/images/module_01.svg`、`static/images/docs/components-of-kubernetes.svg`、`content/en/docs/concepts/extend-kubernetes/extension-points.png`）HTTP 状态均为 200。
- **第二批 · `.image` 绝对路径改写（`ruoyi-vue-pro`、`yudao-cloud`）**：根 README 中图片/链接写作 `/.image/...`，对应仓库根目录 `.image/`，已逐条核对仓库路径存在后改写为对应 commit 的 raw 链接（含表格内“图片链接 + 外层跳转链接”的嵌套写法），无未命中项。
- **第二批 · 图片改写**：`miaosha` 正文图片本身即外链（`raw.githubusercontent.com/qiurunze123/imageall`）与少量占位文本，保持原样；其余来源使用统一脚本改写相对/HTML 图片链接。

## 许可与使用提示

- `licenses/` 下按 `owner__repo-LICENSE` 命名保存原仓库 LICENSE 文本；原仓库未提供 LICENSE 文件的，以 `owner__repo-LICENSE-NOTE.txt` 记录 README 中的许可声明或无许可声明的情况。
- 无许可证或明确声明未开源的仓库，仅作个人学习参考，版权归原作者；如需商用请遵循各仓库许可证（部分为 CC BY-NC-SA 4.0，禁止商业使用）。
- 第二批许可证明细：`kubernetes/website` = **CC BY 4.0**（署名即可，含商用）；`YunaiV/ruoyi-vue-pro`、`YunaiV/yudao-cloud`、`xkcoding/spring-boot-demo` = **MIT**；`jeecgboot/JeecgBoot`、`pig-mesh/pig`、`elunez/eladmin` = **Apache-2.0**；`halo-dev/halo` = **GPL-3.0**（衍生分发需遵守 GPL 开源义务）；`qiurunze123/miaosha` = 未声明许可证（见 `licenses/qiurunze123__miaosha-LICENSE-NOTE.txt`）。
