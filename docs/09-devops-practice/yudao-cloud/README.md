<p align="center">
 <img src="https://img.shields.io/badge/Spring%20Cloud-2021.0.9-blue.svg" alt="Coverage Status">
 <img src="https://img.shields.io/badge/Spring%20Boot-2.7.18-blue.svg" alt="Downloads">
 <img src="https://img.shields.io/badge/Vue-3.2-blue.svg" alt="Downloads">
 <img src="https://img.shields.io/github/license/YunaiV/yudao-cloud" alt="Downloads" />
</p>

**严肃声明：现在、未来都不会有商业版本，所有代码全部开源!！**

**「我喜欢写代码，乐此不疲」**  
**「我喜欢做开源，以此为乐」**

我 🐶 在上海艰苦奋斗，早中晚在 top3 大厂认真搬砖，夜里为开源做贡献。

如果这个项目让你有所收获，记得 Star 关注哦，这对我是非常不错的鼓励与支持。

可参考 [《迁移文档》](https://cloud.iocoder.cn/migrate-module/) ，只需要 5-10 分钟，即可将【完整版】按需迁移到【精简版】

## 🐶 新手必读

* 演示地址【Vue3 + element-plus】：<http://dashboard-vue3.yudao.iocoder.cn>
* 演示地址【Vue3 + vben(ant-design-vue)】：<http://dashboard-vben.yudao.iocoder.cn>
* 演示地址【Vue2 + element-ui】：<http://dashboard.yudao.iocoder.cn>
* 启动文档：<https://cloud.iocoder.cn/quick-start/>
* 视频教程：<https://cloud.iocoder.cn/video/>

## 🐰 版本说明

| 版本                                                                    | JDK 8 + Spring Boot 2.7                                                  | JDK 17/21 + Spring Boot 3.5                                                          | JDK 25 + Spring Boot 4.x                                                             |
|-----------------------------------------------------------------------|--------------------------------------------------------------------------|--------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| 【完整版】[yudao-cloud](https://gitee.com/zhijiantianya/yudao-cloud)       | [`master`](https://gitee.com/zhijiantianya/yudao-cloud/tree/master/) 分支  | [`master-jdk17`](https://gitee.com/zhijiantianya/yudao-cloud/tree/master-jdk17/) 分支  | [`master-jdk25`](https://gitee.com/zhijiantianya/yudao-cloud/tree/master-jdk25/) 分支  |
| 【精简版】[yudao-cloud-mini](https://gitee.com/yudaocode/yudao-cloud-mini) | [`master`](https://gitee.com/yudaocode/yudao-cloud-mini/tree/master/) 分支 | [`master-jdk17`](https://gitee.com/yudaocode/yudao-cloud-mini/tree/master-jdk17/) 分支 | [`master-jdk25`](https://gitee.com/yudaocode/yudao-cloud-mini/tree/master-jdk25/) 分支 |

* 【完整版】：包括系统功能、基础设施、工作流程、支付系统、数据报表、微信公众号、商城系统、会员中心、ERP、WMS、CRM、MES、HRM、FMS、PMS、OA 协同办公、AI 大模型、IoT 物联网、IM 即时通讯等功能
* 【精简版】：只包括系统功能、基础设施功能，不包括工作流程、支付系统、数据报表、微信公众号、商城系统、会员中心、ERP、WMS、CRM、MES、HRM、FMS、PMS、OA 协同办公、AI 大模型、IoT 物联网、IM 即时通讯等功能

可参考 [《迁移文档》](https://cloud.iocoder.cn/migrate-module/) ，只需要 5-10 分钟，即可将【完整版】按需迁移到【精简版】

## 🐯 平台简介

**芋道**，以开发者为中心，打造中国第一流的快速开发平台，全部开源，个人与企业可 100% 免费使用。

> 有任何问题，或者想要的功能，可以在 _Issues_ 中提给艿艿。
>
> 😜 给项目点点 Star 吧，这对我们真的很重要！

![架构图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/yudao-cloud-architecture.png)

* Java 后端：`master` 分支为 JDK 8 + Spring Boot 2.7，`master-jdk17` 分支为 JDK 17/21 + Spring Boot 3.5，`master-jdk25` 分支为 JDK 25 + Spring Boot 4.x
* 管理后台的电脑端：Vue3 提供 [element-plus](https://gitee.com/yudaocode/yudao-ui-admin-vue3)、[vben(ant-design-vue)](https://gitee.com/yudaocode/yudao-ui-admin-vben) 两个版本，Vue2 提供 [element-ui](https://gitee.com/zhijiantianya/ruoyi-vue-pro/tree/master/yudao-ui-admin) 版本
* 管理后台的移动端：采用 [uni-app](https://github.com/dcloudio/uni-app) 方案，一份代码多终端适配，同时支持 APP、小程序、H5！
* 后端采用 Spring Cloud Alibaba 微服务架构，注册中心 + 配置中心 Nacos，定时任务 XXL-Job，服务保障 Sentinel，服务网关 Gateway，分布式事务 Seata
* 数据库可使用 MySQL、Oracle、PostgreSQL、SQL Server、MariaDB，以及达梦、人大金仓、瀚高等国产数据库，基于 MyBatis Plus、Redis + Redisson 操作，详见 [信创兼容与数据库支持](#-信创兼容与数据库支持)
* 消息队列可使用 Event、Redis、RabbitMQ、Kafka、RocketMQ 等
* 权限认证使用 Spring Security & Token & Redis，支持多终端、多种用户的认证系统，支持 SSO 单点登录
* 支持加载动态权限菜单，按钮级别权限控制，Redis 缓存提升性能
* 支持 SaaS 多租户，可自定义每个租户的权限，提供透明化的多租户底层封装
* 工作流使用 Flowable，支持动态表单、在线设计流程、会签 / 或签、多种任务分配方式
* 高效率开发，使用代码生成器可以一键生成 Java、Vue 前后端代码、SQL 脚本、接口文档，支持单表、树表、主子表
* 实时通信，采用 Spring WebSocket 实现，内置 Token 身份校验，支持 WebSocket 集群
* 集成微信小程序、微信公众号、企业微信、钉钉等三方登陆，集成支付宝、微信等支付与退款
* 集成阿里云、腾讯云等短信渠道，集成 MinIO、阿里云、腾讯云、七牛云等云存储服务
* 集成报表设计器、大屏设计器，通过拖拽即可生成酷炫的报表与大屏

## 🐲 信创兼容与数据库支持

支持国产操作系统、数据库和中间件，满足信创环境的部署需要：

| 类别       | 支持                                                  | 说明                                                                                                                                                                                         |
|----------|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 国产操作系统   | 银河麒麟、统信 UOS 等 Linux 系统                              | 参考 [《Linux 部署》](https://cloud.iocoder.cn/deployment-linux/)，选择与 CPU 架构匹配的 JDK                                                                                                          |
| 关系型数据库   | MySQL、MariaDB、Oracle、PostgreSQL、SQL Server          | 默认使用 MySQL                                                                                                                                                                                 |
| 国产关系型数据库 | 达梦 DM、人大金仓 KingbaseES、openGauss、瀚高 HighGo、OceanBase、TiDB、华为 GaussDB、云和恩墨 MogDB、海量 Vastbase G100、PolarDB、神通 | 参考 [《国产信创数据库》](https://cloud.iocoder.cn/xinchuang-db/) |
| 国产缓存     | 东方通 TongRDS、宝兰德 BES CacheDB                         | 替换 Redis，参考 [《国产信创数据库》](https://cloud.iocoder.cn/xinchuang-db/)                                                                                           |
| 国产应用服务器  | 东方通 TongWeb、宝兰德 BES AppServer                       | 替换 Tomcat（`yudao-gateway` 基于 WebFlux，不适用），参考 [《东方通服务器部署》](https://cloud.iocoder.cn/deployment-tong/)、[《宝兰德服务器部署》](https://cloud.iocoder.cn/deployment-bes/) |
| 国产 Web 服务器 | 东方通 TongHttpServer                                   | 替换 Nginx，提供静态资源、反向代理，参考 [《东方通服务器部署》](https://cloud.iocoder.cn/deployment-tong/)                                                                                                   |

* 数据库脚本：[`sql`](sql/) 目录提供 MySQL、Oracle、PostgreSQL、SQL Server、达梦、人大金仓、openGauss、瀚高、OceanBase 的项目初始化脚本（含 Quartz），优先使用对应目录；MariaDB、TiDB 直接使用 MySQL 脚本；GaussDB、MogDB、Vastbase G100 基于 openGauss 脚本导入，PolarDB PostgreSQL 版直接使用 PostgreSQL 脚本；神通需按 [文档](https://cloud.iocoder.cn/xinchuang-db/#_9-神通数据库) 调整 openGauss 项目脚本（含 Quartz）后导入
* 其它数据库、后续表结构变更，可参考 [`sql/tools`](sql/tools/README.md) 的转换工具及 [《表结构变更（版本升级）》](https://cloud.iocoder.cn/sql-update/#_3-数据库转换)，转换后仍需按实际数据库调整、测试

##  🐳 项目关系

![架构演进](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/yudao-roadmap.png)

三个项目的功能对比，可见社区共同整理的 [国产开源项目对比](https://www.yuque.com/xiatian-bsgny/lm0ec1/wqf8mn) 表格。

### 后端项目

| 项目                                                              | Star                                                                                                                                                                                                                                                                                             | 简介                          |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------|
| [ruoyi-vue-pro](https://gitee.com/zhijiantianya/ruoyi-vue-pro)  | [![Gitee star](https://gitee.com/zhijiantianya/ruoyi-vue-pro/badge/star.svg?theme=white)](https://gitee.com/zhijiantianya/ruoyi-vue-pro) [![GitHub stars](https://img.shields.io/github/stars/YunaiV/ruoyi-vue-pro.svg?style=social&label=Stars)](https://github.com/YunaiV/ruoyi-vue-pro)       | 基于 Spring Boot 多模块架构        |
| [yudao-cloud](https://gitee.com/zhijiantianya/yudao-cloud)      | [![Gitee star](https://gitee.com/zhijiantianya/yudao-cloud/badge/star.svg?theme=white)](https://gitee.com/zhijiantianya/yudao-cloud) [![GitHub stars](https://img.shields.io/github/stars/YunaiV/yudao-cloud.svg?style=social&label=Stars)](https://github.com/YunaiV/yudao-cloud)               | 基于 Spring Cloud 微服务架构       |
| [Spring-Boot-Labs](https://gitee.com/yudaocode/SpringBoot-Labs) | [![Gitee star](https://gitee.com/yudaocode/SpringBoot-Labs/badge/star.svg?theme=white)](https://gitee.com/zhijiantianya/yudao-cloud) [![GitHub stars](https://img.shields.io/github/stars/yudaocode/SpringBoot-Labs.svg?style=social&label=Stars)](https://github.com/yudaocode/SpringBoot-Labs) | 系统学习 Spring Boot & Cloud 专栏 |

### 前端项目

| 项目                                                                         | Star                                                                                                                                                                                                                                                                                                                     | 简介                                     |
|----------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|
| [yudao-ui-admin-vue3](https://gitee.com/yudaocode/yudao-ui-admin-vue3)     | [![Gitee star](https://gitee.com/yudaocode/yudao-ui-admin-vue3/badge/star.svg?theme=white)](https://gitee.com/yudaocode/yudao-ui-admin-vue3) [![GitHub stars](https://img.shields.io/github/stars/yudaocode/yudao-ui-admin-vue3.svg?style=social&label=Stars)](https://github.com/yudaocode/yudao-ui-admin-vue3)         | 基于 Vue3 + element-plus 实现的管理后台         |
| [yudao-ui-admin-vben](https://gitee.com/yudaocode/yudao-ui-admin-vben)     | [![Gitee star](https://gitee.com/yudaocode/yudao-ui-admin-vben/badge/star.svg?theme=white)](https://gitee.com/yudaocode/yudao-ui-admin-vben) [![GitHub stars](https://img.shields.io/github/stars/yudaocode/yudao-ui-admin-vben.svg?style=social&label=Stars)](https://github.com/yudaocode/yudao-ui-admin-vben)         | 基于 Vue3 + vben(ant-design-vue) 实现的管理后台 |
| [yudao-mall-uniapp](https://gitee.com/yudaocode/yudao-mall-uniapp)         | [![Gitee star](https://gitee.com/yudaocode/yudao-mall-uniapp/badge/star.svg?theme=white)](https://gitee.com/yudaocode/yudao-mall-uniapp) [![GitHub stars](https://img.shields.io/github/stars/yudaocode/yudao-mall-uniapp.svg?style=social&label=Stars)](https://github.com/yudaocode/yudao-mall-uniapp)                 | 基于 uni-app 实现的商城小程序                    |
| [yudao-ui-admin-vue2](https://gitee.com/yudaocode/yudao-ui-admin-vue2)     | [![Gitee star](https://gitee.com/yudaocode/yudao-ui-admin-vue2/badge/star.svg?theme=white)](https://gitee.com/yudaocode/yudao-ui-admin-vue2) [![GitHub stars](https://img.shields.io/github/stars/yudaocode/yudao-ui-admin-vue2.svg?style=social&label=Stars)](https://github.com/yudaocode/yudao-ui-admin-vue2)         | 基于 Vue2 + element-ui 实现的管理后台           |
| [yudao-ui-admin-uniapp](https://gitee.com/yudaocode/yudao-ui-admin-uniapp) | [![Gitee star](https://gitee.com/yudaocode/yudao-ui-admin-uniapp/badge/star.svg?theme=white)](https://gitee.com/yudaocode/yudao-ui-admin-uniapp) [![GitHub stars](https://img.shields.io/github/stars/yudaocode/yudao-ui-admin-uniapp.svg?style=social&label=Stars)](https://github.com/yudaocode/yudao-ui-admin-uniapp) | 基于 Vue2 + element-ui 实现的管理后台           |
| [yudao-ui-go-view](https://gitee.com/yudaocode/yudao-ui-go-view)           | [![Gitee star](https://gitee.com/yudaocode/yudao-ui-go-view/badge/star.svg?theme=white)](https://gitee.com/yudaocode/yudao-ui-go-view) [![GitHub stars](https://img.shields.io/github/stars/yudaocode/yudao-ui-go-view.svg?style=social&label=Stars)](https://github.com/yudaocode/yudao-ui-go-view)                     | 基于 Vue3 + naive-ui 实现的大屏报表             |

## 😎 开源协议

**为什么推荐使用本项目？**

① 本项目采用比 Apache 2.0 更宽松的 [MIT License](https://gitee.com/zhijiantianya/ruoyi-vue-pro/blob/master/LICENSE) 开源协议，个人与企业可 100% 免费使用，不用保留类作者、Copyright 信息。

② 代码全部开源，不会像其他项目一样，只开源部分代码，让你无法了解整个项目的架构设计。[国产开源项目对比](https://www.yuque.com/xiatian-bsgny/lm0ec1/wqf8mn)

![开源项目对比](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/project-vs.png)

③ 代码整洁、架构整洁，遵循《阿里巴巴 Java 开发手册》规范，代码注释详细，113770 行 Java 代码，42462 行代码注释。

## 🤝 项目外包

我们也是接外包滴，如果你有项目想要外包，可以微信联系【**Aix9975**】。

团队包含专业的项目经理、架构师、前端工程师、后端工程师、测试工程师、运维工程师，可以提供全流程的外包服务。

项目可以是商城、SCRM 系统、OA 系统、物流系统、ERP 系统、HRM 人力资源系统、FMS 财务系统、PMS 项目管理系统、CMS 系统、HIS 系统、支付系统、IM 即时通讯、微信公众号、微信小程序等等。

## 🐼 内置功能

系统内置多种业务功能，可以帮助你快速搭建业务系统：

![功能分层](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/ruoyi-vue-pro-biz.png)

* 通用模块（必选）：系统功能、基础设施
* 通用模块（可选）：工作流程、支付系统、数据报表、会员中心
* 业务系统（按需）：Mall 电子商城、ERP 企业资源计划系统、WMS 仓库管理系统、CRM 客户关系管理、CMS 内容管理系统、MES 执行制造系统、HRM 人力资源管理、FMS 财务管理、PMS 项目管理、OA 办公自动化、AI 大模型平台、IoT 物联网系统、IM 即时通讯系统、Mobile 手机移动端、Report 数据大屏

> 友情提示：本项目基于 RuoYi-Vue 修改，**重构优化**后端的代码，**美化**前端的界面。
>
> * 额外新增的功能，我们使用 🚀 标记。
> * 重新实现的功能，我们使用 ⭐️ 标记。

🙂 所有功能，都通过 **单元测试** 保证高质量。

### 系统功能

|     | 功能    | 描述                              |
|-----|-------|---------------------------------|
|     | 用户管理  | 用户是系统操作者，该功能主要完成系统用户配置          |
| ⭐️  | 在线用户  | 当前系统中活跃用户状态监控，支持手动踢下线           |
|     | 角色管理  | 角色菜单权限分配、设置角色按机构进行数据范围权限划分      |
|     | 菜单管理  | 配置系统菜单、操作权限、按钮权限标识等，本地缓存提供性能    |
|     | 部门管理  | 配置系统组织机构（公司、部门、小组），树结构展现支持数据权限  |
|     | 岗位管理  | 配置系统用户所属担任职务                    |
| 🚀  | 租户管理  | 配置系统租户，支持 SaaS 场景下的多租户功能        |
| 🚀  | 租户套餐  | 配置租户套餐，自定每个租户的菜单、操作、按钮的权限       |
|     | 字典管理  | 对系统中经常使用的一些较为固定的数据进行维护          |
| 🚀  | 短信管理  | 短信渠道、短信模板、短信日志，对接阿里云、腾讯云等主流短信平台 |
| 🚀  | 邮件管理  | 邮箱账号、邮件模版、邮件发送日志，支持所有邮件平台       |
| 🚀  | 站内信   | 系统内的消息通知，提供站内信模版、站内信消息          |
| 🚀  | 操作日志  | 系统正常操作日志记录和查询，集成 Swagger 生成日志内容 |
| ⭐️  | 登录日志  | 系统登录日志记录查询，包含登录异常               |
| 🚀  | 错误码管理 | 系统所有错误码的管理，可在线修改错误提示，无需重启服务     |
|     | 通知公告  | 系统通知公告信息发布维护                    |
| 🚀  | 敏感词   | 配置系统敏感词，支持标签分组                  |
| 🚀  | 应用管理  | 管理 SSO 单点登录的应用，支持多种 OAuth2 授权方式 |
| 🚀  | 地区管理  | 展示省份、城市、区镇等城市信息，支持 IP 对应城市      |

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/system-feature.png)

### 基础设施

|     | 功能        | 描述                                           |
|-----|-----------|----------------------------------------------|
| 🚀  | 代码生成      | 前后端代码的生成（Java、Vue、SQL、单元测试），支持 CRUD 下载       |
| 🚀  | 系统接口      | 基于 Swagger 自动生成相关的 RESTful API 接口文档          |
| 🚀  | 数据库文档     | 基于 Screw 自动生成数据库文档，支持导出 Word、HTML、MD 格式      |
|     | 表单构建      | 拖动表单元素生成相应的 HTML 代码，支持导出 JSON、Vue 文件         |
| 🚀  | 配置管理      | 对系统动态配置常用参数，支持 SpringBoot 加载                 |
| ⭐️  | 定时任务      | 在线（添加、修改、删除)任务调度包含执行结果日志                     |
| 🚀  | 文件服务      | 支持将文件存储到 S3（MinIO、阿里云、腾讯云、七牛云）、本地、FTP、数据库等   |
| 🚀  | WebSocket | 提供 WebSocket 接入示例，支持一对一、一对多发送方式              |
| 🚀  | API 日志    | 包括 RESTful API 访问日志、异常日志两部分，方便排查 API 相关的问题   |
|     | MySQL 监控  | 监视当前系统数据库连接池状态，可进行分析SQL找出系统性能瓶颈              |
|     | Redis 监控  | 监控 Redis 数据库的使用情况，使用的 Redis Key 管理           |
| 🚀  | 消息队列      | 基于 Redis 实现消息队列，Stream 提供集群消费，Pub/Sub 提供广播消费 |
| 🚀  | Java 监控   | 基于 Spring Boot Admin 实现 Java 应用的监控           |
| 🚀  | 链路追踪      | 接入 SkyWalking 组件，实现链路追踪                      |
| 🚀  | 日志中心      | 接入 SkyWalking 组件，实现日志中心                      |
| 🚀  | 服务保障      | 基于 Redis 实现分布式锁、幂等、限流功能，满足高并发场景              |
| 🚀  | 日志服务      | 轻量级日志中心，查看远程服务器的日志                           |
| 🚀  | 单元测试      | 基于 JUnit + Mockito 实现单元测试，保证功能的正确性、代码的质量等    |

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/infra-feature.png)

### 工作流程

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/bpm-feature.png)

基于 Flowable 构建，可支持信创（国产）数据库，满足中国特色流程操作：

| BPMN 设计器                     | 钉钉/飞书设计器                       |
|------------------------------|--------------------------------|
| ![](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%B7%A5%E4%BD%9C%E6%B5%81%E8%AE%BE%E8%AE%A1%E5%99%A8-bpmn.jpg) | ![](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%B7%A5%E4%BD%9C%E6%B5%81%E8%AE%BE%E8%AE%A1%E5%99%A8-simple.jpg) |

> 历经头部企业生产验证，工作流引擎须标配仿钉钉/飞书 + BPMN 双设计器！！！
>
> 前者支持轻量配置简单流程，后者实现复杂场景深度编排

| 功能列表       | 功能描述                                                                                | 是否完成 |
|------------|-------------------------------------------------------------------------------------|------|
| SIMPLE 设计器 | 仿钉钉/飞书设计器，支持拖拽搭建表单流程，10 分钟快速完成审批流程配置                                                | ✅    |
| BPMN 设计器   | 基于 BPMN 标准开发，适配复杂业务场景，满足多层级审批及流程自动化需求                                               | ✅    |
| 会签         | 同一个审批节点设置多个人（如 A、B、C 三人，三人会同时收到待办任务），需全部同意之后，审批才可到下一审批节点                            | ✅    |
| 或签         | 同一个审批节点设置多个人，任意一个人处理后，就能进入下一个节点                                                     | ✅    |
| 依次审批       | （顺序会签）同一个审批节点设置多个人（如 A、B、C 三人），三人按顺序依次收到待办，即 A 先审批，A 提交后 B 才能审批，需全部同意之后，审批才可到下一审批节点 | ✅    |
| 抄送         | 将审批结果通知给抄送人，同一个审批默认排重，不重复抄送给同一人                                                     | ✅    |
| 驳回         | （退回）将审批重置发送给某节点，重新审批。可驳回至发起人、上一节点、任意节点                                              | ✅    |
| 转办         | A 转给其 B 审批，B 审批后，进入下一节点                                                             | ✅    |
| 委派         | A 转给其 B 审批，B 审批后，转给 A，A 继续审批后进入下一节点                                                 | ✅    |
| 加签         | 允许当前审批人根据需要，自行增加当前节点的审批人，支持向前、向后加签                                                  | ✅    |
| 减签         | （取消加签）在当前审批人操作之前，减少审批人                                                              | ✅    |
| 撤销         | （取消流程）流程发起人，可以对流程进行撤销处理                                                             | ✅    |
| 终止         | 系统管理员，在任意节点终止流程实例                                                                   | ✅    |
| 表单权限       | 支持拖拉拽配置表单，每个审批节点可配置只读、编辑、隐藏权限                                                       | ✅    |
| 超时审批       | 配置超时审批时间，超时后自动触发审批通过、不通过、驳回等操作                                                      | ✅    |
| 自动提醒       | 配置提醒时间，到达时间后自动触发短信、邮箱、站内信等通知提醒，支持自定义重复提醒频次                                          | ✅    |
| 父子流程       | 主流程设置子流程节点，子流程节点会自动触发子流程。子流程结束后，主流程才会执行（继续往下下执行），支持同步子流程、异步子流程                      | ✅    |
| 条件分支       | （排它分支）用于在流程中实现决策，即根据条件选择一个分支执行                                                      | ✅    |
| 并行分支       | 允许将流程分成多条分支，不进行条件判断，所有分支都会执行                                                        | ✅    |
| 包容分支       | （条件分支 + 并行分支的结合体）允许基于条件选择多条分支执行，但如果没有任何一个分支满足条件，则可以选择默认分支                           | ✅    |
| 路由分支       | 根据条件选择一个分支执行（重定向到指定配置节点），也可以选择默认分支执行（继续往下执行）                                        | ✅    |
| 触发节点       | 执行到该节点，触发 HTTP 请求、HTTP 回调、更新数据、删除数据等                                                | ✅    |
| 延迟节点       | 执行到该节点，审批等待一段时间再执行，支持固定时长、固定日期等                                                     | ✅    |
| 拓展设置       | 流程前置/后置通知，节点（任务）前置、后置通知，流程报表，自动审批去重，自定流程编号、标题、摘要，流程报表等                              | ✅    |

### 支付系统

|     | 功能   | 描述                        |
|-----|------|---------------------------|
| 🚀  | 应用信息 | 配置商户的应用信息，对接支付宝、微信等多个支付渠道 |
| 🚀  | 支付订单 | 查看用户发起的支付宝、微信等的【支付】订单     |
| 🚀  | 退款订单 | 查看用户发起的支付宝、微信等的【退款】订单     |
| 🚀  | 回调通知 | 查看支付回调业务的【支付】【退款】的通知结果    |
| 🚀  | 接入示例 | 提供接入支付系统的【支付】【退款】的功能实战    |

### 数据报表

|     | 功能    | 描述                 |
|-----|-------|--------------------|
| 🚀  | 报表设计器 | 支持数据报表、图形报表、打印设计等  |
| 🚀  | 大屏设计器 | 拖拽生成数据大屏，内置几十种图表组件 |

### 微信公众号

|    | 功能     | 描述                            |
|----|--------|-------------------------------|
| 🚀 | 账号管理   | 配置接入的微信公众号，可支持多个公众号           |
| 🚀 | 数据统计   | 统计公众号的用户增减、累计用户、消息概况、接口分析等数据  |
| 🚀 | 粉丝管理   | 查看已关注、取关的粉丝列表，可对粉丝进行同步、打标签等操作 |
| 🚀 | 消息管理   | 查看粉丝发送的消息列表，可主动回复粉丝消息         |
| 🚀 | 模版消息   | 配置和发送模版消息，用于向粉丝推送通知类消息        |
| 🚀 | 自动回复   | 自动回复粉丝发送的消息，支持关注回复、消息回复、关键字回复 |
| 🚀 | 标签管理   | 对公众号的标签进行创建、查询、修改、删除等操作       |
| 🚀 | 菜单管理   | 自定义公众号的菜单，也可以从公众号同步菜单         |
| 🚀 | 素材管理   | 管理公众号的图片、语音、视频等素材，支持在线播放语音、视频 |
| 🚀 | 图文草稿箱  | 新增常用的图文素材到草稿箱，可发布到公众号         |
| 🚀 | 图文发表记录 | 查看已发布成功的图文素材，支持删除操作           |

### 商城系统

演示地址：<https://cloud.iocoder.cn/mall-preview/>

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/mall-feature.png)

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/mall-preview.png)

### 会员中心

|     | 功能   | 描述                               |
|-----|------|----------------------------------|
| 🚀  | 会员管理 | 会员是 C 端的消费者，该功能用于会员的搜索与管理        |
| 🚀  | 会员标签 | 对会员的标签进行创建、查询、修改、删除等操作           |
| 🚀  | 会员等级 | 对会员的等级、成长值进行管理，可用于订单折扣等会员权益      |
| 🚀  | 会员分组 | 对会员进行分组，用于用户画像、内容推送等运营手段         |
| 🚀  | 积分签到 | 回馈给签到、消费等行为的积分，会员可订单抵现、积分兑换等途径消耗 |

### ERP 系统

演示地址：<https://cloud.iocoder.cn/erp-preview/>

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/erp-feature.png)

### WMS 系统

演示地址：<https://cloud.iocoder.cn/wms-preview/>

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/wms-feature.png)

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/wms-preview.png)

### CRM 系统

演示地址：<https://cloud.iocoder.cn/crm-preview/>

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/crm-feature.png)

### MES 系统

演示地址：<https://cloud.iocoder.cn/mes-preview/>

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/mes-feature.png)

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/mes-preview.png)

### HRM 人力资源管理系统

演示地址：<https://cloud.iocoder.cn/hrm-preview/>

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/hrm-feature.png)

![预览图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/hrm-preview.png)

### FMS 财务管理系统

演示地址：<https://cloud.iocoder.cn/fms-preview/>

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/fms-feature.png)

![预览图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/fms-preview.png)

### PMS 项目管理系统

演示地址：<https://cloud.iocoder.cn/pms-preview/>

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/pms-feature.png)

![预览图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/pms-preview.png)

### OA 协同办公

演示地址：<https://cloud.iocoder.cn/oa-preview/>

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/oa-feature.png)

![预览图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/oa-preview.png)

### AI 大模型

演示地址：<https://cloud.iocoder.cn/ai-preview/>

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/ai-feature.png)

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/ai-preview.gif)

### IoT 物联网

演示地址：<https://cloud.iocoder.cn/iot/build>

![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/iot-feature.png)

![预览图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/iot-preview.png)

### IM 即时通讯

演示地址（Cloud）：<https://cloud.iocoder.cn/im-preview/>

演示地址（Vue3 + Element Plus）：<http://dashboard-vue3.yudao.iocoder.cn>


![功能图](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/im-feature.png)

| 聊天界面 | 聊天管理 |
| --- | --- |
| ![聊天界面](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/im-preview-home.png) | ![聊天管理](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/common/im-preview-manager.png) |

## 🐨 技术栈

### 微服务

| 项目                    | 说明                 |
|-----------------------|--------------------|
| `yudao-dependencies`  | Maven 依赖版本管理       |
| `yudao-framework`     | Java 框架拓展          |
| `yudao-server`        | 管理后台 + 用户 APP 的服务端 |
| `yudao-module-system` | 系统功能的 Module 模块    |
| `yudao-module-infra`  | 基础设施的 Module 模块    |
| `yudao-module-bpm`    | 工作流程的 Module 模块    |
| `yudao-module-pay`    | 支付系统的 Module 模块    |
| `yudao-module-report` | 大屏报表 Module 模块     |
| `yudao-module-mp`     | 微信公众号的 Module 模块   |
| `yudao-module-mall`   | 商城系统的 Module 模块    |
| `yudao-module-member` | 会员中心的 Module 模块    |
| `yudao-module-erp`    | ERP 系统的 Module 模块  |
| `yudao-module-wms`    | WMS 系统的 Module 模块  |
| `yudao-module-crm`    | CRM 系统的 Module 模块  |
| `yudao-module-mes`    | MES 系统的 Module 模块  |
| `yudao-module-hrm`    | HRM 人力资源管理的 Module 模块 |
| `yudao-module-fms`    | FMS 财务管理的 Module 模块 |
| `yudao-module-pms`    | PMS 项目管理的 Module 模块 |
| `yudao-module-oa`     | OA 协同办公的 Module 模块 |
| `yudao-module-ai`     | AI 大模型的 Module 模块  |
| `yudao-module-iot`    | IoT 物联网的 Module 模块 |
| `yudao-module-im`     | IM 即时通讯的 Module 模块 |

### 框架

| 框架                                                                                          | 说明               | 版本             | 学习指南                                                                |
|---------------------------------------------------------------------------------------------|------------------|----------------|---------------------------------------------------------------------|
| [Spring Cloud Alibaba](https://github.com/alibaba/spring-cloud-alibaba)                     | 微服务框架            | 2021.0.6.2     | [文档](https://github.com/YunaiV/SpringBoot-Labs)                     |
| [Nacos](https://github.com/alibaba/nacos)                                                   | 配置中心 & 注册中心      | 2.2.0          | [文档](https://www.iocoder.cn/categories/Nacos/?yudao)                |
| [RocketMQ](https://github.com/apache/rocketmq)                                              | 消息队列             | 5.2.0          | [文档](https://www.iocoder.cn/categories/RocketMQ/?yudao)             |
| [Sentinel](https://github.com/alibaba/sentinel)                                             | 服务保障             | 1.8.6          | [文档](https://www.iocoder.cn/categories/Sentinel/?yudao)             |
| [XXL Job](https://github.com/xuxueli/xxl-job)                                               | 定时任务             | 2.4.0          | [文档](https://www.iocoder.cn/XXL-JOB/good-collection/?yudao)         |
| [Spring Cloud Gateway](https://github.com/spring-cloud/spring-cloud-gateway)                | 服务网关             | 3.1.9          | [文档](https://www.iocoder.cn/categories/Spring-Cloud-Gateway/?yudao) |
| [Seata](https://github.com/seata/seata)                                                     | 分布式事务            | 1.6.1          | [文档](https://www.iocoder.cn/categories/Seata/?yudao)                |
| [MySQL](https://www.mysql.com/cn/)                                                          | 数据库服务器           | 5.7 / 8.0+     |                                                                     |
| [Druid](https://github.com/alibaba/druid)                                                   | JDBC 连接池、监控组件    | 1.2.28         | [文档](http://www.iocoder.cn/Spring-Boot/datasource-pool/?yudao)      |
| [MyBatis Plus](https://mp.baomidou.com/)                                                    | MyBatis 增强工具包    | 3.5.16         | [文档](http://www.iocoder.cn/Spring-Boot/MyBatis/?yudao)              |
| [Dynamic Datasource](https://dynamic-datasource.com/)                                       | 动态数据源            | 4.5.0          | [文档](http://www.iocoder.cn/Spring-Boot/datasource-pool/?yudao)      |
| [Redis](https://redis.io/)                                                                  | key-value 数据库    | 5.0 / 6.0 /7.0 |                                                                     |
| [Redisson](https://github.com/redisson/redisson)                                            | Redis 客户端        | 4.6.1          | [文档](http://www.iocoder.cn/Spring-Boot/Redis/?yudao)                |
| [Spring MVC](https://github.com/spring-projects/spring-framework/tree/master/spring-webmvc) | MVC 框架           | 5.3.39         | [文档](http://www.iocoder.cn/SpringMVC/MVC/?yudao)                    |
| [Spring Security](https://github.com/spring-projects/spring-security)                       | Spring 安全框架      | 5.8.16         | [文档](http://www.iocoder.cn/Spring-Boot/Spring-Security/?yudao)      |
| [Hibernate Validator](https://github.com/hibernate/hibernate-validator)                     | 参数校验组件           | 6.2.5          | [文档](http://www.iocoder.cn/Spring-Boot/Validation/?yudao)           |
| [Flowable](https://github.com/flowable/flowable-engine)                                     | 工作流引擎            | 6.8.1          | [文档](https://doc.iocoder.cn/bpm/)                                   |
| [Knife4j](https://gitee.com/xiaoym/knife4j)                                                 | Swagger 增强 UI 实现 | 4.5.0          | [文档](http://www.iocoder.cn/Spring-Boot/Swagger/?yudao)              |
| [SkyWalking](https://skywalking.apache.org/)                                                | 分布式应用追踪系统        | 8.12.0         | [文档](http://www.iocoder.cn/Spring-Boot/SkyWalking/?yudao)           |
| [Spring Boot Admin](https://github.com/codecentric/spring-boot-admin)                       | Spring Boot 监控平台 | 2.7.15         | [文档](http://www.iocoder.cn/Spring-Boot/Admin/?yudao)                |
| [Jackson](https://github.com/FasterXML/jackson)                                             | JSON 工具库         | 2.13.5         |                                                                     |
| [MapStruct](https://mapstruct.org/)                                                         | Java Bean 转换     | 1.6.3          | [文档](http://www.iocoder.cn/Spring-Boot/MapStruct/?yudao)            |
| [Lombok](https://projectlombok.org/)                                                        | 消除冗长的 Java 代码    | 1.18.46        | [文档](http://www.iocoder.cn/Spring-Boot/Lombok/?yudao)               |
| [JUnit](https://junit.org/junit5/)                                                          | Java 单元测试框架      | 5.8.2          | -                                                                   |
| [Mockito](https://github.com/mockito/mockito)                                               | Java Mock 框架     | 4.11.0         | -                                                                   |

## 🐷 演示图

### 系统功能

| 模块       | biu                         | biu                       | biu                      |
|----------|-----------------------------|---------------------------|--------------------------|
| 登录 & 首页  | ![登录](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E7%99%BB%E5%BD%95.jpg)       | ![首页](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E9%A6%96%E9%A1%B5.jpg)     | ![个人中心](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E4%B8%AA%E4%BA%BA%E4%B8%AD%E5%BF%83.jpg) |
| 用户 & 应用  | ![用户管理](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86.jpg)   | ![令牌管理](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E4%BB%A4%E7%89%8C%E7%AE%A1%E7%90%86.jpg) | ![应用管理](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%BA%94%E7%94%A8%E7%AE%A1%E7%90%86.jpg) |
| 租户 & 套餐  | ![租户管理](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E7%A7%9F%E6%88%B7%E7%AE%A1%E7%90%86.jpg)   | ![租户套餐](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E7%A7%9F%E6%88%B7%E5%A5%97%E9%A4%90.png) | -                        |
| 部门 & 岗位  | ![部门管理](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E9%83%A8%E9%97%A8%E7%AE%A1%E7%90%86.jpg)   | ![岗位管理](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%B2%97%E4%BD%8D%E7%AE%A1%E7%90%86.jpg) | -                        |
| 菜单 & 角色  | ![菜单管理](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E8%8F%9C%E5%8D%95%E7%AE%A1%E7%90%86.jpg)   | ![角色管理](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E8%A7%92%E8%89%B2%E7%AE%A1%E7%90%86.jpg) | -                        |
| 审计日志     | ![操作日志](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%93%8D%E4%BD%9C%E6%97%A5%E5%BF%97.jpg)   | ![登录日志](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E7%99%BB%E5%BD%95%E6%97%A5%E5%BF%97.jpg) | -                        |
| 短信       | ![短信渠道](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E7%9F%AD%E4%BF%A1%E6%B8%A0%E9%81%93.jpg)   | ![短信模板](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E7%9F%AD%E4%BF%A1%E6%A8%A1%E6%9D%BF.jpg) | ![短信日志](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E7%9F%AD%E4%BF%A1%E6%97%A5%E5%BF%97.jpg) |
| 字典 & 敏感词 | ![字典类型](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%AD%97%E5%85%B8%E7%B1%BB%E5%9E%8B.jpg)   | ![字典数据](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%AD%97%E5%85%B8%E6%95%B0%E6%8D%AE.jpg) | ![敏感词](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%95%8F%E6%84%9F%E8%AF%8D.jpg)  |
| 错误码 & 通知 | ![错误码管理](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E9%94%99%E8%AF%AF%E7%A0%81%E7%AE%A1%E7%90%86.jpg) | ![通知公告](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E9%80%9A%E7%9F%A5%E5%85%AC%E5%91%8A.jpg) | -                        |

### 工作流程

| 模块      | biu                             | biu                             | biu                             |
|---------|---------------------------------|---------------------------------|---------------------------------|
| 流程模型    | ![流程模型-列表](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%B5%81%E7%A8%8B%E6%A8%A1%E5%9E%8B-%E5%88%97%E8%A1%A8.jpg) | ![流程模型-设计](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%B5%81%E7%A8%8B%E6%A8%A1%E5%9E%8B-%E8%AE%BE%E8%AE%A1.jpg) | ![流程模型-定义](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%B5%81%E7%A8%8B%E6%A8%A1%E5%9E%8B-%E5%AE%9A%E4%B9%89.jpg) |
| 表单 & 分组 | ![流程表单](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%B5%81%E7%A8%8B%E8%A1%A8%E5%8D%95.jpg)       | ![用户分组](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E7%94%A8%E6%88%B7%E5%88%86%E7%BB%84.jpg)       | -                               |
| 我的流程    | ![我的流程-列表](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%88%91%E7%9A%84%E6%B5%81%E7%A8%8B-%E5%88%97%E8%A1%A8.jpg) | ![我的流程-发起](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%88%91%E7%9A%84%E6%B5%81%E7%A8%8B-%E5%8F%91%E8%B5%B7.jpg) | ![我的流程-详情](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%88%91%E7%9A%84%E6%B5%81%E7%A8%8B-%E8%AF%A6%E6%83%85.jpg) |
| 待办 & 已办 | ![任务列表-审批](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E4%BB%BB%E5%8A%A1%E5%88%97%E8%A1%A8-%E5%AE%A1%E6%89%B9.jpg) | ![任务列表-待办](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E4%BB%BB%E5%8A%A1%E5%88%97%E8%A1%A8-%E5%BE%85%E5%8A%9E.jpg) | ![任务列表-已办](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E4%BB%BB%E5%8A%A1%E5%88%97%E8%A1%A8-%E5%B7%B2%E5%8A%9E.jpg) |
| OA 请假   | ![OA请假-列表](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/OA%E8%AF%B7%E5%81%87-%E5%88%97%E8%A1%A8.jpg) | ![OA请假-发起](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/OA%E8%AF%B7%E5%81%87-%E5%8F%91%E8%B5%B7.jpg) | ![OA请假-详情](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/OA%E8%AF%B7%E5%81%87-%E8%AF%A6%E6%83%85.jpg) |

### 基础设施

| 模块            | biu                           | biu                         | biu                       |
|---------------|-------------------------------|-----------------------------|---------------------------|
| 代码生成          | ![代码生成](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E4%BB%A3%E7%A0%81%E7%94%9F%E6%88%90.jpg)     | ![生成效果](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E7%94%9F%E6%88%90%E6%95%88%E6%9E%9C.jpg)   | -                         |
| 文档            | ![系统接口](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%8F%A3.jpg)     | ![数据库文档](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%95%B0%E6%8D%AE%E5%BA%93%E6%96%87%E6%A1%A3.jpg) | -                         |
| 文件 & 配置       | ![文件配置](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%96%87%E4%BB%B6%E9%85%8D%E7%BD%AE.jpg)     | ![文件管理](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%96%87%E4%BB%B6%E7%AE%A1%E7%90%862.jpg)  | ![配置管理](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E9%85%8D%E7%BD%AE%E7%AE%A1%E7%90%86.jpg) |
| 定时任务          | ![定时任务](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%AE%9A%E6%97%B6%E4%BB%BB%E5%8A%A1.jpg)     | ![任务日志](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E4%BB%BB%E5%8A%A1%E6%97%A5%E5%BF%97.jpg)   | -                         |
| API 日志        | ![访问日志](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E8%AE%BF%E9%97%AE%E6%97%A5%E5%BF%97.jpg)     | ![错误日志](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E9%94%99%E8%AF%AF%E6%97%A5%E5%BF%97.jpg)   | -                         |
| MySQL & Redis | ![MySQL](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/MySQL.jpg)   | ![Redis](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/Redis.jpg) | -                         |
| 监控平台          | ![Java监控](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/Java%E7%9B%91%E6%8E%A7.jpg) | ![链路追踪](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E9%93%BE%E8%B7%AF%E8%BF%BD%E8%B8%AA.jpg)   | ![日志中心](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%97%A5%E5%BF%97%E4%B8%AD%E5%BF%83.jpg) |

### 支付系统

| 模块      | biu                       | biu                             | biu                             |
|---------|---------------------------|---------------------------------|---------------------------------|
| 商家 & 应用 | ![商户信息](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%95%86%E6%88%B7%E4%BF%A1%E6%81%AF.jpg) | ![应用信息-列表](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%BA%94%E7%94%A8%E4%BF%A1%E6%81%AF-%E5%88%97%E8%A1%A8.jpg) | ![应用信息-编辑](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%BA%94%E7%94%A8%E4%BF%A1%E6%81%AF-%E7%BC%96%E8%BE%91.jpg) |
| 支付 & 退款 | ![支付订单](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%94%AF%E4%BB%98%E8%AE%A2%E5%8D%95.jpg) | ![退款订单](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E9%80%80%E6%AC%BE%E8%AE%A2%E5%8D%95.jpg)       | ---                             |
### 数据报表

| 模块    | biu                             | biu                             | biu                                   |
|-------|---------------------------------|---------------------------------|---------------------------------------|
| 报表设计器 | ![数据报表](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%8A%A5%E8%A1%A8%E8%AE%BE%E8%AE%A1%E5%99%A8-%E6%95%B0%E6%8D%AE%E6%8A%A5%E8%A1%A8.jpg) | ![图形报表](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%8A%A5%E8%A1%A8%E8%AE%BE%E8%AE%A1%E5%99%A8-%E5%9B%BE%E5%BD%A2%E6%8A%A5%E8%A1%A8.jpg) | ![报表设计器-打印设计](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E6%8A%A5%E8%A1%A8%E8%AE%BE%E8%AE%A1%E5%99%A8-%E6%89%93%E5%8D%B0%E8%AE%BE%E8%AE%A1.jpg) |
| 大屏设计器 | ![大屏列表](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%A4%A7%E5%B1%8F%E8%AE%BE%E8%AE%A1%E5%99%A8-%E5%88%97%E8%A1%A8.jpg)   | ![大屏预览](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%A4%A7%E5%B1%8F%E8%AE%BE%E8%AE%A1%E5%99%A8-%E9%A2%84%E8%A7%88.jpg)   | ![大屏编辑](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/%E5%A4%A7%E5%B1%8F%E8%AE%BE%E8%AE%A1%E5%99%A8-%E7%BC%96%E8%BE%91.jpg)         |

### 移动端（管理后台）

| biu                              | biu                              | biu                              |
|----------------------------------|----------------------------------|----------------------------------|
| ![](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/admin-uniapp/01.png) | ![](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/admin-uniapp/02.png) | ![](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/admin-uniapp/03.png) |
| ![](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/admin-uniapp/04.png) | ![](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/admin-uniapp/05.png) | ![](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/admin-uniapp/06.png) |
| ![](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/admin-uniapp/07.png) | ![](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/admin-uniapp/08.png) | ![](https://raw.githubusercontent.com/YunaiV/yudao-cloud/7755861b633ab63d47eebd68a2c360289e2b1ce0/.image/admin-uniapp/09.png) |

目前已经实现登录、我的、工作台、编辑资料、头像修改、密码修改、常见问题、关于我们等基础功能。
