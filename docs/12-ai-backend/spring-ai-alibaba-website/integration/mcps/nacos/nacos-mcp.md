# Nacos 的 mcp 配置

现有 MCP 服务如果按地址直连，使用 [Spring AI 客户端](../mcp-client-boot-starter-docs.md)。需要按服务名发现实例时，依次完成 [注册服务](nacos-registery-mcp.md) 和 [分布式客户端接入](nacos-distributed-mcp.md)。通过统一入口对接不同后端时，配置 [Nacos MCP 网关](nacos-gateway-mcp.md)。新旧协议并存时，先保留现有记录，再注册并验证 Modern 服务。

## 安装

nacos 下载页面：[Nacos Server 下载页面](https://nacos.io/download/nacos-server/?spm=5238cd80.2ef5001f.0.0.3f613b7cz5Lc7o)

![nacos-html.png](../../../../../_assets/f143646daa75858bedcc5634.webp)

本版本线依赖 Nacos Client 3.3.0。使用当前环境所支持的 Nacos 3.x 服务端，按 Nacos 官方部署文档选择二进制发行包。

## 基础配置

下载完后，在 nacos/conf/application.properties 文件中调整三个参数配置，用来实现对应的鉴权功能

```java
nacos.core.auth.server.identity.key=yingzi
nacos.core.auth.server.identity.value=yingzi
nacos.core.auth.plugin.nacos.token.secret.key=VGhpc0lzTXlDdXN0b21TZWNyZXRLZXkwMTIzNDU2Nzg=
```

![nacos-start.png](../../../../../_assets/b6805c5e12986e5db1f0e942.webp)

项目启动：cd 到 nacos/bin 目录下，这里以单机模式启动

```bash
sh startup.sh -m standalone
```

页面：[http://127.0.0.1/index.html](http://127.0.0.1:8080/index.html)

- 首次登录，需要为账号 nacos，设置初始密码

![nacos-login.png](../../../../../_assets/67f7f7fc9af3a7041ac4546d.webp)

## 界面说明

1. 可以为 MCP 单独建立一个命名空间
2. MCP 管理下的 MCP 列表，记录了注册上来的 MCP 服务信息

![nacos-desc.png](../../../../../_assets/08a56004785c11e924930d07.webp)

后续都以 public-mcp 为基准，记住对应的命名空间 ID 为：0908ca08-c382-404c-9d96-37fe1628b183

有关 mcp 相关的配置信息可在配置管理/配置列表中查看

![nacos-mcp-confog.png](../../../../../_assets/d87124e51915348e4c4b5bf0.webp)
