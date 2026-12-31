---
title: Context Path插件
keywords: ["contextPath"]
description: contextPath插件
---

# 1. 概述

## 1.1 插件名称

* 上下文路径插件

## 1.2 适用场景

* 不同的服务可以通过设置不同的上下文路径来做服务的流量治理

## 1.3 插件功能

* 设置服务的上下文路径
* 在接口调用的时候插件统一给服务的接口地址加上前缀

## 1.4 插件代码

* 核心模块 ```shenyu-plugin-context-path```
* 核心类 ```org.apache.shenyu.plugin.context.path.ContextPathPlugin```

## 1.5 添加自哪个 shenyu 版本

* 2.3.0

# 2. 如何使用插件

## 2.1 插件使用流程图

![](../../../../../../../../_assets/51794407aa69f00dd361c676.webp)

## 2.2 导入 pom

- 在网关的 `pom.xml` 文件中添加插件 maven 配置。

```xml
  <dependency>
      <groupId>org.apache.shenyu</groupId>
      <artifactId>shenyu-spring-boot-starter-gateway</artifactId>
     <version>${project.version}</version>
  </dependency>
```

## 2.3 启用插件

- 在 `shenyu-admin` --> 基础配置 --> 插件管理 --> `contextPath` 设置为开启。

![](../../../../../../../../_assets/203482481602a95df2ba94b7.webp)

## 2.4 配置插件

- 配置客户端项目的 contextPath

![](../../../../../../../../_assets/c7b4cc97779bd945ef699515.webp)

- 选择器和规则设置，请参考：[选择器和规则管理](../../user-guide/admin-usage/selector-and-rule)。
- shenyu-admin contextPath 插件配置，可以配置 contextPath 和 addPrefix：contextPath 定义了 contextPath 的值，addPrefix 定义了接口调用时需要自动增加的的前缀。

![](../../../../../../../../_assets/c90a50ee2a64e32fa210a6b6.webp)

## 2.5 示例

### 2.5.1 示例 设置服务的上下文路径

#### 2.5.1.1 参考[本地部署](https://shenyu.apache.org/zh/docs/deployment/deployment-local)启动 admin 和网关

#### 2.5.1.2 参考 2.2 导入 pom 并重启网关

#### 2.5.1.3 参考 2.3 启用插件

#### 2.5.1.4 客户端项目配置 contextPath

客户端项目可以直接使用 [shenyu-examples-http](https://github.com/apache/shenyu/tree/v2.7.2/shenyu-examples/shenyu-examples-http)，并在 application.yml 中配置 contextPath。

![](../../../../../../../../_assets/c7b4cc97779bd945ef699515.webp)

配置完成后启动，可以看到 shenyu-admin 中多了一条 context 的 selector 和 rule 配置。
 
![](../../../../../../../../_assets/4d28bdce98463e518a5dee91.webp)

#### 2.5.1.5 接口调用

![](../../../../../../../../_assets/83d18d96294d62db231bd4b4.webp)

### 2.5.2 示例 增加前缀

#### 2.5.2.1 参考[本地部署](https://shenyu.apache.org/zh/docs/deployment/deployment-local)启动 admin 和网关

#### 2.5.2.2 参考 2.2 导入 pom 并重启网关

#### 2.5.2.3 参考 2.3 启用插件

#### 2.5.2.4 客户端项目配置 contextPath

客户端项目可以直接使用 [shenyu-examples-http](https://github.com/apache/shenyu/tree/v2.7.2/shenyu-examples/shenyu-examples-http)，并在 application.yml 中配置 contextPath。

![](../../../../../../../../_assets/c7b4cc97779bd945ef699515.webp)

配置完成后启动，可以看到 shenyu-admin 中多了一条 context 的 selector 和 rule 配置。

![](../../../../../../../../_assets/4d28bdce98463e518a5dee91.webp) 

#### 2.5.2.5 修改 addPrefix 的值

![](../../../../../../../../_assets/bedb88b3bdcce8e0fb6f3990.webp)

#### 2.5.2.6 修改选择器和条件配置中 uri 的值，删除掉 addPrefix 部分，由于本例使用了 http 协议的服务，因此需要修改 divide 插件。

![](../../../../../../../../_assets/a241ee5164dfb652e73b64a2.webp)

#### 2.5.2.7 接口调用

![](../../../../../../../../_assets/780877c7943a4d90bbc23064.webp)

### 2.5.3 示例 应用切流

#### 2.5.3.1 参考[本地部署](https://shenyu.apache.org/zh/docs/deployment/deployment-local)启动 admin 和网关

#### 2.5.3.2 参考 2.2 导入 pom 并重启网关

#### 2.5.3.3 参考 2.3 启用插件

#### 2.5.3.4 客户端项目启动

客户端项目可以直接使用 [shenyu-examples-http](https://github.com/apache/shenyu/tree/v2.7.2/shenyu-examples/shenyu-examples-http)和 [shenyu-examples-https](https://github.com/apache/shenyu/tree/v2.7.2/shenyu-examples/shenyu-examples-https)。

启动后，可以看到 shenyu-admin 中多了2条 context 的 selector 和 rule 配置。

![](../../../../../../../../_assets/3bf3d8273da94e8d499e0c4a.webp)

#### 2.5.3.5 修改 rewriteContextPath 的值

![](../../../../../../../../_assets/5be2fb501fe9b66a599e2b21.webp)

注意：percentage可以调节切流比例，0~100，默认100，表示全部切流。

#### 2.5.2.6 接口调用

![](../../../../../../../../_assets/2ea3ed601eb4f0fb7c6095fc.webp)

# 3. 如何禁用插件

- 在 `shenyu-admin` --> 基础配置 --> 插件管理 --> `contextPath` 设置为禁用。

![](../../../../../../../../_assets/09066446a21fdf5d8c97bae5.webp)
