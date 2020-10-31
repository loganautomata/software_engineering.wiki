# API接口

## 用户登录接口

### 请求URL

- `/token`

### 请求方式

- POST

### 参数

| 参数名     | 必选 | 类型   | 说明     |
| ---------- | ---- | ------ | -------- |
| username   | 是   | string | 用户名   |
| password   | 是   | string | 密码     |

### 返回示例

#### 成功实例

```json
{
    "code": 10,
    "message": "登录成功",
    "data": {
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJodHRwczpcL1wvYXBpLmxvZ2FucmVuLnh5eiIsInN1YiI6Imh0dHBzOlwvXC90ZXN0LmxvZ2FucmVuLnh5eiIsImlhdCI6MTYwMzU1MDIzOCwiZXhwIjoxNjAzNTUxNDM4LCJuYmYiOjE2MDM1NTAyNDEsImRhdGEiOiJOaWVyIn0.fspdMjP5dn7FiECDHVsDeafQwrtwc6Xd-e07taLDn0EpqSdQMM1TALmBkbebKpaNPou1At-rN6hXPj7IyvQp-4zOfDfKB7wIeECvoeasWgDb7LB5gPBm_kjuHxzo7jptQo7TAqp0_5dCjxzIX61-DQ5nWoKTuZ7XL1cOQC58XTJUFPbXP4J4NvixwVMPOtbKOSOxqIlFETjRDov8kmkXOfDvftBwf8k1KRPkGjWqx2webKUqnnOa0E8zy8_ge_5RuSDTGNe9Wer62rtn8udMCCe5Gll_-U7CV1RfTyKeDFS0OCjd-xVlwt8P6oqXdrJjcvQ06Y_z83I8083mL-f33Q",
        "last_login_ipv4": "香港中西區香港",
        "last_login_time": "2020-10-24 21:11:54"
    }
}
```

#### 失败实例

```json
{
    "code": 11,
    "message": "密码或用户名错误",
    "data": false
}
```

### 返回参数说明

| 参数名          | 类型   | 说明                 |
| :-------------- | :----- | -------------------- |
| last_login_ip   | string | 上次登录的IP地址归属 |
| last_login_time | stirng | 上次登录时间归属     |

### 备注

防止他人窃取Token后登录, 用户异地登录后无权限修改, 删除. 需再次登录重新输入密码和用户名才可执行操作.

## 用户退出接口

### 请求URL

- `/token/{username}`

### 请求方式

- DELETE

### 参数

| 参数名 | 必选 | 类型 | 说明 |
| ------ | ---- | ---- | ---- |
| N/A    | N/A  | N/A  | N/A  |

### 返回示例

#### 成功实例

```json
{
    "code": 207,
    "message": "退出成功",
    "data": true
}
```

#### 失败实例

```json
{
    "code": 400,
    "message": "Token过期",
    "data": false
}
```

### 返回参数说明

| 参数名 | 类型 | 说明 |
| :----- | :--- | ---- |
| N/A    | N/A  | N/A  |

### 备注

需要在请求头中附上Token.

## 用户注册接口

### 请求URL

- `/user`

### 请求方式

- POST

### 参数

| 参数名     | 必选 | 类型   | 说明     |
| ---------- | ---- | ------ | -------- |
| username   | 是   | string | 用户名   |
| password   | 是   | string | 密码     |
| passwordRe | 是   | string | 重复密码 |

### 返回示例

#### 成功实例

```json
{
    "code": 201,
    "message": "注册成功",
    "data": true
}
```

#### 失败实例

```json
{
    "code": 400,
    "message": "用户名重复",
    "data": false
}
```

### 返回参数说明

| 参数名 | 类型 | 说明 |
| :----- | :--- | ---- |
| N/A    | N/A  | N/A  |

### 备注

用户名和密码格式是否正确由后端判断, 不符合时会返回不同的错误信息.

## 用户删除接口

### 请求URL

- `/user/{username}`

### 请求方式

- DELETE

### 参数

| 参数名 | 必选 | 类型 | 说明 |
| ------ | ---- | ---- | ---- |
| N/A    | N/A  | N/A  | N/A  |

