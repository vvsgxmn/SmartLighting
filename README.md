# 基于SpringBoot+Vue的智慧路灯管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向城市照明管理部门与现场运维人员的智慧路灯管理平台，针对传统城市路灯分布广、人工巡检发现故障滞后、电压温度等运行参数缺乏持续监测以及区域运维数据难统筹等痛点，将区域网格、设施台账、状态上报、规则告警与全屏监控大屏整合于一体，构建“设施建档—状态监测—规则预警—异常处置—大屏分析”的智慧照明运维闭环。

系统采用 SpringBoot + Vue3 前后端分离架构，结合 MyBatis、Element Plus 与 ECharts 实现业务持久化与数据可视化，支持系统管理员与运维人员双角色协同；内置异常阈值规则触发告警、60 秒定时刷新全屏数据大屏及区域设施统计分析等功能，适合作为毕业设计、课程设计与物联网城市运维平台参考。

## 主要功能模块

- **用户与角色权限管理**：支持管理员与运维员账号登录认证及登出管理，可在后台维护系统用户列表与角色权限分配规则
- **首页概览与核心指标统计**：首页控制台展示设施总数、正常运行数、异常设施数及待处理告警卡片，并联动区域与异常分布图表
- **全屏实时监控数据大屏**：提供深色主题全屏可视化大屏，每 60 秒自动刷新运行趋势、区域分布及滚动设施状态列表
- **区域网格化划分管理**：支持对城市照明管辖区域进行增删改查，建立区域与照明设施的归属映射关系以支撑分区运维
- **设施类型与资产台账管理**：支持维护路灯、景观灯、庭院灯等设施分类，并对具体照明设施的编号、所属区域及基础参数建档
- **设备运行状态监控与上报**：实时监测并记录照明设施电压、温度等关键运行状态参数，支持通过状态上报页模拟或录入设备运行数据
- **异常阈值规则配置**：内置照明设施异常判定规则管理模块，支持管理员预设电压、温度等告警阈值以自动识别故障设备
- **异常告警记录与故障处置**：设备参数触发异常规则时自动生成告警记录，运维人员可在异常记录页面跟踪故障详情并闭环处理
- **多维度统计分析报表**：统计分析模块按区域、设施类型与故障原因汇总历史运行及异常数据，为路灯养护决策提供数据支撑

## 技术架构

- **后端**：Spring Boot 2.6.13 + MyBatis + Lombok
- **前端**：Vue 3 + Vue Router + Pinia + Element Plus + ECharts + TypeScript + Vite
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartlighting/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartlighting/02-%E9%A6%96%E9%A1%B5.png" alt="02-首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartlighting/03-%E6%95%B0%E6%8D%AE%E5%A4%A7%E5%B1%8F.png" alt="03-数据大屏" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartlighting/04-%E8%AE%BE%E6%96%BD%E4%BF%A1%E6%81%AF%E7%AE%A1%E7%90%86.png" alt="04-设施信息管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartlighting/05-%E5%8C%BA%E5%9F%9F%E7%AE%A1%E7%90%86.png" alt="05-区域管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartlighting/06-%E8%BF%90%E8%A1%8C%E7%8A%B6%E6%80%81%E7%9B%91%E6%8E%A7.png" alt="06-运行状态监控" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartlighting/07-%E5%BC%82%E5%B8%B8%E8%AE%B0%E5%BD%95%E7%AE%A1%E7%90%86.png" alt="07-异常记录管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartlighting/08-%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86.png" alt="08-用户管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartlighting/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartlighting/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/smartlighting/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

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
