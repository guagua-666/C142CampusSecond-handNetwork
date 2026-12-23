<p><h1 align="center">142.校园二手网管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于springboot的校园二手网管理系统：前端 jsp、jquery，后端 maven、springmvc、spring、mybatis；角色分为管理员、用户；集成校园二手商品展示、商品详情、购物车，在线结算等功能于一体的系统。

### 访问与账号

- 访问地址：http://localhost:8080/shop/
- 后台管理登录地址：http://localhost:8080/shop/admin/login
- 用户：user 123456
- 管理员：admin 123456

### 技术实现

- 前端：JSP / jQuery
- 后端：Spring Boot
- 数据访问：MyBatis
- 项目类型：Spring Boot Web 应用

### 核心代码模块

- 核心类：ActivityController、AdminOrderController、CartController、CustomerController、FrontGoodsController、GoodsController、LoginController、MainController、OrderController、UserController、VerificationCodeImgController、ActivityMapper
- 页面文件：activity.jsp、addActivity.jsp、addCategory.jsp、addGoods.jsp、address.jsp、admin.jsp、adminAllGoods.jsp、adminAllOrder.jsp、adminLogin.jsp、adminOrderComplete.jsp

### 主要功能

#### 用户

- 基本功能：登录，注册，退出，个人信息查看与修改，密码修改
- 网站首页：主导航栏，轮播图，分类导航商品，商品展示，全局搜索
- 商品购买：商品列表展示，商品详情，收藏，购物车，在线结算
- 我的订单：本人订单信息查询，订单评价，订单删除
- 地址管理：收货地址信息的增删改查
- 我的收藏：收藏列表查看与商品取消收藏

#### 管理员

- 用户管理：用户信息由前台用户自行注册而来，管理员可以查看用户信息和删除用户
- 商品管理：分类信息的增删改查，商品信息的增删改查，商品图片上传，给商品添加促销活动
- 订单管理：用户在前台购买商品的订单数据，管理员查看，发货
- 活动管理：活动信息的列表查询，活动添加，活动删除

## 环境

- <b>IntelliJ IDEA 2021.3</b>

- <b>Mysql 5.7.26</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)

![](screenshot/9.png)