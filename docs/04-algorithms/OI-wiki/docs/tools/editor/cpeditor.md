author: zarttic, xk2013

## 简介

[CP Editor](https://github.com/cpeditor/cpeditor) 专为算法竞赛设计，不像其它 IDE 主要是为了开发设计的．它可以帮助你自动化编译、运行、测试，从而让你专注于算法设计．它甚至可以从各种算法竞赛网站上获取样例，将代码提交到 [Codeforces](https://codeforces.com/) 上！

## 下载与安装

参见 [安装 | CP Editor](https://cpeditor.org/zh/docs/installation/)．

## 基础配置

> CP Editor 内部没有集成编译器，需要自己安装配置编译器，如有需要请参考本站关于编译器安装相关的文章[^compiler]，当然，如果你在下载时选择了带有 `with-gcc-<GCC 版本号>-llvm-<LLVM 版本号>` 后缀的安装包，你就可以使用 CP Editor 自带的编译器，路径在 `{安装目录}/mingw64/bin/`．

-   设置默认语言

    编辑器默认的语言为 `C++`．

    ![cp-setting-lang-1](../../../../../_assets/a352b3d8b0c02b7abb92b65f.webp)

    ![cp-setting-lang-2](../../../../../_assets/e4a776828fede711fb2bfaf1.png)

-   设置 `C++` 命令

    需要根据编译器设置必要的编译命令．

    ![cp-setting-lang-3](../../../../../_assets/60325bd472b71d44b4875df4.webp)

-   设置模板

    新建文件时用于自动初始化的模板．注意，CP Editor 需要用 `xxx.cpp` 文件作为模板．

    ![cp-setting-lang-4](../../../../../_assets/8a73d86d93fca675b70fb0af.webp)

> 完成了以上的基本操作你就可以使用最基本的功能了．

## 基本功能

-   快捷键

    |                      命令                     |      操作      |
    | :-------------------------------------------: | :------------: |
    | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> |     编译．     |
    | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> |  编译并运行．  |
    |          <kbd>Ctrl</kbd>+<kbd>R</kbd>         |     运行．     |
    |  <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>D</kbd>  | 在终端中运行． |
    |          <kbd>Ctrl</kbd>+<kbd>K</kbd>         | 终止所有进程． |
    | <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd> |  格式化代码．  |

    具体可以查阅 [官方文档](https://cpeditor.org/zh/docs/preferences/key-bindings/)．

-   样例测试

    可以把题面的样例复制下来，由 CP Editor 自动评测，而且还可以设置时间限制！

    ![cp-setting-limits](../../../../../_assets/b2c1572d1a9f85e30c3a12a1.webp)

    ![cp-judge-1](../../../../../_assets/ba70a5d814dfbda9a3687405.png)

    ![cp-judge-2](../../../../../_assets/819492b2f3b6f72428b28459.webp)

    ![cp-judge-3](../../../../../_assets/d30002ea05b0d5c088983565.webp)

    ![cp-judge-4](../../../../../_assets/ac3c4656ee60e024f60d0be2.webp)

## 参考资料

[^compiler]: [编译器 - OI Wiki](../compiler.md)
