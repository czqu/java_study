# 来源清单（SOURCES）
> **图片说明（2027-01-01 更新）**：本目录文档引用的图片现已全部下载、压缩并集中存放在仓库根目录的 `docs/_assets/`，正文中的图片链接已改写为本地相对路径（离线可看图）。本文件及 `SOURCES.md` 中早先关于“图片外链 / 未落盘 / 需联网看图”的描述属于历史记录，不再适用；详情见根目录 `README.md`。


本目录收集开源项目中**中间件**相关文字资料（消息队列、RPC、注册中心/配置中心、Netty 网络框架、分布式事务、可观测性、分库分表等）。

- 采集时间：2026-12-31（第一批 16 个来源）；2027-01-01（第二批补充 9 个来源：Sentinel、Apollo、XXL-JOB、PowerJob、Canal、Hmily、APISIX、ShenYu、Nginx 教程）；2027-01-01 第二批第二波补充 7 个来源目录 / 11 个仓库条目（Pulsar + Pulsar Wiki、Pulsar Site、ActiveMQ Classic + Artemis、Istio、Prometheus Docs + Server、OpenTelemetry、gRPC + gRPC-Java）
- 采集方式：`git clone --depth 1 --filter=blob:none --sparse` 稀疏克隆（默认分支 HEAD），仅拷贝 `.md` / `.txt` 文字文件，保留仓库内原相对路径（ZooKeeper 官网 `.mdx` 文档转为 `.md`，见备注）；图片未下载，正文中的相对图片链接已改写为指向原仓库固定 commit 的 `raw.githubusercontent.com` 链接。GitHub Wiki 仓库（`*.wiki.git`）单独浅克隆，内容放在对应来源的 `wiki/` 子目录（见第二节）。
- 许可证文本统一存放在 [`licenses/`](./licenses/)。

## 一、来源总表

