# 需求规格说明书

## 需求概述

...

## 系统功能需求

### 数据字典

#### 用户表

| 字段            | 类型            | 空   | 默认 | 注释                   |
| :-------------- | :-------------- | :--- | ---- | ---------------------- |
| id              | bigint unsigned | 否   |      | 主键                   |
| username        | varchar(13)     | 否   |      | 唯一索引, 用户名       |
| password        | char(60)        | 否   |      | 密码                   |
| status          | tinyint         | 否   | 0    | 用户状态 0:正常 1:异常 |
| create_time     | int unsigned    | 否   |      | 创建账号时间           |
| last_login_time | int unsigned    | 否   |      | 上次登录时间           |
| last_login_ipv4 | int unsigned    | 否   |      | 上次登录IP             |

#### 课程表

| 字段        | 类型            | 空   | 默认 | 注释             |
| :---------- | :-------------- | :--- | ---- | ---------------- |
| id          | bigint unsigned | 否   |      | 主键             |
| course_id   | bigint unsigned | 否   |      | 唯一索引, 课程ID |
| coursename  | varchar(13)     | 否   |      | 课程名           |
| teachername | varchar(13)     | 否   |      | 教师名           |
| score       | int             | 否   |      | 课程评分         |

#### 评分表

| 字段        | 类型            | 空   | 默认 | 注释             |
| :---------- | :-------------- | :--- | ---- | ---------------- |
| id          | bigint unsigned | 否   |      | 主键             |
| course_id   | bigint unsigned | 否   |      | 外键, 评分课程ID |
| username    | varchar(13)     | 否   |      | 外键, 评分用户名 |
| score       | int             | 否   |      | 评分             |
| create_time | int unsigned    | 否   |      | 评分时间         |

### 数据流分析

数据流图截图发我.

### ER图

截图发我.

## 性能需求

...

## 安全性需求

使用SSL/TLS加密传输, 使用CDN隐藏源站. ...

## 项目规划

### 项目进度甘特图

```mermaid
gantt
title 软件工程项目进度
dateFormat YYYY-MM-DD
section 后端API
Token API : active, 2020-10-26, 14d
用户 API : 14d
课程 API : 14d
评分评论 API : 14d
section 登录, 注册页
登录, 注册页 : active, 2020-10-26, 14d
前端逻辑 : 14d
CSS美化 :　14d
section 用户信息页
用户信息页 : active, 2020-10-26, 14d
前端逻辑 : 14d
CSS美化 : 14d
section 首页
首页 : active, 2020-10-26, 14d
前端逻辑 : 14d
CSS美化 : 14d
section 课程详情页
课程详情页 : active, 2020-10-26, 14d
前端逻辑 : 14d
CSS美化 : 14d
```

### 项目分工

| 项目任务     | 负责人    | 备注                  |
| ------------ | --------- | --------------------- |
| 后端API      | 任金山    |                       |
| 登录, 注册页 | 曹梦晴    | token存储在cookie里面 |
| 用户信息页   | 李梦杰    |                       |
| 首页         | 李菲      |                       |
| 课程详情页   | 王鹏 彭睿 |                       |