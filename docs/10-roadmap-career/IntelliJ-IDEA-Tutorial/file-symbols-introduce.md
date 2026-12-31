# 常见文件类型的图标介绍

## Java 类相关图标介绍 

![Java 类相关图标介绍](../../_assets/9a0e3bee6b5892cf7e7f6f98.webp)

> * 官网地址：<http://www.jetbrains.com/idea/webhelp/symbols.html>
> * 对于各个图标，上图的 `Description` 写得非常详细，但是有几个还是需要进行特别的说明下。
>
>> * ![](../../_assets/20c107f3c13794046b55e292.gif) `Source root`，你可以理解为源目录，源码的作用就是用来专门放 Java 类文件，相对于编译出来的 class 文件而言，它就是源。我们一般默认名字叫 `src` 的目录就是源目录，但是其实并不是这样的，在 IntelliJ IDEA 中，即使叫 `srcs` 也是可以设置为 `Source root`，所以源目录跟目录命名是没有关系的，而是在于 IntelliJ IDEA 支持对任意目录进行设置为 `Source root`，具体设置在会后面章节进行详解。 `Source root` 的作用是标记该目录下的文件是可编译的。
>> * ![](../../_assets/d55314f62229ce374e1c9257.png) `Java class located out of the source root`，由于上一条我们知道 `Source root` 目录是用来告诉 IntelliJ IDEA 这是编译目录，而假如你 Java 类文件没有放在该目录或是该目录的子包下，那该 Java 类则无法编译，就会被表示成这个图标。

## 各类文件类型图标介绍

![各类文件类型图标介绍](../../_assets/e2a5f13f7fc2f814672827c7.webp)

> * 官网地址：<http://www.jetbrains.com/idea/webhelp/file-types-recognized-by-intellij-idea.html>
> * 对于各个图标，上图的介绍得非常清楚，我这边只做一个类型文件的补充。
>
>> * JavaScript 两种图标介绍![](../../_assets/35232bf7cdc14c6f8ffa08f8.png) 
>> * 如上图所示，对于压缩过的 JavaScript 文件，图标会有 `010`图案。

