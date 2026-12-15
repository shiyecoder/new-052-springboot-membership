# 基于SpringBoot+Vue的瑜伽馆约课与会员卡管理系统

**项目编号** `NEW-052`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-052，基于SpringBoot+Vue的瑜伽馆约课与会员卡管理系统」。具体材料以回复为准。

## 项目简介

团课按容量开放约位，会员卡按类型限制可约课程与次数，候补队列自动补位，到期与余次提醒，减少前台沟通成本。

瑜伽馆团课靠微信群接龙，超员了只能现场劝退。会员卡种类多（次卡、月卡、年卡），哪种能约哪些课，前台也常说不清。

#### 适用角色

- **会员**　约课、候补、查看余次与到期。
- **前台**　办卡、核销、处理请假与退卡。

#### 核心功能

**排课**

- **课程表**　按周排课，设置容量与难度。
- **临时调课**　变更通知已约会员。

**约课与候补**

- **约位**　按卡类型校验可约难度。
- **候补**　满员排队，取消自动补位。

**会员卡**

- **扣次**　签到扣次，未到按规则扣。
- **续费提醒**　余次 3 次或到期 7 天提醒。

#### 业务流程与规则

**核心业务流程**

馆内维护课程表（课程、教练、时段、容量）。会员办卡，卡类型决定可约课程与次数。开课前 7 天开放约位，满员可进候补。上课扫码签到，未到课按规则扣次。有人取消时候补自动补位并通知。卡到期或余次不足时提醒续费。

**关键业务规则**

卡类型不支持的难度不可预约。满员后进入候补，补位后 30 分钟内未确认自动释放。开课前 2 小时内取消视为未到，扣 1 次。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **课程排期**　相关记录包括课程名、教练、开始、时长分钟、容量、已约、初级、中级、高级。
- **卡类型**　相关记录包括卡名、次卡、月卡、年卡、总次数、有效天数、可约难度、价格。
- **会员卡**　相关记录包括会员、卡类型、卡号、剩余次数、到期日、有效、用完、过期。
- **约课**　相关记录包括课程、会员、会员卡、已约、候补、已签到、已取消、未到、候补序号。
- **签到**　相关记录包括约课、签到时间、操作人。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用课程排期、卡类型、会员卡定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-052/10.jpg)

### 功能要点

- 排课

- 约课与候补

- 会员卡

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-052」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
