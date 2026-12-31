---
sidebar_position: 8
sidebar_label: 基准测试
title: 基准测试报告
keywords: ["test", "benchmark-test"]
description: ShenYu 基准测试报告
---

## 硬件环境

### 后端Mock服务所在服务器:

- CPU: 4核8线程 Intel Cascade Lake @ 3.0GHz 
- RAM: 16G

### 网关节点所在服务器:

- CPU: 4核8线程 Intel Cascade Lake @ 3.0GHz 
- RAM: 16G

测试工具占用资源很少，安装在网关节点服务器。

## ShenYu 版本

- ShenYu Admin: 2.6.0
- ShenYu Bootstrap: 2.6.0

## 测试工具

wrk-4.2.0

## 测试用例说明

### 说明

- 使用 Mock 服务模拟一个平均响应时长 20ms ，响应报文约 2k 的接口
- 每次测试时长 3 分钟
- JDK版本: OpenJdk-1.8.0
- HTTP 请求端分别使用 `NettyClient` 和 `WebClient` 进行测试
- 日志级别为WARN
- Apache ShenYu Bootstrap部署模式：单机部署
- Apache ShenYu Admin部署在mock服务器上。
 
### JVM 配置

```
-Xmx 4g 
-Xms 4g 
-Xmn 1g 
-Xss 512k 
-XX: +DisableExplicitGC 
-XX: LargePageSizeInBytes=128m
```

### 公共配置

* application.yml

```yml
matchCache:
  selector:
    selectorEnabled: true
    initialCapacity: 10000 # initial capacity in cache
    maximumSize: 10000 # max size in cache
  rule:
    initialCapacity: 10000 # initial capacity in cache
    maximumSize: 65536 # max size in cache
trie:
  enabled: true
  childrenSize: 10000
  pathVariableSize: 1000
  pathRuleCacheSize: 1000
  matchMode: antPathMatch
```

```yml
netty:
  http:
  # set to false, user can custom the netty tcp server config.
  webServerFactoryEnabled: true
  selectCount: 1
  workerCount: 8
  accessLog: false
  serverSocketChannel:
    soRcvBuf: 87380
    soBackLog: 128
    soReuseAddr: false
    connectTimeoutMillis: 10000
    writeBufferHighWaterMark: 65536
    writeBufferLowWaterMark: 32768
    writeSpinCount: 16
    autoRead: false
    allocType: "pooled"
    messageSizeEstimator: 8
    singleEventExecutorPerGroup: true
  socketChannel:
    soKeepAlive: false
    soReuseAddr: false
    soLinger: -1
    tcpNoDelay: true
    soRcvBuf: 87380
    soSndBuf: 16384
    ipTos: 0
    allowHalfClosure: false
    connectTimeoutMillis: 10000
    writeBufferHighWaterMark: 65536
    writeBufferLowWaterMark: 32768
    writeSpinCount: 16
    autoRead: false
    allocType: "pooled"
    messageSizeEstimator: 8
    singleEventExecutorPerGroup: true
```

```yaml
  file:
    enabled: false
    maxSize : 10
```

```yaml
  cross:
    enabled: false
```

```yaml
logging:
  level:
    root: warn
    org.springframework.boot: warn
    org.apache.ibatis: warn
    org.apache.shenyu.bonuspoint: warn
    org.apache.shenyu.lottery: warn
    org.apache.shenyu: warn
```

* logback.xml

```xml
    <root level="WARN">
        <appender-ref ref="ASYNC_STDOUT"/>
        <appender-ref ref="ASYNC_FILE"/>
        <appender-ref ref="ASYNC_ERROR_FILE"/>
    </root>
```

### WebClient配置

