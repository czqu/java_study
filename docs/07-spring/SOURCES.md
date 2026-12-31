# 来源清单（Spring 生态与设计模式资料）

> 采集日期：2026-12-31
> 采集范围：仅文字资料（`.md` / `.adoc`）。图片、源码、构建脚本、二进制均未拷贝；Markdown 中的相对图片链接已改写为指向原仓库固定 commit 的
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
