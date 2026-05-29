# NPS 多租户系统 - 数据库设计文档

## 总体设计原则

1. **多租户隔离**：所有表都包含 `tenant_id` 字段作为分区键
2. **数据完整性**：关键字段添加 NOT NULL 约束
3. **审计追踪**：记录创建/修改时间和操作者
4. **性能优化**：关键字段添加索引
5. **可扩展性**：支持 SQLite 升级到 PostgreSQL

---

## 数据库 Schema

### 1. 租户表 (tenants)

```sql
CREATE TABLE tenants (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE,              -- 租户名称
    code TEXT NOT NULL UNIQUE,              -- 租户代码 (URL安全)
    description TEXT,                       -- 租户描述
    status INTEGER DEFAULT 1,               -- 1:活跃 0:禁用
    max_clients INTEGER DEFAULT 100,        -- 最大客户端数
    max_users INTEGER DEFAULT 50,           -- 最大用户数
    storage_limit INTEGER DEFAULT 1000,     -- 存储限制 (MB)
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    created_by TEXT,                        -- 创建者
    CONSTRAINT tenant_status_valid CHECK (status IN (0, 1))
);

CREATE INDEX idx_tenants_code ON tenants(code);
CREATE INDEX idx_tenants_status ON tenants(status);
```

---

### 2. 用户表 (users)

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tenant_id INTEGER NOT NULL,
    username TEXT NOT NULL,
    email TEXT NOT NULL,
    password_hash TEXT NOT NULL,            -- 加密存储密码
    real_name TEXT,
    phone TEXT,
    avatar_url TEXT,
    role TEXT NOT NULL DEFAULT 'user',      -- admin, manager, user, viewer
    status INTEGER DEFAULT 1,               -- 1:活跃 0:禁用
    last_login DATETIME,
    failed_login_count INTEGER DEFAULT 0,   -- 连续失败登录次数
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER,
    UNIQUE(tenant_id, username),
    UNIQUE(tenant_id, email),
    FOREIGN KEY(tenant_id) REFERENCES tenants(id) ON DELETE CASCADE,
    CONSTRAINT user_role_valid CHECK (role IN ('admin', 'manager', 'user', 'viewer')),
    CONSTRAINT user_status_valid CHECK (status IN (0, 1))
);

CREATE INDEX idx_users_tenant ON users(tenant_id);
CREATE INDEX idx_users_tenant_username ON users(tenant_id, username);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_status ON users(status);
```

---

### 3. NPS 客户端表 (nps_clients)

```sql
CREATE TABLE nps_clients (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tenant_id INTEGER NOT NULL,
    client_id TEXT NOT NULL,                -- 客户端唯一标识 (UUID)
    client_name TEXT NOT NULL,
    secret_key TEXT NOT NULL,               -- 认证密钥 (加密存储)
    platform TEXT,                          -- linux, windows, macos, arm
    version TEXT,                           -- 客户端版本
    description TEXT,
    status INTEGER DEFAULT 0,               -- 0:离线 1:在线 2:连接中 3:认证中
    last_online DATETIME,
    last_check_in DATETIME,
    cpu_usage REAL,                         -- CPU 使用率 (%)
    memory_usage REAL,                      -- 内存使用率 (%)
    ip_address TEXT,                        -- 客户端 IP
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER,
    UNIQUE(tenant_id, client_id),
    FOREIGN KEY(tenant_id) REFERENCES tenants(id) ON DELETE CASCADE,
    FOREIGN KEY(created_by) REFERENCES users(id),
    CONSTRAINT client_status_valid CHECK (status IN (0, 1, 2, 3))
);

