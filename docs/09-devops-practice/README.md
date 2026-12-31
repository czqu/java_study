# 09 · DevOps 实践与 Java 实战项目

> 本目录收录 Docker / Kubernetes 中文运维教程，以及 Java 实战项目（电商系统、Spring Boot 整合案例）的官方文档与教程。
> 全部为纯文字资料（Markdown，另有少量 `.txt` 示例清单），图片未下载，文中的本地图片链接已改写为指向原仓库固定 commit 的
> `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/...` 地址，在线阅读需联网。

## 目录结构

```
09-devops-practice/
├── docker_practice/                 《Docker 从入门到实践》（中文全书 + 英文版 en/）
├── docker-cheat-sheet/              Docker 命令速查表（中/英/西/葡/俄多语言）
├── kubernetes-handbook/             《Kubernetes 指南》feiskyer
├── kubernetes-handbook-rootsongjc/  《Kubernetes 手册》rootsongjc
├── mall-learning/                   mall 电商项目学习教程（架构/数据库/技术栈/部署全套）
├── mall/                            mall 项目 README 与参考文档
├── mall-swarm/                      mall-swarm（Spring Cloud 版）README 与参考文档
├── litemall/                        litemall 开源商城 README 与设计文档
├── newbee-mall/                     newbee-mall 商城 README 与 API/开发文档
├── Springboot-Notebook/             Spring Boot 整合中间件/功能案例教程
├── spring-boot-examples/            ityouknow Spring Boot 学习示例说明
├── SpringBoot-Learning/             Spring Boot 基础教程（程序猿 DD）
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

## 推荐阅读顺序

1. **容器入门**：`docker_practice` 第一部分（01~06 章，安装/镜像/容器/仓库）→ 配合 `docker-cheat-sheet/zh-cn/README.md` 随手查命令。
2. **镜像与编排基础**：`docker_practice` 第二部分（07 Dockerfile、08 数据、09 网络、10 Buildx、11 Compose）→ 12 章底层实现按兴趣阅读。
3. **Kubernetes 概念与搭建**：`docker_practice` 13~14 章（Kubernetes 概念、搭建）→ `kubernetes-handbook`（feiskyer）从 `introduction/`、`concepts/` 到 `setup/`、`practice/`、`troubleshooting/`。
4. **Kubernetes 进阶**：`kubernetes-handbook-rootsongjc` 按 `pod/`、`scheduling/`、`storage/`、`networking/`、`auth/`、`observability/`、`operation/`、`devops/`、`service-mesh/`、`ai-native/` 顺序阅读。
5. **运维实战（以 mall 为例）**：`mall-learning/docs/deploy/`（Docker、Docker Compose、Jenkins、K8s 部署）与 `mall-learning/docs/reference/`（各类中间件的 Docker 启动、Linux/Jenkins/GitLab/ELK 等实战）。
6. **Java 实战项目**：先读 `mall/README.md`、`mall-learning/README.md` 了解整体架构 → `mall-learning/docs/architect/`、`database/`、`technology/` → 再看 `mall-swarm/README.md`（微服务版）和 `litemall/README.md`、`newbee-mall/README.md` 做横向对比。
7. **Spring Boot 整合案例**：`Springboot-Notebook/README.md` 按案例索引挑读；`SpringBoot-Learning/README.md` 与 `spring-boot-examples/2.x/README.md` 作为系统化基础教程。

## 统计

- 来源仓库：**12** 个
- Markdown 文件：**1094** 个（其中来源文档 1092 个，本目录 `README.md`、`SOURCES.md` 2 个；另有 7 个 `.txt`：Docker 构建说明与 K8s 示例清单；`licenses/` 下 12 份许可证/声明文本）
- 总文件数：**1113**，总大小：**约 12MB**
- 语言：中文为主；`docker_practice/en/` 与 `docker-cheat-sheet/` 非中文子目录为英文（后者另有西/葡/俄译文）

## 说明与约定

- 仅收录文字资料（`.md` / `.txt`），未收录源码、前端资源、图片、PDF 等二进制文件。
- `newbee-mall` 中第三方前端插件目录（`src/main/resources/static/.../chartjs2/docs`）下的 vendor Markdown 已剔除；`SpringBoot-Learning` 中 Swagger 自动生成的 asciidoc/markdown 产物已剔除；原仓库中 5 个 0 字节占位 Markdown（`kubernetes-handbook/network/canal|kope|nuage/index.md`、`Springboot-Notebook` 中 `springboot-work-flowable`、`springboot-banner` 的 README）未收录。
- `mall-learning`、`mall`、`mall-swarm`、`litemall`、`newbee-mall` 的正文图片（架构图、演示截图等）未下载，链接已指向原仓库固定 commit，可直接在线查看。
- 两个 Kubernetes 中文指南（feiskyer 与 rootsongjc）内容定位不同、重复度低，均予保留；阅读新版本请优先 `kubernetes-handbook-rootsongjc`。
- 许可证：详见 [SOURCES.md](SOURCES.md) 与 `licenses/`；未声明许可证的仓库仅作个人学习参考，版权归原作者。
