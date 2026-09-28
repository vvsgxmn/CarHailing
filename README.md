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

---

# 基于SpringBoot+Vue的网约车出行系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

CarHailing 是一款面向城市即时出行的网约车平台，支持高德地图选点与路线预估、乘客一键叫车、司机听单抢单与履约状态机、钱包/模拟在线支付、行程评价、优惠券、司机资质审核、紧急求助与运营指挥大屏；乘客、司机、管理员三端协同，适合毕设、课设与学习参考。

## 主要功能模块

- **用户认证模块**：乘客/司机/管理员统一登录注册，JWT 鉴权并按角色跳转对应工作台
- **一键叫车模块**：高德地图起终点选点与路线预览，按车型规则预估里程时长与费用后发起呼叫
- **司机履约模块**：出车听单、抢单、到达/开行/送达状态推进，绑定车辆与服务分
- **支付评价模块**：钱包余额与模拟在线支付、优惠券抵扣、完单星级评价与标签
- **安全中心模块**：常用地址簿、紧急联系人、行程中一键求助与后台核实处置
- **管理中台模块**：司机资质审核、订单干预、计费规则/优惠券/轮播维护、运营指挥大屏统计

## 技术架构

- **后端**：Spring Boot + MyBatis-Plus + JWT + Lombok
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts + 高德地图
- **数据库**：MySQL

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E4%B8%80%E9%94%AE%E5%8F%AB%E8%BD%A6.png" alt="一键叫车" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E5%8F%B8%E6%9C%BA%E5%B7%A5%E4%BD%9C%E5%8F%B0.png" alt="司机工作台" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E7%94%A8%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="用户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E8%A1%8C%E7%A8%8B%E5%8E%86%E5%8F%B2%E8%AE%A2%E5%8D%95.png" alt="行程历史订单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E5%8F%B8%E6%9C%BA%E4%B8%AA%E4%BA%BA%E4%B8%AD%E5%BF%83.png" alt="司机个人中心" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E5%8F%B8%E6%9C%BA%E8%B5%84%E8%B4%A8%E5%AE%A1%E6%A0%B8.png" alt="司机资质审核" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E8%BF%90%E8%90%A5%E6%8C%87%E6%8C%A5%E5%A4%A7%E5%B1%8F.png" alt="运营指挥大屏" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/carhailing/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->
