
<img src="../../_assets/45161f539ad7731084f74a55.webp" width="50%" syt height="50%" />

# Nacos: Dynamic  *Na*ming and *Co*nfiguration *S*ervice

[![Gitter](../../_assets/8a295569baf1682ef6e140cf.svg)](https://gitter.im/alibaba/nacos?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)   [![License](https://img.shields.io/badge/license-Apache%202-4EB1BA.svg)](https://www.apache.org/licenses/LICENSE-2.0.html)
[![CI](../../_assets/8c24cb3b790b469b4d6eafad.svg)](https://github.com/alibaba/nacos/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/alibaba/nacos/branch/develop/graph/badge.svg)](https://app.codecov.io/gh/alibaba/nacos/tree/develop)
[![](https://img.shields.io/badge/Nacos-Check%20Your%20Contribution-orange)](https://opensource.alibaba.com/contribution_leaderboard/details?projectValue=nacos)
[![Ask DeepWiki](../../_assets/b05b874976fb5adc1d366417.svg)](https://deepwiki.com/alibaba/nacos)

-------

## What does it do

Nacos (official site: [nacos.io](https://nacos.io)) is an easy-to-use platform designed for dynamic service discovery and configuration and service management. It helps you to build cloud native applications and microservices platform easily.

Service is a first-class citizen in Nacos. Nacos supports almost all type of services，for example，[Dubbo/gRPC service](https://nacos.io/docs/latest/ecology/use-nacos-with-dubbo/), [Spring Cloud RESTFul service](https://nacos.io/docs/latest/ecology/use-nacos-with-spring-cloud/) or [Kubernetes service](https://nacos.io/docs/latest/quickstart/quick-start-kubernetes/).

Nacos provides four major functions.

* **Service Discovery and Service Health Check** 
    
    Nacos makes it simple for services to register themselves and to discover other services via a DNS or HTTP interface. Nacos also provides real-time health checks of services to prevent sending requests to unhealthy hosts or service instances.

* **Dynamic Configuration Management**
  
    Dynamic Configuration Service allows you to manage configurations of all services in a centralized and dynamic manner across all environments. Nacos eliminates the need to redeploy applications and services when configurations are updated, which makes configuration changes more efficient and agile.

* **Dynamic DNS Service**
    
    Nacos supports weighted routing, making it easier for you to implement mid-tier load balancing, flexible routing policies, flow control, and simple DNS resolution services in the production environment within your data center. It helps you to implement DNS-based service discovery easily and prevent applications from coupling to vendor-specific service discovery APIs.

* **Service and MetaData Management**
	
    Nacos provides an easy-to-use service dashboard to help you manage your services metadata, configuration, kubernetes DNS, service health and metrics statistics.


The web console is available in the following languages: `中文`, `English`, `Русский`(only new UI)
 

## Quick Start
It is super easy to get started with your first project.

### Deploying Nacos on cloud

You can deploy Nacos on cloud, which is the easiest and most convenient way to start Nacos. 

Use the following [Nacos deployment guide](https://cn.aliyun.com/product/aliware/mse?spm=nacos-website.topbar.0.0.0) to see more information and deploy a stable and out-of-the-box Nacos server.


### Start by the provided startup package

#### Step 1: Download the binary package 

You can download the package from the [latest stable release](https://github.com/alibaba/nacos/releases).  

Take release `nacos-server-1.0.0.zip` for example:
```sh
unzip nacos-server-1.0.0.zip
cd nacos/bin 
``` 

#### Step 2: Start Server

On the **Linux/Unix/Mac** platform, run the following command to start server with standalone mode: 
```sh
sh startup.sh -m standalone
```

On the **Windows** platform, run the following command to start server with standalone mode.  Alternatively, you can also double-click the `startup.cmd` to run NacosServer.
```
startup.cmd -m standalone
```

For more details, see [quick-start.](https://nacos.io/docs/latest/quickstart/quick-start/)

## Quick start for other open-source projects:
* [Quick start with Nacos command and console](https://nacos.io/docs/latest/quickstart/quick-start/)

* [Quick start with dubbo](https://nacos.io/docs/latest/ecology/use-nacos-with-dubbo/)

* [Quick start with spring cloud](https://nacos.io/docs/latest/ecology/use-nacos-with-spring-cloud/)

* [Quick start with kubernetes](https://nacos.io/docs/latest/quickstart/quick-start-kubernetes/)


## Documentation

You can view the full documentation from the [Nacos website](https://nacos.io/docs/latest/overview/).

You can also read this online eBook from the [NACOS ARCHITECTURE & PRINCIPLES](https://nacos.io/docs/ebook/kbyo6n/).

All the latest and long-term notice can also be found here from [GitHub notice issue](https://github.com/alibaba/nacos/labels/notice).

## Contributing

Contributors are welcomed to join Nacos project. Please check [CONTRIBUTING](./CONTRIBUTING.md) about how to contribute to this project.

### How can I contribute?

* Take a look at issues with tags marked [`good first issue`](https://github.com/alibaba/nacos/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22) or [`contribution welcome`](https://github.com/alibaba/nacos/issues?q=is%3Aopen+is%3Aissue+label%3A%22contribution+welcome%22).
* Answer questions on [issues](https://github.com/alibaba/nacos/issues).
* Fix bugs reported on [issues](https://github.com/alibaba/nacos/issues), and send us a pull request.
* Review the existing [pull request](https://github.com/alibaba/nacos/pulls).
* Improve the [website](https://github.com/nacos-group/nacos-group.github.io), typically we need
  * blog post
  * translation on documentation
  * use cases around the integration of Nacos in enterprise systems.

## Other Related Project Repositories

* [nacos-spring-project](https://github.com/nacos-group/nacos-spring-project) provides the integration functionality for Spring.
* [nacos-group](https://github.com/nacos-group) is the repository that hosts the eco tools for Nacos, such as SDK, synchronization tool, etc.
* [spring-cloud-alibaba](https://github.com/spring-cloud-incubator/spring-cloud-alibaba) provides the one-stop solution for application development over Alibaba middleware which includes Nacos.

## Contact

* [Gitter](https://gitter.im/alibaba/nacos): Nacos's IM tool for community messaging, collaboration and discovery.
* [Twitter](https://x.com/Nacos_io): Follow along for latest nacos news on Twitter.
* [Weibo](https://weibo.com/u/6574374908): Follow along for latest nacos news on Weibo (Twitter of China version).
* [Nacos Segmentfault](https://segmentfault.com/t/nacos): Get latest notice and prompt help from Segmentfault.
* Email Group:
     * users-nacos@googlegroups.com: Nacos usage general discussion.
     * dev-nacos@googlegroups.com: Nacos developer discussion (APIs, feature design, etc).
     * commits-nacos@googlegroups.com: Commits notice, very high frequency.
* Join us from DingDing(Group 1: 21708933(full), Group 2: 30438813(full), Group 3: 31222241(full), Group 4: 12810027056). 

### DingDing Group QR Code

![](../../_assets/05055f30609538c004cf70dc.webp)

### DingDing MCP Group QR Code

![](../../_assets/54d6ba24d7379306d399ea68.webp)

### WeChat Group QR Code

![](../../_assets/585c416328fffb577b856333.webp)

## Enterprise Service
If you need Nacos enterprise service support, or purchase cloud product services, you can join the discussion by scanning the following DingTalk group. It can also be directly activated and used through the microservice engine (MSE) provided by Alibaba Cloud.
https://cn.aliyun.com/product/aliware/mse?spm=nacos-website.topbar.0.0.0

<img src="../../_assets/8dcc1fe3fe9591095ece91b2.png" width="500">


## Download

- [Nacos Official Website](https://nacos.io/download/nacos-server)
- [GitHub Release](https://github.com/alibaba/nacos/releases)
  
## Who is using

These are only part of the companies using Nacos, for reference only. If you are using Nacos, please [add your company here](https://github.com/alibaba/nacos/issues/273) to tell us your scenario to make Nacos better.

<table>
  <tr>
    <td><img src="../../_assets/112515c766d85229db0f5f09.png"  alt="Alibaba Group" width="180" height="120"></td>
    <td><img src="../../_assets/d10363e3231737035d49f8a7.png"  alt="虎牙直播" width="180" height="120"></td>
    <td><img src="../../_assets/24be2a6d6747c9b8ee2d602d.png"  alt="ICBC" width="180" height="120"></td>
    <td><img src="../../_assets/0271d07c60a3a3b3301af4a2.webp"  alt="爱奇艺" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/94d45ba7435705b32a0e7bca.png"  alt="平安科技" width="180" height="120"></td>
    <td><img src="../../_assets/d0e273908cac028e1f705ff1.png"  alt="华夏信财" width="180" height="120"></td>
    <td><img src="https://www.urwork.cn/public/images/ui/logo.png"  alt="优客工场" width="180" height="120"></td>
    <td><img src="../../_assets/5888e5ec11d913ee53c9a934.png"  alt="贝壳找房" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/3b0f1f70347fa214ba4a6946.png"  alt="瑞安农村商业银行" width="180" height="120"></td>
    <td><img src="../../_assets/4e0c9ba7d63b007a9de213d2.png"  alt="司法大数据" width="180" height="120"></td>
    <td><img src="https://www.souyidai.com/www-style/images/logo.gif"  alt="搜易贷" width="180" height="120"></td>
    <td><img src="../../_assets/8ac40be5bc9da63415064336.png"  alt="平行云" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/55d0d658b62782ed96a85abf.webp"  alt="甘肃紫光" width="180" height="120"></td>
    <td><img src="http://www.seaskylight.com/cn/uploadfiles/image/logo.png"  alt="海云天" width="180" height="120"></td>
    <td><img src="../../_assets/db340e4ce043dcf3cb3dac1e.png"  alt="Acmedcare+" width="180" height="120"></td>
    <td><img src="https://14605854.s21i.faiusr.com/4/ABUIABAEGAAg4OvkzwUo8b-qlwUwxQ449gM!300x300.png"  alt="北京天合互联信息有限公司" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="http://www.mwclg.com/static-resource/front/images/home/img_logo_nav.png"  alt="上海密尔克卫化工" width="180" height="120"></td>
    <td><img src="https://www.synwe.com/logo-full.png"  alt="大连新唯" width="180" height="120"></td>
    <td><img src="../../_assets/2a84b297fa24373c54cfefd6.png"  alt="立思辰" width="180" height="120"></td>
    <td><img src="../../_assets/dbd9ec073606225e0695a5d8.png"  alt="东家" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="http://www.sh-guiyao.com/images/logo.jpg"  alt="上海克垚" width="180" height="120"></td>
    <td><img src="http://www.lckjep.com:80//theme/img/logoTop.png"  alt="联采科技" width="180" height="120"></td>
    <td><img src="../../_assets/158120898fb377333383b371.webp"  alt="南京28研究所" width="180" height="120"></td>
    <td><img src="../../_assets/2b909a5f0c04969fab1859fc.webp"  alt="凤凰网-汽车" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/521a24a2cf317963f70c4c7a.webp"  alt="中化信息" width="180" height="120"></td>
    <td><img src="../../_assets/b075e10c05d28f8971dc63f1.png"  alt="一点车" width="180" height="120"></td>
    <td><img src="../../_assets/c5cbbaa2ff3b6c62c1d5439e.png"  alt="明传无线" width="180" height="120"></td>
    <td><img src="../../_assets/aae99b45a22dcf41932c8796.png"  alt="妙优车" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/70951bb7f4c56332d634584f.png"  alt="蜂巢" width="180" height="120"></td>
    <td><img src="../../_assets/d76791d075d1f13252dbe354.png"  alt="华存数据" width="180" height="120"></td>
    <td><img src="../../_assets/4e0c9b4b44cbdb9792f5c968.png"  alt="数云" width="180" height="120"></td>
    <td><img src="../../_assets/a882827444a272cd790ca4a3.webp"  alt="广通软件" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/5d7bc386d1d3ce453d8c0fa9.png"  alt="菜菜" width="180" height="120"></td>
    <td><img src="../../_assets/7abf41caa65e37afded956c5.png"  alt="科蓝公司" width="180" height="120"></td>
    <td><img src="../../_assets/473c98a660f0f8eff249b2fb.png"  alt="浩鲸" width="180" height="120"></td>
    <td><img src="../../_assets/7a16c74dfe25401a3199a316.png"  alt="未名天日语" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/584f8180a1769f3cac5e0037.webp"  alt="金联创" width="180" height="120"></td>
    <td><img src="../../_assets/427c630c51f1b294184d8a0e.png"  alt="同窗链" width="180" height="120"></td>
    <td><img src="../../_assets/abd793a091e3334c0d139053.webp"  alt="顺能" width="180" height="120"></td>
    <td><img src="../../_assets/3153b5e17e109a0478b62691.png"  alt="百世快递" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/6b5e6deb24cfcc662b18b138.webp"  alt="汽车之家" width="180" height="120"></td>
    <td><img src="../../_assets/e4d26b40b79b468503bf80a4.webp"  alt="鲸打卡" width="180" height="120"></td>
    <td><img src="../../_assets/168dd08704f423ad299dadab.webp"  alt="时代光华" width="180" height="120"></td>
    <td><img src="../../_assets/5c3dc743bba3aa8e6dcb799d.webp"  alt="康美" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/1767fe24b63455183bc92b66.webp"  alt="环球易购" width="180" height="120"></td>
    <td><img src="../../_assets/a7f56408d88da702d2ebde9c.webp"  alt="Nepxion" width="180" height="120"></td>
    <td><img src="../../_assets/6485e2805d40cbf2ae4247ca.png"  alt="chigua" width="180" height="120"></td>
    <td><img src="../../_assets/79caa153baa90186829e7fcb.webp"  alt="宅无限" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/f4d4f083c8b5d8389d97ed7a.webp"  alt="天阙" width="180" height="120"></td>
    <td><img src="../../_assets/95f8736fde1c56c709056c40.webp"  alt="联合永道" width="180" height="120"></td>
    <td><img src="../../_assets/a6341321299d4203f761c537.webp"  alt="明源云" width="180" height="120"></td>
    <td><img src="https://www.daocloud.io/static/Logo-Light.png"  alt="DaoCloud" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/a15864749f71e25f2a62fed3.webp"  alt="美菜" width="180" height="120"></td>
    <td><img src="../../_assets/e993a63cdbc7b5823fd490eb.gif"  alt="松格科技" width="180" height="120"></td>
    <td><img src="../../_assets/153fd040ef32823905c2f781.webp"  alt="集萃智能" width="180" height="120"></td>
    <td><img src="../../_assets/37260041f99350baedd45b87.webp"  alt="吾享" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/da6aeeb71d11897658c1d697.webp"  alt="拓深科技" width="180" height="120"></td>
    <td><img src="https://www.sunline.cn/u_file/fileUpload/2021-06/25/2021062586431.png"  alt="长亮科技" width="180" height="120"></td>
    <td><img src="http://pmt2f499f.pic44.websiteonline.cn/upload/wv0c.png"  alt="深圳易停车库" width="180" height="120"></td>
    <td><img src="http://www.dragonwake.cn/static/css/default/img/logo.png"  alt="武汉日创科技" width="180" height="120"></td>
  </tr>
  <tr>
    <td><img src="../../_assets/8706cee76910ccb58cca91ef.png"  alt="易管智能" width="180" height="120"></td>
    <td><img src="https://www.yunzhangfang.com/assets/img/logo.4096cf52.png"  alt="云帐房" width="180" height="120"></td>
    <td><img src="../../_assets/59301bf9783fb18965ab481c.svg"  alt="三诺生物" width="180" height="120"></td>
    <td></td>
  </tr>
  <tr>
    <td>郑州山水</td>
    <td>知氏教育</td>
    <td></td>
    <td></td>
  </tr>
</table>
