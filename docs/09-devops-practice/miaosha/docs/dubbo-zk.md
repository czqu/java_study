### dubbo + zk  使用与进阶  

    有问题或者宝贵意见联系我的QQ,非常希望你的加入！
    
>目标 （希望大家仔细研究dubbo文档 源码分析正在更新中打算实现自己的rpc框架 请看dubbo-die ）

  http://dubbo.apache.org/zh-cn/docs/user/references/xml/dubbo-method.html dubbo文档地址
  
  mapper 文件记得 在pom里面配置否则无法访问除了resources的mapper文件
  
  ![配置图解](../../../_assets/a9b043dd836226332dd7d531.webp)


**1.如何利用dubbo 进行服务降级 ？**

一些服务降级措施，当服务提供端某一个非关键的服务出错时候，dubbo可以对消费端的调用进行降级，这样服务消费端就避免了在去调用出错的服务提供端，而是使用自定义的返回值直接在在本地返回

**2.springboot + dubbo 配置 ？**

  ![像注册中心写入动态覆盖配置规则](../../../_assets/a86febe9bb5e12af3b9a708f.webp)

  可以通过服务降级功能临时屏蔽某个出错的非关键服务，并定义降级后的返回策略
  
  ![像注册中心写入动态覆盖配置规则](../../../_assets/a3669b6e98ee8a2eaa72f028.webp)

**3.使用方式 ？**

  在dubbo的页面 可以手动 更改自己想要的效果，也可以更改返回值！点击overrides 更改
  
  ![使用](../../../_assets/4a83a3b4a7fd484ec6af1591.png)

**4.解析**

  MockClusterInvoker 
  
  正常
  
  ![使用](../../../_assets/b9a384764ad879d70cebdf06.webp)
  
  force
  
  ![使用](../../../_assets/76c405ac5f7156163fb8e165.png)
  
  fail
  
  ![使用](../../../_assets/4f0caee5d47169c3f588a13d.webp)
  
  impl
  
  ![使用](../../../_assets/20be4e718369d126d43955c9.webp)


**5.参数含义**

   ![使用](../../../_assets/90b84946b762e7ee001efa13.webp)
   
------------------------------------------------------------------------------------------------------

**6.自定义服务降级**

   ![使用](../../../_assets/be12b10801f50bf9a5f7f9c0.webp)

**7.自定义服务降级---类 必须为service加上mock**

   ![使用](../../../_assets/b0cac6cf879413f30a44e63a.webp)