| # | 仓库 | 链接 | commit (SHA) | License | 拷贝范围 | 文件数 | 大小 | 备注 |
|---|------|------|--------------|---------|----------|--------|------|------|
| 1 | `apache/rocketmq` | https://github.com/apache/rocketmq | `0f3e45a16fb40758d95b3911ab864edb0c791dc3` | Apache-2.0 | `docs/cn/`、`docs/en/`（仅 md）、`README.md` | 89 | 0.84 MB | RocketMQ 官方设计/架构/最佳实践/运维文档，含中文设计文档与英文 Design_* 专题 |
| 2 | `apache/rocketmq-site` | https://github.com/apache/rocketmq-site | `c2d994cb755407a9874a722bcb4a714c146d4591` | 原仓库未声明许可证（无 LICENSE 文件），仅供个人学习参考，版权归原作者 / Apache RocketMQ 社区 | `docs/`（仅 md）、`README.md` | 51 | 0.47 MB | RocketMQ 新版官网文档（5.x：introduction/quickstart/producer/consumer/deployment/bestPractice/streams/mqtt/eventbridge/connect/security/FAQ） |
| 3 | `apache/kafka-site` | https://github.com/apache/kafka-site | `3e9c8bedf7dd258826a0dd544dd946b579c91b29` | Apache-2.0 | `content/en/44/`（仅 md，最新 4.4 单版本）、`content/en/design.md`、`protocol.md`、`intro.md`、`quickstart.md`、`uses.md`、`content/en/documentation/`、`README.md` | 143 | 1.54 MB | Kafka 官方英文文档，仅取最新 4.4 版核心文档（未收 0.x~4.3 历史版本、blog、generated HTML） |
| 4 | `rabbitmq/rabbitmq-website` | https://github.com/rabbitmq/rabbitmq-website | `cde27b98a41baf50c664cc7918517643c2bda06e` | MPL-2.0 + Apache-2.0（双许可，见 `licenses/`） | `docs/`、`tutorials/`（仅 md）、`README.md` | 264 | 3.93 MB | RabbitMQ 官方文档与 1~7 号教程；未收 `versioned_docs/`（历史版本，915 md）与 `blog/` |
| 5 | `apache/dubbo-website` | https://github.com/apache/dubbo-website | `61552b91fbb5c5f119102831cdff36025b3da6b5` | Apache-2.0 | `content/zh-cn/docs/`（Dubbo 3 文档）、`content/zh-cn/docsv2.7/`（2.7 文档）、`content/zh-cn/overview/mannual/`（各语言 SDK 手册）、`README.md` | 1031 | 4.07 MB | Dubbo 官方中文文档；未收英文、blog、news、community、demo 等 |
| 6 | `netty/netty` | https://github.com/netty/netty | `8b90ae4107e68448f3a8ea6abdd7080ee8e93560` | Apache-2.0 | `README.md`、`codec-http3/README.md`、`codec-native-quic/README.md`、`docker/README.md` | 4 | 8 KB | Netty 仓库本身文字文档很少（官方文档在 netty.io），仅留 README 入口 |
| 7 | `waylau/netty-4-user-guide` | https://github.com/waylau/netty-4-user-guide | `320fc7115364626c22be2d602855fa461af7c5d9` | 原仓库未声明 LICENSE，仅供个人学习参考，版权归原作者 | 全部 md（`Preface/`、`Architectural-Overview/`、`Getting-Started/`、`README.md`、`SUMMARY.md`） | 21 | 57 KB | 《Netty 4.x 用户指南》中文翻译（GitBook 结构，入口 `SUMMARY.md`） |
| 8 | `huang054/netty-study` | https://github.com/huang054/netty-study | `4d7632fc0cbee3fff735ad92832bf64bb65a76cd` | Apache-2.0 | `README.md` | 1 | 118 KB | 中文 Netty 源码学习笔记（基于 4.1.41.Final），单篇长文 |
| 9 | `apache/zookeeper` | https://github.com/apache/zookeeper | `2af572864349715886bac92d494926ca53c71335` | Apache-2.0 | `README.md`、`README_packaging.md`、`zookeeper-website/` 官网文档（`_mdx/**` 35 篇，转为 `.md` 置于 `zookeeper/zookeeper-website/docs/`）、`zookeeper-specifications/`（Zab/系统协议规范 md）、`zookeeper-recipes/` 与 `zookeeper-contrib/` 各模块 `README.txt` | 56（42 md + 14 txt） | 0.54 MB | ZooKeeper 官方文档已迁入仓库内 React 站点（mdx），已转 md 并把 `/docs-images/` 改为 raw 链接；另含 Zab 协议 TLA+ 规范文档 |
| 10 | `alibaba/nacos` | https://github.com/alibaba/nacos | `50ec0a595f4a829b7994e1d789e9800caad4246e` | Apache-2.0 | `README.md`、`doc/*.md`（设计草稿/迁移清单等 4 篇） | 5 | 0.20 MB | Nacos 源码仓库文字资料较少（完整文档在 nacos-group 网站仓库，见下一条） |
| 11 | `nacos-group/nacos-group.github.io` | https://github.com/nacos-group/nacos-group.github.io | `3885e7c6560e88fd30a3022fe59a3823805d0ea4` | Apache-2.0 | `src/content/docs/latest/zh-cn/`（仅 md）、`README.md`、`README.zh_CN.md` | 123 | 2.10 MB | Nacos 官方中文文档（最新版：概念、快速开始、运维、Java/Go/Python SDK、配置/服务管理、插件、AI 相关等） |
| 12 | `apache/seata` | https://github.com/apache/seata | `fcb94c7eb423c27c1709cab5e6be10a3792e2c8c` | Apache-2.0 | `README.md`、`CONTRIBUTING_CN.md`、`changes/zh-cn/`、`changes/en-us/` | 36 | 0.47 MB | Seata 源码仓库内仅有发布说明（`changes/zh-cn` 为中文 Release Notes），使用/原理文档未随仓库维护，未镜像 |
| 13 | `apache/skywalking` | https://github.com/apache/skywalking | `ac3139703185d27838ae120e71ef9180e454b3f8` | Apache-2.0 | `docs/en/`（仅 md）、`README.md` | 292 | 3.35 MB | SkyWalking 官方英文文档（概念与设计、探针、OAP 后端配置、UI、SWIP 提案、变更记录等）；仓库内中文 `docs/zh` 已移除，中文资料见 skywalking-website |
| 14 | `apache/skywalking-website` | https://github.com/apache/skywalking-website | `e680b2f30bd9e8a4e17f822dbdd7ac830c5d750e` | Apache-2.0 | `content/zh/`（仅 md）、`README.md` | 133 | 1.14 MB | SkyWalking 官网中文博客/实践文章（监控微服务、源码解析、告警、Profiling、Kubernetes 等） |
| 15 | `apache/shardingsphere` | https://github.com/apache/shardingsphere | `b65733816d4401106a87f000b8b67cbf187e1491` | Apache-2.0 | `docs/document/`（overview、quick-start、features、faq、reference，以及 user-manual 中的 `.cn.md`）、`README.md`、`README_ZH.md` | 426 | 1.29 MB | ShardingSphere 官方文档中文版为主（保留部分英文 `.en.md`）；未收 dev-manual/build-manual/test-manual/blog/community |
| 16 | `doocs/source-code-hunter` | https://github.com/doocs/source-code-hunter | `167c70932657cc565321dbca8d881d551ebc81e9` | CC BY-SA 4.0 | `docs/rocketmq/`（13 篇）、`docs/nacos/`（1 篇）、`docs/Redis/`（2 篇）、`docs/SpringCloud/`（3 篇）、`README.md` | 19 | 0.29 MB | Doocs 源码赏析：RocketMQ 存储/消费全流程、Nacos 服务发现、Redis 数据结构、Spring Cloud OpenFeign/Gateway 笔记 |

**合计（第一批）**：16 个来源；正文文件 2694 个（2680 个 `.md` + 14 个 `.txt`），license/notice 文件 23 个，加上本目录 `README.md`、`SOURCES.md` 共 **2719 个文件**；`du -sh` 显示约 **30 MB**（纯文本实际字节数约 21.7 MB），低于 40 MB 上限。

**合计（第一 + 第二批第一波）**：25 个来源；正文文件 3347 个（3332 个 `.md` + 15 个 `.txt`），license/notice 文件 39 个，加上 `README.md`、`SOURCES.md` 共 **3388 个文件**；`du -sh` 显示约 **38 MB**（纯文本实际 27.32 MiB ≈ 28.7 MB）。

**合计（第一 + 第二批第一波 + 第二波，当前状态）**：40 个仓库条目归并为 32 个来源目录（第一批 16 + 第一波 13 个仓库条目 / 9 个目录 + 第二波 11 个仓库条目 / 7 个目录）；正文文件 5249 个（5110 个 `.md` + 15 个 `.txt` + 124 个 `.adoc`），license/notice 文件 58 个（含 7 份无许可 NOTE），加上 `README.md`、`SOURCES.md` 共 **5309 个文件**；`du -sh` 显示约 **58 MB**（纯文本实际 39.51 MiB ≈ 41.43 MB），低于 80 MB 上限、5309 ≤ 12000 文件上限。

## 一之二、第二批补充来源（2027-01-01）

