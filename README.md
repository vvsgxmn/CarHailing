# 基于SpringBoot+Vue的网约车出行系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向城市即时出行调度场景的网约车出行服务平台，针对传统叫车计价不透明、行程轨迹难追踪、司机资质与派单流程分散以及乘车安全应急响应滞后等痛点，将高德地图选点预估、一键叫车下单、司机听单抢单、计费支付、双向评价、安全求助与运营调度整合于统一前后端分离平台中，构建“叫车派单—行程履约—支付评价—安全监管”的三端协同出行闭环。

系统采用 Spring Boot + Vue 3 前后端分离架构，结合 JWT 拦截器与高德地图 API 实现乘客、司机、管理员三角色权限隔离与路线可视化；内置分车型阶梯计价引擎、优惠券抵扣、司机到达启程送达状态机、紧急求助报警及ECharts运营指挥大屏，适合作为毕业设计、课程设计与智慧出行参考。

## 主要功能模块

- **三端统一认证与分流**：支持乘客、司机与管理员三类角色注册登录，基于 JWT 无状态令牌与路由守卫自动跳转乘客门户、司机工作台或管理指挥中心
- **高德地图选点与预估**：集成高德地图实现首页定位卡片与叫车起终点可视化选点，依据不同车型阶梯计费规则实时预估行程里程、预计时长及预估车费
- **乘客一键叫车与跟踪**：乘客确认起终点与车型后一键发起即时叫车呼叫，在订单中心实时跟踪待接单、司机到达、行程中及待支付等全流程订单状态变化
- **司机听单抢单工作台**：司机端支持一键切换出车听单状态，在待抢订单大厅查看附近呼叫订单并抢单接驾，按到达上车点、开启行程、确认送达推进订单履约
- **优惠券营销与结算支付**：支持乘客领取平台发放的出行优惠券并在订单结算时自动抵扣，提供钱包余额与模拟在线支付通道，完单后同步更新司机收入统计
- **行程评价与服务分体系**：行程支付完成后支持乘客对司机服务态度与驾驶体验进行星级评分与标签评价，评价数据汇入司机服务分并接受管理端评价监管
- **出行安全守护中心**：乘客端支持维护常用地址簿与紧急联系人，在行程异常时可触发一键安全求助报警，管理中台实时接收安全告警记录并跟进核实处置
- **司机资质审核与规则配置**：管理员可在中台严格审核司机驾驶证、行驶证与车辆认证材料，灵活配置不同车型起步价与里程时长计费规则、轮播图及优惠券模板
- **ECharts运营指挥大屏**：面向平台运营方直观展示全网订单趋势、城市运力分布、营收统计及安全警报概览，并支持全网异常订单人工干预与用户账号启停

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus + JWT + Hutool + Lombok
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts + 高德地图
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E7%94%A8%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="用户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E4%B8%80%E9%94%AE%E5%8F%AB%E8%BD%A6.png" alt="一键叫车" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E8%A1%8C%E7%A8%8B%E5%8E%86%E5%8F%B2%E8%AE%A2%E5%8D%95.png" alt="行程历史订单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E5%8F%B8%E6%9C%BA%E5%B7%A5%E4%BD%9C%E5%8F%B0.png" alt="司机工作台" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E5%8F%B8%E6%9C%BA%E4%B8%AA%E4%BA%BA%E4%B8%AD%E5%BF%83.png" alt="司机个人中心" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E8%BF%90%E8%90%A5%E6%8C%87%E6%8C%A5%E5%A4%A7%E5%B1%8F.png" alt="运营指挥大屏" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E5%8F%B8%E6%9C%BA%E8%B5%84%E8%B4%A8%E5%AE%A1%E6%A0%B8.png" alt="司机资质审核" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
