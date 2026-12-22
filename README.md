<h1 align="center">JVS-Rules · JVS 规则引擎</h1>

<p align="center">在浏览器中配置、组合和测试业务规则</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square" alt="Java">
  <img src="https://img.shields.io/badge/Spring_Cloud-468439?style=flat-square" alt="Spring Cloud">
  <img src="https://img.shields.io/badge/Vue.js-25865E?style=flat-square" alt="Vue.js">
  <img src="https://img.shields.io/badge/Element_UI-2879C9?style=flat-square" alt="Element UI">
</p>

<p align="center">
  <a href="https://rules.bctools.cn/">在线体验</a> · <a href="https://bctools.cn/product/rule">产品介绍</a> · <a href="#规则工具">规则工具</a> · <a href="https://github.com/RKQF-JVS/jvs-rules/issues">问题反馈</a>
</p>

**JVS-Rules** 是一款自主研发的纯 Java 规则引擎，也是面向业务的智能风控决策引擎，可运行在 Windows、Linux、Unix 等操作系统上。内置决策集、决策表、交叉决策表（决策矩阵）、决策树、评分卡、决策流等多种规则设计工具，采用纯浏览器编辑模式，业务人员也能快速上手配置业务规则。

例如，运营团队要把金卡会员的发券门槛从 200 元降到 150 元。只要把门槛配置在决策表里，就可以调整对应的金额区间，再用 149.99 元和 150 元两笔订单检查新规则的边界。

![决策流程配置](https://raw.githubusercontent.com/RKQF-JVS/jvs-rules/main/img/imagejueceliu.png)

## 规则工具

| 要解决的问题 | 选用工具 | 示例 |
| --- | --- | --- |
| 一次检查多项独立条件 | 决策集 | 检查账户状态、申请资格和资料完整性 |
| 根据多列条件匹配结果 | 决策表 | 根据会员等级和订单金额确定优惠券面额 |
| 从两个维度交叉查值 | 交叉决策表（决策矩阵） | 按产品类型和存款期限查找年利率 |
| 根据上一步结果继续判断 | 决策树 | 先判断是否为新客户，再按不同条件审核 |
| 将多项指标汇总为分数 | 评分卡 | 按履约记录和账户活跃度计算行为分 |
| 安排多个判断步骤的执行顺序 | 决策流 | 先检查准入条件，通过后再评分和分级 |

### 项目特点

- 纯java开发，采用微服务作为基础脚手架，稳定性与通用性有保障
- 易用性，有良好的界面交互体验，采用类excel函数的使用方式，对变量加工非常简单高效
- 扩展性，基于JVS基础底座开发，可以通过低代码扩展各种信贷进件系统、信贷审批系统等等
- 持续性，后续还将增加风控报告的功能，对不同产品、不同场景，提供多种评估报告


### 账号与体验地址
体验地址与账号说明
输入图片说明 账号说明：
![输入图片说明](img/imagezhanghao.png)

普通用户端：体验者自有微信扫码登录
管理端(全网共享)：testadmin 123456
管理端+应用编辑：联系运营微信号 ruanjbz，开设独立环境与独立账号
管理端+平台配置+应用编辑：联系运营微信号 ruanjbz，获取私有化部署文档与安装包


地址说明：
![输入图片说明](img/%E4%BA%A7%E5%93%81%E4%BD%93%E7%B3%BB.png)
- 管理平台（含管理平台、低代码）：https://frame.bctools.cn/
- 数据智仓（数据分析平台）：http://bi.bctools.cn/
- 企业文档：http://knowledge.bctools.cn/
- 企业计划（项目管理）：http://teamwork.bctools.cn/
- 企业邮筒（Web邮箱客户端）：http://mailbox.bctools.cn/
- 规则引擎：http://rules.bctools.cn/
- 逻辑引擎：http://logic.bctools.cn/
- 视频会议：http://meeting.bctools.cn/
- APS（智能排产）：https://aps.bctools.cn/
  



#### 场景示例

1.  风控场景，
2.  计息场景
3.  营销场景



## 界面预览

自动化决策管理：
![输入图片说明](img/imagejuece.png)

决策流程配置：
![输入图片说明](img/imagejueceliu.png)

使用类 Excel 公式加工变量
![输入图片说明](img/image%E5%85%AC%E5%BC%8F.png)

多种业务场景
![输入图片说明](img/image%E5%A4%9A%E5%9C%BA%E6%99%AF.png)

## 技术栈

- **规则引擎**采用 Java 开发，可运行于 Windows、Linux 和 Unix。
- **服务端**基于 JVS 快速开发平台，采用 Spring Cloud 微服务架构。
- **前端**采用 Vue.js 和 Element UI，支持在浏览器中拖拽编排规则、使用类 Excel 公式加工变量和在线测试。

### 能力扩展

1.多种数据变量的风控报告（灵活在线自定义，基于word在线编辑的报告模板，0使用门槛）
![输入图片说明](img/image%E5%8A%A8%E6%80%81%E6%8A%A5%E5%91%8A.png)
2.联动基于JVS快速开发套件配置的进件系统（完成业务逻辑与业务全流程配置化）
![输入图片说明](img/imageapp.png)
3.联动JVS数据智仓，完成在线数据的分析加工处理（0门槛实现数据分析统计）
![输入图片说明](img/imagedata.png)
![输入图片说明](img/imagean.png)

#### 项目使用说明
本项目仅仅用于个人学习，未经授权的情况下不得用于商业项目，如果商业授权、二次开发等方面的支持，请加微信 ruanjbz



### 技术交流与商务支持

<img width="203" height="341" alt="微信图片_20261222085931_141_98" src="https://github.com/user-attachments/assets/96e3270d-bd3e-4ce0-be15-d2a056fd3c02" />




























如因人数限制无法加群时，可加运营同学拉入技术交流群

<img width="156" height="222" alt="微信图片_20261210092711_125_98" src="https://github.com/user-attachments/assets/314ac566-5a9a-4966-affd-b0583ca71e4a" />