```yml
httpclient:
  strategy: webClient # netty
  connectTimeout: 45000 # 45000
  responseTimeout: 3000 # 3000
  readerIdleTime: 3000 # 3000
  writerIdleTime: 3000 # 3000
  allIdleTime: 3000 # 3000
  readTimeout: 3000 # 3000
  writeTimeout: 3000 # 3000
  wiretap: false # false
  keepAlive: false # false
  maxInMemorySize: 1 # 1
  pool:
    type: ELASTIC # ELASTIC
    name: proxy # proxy
    maxConnections: 16 # 16
    acquireTimeout: 45000 # 45000
    maxIdleTime: 3000 # 3000
```

### NettyClient配置

```yml
httpclient:
  strategy: netty # netty
  connectTimeout: 45000 # 45000
  responseTimeout: 3000 # 3000
  readerIdleTime: 3000 # 3000
  writerIdleTime: 3000 # 3000
  allIdleTime: 3000 # 3000
  readTimeout: 3000 # 3000
  writeTimeout: 3000 # 3000
  wiretap: false # false
  keepAlive: false # false
  maxInMemorySize: 1 # 1
  pool:
    type: ELASTIC # ELASTIC
    name: proxy # proxy
    maxConnections: 16 # 16
    acquireTimeout: 45000 # 45000
    maxIdleTime: 3000 # 3000
```

## 基准测试结果

* 直接访问后端

| **QPS** | **50% latency (ms)** | **75% latency (ms)** | **90% latency (ms)** | **99% latency (ms)** | **平均响应时间(ms)** | **最大响应时间(ms)** |
|:---------------:|:----------------------:|:----------------------:|:----------------------:|:----------------------:|:----------------:|:----------------:|
| 28998.20      | 19.81                | 23.78                | 28.26                | 41.24                | 20.92          | 402.90          |

* netty

|  currency | QPS      | 50% latency (ms) | 75% latency (ms) | 90% latency (ms) | 99% latency (ms) | 平均响应时间(ms) | 最大响应时间(ms) |
|:---------:|:----------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------:|:------------:|
| 600  并发 | 20472.95 | 19.37            | 25.36            | 32.89            | 69.92            | 22.09      | 1043.33    |
| 800  并发 | 20703.55 | 23.57            | 31.32            | 40.11            | 77.28            | 26.11      | 576.47     |
| 1000 并发 | 20979.91 | 29.21            | 37.86            | 47.23            | 80.91            | 31.20      | 860.55     |
| 1200 并发 | 21129.88 | 32.45            | 42.40            | 52.68            | 96.10            | 35.06      | 1070       |

* webClient

| currency | QPS      | 50% latency (ms) | 75% latency (ms) | 90% latency (ms) | 99% latency (ms) | 平均响应时间(ms) | 最大响应时间(ms) |
|:--------:|:----------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------:|:------------:|
| 600  并发  | 18640.47 | 15.77            | 24.77            | 38.26            | 80.31            | 20.32      | 852.06     |
| 800  并发  | 18723.44 | 18.12            | 28.69            | 44.96            | 95.3             | 23.52      | 765.26     |
| 1000 并发  | 18928.99 | 19.99            | 31.42            | 49.09            | 108.84           | 25.93      | 1040       |
| 1200 并发  | 18965.37 | 22.10            | 34.62            | 54.48            | 122.31           | 28.66      | 1075       |


### 直接访问后端测试结果

#### 测试结果

| **QPS** | **50% latency (ms)** | **75% latency (ms)** | **90% latency (ms)** | **99% latency (ms)** | **平均响应时间(ms)** | **最大响应时间(ms)** |
|:---------------:|:----------------------:|:----------------------:|:----------------------:|:----------------------:|:----------------:|:----------------:|
| 28998.20      | 19.81                | 23.78                | 28.26                | 41.24                | 20.92          | 402.90          |

#### 测试截图

<img src="../../../../../../../_assets/20a309b136119730c797c1e2.webp" width="100%" height="100%" />

### netty 测试结果

#### 测试结果

