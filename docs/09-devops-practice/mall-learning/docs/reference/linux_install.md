学习不走弯路，[关注公众号](#公众号) 回复「学习路线」，获取mall项目专属学习路线！

# 虚拟机安装及使用Linux，看这一篇就够了！

> 本文将从虚拟机安装、Linux系统安装、SSH客户端工具使用三方面来详细介绍Linux系统的安装及使用。

## 虚拟机安装

> VirtualBox 是一款开源虚拟机软件，由Sun公司出品，现在则由Oracle进行开发。VirtualBox号称是最强的免费虚拟机软件，它性能优异且简单易用。可虚拟的系统包括Windows、Linux、MacOS、Android等操作系统！本文将使用VirtualBox作为虚拟机来安装Linux系统。

### VirtualBox的安装

- 我们先下载VirtualBox安装包，下载地址：https://www.virtualbox.org/wiki/Downloads
- 下载完成后双击运行安装包一路点击下一步即可：

![](../../../../_assets/5cd4747eaee2ea164bcad0b8.webp)

- 中途需要自定义一下安装路径：

![](../../../../_assets/7738aa255a5d7cd8c2e4e081.png)

- 最后点击完成，完成安装。

![](../../../../_assets/65b009ec531cc81d1329680a.webp)

### 创建虚拟机

- 创建一个Linux虚拟机：

![](../../../../_assets/3517dc1482db203231019c5d.png)

- 分配虚拟机内存大小，可以根据自己电脑配置来决定：

![](../../../../_assets/e38cb34e962139c883c93d3b.png)

- 创建虚拟硬盘：

![](../../../../_assets/dd40cdc14e7115b8be4805b3.png)

- 设置虚拟硬盘文件类型，这里选择DVI格式：

![](../../../../_assets/de07c8874549f5c9c21ad080.png)

- 选择动态分配空间大小，如果你的硬盘空间比较大的话，可以选择固定大小：

![](../../../../_assets/7c67d5dfed0a14a94ae31b9e.png)

- 设置虚拟硬盘的位置和大小：

![](../../../../_assets/76c1021c01f0b4250fd410be.png)

## Linux安装

> CentOS（Community Enterprise Operating System）是Linux发行版之一，中文意思为社区企业操作系统。它是来自于商业版 Red Hat Enterprise Linux依照开放源代码规定释出的源代码所编译而成，因此具有高度稳定性且完全开源。本文将以CentOS 7.6为例来介绍Linux系统的安装。

### 下载

- 下载地址：http://vault.centos.org/7.6.1810/isos/x86_64/
- 下载文件：CentOS-7-x86_64-DVD-1810.iso

### 安装

- 为虚拟机添加虚拟光盘，虚拟光盘指定为我们下载的ISO镜像文件：

![](../../../../_assets/2f882570332f6a8163374169.png)

- 点击启动运行虚拟机：

![](../../../../_assets/895952491fda3b46c7bb3f80.png)

- 运行成功后，选择`Install CentOS 7`进行安装：

![](../../../../_assets/a430dc5a9b6b00f874037ed5.png)

- 选择系统安装过程中的语言，建议选择`English`选项：

![](../../../../_assets/c76639a623fc7e35d872d418.webp)

- 需要进行设置的部分示意图：

![](../../../../_assets/2625c922ad809a519ca34200.webp)

- 时区设置，地区选择`Asia`，城市选择`Shanghai`：

![](../../../../_assets/18180cb3c45e51595d2ecb6f.webp)

- 语言支持选择安装英文、简体中文两种语言安装包：

![](../../../../_assets/299037ba57e900ce544d6733.webp)

- 软件安装设置选择`Server with GUI`，同时选择如图三种附加环境：

![](../../../../_assets/16c4dc9b8220a3b0ef700b5c.png)

- 磁盘分区设置，由于我的虚拟机设置的内存较小，需要创建一个较大的`swap`分区，内存设置较大的直接选择自动分区即可，这里我们使用手动分区：

![](../../../../_assets/064f6130b488a78a2f300286.webp)

- 按如图所示进行手动分区操作；

![](../../../../_assets/3ff2b70a2823d31a2e4a04f2.webp)

- 关于分区的几个目录的说明：
    - /：根分区；
    - swap：交换分区，可以当虚拟内存使用；
    - /boot：存储系统的引导信息和内核信息；
    - /usr：存储系统应用软件安装信息；
    - /var：存储系统日志信息。

- 网络设置，设置主机名称和进行网络激活操作：

![](../../../../_assets/8ccc1ed670302e23ab5665d9.webp)

- 单击`Begin Installation`进行安装：

![](../../../../_assets/00f54818f75dd11b5ab4af50.webp)

- 安装过程中可以设置`root`用户的密码；

![](../../../../_assets/5f57ab44b27ca5dbb65e7909.webp)

- 完成安装后重新启动即可进入系统，第一次启动需要同意协议并完成配置：

![](../../../../_assets/03b0d884d00bf2444756cbfe.webp)

- 此时宿主机还无法直接访问虚拟机，需要将虚拟机的网络模式改为桥接模式才可以。

![](../../../../_assets/0a095de2afc6b9e38ef23e1e.png)


## Xshell使用

> Xshell是一款SSH连接客户端工具，可以用于远程操作Linux系统。Xshell对于家庭和学校可以免费使用，提供一个有效邮箱，下载链接就会发送到你的的邮箱。

- 免费版本申请地址：https://www.netsarang.com/zh/free-for-home-school/

- 下载并安装完成Xshell以后，在Linux系统中打开命令行：

![](../../../../_assets/d16cf52bf3ba655c0488f0bc.webp)

- 输入`ifconfig`命令获取IP地址；

![](../../../../_assets/14f7b1f8d46fa082bb20812d.png)

- 获取完成后通过Xshell进行连接，并输入账号和密码：

![](../../../../_assets/7b980fce613ffa2f26f55d98.png)

- 连接完成后即可远程使用Linux系统了。

![](../../../../_assets/2314d263bfea681b0697694b.png)

## 其他相关

### 修改默认启动模式

如果不想默认启动图形化界面的话，可以修改默认的启动模式，因为图形化界面还是比较占用内存的，使用命令如下。

```bash
# 将默认级别修改为多用户文本模式
systemctl set-default multi-user.target
# 将默认级别修改为图形用户界面模式
systemctl set-default graphical.target
# 重启
reboot
```

### Linux常用命令

可以参考下这个：[开发者必备Linux命令](/reference/linux)

## 公众号

![公众号图片](http://macro-oss.oss-cn-shenzhen.aliyuncs.com/mall/banner/qrcode_for_macrozheng_258.jpg)