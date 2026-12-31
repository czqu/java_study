<!--
    Licensed to the Apache Software Foundation (ASF) under one or more
    contributor license agreements.  See the NOTICE file distributed with
    this work for additional information regarding copyright ownership.
    The ASF licenses this file to You under the Apache License, Version 2.0
    (the "License"); you may not use this file except in compliance with
    the License.  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0
    
    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
-->
<div style="align: center">
<img src="../../_assets/68f5e816610f4ff83d9b181f.webp"  height="100" width="426"/>
</div>

# Apache Seata (incubating): Simple Extensible Autonomous Transaction Architecture

[![build](../../_assets/052bc9eaea1744e860f382f6.svg)](https://github.com/apache/incubator-seata/actions/workflows/build.yml)
[![codecov](https://codecov.io/gh/apache/incubator-seata/graph/badge.svg?token=tbmHt2ZfxO)](https://codecov.io/gh/apache/incubator-seata)
[![license](https://img.shields.io/github/license/apache/incubator-seata.svg)](https://www.apache.org/licenses/LICENSE-2.0.html)
[![maven](https://img.shields.io/maven-central/v/org.apache.seata/seata-all?versionSuffix=2.5.0)](https://central.sonatype.com/search?q=org.apache.seata%3Aseata-all)

## What is Apache Seata (incubating)?

A **distributed transaction solution** with high performance and ease of use for **microservices** architecture.
### Distributed Transaction Problem in Microservices

Let's imagine a traditional monolithic application. Its business is built up with 3 modules. They use a single local data source.

Naturally, data consistency will be guaranteed by the local transaction.

![Monolithic App](../../_assets/72253ded911784b370b18a1f.webp) 

Things have changed in a microservices architecture. The 3 modules mentioned above are designed to be 3 services on top of 3 different data sources ([Pattern: Database per service](http://microservices.io/patterns/data/database-per-service.html)). Data consistency within every single service is naturally guaranteed by the local transaction. 

**But how about the whole business logic scope?**

![Microservices Problem](../../_assets/13a43dc7615107e7f753eb6b.webp) 

## Architecture

Apache Seata offers a robust solution to the distributed transaction challenges in microservices.

![Seata solution](../../_assets/0bca661dc84b3e962f7a2c74.webp)

### Core Concepts

A **Distributed Transaction** is a **Global Transaction** composed of a batch of **Branch Transactions**, where a **Branch Transaction** is typically a **Local Transaction**.

![Global & Branch](../../_assets/83f2bbb2656f79b49a77335a.webp) 

### Roles

There are three main roles in the Apache Seata Framework: 

- **Transaction Coordinator(TC):** Maintain status of global and branch transactions, drive the global commit or rollback.
- **Transaction Manager(TM):** Define the scope of global transaction: begin a global transaction, commit or rollback a global transaction.
- **Resource Manager(RM):** Manage resources that branch transactions working on, talk to TC for registering branch transactions and reporting status of branch transactions, and drive the branch transaction commit or rollback.

![Model](../../_assets/3cb3844797e84cc91757b2f7.png) 

### Transaction Lifecycle

A typical lifecycle of an Apache Seata managed distributed transaction:

1. TM asks TC to begin a new global transaction. TC generates an XID representing the global transaction.
2. XID is propagated through microservices' invoke chain.
3. RM registers local transaction as a branch of the corresponding global transaction of XID to TC. 
4. TM asks TC for committing or rollbacking the corresponding global transaction of XID.
5. TC drives all branch transactions under the corresponding global transaction of XID to finish branch committing or rollbacking.

![Typical Process](../../_assets/a03a4bdf4cc6b26549a15d4c.webp) 

For more details about principle and design, please go to [Apache Seata wiki page](https://github.com/apache/incubator-seata/wiki). 

### History

##### Alibaba

- **TXC**: Taobao Transaction Constructor. Alibaba middleware team started this project since 2014 to meet the distributed transaction problems caused by application architecture change from monolithic to microservices.
- **GTS**: Global Transaction Service. TXC as an Aliyun middleware product with new name GTS was published since 2016.
- **Fescar**: we started the open source project Fescar based on TXC/GTS since 2019 to work closely with the community in the future.


##### Ant Financial

- **XTS**: Extended Transaction Service. Ant Financial middleware team developed the distributed transaction middleware since 2007, which is widely used in Ant Financial and solves the problems of data consistency across databases and services.

- **DTX**: Distributed Transaction Extended. Since 2013, XTS has been published on the Ant Financial Cloud, with the name of DTX .


##### Seata Community

- **Seata**: Simple Extensible Autonomous Transaction Architecture. Ant Financial joins Fescar, which make it to be a more neutral and open community for distributed transaction, and Fescar be renamed to Seata.
- **Apache Seata**: In October 2023, Seata entered the Apache Incubator.



## Maven dependency

Depending on the scenario, choose one of the two dependencies: `org.apache.seata:seata-all` or `org.apache.seata:seata-spring-boot-starter`.
```xml
<properties>
  <seata.version>2.5.0</seata.version>
</properties>

<dependencies>
<!--dependencies for non-SpringBoot application framework-->
  <dependency>
    <groupId>org.apache.seata</groupId>
    <artifactId>seata-all</artifactId>
    <version>${seata.version}</version>
  </dependency>

<!--If your project base on `Spring Boot`, you can directly use the following dependencies-->
<!--Notice: `seata-spring-boot-starter` has already included `seata-all` dependency-->
  <dependency>
    <groupId>org.apache.seata</groupId>
    <artifactId>seata-spring-boot-starter</artifactId>
    <version>${seata.version}</version>
  </dependency>
</dependencies>
```

## Quick Start

[Quick Start](https://seata.apache.org/zh-cn/docs/ops/deploy-guide-beginner)

## Documentation


You can view the full documentation from Apache Seata Official Website: [Apache Seata Website page](https://seata.apache.org/zh-cn/docs/overview/what-is-seata).

## Reporting bugs

Please follow the [template](./.github/ISSUE_TEMPLATE/BUG_REPORT.yml) for reporting any issues.

## Security

Please do not use our public issue tracker but refer to our [security policy](./SECURITY.md)

## Contributing

Contributors are welcomed to join the Apache Seata project. Please check [CONTRIBUTING](./CONTRIBUTING.md) and [CONTRIBUTING-CN](./CONTRIBUTING_CN.md) about how to contribute to this project.


## Contact

* Mailing list: 
  * dev@seata.apache.org , for dev/user discussion. [subscribe](mailto:dev-subscribe@seata.apache.org), [unsubscribe](mailto:dev-unsubscribe@seata.apache.org), [archive](https://lists.apache.org/list.html?dev@seata.apache.org)
* Online chat: 

|                                                       Dingtalk group                                                        |                                                   Wechat official account                                                    |                                                       QQ group                                                        |                                                  Wechat assistant                                                   |
|:---------------------------------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------------------------:|
| <img src="../../_assets/68aaa992c3893d0cb56e0063.webp"  width="150" /> | <img src="../../_assets/fe97bd17d5d3aec74730cf02.webp"  width="150" /> | <img src="../../_assets/a3d1ec8a4e717acdc5f36250.webp"  width="150" /> | <img src="../../_assets/948beabb715af8239d10bd59.webp"  width="150" /> |

## Apache Seata ecosystem

* [Apache Seata Website](https://github.com/apache/incubator-seata.github.io) - Apache Seata official website
* [Apache Seata GoLang](https://github.com/apache/incubator-seata-go) - Apache Seata GoLang client
* [Apache Seata Samples](https://github.com/apache/incubator-seata-samples) - Samples for Apache Seata Java
* [Apache Seata GoLang Samples](https://github.com/apache/incubator-seata-go-samples) - Samples for Apache Seata GoLang
* [Apache Seata K8s](https://github.com/apache/incubator-seata-k8s) - Apache Seata integration with Kubernetes
* [Apache Seata CLI](https://github.com/apache/incubator-seata-ctl) - CLI tool for Apache Seata operations

## Contributors

This project exists thanks to all the people who contribute. [[Contributors](https://github.com/apache/incubator-seata/graphs/contributors)].

## License

Apache Seata is under the Apache 2.0 license. See the [LICENSE](./LICENSE) file for details.

## Who is using

These are only part of the companies using Apache Seata, for reference only. If you are using Apache Seata, please [add your company 
here](https://github.com/apache/incubator-seata/issues/1246) to tell us your scenario to make Apache Seata better.

<div style='vertical-align: middle'>
    <img alt='Alibaba Group' height='40'  src='../../_assets/6bb010dc3f3acb4ea22d0ccb.webp'  /img>
    <img alt='蚂蚁金服' height='40'  src='../../_assets/d43a23dc7f8dc0bd0ba3cf12.webp'  /img>
    <img alt='阿里云' height='40'  src='../../_assets/ee8733ee73d9671b57d607f1.png'  /img>
    <img alt='中航信' height='40'  src='../../_assets/55e399aa7148bb9c0144e3ff.webp'  /img>
    <img alt='联通(浙江)' height='40'  src='../../_assets/02e3b208590a59422e8539c0.png'  /img>
    <img alt='中国铁塔' height='40'  src='../../_assets/1a7567e849e00ec8a5722d11.webp'  /img>
    <img alt='滴滴' height='40'  src='../../_assets/cd6f0d2ef0869be5ae1a38fa.webp'  /img>
    <img alt='中国邮政' height='40'  src='../../_assets/1063032693f519e660632e59.webp'  /img>
    <img alt='58集团' height='40'  src='../../_assets/5d641db61bce5e9f744d4a94.webp'  /img>
    <img alt='南航' height='40'  src='../../_assets/f0f37669c853eb2ad500c3a0.png'  /img>
    <img alt='TCL' height='40'  src='../../_assets/c608e912e2b6cd5320e2776e.png'  /img>
    <img alt='韵达快递' height='40'  src='../../_assets/08c096285c041fdfc9bfa804.webp'  /img>
    <img alt='科大讯飞' height='40'  src='../../_assets/91f87844abfa5a87d07aaa08.png'  /img>
    <img alt='奇虎360' height='40'  src='../../_assets/cb49ca8c63b3fdf78ba63209.webp' /img>
    <img alt='收钱吧' height='40' src='../../_assets/ecb7ec512a03cc29a41d1425.webp' /img>
    <img alt='太极计算机' height='40'  src='../../_assets/2dd1b1bd4d7f27d5b33cc843.png'  /img>
    <img alt='美的集团' height='40' src='../../_assets/af5c5f12823ac9ab8461842f.webp'  /img>    
    <img alt='中国网安' height='40' src='../../_assets/f3e1e1ce15bb9d6de5d35d1c.webp' /img>
    <img alt='政采云' height='40'  src='../../_assets/b59b1069ad4ba44f93549605.webp'  /img>
    <img alt='浙江公安厅' height='40'  src='../../_assets/0f13214f4145c692b29ed6a7.webp'  /img>
    <img alt='特步' height='40'  src='../../_assets/37148e20135c371db38fac12.webp'  /img>
    <img alt='中通快递' height='40'  src='../../_assets/34b5f6fe7cdf9727eddc3336.png'  /img>
    <img alt='欧莱雅百库' height='40'  src='../../_assets/2bc3d0f9aa9c16bb43abe69c.png'  /img> 
    <img alt='浙江烟草' height='40'  src='../../_assets/8a97197ad347c81e366a0235.webp'  /img>
    <img alt='波司登' height='40'  src='../../_assets/ff418a33a650331b7879057c.webp'  /img> 
    <img alt='凯京科技' height='40'  src='../../_assets/549b506fae959ce988b8a8af.webp'  /img>
    <img alt='点购集团' height='40'  src='../../_assets/ee7a707154aac4d9f923511a.webp'  /img>
    <img alt='求是创新健康' height='40'  src='../../_assets/ac0d13aa5914b23407dbe4b9.webp'  /img>
    <img alt='科蓝' height='40'  src='../../_assets/caa18593930e874d5f228fd1.webp'  /img>
    <img alt='康美药业' height='40'  src='../../_assets/70656443ff5c8ae8b0a0e6f6.webp'  /img>
    <img alt='雁联' height='40'  src='../../_assets/e9544f37a97ce1e823da6e3d.webp'  /img>
    <img alt='学两手' height='40'  src='../../_assets/12f30b812361b38cc254fadb.webp'  /img>
    <img alt='衣二三' height='40'  src='../../_assets/7fbb4e5ae2fec622b5129636.webp'  /img>
    <img alt='北京薪福社' height='40'  src='../../_assets/e603b708b316e742dbefcaf7.png'  /img> 
    <img alt='叩丁狼教育' height='40'  src='../../_assets/7bff8688a2b079b2e9243d7e.png'  /img> 
    <img alt='悦途出行' height='40'  src='../../_assets/2e8422dcf10dd2bdbddab98f.webp'  /img>
    <img alt='国信易企签' height='40'  src='../../_assets/71ce9a595d19acc5d93bd805.png'  /img>  
    <img alt='睿颐软件' height='40'  src='../../_assets/6a3e8db476a97c82287246a8.png'  /img>
    <img alt='全房通' height='40'  src='../../_assets/1a15483ae8d69bd4e4aec1b9.webp'  /img> 
    <img alt='有利网' height='40'  src='../../_assets/90f111c59e3011f9c216bb98.webp'  /img>
    <img alt='赛维' height='40'  src='../../_assets/a59c247df9230b85997c69ef.webp'  /img>
    <img alt='安心保险' height='40'  src='../../_assets/1fb5dfa1049c0f5ddc3c40a2.webp'  /img>
    <img alt='科达科技' height='40'  src='../../_assets/cc084fd041bf724d79b9d7cc.webp'  /img>
    <img alt='会分期' height='40'  src='../../_assets/d6358ae2f41512fe61d0259b.webp'  /img>
    <img alt='会找房' height='40'  src='../../_assets/9be421047823918c67cea6af.webp'  /img>
    <img alt='会通教育' height='40'  src='../../_assets/0df39d6398fb7b724e606e00.webp'  /img>
    <img alt='享住智慧' height='40'  src='../../_assets/ad20d8082f4f405148743584.webp'  /img>
    <img alt='兰亮网络' height='40'  src='../../_assets/f0092fddc92816ffd3c6237f.png'  /img>
    <img alt='桔子数科' height='40'  src='../../_assets/6fe31811ae92ec3d04596e6a.png'  /img> 
    <img alt='蓝天教育' height='40'  src='../../_assets/2705e0e5dd42e5dc70179cff.webp'  /img>
    <img alt='烟台欣和' height='40'  src='../../_assets/f18ddbd47fe5c648e91f65cb.webp'  /img>
    <img alt='阿康健康' height='40'  src='../../_assets/393fc4858def9bd9002390e3.webp'  /img>
    <img alt='财新传媒' height='40'  src='../../_assets/7f30f804d49a8771f8abef46.webp'  /img>
    <img alt='新脉远' height='40'  src='../../_assets/51cb1976e18be56fb4d6f285.webp'  /img>
    <img alt='乾动新能源' height='40'  src='../../_assets/41bc0997426eeb1af9717773.webp'  /img>
    <img alt='路客精品民宿' height='40'  src='../../_assets/cf80becba950fa2d8d33c0f7.png'  /img>
    <img alt='深圳好尔美' height='40'  src='../../_assets/13fdbdc930d21338cd6ea8b3.png'  /img>
    <img alt='浙大睿医' height='40'  src='../../_assets/b30876e4afd12bee4bb1f38a.webp'  /img>
    <img alt='深圳市云羿贸易科技有限公司' height='40'  src='../../_assets/156221a98cddd6040be07690.png'  /img> 
    <img alt='居然之家' height='40'  src='../../_assets/93fbdc7f435909c937cdc0db.png'  /img>
    <img alt='深圳来电科技有限公司' height='40'  src='../../_assets/9d33ea8997fee89db50fc551.png'  /img> 
    <img alt='臻善科技' height='40'  src='../../_assets/4fec639701e9aeabded1114b.webp'  /img>
    <img alt='中国支付通' height='40'  src='../../_assets/eb8730a91155bdb54c8391cb.png'  /img>
    <img alt='众网小贷' height='40'  src='../../_assets/a8af885ba46c63c245487122.png'  /img>
    <img alt='谐云科技' height='40'  src='../../_assets/14e4442e8321ac674b9695e2.png'  /img>
    <img alt='浙江甄品' height='40'  src='../../_assets/316e3ac3cecea65a28e8bee2.webp'  /img>
    <img alt='深圳海豚网' height='40'  src='../../_assets/123232b58b5715dc2ae1465c.webp'  /img>
    <img alt='汇通天下' height='40'  src='../../_assets/623cd5ba3b8729fbcb5e4996.webp'  /img>
    <img alt='九机网' height='40'  src='../../_assets/5db474d25fd5d734e276d2fa.png'  /img>
    <img alt='有好东西' height='40'  src='../../_assets/9e8571565fe39b8d1b11d558.webp'  /img>
    <img alt='南京智慧盾' height='40'  src='../../_assets/b48c9336f18505ff286a6163.webp'  /img>
    <img alt='数跑科技' height='40'  src='../../_assets/f8faf72490158f2ee5077e4e.png'  /img>
    <img alt='拉粉粉' height='40'  src='../../_assets/35852c6b4094a4275db245fe.webp'  /img> 
    <img alt='汇通达' height='40'  src='../../_assets/5220467649729deed0c95232.png'  /img>
    <img alt='易宝支付' height='40'  src='../../_assets/6e0479bee86bb8d56fd77b6d.png'  /img>
    <img alt='维恩贝特' height='40'  src='../../_assets/766deb11b2576431311d0dcb.webp'  /img>
    <img alt='八库' height='40' src='../../_assets/1347fb6b89b5bc44713724d4.png'  /img>
    <img alt='大诚若谷' height='40'  src='../../_assets/be815f73abd667801989dc3b.png'  /img>
    <img alt='杭州华网信息' height='40'  src='../../_assets/3776ed63779c5cb85d7acd0e.png'  /img>  
    <img alt='深圳易佰' height='40'  src='../../_assets/454314521aba1ae7d03382e6.png'  /img>
    <img alt='易点生活' height='40' src='../../_assets/bdc95e3c894e7688f04c8b54.webp' /img>
    <img alt='成都数智索' height='40'  src='../../_assets/2ca5a077c65d3ee1736eb22b.webp'  /img>  
    <img alt='北京超图' height='40'  src='../../_assets/e1068e46bcdab3c3b2c570bc.png'  /img>
    <img alt='江西群享科技有限公司' height='40'  src='../../_assets/87cd0e720e26f3daa33afb56.png'  /img> 
    <img alt='宋城独木桥网络有限公司' height='40'  src='../../_assets/3217ceff29088553a34a7172.png'  /img> 
    <img alt='唯小宝（江苏）网络技术有限公司' height='40'  src='../../_assets/6062cf06fd0b0ab56b2aa667.png'  /img> 
    <img alt='杭州喜团科技' height='40'  src='../../_assets/4ee95f791aeaa1575c325700.png'  /img>
    <img alt='海典软件' height='40'  src='../../_assets/1279d13aa101adbbd87346ac.png'  /img> 
    <img alt='中元健康科技有限公司' height='40' src='../../_assets/8ad675c01aedcd24c0400368.webp' /img>
    <img alt='宿迁民丰农商银行' height='40'  src='../../_assets/0e80ddfd77ed0090201f5574.png'  /img>
    <img alt='上海海智在线' height='40' src='../../_assets/f8687b7e462f42241ed28b9f.webp'  /img>
    <img alt='丞家（上海）公寓管理' height='40'  src='../../_assets/0a29b95d472ada57de22aebb.webp'  /img>
    <img alt='安徽国科新材科' height='40'  src='../../_assets/db765d11c2744ca613b9096a.png'  /img>
    <img alt='商银信支付' height='40' src='../../_assets/f6bbfa7a104b6921b6c94def.png'   /img>
    <img alt='钛师傅云' height='40'  src='../../_assets/c895b98ee0b0581621ec3ffb.webp'  /img>
    <img alt='广州力生信息' height='40'  src='../../_assets/58aa9979efedb1a6d0c3e09d.png'  /img>
    <img alt='杭州启舰科技有限公司' height='40'  src='../../_assets/561a7410c6d8c9ec707431a1.webp'  /img>
    <img alt='微链' height='40'  src='../../_assets/f4e27c3ca662860f1289293a.png'  /img> 
    <img alt='上海美浮特' height='40'  src='../../_assets/145ac63a4a1f9311e909b1e3.webp'  /img>    
    <img alt='江西群享科技有限公司' height='40' src='../../_assets/3f9320f2a7b4a129654bed6c.webp' /img>
    <img alt='杭州中威慧云医疗科技有限公司' height='40'  src='../../_assets/ccf9a90d13a1bd0540e29c43.webp'  /img> 
    <img alt='易族智汇（北京）' height='40'  src='../../_assets/2e95dc7cc619914d469a04ec.webp'  /img> 
    <img alt='佛山宅无限' height='40'  src='../../_assets/c966d24b86b33a9466c5ac7a.webp'  /img>     
    <img alt='F5未来商店' height='40'  src='../../_assets/65a3121c53fc3f6245da740f.webp'  /img>  
    <img alt='重庆雷高科技有限公司' height='40' src='../../_assets/f0fa4acefe17f981550424cc.webp' /img>
    <img alt='甄品信息科技' height='40'  src='../../_assets/d9769070e213093257649b43.png'  /img>  
    <img alt='行云全球汇跨境电商（杭州分部）' height='40'  src='../../_assets/901f833434807757c11ca056.webp'  /img>  
    <img alt='世纪加华' height='40'  src='../../_assets/0e9b326ffd1d28e3e24ff09c.webp'  /img>     
    <img alt='快陪练' height='40'  src='../../_assets/9a06aed940a3f185fc151f2b.png'  /img> 
    <img alt='西南石油大学' height='40'  src='../../_assets/fe8e3dd2984599a02f64fd41.webp'  /img> 
    <img alt='厦门服云信息科技有限公司' height='40'  src='../../_assets/8fdde1e1851dda3e644a3e85.png'  /img> 
    <img alt='领课网络' height='40'  src='../../_assets/f866f1c6ecb489d427f4de04.webp'  /img> 
    <img alt='美通社' height='40'  src='../../_assets/36f0eeb7054c6a40923657b6.png'  /img> 
    <img alt='睿维科技有限公司' height='40'  src='../../_assets/f5371d1b8aba7d9338f466b7.png'  /img> 
    <img alt='郑州信源信息技术' height='40'  src='../../_assets/b365f6cb797e78a58bde8bbb.png'  /img>     
    <img alt='荣怀集团' height='40'  src='../../_assets/4df542d0d2270d7689d83eff.png'  /img>  
    <img alt='浙江群集大数据科技有限公司' height='40'  src='../../_assets/1d0e10ccf434eb9ed84cbb4d.png'  /img>  
    <img alt='北京易点租有限公司' height='40'  src='../../_assets/f8c71239138ea2a39a426b05.png'  /img>  
    <img alt='浙江蕙康科技有限公司' height='40'  src='../../_assets/1bcefd21ce1ddae28364bec1.png'  /img>  
    <img alt='致远创想' height='40'  src='../../_assets/fa9ec50f54103e9eb9fd03fa.png'  /img> 
    <img alt='深圳智荟物联技术有限公司' height='40'  src='../../_assets/7cdbb527cfc784204c7ceb1c.png'  /img> 
    <img alt='源讯中国' height='40'  src='../../_assets/2442cc3cd4f0a5a354eb45b3.png'  /img> 
    <img alt='武汉江寓生活服务有限公司' height='40'  src='../../_assets/10705bcd330ecb11fda8cf49.png'  /img> 
    <img alt='大账房' height='40'  src='../../_assets/0350fafb699c36e8162f212f.png'  /img> 
    <img alt='上海阳光喔教育科技有限公司' height='40'  src='../../_assets/509c892df4f9dc3db5d7d57e.png'  /img> 
    <img alt='北京新学道教育科技有限公司' height='40'  src='../../_assets/bf865e40d301aa0a66232630.png'  /img> 
    <img alt='北京悦途出行网络科技公司' height='40'  src='../../_assets/e1434aaede2c1a1235cff479.png'  /img> 
    <img alt='上海意贝斯特信息技术有限公司' height='40'  src='../../_assets/d2564fa06c3b5423696eb505.png'  /img> 
    <img alt='御家汇' height='40'  src='../../_assets/cc3c691754a8da50f408ec07.png'  /img> 
    <img alt='广州社众软件' height='40'  src='../../_assets/5064742af46200f69c2fb943.png'  /img> 
    <img alt='浩鲸科技' height='40'  src='../../_assets/b983bfadf3db6ef7a22a0883.png'  /img> 
    <img alt='华宇信息' height='40'  src='../../_assets/d82f83f48a5cde5056fe6b8c.png'  /img> 
    <img alt='中国云尚科技' height='40'  src='../../_assets/d49ecea28628e5424ab2734a.png'  /img> 
    <img alt='卫宁健康' height='40'  src='../../_assets/bb0c61ad3d2033c32f49fb06.png'  /img> 
    <img alt='聚合联动' height='40'  src='../../_assets/a476be9dba4743ddffda6f3e.webp'  /img> 
    <img alt='熙菱信息' height='40'  src='../../_assets/b0715f5290c68e32857bf0df.png'  /img> 
    <img alt='鲸算科技' height='40'  src='../../_assets/460df8bf3ed8baba53110db4.webp'  /img> 
    <img alt='杭州沃朴物联科技有限公司' height='40'  src='../../_assets/5697b77e47a8a6ca75b5325f.png'  /img> 
    <img alt='深圳市臻络科技有限公司' height='40' src='../../_assets/dbde3db0665086aa7c3add7f.png'  /img> 
    <img alt='白云电气' height='40' src='../../_assets/310a6d5add30eefc0c356489.webp' /img>
    <img alt='百果园' height='40' src='../../_assets/51c667a71d56a4b3f0b7047a.png' /img>
    <img alt='海尔' height='40' src='../../_assets/d19ac1d570c362f9b4b0629b.webp' /img>
    <img alt='六倍体科技' height='40' src='../../_assets/c01d7917fe82bea28e26010e.webp' /img>
    <img alt='泉州银行' height='40' src='../../_assets/43f8f49a7bb9d3d96dafb0f9.webp' /img>
    <img alt='小滴课堂' height='40' src='../../_assets/a699ac39e82e930b38a43a16.webp' /img>
    <img alt='医百顺' height='40' src='../../_assets/b8bbcca4ca5348772b33f02b.webp' /img>
    <img alt='正泰中自控制' height='40' src='../../_assets/f13a04ef9ca8176fe40484df.webp' /img>
    <img alt='中国电子科技网络' height='40' src='../../_assets/dc0115386cea0dcc42513b21.webp' /img>
    <img alt='卓源软件' height='40' src='../../_assets/d8cd9391c6414dfc1c7a8887.webp' /img>
    <img alt='重庆直通物流有限公司' height='40' src='../../_assets/c08dbcb3b4633e776ac421e9.webp' /img>
    <img alt='海澜集团' height='40' src='../../_assets/78b8c4c14519750c17cd1aa9.png' /img>
    <img alt='南宁微服信息技术有限公司' height='40' src='../../_assets/71ed11b79575b3ae07f087dc.webp' /img>
    <img alt='日事清' height='40' src='../../_assets/8818f7a62da262177a0ef36b.webp' /img>
    <img alt='小鹏汽车' height='40' src='../../_assets/ce4ff69cbfc0d97ee4faa85a.webp' /img>
    <img alt='平安人寿' height='40' src='../../_assets/0b428fe9ab1ccc13094e70ba.webp' /img>
    <img alt='光大银行' height='40' src='../../_assets/05a916af5973239f877e3ba7.webp' /img>
</div>
