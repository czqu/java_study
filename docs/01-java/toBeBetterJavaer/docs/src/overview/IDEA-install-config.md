---
title: 如何安装Intellij IDEA，闭着眼也能看懂
shortTitle: 安装IDEA
category:
  - Java核心
tag:
  - Java概述
description: 本文将为您提供在macOS和Windows操作系统上安装Intellij IDEA的详细步骤。通过本教程，您将快速掌握如何在不同平台上安装和配置Intellij IDEA，为Java开发搭建高效的编程环境。
head:
  - - meta
    - name: keywords
      content: Java,Intellij IDEA, 安装教程, macOS, Windows, Java开发环境, 配置, 跨平台IDE
---


IntelliJ IDEA 简称 IDEA，是业界公认为最好的 Java 集成开发工具，尤其是在代码自动提示、代码重构、代码版本管理、单元测试、代码分析等方面有着亮眼的发挥。

IDEA 产于捷克，开发人员以严谨著称的东欧程序员为主，分为社区版和付费版两个版本。如果只是学习 Java SE 社区版就足够用了。想要更多功能的话，比如说 Spring initializr 功能，需要下载付费版。

回想起我最初学 Java 的时候，老师要求我们在记事本上敲代码，在命令行中编译和执行 Java 代码，搞得全班三分之二的同学都做好了放弃学习 Java 的打算。

鉴于此，我强烈推荐大家使用集成开发工具，比如说 IntelliJ IDEA 来学习。

为了照顾到刚学 Java 的零基础宝宝，我这里把 macOS 系统和 Windows 系统的安装方法都介绍一下，真手摸手教学。

### 01、Windows

#### 下载 IDEA

IntelliJ IDEA 的官方下载地址为：[https://www.jetbrains.com/idea/download](https://www.jetbrains.com/idea/download)

![jetbrains 下载 idea](../../../../../_assets/d4970f52862e7e6cbf31d2a4.webp)

UItimate 为付费版，主要针对的是企业级开发用户；Community 为免费版，主要针对的是个人用户。

功能上的差别如下图所示。

![IntelliJ IDEA 付费版和免费版](../../../../../_assets/83246a27e9327e0affb2f616.webp)

这里选择免费版为例，点击「Download」进行下载。稍等一分钟时间，大概 580M。

#### 安装 IDEA

双击运行 IDEA 安装程序，一步步傻瓜式的下一步就行了。

![](../../../../../_assets/aa8d5429b5bcae86131f9e56.webp)

![](../../../../../_assets/f5b5c2b528c59adffcbd376c.webp)

![](../../../../../_assets/58352547db91c5ca651a9a6a.webp)

为了方便启动 IDEA，可以勾选【64-bit launcher】复选框。为了关联 Java 源文件，可以勾选【.java】复选框。

![](../../../../../_assets/66f4fd40e49d669775fc17c7.webp)

点击【Install】后，需要静静地等待一会，大概一分钟的时间，趁机休息一下眼睛。

![](../../../../../_assets/df66a3f18712e6233965f991.webp)

安装完成后的界面如下图所示。

![](../../../../../_assets/c31253bb380516bcc9775402.webp)

#### 启动 IDEA

回到桌面，双击运行 IDEA 的快捷方式，启动 IDEA。

![](../../../../../_assets/31244148820f42bc905dfb12.webp)

假装阅读完条款后，勾选同意复选框，点击【Continue】

![](../../../../../_assets/d9756e01506566e0f85c6c86.webp)

如果想要帮助 IDEA 收集改进信息，可以点击【Send Usage Statistics】；否则点击【Don't send】。

![](../../../../../_assets/aa5beb4a3adc42fbb6ce82a3.webp)

到此，Intellij IDEA 的安装就完成了，很简单。

### 02、macOS

#### 下载 IDEA

1、打开 [https://www.jetbrains.com/idea/](https://www.jetbrains.com/idea/download/#section=mac)，点击 Download 按钮

![](../../../../../_assets/41b8ea3d20683eb98dfebf15.webp)

2、选择 Community 版本，旗舰版需要激活，我是通过 [技术派](https://github.com/itwanger/paicoding) 这个开源实战项目申请到的 License。（学生党也可以免费申请）

确定后点击 Download 下载

![](../../../../../_assets/e636fd2653db3195c322cb5a.webp)

如何查看 Mac 电脑是 Intel 还是 Apple Silicon 的 CPU？

在 Mac 上，单击菜单栏左上角的 Apple 图标，然后选择“关于本机”（About This Mac）选项。

- 如果在“芯片”部分中看到 Apple M1（或更高版本），则意味着使用的是带有 Apple Silicon CPU 的 Mac。
- 如果在“处理器”部分中看到英特尔处理器，则表示正在使用带有英特尔芯片的 Mac。

瞧，我之前的电脑就是英特尔芯片的（Intel）。

![](../../../../../_assets/ccc51b74e744260708755e6a.webp)

3、打开如下页面，IntelliJ IDEA 便会开始自动下载。若未开始自动下载，可以点击如下红框内的 direct link。

![](../../../../../_assets/b9f67060a242c5c50fff1a0f.webp)

中文页面如下所示：

![](../../../../../_assets/97a4638f6e3c83a316bb7f67.webp)

4、IntelliJ IDEA 下载完成，在下载文件夹内便会出现 ideaIC-2020.3.2.dmg 的文件（你应该是更新的版本）。

![](../../../../../_assets/5ddfed1b886ef46080ab186b.png)

#### 安装 IDEA

1、双击 ideaIC-2020.3.2.dmg 文件开始安装

![](../../../../../_assets/f53c1bbbd938eb334a545071.webp)

2、把 IntelliJ IDEA CE.app 拖入 Applications 文件夹

![](../../../../../_assets/a6ef39e3af5c1b4fc6df7edc.webp)

3、在 Applications 中可以找到 IntelliJ IDEA CE.app，说明安装完成

![](../../../../../_assets/a14c552c8d193f05443e8722.webp)

#### 打开 IDEA

首次打开 IntelliJ IDEA 后展现的第一个页面如下所示。至此，IntelliJ IDEA 下载、安装和打开就搞定了。

![](../../../../../_assets/8f6b47b5ab5e53b4cbc9e6ee.webp)

### 03、小结

本文详细地介绍了如何在 macOS 和 Windows 操作系统上安装 Intellij IDEA。你可以根据自己的操作系统选择不同的安装包，然后为自己搭建一个高效的编程环境。

---

GitHub 上标星 17000+ 的开源知识库《[二哥的 Java 进阶之路](https://github.com/itwanger/toBeBetterJavaer)》第一版 PDF 终于来了！包括 Java 基础语法、数组&字符串、OOP、集合框架、Java IO、异常处理、Java 新特性、网络编程、NIO、并发编程、JVM 等等，共计 32 万余字，500+张手绘图，可以说是通俗易懂、风趣幽默……详情戳：[太赞了，GitHub 上标星 17000+ 的 Java 教程](https://javabetter.cn/overview/)

微信搜 **沉默王二** 或扫描下方二维码关注二哥的原创公众号沉默王二，回复 **222** 即可免费领取。

![](../../../../../_assets/0e0080f4b0f360a52f80ce60.jpg)
