学习不走弯路，[关注公众号](#公众号) 回复「学习路线」，获取mall项目专属学习路线！

# IDEA中的Git操作，看这一篇就够了！

> 大家在使用Git时，都会选择一种Git客户端，在IDEA中内置了这种客户端，可以让你不需要使用Git命令就可以方便地进行操作，本文将讲述IDEA中的一些常用Git操作。

## 环境准备

- 使用前需要安装一个远程的Git仓库和本地的Git客户端，具体参考：[10分钟搭建自己的Git仓库](https://mp.weixin.qq.com/s/6GyYlR9lpVcjgYmHMYLi0w)。
- 由于IDEA中的Git插件需要依赖本地Git客户端，所以需要进行如下配置：

![](../../../../_assets/faae033cb9e11ce25ecc6f48.png)

## 操作流程

> 我们这里使用mall-tiny项目的源代码来演示，尽可能还原一个正式的操作流程。

### 在Gitlab中创建一个项目并添加README文件

![](../../../../_assets/a12cac20fd537ab656040e1b.png)

### clone项目到本地

- 打开从Git检出项目的界面：  

![](../../../../_assets/1d51bfa0ce6046114f80aa46.png)
- 输入Git地址进行检出：

![](../../../../_assets/6389eef929a59f187af2a222.png)
- 暂时不生成IDEA项目，因为项目还没初始化：

![](../../../../_assets/143f865453f97ff2d8a1b7e3.png)

### 初始化项目并提交代码

- 将mall-tiny的代码复制到该目录中：

![](../../../../_assets/a40521bcc009f127e67c888f.png)
- 这里我们需要一个.gitignore文件来防止一些IDEA自动生成的代码被提交到Git仓库去：

```
# Maven #
target/

# IDEA #
.idea/
*.iml

# Eclipse #
.settings/
.classpath
.project
```
- 使用IDEA打开项目：

![](../../../../_assets/41269dfd2edcfcbed4dac70f.png)
- 右键项目打开菜单，将所有文件添加到暂存区中：

![](../../../../_assets/9541f0bf2b9e42d16e19e0b7.png)
- 添加注释并提交代码：

![](../../../../_assets/2f836002ca87c4f9ac5b3909.png)

### 将代码推送到远程仓库

- 点击push按钮推送代码：

![](../../../../_assets/7340fc6d600189d2c27f4e76.png)
- 确认推送内容：

![](../../../../_assets/6688ee26e3eac87920b514c3.png)
- 查看远程仓库发现已经提交完成：

![](../../../../_assets/79ff6ce662e4712167964969.png)

### 从远程仓库拉取代码

- 在远程仓库添加一个README-TEST.md文件：

![](../../../../_assets/5d24d21906c3efc59033ea67.png)
- 从远程仓库拉取代码：

![](../../../../_assets/9b8322c7ae5945ac8a90d420.png)
- 确认拉取分支信息：

![](../../../../_assets/29940fd05fddaa0023bd7fb3.png)

### 从本地创建分支并推送到远程
- 在本地创建dev分支，点击右下角的Git:master按钮：

![](../../../../_assets/5b4cd1800144859e6ac2ee57.png)
- 使用push将本地dev分支推送到远程：

![](../../../../_assets/7340fc6d600189d2c27f4e76.png)
- 确认推送内容：

![](../../../../_assets/826b8de38b6a6528338f3521.png)
- 查看远程仓库发现已经创建了dev分支：

![](../../../../_assets/20a044b9193cc188b23c3864.png)


### 分支切换
- 从dev分支切换回master分支： 
 
![](../../../../_assets/8256ad60fd33212c4f3052f2.png)

### Git文件冲突问题解决

- 修改远程仓库代码：

![](../../../../_assets/9d84bbe2ceac09d88aa38712.png)
- 修改本地仓库代码：

![](../../../../_assets/23936334364e5504b818fe88.png)
- 提交本地仓库代码并拉取，发现代码产生冲突，点击Merge进行合并：

![](../../../../_assets/efd847269192f208b8ea3b85.png)
- 点击箭头将左右两侧代码合并到中间区域：

![](../../../../_assets/088555f6b676c6857d27e29f.png)
- 冲突合并完成后，点击Apply生效：

![](../../../../_assets/bfae1260b36ead2f0ce81512.png)
- 提交代码并推送到远程。

### 从dev分支合并代码到master

- 在远程仓库修改dev分支代码：

![](../../../../_assets/759ee4121c46a41de199f5d0.png)
- 在本地仓库拉取代码，选择从dev分支拉取并进行合并：

![](../../../../_assets/4d0c9e923d6860085834db01.png)
- 发现产生冲突，解决后提交并推送到远程仓库即可。

![](../../../../_assets/c419093f44e7ae7f1a74d3af.png)

### 查看Git仓库提交历史记录

![](../../../../_assets/43bac6dbcc62d32c1a69983d.png)

## 公众号

![公众号图片](http://macro-oss.oss-cn-shenzhen.aliyuncs.com/mall/banner/qrcode_for_macrozheng_258.jpg)