### 返回示例

#### 成功实例

```json
{
    "code": 207,
    "message": "注销成功",
    "data": true
}
```

#### 失败实例

```json
{
    "code": 403,
    "message": "用户名与Token不对应",
    "data": false
}
```

### 返回参数说明

| 参数名 | 类型 | 说明 |
| :----- | :--- | ---- |
| N/A    | N/A  | N/A  |

### 备注

需要在请求头中附上用户的Token, 此操作非软删除不可恢复.

## 用户信息更新接口

### 请求URL

- `/user/{username}`

### 请求方式

- PUT

### 参数

|   参数名   |  必选  | 类型   | 说明     |
| :--------: | :----: | ------ | -------- |
|  username  | 非必选 | string | 用户名   |
|  password  | 非必选 | string | 密码     |
| passwordRe | 非必选 | string | 重复密码 |

### 返回示例

#### 成功实例

```json
{
    "code": 200,
    "message": "更新成功",
    "data": true
}
```

#### 失败实例

```json
{
    "code": 403,
    "message": "用户名与Token不对应",
    "data": false
}
```

### 返回参数说明

| 参数名 | 类型 | 说明 |
| :----: | :--- | ---- |
|  N/A   | N/A  | N/A  |

### 备注

需要在请求头中附上用户的Token, 更新密码需要password和passwordRe参数, 仍然由服务端判断格式是否正确.

## 用户信息获取接口

### 请求URL

- `/user/{username}`

### 请求方式

- GET

### 参数

|   参数名   |            必选            |  类型  |   说明   |
| :--------: | :------------------------: | :----: | :------: |
|  username  |           非必选           | string |  用户名  |
|  password  |           非必选           | string |   密码   |
| passwordRe | 非必选(选择password后必选) | string | 重复密码 |

### 返回示例

#### 成功实例

```json
{
    "code": 200,
    "message": "用户信息",
    "data": {
        "username": "Nier",
        "status": 0,
        "create_time": "2020-10-24 21:02:59",
        "last_login_time": "2020-10-25 12:46:03",
        "last_login_ipv4": "34.92.211.163"
    }
}
```

#### 失败实例

```json
{
    "code": 403,
    "message": "用户名与Token不对应",
    "data": false
}
```

### 返回参数说明

|     参数名      |  类型   |         说明         |
| :-------------: | :-----: | :------------------: |
|    username     | string  |        用户名        |
|     status      | tinyint |      用户状态码      |
|   create_time   | stirng  |     用户创建时间     |
|  last_login_ip  | string  | 上次登录的IP地址归属 |
| last_login_time | stirng  |   上次登录时间归属   |

### 备注

需要在请求头中附上用户的Token, 用户状态码0表示正常1表示异常登录处于封禁状态.

## 文档说明

### 服务器API地址

`https://api.loganren.xyz/course`

### 版本号

`v0.5`

### 调用接口说明

- request请求必须是JSON格式.
- 所有API调用均可跨域访问.
- 调用需要用户权限的接口必须在请求头Authorzation字段中加入access_token作为权限验证. 为了减少请求次数以及方便前端编码, 未使用refresh_token作为刷新access_token的方式, 使用access_token到期刷新机制. 每个access_token的存活周期为20min, 到期失效, 但过期后20min中内为刷新时间, 服务器中收到到期Token后会在响应头Authorzation字段中加入新的access_token返回给前端. 每个过期access_token仅有一次更新机会.

## 数据字典

### 用户表

| 字段            | 类型            | 空   | 默认 | 注释                   |
| :-------------- | :-------------- | :--- | ---- | ---------------------- |
| id              | bigint unsigned | 否   |      | 主键                   |
| username        | varchar(13)     | 否   |      | 唯一索引, 用户名       |
| password        | char(60)        | 否   |      | 密码                   |
| status          | tinyint         | 否   | 0    | 用户状态 0:正常 1:异常 |
| create_time     | int unsigned    | 否   |      | 创建账号时间           |
| last_login_time | int unsigned    | 否   |      | 上次登录时间           |
| last_login_ipv4 | int unsigned    | 否   |      | 上次登录IP             |

