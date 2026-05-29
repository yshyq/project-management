# 运维项目管理系统开发文档

## 1. 项目摘要

建设一个运维项目管理系统，用于统一管理客户、项目、产品、部署记录、项目版本、Bug/需求支持、通用更新、凭证信息、负责人流转和权限审批。

系统第一版采用 **Python + FastAPI 微服务架构**，使用 **应用级加密** 管理账号、密码、Token 等敏感凭证。系统重点解决运维经理对客户项目全生命周期信息的集中管理问题，并确保交付、研发、项目经理、运维和管理员在不同权限范围内协同处理项目任务。

### 1.1 核心业务规则

- 一个客户可包含多个项目。
- 一个项目可同时包含多个产品，创建或编辑项目时支持产品多选。
- 一个项目内的多个产品实际部署在同一个平台上。
- 版本按项目统一维护，不按单个产品分别维护。
- 运维部署完成后，同步记录项目版本、服务镜像版本、平台地址、远程方式、账号密码、数据库连接信息等。
- 部署支持、Bug、需求创建时，系统按配置自动带出默认研发负责人、默认运维负责人。
- 默认负责人可自己处理，也可转办给具体处理人。
- Bug 和需求支持允许研发驳回。
- 凭证权限申请通过后长期有效，不自动过期。
- 管理员可主动回收已授权的凭证查看权限。

### 1.2 推荐技术栈

- 后端：Python 3.12 + FastAPI
- 数据库：PostgreSQL 或 MySQL
- ORM：SQLAlchemy 2.x
- 数据迁移：Alembic
- 缓存与异步任务：Redis + Celery
- 服务通信：REST API，后续可扩展事件消息
- 前端：Vue 3 或 React
- 鉴权：JWT + RBAC
- 加密：AES-GCM 应用级加密
- 日志：结构化操作日志 + 审计日志

## 2. 角色与权限

### 2.1 默认角色

| 角色 | 说明 |
|---|---|
| 交付 | 提交部署支持、Bug、需求，查看与自己相关的项目和任务 |
| 研发 | 处理分配给自己或自己负责产品相关的 Bug、需求、通用更新 |
| 项目经理 | 查看所有项目基本信息，不默认查看敏感凭证 |
| 运维 | 查看所有项目详情和凭证，处理部署与更新 |
| 运维管理员 | 审批凭证权限、回收权限、管理运维配置 |
| 系统管理员 | 管理用户、角色、菜单、系统配置 |

### 2.2 权限模型

系统采用以下权限组合：

- RBAC 角色权限：控制菜单、按钮、接口能力。
- 项目数据权限：控制用户可查看哪些客户和项目。
- 任务数据权限：控制交付、研发、运维可查看与自己相关或分配给自己的任务。
- 凭证明文权限：控制用户是否可查看完整账号密码。
- 权限申请审批：普通用户申请额外项目权限或凭证明文权限。
- 权限回收：管理员可主动回收已授权权限。
- 审计日志：记录审批、回收、查看凭证、转办、驳回、版本更新等关键行为。

### 2.3 凭证查看规则

- 凭证默认加密存储。
- 列表和详情默认脱敏展示。
- 普通用户查看明文必须提交申请。
- 运维管理员审批通过后生成凭证查看权限。
- 凭证查看权限长期有效，不自动过期。
- 管理员可随时回收凭证查看权限。
- 每次查看、复制、审批、驳回、回收都必须写入审计日志。

## 3. 核心业务模块

### 3.1 客户项目管理

用于维护客户、项目、产品关联、项目统一版本、平台地址、远程方式、数据库信息和账号密码等运维信息。

核心能力：

- 客户新增、编辑、停用。
- 项目新增、编辑、归档。
- 项目选择所属客户。
- 项目多选关联产品。
- 项目维护当前版本。
- 项目维护默认运维负责人。
- 产品维护默认研发负责人。
- 项目维护平台地址、远程方式、数据库连接和其他运维信息。

主要对象：

- Customer
- Project
- Product
- ProjectProductRelation
- ProjectOpsInfo
- ProjectServiceVersion