| # | 仓库 | 链接 | commit (SHA) | License | 拷贝范围 | 文件数 | 大小 | 备注 |
|---|------|------|--------------|---------|----------|--------|------|------|
| 17 | `alibaba/Sentinel` | https://github.com/alibaba/Sentinel | `a3f40ba8e900c8489bd520274739f17235a7721c`（分支 `1.8`，即默认分支） | Apache-2.0 | `README.md`、`doc/`、各模块 `README.md`（共 57 篇；跳过 `.github/` 模板） | 57 | 0.14 MB | 限流熔断组件 Sentinel（1.8 分支）：仓库仅有 README 与适配器/数据源/Demo 模块说明，完整手册在 Wiki（下一条） |
| 18 | `alibaba/Sentinel.wiki` | https://github.com/alibaba/Sentinel.wiki | `ba797612b5f2e55a703fe07c0f7fa3995e6975a6`（`master`） | **原 Wiki 仓库未单独声明许可证**（主仓库为 Apache-2.0），仅供个人学习参考，版权归原作者/社区 | 全部 `.md`（62 篇），置于 `sentinel/wiki/`；未收 `image/` 图片 | 62 | 0.46 MB | Sentinel 中文/英文 Wiki：流量控制、熔断降级、热点参数、系统自适应、集群流控、网关限流、控制台、动态规则、启动配置项、实时监控、框架适配等 |
| 19 | `apolloconfig/apollo` | https://github.com/apolloconfig/apollo | `a8eeeb618a0d598bfac17b8888b869b2793db19f`（`master`） | Apache-2.0 | 根目录 `*.md`（README/CHANGES/CONTRIBUTING 等 7 篇）、`docs/`（`zh/` 与 `en/`，76 篇）、`changes/`（12 篇）、`apollo-audit/`、`e2e/`、`scripts/sql/migration/` 内 md；跳过 `.github/` | 99 | 1.18 MB | 携程 Apollo 配置中心官方文档：设计、部署、Portal、客户端 SDK、扩展、FAQ、Release Notes；中文为主另附英文同构文档 |
| 20 | `apolloconfig/apollo.wiki` | https://github.com/apolloconfig/apollo.wiki | `c65ba6b6105c168a4bf0cc8a9dd0459db1b059f8`（`master`） | **原 Wiki 仓库未单独声明许可证**（主仓库为 Apache-2.0），仅供个人学习参考，版权归原作者/社区 | 全部 `.md`（26 篇），置于 `apollo/wiki/` | 26 | 0.34 MB | Apollo 中文 Wiki：使用指南、开发指南、开放平台、分布式部署、核心概念、客户端指南、FAQ、邮件模板样例等 |
| 21 | `xuxueli/xxl-job` | https://github.com/xuxueli/xxl-job | `693d27640be76d02ed7214ede57ce75f7f9ebb71`（`master`） | **GPL-3.0**（附 `NOTICE`，见 `licenses/xuxueli__xxl-job-LICENSE`、`-NOTICE`） | `README.md`、`doc/XXL-JOB官方文档.md`、`doc/XXL-JOB-English-Documentation.md` | 3 | 0.33 MB | XXL-JOB 分布式任务调度官方中/英文文档；未收 `doc/` 下图片与 `.key` 源文件 |
| 22 | `PowerJob/PowerJob` | https://github.com/PowerJob/PowerJob | `0f7817215faaeb4c563c74668e99a2b4f80825ee`（`master`） | Apache-2.0 | `README.md`、`README_zhCN.md`、`SECURITY.md`、`others/sql/upgrade/README.md`、`powerjob-remote/powerjob-remote-impl-mu/DESIGN.md` | 5 | 0.03 MB | PowerJob 仓库内文字资料较少（完整文档在官网 powerjob.cn）；保留中/英文 README、SQL 升级说明与远程通信设计文档 |
| 23 | `alibaba/canal` | https://github.com/alibaba/canal | `89ce385dd94a8d48bf5916ed914b8be67da2e172`（`master`） | Apache-2.0 | `README.md`、`SECURITY.md`、`RELEASE.txt`、`client-adapter/README.md`、`charts/README.md`、`docker/base/README.md` | 6（5 md + 1 txt） | 0.04 MB | Canal 源码仓库文字资料较少（主体文档在 Wiki，下一条）；保留 README 与 Release Notes |
| 24 | `alibaba/canal.wiki` | https://github.com/alibaba/canal.wiki | `eb5dc71079ab291dcc290e36d86d603c1aad45c4`（`master`） | **原 Wiki 仓库未单独声明许可证**（主仓库为 Apache-2.0），仅供个人学习参考，版权归原作者/社区 | 全部 `.md`（39 篇），置于 `canal/wiki/`；未收 `imgs/` 图片 | 39 | 0.25 MB | Canal 全量 Wiki（中/英）：QuickStart、AdminGuide/Admin、ClientAdapter/ClientAPI、Sync-RDB/ES/HBase、Kafka/RocketMQ/aliyun RDS、BinlogChange（5.6/8/MariaDB）、TableMetaTSDB、DevGuide、Performance、FAQ |
| 25 | `dromara/hmily` | https://github.com/dromara/hmily | `52dc6ba3a44f9ade8d49bcc6ad49485ef9879c49`（`master`） | Apache-2.0 | `README.md`、`README_CN.md`、两个 demo 子模块 `README.md` | 4 | 0.01 MB | Hmily 分布式事务（TCC/TAC/XA）源码仓库说明与中文 README |
| 26 | `dromara/hmily.wiki` | https://github.com/dromara/hmily.wiki | `560e04ce97ac39bb0b9c6e44bc5288411ca2b201`（`master`） | **原 Wiki 仓库未单独声明许可证**（主仓库为 Apache-2.0），仅供个人学习参考，版权归原作者/社区 | 全部 `.md`（9 篇），置于 `hmily/wiki/`；未收 `tcc.png`/`tccFlow.png` | 9 | 0.02 MB | Hmily Wiki（英文为主）：home、Theory、Start-Admin、Configuration、Spring-Boot-Starter、SpringCloud/Dubbo 快速开始与指南 |
| 27 | `apache/apisix`（另核对 `apache/apisix-website`） | https://github.com/apache/apisix 、https://github.com/apache/apisix-website | `c5e1235d8894a6bc9ec7e89bfcf51f5227ff2e43`（`master`）；另核对 website `9f3ce8d566d0447341fba3478839b5130456198c`（`master`） | Apache-2.0（附 `NOTICE`） | 仓库 `README.md` + `docs/zh/latest/` 全部 `.md`（182 篇，含 116 篇插件文档） | 183 | 2.63 MB | APISIX 官方中文文档（避免与 website 仓库重复只收一份）：架构设计、术语、快速开始、Admin/Control/Status API、插件、服务发现、证书/mTLS、Stream、可观测、调试、开发指南、FAQ；`apisix-website` 中文内容零散（仅 8 篇 i18n），未重复收录 |
| 28 | `apache/shenyu-website`（另核对 `apache/shenyu`） | https://github.com/apache/shenyu-website 、https://github.com/apache/shenyu | `1d500ec1a824be2782ec393bbbbdf781d91ff6ae`（`main`）；仓库 `apache/shenyu` 仅 `README.md`，未单独收录 | Apache-2.0（附 `NOTICE`） | `i18n/zh/docusaurus-plugin-content-docs/current/` 全部 `.md`（149 篇），保留原相对路径 | 149 | 0.92 MB | Apache ShenYu 官网中文文档当前版：设计（数据同步/流控/注册中心/SPI/WASM）、快速开始（HTTP/Dubbo/gRPC/Spring Cloud 等）、部署、用户指南、插件中心（代理/容错/缓存/安全/可观测/AI/MCP 等）、开发者、运维；未收历史 `versioned_docs/`（2.4~2.7 重复度高的多版本）与英文文档 |
| 29 | `dunwu/nginx-tutorial` | https://github.com/dunwu/nginx-tutorial | `452bc2d0d3b74d0d40cab700cab278a9b6bc5f2a`（`master`） | **CC BY-SA 4.0**（见 `licenses/dunwu__nginx-tutorial-LICENSE`） | 全部 `.md`（11 篇：`README.md`、`docs/` 8 篇、`examples/` 2 篇） | 11 | 0.18 MB | Nginx 中文教程：简介、快速开始、配置详解、运维、FAQ；`examples/` 下 Java/Tomcat 示例代码未拷贝（仅保留说明 md） |

