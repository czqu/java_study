学习不走弯路，[关注公众号](#公众号) 回复「学习路线」，获取mall项目专属学习路线！

# Github标星19K+Star，10分钟自建对象存储服务！

> 对象存储服务可以用来存储各类文件，`mall`项目中的图片存储采用的是OSS，今天我们来讲下如何自己搭建一个对象存储服务来存储图片。

## MinIO简介

MinIO 是一款基于Go语言的高性能对象存储服务，在Github上已有19K+Star。它采用了Apache License v2.0开源协议，非常适合于存储大容量非结构化的数据，例如图片、视频、日志文件、备份数据和容器/虚拟机镜像等。
本文将使用 MinIO 来自建一个对象存储服务用于存储图片。

## 安装及部署

> MinIO的安装方式有很多，这里我们使用它在Docker环境下的安装方式。

- 下载MinIO的Docker镜像：

```bash
docker pull minio/minio
```

- 在Docker容器中运行MinIO，这里我们将MiniIO的数据和配置文件夹挂在到宿主机上：

```bash
docker run -p 9090:9000 --name minio \
  -v /mydata/minio/data:/data \
  -v /mydata/minio/config:/root/.minio \
  -d minio/minio server /data
```

- 运行成功后，访问该地址来登录并使用MinIO，默认Access Key和Secret都是`minioadmin`：http://192.168.6.132:9090

![](../../../../_assets/8a59b322d2d0d88f95d048c9.png)

## 上传文件及使用

> 通过使用MinIO的网页端即可完成文件的上传下载功能，下面我们以图片上传下载为例来演示下该功能。

- 在存储文件之前，我们需要新建一个存储桶：

![](../../../../_assets/39fe300f06c049faf97a5995.png)

- 存储桶创建完成后，通过上传按钮可以上传文件，这里我们上传一张图片：

![](../../../../_assets/915d76942f8a1f5f26c3e89e.png)

- 图片上传完成后，我们可以通过拷贝链接按钮来获取图片访问路径，但是这只是个临时的访问路径：

![](../../../../_assets/6279752523a756762c69ee39.webp)

- 要想获取一个永久的访问路径，需要修改存储桶的访问策略，我们可以点击存储桶右上角的编辑策略按钮来修改访问策略；

![](../../../../_assets/97b4a2d79fe34160e47ccfed.png)

- 这里有三种访问策略可以选择，一种只读、一种只写、一种可读可写，这里我们选择只读即可，但是需要注意的是，访问前缀需要设置为`*.*`，否则会无法访问；

![](../../../../_assets/112b665eb9b3a0de4ab378e4.webp)

- 设置完成后，我们只需要通过拷贝链接中的前一串路径即可永久访问该文件；

![](../../../../_assets/c06a153241089f0f1af1ecf0.webp)

- 访问图片效果展示：

![](../../../../_assets/3c691e1aca18d478c2906f01.webp)

## MinIO客户端的使用

> 虽然MinIO的网页端管理已经很方便了，但是官网还是给我们提供了基于命令行的客户端MinIO Client(简称mc)，下面我们来讲讲它的使用方法。

### 常用命令

> 下面我们先来熟悉下mc的命令，这些命令和Linux中的命令有很多相似之处。

| 命令    | 作用                                          |
| ------- | --------------------------------------------- |
| ls      | 列出文件和文件夹                              |
| mb      | 创建一个存储桶或一个文件夹                    |
| cat     | 显示文件和对象内容                            |
| pipe    | 将一个STDIN重定向到一个对象或者文件或者STDOUT |
| share   | 生成用于共享的URL                             |
| cp      | 拷贝文件和对象                                |
| mirror  | 给存储桶和文件夹做镜像                        |
| find    | 基于参数查找文件                              |
| diff    | 对两个文件夹或者存储桶比较差异                |
| rm      | 删除文件和对象                                |
| events  | 管理对象通知                                  |
| watch   | 监听文件和对象的事件                          |
| policy  | 管理访问策略                                  |
| session | 为cp命令管理保存的会话                        |
| config  | 管理mc配置文件                                |
| update  | 检查软件更新                                  |
| version | 输出版本信息                                  |

### 安装及配置

> 由于MinIO服务端中并没有自带客户端，所以我们需要安装配置完客户端后才能使用，这里以Docker环境下的安装为例。

- 下载MinIO Client 的Docker镜像：

```bash
docker pull minio/mc
```

- 在Docker容器中运行mc：

```bash
docker run -it --entrypoint=/bin/sh minio/mc
```

- 运行完成后我们需要进行配置，将我们自己的MinIO服务配置到客户端上去，配置的格式如下：

```bash
mc config host add <ALIAS> <YOUR-S3-ENDPOINT> <YOUR-ACCESS-KEY> <YOUR-SECRET-KEY> <API-SIGNATURE>
```

- 对于我们的MinIO服务可以这样配置：

```bash
mc config host add minio http://192.168.6.132:9090 minioadmin minioadmin S3v4
```

### 常用操作

- 查看存储桶和查看存储桶中存在的文件：

```bash
# 查看存储桶
mc ls minio
# 查看存储桶中存在的文件
mc ls minio/blog
```

![](../../../../_assets/c6636a92c93ec3741c5793a5.png)

- 创建一个名为`test`的存储桶：

```bash
mc mb minio/test
```

![](../../../../_assets/96a8617fbc147a00c543be27.png)

- 共享`avatar.png`文件的下载路径：

```bash
mc share download minio/blog/avatar.png
```

![](../../../../_assets/3fc68972bae055e5819cfce1.png)

- 查找`blog`存储桶中的png文件：

```bash
mc find minio/blog --name "*.png"
```

![](../../../../_assets/6d5cfec0d336ef586fb922cc.png)

- 设置`test`存储桶的访问权限为`只读`：

```bash
# 目前可以设置这四种权限：none, download, upload, public
mc policy set download minio/test/
# 查看存储桶当前权限
mc policy list minio/test/
```

![](../../../../_assets/2abe1bf0bd65fffcfb25a350.png)

## 参考资料

详细了解MinIO可以参考官方文档：https://docs.min.io/cn/minio-quickstart-guide.html

## 公众号

![公众号图片](http://macro-oss.oss-cn-shenzhen.aliyuncs.com/mall/banner/qrcode_for_macrozheng_258.jpg)