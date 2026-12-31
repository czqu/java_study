# 来源清单（Spring 生态与设计模式资料）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


> 采集日期：2026-12-31
> 采集范围：仅文字资料（`.md` / `.mdx` / `.adoc` / `.asciidoc`；`.mdx`、`.asciidoc` 为第二批补充来源中的纯文本文档格式）。图片、源码、构建脚本、二进制均未拷贝；Markdown 中的相对图片链接已改写为指向原仓库固定 commit 的
> `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 链接。
> 所有仓库均以 `git clone --depth 1 --filter=blob:none --sparse` 克隆默认分支后筛选文件，未使用 `api.github.com`。

## 已收录来源

| 仓库 | 链接 | 默认分支 | commit SHA | License | 拷贝范围（保留原相对路径） | 文件数 | 大小 |
| ---- | ---- | -------- | ---------- | ------- | -------------------------- | ------ | ---- |
| xuchengsheng/spring-reading | https://github.com/xuchengsheng/spring-reading | master | `9911cbb4df107d3a1d87214b137af9871e21525f` | MIT | 全部 `*.md`：根 `README.md`（含完整源码阅读目录）+ 15 个主题模块共 138 篇 `README.md` | 139 | 3.5M |
| wuyouzhuguli/SpringAll | https://github.com/wuyouzhuguli/SpringAll | master | `614d2578d9495acf53cc02f2dee9c6131cc5e51a` | MIT | 全部 `*.md`：根 `readme.md`（教程总目录）+ `62.Spring-Boot-Shiro-JWT/.../readme.md`（正文均在作者博客 mrbird.cc，仓库内无文章 md） | 2 | 36K |
| yudaocode/SpringBoot-Labs | https://github.com/yudaocode/SpringBoot-Labs | master | `6c12efaed06d12907a0f40dd2ad1f7020aec8798` | 未声明（无 LICENSE 文件） | 全部 `*.md`：根 `README.md` + `lab-*/`、`labx-*/` 下 106 篇《芋道 … 入门》教程；删除 1 个空文件 | 107 | 856K |
| forezp/SpringCloudLearning | https://github.com/forezp/SpringCloudLearning | master | `740106e00636df1b005fe13f66f1f9ecbafd8b1b` | 未声明（无 LICENSE 文件） | 仅根 `README.md`（《史上最简单的 SpringCloud 教程》总目录，正文在作者博客 fangzhipeng.com，仓库内为各章节示例源码） | 1 | 16K |
| xkcoding/spring-boot-demo | https://github.com/xkcoding/spring-boot-demo | master | `87a142f9604c1a5365b4d24d22c2c11c26a9d5ab` | MIT | 全部 `*.md`（共 66 篇）：根 `README.md`/`README.en.md`/`TODO.md`/`TODO.en.md` + 各 `demo-*/README.md`；未收 `.github/`、`.gitee/`、`jd.md`（招聘页），删除 2 个空 README | 66 | 972K |
| spring-projects/spring-framework | https://github.com/spring-projects/spring-framework | main | `afe05864294a9a6f85adf9c18fa7867fb1955163` | Apache-2.0 | `framework-docs/modules/ROOT/**` 下 470 个 Antora `.adoc`（core/data-access/web/testing/integration/languages 及 nav/partials）+ 根 `README.md`；未收 `assets/`（图片）、`examples/`、构建脚本及其他代码模块 | 471 | 4.3M |
| spring-projects/spring-boot | https://github.com/spring-projects/spring-boot | main | `f92bec5ab820fa1a8792bcae369f93748d67206e` | Apache-2.0 | `documentation/spring-boot-docs/**` 与 `documentation/spring-boot-actuator-docs/**` 下 191 个 `.adoc`（reference/how-to/tutorial/cli/build-tool-plugin/appendix/specification 与 Actuator REST API）；排除生成的 `ROOT/pages/redirect.adoc`（约 280KB 重定向索引） | 191 | 2.1M |
| spring-projects/spring-security | https://github.com/spring-projects/spring-security | main | `c09e55a6924e876aafd0c8802a9503da303f0fcb` | Apache-2.0 | `docs/modules/ROOT/**` 下 197 个 `.adoc`：servlet / reactive / features / migration / appendix 等 Antora 参考文档；未收 `assets/`（图片）与源码 | 197 | 2.9M |
| mybatis/mybatis-3 | https://github.com/mybatis/mybatis-3 | master | `b5f9844693e53d45f1add2e4be961acbca0d8458` | Apache-2.0 | `src/site/markdown/`（英文 8 篇：index/getting-started/configuration/dynamic-sql/sqlmap-xml/java-api/statement-builders/logging）、`src/site/zh_CN/markdown/`（3 篇）、`src/site/zh_TW/markdown/`（完整 8 篇）及根 `README.md`；未收 es/fr/ja/ko 等残缺译文与站点资源 | 20 | 624K |
| apache/shiro | https://github.com/apache/shiro | main | `cc8acc2408daa0b20886e135e110308648530f98` | Apache-2.0 | 仅根 `README.md`（项目简介 + 官网文档/教程链接；仓库内无完整参考文档，官方文档在 https://shiro.apache.org/reference.html） | 1 | 8.0K |
| alibaba/spring-cloud-alibaba | https://github.com/alibaba/spring-cloud-alibaba | 2025.1.x | `f244619792a44b2b3d562c903851e7ffbc79f998` | Apache-2.0 | 全部 `*.md`：`README.md`/`README-zh.md`/`Roadmap*.md`/`CODE_OF_CONDUCT.md` + `spring-cloud-alibaba-examples/` 各示例中英文 readme 与 integrated-example `docs/zh`、`docs/en` 部署文档；未收 `.github` 模板 | 26 | 388K |
| fuzhengwei/itstack-demo-design | https://github.com/fuzhengwei/itstack-demo-design | master | `5c0bc027014288c996d2c7115c89b959fcef692e` | Apache-2.0 | 仅根 `README.md`（《重学 Java 设计模式》目录、简介与外链；书籍正文 md 位于同作者 CodeGuide 仓库，见下一行） | 1 | 24K |
| fuzhengwei/CodeGuide（补充） | https://github.com/fuzhengwei/CodeGuide | master | `46c231fe181779e9404ca74abadeb2915544a657` | Apache-2.0 | 仅 `docs/md/develop/design-pattern/`：22 篇《重学 Java 设计模式》正文（工厂方法/抽象工厂/建造者/原型/单例/适配器/桥接/组合/装饰器/外观/享元/代理/责任链/命令/迭代器/中介者/备忘录/观察者/状态/策略/模板/访问者）+ 2 篇相关文章 | 24 | 520K |
| iluwatar/java-design-patterns | https://github.com/iluwatar/java-design-patterns | master | `4cabb204f240240bea319605a5ffa46ded728001` | MIT | 全部 `*.md`：根 `README.md` + 193 个模式目录的英文 `README.md` + `localization/` 下 22 种语言译文（含 `zh` 62 篇、`zh-TW` 5 篇）；不含任何 Java 源码 | 530 | 6.9M |
| Snailclimb/springboot-guide（补充） | https://github.com/Snailclimb/springboot-guide | master | `c9d3479f879a7ae26a3af03a7f3bb652f55a976c` | Apache-2.0 | 全部 `*.md`：`README.md`、`_coverpage.md`、`docs/` 下 start/basis/advanced/projects 与根级文章，共 30 篇（排除导航占位 `404.md`） | 30 | 384K |
| **合计** | | | | | **15 个来源** | **1806 篇来源文档** | **约 20M** |

> 说明：目录整体 `du -sh` 约 24M（含本导航、来源清单与 `licenses/` 等），来源文档正文净大小约 20MB；无单文件超过 2MB（最大为 `java-design-patterns/README.md` 约 154KB）；文件总数控制在 4000 以内。

## 各来源备注

- **xuchengsheng/spring-reading**：本次 Spring 源码阅读主力资料，中文，覆盖 Spring Core（BeanFactory/BeanDefinition/生命周期/Aware/注解/JSR/类型转换/SpEL/AOP）与 Spring 事务；根 `README.md` 自带带难度的完整目录。原 README 中有少量条目尚无正文或链接指向同目录（如 `spring-core-registerBeanDefinition` 目录下无 `README.md`、`ResourceLoaderAware`/`TypeConverter` 等指向了相邻条目），属原仓库现状，未做改动。
- **wuyouzhuguli/SpringAll**：仓库本身只含 Spring Boot / Spring Boot & Shiro / Spring Security / OAuth2 / Spring Cloud 各章节的示例工程，教程正文在作者博客（https://mrbird.cc）上，因此仅收录到根 `readme.md`（完整教程目录）与 62 号的 JWT 说明 `readme.md`。示例源码未下载。
- **yudaocode/SpringBoot-Labs**：中文教程最丰富，共 106 篇《芋道 Spring Boot / Spring Cloud / Spring Cloud Alibaba … 入门》，覆盖 Security/OAuth2/Shiro、MyBatis/JPA/JdbcTemplate、多数据源/分库分表、缓存、校验、WebFlux、RPC（Dubbo/Feign/SOFARPC/Motan/gRPC）、MQ（Kafka/RabbitMQ/RocketMQ/ActiveMQ）、配置/注册中心（Nacos/Apollo/Nacos Config/Eureka/Consul/ZooKeeper）、Sentinel/Hystrix/Resilience4j、Seata 分布式事务、监控/日志/链路追踪等。原仓库 `lab-36/《芋道 Spring Boot 监控平台 Prometheus + Grafana 入门》.md` 为空文件（0 字节），已按质检要求删除，对应条目以原仓库为准。
- **forezp/SpringCloudLearning**：仓库内 Markdown 仅 `README.md` 一份，是《史上最简单的 SpringCloud 教程》多版本（2020.0.x / Alibaba / Greenwich / Finchley / 源码篇 / 进阶篇 / 番外篇）的总目录，每篇均外链到作者博客；示例源码未收录。
- **xkcoding/spring-boot-demo**：中文，66 个 `demo-*/README.md` 为各集成示例的详细说明。原仓库 `demo-pay/README.md`、`demo-mq-rocketmq/README.md` 为 0 字节空文件，已删除；根 README 中的 `jd.md`（招聘页）与 `.github/`、`.gitee/` issue 模板未收录。根 README 表格按项目规划列出了 66 个 demo，其中部分名称属于规划项或子模块（如 activiti、uflo/urule、sso、rbac-shiro 等），仓库内未单独提供 README，属原仓库现状。
- **spring-projects/spring-framework**：官方英文参考文档（Spring Framework 7.x / main），按 `framework-docs/modules/ROOT/pages/` 的 Antora 结构保留相对路径，入口 `pages/index.adoc`，目录 `nav.adoc`。`.adoc` 中使用的 `image::xxx[]` 图片宏引用的 `assets/` 图片未下载（按“只收文字”要求），因此本地纯文本可读但内嵌图片需查在线文档；`examples/`、构建文件与代码模块均未收录。根 `README.md` 为仓库构建说明。
- **spring-projects/spring-boot**：官方英文参考文档（Spring Boot 4.x / main），含 `documentation/spring-boot-docs`（reference、how-to、tutorial、cli、build-tool-plugin、appendix、specification、ROOT）与 `documentation/spring-boot-actuator-docs`（Actuator REST API 端点文档）。未收源码与图片；未收自动生成的 `ROOT/pages/redirect.adoc`。
- **spring-projects/spring-security**：官方英文参考文档（Spring Security 7.x / main），`docs/modules/ROOT/pages/` 分 `servlet/`（architecture、authentication、authorization、oauth2、exploits、integrations、saml2、test）、`reactive/`、`features/`、`migration/` 等；同 Framework，图片资源未收。
- **mybatis/mybatis-3**：MyBatis 3 官方站点文档源文件（Markdown）。英文 `src/site/markdown/` 8 篇完整；`zh_TW` 8 篇完整；`zh_CN` 仅 3 篇（index/getting-started/logging，原仓库即不完整）。其余语言（es/fr/ja/ko）仅零散几篇，未收录。
- **apache/shiro**：Apache Shiro 仓库以源码为主，文档站点在独立仓库/官网（https://shiro.apache.org/documentation.html），故仅收录根 `README.md`；中文 Shiro 入门可看 `SpringBoot-Labs/lab-33`。
- **alibaba/spring-cloud-alibaba**：默认分支为 `2025.1.x`，仓库文档以 `README-zh.md`（项目介绍、组件、版本规范）与 `spring-cloud-alibaba-examples/` 各示例 readme（Nacos/Sentinel/Seata/RocketMQ/Sidecar/Scheduling/Integrated）为主；完整用户文档在官网 https://sca.aliyun.com/ 与 Wiki，未下载。
- **fuzhengwei/itstack-demo-design**：原仓库是《重学 Java 设计模式》的配套源码仓库（22 个业务场景的示例模块），正文不在仓库内；README 提供目录、内容简介与章节外链。为落实“正文全收”，另从同作者官方文档仓库 `fuzhengwei/CodeGuide` 的 `docs/md/develop/design-pattern/` 收录 22 篇正文及 2 篇相关文章（共 24 篇），保留原相对路径，图片为 `bugstack.cn` 外链。
- **iluwatar/java-design-patterns**：收录全部 Markdown（英文模式说明 + 22 种语言译文）。模式目录共 193 个，每个目录的 `README.md` 是英文模式文档（含意图/解释/程序示例/适用场景/优缺点/相关模式）；中文译文在 `localization/zh/`（62 篇）与 `localization/zh-TW/`（5 篇），因译文不全，未翻译的模式请对照英文目录阅读。原文中 `etc/` 下的类图/时序图相对链接已改写为固定 commit 的 raw 链接。
- **Snailclimb/springboot-guide**：中文 Spring Boot 实战笔记（Spring Boot 入门、配置读取、RESTful、JPA、MyBatis、Filter/Interceptor、异常处理、Swagger、Schedule/Async、Dubbo、@PostConstruct/@PreDestroy、BeanUtils 等），约 30 篇。原仓库 `404.md` 为站点占位页，未收录。
- **fuzhengwei/CodeGuide**：只收设计模式子目录，未收该仓库其余大量文档（面经、DDD、中间件、SpringBoot 等）。

## 许可证文件

`licenses/` 目录（20 个文件）：

- `xuchengsheng__spring-reading-LICENSE` — MIT
- `wuyouzhuguli__SpringAll-LICENSE` — MIT
- `yudaocode__SpringBoot-Labs-LICENSE` — 原仓库无 LICENSE 文件，记录“未声明许可证，仅供个人学习参考，版权归原作者”
- `forezp__SpringCloudLearning-LICENSE` — 原仓库无 LICENSE 文件，记录“未声明许可证，仅供个人学习参考，版权归原作者”
- `xkcoding__spring-boot-demo-LICENSE` — MIT
- `spring-projects__spring-framework-LICENSE` / `spring-projects__spring-framework-NOTICE` — Apache-2.0
- `spring-projects__spring-boot-LICENSE` / `spring-projects__spring-boot-NOTICE` — Apache-2.0
- `spring-projects__spring-security-LICENSE` / `spring-projects__spring-security-NOTICE` — Apache-2.0
- `mybatis__mybatis-3-LICENSE` / `mybatis__mybatis-3-NOTICE` — Apache-2.0
- `apache__shiro-LICENSE` / `apache__shiro-NOTICE` — Apache-2.0
- `alibaba__spring-cloud-alibaba-LICENSE` — Apache-2.0
- `fuzhengwei__itstack-demo-design-LICENSE` — Apache-2.0
- `fuzhengwei__CodeGuide-LICENSE` — Apache-2.0
- `iluwatar__java-design-patterns-LICENSE` — MIT
- `Snailclimb__springboot-guide-LICENSE` — Apache-2.0

## 未收录候选与说明

| 仓库/资料 | 链接 | 说明 |
| ---- | ---- | ---- |
| apache/shiro 官方参考文档 | https://shiro.apache.org/reference.html | 文档不在源码仓库内（站点独立维护），无法用 `git clone` 方式收录；已保留仓库 `README.md` 并记录官网链接。 |
| alibaba/spring-cloud-alibaba 用户文档 | https://sca.aliyun.com/ | 完整文档在独立站点/Wiki，仓库内仅 README 与示例 readme，已收。 |
| 其他 Spring 面试/源码中文笔记（WebSearch 候选） | — | 通过搜索找到的多为个人 AI 面试平台/项目仓库，非体系化文字笔记；最终补充选用 `Snailclimb/springboot-guide`（Apache-2.0，高星 Spring Boot 笔记）。未额外收录其他重复内容。 |

---

# 第二批补充来源（2027-01-01）

本批次新增 16 个来源：4 个中文教程/文档仓库（`dunwu/spring-tutorial`、`baomidou/mybatis-plus-doc`、`alibaba/spring-cloud-alibaba` Wiki、`dromara/Sa-Token`）与 12 个官方参考文档仓库（Spring Cloud Gateway、Spring Cloud Netflix、Spring Data Commons/JPA/Redis、Spring Batch、Spring AMQP、Spring Kafka、Spring Session、Spring Modulith、Spring GraphQL、Hibernate ORM）。仍只收纯文本（`.md` / `.mdx` / `.adoc` / `.asciidoc`），不下载图片、源码、jar 等；克隆方式均为 `git clone --depth 1 --filter=blob:none --sparse`（wiki 仓库为完整克隆），未使用 `api.github.com`。

## 第二批汇总表

| 仓库 | 链接 | 分支 | commit SHA | License | 拷贝范围（保留原相对路径） | 文件数 | 大小 |
| ---- | ---- | ---- | ---------- | ------- | -------------------------- | ------ | ---- |
| dunwu/spring-tutorial | https://github.com/dunwu/spring-tutorial | master | `060d1972ff86cc74a6559f60fff8003dd8aee289` | CC BY-SA 4.0 | 全部 `*.md`（103 篇：根 `README.md`、`docs/README.md`、`docs/01.Java/13.框架/01.Spring/` 下 8 个主题共 61 篇教程、`codes/**/README.md` 39 篇）+ `LICENSE`；未收 `docs/@pages/`（VuePress 自动生成的归档/分类/标签占位页 3 篇） | 104 | 953KB |
| baomidou/mybatis-plus-doc | https://github.com/baomidou/mybatis-plus-doc | master | `9f024322c7492bf36b2bea822d0db80f8e3930b0` | 未声明（无 LICENSE 文件） | `src/content/docs/` 下全部 `*.md`/`*.mdx`（中文（含 404）53 篇 + `en/` 53 篇 + `ja/` 53 篇）+ 根 `README.md`、`translation-plugin/README.md`、`translation-plugin/MIGRATION.md`；未收 `CLAUDE.md`、Astro 站点配置、`public/` 图片 | 162 | 1.9M |
| alibaba/spring-cloud-alibaba.wiki | https://github.com/alibaba/spring-cloud-alibaba.wiki.git（**wiki 仓库**） | master | `e9d1d723248193ca16ea88f36ea3e5b663a38560` | 无独立 LICENSE（主项目 Apache-2.0） | 全部 27 个文件：7 篇 `.md`（Home、_Sidebar、Dubbo-Spring-Cloud、Eureka 迁移 ANS、awesome、Meetup 规划、如何贡献代码）+ 20 篇 `.asciidoc`（Nacos Discovery/Config、Sentinel、RocketMQ、Dubbo、ANS、ACM、OSS、SMS、SchedulerX、版本说明及对应英文版） | 27 | 222K |
| spring-cloud/spring-cloud-gateway | https://github.com/spring-cloud/spring-cloud-gateway | main | `31204d49ca2b6520e6cd453e818a4c5ae0e34ba4` | Apache-2.0 | `docs/modules/ROOT/**` 下 126 个 Antora `.adoc`（pages 根 8 + WebFlux 版 24 + gatewayfilter-factories 40 + WebMVC 版 12 + filters 37 + partials 4 + nav 1）+ 根 `README.adoc` + `LICENSE.txt`；未收 `docs/src/main/asciidoc/`（Sagan 站点元数据 4 篇）与源码、图片 | 128 | 397KB |
| spring-cloud/spring-cloud-netflix | https://github.com/spring-cloud/spring-cloud-netflix | main | `e5a1a6204aea86c21a2b8bf55d019d26b01c70ee` | Apache-2.0 | `docs/modules/ROOT/**` 下 8 个 `.adoc`（pages 6：index/intro/spring-cloud-netflix/configprops/appendix/_attributes；partials 1；nav 1）+ `README.adoc` + `LICENSE.txt`；主体为单篇 `spring-cloud-netflix.adoc`（约 36KB，Eureka/Ribbon/OpenFeign/Hystrix/Zuul/Sidecar） | 10 | 91K |
| spring-projects/spring-data-commons | https://github.com/spring-projects/spring-data-commons | main | `c9a867ea9a6293ebe93f64cc27a6cb1ba2391dcf` | Apache-2.0 | `src/main/antora/modules/ROOT/**` 下 42 个 `.adoc`（pages 41：repositories 22 + kotlin 5 + 14 主题页；nav.adoc）+ `README.adoc` + `LICENSE.txt` | 44 | 247KB |
| spring-projects/spring-data-jpa | https://github.com/spring-projects/spring-data-jpa | main | `f3ddf892d566011d41e012ff85502a5f3be7f2ea` | Apache-2.0 | `src/main/antora/modules/ROOT/**` 下 42 个 `.adoc`（pages 34：jpa 13 + repositories 13 + envers 3 + commons 1 + 根 4；partials 7；nav 1）+ `README.adoc` + `LICENSE.txt` | 44 | 142KB |
| spring-projects/spring-data-redis | https://github.com/spring-projects/spring-data-redis | main | `c6bedc6fcf2c2c82a45f6a0f0e8bb15eaef15ede` | Apache-2.0 | `src/main/antora/modules/ROOT/**` 下 47 个 `.adoc`（pages：redis 17、redis-repositories 10、repositories 12、根 7；nav 1）+ `README.adoc` + `LICENSE.txt`；删除 1 个空文件 `pages/redis/observability.adoc`（原仓库 0 字节） | 49 | 214KB |
| spring-projects/spring-batch | https://github.com/spring-projects/spring-batch | main | `c6d67d9c8cf287f4f86932c6593f58d29c0b41f6` | Apache-2.0 | `spring-batch-docs/modules/ROOT/**` 下 68 个 `.adoc`（pages：job 6、step 13、readers-and-writers 13、spring-batch-integration 6、observability 3 等；nav）+ 根 `README.md` + `LICENSE`；NOTICE 另存 licenses | 70 | 597KB |
| spring-projects/spring-amqp | https://github.com/spring-projects/spring-amqp | main | `b12804906778f28031cdffab86075e00d8ffe218` | Apache-2.0 | `src/reference/antora/modules/ROOT/**` 下 90 个 `.adoc`（pages：amqp 23、receiving-messages 14、async-annotation-driven 15、appendix/previous-whats-new 17 等；nav）+ 根 `README.md` + `LICENSE` | 92 | 554KB |
| spring-projects/spring-kafka | https://github.com/spring-projects/spring-kafka | main | `284e463d494976a7961b731aab60b05c1c2b4f36` | Apache-2.0 | `spring-kafka-docs/src/main/antora/modules/ROOT/**` 下 73 个 `.adoc`（pages：kafka 23、receiving-messages 19、retrytopic 13 等；nav）+ 根 `README.md` + `LICENSE` | 75 | 615KB |
| spring-projects/spring-session | https://github.com/spring-projects/spring-session | main | `a39fb1a9229b13b6786c52bc8a54418f068ab297` | Apache-2.0 | `spring-session-docs/modules/ROOT/**` 下 27 个 `.adoc`（pages 26：guides 12、configuration 4 等；nav 1）+ 根 `README.adoc` + `LICENSE`（NOTICE 另存 licenses） | 29 | 209KB |
| spring-projects/spring-modulith | https://github.com/spring-projects/spring-modulith | main | `9115f1d89ff292f97c2d5db7f771d3611af9834b` | Apache-2.0 | `src/docs/antora/modules/ROOT/**` 下 11 个 `.adoc`（pages 10 + nav 1）+ 根 `readme.adoc` + `LICENSE` | 13 | 154KB |
| spring-projects/spring-graphql | https://github.com/spring-projects/spring-graphql | main | `a4da632bdcdf21c9fecef3a2151c3fc171e88c5b` | Apache-2.0 | `spring-graphql-docs/modules/ROOT/**` 下 17 个 `.adoc`（16 篇主题页 + nav）+ 根 `README.md` + `LICENSE`（NOTICE 另存 licenses） | 19 | 183KB |
| hibernate/hibernate-orm | https://github.com/hibernate/hibernate-orm | main | `b9be6fd32c286550e1d1a722796cfba99dddaf33` | Apache-2.0 | `documentation/src/main/asciidoc/**` 下 118 个 `.adoc`（introduction、userguide、querylanguage、integrationguide、repositories、spi、dialect、dialect-provider、topical、quickstart）+ 根 `README.adoc` + `LICENSE.txt`；未收 `design/`、`whats-new.adoc`、`migration-guide.adoc` 等仓库根级非文档目录/文件 | 120 | 2.0M |
| dromara/Sa-Token | https://github.com/dromara/Sa-Token | dev | `5f86fd1c0e440cb41230b8e3007e3a160d542608` | Apache-2.0 | `sa-token-doc-new/**` 下 145 篇 `.md`（docs：use 7、start 7、oauth2 17、sso 20、plugin 17、fun 28、micro 4、more 12、api 4、arch 2、pro/include/up 等）+ 根 `README*.md` 6 篇 + 模块 README 10 篇 + `LICENSE`；未收源码、`.vitepress` 配置、`public/` 静态资源 | 162 | 1.2M |
| **第二批合计** | | | | | **16 个来源** | **1169 个文件** | **约 9.5M** |

> 说明：全目录（第一批 + 第二批）共 **31 个来源**、**2997 个文件**，纯文本净大小约 **24.9MB**（`du -sh` 约 37MB），低于 70MB / 9000 文件上限；无单文件超过 2MB（最大为 `hibernate-orm` 部分 adoc 章节与 `java-design-patterns/README.md`）。

## 第二批各来源备注

- **dunwu/spring-tutorial**：中文 Spring / Spring Boot 体系教程，`master` 默认分支；正文在 `docs/01.Java/13.框架/01.Spring/`（Spring综合 / Spring核心 / Spring数据 / SpringWeb / SpringIO / Spring集成 / Spring安全 / Spring其他），另有 `codes/**/README.md` 39 篇示例模块说明。`docs/@pages/` 为 VuePress 自动生成的归档/分类/标签占位页（77~81 字节），未收录；项目说明书 `settings/README.md`（139 字节）一并保留。图片均为外部链接（dunwu/images 等），仅 1 处相对图片（`swagger-ui.png`）已改写为 raw 链接。许可证 CC BY-SA 4.0（需署名、相同方式共享）。
- **baomidou/mybatis-plus-doc**：MyBatis-Plus 官方文档站（Astro + Starlight）源文件。内容以 `.md` 与 `.mdx`（Markdown + JSX 组件）为主，`.mdx` 为 Astro/Starlight 官方文档格式、纯文本，为保留核心章节（如 `guides/wrapper.mdx`、`plugins/pagination.mdx`、`reference/annotation.mdx`、`getting-started/config.mdx`）而一并收录；中文（`src/content/docs/` 根层）为主，`en/`、`ja/` 为完整译文，未单独剔除。文中图片原为站点绝对路径 `/images/content/*.webp|gif`，共 45 处已改写为 `raw.githubusercontent.com/.../public/images/...`（图片本身未下载）。`translation-plugin/` 只收了 2 篇 md（翻译插件说明与迁移说明），未收其代码。原仓库无 LICENSE，按“未声明许可证，仅供个人学习参考，版权归原作者”记录；`CLAUDE.md`（仓库 AI 协作说明）未收。
- **alibaba/spring-cloud-alibaba.wiki**：独立 **wiki 仓库**（`https://github.com/alibaba/spring-cloud-alibaba.wiki.git`），commit 为 wiki 仓库自身 HEAD；Wiki 首页已提示文档迁移至 https://sca.aliyun.com ，本地保留历史 Wiki 文本（Nacos/Sentinel/RocketMQ/Dubbo 等 asciidoc 文档）。wiki 仓库无 LICENSE，所属主项目 `alibaba/spring-cloud-alibaba` 为 Apache-2.0（`licenses/alibaba__spring-cloud-alibaba-LICENSE`），说明见 `licenses/alibaba__spring-cloud-alibaba-wiki-LICENSE`。注意 Wiki 中 `OSS`/`SchedulerX`/`SMS` 页面实际指向阿里云商业组件仓库 `alibaba/aliyun-spring-boot`。
- **spring-cloud/spring-cloud-gateway**：官方参考文档（main 分支，当前对应 Spring Cloud Gateway 5.x / Spring Boot 4 系列）。`docs/src/main/asciidoc/` 是旧版 Sagan 站点元数据（README、sagan-boot/index、gateway-alarming），非参考文档正文，未收录；`docs/modules/ROOT/pages/` 中相对 `image::` 2 处已改写为 `.../docs/modules/ROOT/assets/images/*.png` 的 raw 链接。
- **spring-cloud/spring-cloud-netflix**：官方文档以单篇 `spring-cloud-netflix.adoc`（约 36KB）承载 Eureka / Ribbon / OpenFeign / Hystrix / Zuul / Sidecar 等全部内容，配套 configprops/appendix；无相对图片。
- **spring-projects/spring-data-commons / spring-data-jpa / spring-data-redis**：三者均为 Antora 结构（`src/main/antora/modules/ROOT/pages`），无相对图片；`spring-data-jpa` 与 `spring-data-redis` 的版本较新，包含 Vector Search 等新章节。`spring-data-redis` 的 `pages/redis/observability.adoc` 在原仓库中为 0 字节空文件，已按质检要求删除（不影响其他页面引用，原仓库即空）。
- **spring-projects/spring-batch / spring-amqp / spring-kafka**：均为 Antora `.adoc` 参考文档，入口 `pages/index.adoc`；`image::` 相对路径已改写：batch 33 处（`spring-batch-docs/modules/ROOT/assets/images/`）、amqp 96 处（`tickmark.png` 95 处 + `cacheStats.png` 1 处，`src/reference/antora/modules/ROOT/assets/images/`）；两者 NOTICE 文件已从仓库提取到 `licenses/`。
- **spring-projects/spring-session / spring-modulith / spring-graphql**：均为 Antora `.adoc` 参考文档，篇幅较小（12~28 篇）。session 2 处、modulith 3 处相对图片已改写为各自 `modules/ROOT/assets/images/` 的 raw 链接；session、graphql 的 NOTICE 已提取到 `licenses/`。
- **hibernate/hibernate-orm**：只收录 `documentation/src/main/asciidoc/` 下 119 篇文档（introduction 快速入门、userguide 用户指南及 chapters、querylanguage HQL、integrationguide、repositories、spi、dialect、dialect-provider、topical 等）与根 `README.adoc`、`LICENSE.txt`；未收仓库根级 `whats-new.adoc`、`migration-guide.adoc`、`dialects.adoc`、`test-case-guide.adoc`、`branching.adoc` 与 `design/`（设计文档）、源码模块。`image::` 相对图片 13 处（含 `introduction/images`、`userguide/images`、`userguide/chapters/**/images`、`topical/registries/images`）已按原仓库实际路径改写为 raw 链接。
- **dromara/Sa-Token**：`dev` 分支（仓库当前活跃分支，默认分支为 `master`；按任务要求克隆 `dev`）。文档在 `sa-token-doc-new/`（VitePress 文档站），共 145 篇 md：`docs/use`（登录/权限/注解/拦截器鉴权等）、`docs/start`、`docs/oauth2`（17 篇）、`docs/sso`（20 篇）、`docs/plugin`（17 篇）、`docs/fun`（28 篇）、`docs/micro`、`docs/more`、`docs/api`、`docs/arch` 等；另有根 `README*.md`（6 种语言）与 10 篇模块 README。未收 Java 源码、`.vitepress` 配置与 `public/` 静态资源；文中有 2 处 `big-file/` 图片（`../big-file/use/use-route-check.svg`、`/big-file/index/intro/sa-token-jss--tran.png`）在原仓库中不存在（由站点构建流程注入），保持原样未改写。

## 许可证文件（第二批新增 21 个，`licenses/` 共 41 个文件）

- `dunwu__spring-tutorial-LICENSE` — CC BY-SA 4.0
- `baomidou__mybatis-plus-doc-LICENSE` — 原仓库无 LICENSE 文件，记录“未声明许可证，仅供个人学习参考，版权归原作者”
- `alibaba__spring-cloud-alibaba-wiki-LICENSE` — Wiki 仓库无独立 LICENSE，说明主项目 Apache-2.0
- `spring-cloud__spring-cloud-gateway-LICENSE`、`spring-cloud__spring-cloud-netflix-LICENSE` — Apache-2.0
- `spring-projects__spring-data-commons-LICENSE`、`spring-projects__spring-data-jpa-LICENSE`、`spring-projects__spring-data-redis-LICENSE` — Apache-2.0
- `spring-projects__spring-batch-LICENSE` / `-NOTICE`、`spring-projects__spring-amqp-LICENSE` / `-NOTICE`、`spring-projects__spring-kafka-LICENSE` / `-NOTICE` — Apache-2.0
- `spring-projects__spring-session-LICENSE` / `-NOTICE`、`spring-projects__spring-modulith-LICENSE`、`spring-projects__spring-graphql-LICENSE` / `-NOTICE` — Apache-2.0
- `hibernate__hibernate-orm-LICENSE` — Apache-2.0
- `dromara__Sa-Token-LICENSE` — Apache-2.0

## 第二批未收录候选与评估

| 仓库/资料 | 链接 | 说明 |
| ---- | ---- | ---- |
| spring-cloud/spring-cloud-gateway 的 `docs/src/main/asciidoc/` | https://github.com/spring-cloud/spring-cloud-gateway | 旧 Sagan 站点元数据（README、sagan-boot、sagan-index、gateway-alarming），非参考文档正文，未收 |
| mybatis-plus-doc 的 `public/` 图片与 Astro 站点配置 | https://github.com/baomidou/mybatis-plus-doc | 按“只收文字”约束仅收 `.md`/`.mdx` 与 README；图片已改为 raw 外链 |
| hibernate-orm 的 `design/`、`whats-new.adoc`、`migration-guide.adoc`、源码模块 | https://github.com/hibernate/hibernate-orm | 仓库整体文档较分散，仅收 `documentation/src/main/asciidoc/` 参考文档主体与 README；`design/` 为内部设计文档，未收 |
| Sa-Token Wiki（`dromara/Sa-Token.wiki.git`） | — | `git clone` 返回 Repository not found（无 wiki 仓库），故收录仓库内 `sa-token-doc-new/` 文档站 md |
| Sa-Token 的 `.vitepress` 配置与 `public/` | https://github.com/dromara/Sa-Token | 站点配置与静态资源，按“只要文字”未收 |
| Spring Cloud Alibaba 官网最新文档 | https://sca.aliyun.com/ | 独立文档站，仓库/ Wiki 内仅为历史内容与 readme；已收 Wiki + 仓库 README/示例 |
| Spring Data 其他模块（MongoDB、Elasticsearch、JDBC、Cassandra、Neo4j 等） | — | 主题集中在 `docs/05-database` 等目录；本批次只补最常用的 Commons / JPA / Redis 与相关官方文档，未继续扩张以控制体积 |
| 其余官方项目文档（Spring Integration、Spring Cloud Config/Stream/Bus 等） | — | 体积与收益权衡后未收；如需可后续按同样 Antora `pages/*.adoc` 方式补充 |