CREATE INDEX idx_clients_tenant ON nps_clients(tenant_id);
CREATE INDEX idx_clients_tenant_status ON nps_clients(tenant_id, status);
CREATE INDEX idx_clients_client_id ON nps_clients(client_id);
```

---

### 4. NPS 隧道表 (nps_tunnels)

```sql
CREATE TABLE nps_tunnels (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tenant_id INTEGER NOT NULL,
    client_id INTEGER NOT NULL,             -- 关联的客户端 (FK)
    tunnel_name TEXT NOT NULL,
    tunnel_type TEXT NOT NULL,              -- tcp, udp, http, https, socks5
    description TEXT,
    
    -- TCP/UDP 隧道字段
    local_ip TEXT,                          -- 本地服务 IP
    local_port INTEGER,                     -- 本地服务端口
    remote_port INTEGER,                    -- 服务端绑定端口 (TCP/UDP)
    
    -- HTTP(S) 隧道字段
    custom_domains TEXT,                    -- 逗号分隔的域名列表 (JSON存储)
    web_username TEXT,                      -- HTTP 基本认证用户名
    web_password TEXT,                      -- HTTP 基本认证密码 (加密)
    
    -- 通用字段
    bandwidth_limit INTEGER DEFAULT 0,      -- 带宽限制 (KB/s, 0=无限)
    status INTEGER DEFAULT 1,               -- 1:启用 0:禁用
    is_public INTEGER DEFAULT 0,            -- 0:私有 1:公开（允许匿名访问）
    config_json TEXT,                       -- 扩展配置 JSON
    
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    created_by INTEGER,
    
    UNIQUE(tenant_id, client_id, tunnel_name),
    FOREIGN KEY(tenant_id) REFERENCES tenants(id) ON DELETE CASCADE,
    FOREIGN KEY(client_id) REFERENCES nps_clients(id) ON DELETE CASCADE,
    FOREIGN KEY(created_by) REFERENCES users(id),
    CONSTRAINT tunnel_type_valid CHECK (tunnel_type IN ('tcp', 'udp', 'http', 'https', 'socks5')),
    CONSTRAINT tunnel_status_valid CHECK (status IN (0, 1))
);

CREATE INDEX idx_tunnels_tenant ON nps_tunnels(tenant_id);
CREATE INDEX idx_tunnels_client ON nps_tunnels(client_id);
CREATE INDEX idx_tunnels_tenant_status ON nps_tunnels(tenant_id, status);
CREATE INDEX idx_tunnels_type ON nps_tunnels(tunnel_type);
```

---

### 5. 流量统计表 (nps_traffic_stats)

```sql
CREATE TABLE nps_traffic_stats (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tenant_id INTEGER NOT NULL,
    tunnel_id INTEGER NOT NULL,
    stats_date DATE NOT NULL,               -- 统计日期
    stats_hour INTEGER,                     -- 统计小时 (0-23, NULL表示日总计)
    
    inbound_bytes INTEGER DEFAULT 0,        -- 入站流量 (字节)
    outbound_bytes INTEGER DEFAULT 0,       -- 出站流量 (字节)
    total_connections INTEGER DEFAULT 0,    -- 连接总数
    active_connections INTEGER DEFAULT 0,   -- 活跃连接数
    failed_connections INTEGER DEFAULT 0,   -- 失败连接数
    
    avg_latency REAL DEFAULT 0,             -- 平均延迟 (ms)
    max_latency REAL DEFAULT 0,             -- 最大延迟 (ms)
    
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(tenant_id, tunnel_id, stats_date, stats_hour),
    FOREIGN KEY(tenant_id) REFERENCES tenants(id) ON DELETE CASCADE,
    FOREIGN KEY(tunnel_id) REFERENCES nps_tunnels(id) ON DELETE CASCADE
);