**第二批合计**：对应任务口径的 **9 组新来源**，实际新增 **13 个仓库条目**（Sentinel/Apollo/Canal/Hmily 各为主仓库 + 独立 Wiki 仓库，其余 5 组为单仓库）；正文文件 653 个（652 `.md` + 1 `.txt`）；新增 license/notice/NOTE 文件 16 个（12 份 LICENSE/NOTICE + 4 份 Wiki 无许可 NOTE）；合计新增 669 个文件、正文约 6.5 MiB（约 6.9 MB），`du -sh` 由约 30 MB 增至约 38 MB。

## 一之三、第二批第二波补充来源（2027-01-01）

| # | 仓库 | 链接 | commit (SHA) | License | 拷贝范围 | 文件数 | 大小 | 备注 |
|---|------|------|--------------|---------|----------|--------|------|------|
| 30 | `apache/pulsar` | https://github.com/apache/pulsar | `29139f507c0b2b1505f555643791fe421226d0b3`（`master`） | Apache-2.0（附 `NOTICE`） | 根目录 `README.md`、`ARCHITECTURE.md`、`faq.md`、`SECURITY.md`、`CONTRIBUTING.md`，`spec/scalable-topics/`（13 篇）、`deployment/kubernetes/`、`docker-compose/`、`pulsar-client-cpp/`、`pulsar-functions/instance/src/main/python/`、`grafana/`、`microbench/`、`wireshark/` 的 README；置于 `pulsar/` | 26 | 0.23 MB | Pulsar 源码仓库本身无 `docs/` 目录（官方文档在 `pulsar-site`），本来源收仓库内架构/FAQ/可伸缩 Topic 规范/K8s 部署/模块说明；未收代码与测试/Agent 说明文件 |
| 31 | `apache/pulsar.wiki` | https://github.com/apache/pulsar.wiki | `ce7dcbfd5b360ebf1f4885aaf19932f9709020c9`（`master`） | **原 Wiki 仓库未单独声明许可证**（主仓库为 Apache-2.0），仅供个人学习参考，版权归原作者/社区 | 全部 `.md`（130 篇），置于 `pulsar/wiki/`；未收 `img/` 图片（正文 3 处图片改写为 Wiki raw 外链） | 130 | 0.68 MB | 官方 Wiki：PIP 设计提案（事务、分层存储、KoP、大批量、SNI 路由等）、CVE 安全公告、Apache 成熟度评估、Home/安全公告索引；经核对为有效内容（非空壳） |
| 32 | `apache/pulsar-site` | https://github.com/apache/pulsar-site | `8f9238bf471622f87ec602228d0b76b9a770e737`（`main`） | **原仓库根目录无 LICENSE 文件**（Apache Pulsar 官网 Docusaurus 站点）；已写 `licenses/apache__pulsar-site-LICENSE-NOTE.txt` | `docs/`（260 篇当前版文档）、`static/reference/next/`（64 篇配置/客户端/CLI/Admin 参考）、`README.md`；置于 `pulsar-site/` | 325 | 3.53 MB | Pulsar 官方英文文档核心：概念（消息/架构/多租户/事务/分层存储/Broker 负载均衡）、部署（Standalone/Docker/K8s/Helm/裸机/监控）、客户端与教程、Schema、事务、IO 连接器、Functions、安全、运维、PIP 参考；未收 35 个历史版本 `versioned_docs/`、`static/reference` 历史版、`blog/`、`static/api`（javadoc HTML） |
| 33 | `apache/activemq-website` | https://github.com/apache/activemq-website | `ccdcbf83fe63a5c6542c4e3233d8dcf056038b09`（`main`） | **原仓库根目录无 LICENSE 文件**（Apache ActiveMQ 官网）；项目主仓库 `apache/activemq` 为 Apache-2.0（已附 `licenses/apache__activemq-LICENSE`、`-NOTICE` 供参考），本站点写 NOTE | `src/components/classic/**`（仅 `.md`，505 篇）、`README.md`；保留原相对路径于 `activemq/` | 506 | 2.08 MB | ActiveMQ Classic 官方英文文档：概念/特性/用户手册、Broker/传输/连接 URI 配置、协议（AMQP/STOMP/MQTT/OpenWire）、持久化、集群/主从、安全、FAQ 等；未收 `documentation/maven/`（生成的 Maven 报告）、`cms/`、`nms/`（C++/.NET 客户端 API 文档与 javadoc 生成物）；另核对 `apache/activemq`（`c8f0f7cc...`）仅含 README/示例说明，无独立文档，未单独拷贝 |
| 34 | `apache/activemq-artemis` | https://github.com/apache/activemq-artemis | `636c1c01638e36f34c6bd2e245ef380463b7a704`（`main`） | Apache-2.0（附 `NOTICE`） | `docs/user-manual/`、`docs/migration-guide/`、`docs/hacking-guide/`（仅 `.adoc`，124 篇）、`README.md`、`SECURITY.md`、`docs/resources/README.md`（重命名 `docs-resources-README.md`）；置于 `activemq/artemis/` | 127（124 adoc + 3 md） | 1.35 MB | ActiveMQ Artemis 官方文档补充（`activemq-website` 不含 Artemis 完整手册）：用户手册（地址模型、配置、集群/高可用、联邦、持久化、协议、日志等）、Classic 迁移指南、构建开发指南；未收图片与 `docs/resources` 的字体/CSS 资源 |
| 35 | `istio/istio.io` | https://github.com/istio/istio.io | `a8d2a76822e6f2c1c84ee452a486214972fa72e8`（`master`） | Apache-2.0 | `content/zh/docs/**`（仅 `.md`，436 篇），保留原相对路径于 `istio/content/zh/docs/` | 436 | 2.22 MB | Istio 服务网格官方中文文档：overview（什么是 Istio/为何选择/数据面模式/快速开始）、concepts（流量管理/安全/可观测性/扩展性）、tasks、guides、ops（部署/配置/最佳实践/常见问题/诊断工具）、setup、ambient（环境模式）、examples、reference、releases；未收多语言 `content/{en,es,uk}`、`blog/`、`news/`、`about/`、`archive/`、站点源码与图片 |
| 36 | `prometheus/docs` | https://github.com/prometheus/docs | `2397028e2a89442aa38efd02d61b3c7cdff32b96`（`main`） | Apache-2.0（附 `NOTICE`） | `docs/`（仅 `.md`，70 篇）、`README.md`；置于 `prometheus/` | 71 | 0.84 MB | Prometheus 官网文档站点仓库内容：introduction、concepts、guides（TLS/BasicAuth/Node Exporter/OpenTelemetry 等）、instrumenting（客户端库/导出器/暴露格式）、practices（命名/直方图/规则/告警/远程写）、specs、tutorials、visualization、operating、alerting 索引；未收站点源码与其他仓库镜像内容 |
| 37 | `prometheus/prometheus` | https://github.com/prometheus/prometheus | `cd2d6af3ef6ac7f206541a03581df807ad6aff1f`（`main`） | Apache-2.0（附 `NOTICE`） | `docs/`（仅 `.md`，30 篇）、`README.md`；置于 `prometheus/prometheus/` | 31 | 0.62 MB | Prometheus Server 官方核心文档（`prometheus/docs` 站点构建时从此仓库拉取）：getting_started、installation、configuration（配置参考/告警规则/记录规则/模板/HTTPS/promtool/单元测试）、querying（basics/operators/functions/examples/API/remote read）、storage、federation、http_sd、management_api、feature_flags、migration、command-line、prometheus_agent 等；未收代码 |
| 38 | `open-telemetry/opentelemetry.io` | https://github.com/open-telemetry/opentelemetry.io | `8ba12882fbacb1bbebc3823c0521e41330f553bf`（`main`） | **内容 CC BY 4.0**（`LICENSE`）+ **代码 Apache-2.0**（`LICENSE-CODE`），双许可均已保留 | `content/zh/docs/**`（仅 `.md`，186 篇），保留原相对路径于 `opentelemetry/content/zh/docs/` | 186 | 1.30 MB | OpenTelemetry 官方中文文档：概念/组件/术语/可观测性入门、信号（Trace/Metrics/Logs/Baggage）、采样/资源/上下文传播、Collector（架构/配置/部署/扩缩容/容错/管理/排障/构建）、语言 SDK（Java/Go/Python/JS 等）、零代码自动埋点、Demo、Kubernetes、迁移、安全、贡献指南；未收英文与其他语言 `content/*`、`blog/`、`ecosystem/` 与站点源码 |
| 39 | `grpc/grpc.io` | https://github.com/grpc/grpc.io | `e27153c2c6dc2fcb3e6e5711a5cbec6f26ace805`（`main`） | **内容 CC BY 4.0 + 代码 Apache-2.0**（仓库 `LICENSE` 合并声明，已保留） | `content/en/docs/_index.md`、`quickstart.md`、`tutorials.md`、`protoc-installation.md`、`what-is-grpc/`、`guides/`（25 篇）、`platforms/`、`languages/_index.md`、`languages/java/`（6 篇），`README.md`；置于 `grpc/` | 53 | 0.25 MB | gRPC 官方英文文档核心（该仓库无中文文档，`content/` 仅 `en`）：介绍与核心概念、快速开始、认证/错误/状态码/性能/基准/重试/对冲/超时/取消/拦截器/元数据/压缩/健康检查/反射/Keepalive/流控/负载均衡/可观测指标等指南、Java 语言指南；未收其他语言指南、`blog/`、`showcase/`、`community/` 与站点源码 |
| 40 | `grpc/grpc-java` | https://github.com/grpc/grpc-java | `5966d30f15d6aad185fca28730487add5ac1dae2`（`master`） | Apache-2.0（附 `NOTICE.txt`） | 根目录 `*.md`（README、COMPILING、CONTRIBUTING、GOVERNANCE、MAINTAINERS、RELEASING、SECURITY、CODE-OF-CONDUCT）与 `documentation/`（3 篇），置于 `grpc/grpc-java/` | 11 | 0.08 MB | gRPC-Java 仓库文字说明：README、编译/贡献/发布/安全说明、Android BinderChannel、Server Reflection 教程；未收 `examples/` 各示例 readme 与代码 |