### 3.2 部署支持管理

用于管理交付提出部署支持，运维部署并同步记录版本和运维信息的流程。

流程：

1. 交付创建部署支持单。
2. 系统根据项目自动带出默认运维负责人。
3. 运维负责人接单。
4. 运维负责人选择自己处理，或转办给具体处理人。
5. 运维执行部署。
6. 部署完成后，运维同步记录项目版本、服务镜像版本、平台地址、远程方式、账号密码、数据库连接信息等。
7. 系统更新项目当前版本和服务版本。
8. 交付确认完成。

状态：

- 待受理
- 已转办
- 待部署
- 部署中
- 待交付确认
- 已完成
- 已驳回
- 已取消

### 3.3 Bug 与需求支持

用于管理交付提交 Bug 或需求，研发处理或驳回，运维执行更新的流程。

流程：

1. 交付创建 Bug/需求支持。
2. 提交时选择项目和影响产品。
3. 系统根据项目和影响产品自动带出默认研发负责人、默认运维负责人。
4. 研发负责人接单。
5. 研发负责人选择自己处理，或转办给具体研发处理人。
6. 研发可处理或驳回。
7. 研发驳回时必须填写驳回原因。
8. 研发处理完成后填写修复说明、目标版本、涉及服务和镜像版本。
9. 系统生成项目更新单。
10. 运维负责人接单，可自己处理或转办给具体运维处理人。
11. 运维更新完成后，系统自动更新项目版本和服务镜像版本。
12. 交付确认或系统归档。

状态：

- 待研发受理
- 已转办
- 研发处理中
- 研发已驳回
- 待运维更新
- 运维更新中
- 待交付确认
- 已完成
- 已取消

### 3.4 通用 Bug 更新支持

用于研发针对公司产品的通用 Bug 发起统一更新支持，并自动识别受影响项目。

流程：

1. 研发创建通用更新支持单。
2. 研发填写影响产品、影响项目版本范围、目标版本、涉及服务和镜像版本。
3. 系统扫描所有项目。
4. 系统判断项目是否包含受影响产品。
5. 系统判断项目当前版本是否命中影响版本规则。
6. 命中的项目自动生成项目更新单。
7. 每个更新单自动带出项目默认运维负责人。
8. 运维负责人自己处理或转办给具体处理人。
9. 运维完成更新后，系统更新项目版本和服务镜像版本。

版本匹配能力：

- 精确版本：`v1.2.3`
- 版本范围：`>=1.2.0, <1.3.5`
- 多版本列表：`1.2.1, 1.2.2, 1.2.3`

### 3.5 凭证管理

凭证范围：

- 远程连接方式。
- 平台登录地址。
- 平台账号密码。
- 数据库 IP、端口、账号、密码。
- 服务器账号密码。
- API Token。
- 其他敏感备注。

安全要求：

- 数据库存储密文，不保存明文密码。
- 使用 AES-GCM 加密敏感字段。
- 加密密钥通过环境变量或配置中心提供。
- 页面展示时默认脱敏。
- 明文查看必须校验权限。
- 明文查看、复制、审批、驳回、回收均记录审计日志。

## 4. 负责人和转办规则

### 4.1 默认负责人

- 项目配置默认运维负责人。
- 产品配置默认研发负责人。
- 如果一个项目关联多个产品，提交 Bug/需求时必须选择影响产品。
- 系统根据影响产品匹配默认研发负责人。
- 系统根据项目匹配默认运维负责人。
- 如果未选择产品或未配置负责人，单据进入待分配状态。
- 待分配单据由运维管理员、研发负责人或系统管理员手动分配。

### 4.2 转办规则

- 当前负责人可以转办给同角色或具备处理权限的用户。
- 转办必须填写转办原因。
- 转办后，当前处理责任转移给新处理人。
- 原负责人保留可见权限。
- 每次转办记录操作日志。
- 单据列表必须区分“默认负责人”和“当前处理人”。

### 4.3 通用字段

适用于部署支持单、Bug/需求单、项目更新单：