CREATE INDEX idx_traffic_tenant ON nps_traffic_stats(tenant_id);
CREATE INDEX idx_traffic_tunnel ON nps_traffic_stats(tunnel_id);
CREATE INDEX idx_traffic_date ON nps_traffic_stats(stats_date);
CREATE INDEX idx_traffic_tenant_date ON nps_traffic_stats(tenant_id, stats_date);
```

---

### 6. 审计日志表 (audit_logs)

```sql
CREATE TABLE audit_logs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    tenant_id INTEGER NOT NULL,
    user_id INTEGER,                        -- 操作者，可为NULL（系统操作）
    action TEXT NOT NULL,                   -- create, update, delete, login, logout
    resource_type TEXT NOT NULL,            -- tenant, user, client, tunnel, config
    resource_id TEXT,                       -- 被操作的资源ID
    resource_name TEXT,                     -- 被操作的资源名称
    old_value TEXT,                         -- 修改前的值 (JSON)
    new_value TEXT,                         -- 修改后的值 (JSON)
    ip_address TEXT,
    user_agent TEXT,
    status TEXT,                            -- success, failure
    error_message TEXT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    
    FOREIGN KEY(tenant_id) REFERENCES tenants(id) ON DELETE CASCADE,
    FOREIGN KEY(user_id) REFERENCES users(id) ON DELETE SET NULL,
    CONSTRAINT action_valid CHECK (action IN ('create', 'update', 'delete', 'login', 'logout', 'export')),
    CONSTRAINT resource_type_valid CHECK (resource_type IN ('tenant', 'user', 'client', 'tunnel', 'config')),
    CONSTRAINT status_valid CHECK (status IN ('success', 'failure'))
);

CREATE INDEX idx_audit_tenant ON audit_logs(tenant_id);
CREATE INDEX idx_audit_user ON audit_logs(user_id);
CREATE INDEX idx_audit_resource ON audit_logs(resource_type, resource_id);
CREATE INDEX idx_audit_created ON audit_logs(created_at);
CREATE INDEX idx_audit_tenant_created ON audit_logs(tenant_id, created_at);
```

---

## 迁移规则：NPS 原始数据 → SQLite

### 原始数据格式（NPS conf.json）

```json
{
  "clients": [
    {
      "id": "client_001",
      "name": "Server A",
      "vkey": "secret_key_123"
    }
  ],
  "tunnels": [
    {
      "id": 1,
      "client_id": "client_001",
      "tunnel_name": "SSH Tunnel",
      "type": "tcp",
      "local_ip": "127.0.0.1",
      "local_port": 22,
      "remote_port": 6000
    }
  ]
}
```

### 迁移映射

| NPS 字段 | 映射到 SQLite 表 | 映射到字段 | 备注 |
|---------|-----------------|----------|------|
| clients[].id | nps_clients | client_id | 保持不变 |
| clients[].name | nps_clients | client_name | 保持不变 |
| clients[].vkey | nps_clients | secret_key | 加密存储 |
| tunnels[].type | nps_tunnels | tunnel_type | 保持不变 |
| tunnels[].local_ip | nps_tunnels | local_ip | 保持不变 |
| tunnels[].local_port | nps_tunnels | local_port | 保持不变 |
| tunnels[].remote_port | nps_tunnels | remote_port | 保持不变 |
| custom_domains[...] | nps_tunnels | custom_domains | JSON 格式存储 |

---

## 性能优化建议

### 1. 索引策略
- 所有带有 `tenant_id` 的查询都应该使用复合索引 `(tenant_id, status)`
- 常见过滤字段需要单独索引
- 定期分析索引使用情况

### 2. 查询优化
- 避免 SELECT *，只查询需要的列
- 对大量数据进行分页查询
- 使用连接查询而非多次查询

### 3. 存储优化
- 定期清理过期的流量统计数据
- 归档旧的审计日志
- 定期 VACUUM 数据库文件

### 4. 备份策略
- 每日增量备份
- 每周完全备份
- 保留至少 7 天的备份

---

## 数据一致性检查

定期运行以下检查：

```sql
-- 检查孤立的客户端（对应的租户已删除）
SELECT * FROM nps_clients 
WHERE tenant_id NOT IN (SELECT id FROM tenants);

-- 检查孤立的隧道
SELECT * FROM nps_tunnels 
WHERE tenant_id NOT IN (SELECT id FROM tenants)
OR client_id NOT IN (SELECT id FROM nps_clients);

-- 检查孤立的用户
SELECT * FROM users 
WHERE tenant_id NOT IN (SELECT id FROM tenants);
```