**第二波合计**：7 个来源目录、11 个仓库条目；正文文件 1902 个（1778 `.md` + 124 `.adoc`，无新增 `.txt`）；新增 license/notice/NOTE 文件 19 个（15 份 LICENSE/NOTICE + 3 份无许可 NOTE + 1 份 `LICENSE-CODE`）；合计新增 1921 个文件、正文约 12.56 MiB（约 13.17 MB），`du -sh` 由约 38 MB 增至约 58 MB。

## 二、许可证说明

- Apache 基金会项目（rocketmq、kafka-site、dubbo-website、netty、zookeeper、seata、skywalking、skywalking-website、shardingsphere、nacos、nacos-group.github.io、netty-study）：**Apache License 2.0**，已在 `licenses/` 保留 `LICENSE` 与对应 `NOTICE` 文本（`licenses/<owner>__<repo>-LICENSE`、`licenses/<owner>__<repo>-NOTICE`）。
- `rabbitmq/rabbitmq-website`：双许可 **MPL-2.0 / Apache-2.0**，两份文本均已保留（`rabbitmq__rabbitmq-website-LICENSE-MPL-2.0`、`rabbitmq__rabbitmq-website-LICENSE-Apache-2.0`），并附 `NOTICE`。
- `doocs/source-code-hunter`：**CC BY-SA 4.0**（非 Apache），`licenses/doocs__source-code-hunter-LICENSE`。
- `apache/rocketmq-site` 与 `waylau/netty-4-user-guide`：**原仓库未声明许可证**（仓库根目录无 LICENSE 文件），仅供个人学习参考，版权归原作者/社区所有；如对外分发请先联系原作者。
- 第二批新增中 **Apache License 2.0** 的来源：`alibaba/Sentinel`、`apolloconfig/apollo`、`PowerJob/PowerJob`、`alibaba/canal`、`dromara/hmily`、`apache/apisix`（含 `NOTICE`）、`apache/shenyu-website`（含 `NOTICE`）；对应 LICENSE/NOTICE 已复制到 `licenses/`（文件名 `owner__repo-LICENSE` / `-NOTICE`）。
- `xuxueli/xxl-job`：**GPL-3.0**（附 `NOTICE`），`licenses/xuxueli__xxl-job-LICENSE`、`licenses/xuxueli__xxl-job-NOTICE`；如再分发需遵守 GPL 传染性条款。
- `dunwu/nginx-tutorial`：**CC BY-SA 4.0**（非软件许可），`licenses/dunwu__nginx-tutorial-LICENSE`，转载需署名并以相同方式共享。
- 4 个 Wiki 仓库（`alibaba/Sentinel.wiki`、`apolloconfig/apollo.wiki`、`alibaba/canal.wiki`、`dromara/hmily.wiki`）：**原 Wiki 仓库根目录无 LICENSE/NOTICE，未单独声明许可证**；其内容按惯例随主仓库（均为 Apache-2.0）发布，本目录已写 `licenses/<owner>__<repo>.wiki-LICENSE-NOTE.txt` 说明，仅供个人学习参考，版权归原作者/社区所有。
- **第二批第二波（2027-01-01）**：
  - **Apache License 2.0**：`apache/pulsar`（附 `NOTICE`）、`apache/activemq`（附 `NOTICE`，作为 ActiveMQ 官网文档参考许可）、`apache/activemq-artemis`（附 `NOTICE`）、`istio/istio.io`、`prometheus/docs`（附 `NOTICE`）、`prometheus/prometheus`（附 `NOTICE`）、`grpc/grpc-java`（附 `NOTICE.txt`）；对应文本已复制到 `licenses/`。
  - **内容 CC BY 4.0 + 代码 Apache-2.0（双许可）**：`open-telemetry/opentelemetry.io` 保留 `LICENSE`（CC BY 4.0）与 `LICENSE-CODE`（Apache-2.0）；`grpc/grpc.io` 的 `LICENSE` 同时声明内容 CC BY 4.0、代码与示例 Apache-2.0。转载/复用文档内容需署名并注明许可。
  - **原仓库无 LICENSE 文件**：`apache/pulsar.wiki`、`apache/pulsar-site`、`apache/activemq-website`，分别已写 `licenses/apache__pulsar.wiki-LICENSE-NOTE.txt`、`apache__pulsar-site-LICENSE-NOTE.txt`、`apache__activemq-website-LICENSE-NOTE.txt`；`pulsar.wiki` 按主仓库 Apache-2.0 惯例，`pulsar-site` / `activemq-website` 为 Apache 项目官网文档，版权归 Apache 基金会/社区所有，仅供个人学习参考。

