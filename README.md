# 基于SpringBoot+Vue的学生宿舍管理系统

**项目编号** `A-109`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-109，基于SpringBoot+Vue的学生宿舍管理系统」。具体材料以回复为准。

## 项目简介

随着高校招生规模的不断扩大，学生宿舍管理工作日趋复杂。传统的手工管理方式效率低下、容易出错，已无法满足现代高校宿舍管理的需求。本系统旨在利用信息化手段，实现学生宿舍的高效、规范管理，提升宿舍管理人员的工作效率，为学生提供更好的住宿服务体验。

实现宿舍信息的数字化管理，替代传统纸质记录。

提供宿舍卫生检查的评分与记录功能。

提供数据统计与可视化展示，辅助管理决策。

#### 适用角色

- **系统管理员**　拥有最高权限，负责系统配置、用户管理等。
- **宿舍管理员（宿管）**　负责日常宿舍管理，包括入住办理、卫生检查、来访登记等。
- **学生**　查看个人住宿信息、提交报修申请、查看公告等。
- **角色列表**　角色名称、角色标识、状态、备注、操作。
- **分配菜单权限**　el-tree树形多选组件，展示菜单层级结构，勾选分配。

#### 核心功能

- **功能描述**　用户通过账号和密码登录系统，系统根据用户角色展示不同的功能菜单。

- **可编辑字段**　手机号、邮箱、紧急联系人、紧急联系电话。

**用户管理（管理员）**

- **功能描述**　系统管理员对用户进行增删改查操作。
- **批量导出**　支持将用户列表导出为 Excel 文件。

**楼栋概览**

- **功能描述**　以卡片或列表形式展示各楼栋的入住概况。
- **展示信息**　楼栋名称、总房间数、已入住房间数、空房间数、入住率。

- **数据字段**　床位编号（如：1号床、2号床）、所属房间、床位状态（空闲 / 已占用 / 损坏）。

**入住登记**

- **系统自动校验**　学生是否已有住宿、床位是否空闲。
- **入住记录字段**　学生信息、房间信息、床位号、入住时间、办理人。

- **调宿记录字段**　学生信息、原房间信息、新房间信息、调宿原因、调宿时间、办理人。

- **查询条件**　学号、姓名、楼栋、房间号、操作类型（入住/退宿/调宿）、时间范围。

- **功能描述**　宿舍管理员处理学生提交的报修申请。

- **功能描述**　宿管对宿舍房间进行卫生检查并记录评分。

- **功能描述**　按时间段统计各房间的卫生评分排名。

**离开登记**

- **操作**　在来访记录中点击"离开登记"，系统自动记录离开时间。
- **超时提醒**　超过预计离开时间仍未登记离开的，系统标记为"超时未离开"。

- **查询条件**　来访人姓名、被访学生、楼栋、时间范围、状态（在访/已离开/超时未离开）。

- **功能描述**　管理员或宿管发布宿舍相关公告通知。

- **展示方式**　公告列表，置顶公告排在前面，按发布时间倒序。

- **展示信息**　公告标题、总推送人数、已读人数、未读人数、阅读率。

- **记录内容**　操作人、操作时间、操作类型、操作内容、IP 地址。

- **备份记录**　显示历史备份列表（备份时间、文件大小、操作人）。

#### 业务流程与规则

后端FileServiceImpl接收文件，生成按日期目录+UUID重命名的存储路径。

#### 系统设计

**数据库核心实体**

- **check_in（入住记录表）**　存储入住/退宿/调宿记录。
- **hygiene_check（卫生检查表）**　存储卫生检查评分记录。
- **notice_read（公告阅读记录表）**　存储公告阅读状态。
- **backup_record（备份记录表）**　存储数据备份记录。
- **system_config（系统配置表）**　存储系统配置参数。

## 界面截图

[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/01.jpg)
[![演示视频 00:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/02.jpg)

[![演示视频 00:55](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/03.jpg)
[![演示视频 01:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/04.jpg)

[![演示视频 02:04](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-109/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-109」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
