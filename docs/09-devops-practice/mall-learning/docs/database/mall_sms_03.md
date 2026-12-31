学习不走弯路，[关注公众号](#公众号) 回复「学习路线」，获取mall项目专属学习路线！

# 营销模块数据库表解析（三）

> 本文主要对首页内容推荐功能相关表进行解析，采用数据库表与功能对照的形式。

## 相关表结构

### 首页品牌推荐表

> 用于管理首页显示的品牌制造商直供信息。

```sql
create table sms_home_brand
(
   id                   bigint not null auto_increment,
   brand_id             bigint comment '商品品牌id',
   brand_name           varchar(64) comment '商品品牌名称',
   recommend_status     int(1) comment '推荐状态：0->不推荐;1->推荐',
   sort                 int comment '排序',
   primary key (id)
);
```

### 新品推荐商品表

> 用于管理首页显示的新鲜好物信息。

```sql
create table sms_home_new_product
(
   id                   bigint not null auto_increment,
   product_id           bigint comment '商品id',
   product_name         varchar(64) comment '商品名称',
   recommend_status     int(1) comment '推荐状态：0->不推荐;1->推荐',
   sort                 int(1) comment '排序',
   primary key (id)
);
```

### 人气推荐商品表

> 用于管理首页显示的人气推荐信息。

```sql
create table sms_home_recommend_product
(
   id                   bigint not null auto_increment,
   product_id           bigint,
   product_name         varchar(64),
   recommend_status     int(1),
   sort                 int(1),
   primary key (id)
);
```

### 首页专题推荐表

> 用于管理首页显示的专题精选信息。

```sql
create table sms_home_recommend_subject
(
   id                   bigint not null auto_increment,
   subject_id           bigint comment '专题id',
   subject_name         varchar(64) comment '专题名称',
   recommend_status     int(1) comment '推荐状态：0->不推荐;1->推荐',
   sort                 int comment '排序',
   primary key (id)
);
```

### 首页轮播广告表

> 用于管理首页显示的轮播广告信息。

```sql
create table sms_home_advertise
(
   id                   bigint not null auto_increment,
   name                 varchar(100) comment '名称',
   type                 int(1) comment '轮播位置：0->PC首页轮播；1->app首页轮播',
   pic                  varchar(500) comment '图片地址',
   start_time           datetime comment '开始时间',
   end_time             datetime comment '结束时间',
   status               int(1) comment '上下线状态：0->下线；1->上线',
   click_count          int comment '点击数',
   order_count          int comment '下单数',
   url                  varchar(500) comment '链接地址',
   note                 varchar(500) comment '备注',
   sort                 int default 0 comment '排序',
   primary key (id)
);
```


## 管理端展现

### 品牌推荐列表
![](../../../../_assets/afaf5efbb8d353ae955d7c67.webp)

### 选择品牌
![](../../../../_assets/5c2157907412337690221c38.webp)

### 新品推荐列表
![](../../../../_assets/123bb6426593a17c835c6c1b.webp)

### 选择商品
![](../../../../_assets/bc7ae46f97c9f5e312cd549e.webp)

### 人气推荐列表
![](../../../../_assets/529c59d6016660d85fe8d11d.webp)

### 选择商品
![](../../../../_assets/34673d0d370f57f22f346bce.webp)

### 专题推荐列表
![](../../../../_assets/a4832cf21322fa71b845fdfa.webp)

### 选择专题
![](../../../../_assets/f0644f3576bb422ccc82eb06.webp)

### 广告列表
![](../../../../_assets/5d23f5057b8b6c790736c9df.webp)

### 编辑广告
![](../../../../_assets/1f6176c025a7cc00ca7a1d8a.webp)

## 移动端展现

### 首页轮播广告
![](../../../../_assets/8f7bed13e30c697912045983.webp)
### 品牌制造商直供
![](../../../../_assets/15e3c6033d1cb0521fada22b.webp)
### 新鲜好物
![](../../../../_assets/d532009aded9a86ff1da8de7.webp)
### 人气推荐
![](../../../../_assets/e995c82c1e8abdc6e3723f91.webp)
### 专题精选
![](../../../../_assets/e5385bcaa57cd6df070096b1.webp)

## 公众号

![公众号图片](http://macro-oss.oss-cn-shenzhen.aliyuncs.com/mall/banner/qrcode_for_macrozheng_258.jpg)