## 三、未收录 / 裁剪说明

| 候选 | 处理 | 原因 |
|------|------|------|
| `apache/kafka-site` 其余 0.x~4.3 版本目录 | 未收 | 单版本 112 篇已覆盖设计/实现/配置/运维/安全/Streams；全量 2941 篇 md 体积与重复度都过高 |
| `rabbitmq/rabbitmq-website` 的 `versioned_docs/`、`blog/` | 未收 | 历史版本文档（915 md）与博客属重复/资讯内容 |
| `apache/dubbo-website` 的英文文档、blog/news/community/users | 未收 | 中文 `docs` + `docsv2.7` + `overview/mannual` 已足够，控制总量 |
| `apache/skywalking` 的 `docs/zh` | 仓库已不存在 | 上游 master 分支仅保留 `docs/en`（315 md，本目录收 291 篇）；中文资料改用 `skywalking-website` 的 `content/zh` |
| `apache/seata` 官网文档 | 未镜像 | Seata 官网文档仓库（`seata/seata-website`、`apache/seata-site` 等）在 GitHub 上均已不可访问/不存在；仅保留仓库内中文 Release Notes 与 README，文档请参见官网 https://seata.apache.org/zh-cn/docs/overview/what-is-seata |
| `apache/shardingsphere` 的 dev/build/test-manual、blog、community | 未收 | 偏开发/流程说明，与中间件使用主题关系较弱 |
| `doocs/source-code-hunter` 的 Netty/Dubbo 部分 | 未收 | 当前 main 分支已无 Netty/Dubbo 目录（仅剩 Spring、JDK、RocketMQ、Nacos、Redis 等），README 中相关链接为历史链接 |
| 独立 Redis/缓存中间件文档仓库 | 未镜像 | 本次任务聚焦 MQ/RPC/注册中心/Netty/事务/可观测性/分库分表；缓存方向仅保留 `source-code-hunter/docs/Redis` 源码笔记 |
| `xuxueli/xxl-job.wiki`、`PowerJob/PowerJob.wiki`、`alibaba/nacos.wiki`（第二批） | 未收录 | 已 `git ls-remote` + 克隆核对：三个 Wiki 仓库当前各仅有 1 个 `Home.md`（28B / 274B / 一份跳转页），无实质内容；xxl-job 官方文档在仓库 `doc/`，PowerJob 完整文档在官网 powerjob.cn，Nacos 文档已由 `nacos-website` 覆盖 |
| `apache/apisix-website`（第二批） | 未重复收录 | 任务要求 APISIX 中文文档只收一份；website 仓库中文仅 8 篇 i18n 零散页面，主体中文文档在 `apache/apisix` 的 `docs/zh/latest`（已收 182 篇），故仅保留 `apache/apisix` |
| `apache/shenyu` 主仓库 + `shenyu-website` 的 `versioned_docs/`、英文文档、blog/news/community | 未收 | 主仓库仅 `README.md`；官网多版本 `versioned_docs`（2.4~2.7，每个版本 plugin-center+user-guide 均 30~50 篇）与当前版重复度高，中文当前版 149 篇已足够；英文与资讯类不属核心 |
| `alibaba/Sentinel` 的 Java 源码、`*.png/gif` 图片 | 未收 | 规约只收文字；Sentinel 文档在 Wiki，仓库仅 README/模块说明，图片全部以 raw 外链方式引用 |
| `alibaba/canal` 的 `imgs/`、`xxl-job` 的 `doc/images` 与 `XXL-JOB架构图.key`、`hmily` Wiki 的 `*.png` | 未收 | 图片/二进制不允许落盘；对应图片已改写为外链 |
| `dunwu/nginx-tutorial` 的 `examples/` 示例代码（Java/Tomcat/nginx.exe 等） | 未收 | 仅收文字说明 `examples/README.md`；示例工程代码与二进制（nginx.exe 等）不在收录范围 |
| `sentinel/wiki/限流.md.txt` | 已删除 | 上游文件为 0 字节，按规约去除空文件（同批次另清理了稀疏克隆产生的 6 个空目录） |
| `apache/pulsar` 代码/测试文件、Agent 说明（`AGENTS.md`/`CLAUDE.md`/`CODING.md`/`CONTRIBUTORS.md`） | 未收 | 与中间件文档主题无关；只保留 README/架构/FAQ/规范/部署说明（26 篇）及 Wiki |
| `apache/pulsar-site` 的 `versioned_docs/`（35 个历史版本，2.2~5.0）、`static/reference/{2.6.x~5.0.x}`、`blog/`、`static/api`、`static/assets` 图片 | 未收 | 历史版本重复度高（单版本 100~260 篇）；`static/api` 为 javadoc 生成的 HTML；图片按规约不落盘（当前版 `/assets/` 链接改写为 `static/assets/` raw 外链） |
| `apache/activemq` 源码仓库、`activemq-website` 的 `documentation/maven/`（生成的 Maven 报告）、`cms/`、`nms/`（API/javadoc 文档）、`src/_classic_releases`、`_news` 等 | 未收 | `apache/activemq` 仅 README/示例 readme，无完整文档；`maven/` 6268 个文件为生成物，`cms`/`nms` 为 .NET/C++ 客户端 API 文档与 javadoc HTML，非核心中间件文档 |
| `apache/activemq-artemis` 的图片、`docs/resources`（字体/CSS）、`artemis-*/src` README、`tests/` | 未收 | 仅收 `docs/` 下 `.adoc`/`.md` 文档；图片按规约外链 |
| `istio/istio.io` 的 `content/{en,es,uk}/docs`、`news/`、`blog/`、`about/`、`archive/`、站点源码与图片 | 未收 | 任务要求只收中文核心 `content/zh/docs`；news/blog 为资讯，archive 为历史版本文档（数百篇重复），多语言非必需 |
| `prometheus/docs` 的站点源码（`src/`、`public/`、`package.json` 等）与 `prometheus/prometheus` 的代码/`tsdb/docs` 等 | 未收 | 只收文档 md；`prometheus/docs` 本身不含 Server 核心文档，已补充 `prometheus/prometheus/docs/`（30 篇） |
| `open-telemetry/opentelemetry.io` 的 `content/en/docs`（451 篇）与其他语言、`content/*/blog`、`ecosystem`、`layouts`/`assets` | 未收 | 已有完整中文 `content/zh/docs`（186 篇），优先中文；仅将中文文档引用的示意图按英文路径/`iconography/` 改写为 raw 外链 |
| `grpc/grpc.io` 的其他语言指南（cpp/csharp/go/python 等 60 篇）、`blog/`、`showcase/`、`community/`、`about/`、站点源码；`grpc/grpc-java` 的 `examples/`、代码 | 未收 | 任务要求语言指南只收 Java 部分；博客/社区/示例代码非核心 |
| `apache/activemq-website` 上游缺失图片（`apollo-project-logo.png`、`/images/module-deps-graph.png`） | 保留原链接 | 上游仓库树中不存在这两个文件（已用 `git ls-tree` 核对），无法映射为 raw 链接，保留原相对/绝对路径 |
| `apache/pulsar-site`、`apache/pulsar.wiki`、`apache/activemq-website` 的 LICENSE | 已写 NOTE | 三个仓库根目录均无 LICENSE 文件（已核对），按规约写 `*-LICENSE-NOTE.txt` |

