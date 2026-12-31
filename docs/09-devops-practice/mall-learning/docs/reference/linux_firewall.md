学习不走弯路，[关注公众号](#公众号) 回复「学习路线」，获取mall项目专属学习路线！

## Linux防火墙Firewall和Iptables的使用

> Linux中有两种防火墙软件，ConterOS7.0以上使用的是firewall，ConterOS7.0以下使用的是iptables，本文将分别介绍两种防火墙软件的使用。

## Firewall

- 开启防火墙：
```shell
systemctl start firewalld
```
- 关闭防火墙：
```shell
systemctl stop firewalld
```
- 查看防火墙状态：
```shell
systemctl status firewalld
```
- 设置开机启动：
```shell
systemctl enable firewalld
```
- 禁用开机启动：
```shell
systemctl disable firewalld
```
- 重启防火墙：
```shell
firewall-cmd --reload
```
- 开放端口（修改后需要重启防火墙方可生效）：
```shell
firewall-cmd --zone=public --add-port=8080/tcp --permanent
```
![](../../../../_assets/0c4f0509730c47e8f9c391b5.png)
- 查看开放的端口：
```shell
firewall-cmd --list-ports
```
![](../../../../_assets/db46bfbd20c509b5afad6774.png)
- 关闭端口：
```shell
firewall-cmd --zone=public --remove-port=8080/tcp --permanent
```
![](../../../../_assets/ef2e6631ca6855c34757eb4c.png)

## Iptables

### 安装

> 由于CenterOS7.0以上版本并没有预装Iptables,我们需要自行装。

- 安装前先关闭firewall防火墙
![](../../../../_assets/3c43ff7a71e78b45298d33cc.png)
- 安装iptables:
```shell
yum install iptables
```
- 安装iptables-services:
```shell
yum install iptables-services
```

### 使用

- 开启防火墙：
```shell
systemctl start iptables.service
```
![](../../../../_assets/5cb20a0fa109cd952cccc75a.png)
- 关闭防火墙：
```shell
systemctl stop iptables.service
```
- 查看防火墙状态：
```shell
systemctl status iptables.service
```
- 设置开机启动：
```shell
systemctl enable iptables.service
```
- 禁用开机启动：
```shell
systemctl disable iptables.service
```
- 查看filter表的几条链规则(INPUT链可以看出开放了哪些端口)：
```shell
iptables -L -n
```
![](../../../../_assets/5a3784e04d39b4806c544342.png)
- 查看NAT表的链规则：
```shell
iptables -t nat -L -n
```
![](../../../../_assets/40e17e181a703cccae92dfc0.png)
- 清除防火墙所有规则：
```shell
iptables -F
```
```shell
iptables -X
```
```shell
iptables -Z
```
- 给INPUT链添加规则（开放8080端口）：
```shell
iptables -I INPUT -p tcp --dport 8080 -j ACCEPT
```
![](../../../../_assets/a2d198133b1fb3cb2283e3be.png)
- 查找规则所在行号：
```shell
iptables -L INPUT --line-numbers -n
```
![](../../../../_assets/2db36c061f497fa22abc9b7d.png)
- 根据行号删除过滤规则（关闭8080端口）：
```shell
iptables -D INPUT 1
```
![](../../../../_assets/6651ba15142cc7f9b196247e.png)

## 公众号

![公众号图片](http://macro-oss.oss-cn-shenzhen.aliyuncs.com/mall/banner/qrcode_for_macrozheng_258.jpg)