|  currency | QPS      | 50% latency (ms) | 75% latency (ms) | 90% latency (ms) | 99% latency (ms) | 平均响应时间(ms) | 最大响应时间(ms) |
|:---------:|:----------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------:|:------------:|
| 600  并发 | 20472.95 | 19.37            | 25.36            | 32.89            | 69.92            | 22.09      | 1043.33    |
| 800  并发 | 20703.55 | 23.57            | 31.32            | 40.11            | 77.28            | 26.11      | 576.47     |
| 1000 并发 | 20979.91 | 29.21            | 37.86            | 47.23            | 80.91            | 31.20      | 860.55     |
| 1200 并发 | 21129.88 | 32.45            | 42.40            | 52.68            | 96.10            | 35.06      | 1070       |

#### 测试截图

##### 600 并发

<img src="../../../../../../../_assets/cd014e4ccc5c95285558b6f6.webp" width="100%" height="100%" />
<img src="../../../../../../../_assets/ca9d3e1364aa536584a86d8f.webp" width="100%" height="100%" />
<img src="../../../../../../../_assets/58308f3ea31dfc0a4bd807b1.webp" width="100%" height="100%" />

##### 800 并发

<img src="../../../../../../../_assets/f39915339873739818d1b4a7.webp" width="100%" height="100%" />
<img src="../../../../../../../_assets/f38f7420f685d402fdd8aea5.png" width="100%" height="100%" />
<img src="../../../../../../../_assets/ea452ab7d169dbaadd9f8304.webp" width="100%" height="100%" />        

##### 1000 并发

<img src="../../../../../../../_assets/8566ef7a1acff91ac848088d.webp" width="100%" height="100%" />
<img src="../../../../../../../_assets/4baa9adbd92fb644ae5b7057.webp" width="100%" height="100%" />
<img src="../../../../../../../_assets/0be5f0018cf7dacb92155435.webp" width="100%" height="100%" />

##### 1200 并发

<img src="../../../../../../../_assets/5cde4911f6083e1a65a42da6.webp" width="100%" height="100%" />
<img src="../../../../../../../_assets/6c91b5f2b918bde308d4b2c3.webp" width="100%" height="100%" />
<img src="../../../../../../../_assets/abd5b9822855bc8d52727884.webp" width="100%" height="100%" />

### webClient 测试结果

#### 测试结果

| currency | QPS      | 50% latency (ms) | 75% latency (ms) | 90% latency (ms) | 99% latency (ms) | 平均响应时间(ms) | 最大响应时间(ms) |
|:--------:|:----------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------:|:------------:|
| 600  并发  | 18640.47 | 15.77            | 24.77            | 38.26            | 80.31            | 20.32      | 852.06     |
| 800  并发  | 18723.44 | 18.12            | 28.69            | 44.96            | 95.3             | 23.52      | 765.26     |
| 1000 并发  | 18928.99 | 19.99            | 31.42            | 49.09            | 108.84           | 25.93      | 1040       |
| 1200 并发  | 18965.37 | 22.10            | 34.62            | 54.48            | 122.31           | 28.66      | 1075       |

#### 测试截图

##### 600 并发

<img src="../../../../../../../_assets/dcf327d9faf990ba9cc04a76.webp" width="100%" height="100%" />
<img src="../../../../../../../_assets/aee53778fc8b093776faf8ad.webp" width="100%" height="100%" />
<img src="../../../../../../../_assets/f24c99d667ab688f9841d646.webp" width="100%" height="100%" />

##### 800 并发

<img src="../../../../../../../_assets/f359ead05081470fbc7dbbd8.webp" width="100%" height="100%" />
<img src="../../../../../../../_assets/d5cc23cf912f6926eb18284d.webp" width="100%" height="100%" />

##### 1000 并发

<img src="../../../../../../../_assets/5064e6a2cfda1b14af246a9c.webp" width="100%" height="100%" />
<img src="../../../../../../../_assets/5c0595d8e82639bf76f293fb.webp" width="100%" height="100%" />

##### 1200 并发

<img src="../../../../../../../_assets/bab5d13e81f84f36482504b5.webp" width="100%" height="100%" />
<img src="../../../../../../../_assets/0c6de4616a3851148388e654.webp" width="100%" height="100%" />        