## 四、图片链接改写说明

- 正文中的相对图片链接（`![](images/x.png)` 等）统一改写为 `https://raw.githubusercontent.com/<owner>/<repo>/<commit>/<原路径>`，不下载图片文件。
- 站点型绝对路径（`/imgs/...`、`/images/...`、`/{version}/images/...`、`/docs-images/...`）已按对应仓库的 `static/` 或 `public/` 实际路径映射为 raw 链接（dubbo-website 改写 208 个文件、kafka-site 10 个文件、zookeeper 官网文档内 `/docs-images/` 全部改写）。
- 极少数站点内部路由链接（如 `](/blog/...)`、`/screenshots/...`）指向官网页面而非图片，保留原样，需在线查看。
- **第二批改写补充**：
  - Wiki 仓库图片：GitHub Wiki 的图片不经 `raw.githubusercontent.com/<owner>/<repo>/...` 提供（实测 404），已改为 `https://raw.githubusercontent.com/wiki/<owner>/<repo>/<路径>`（Sentinel Wiki 2 处、Canal Wiki 5 处，抽检均为 200）。
  - `apache/shenyu-website`：中文文档内 480 处站点绝对路径图片 `/img/...` 已改写为 `https://raw.githubusercontent.com/apache/shenyu-website/<commit>/static/img/...`（涉及 86 个文件，抽检 200）。
  - `apache/apisix`：`docs/zh/latest` 内 17 处相对图片（`../../../assets/images/...` → 仓库实际路径 `docs/assets/images/...`）与根 `README.md` 中 `docs/assets/...`、`logos/...` 引用已改写为 raw 链接（抽检 200）。
  - `apolloconfig/apollo`：文件名含空格的 2 处图片（`docs/{zh,en}/images/Configuration query-*.png`）因默认正则不匹配，已单独补改为 URL 编码的 raw 链接（抽检 200）。
  - 其余第二批来源的图片链接原本即为 `https://` 外链（Sentinel/Apollo/Canal Wiki、nginx-tutorial、xxl-job 英文文档等），保持不变。
  - **第二批第二波改写补充**：
    - `apache/pulsar-site`：147 处站点绝对路径 `/assets/...` 按仓库实际路径 `static/assets/...` 改写为 raw 外链（涉及 41 个文件，抽检 200）。
    - `apache/activemq-website`：54 处 `assets/img/...`（相对 documentation 目录，实际位于仓库 `src/assets/img/`）、`../../../assets/img/...` 与 `/images/...` 改写为 `src/assets/img/...` raw 外链（19 个文件，抽检 200）；上游缺失的 2 处（`apollo-project-logo.png`、`module-deps-graph.png`）保留原链接。
    - `apache/activemq-artemis`：38 处 `.adoc` 的 `image::images/...[]` 按 `docs/user-manual/images/...` 改写为 raw 外链（14 个文件，抽检 200）。
    - `istio/istio.io`：1 处相对图片（`images/kubesphere-console.png` → `content/zh/docs/setup/platform-setup/kubesphere/images/...`）改写为 raw 外链；其余 2 处为外部 `https://` 图片。
    - `prometheus/docs`：15 处 `/assets/docs/...` 按仓库实际路径 `public/assets/docs/...` 改写为 raw 外链（7 个文件）；`prometheus/prometheus`：2 处 `images/...` 改写为 `docs/images/...` raw 外链。
    - `open-telemetry/opentelemetry.io`：中文文档无本地图片，13 处 `/img/...` 改写为 `static/img/...` 或 `iconography/...` raw 外链，约 24 处相对图片映射到对应 `content/en/docs/...` 原始图片 raw 外链（涉及 16 个文件，抽检 200）。
    - `grpc/grpc.io`：4 处 `/img/...` 改写为 `static/img/...` raw 外链。
    - `apache/pulsar.wiki`：`PIP-21` 的 3 处相对图片 `img/pip21-*.jpg` 改写为 `https://raw.githubusercontent.com/wiki/apache/pulsar/img/...`（Wiki 仓库 raw 路径，抽检 200）。
    - `apache/pulsar`、`pulsar-site` 其余外链图片与 `grpc-java` 无图片引用，保持不变。
