# 来源清单（SOURCES）

本目录收集开源项目中**中间件**相关文字资料（消息队列、RPC、注册中心/配置中心、Netty 网络框架、分布式事务、可观测性、分库分表等）。

- 采集时间：2026-12-31
- 采集方式：`git clone --depth 1 --filter=blob:none --sparse` 稀疏克隆（默认分支 HEAD），仅拷贝 `.md` / `.txt` 文字文件，保留仓库内原相对路径（ZooKeeper 官网 `.mdx` 文档转为 `.md`，见备注）；图片未下载，正文中的相对图片链接已改写为指向原仓库固定 commit 的 `raw.githubusercontent.com` 链接。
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

**合计**：16 个来源；正文文件 2694 个（2680 个 `.md` + 14 个 `.txt`），license/notice 文件 23 个，加上本目录 `README.md`、`SOURCES.md` 共 **2719 个文件**；`du -sh` 显示约 **30 MB**（纯文本实际字节数约 21.7 MB），低于 40 MB 上限。

## 二、许可证说明

- Apache 基金会项目（rocketmq、kafka-site、dubbo-website、netty、zookeeper、seata、skywalking、skywalking-website、shardingsphere、nacos、nacos-group.github.io、netty-study）：**Apache License 2.0**，已在 `licenses/` 保留 `LICENSE` 与对应 `NOTICE` 文本（`licenses/<owner>__<repo>-LICENSE`、`licenses/<owner>__<repo>-NOTICE`）。
- `rabbitmq/rabbitmq-website`：双许可 **MPL-2.0 / Apache-2.0**，两份文本均已保留（`rabbitmq__rabbitmq-website-LICENSE-MPL-2.0`、`rabbitmq__rabbitmq-website-LICENSE-Apache-2.0`），并附 `NOTICE`。
- `doocs/source-code-hunter`：**CC BY-SA 4.0**（非 Apache），`licenses/doocs__source-code-hunter-LICENSE`。
- `apache/rocketmq-site` 与 `waylau/netty-4-user-guide`：**原仓库未声明许可证**（仓库根目录无 LICENSE 文件），仅供个人学习参考，版权归原作者/社区所有；如对外分发请先联系原作者。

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

## 四、图片链接改写说明

- 正文中的相对图片链接（`![](images/x.png)` 等）统一改写为 `https://raw.githubusercontent.com/<owner>/<repo>/<commit>/<原路径>`，不下载图片文件。
- 站点型绝对路径（`/imgs/...`、`/images/...`、`/{version}/images/...`、`/docs-images/...`）已按对应仓库的 `static/` 或 `public/` 实际路径映射为 raw 链接（dubbo-website 改写 208 个文件、kafka-site 10 个文件、zookeeper 官网文档内 `/docs-images/` 全部改写）。
- 极少数站点内部路由链接（如 `](/blog/...)`、`/screenshots/...`）指向官网页面而非图片，保留原样，需在线查看。
