# 09 · DevOps 实践与 Java 实战项目
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


> 本目录收录 Docker / Kubernetes 中文运维教程，以及 Java 实战项目（电商系统、Spring Boot 整合案例）的官方文档与教程。
> 全部为纯文字资料（Markdown，另有少量 `.txt` 示例清单），图片未下载，文中的本地图片链接已改写为指向原仓库固定 commit 的
> `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 地址，在线阅读需联网。
>
> **第二批补充（2027-01-01）**：新增 Kubernetes 官方中文文档（`kubernetes-website/`），以及 8 个 Java 项目/教程文档来源
> （`ruoyi-vue-pro`、`yudao-cloud`、`JeecgBoot`、`pig`、`eladmin`、`halo`、`miaosha`、`spring-boot-demo`）。原有 12 个来源全部保留。

## 目录结构

```
09-devops-practice/
├── docker_practice/                 《Docker 从入门到实践》（中文全书 + 英文版 en/）
├── docker-cheat-sheet/              Docker 命令速查表（中/英/西/葡/俄多语言）
├── kubernetes-handbook/             《Kubernetes 指南》feiskyer
├── kubernetes-handbook-rootsongjc/  《Kubernetes 手册》rootsongjc
├── kubernetes-website/              Kubernetes 官方中文文档精选（concepts/tasks/tutorials/setup/reference）★第二批
├── mall-learning/                   mall 电商项目学习教程（架构/数据库/技术栈/部署全套）
├── mall/                            mall 项目 README 与参考文档
├── mall-swarm/                      mall-swarm（Spring Cloud 版）README 与参考文档
├── litemall/                        litemall 开源商城 README 与设计文档
├── newbee-mall/                     newbee-mall 商城 README 与 API/开发文档
├── Springboot-Notebook/             Spring Boot 整合中间件/功能案例教程
├── spring-boot-examples/            ityouknow Spring Boot 学习示例说明
├── SpringBoot-Learning/             Spring Boot 基础教程（程序猿 DD）
├── ruoyi-vue-pro/                   芋道 ruoyi-vue-pro 企业级项目 README + 部署脚本/SQL/前端模块文档 ★第二批
├── yudao-cloud/                     芋道 yudao-cloud 微服务版 README + 部署脚本/SQL/前端模块文档 ★第二批
├── JeecgBoot/                       JeecgBoot 低代码平台 README + 模块/云部署/数据库升级文档 ★第二批
├── pig/                             Pig（Spring Cloud 微服务平台）README ★第二批
├── eladmin/                         eladmin（前后端分离后台管理）README ★第二批
├── halo/                            Halo 开源博客系统 README + 开发者/插件文档 ★第二批
├── miaosha/                         《互联网 Java 秒杀系统》实战项目 README + docs 笔记 ★第二批
├── spring-boot-demo/                xkcoding Spring Boot 集成 demo（各模块 README 即教程）★第二批
├── licenses/                        各来源许可证文本与许可声明说明
├── SOURCES.md                       来源清单（仓库、commit、License、范围、文件数、大小）
└── README.md                        本文件
```

## 来源列表

### 一、容器与云原生运维教程

| 来源 | 介绍 | 目录内入口 |
| ---- | ---- | ---------- |
| yeasy/docker_practice | 《Docker 从入门到实践》开源书：入门（概念/安装/镜像/容器/仓库）、进阶（Dockerfile/数据/网络/构建/Compose/底层实现）、深入（Kubernetes 概念与搭建、etcd、云原生生态、安全、可观测性）、实战（案例、DevOps），并附英文版 `en/` | [docker_practice/README.md](docker_practice/README.md) · [SUMMARY.md](docker_practice/SUMMARY.md) · [英文版 en/README.md](docker_practice/en/README.md) |
| wsargent/docker-cheat-sheet | Docker 常用命令速查表，中文译文在 `zh-cn/`，另有 en / es-es / pt-br / ru | [docker-cheat-sheet/zh-cn/README.md](docker-cheat-sheet/zh-cn/README.md) · [英文原文](docker-cheat-sheet/README.md) |
| feiskyer/kubernetes-handbook | 《Kubernetes 指南》（较早的经典版本）：概念、组件（setup/extension/network/plugins/addons/manifests）、应用管理、运维实践、排错，README 即前言 | [kubernetes-handbook/README.md](kubernetes-handbook/README.md) · [SUMMARY.md](kubernetes-handbook/SUMMARY.md) |
| rootsongjc/kubernetes-handbook | 《Kubernetes 手册》（持续更新版）：Pod/调度/存储/网络/多集群/安全/可观测性/Serverless/Service Mesh/AI 原生等，含全面建设与运维章节 | [kubernetes-handbook-rootsongjc/README.md](kubernetes-handbook-rootsongjc/README.md) · [summary.md](kubernetes-handbook-rootsongjc/summary.md) |
| kubernetes/website ★第二批 | Kubernetes **官方中文文档**精选：概念（concepts，189 篇）、任务（tasks，223 篇）、教程（tutorials，45 篇）、安装配置（setup，22 篇）、kubectl 与鉴权参考（reference/kubectl 120 篇、reference/access-authn-authz 20 篇）；目录结构对应原仓库 `content/zh-cn/docs/` 下的子目录（输出时去掉该前缀，与官网 URL 路径一致） | [kubernetes-website/_index.md](kubernetes-website/_index.md) · [concepts/_index.md](kubernetes-website/concepts/_index.md) · [tasks/_index.md](kubernetes-website/tasks/_index.md) · [tutorials/_index.md](kubernetes-website/tutorials/_index.md) · [setup/_index.md](kubernetes-website/setup/_index.md) · [reference/kubectl/_index.md](kubernetes-website/reference/kubectl/_index.md) |

### 二、Java 实战项目文档

| 来源 | 介绍 | 目录内入口 |
| ---- | ---- | ---------- |
| macrozheng/mall-learning | mall 项目官方学习教程：项目介绍、架构篇（10 篇）、数据库设计、技术栈（Docker/Jenkins/ELK/MyBatis-Plus 等）、Spring Cloud、部署篇（Docker/Compose/Jenkins/K8s） | [mall-learning/README.md](mall-learning/README.md) · [docs/README.md](mall-learning/docs/README.md) · [_sidebar.md](mall-learning/docs/_sidebar.md) |
| macrozheng/mall | 电商系统 mall：项目简介、功能演示图、系统架构、文档清单（`document/reference/` 下 Docker / Linux / MySQL / 部署 Windows 等） | [mall/README.md](mall/README.md) |
| macrozheng/mall-swarm | mall 的 Spring Cloud 微服务版：项目简介与参考文档（`document/reference/`） | [mall-swarm/README.md](mall-swarm/README.md) |
| linlinjava/litemall | 轻量级开源商城（Spring Boot + Vue + 小程序）：项目说明、数据库、API、管理后台、性能、FAQ 等设计文档在 `doc/` | [litemall/README.md](litemall/README.md) · [doc/README.md](litemall/doc/README.md) |
| newbee-ltd/newbee-mall | newbee-mall 商城：README 与 `docs/`（API、DEVELOPMENT、FAQ） | [newbee-mall/README.md](newbee-mall/README.md) · [docs/DEVELOPMENT.md](newbee-mall/docs/DEVELOPMENT.md) |
| chengxy-nds/Springboot-Notebook | Spring Boot 整合实战案例集（Redis、AOP+Redis 锁、Swagger/Knife4j、动态数据源、工作流、低代码、定时/延迟队列、ShardingSphere 分库分表等），每个案例一篇 README 教程 | [Springboot-Notebook/README.md](Springboot-Notebook/README.md) · [springboot101/README.md](Springboot-Notebook/springboot101/README.md) · [shardingsphere101/README.md](Springboot-Notebook/shardingsphere101/README.md) |
| ityouknow/spring-boot-examples | Spring Boot 1.x / 2.x 学习示例说明（每个章节的说明在 `1.x/README.md`、`2.x/README.md`） | [spring-boot-examples/README.md](spring-boot-examples/README.md) · [2.x/README.md](spring-boot-examples/2.x/README.md) |
| dyc87112/SpringBoot-Learning | 《Spring Boot 基础教程》（程序猿 DD）：`README.md` 为中文目录，`1.x/`、`2.x/` 为对应版本教程索引 | [SpringBoot-Learning/README.md](SpringBoot-Learning/README.md) · [2.x/README.md](SpringBoot-Learning/2.x/README.md) |

### 三、Java 企业级项目官方文档（第二批补充）

> 这类仓库以源码为主，本目录只收录其 README 与文档类 Markdown（不含源码、图片、前端资源）。

| 来源 | 介绍 | 目录内入口 |
| ---- | ---- | ---------- |
| YunaiV/ruoyi-vue-pro | 芋道 ruoyi-vue-pro（Spring Boot 单体版企业级快速开发平台）：根 README（项目简介、架构、模块清单、功能演示、启动步骤等）+ `script/`（Docker Compose、Seata、Sentinel、ShardingSphere、LiveKit 等部署脚本说明）+ `sql/`（DB2/达梦等数据库脚本说明）+ `yudao-ui/`（5 个前端模块 README） | [ruoyi-vue-pro/README.md](ruoyi-vue-pro/README.md) · [script/docker-compose/README.md](ruoyi-vue-pro/script/docker-compose/README.md) · [yudao-ui/yudao-ui-admin-vue3/README.md](ruoyi-vue-pro/yudao-ui/yudao-ui-admin-vue3/README.md) |
| YunaiV/yudao-cloud | 芋道 yudao-cloud（Spring Cloud 微服务版）：根 README + `script/`（Docker Compose、Seata、Sentinel、ShardingSphere 等）+ `sql/` + `yudao-ui/`（5 个前端模块 README） | [yudao-cloud/README.md](yudao-cloud/README.md) · [script/docker-compose/README.md](yudao-cloud/script/docker-compose/README.md) · [yudao-ui/yudao-ui-admin-vue3/README.md](yudao-cloud/yudao-ui/yudao-ui-admin-vue3/README.md) |
| jeecgboot/JeecgBoot | JeecgBoot 开源低代码平台（Spring Boot + Vue3）：中文/英文/日文 README、`README-AI.md`、`jeecg-boot/README.md`、数据库升级与异构库转换说明、`jeecg-server-cloud/` 各微服务模块（网关、Nacos、Sentinel、XXL-Job、监控、ShardingSphere 等）说明、`jeecgboot-vue3/` 前端、PWA 与 Electron 文档 | [JeecgBoot/README.md](JeecgBoot/README.md) · [README-AI.md](JeecgBoot/README-AI.md) · [jeecg-boot/README.md](JeecgBoot/jeecg-boot/README.md) · [jeecgboot-vue3/README.md](JeecgBoot/jeecgboot-vue3/README.md) |
| pig-mesh/pig | Pig（基于 Spring Cloud + OAuth2 的 RBAC 企业级快速开发平台，支持微服务与单体两种架构）：README 提供系统说明、模块结构、快速启动、技术栈等 | [pig/README.md](pig/README.md) |
| elunez/eladmin | eladmin（Spring Boot + Vue 前后端分离后台管理系统）：根 README（中/英）+ `eladmin/` 后端模块 README + `eladmin-web/` 前端模块 README | [eladmin/README.md](eladmin/README.md) · [后端模块 README](eladmin/eladmin/README.md) · [前端模块 README](eladmin/eladmin-web/README.md) |
| halo-dev/halo | Halo 开源建站/博客系统（Java）：根 README 与 CONTRIBUTING，`docs/` 为开发者文档（认证、备份恢复、缓存、全文搜索、通知、插件事件/WebSocket/样式层、扩展点、索引快照等），`ui/docs/` 与 `ui/packages/` 为控制台 UI 扩展点与包说明（英文为主） | [halo/README.md](halo/README.md) · [docs/index/README.md](halo/docs/index/README.md) · [docs/extension-points/content.md](halo/docs/extension-points/content.md) · [ui/docs/extension-points/editor.md](halo/ui/docs/extension-points/editor.md) |

### 四、Java 实战教程与示例文档（第二批补充）

| 来源 | 介绍 | 目录内入口 |
| ---- | ---- | ---------- |
| qiurunze123/miaosha | 《互联网 Java 秒杀系统设计与架构》实战项目：根 README（项目总览、学习路线）+ `docs/` 23 篇笔记（Redis/Lua、MySQL 主从与 MVCC、Netty、Dubbo/ZK、分布式事务 TCC、JVM、Tomcat、Nginx、Maven、JMeter 压测、Linux、秒杀方案与代码优化等）+ `miaosha-order/README.md` | [miaosha/README.md](miaosha/README.md) · [docs/redis-lua.md](miaosha/docs/redis-lua.md) · [docs/mysql-mvcc.md](miaosha/docs/mysql-mvcc.md) · [docs/fenbushi-tcc.md](miaosha/docs/fenbushi-tcc.md) |
| xkcoding/spring-boot-demo | 高星 Spring Boot 集成实战合集（66 个 demo）：根 README（集成清单与分支说明）、`TODO.md`，以及 60+ `demo-*/README.md`（actuator、admin、AOP 日志、统一异常、多模板引擎、JPA/MyBatis/MyBatis-Plus/BeetlSQL、Redis/Ehcache、定时任务、Quartz、XXL-Job、Swagger、Security/OAuth、Session、Zookeeper、RabbitMQ/Kafka/RocketMQ、WebSocket/SocketIO、UReport2、Elasticsearch、Dubbo、MongoDB、Neo4j、Docker、多数据源、代码生成、GrayLog、LDAP、限流、HTTPS、Flyway 等） | [spring-boot-demo/README.md](spring-boot-demo/README.md) · [TODO.md](spring-boot-demo/TODO.md) · [demo-docker/README.md](spring-boot-demo/demo-docker/README.md) · [demo-elasticsearch/README.md](spring-boot-demo/demo-elasticsearch/README.md) |

## 推荐阅读顺序

1. **容器入门**：`docker_practice` 第一部分（01~06 章，安装/镜像/容器/仓库）→ 配合 `docker-cheat-sheet/zh-cn/README.md` 随手查命令。
2. **镜像与编排基础**：`docker_practice` 第二部分（07 Dockerfile、08 数据、09 网络、10 Buildx、11 Compose）→ 12 章底层实现按兴趣阅读。
3. **Kubernetes 概念与搭建**：`docker_practice` 13~14 章（Kubernetes 概念、搭建）→ `kubernetes-handbook`（feiskyer）从 `introduction/`、`concepts/` 到 `setup/`、`practice/`、`troubleshooting/`。
4. **Kubernetes 进阶**：`kubernetes-handbook-rootsongjc` 按 `pod/`、`scheduling/`、`storage/`、`networking/`、`auth/`、`observability/`、`operation/`、`devops/`、`service-mesh/`、`ai-native/` 顺序阅读。
5. **运维实战（以 mall 为例）**：`mall-learning/docs/deploy/`（Docker、Docker Compose、Jenkins、K8s 部署）与 `mall-learning/docs/reference/`（各类中间件的 Docker 启动、Linux/Jenkins/GitLab/ELK 等实战）。
6. **Java 实战项目**：先读 `mall/README.md`、`mall-learning/README.md` 了解整体架构 → `mall-learning/docs/architect/`、`database/`、`technology/` → 再看 `mall-swarm/README.md`（微服务版）和 `litemall/README.md`、`newbee-mall/README.md` 做横向对比。
7. **Spring Boot 整合案例**：`Springboot-Notebook/README.md` 按案例索引挑读；`SpringBoot-Learning/README.md` 与 `spring-boot-examples/2.x/README.md` 作为系统化基础教程。
8. **Kubernetes 官方中文文档（第二批）**：`kubernetes-website/concepts/`（概念）→ `tasks/`（按操作任务查手册）→ `tutorials/`（动手教程）→ `setup/`（安装/集群搭建）；查 `kubectl` 命令与准入鉴权细节看 `reference/kubectl/`、`reference/access-authn-authz/`。
9. **Java 企业级项目（第二批）**：先读 `ruoyi-vue-pro/README.md`（单体版）与 `yudao-cloud/README.md`（微服务版）了解芋道体系与启动步骤；低代码平台看 `JeecgBoot/README.md`；快速开发脚手架对比 `pig/README.md`、`eladmin/README.md`；博客/建站系统与插件开发看 `halo/README.md` 及 `halo/docs/`、`halo/ui/docs/`。
10. **Java 实战教程（第二批）**：`miaosha/README.md` 作秒杀系统总览，按 `miaosha/docs/` 笔记逐个攻克 Redis 缓存、MySQL 主从/MVCC、Dubbo、分布式事务与压测；`spring-boot-demo/README.md` 查集成清单，按需打开对应 `demo-*/README.md`。

## 统计

- 来源仓库：**21** 个（第一批 12 个 + 第二批补充 9 个）
- Markdown 文件：**1910** 个（其中来源文档 1908 个，本目录 `README.md`、`SOURCES.md` 2 个；另有 7 个 `.txt` 示例清单：Docker 构建说明与 K8s 示例清单）
- 许可证文本：`licenses/` 下 **21** 份（14 份 `LICENSE` 原文 + 7 份 `LICENSE-NOTE.txt` 许可声明说明）
- 总文件数：**1938**，总大小：**约 20MB**（文件字节合计 19.85MB，`du` 显示约 27MB）
- 第二批新增来源合计：9 个来源 / 817 个 Markdown / 约 12.4MB（其中 `kubernetes-website` 占 620 篇、10.9MB）
- 语言：中文为主；`docker_practice/en/`、`docker-cheat-sheet/` 非中文子目录、`kubernetes-website/` 中的部分短代码/配置片段、`halo/ui/` 下多数文档、`JeecgBoot/README.en-US.md` 等为英文（`JeecgBoot` 另有日文 README，`docker-cheat-sheet` 另有西/葡/俄译文）

## 说明与约定

- 仅收录文字资料（`.md` / `.txt`），未收录源码、前端资源、图片、PDF 等二进制文件。
- `newbee-mall` 中第三方前端插件目录（`src/main/resources/static/.../chartjs2/docs`）下的 vendor Markdown 已剔除；`SpringBoot-Learning` 中 Swagger 自动生成的 asciidoc/markdown 产物已剔除；原仓库中 5 个 0 字节占位 Markdown（`kubernetes-handbook/network/canal|kope|nuage/index.md`、`Springboot-Notebook` 中 `springboot-work-flowable`、`springboot-banner` 的 README）未收录。
- `mall-learning`、`mall`、`mall-swarm`、`litemall`、`newbee-mall` 的正文图片（架构图、演示截图等）未下载，链接已指向原仓库固定 commit，可直接在线查看。
- 两个 Kubernetes 中文指南（feiskyer 与 rootsongjc）内容定位不同、重复度低，均予保留；阅读新版本请优先 `kubernetes-handbook-rootsongjc`。
- 许可证：详见 [SOURCES.md](SOURCES.md) 与 `licenses/`；未声明许可证的仓库仅作个人学习参考，版权归原作者。
- **`kubernetes-website/`（第二批）**：仅收 `content/zh-cn/docs/` 下 `concepts/`、`tasks/`、`tutorials/`、`setup/`、`reference/kubectl/`、`reference/access-authn-authz/` 与 `_index.md`（共 620 篇中文 Markdown，10.9MB）；未收英文/其他语言、站点源码、脚本与图片。为与官网 URL 路径一致，已去掉 `content/zh-cn/docs/` 前缀。原文图片为站点绝对路径（`/images/...`、`/zh-cn/docs/images/...`、`/docs/...`），已按仓库内真实位置改写为固定 commit 的 raw 链接：`/zh-cn/...` → `content/zh-cn/...`；`/images/...`、`/docs/...` → 依次匹配 `static/...` → `content/zh-cn/...` → `content/en/...`（全部 20 个图片路径均命中，抽检 5 条返回 200）；`{{< figure src=... >}}` 等 Hugo 短代码中的图片地址同样已改写。
- **`ruoyi-vue-pro/`、`yudao-cloud/`（第二批）**：只收 README、`script/`（部署脚本说明）、`sql/`（数据库脚本说明）、`yudao-ui/`（前端模块 README）；仓库内散布在 `yudao-framework/`、`yudao-module-*/` 下的《芋道 Spring Boot xxx 入门》.md 仅为一行指向 iocoder.cn 外部文章的跳转链接（约 50 字节），无正文，未收录；根 README 中的 `/.image/...` 站点绝对路径图片已改写为指向仓库 `.image/` 目录的 raw 链接。
- **`JeecgBoot/`（第二批）**：只挑核心文档（4 个根 README、`jeecg-boot/README.md`、数据库升级与异构库转换说明、`jeecg-server-cloud/` 各模块 README、`jeecgboot-vue3/` 3 篇），避开大量模块/脚手架无关 README（`CLAUDE.md`、`AGENTS.md`、issue 模板、CKEditor 内置 readme、flyway 迁移说明、图表与表单组件 README、`tests/server/README` 等未收录）。
- **`halo/`（第二批）**：收录根 `README.md`、`CONTRIBUTING.md`、`docs/` 全部开发者文档、`ui/docs/` 与 `ui/packages/*/README.md`、`ui/packages/editor/docs/`；未收 `openspec/`（变更规格流水）、`.claude/`、`.codex/`、`.github/` 下的 AI Agent 技能/提示词与 `AGENTS.md`/`CLAUDE.md`。
- **`miaosha/`（第二批）**：收录根 `README.md`、`CHANGELOG.md`、`docs/` 23 篇笔记与 `miaosha-order/README.md`；根目录 `old.md` 与 `docs/old.md` 内容重复，只保留 `docs/old.md`；第三方 JS 插件（datetimepicker/flipcountdown）与 `src/main/java` 代码目录下的 README 未收录。文中图片为外链（作者自建图床 `raw.githubusercontent.com/qiurunze123/imageall`），保持原样。
- **`spring-boot-demo/`（第二批）**：收录根 `README.md`/`README.en.md`/`TODO.md`/`TODO.en.md` 与全部 `demo-*/README.md`（共 65 篇）；原仓库 `demo-mq-rocketmq/README.md`、`demo-pay/README.md` 为 0 字节空文件未收录（对应 demo 在根 README 中标注为“待完成”）；`jd.md` 为招聘信息，未收录。
- **`pig/`、`eladmin/`（第二批）**：仅 README 类文档（`pig` 1 篇；`eladmin` 中英 6 篇），`SECURITY.md`、`AGENTS.md`、issue 模板等非文档内容未收录。
- 第二批许可证：`kubernetes/website` CC BY 4.0、`ruoyi-vue-pro`/`yudao-cloud`/`spring-boot-demo` MIT、`JeecgBoot`/`pig`/`eladmin` Apache-2.0、`halo` GPL-3.0（注意开源义务）、`miaosha` 未声明许可（仅学习参考）。