- `default_dev_owner_id`
- `default_ops_owner_id`
- `current_handler_id`
- `current_handler_role`
- `transfer_reason`
- `transferred_by`
- `transferred_at`

## 5. 微服务划分

### 5.1 用户权限服务

职责：

- 用户管理。
- 角色管理。
- 菜单权限。
- 项目数据权限。
- 权限申请。
- 权限审批。
- 权限回收。
- 登录认证。

接口：

- `POST /auth/login`
- `GET /users`
- `POST /roles`
- `POST /permission-requests`
- `POST /permission-requests/{id}/approve`
- `POST /permission-requests/{id}/reject`
- `POST /permissions/{id}/revoke`

### 5.2 客户项目服务

职责：

- 客户管理。
- 项目管理。
- 产品管理。
- 项目产品多选关联。
- 项目版本管理。
- 项目运维信息管理。
- 项目服务版本管理。

接口：

- `POST /customers`
- `POST /projects`
- `PUT /projects/{id}/products`
- `PUT /projects/{id}/version`
- `PUT /projects/{id}/ops-info`
- `GET /projects/{id}`

### 5.3 部署支持服务

职责：

- 部署支持单。
- 运维接单。
- 运维转办。
- 部署记录。
- 交付确认。
- 部署后版本和凭证同步。

接口：

- `POST /deployment-requests`
- `POST /deployment-requests/{id}/accept`
- `POST /deployment-requests/{id}/transfer`
- `POST /deployment-requests/{id}/deploy`
- `POST /deployment-requests/{id}/confirm`

### 5.4 研发支持服务

职责：

- Bug 单。
- 需求单。
- 研发受理。
- 研发转办。
- 研发驳回。
- 修复版本提交。

接口：

- `POST /issues`
- `POST /issues/{id}/assign`
- `POST /issues/{id}/transfer`
- `POST /issues/{id}/reject`
- `POST /issues/{id}/dev-update`

### 5.5 更新单服务

职责：

- 项目更新单。
- 通用更新支持单。
- 影响版本匹配。
- 自动生成项目更新单。
- 运维更新。
- 项目版本自动更新。

接口：

- `POST /common-update-supports`
- `POST /common-update-supports/{id}/scan`
- `POST /common-update-supports/{id}/generate-orders`
- `POST /project-update-orders/{id}/transfer`
- `POST /project-update-orders/{id}/complete`

### 5.6 凭证服务

职责：

- 凭证加密。
- 凭证脱敏。
- 凭证查看申请。
- 凭证审批。
- 凭证明文查看。
- 凭证权限回收。
- 凭证访问审计。

接口：

- `POST /credentials`
- `GET /credentials?project_id=`
- `POST /credentials/{id}/view-requests`
- `POST /credential-view-requests/{id}/approve`
- `POST /credential-view-requests/{id}/reject`
- `POST /credential-permissions/{id}/revoke`
- `GET /credentials/{id}/secret`

### 5.7 审计日志服务

职责：

- 操作日志。
- 凭证访问日志。
- 转办日志。
- 权限日志。
- 版本变更日志。

接口：

- `GET /audit-logs`
- `GET /audit-logs/projects/{id}`
- `GET /audit-logs/credentials`
- `GET /audit-logs/transfers`

## 6. 关键数据模型

### 6.1 Customer

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| customer_name | varchar | 客户名称 |
| customer_code | varchar | 客户编码 |
| contact_name | varchar | 联系人 |
| contact_phone | varchar | 联系电话 |
| status | varchar | 状态 |
| created_at | datetime | 创建时间 |
| updated_at | datetime | 更新时间 |

### 6.2 Project

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| customer_id | bigint | 客户 ID |
| project_name | varchar | 项目名称 |
| project_code | varchar | 项目编码 |
| platform_url | varchar | 平台地址 |
| current_version | varchar | 项目当前版本 |
| environment | varchar | 环境 |
| default_ops_owner_id | bigint | 默认运维负责人 |
| status | varchar | 状态 |
| remark | text | 备注 |

### 6.3 Product

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| product_name | varchar | 产品名称 |
| product_code | varchar | 产品编码 |
| default_dev_owner_id | bigint | 默认研发负责人 |
| status | varchar | 状态 |

