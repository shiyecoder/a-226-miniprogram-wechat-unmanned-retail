# 基于SpringBoot+微信小程序的无人零售店管理系统的设计与实现

**项目编号** `A-226`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-226，基于SpringBoot+微信小程序的无人零售店管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

**顾客端**　微信小程序（原生 wxml/wxss/js）。

为管理员提供库存、认证、订单、商品、角色、门店等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　扫码自助购物、在线结算支付、库存自动扣减、低库存补货提醒、订单与退款处理、商品分类维护。

后端由 ProductController、WxProductController 承载，对应前端页面 1 个。

#### 适用角色

- **超级管理员（admin）**　拥有所有权限：菜单管理、角色管理、菜单分配、用户管理等全部模块。
- **门店管理员（store_admin）**　商品/订单/库存/补货/售后/设备/货架/监控等业务模块。
- **普通员工（staff）**　仅查看部分业务模块（订单、库存查看等）。
- **顾客（customer）**　微信小程序端，浏览商品、加入购物车、下单、支付、个人中心。

#### 核心功能

今日 / 总销售额 + 订单数（数字卡片 4 个）。

商品列表（CRUD、上传图片、上下架、定价、设置促销）。

货架信息 CRUD（编号、位置、容量、所属门店）。

**订单管理**

订单列表（分页、按状态/门店/顾客查询）。订单详情（商品列表、金额明细、支付状态）。订单退款 / 取消（退款时同步退回顾客余额）。

补货任务状态跟踪（待处理、处理中、已完成）。

**售后管理**

- 售后申请列表（顾客发起，管理员审核）。
- **审核结果**　通过 / 驳回（通过时退回余额。驳回时不退回）。

**设备管理**

设备 CRUD（智能货架、摄像头、闸机、收银终端、服务器）。设备状态监控（在线 / 离线 / 故障）。

**门店管理**

门店 CRUD（名称、地址、联系电话、状态）。门店与设备、货架、库存的层级关系。

顾客列表（手机号、昵称、余额、状态）。

后台发布公告，前台 / 小程序展示。

**系统管理（权限）**

- **用户管理**　员工/管理员账号 CRUD、分配角色。
- **角色管理**　角色 CRUD、为角色分配菜单。
- **菜单管理**　菜单 CRUD（前台需隐藏入口）。
- 菜单根据角色权限动态加载。

**个人中心**

修改个人信息（姓名、邮箱、手机号）。上传头像（上传后右上角同步显示）。

注册账号（昵称、手机号、密码、支付密码）。

商品图片、名称、价格、库存、详情。

商品列表（增减数量、删除、勾选）。

**订单中心**

订单列表（全部、待支付、已支付、已取消、已完成、退款中、已退款）。取消订单（待支付订单取消即释放库存。已支付订单取消即退款 + 退库存）。

**个人中心（"我的"）**

修改登录密码、修改支付密码。余额充值（充值需要支付密码校验，模拟真实充值流程）。

**补充功能（开题报告未提但需要的）**

- **操作日志**　记录后台所有关键操作。
- **登录日志**　记录登录 IP / 时间 / 是否成功。
- **数据字典**　状态、类型等枚举值统一管理。
- **系统配置**　全局配置项（如充值最低金额）。
- **短信验证（模拟）**　注册 / 找回密码场景。

- **展示列**　订单号 / 顾客 / 门店 / 订单金额 / 实付金额 / 支付方式 / 0待支付 1已支付 2已取消 3已完成 4退款中 5已退款 / 支付时间。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/01.jpg)
[![演示视频 00:04](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/05.jpg)
[![演示视频 00:04](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/06.jpg)

[![零售运营工作台](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/07.jpg)
[![商品分类](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/08.jpg)

[![商品管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/09.jpg)
[![货架管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2bbd4da5b869526daf01dd79e614c5148ea5bb65/assets/project-details/a-226/10.jpg)

图片来自项目原始截图、演示视频截帧、项目文档中的界面图、本地运行截图（演示数据）。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-226」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