### 课程表

| 字段        | 类型            | 空   | 默认 | 注释             |
| :---------- | :-------------- | :--- | ---- | ---------------- |
| id          | bigint unsigned | 否   |      | 主键             |
| course_id   | bigint unsigned | 否   |      | 唯一索引, 课程ID |
| coursename  | varchar(13)     | 否   |      | 课程名           |
| teachername | varchar(13)     | 否   |      | 教师名           |
| score       | int             | 否   |      | 课程评分         |

### 评分表

| 字段        | 类型            | 空   | 默认 | 注释             |
| :---------- | :-------------- | :--- | ---- | ---------------- |
| id          | bigint unsigned | 否   |      | 主键             |
| course_id   | bigint unsigned | 否   |      | 外键, 评分课程ID |
| username    | varchar(13)     | 否   |      | 外键, 评分用户名 |
| score       | int             | 否   |      | 评分             |
| create_time | int unsigned    | 否   |      | 评分时间         |

## 备注

前往[我的文档](https://wiki.loganren.xyz/#/API/Course/)可获得更好的阅读体验.

### 长期有效的测试Token

|     用户名      |  密码  |         AccesssToken       |
| :-------------: | :-----: | :------------------: |
|    Sagiri     | kawaiiimouto  |        eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJodHRwczpcL1wvYXBpLmxvZ2FucmVuLnh5eiIsImF1ZCI6Imh0dHBzOlwvXC90ZXN0LmxvZ2FucmVuLnh5eiIsImlhdCI6MTYwMzk0NjMxOCwiZXhwIjoxNjA2NTM4MzE4LCJuYmYiOjE2MDM5NDYzMjEsInN1YiI6ImNvdXJzZSIsImRhdGEiOiJTYWdpcmkifQ.fQWVMgb9wuNj0ToX7moMnCOgef9sOBZ45_okA1Mp0UeMHsMgEZbQZZvxEqKhAD08vSzip3PlLV3ebAcA4nJupZ7Q6ZBBgi9pt_clsyt4Go_0hXMnkn-RQw4HTJQ6TZ1Q2RazhFpyEjIxJ_qmq-0sS6C5gnMg8XbNEKxuWuNdgpu8XisvezW6bArhI3FmS3lLpBtdP1DUBFPuWjyRJpiyodB9iPq1TQK7Q3zpdWdZunZAI-61FfUTkOKc4xaspnXy7wtqsdK5DAXQ3ndLS-dJvXkE95YjyJZXBwVjhubOAfhXB4wiPlsu6ekO40-Q9o6fH9J8zyefbonhQsciId8-bA        |
|     Nier      |TypeENumber2|eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJodHRwczpcL1wvYXBpLmxvZ2FucmVuLnh5eiIsImF1ZCI6Imh0dHBzOlwvXC90ZXN0LmxvZ2FucmVuLnh5eiIsImlhdCI6MTYwMzk0NjU5NCwiZXhwIjoxNjA2NTM4NTk0LCJuYmYiOjE2MDM5NDY1OTcsInN1YiI6ImNvdXJzZSIsImRhdGEiOiJOaWVyIn0.rLnmiTcL6cvxgLXNYqBud2z1eCmYFG-NZ7VKAVi5al1vrYJnRS_wTxdBeQigIQrXdhhQ5IrQ2mofd-riG1K7n-H12hDoFY6ZJ-PQUMZ_9kuvUGht1BbteqNubKyOLShCJxbvlLpkZLPXP1zHmVtLQ1F0LALQ9Ix243lCaUYyUndGFsJyYn79EQFfn3EzP3ThyTcbnCdkA_fAWibdGMRA5Vwi1F5rLkHDVr2FtCNljVUjaZvSNdsccvdqkKBLVNPRbjjAm4uc0tTNQ0l_rQRoywi-79bdterbqu_Tc70pVjjdd09Yi4ySvPD5bZYui--TumGsDQ7GQhRrdqkeG8sYxg| 