### 6.4 ProjectProductRelation

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| project_id | bigint | 项目 ID |
| product_id | bigint | 产品 ID |

### 6.5 ProjectOpsInfo

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| project_id | bigint | 项目 ID |
| remote_method | varchar | 远程方式 |
| platform_url | varchar | 平台地址 |
| database_host | varchar | 数据库 IP |
| database_port | int | 数据库端口 |
| encrypted_database_username | text | 加密数据库账号 |
| encrypted_database_password | text | 加密数据库密码 |
| encrypted_extra_json | text | 加密扩展信息 |
| updated_by | bigint | 更新人 |
| updated_at | datetime | 更新时间 |

### 6.6 ProjectServiceVersion

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| project_id | bigint | 项目 ID |
| service_name | varchar | 服务名称 |
| image_name | varchar | 镜像名称 |
| image_version | varchar | 镜像版本 |
| service_version | varchar | 服务版本 |
| updated_by | bigint | 更新人 |
| updated_at | datetime | 更新时间 |

### 6.7 DeploymentRequest

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| project_id | bigint | 项目 ID |
| request_user_id | bigint | 提交人 |
| default_ops_owner_id | bigint | 默认运维负责人 |
| current_handler_id | bigint | 当前处理人 |
| title | varchar | 标题 |
| description | text | 描述 |
| target_version | varchar | 目标版本 |
| status | varchar | 状态 |

### 6.8 IssueRequest

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| project_id | bigint | 项目 ID |
| affected_product_id | bigint | 影响产品 ID |
| type | varchar | 类型：Bug 或需求 |
| priority | varchar | 优先级 |
| title | varchar | 标题 |
| description | text | 描述 |
| delivery_user_id | bigint | 交付提交人 |
| default_dev_owner_id | bigint | 默认研发负责人 |
| default_ops_owner_id | bigint | 默认运维负责人 |
| current_handler_id | bigint | 当前处理人 |
| status | varchar | 状态 |
| reject_reason | text | 驳回原因 |
| fix_description | text | 修复说明 |
| target_version | varchar | 目标版本 |

### 6.9 CommonUpdateSupport

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| title | varchar | 标题 |
| description | text | 描述 |
| affected_product_ids | json | 影响产品 ID 列表 |
| affected_version_rule | varchar | 影响版本规则 |
| target_version | varchar | 目标版本 |
| service_update_payload | json | 服务镜像更新内容 |
| dev_owner_id | bigint | 研发负责人 |
| status | varchar | 状态 |

### 6.10 ProjectUpdateOrder

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| source_type | varchar | 来源类型 |
| source_id | bigint | 来源 ID |
| project_id | bigint | 项目 ID |
| default_ops_owner_id | bigint | 默认运维负责人 |
| current_handler_id | bigint | 当前处理人 |
| status | varchar | 状态 |
| target_version | varchar | 目标版本 |
| update_payload | json | 更新内容 |
| completed_at | datetime | 完成时间 |

### 6.11 Credential

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| project_id | bigint | 项目 ID |
| credential_type | varchar | 凭证类型 |
| name | varchar | 凭证名称 |
| url | varchar | 地址 |
| host | varchar | 主机 |
| port | int | 端口 |
| username_masked | varchar | 脱敏账号 |
| encrypted_username | text | 加密账号 |
| encrypted_secret | text | 加密密码或 Token |
| encrypted_extra_json | text | 加密扩展字段 |
| created_by | bigint | 创建人 |
| updated_by | bigint | 更新人 |

### 6.12 CredentialPermission

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| credential_id | bigint | 凭证 ID |
| user_id | bigint | 被授权用户 |
| granted_by | bigint | 授权人 |
| granted_at | datetime | 授权时间 |
| revoked_by | bigint | 回收人 |
| revoked_at | datetime | 回收时间 |
| status | varchar | 状态：active 或 revoked |

### 6.13 TransferRecord

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigint | 主键 |
| biz_type | varchar | 业务类型 |
| biz_id | bigint | 业务 ID |
| from_user_id | bigint | 转出人 |
| to_user_id | bigint | 转入人 |
| transfer_reason | text | 转办原因 |
| created_at | datetime | 创建时间 |

