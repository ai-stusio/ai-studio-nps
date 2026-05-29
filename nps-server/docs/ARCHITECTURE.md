# NPS 多租户系统架构设计

## 系统概述

将 NPS（内网穿透代理服务器）从单用户系统升级为多租户 SaaS 平台，集成 Vben Admin 作为管理后台。

## 核心设计原则

### 1. 数据隔离
- **逻辑隔离**: 所有数据表都包含 `tenant_id` 字段作为分区键
- **查询隔离**: 每个查询都包含 `WHERE tenant_id = ?` 条件
- **权限隔离**: 用户只能访问所属租户的数据

### 2. 可扩展性
- 支持从 SQLite 升级到 PostgreSQL
- 微服务化设计，便于未来拆分
- 模块化 API 设计

### 3. 安全性
- JWT 令牌认证，包含租户信息
- 审计日志追踪所有操作
- 加密存储敏感信息
- SQL 参数化防止注入

## 技术栈

| 层级 | 技术 | 版本 |
|------|------|------|
| 后端框架 | Go + Gin | 1.21 + v1.9 |
| 数据库 | SQLite | 3.x |
| ORM | GORM | v1.25 |
| 认证 | JWT | github.com/golang-jwt/jwt/v4 |

## 系统部署图

```
┌─────────────────────────────────────────────────────────────┐
│                     Vben Admin 前端                         │
│          (Vue 3 + TypeScript + Naive UI)                   │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTP/HTTPS
                     │
┌────────────────────▼────────────────────────────────────────┐
│                  Go Backend (Gin)                           │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  API 层 (Router)                                     │  │
│  │  - 认证 | 租户管理 | 客户端 | 隧道配置              │  │
│  └──────────────┬───────────────────────────────────────┘  │
│  ┌──────────────▼───────────────────────────────────────┐  │
│  │  中间件层 (Middleware)                               │  │
│  │  - JWT 认证 | 多租户隔离 | 审计日志 | 错误处理       │  │
│  └──────────────┬───────────────────────────────────────┘  │
│  ┌──────────────▼───────────────────────────────────────┐  │
│  │  业务逻辑层 (Service)                                │  │
│  │  - Auth | Tenant | User | Client | Tunnel | Audit    │  │
│  └──────────────┬───────────────────────────────────────┘  │
│  ┌──────────────▼───────────────────────────────────────┐  │
│  │  数据库访问层 (Repository/GORM)                      │  │
│  └──────────────┬───────────────────────────────────────┘  │
│  ┌──────────────▼───────────────────────────────────────┐  │
│  │  工具层 (Utils)                                      │  │
│  │  - JWT | Crypto | Validation | Logger               │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│              SQLite 数据库                                  │
│  (可升级到 PostgreSQL)                                      │
│                                                            │
│  核心表:                                                   │
│  - tenants | users | nps_clients | nps_tunnels            │
│  - nps_traffic_stats | audit_logs                          │
└─────────────────────────────────────────────────────────────┘
```

## 多租户隔离策略

### 租户层级
```
┌─ Tenant 1 (Organization A)
│  ├─ User 1 (Admin)
│  ├─ User 2 (Manager)
│  ├─ NPS Client 1
│  │  ├─ TCP Tunnel (Port 6000)
│  │  └─ HTTP Tunnel (Domain A)
│  └─ NPS Client 2
│     └─ HTTPS Tunnel (Domain B)
│
├─ Tenant 2 (Organization B)
│  ├─ User 3 (Admin)
│  ├─ NPS Client 3
│  │  └─ TCP Tunnel (Port 6001)
│  └─ ...
│
└─ Tenant 3 (Individual)
   └─ ...
```

## 权限模型

```
租户权限矩阵:
┌────────────────┬─────────┬──────────┬────────┐
│ 操作项          │ Admin   │ Manager  │ Viewer │
├────────────────┼─────────┼──────────┼────────┤
│ 创建客户端      │ ✓       │ ✓        │ ✗      │
│ 删除客户端      │ ✓       │ ✓        │ ✗      │
│ 修改客户端配置  │ ✓       │ ✓        │ ✗      │
│ 创建隧道        │ ✓       │ ✓        │ ✗      │
│ 修改隧道        │ ✓       │ ✓        │ ✗      │
│ 删除隧道        │ ✓       │ ✓        │ ✗      │
│ 查看流量统计    │ ✓       │ ✓        │ ✓      │
│ 查看审计日志    │ ✓       │ ✗        │ ✗      │
│ 管理用户        │ ✓       │ ✗        │ ✗      │
│ 修改租户设置    │ ✓       │ ✗        │ ✗      │
└────────────────┴─────────┴──────────┴────────┘
```

## API 端点设计

### 认证相关
```
POST   /api/v1/auth/login           # 用户登录
POST   /api/v1/auth/register        # 注册（如启用）
POST   /api/v1/auth/logout          # 登出
GET    /api/v1/auth/me              # 获取当前用户信息
POST   /api/v1/auth/refresh         # 刷新令牌
```

### 租户管理 (仅管理员)
```
GET    /api/v1/tenants              # 列出所有租户（超级管理）
POST   /api/v1/tenants              # 创建租户
GET    /api/v1/tenants/:id          # 获取租户详情
PUT    /api/v1/tenants/:id          # 更新租户
DELETE /api/v1/tenants/:id          # 删除租户
```

### 用户管理
```
GET    /api/v1/users                # 列出租户内所有用户
POST   /api/v1/users                # 创建用户
GET    /api/v1/users/:id            # 获取用户详情
PUT    /api/v1/users/:id            # 更新用户
DELETE /api/v1/users/:id            # 删除用户
```

### NPS 客户端管理
```
GET    /api/v1/clients              # 列出租户的所有客户端
POST   /api/v1/clients              # 注册新客户端
GET    /api/v1/clients/:id          # 获取客户端详情
PUT    /api/v1/clients/:id          # 更新客户端
DELETE /api/v1/clients/:id          # 删除客户端
GET    /api/v1/clients/:id/status   # 获取客户端实时状态
```

### NPS 隧道配置
```
GET    /api/v1/tunnels              # 列出租户的所有隧道
POST   /api/v1/tunnels              # 创建隧道
GET    /api/v1/tunnels/:id          # 获取隧道详情
PUT    /api/v1/tunnels/:id          # 更新隧道
DELETE /api/v1/tunnels/:id          # 删除隧道
GET    /api/v1/tunnels/:id/status   # 获取隧道实时状态
```

### 流量统计
```
GET    /api/v1/traffic/stats        # 获取流量统计数据
GET    /api/v1/traffic/stats/:id    # 获取特定隧道的统计
```

### 审计日志 (仅 Admin)
```
GET    /api/v1/audit-logs           # 列出审计日志
GET    /api/v1/audit-logs/:id       # 获取详情
```

## 扩展计划

### 短期 (1-2月)
- SQLite 基础多租户
- 完整的 RBAC 权限系统
- Vben Admin 前端集成

### 中期 (3-6月)
- 升级到 PostgreSQL
- 引入 Redis 缓存层
- WebSocket 实时通知
- OpenAPI 文档生成

### 长期 (6月+)
- 微服务拆分
- 消息队列 (RabbitMQ/Kafka)
- 流量分析和报表系统
- 客户端 SDK 多语言支持
