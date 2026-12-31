学习不走弯路，[关注公众号](#公众号) 回复「学习路线」，获取mall项目专属学习路线！

# mall在Windows环境下的部署

> 本文主要以图文的形式讲解mall项目所需环境在windows下的安装，主要包括IDEA、Mysql、Redis、Mongodb、RabbitMQ、Elasticsearch、Logstash、Kibana、OSS。

## IDEA

- 关于IDEA的安装与使用请参考：https://github.com/judasn/IntelliJ-IDEA-Tutorial

- 搜索插件仓库，安装插件`Lombok`；

![](../../../../_assets/a5fa644442f53be2bb1986a1.png)

- 将项目下载到本地，然后直接打开。

![](../../../../_assets/b59aa688cd8a76f863d635fc.png)

![](../../../../_assets/848541df2773e9215803ae48.png)

## Mysql

- 下载并安装mysql`5.7`版本，下载地址：https://dev.mysql.com/downloads/installer/
- 设置数据库帐号密码：root root
- 下载并安装客户端连接工具Navicat,下载地址：http://www.formysql.com/xiazai.html
- 创建数据库`mall`
- 导入document/sql下的`mall.sql`文件

## Redis

- 下载Redis,下载地址：https://github.com/MicrosoftArchive/redis/releases

![](../../../../_assets/f3bb1056429cbe148da8c8a1.png)

- 下载完后解压到指定目录；

![](../../../../_assets/e96ad8d3a9827c6397323295.png)

- 在当前地址栏输入cmd后，执行redis的启动命令：`redis-server.exe redis.windows.conf`

![](../../../../_assets/6ddbca1689e2d4d79286abd2.png)

## Elasticsearch

- 下载Elasticsearch`7.6.2`的zip包，并解压到指定目录，下载地址：https://www.elastic.co/cn/downloads/past-releases/elasticsearch-7-6-2

![](../../../../_assets/3373da965b95945e537614d8.png)

- 安装中文分词插件，在`elasticsearch-7.6.2\bin`目录下执行以下命令：

```bash
elasticsearch-plugin install https://github.com/medcl/elasticsearch-analysis-ik/releases/download/v7.6.2/elasticsearch-analysis-ik-7.6.2.zip
```

![](../../../../_assets/0068e809c18c088e7f5535eb.png)

- 运行bin目录下的`elasticsearch.bat`启动Elasticsearch服务。

![](../../../../_assets/af02769713181982b2818408.png)

## Kibana

- 下载Kibana，作为访问Elasticsearch的客户端，请下载`7.6.2`版本的zip包，并解压到指定目录，下载地址：https://www.elastic.co/cn/downloads/past-releases/kibana-7-6-2

![](../../../../_assets/2538185e40acf252b65d9077.png)

- 运行bin目录下的`kibana.bat`，启动Kibana服务；

![](../../../../_assets/12daf02eeb1144cb246c0e93.png)

- 打开Kibana的用户界面，访问地址：http://localhost:5601

![](../../../../_assets/3b20e13ba46264a0ed40ed58.png)

## Logstash

- 下载Logstash，用于收集日志，请下载`7.6.2`版本的zip包，并解压到指定目录，下载地址：https://www.elastic.co/cn/downloads/past-releases/logstash-7-6-2

![](../../../../_assets/ef7f10aa3404d4dbffc37788.png)

- 将Logstash的配置文件`logstash.conf`拷贝到安装目录的`bin`目录下，配置文件地址：https://github.com/macrozheng/mall/blob/master/document/elk/logstash.conf

![](../../../../_assets/9fe96fc8fc8089a9de93d8ae.png)

- Logstash需要安装json_lines插件。

```bash
logstash-plugin install logstash-codec-json_lines
```

- 运行bin目录下的`logstash.bat`，启动Logstash服务，启动命令如下：

```bash
logstash -f logstash.conf
```

## Mongodb

- 下载MongoDB安装包，选择`Windows x64`版本安装，下载地址：https://www.mongodb.com/download-center/community

![](../../../../_assets/b8b86139ce4ee522cdd0f39a.png)

- 运行MongoDB安装包并选择自定义安装，设置好安装路径；

![](../../../../_assets/b4b5dd6c3f00272d0a8e5cf4.png)

- 配置MongoDB，让MongoDB作为服务运行，并配置好数据目录和日志目录；

![](../../../../_assets/b392d3718266f338ecb3ff8f.png)

- 取消MongoDB Compass的安装选项（不取消安装极慢），需要可自行安装；

![](../../../../_assets/f405b1927d15f45268a1a267.png)

- 双击`mongo.exe`可以运行MongoDB自带客户端，操作MongoDB；

![](../../../../_assets/36f57f33db8a9a64573e20ea.png)

- 连接成功后会显示如下信息；

![](../../../../_assets/d5fa931b534abf7120150d3d.png)

- 如果需要移除MongoDB服务，只需使用管理员权限运行`cmd`工具，并输入如下命令。

```bash
sc.exe delete MongoDB
```

- 下载客户端工具`Robo 3T`，下载地址：https://robomongo.org/download

![](../../../../_assets/4b88c13a3ffc361ac10fc7cb.webp)

- 下载完成后解压，双击`robo3t.exe`即可使用；

![](../../../../_assets/7a3716a82f616ba48e64067e.png)

- 之后创建一个到MongoDB的连接；

![](../../../../_assets/66d83253a46e8cc2c4d75e24.png)

- 创建连接成功以后，就可以操作MongoDB了。

![](../../../../_assets/a641eef30a0c3b5ee9e0a6ba.png)

## RabbitMQ

- 安装Erlang，下载地址：http://erlang.org/download/otp_win64_21.3.exe

![](../../../../_assets/ca8546a1bfc4009176e21b44.png)

- 安装RabbitMQ，下载地址：https://dl.bintray.com/rabbitmq/all/rabbitmq-server/3.7.14/rabbitmq-server-3.7.14.exe

![](../../../../_assets/85303a24fbda0f86256cbb54.png)

- 安装完成后，进入RabbitMQ安装目录下的sbin目录

![](../../../../_assets/032eb75c4a4caad19bc0bf92.png)

- 在地址栏输入cmd并回车启动命令行，然后输入以下命令启动管理功能：

```
rabbitmq-plugins enable rabbitmq_management
```

![](../../../../_assets/5f85cade81db999461ed985b.png)

- 访问地址查看是否安装成功：http://localhost:15672/

![](../../../../_assets/56a54ec6bfb61bc74c7ab591.png)

- 输入账号密码并登录：guest guest

- 创建帐号并设置其角色为管理员：mall mall

![](../../../../_assets/88ce83da612a74da4c6a452b.png)

- 创建一个新的虚拟host为：/mall

![](../../../../_assets/8220cac4d7415beb7f39cb57.png)

- 点击mall用户进入用户配置页面

![](../../../../_assets/5248b5a72b9d7517559c02b3.png)

- 给mall用户配置该虚拟host的权限

![](../../../../_assets/df67b8d920622fac08291285.png)

- 至此，RabbitMQ的安装和配置完成。

## OSS

### 开通OSS服务

- 登录阿里云官网；
- 将鼠标移至产品标签页，单击对象存储 OSS，打开OSS 产品详情页面；
- 在OSS产品详情页，单击立即开通。

### 创建存储空间

- 点击网页右上角控制台按钮进入控制台；

![](../../../../_assets/13c771135e1cca0837218139.png)

- 选择我的云产品中的对象存储OSS；

![](../../../../_assets/5d57712f41c3b961f198b154.png)

- 点击左侧存储空间的加号新建存储空间；

![](../../../../_assets/a28dd976e033e9579d315808.png)

- 新建存储空间并设置读写权限为公共读。

![](../../../../_assets/76280073d893f0e38f32c84c.png)

### 跨域资源共享（CORS）的设置

- 选择一个存储空间，打开其基础设置；

![](../../../../_assets/51f50bb55ee15c4749ae3d86.png)

- 点击跨越设置的设置按钮；

![](../../../../_assets/3aa106181ce70c08eb4f9e84.png)

- 点击创建规则；

![](../../../../_assets/cbd13247c3d152c275635e86.png)

- 进行跨域规则设置；

![](../../../../_assets/65656de00d8a38f11a453e1b.png)

## mall-admin

- 启动项目：直接运行com.macro.mall.MallAdminApplication的main方法即可；
- 接口文档地址：http://localhost:8080/swagger-ui.html

## mall-search

- 启动项目：直接运行com.macro.mall.search.MallSearchApplication的main方法即可；
- 接口文档地址：http://localhost:8081/swagger-ui.html
- 使用前需要先调用接口导入数据；http://localhost:8081/esProduct/importAll
- 如出现无法启动的问题，可以先删除Elasticsearch里面的数据再启动

## mall-portal

- 启动mall-portal项目：直接运行com.macro.mall.portal.MallPortalApplication的main方法即可；
- 接口文档地址：http://localhost:8085/swagger-ui.html

## 公众号

![公众号图片](http://macro-oss.oss-cn-shenzhen.aliyuncs.com/mall/banner/qrcode_for_macrozheng_258.jpg)