## 7. 核心接口约定

### 7.1 通用响应

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

### 7.2 通用错误码

| 错误码 | 说明 |
|---|---|
| 0 | 成功 |
| 400 | 请求参数错误 |
| 401 | 未登录或 Token 无效 |
| 403 | 无权限 |
| 404 | 资源不存在 |
| 409 | 状态冲突 |
| 500 | 系统异常 |

### 7.3 部署完成接口示例

`POST /deployment-requests/{id}/deploy`

请求体：

```json
{
  "target_version": "v1.2.3",
  "platform_url": "https://example.customer.com",
  "remote_method": "VPN + SSH",
  "service_versions": [
    {
      "service_name": "api-service",
      "image_name": "registry.example.com/api-service",
      "image_version": "v1.2.3",
      "service_version": "v1.2.3"
    }
  ],
  "ops_info": {
    "database_host": "10.0.0.10",
    "database_port": 5432,
    "database_username": "db_user",
    "database_password": "secret"
  }
}
```

处理要求：

- 加密保存数据库账号密码。
- 更新项目当前版本。
- 更新服务镜像版本。
- 写入部署记录。
- 写入版本变更审计日志。

### 7.4 Bug/需求研发驳回接口示例

`POST /issues/{id}/reject`

请求体：

```json
{
  "reject_reason": "问题无法复现，请补充日志和截图"
}
```

处理要求：

- 驳回原因必填。
- 状态更新为 `研发已驳回`。
- 写入操作日志。

### 7.5 转办接口示例

`POST /issues/{id}/transfer`

请求体：

```json
{
  "to_user_id": 10086,
  "transfer_reason": "该模块由指定研发负责"
}
```

处理要求：

- 校验当前用户是否为当前处理人或管理员。
- 校验接收人是否具备处理权限。
- 更新当前处理人。
- 写入转办记录。
- 写入审计日志。

### 7.6 凭证查看接口示例

`GET /credentials/{id}/secret`

处理要求：

- 校验用户是否为运维、运维管理员，或拥有有效凭证查看权限。
- 返回明文前写入审计日志。
- 返回结果只包含当前凭证明文，不批量返回多个凭证明文。

## 8. 关键业务校验

### 8.1 项目产品校验

- 项目至少关联一个产品。
- 项目可关联多个产品。
- Bug/需求提交时，影响产品必须属于该项目已关联产品。
- 通用更新匹配时，项目必须包含任意一个受影响产品。

### 8.2 版本更新校验

- 项目只维护一个当前版本。
- 部署完成、运维更新完成时才允许更新项目版本。
- 研发提交更新时只填写目标版本，不直接修改项目版本。
- 项目版本变更必须记录操作人、来源单据和变更时间。

### 8.3 负责人校验

- 部署支持单创建时，根据项目默认运维负责人填充。
- Bug/需求单创建时，根据影响产品默认研发负责人和项目默认运维负责人填充。
- 默认负责人缺失时，单据进入待分配状态。
- 转办接收人必须具备对应角色或处理权限。

### 8.4 凭证安全校验

- 凭证明文字段不得出现在普通列表接口。
- 明文字段只允许在专用接口按单条凭证返回。
- 明文查看前必须校验权限。
- 明文查看后必须写入审计日志。
- 回收权限后，用户不可继续查看明文。

## 9. 测试计划

### 9.1 功能测试

- 一个客户创建多个项目。
- 一个项目多选多个产品。
- 项目统一维护当前版本。
- 运维部署完成后同步记录版本、地址、账号密码。
- 部署支持单自动带出默认运维负责人。
- Bug/需求单自动带出默认研发负责人和默认运维负责人。
- 负责人可自己处理，也可转办给具体处理人。
- 研发可驳回 Bug/需求并填写原因。
- 通用更新按影响产品和项目版本自动生成更新单。
- 管理员可审批凭证权限。
- 管理员可回收凭证权限。

### 9.2 权限测试

- 交付只能查看相关项目和任务。
- 研发只能查看自己负责或分配给自己的任务。
- 项目经理可查看所有项目基本信息。
- 运维可查看所有项目详情和凭证。
- 普通用户无审批不能查看凭证明文。
- 权限回收后不可继续查看凭证明文。

### 9.3 安全测试

- 数据库不保存明文密码。
- 凭证明文接口必须鉴权。
- 凭证查看、复制、审批、回收必须写审计日志。
- 转办、驳回、版本更新必须写操作日志。
- 越权访问项目、任务、凭证应被拒绝。

### 9.4 流程测试

- 部署支持完整流转。
- 部署后同步项目版本和凭证信息。
- Bug/需求研发驳回流程。
- Bug/需求研发处理到运维更新流程。
- 单据负责人转办流程。
- 通用更新匹配并生成多个项目更新单。
- 项目更新完成后项目版本自动更新。

## 10. 开发任务拆分

### 10.1 第一阶段：基础工程

- 创建 FastAPI 微服务基础模板。
- 建立统一响应结构。
- 建立统一异常处理。
- 建立 JWT 鉴权。
- 建立数据库连接和迁移机制。
- 建立审计日志基础模型。

### 10.2 第二阶段：客户项目服务

- 客户管理。
- 项目管理。
- 产品管理。
- 项目产品多选关联。
- 项目版本维护。
- 项目运维信息维护。
- 项目服务版本维护。

### 10.3 第三阶段：用户权限服务

- 用户管理。
- 角色管理。
- 权限管理。
- 项目数据权限。
- 权限申请。
- 权限审批。
- 权限回收。

### 10.4 第四阶段：部署支持服务

- 部署支持单创建。
- 默认运维负责人匹配。
- 运维接单。
- 运维转办。
- 部署完成。
- 部署后同步版本和运维信息。
- 交付确认。

### 10.5 第五阶段：研发支持服务

- Bug/需求创建。
- 默认研发负责人匹配。
- 默认运维负责人匹配。
- 研发接单。
- 研发转办。
- 研发驳回。
- 研发提交更新版本。

### 10.6 第六阶段：更新单服务

- 项目更新单生成。
- 项目更新单转办。
- 运维完成更新。
- 更新完成后自动更新项目版本。
- 通用更新支持单。
- 影响版本规则匹配。
- 自动生成项目更新单。

### 10.7 第七阶段：凭证服务

- 凭证加密保存。
- 凭证脱敏展示。
- 凭证查看申请。
- 凭证审批。
- 凭证明文查看。
- 凭证权限回收。
- 凭证访问审计。

### 10.8 第八阶段：联调与验收

- 核心接口联调。
- 权限联调。
- 凭证安全测试。
- 流程测试。
- 审计日志检查。
- 验收问题修复。

## 11. 验收标准

第一版完成标准：

- 可维护客户、项目、产品和项目版本。
- 项目支持多选关联产品。
- 项目可统一维护平台地址、远程方式、账号密码、数据库等运维信息。
- 部署完成后运维可同步记录版本和凭证信息。
- 部署支持、Bug、需求支持可自动带出默认负责人。
- 负责人可自己处理或转办。
- Bug/需求研发可处理或驳回。
- 通用更新可按影响产品和项目版本自动生成项目更新单。
- 凭证加密存储，查看需审批。
- 凭证权限不自动过期，管理员可回收。
- 核心操作有审计日志。
- 角色权限和项目数据权限生效。
- 核心接口具备测试用例。

## 12. 明确假设

- 默认采用 Python + FastAPI 微服务架构。
- 默认第一版使用应用级加密。
- 默认项目只维护一个当前版本。
- 默认一个项目可关联多个产品，多个产品部署在同一平台。
- 默认项目配置运维负责人，产品配置研发负责人。
- 默认 Bug/需求提交时选择影响产品，用于匹配研发负责人。
- 默认负责人可以转办，转办后当前处理人承担处理责任。
- 默认凭证权限审批通过后长期有效。
- 默认管理员可主动回收凭证权限。
- 默认不做自动部署流水线，只记录和管理运维更新过程。
