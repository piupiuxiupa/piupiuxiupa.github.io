---
title: PostgreSQL 部署、集群搭建与日常使用完全教程
date: 2026-12-15 10:39:56
tags: [postgresql, database, 运维, 集群]
categories: Posts
excerpt: PostgreSQL 14~19 全链路教程：四种安装部署方式、关键参数逐项详解、流复制主从与 Patroni 高可用集群搭建、DDL/DML/JSONB/逻辑复制日常用法、备份恢复与 PITR、性能调优清单和监控排错。
---

> 覆盖：安装部署 → 基础配置 → 集群搭建（主从流复制 / Patroni 高可用）→ 日常使用 → 备份恢复 → 性能调优
> 适用版本：PostgreSQL 14 ~ 19（示例以 17/18 为主，差异处会标注；PG 19 于 2026-11-19 刚发布）
> 环境：Ubuntu / Debian / CentOS，Linux 为主

---

## 目录

1. [概述与版本选择](#1-概述与版本选择)
2. [安装部署](#2-安装部署)
3. [基础配置详解](#3-基础配置详解)
4. [集群搭建：流复制主从架构](#4-集群搭建流复制主从架构)
5. [集群搭建：Patroni 自动故障转移](#5-集群搭建patroni-自动故障转移)
6. [具体使用方法：日常操作](#6-具体使用方法日常操作)
7. [用户与权限管理](#7-用户与权限管理)
8. [备份与恢复](#8-备份与恢复)
9. [性能调优](#9-性能调优)
10. [监控与排错](#10-监控与排错)
11. [常用扩展](#11-常用扩展)

---

## 1. 概述与版本选择

PostgreSQL 是功能最强大的开源关系型数据库，核心特性：

- MVCC 多版本并发控制，读写不互斥
- 丰富的索引类型：B-tree、GIN、GiST、SP-GiST、BRIN、Hash
- 完善的 JSON/JSONB 支持，可当文档库用
- 扩展生态（PostGIS、pgvector、CITEXT 等）
- 物化视图、窗口函数、CTE、逻辑复制、并行查询

### 版本建议（截至 2026-12）

| 版本 | 发布时间 | 建议 |
|------|----------|------|
| 19 | 2026-11 | 最新大版本：REPACK 命令、逻辑复制序列同步、WAIT FOR LSN 备库读己写、并行 autovacuum。刚发布，生产可再观望 2~3 个小版本 |
| 18 | 2025-09 | **新项目首选**：异步 I/O（AIO）子系统、skip scan、uuidv7()、虚拟生成列、OAuth 认证、RETURNING OLD/NEW，已沉淀一年足够稳 |
| 17 | 2024-09 | 稳定选择（增量备份、逻辑复制改进），生产广泛使用 |
| 16 | 2023-09 | 老项目主力，支持到 2028-11 |
| 15 | 2022-10 | 支持到 2027-11 |
| ≤14 | — | 14 已 EOL（2026-11），13 及更早更早，务必升级 |

### 18 / 19 值得关注的变化

**PG 18（2025-09）**：
- **异步 I/O 子系统**：`io_method` 改为 worker/io_uring 等，顺序扫描、bitmap scan、vacuum 显著提速，SSD 环境收益明显
- **Skip scan**：复合 B-tree 索引前导列缺失时也能用上索引
- `uuidv7()`：时间有序 UUID，做主键不再随机散布
- 虚拟生成列（读取时计算，默认生成列方式）
- OAuth 2.0 认证；`RETURNING` 支持 `OLD`/`NEW`
- pg_upgrade 保留统计信息，大版本升级不再需要全库 ANALYZE

**PG 19（2026-11）**：
- **REPACK 命令**：不锁读写（CONCURRENTLY）回收表空间、重排数据
- **WAIT FOR LSN**：备库读之前等待复制到指定位点，解决"写主读从"的读到旧数据问题，不用上同步复制
- **逻辑复制大改进**：wal_level=replica 即可开逻辑复制（免重启）、支持序列值复制
- **并行 autovacuum + 优先级调度**：按 wraparound 紧迫度评分调度，不再按 pg_class 顺序排队
- pg_plan_advice / pg_stash_advice：干预查询计划器的新工具
- 外键检查、规划执行多处性能优化

**选型经验**：没有特殊依赖，新项目直接上 **18**（稳且收益大）；追新或重度 SSD/大表场景可以等 PG 19 出几个小版本后上。老项目升级路径：`pg_upgrade`（18+ 还保留统计信息，升级后不用全库 ANALYZE）。

---

## 2. 安装部署

### 2.1 Ubuntu / Debian（官方 PGDG 源，推荐）

系统自带源版本旧，用 PGDG 官方源装最新版：

```bash
# 安装签名密钥
sudo apt install -y curl ca-certificates
sudo install -d /usr/share/postgresql-common/pgdg
sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc \
  https://www.postgresql.org/media/keys/ACCC4CF8.asc

# 添加源
sudo sh -c 'echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] \
  https://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" \
  > /etc/apt/sources.list.d/pgdg.list'

sudo apt update
sudo apt install -y postgresql-18 postgresql-client-18

# 多版本共存时指定默认版本
sudo pg_wrapper --set 18 postgres
```

Debian/Ubuntu 的包安装后会自动初始化集群（`/etc/postgresql/18/main`）并用 systemd 管理，服务名带版本号：

```bash
sudo systemctl status postgresql@18-main
sudo -u postgres psql        # 免密进入
```

### 2.2 CentOS / RHEL / Rocky

```bash
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm
# EL8 把 EL-9 换成 EL-8，EL9 同理
sudo dnf -qy module disable postgresql     # 禁用系统内置模块流
sudo dnf install -y postgresql18-server

sudo /usr/pgsql-18/bin/postgresql-18-setup initdb   # 初始化数据目录
sudo systemctl enable --now postgresql-18
```

### 2.3 Docker 部署（单机/测试）

```bash
# 单实例
docker run -d --name pg18 \
  -e POSTGRES_PASSWORD=*** \
  -e POSTGRES_USER=admin \
  -p 5432:5432 \
  -v /data/pgdata:/var/lib/postgresql/data \
  postgres:18

# 带常用配置
docker run -d --name pg18 \
  -e POSTGRES_PASSWORD=*** \
  -p 5432:5432 \
  -v /data/pgdata:/var/lib/postgresql/data \
  postgres:18 \
  -c shared_buffers=2GB \
  -c effective_cache_size=8GB \
  -c max_connections=500
```

数据持久化在挂载卷里，容器删了数据不丢。生产建议直接用官方镜像 + 外部卷，或者上 Patroni（第 5 节）做高可用。

### 2.4 源码编译（定制场景）

```bash
# 依赖
sudo apt install -y build-essential libreadline-dev zlib1g-dev \
  libssl-dev libxml2-dev libxslt1-dev libicu-dev

# 编译安装
wget https://ftp.postgresql.org/pub/source/v18.7/postgresql-18.7.tar.bz2
tar xjf postgresql-18.7.tar.bz2 && cd postgresql-18.7
./configure --prefix=/usr/local/postgresql-18.7 \
  --with-openssl --with-libxml --with-libxslt --with-icu
make -j$(nproc) && sudo make install

# 初始化并启动
sudo useradd -m -s /bin/bash postgres
sudo -u postgres /usr/local/postgresql-18.7/bin/initdb -D /data/pg18/data
sudo -u postgres /usr/local/postgresql-18.7/bin/pg_ctl \
  -D /data/pg18/data -l /var/log/postgresql.log start
```

---

## 3. 基础配置详解

配置文件位置（以 Debian/Ubuntu 为例）：

```
/etc/postgresql/18/main/postgresql.conf   # 主配置
/etc/postgresql/18/main/pg_hba.conf       # 客户端认证
```

### 3.1 postgresql.conf 关键参数

```ini
# ---------- 连接 ----------
listen_addresses = '*'            # 监听地址，'*' 全部，生产建议指定内网 IP
port = 5432
max_connections = 200             # 按内存和负载定，配合 pgbouncer 可放宽

# ---------- 内存 ----------
shared_buffers = 4GB              # 经验值：物理内存 25%
effective_cache_size = 12GB       # 估算 OS cache + shared_buffers，约 60~75% 内存
work_mem = 32MB                   # 排序/哈希操作每节点可用内存，注意是"每个操作每个节点"
maintenance_work_mem = 512MB      # VACUUM/CREATE INDEX 用
huge_pages = try                  # 大 shared_buffers 时开大页

# ---------- WAL 与复制 ----------
wal_level = replica               # 逻辑复制用 logical
max_wal_senders = 10              # 每个从库 + pg_basebackup 各占一个
wal_keep_size = 1GB               # 保留多少 WAL 供从库追赶
hot_standby = on                  # 备库可查询

# ---------- 写入与检查点 ----------
wal_buffers = 64MB
checkpoint_timeout = 15min        # 高峰写入多可调大
max_wal_size = 4GB                # 触发 checkpoint 的 WAL 量
min_wal_size = 1GB
checkpoint_completion_target = 0.9

# ---------- 日志 ----------
logging_collector = on
log_directory = 'log'
log_min_duration_statement = 500  # 记录慢于 500ms 的语句（排错神器）
log_line_prefix = '%m [%p] %u@%d %a '
log_checkpoints = on
log_lock_waits = on
log_temp_files = 0

# ---------- 统计 ----------
track_io_timing = on
track_indexes_usage = on          # PG15+，找没用过的索引

# ---------- 查询调优 ----------
random_page_cost = 1.1            # SSD 必调（默认 4 是按机械盘设计的）
effective_io_concurrency = 200    # SSD 调大
```

### 3.2 pg_hba.conf（认证规则）

格式：`类型  数据库  用户  来源地址  认证方式`

```ini
# TYPE    DATABASE  USER      ADDRESS           METHOD
local     all       postgres                    peer            # 本机 unix socket，系统同名用户免密
local     all       all                         peer
host      all       all       127.0.0.1/32      scram-sha-256
host      all       all       ::1/128           scram-sha-256
host      rep       replicator  192.168.1.11/32 scram-sha-256   # 复制专用
host      appdb     appuser   10.0.1.0/24       scram-sha-256   # 应用网段
```

要点：

- **从上往下匹配，命中即止**；最后一行通常是 `host all all 0.0.0.0/0 reject`
- 复制连接建议单独建 `replicator` 用户 + `replication` 数据库权限
- 密码加密方式用 `scram-sha-256`（PG14+ 默认），别用 `md5` 和 `trust` 上生产
- 改完重载：`SELECT pg_reload_conf();` 或 `systemctl reload postgresql`

### 3.3 验证安装

```bash
sudo -u postgres psql -c "SELECT version();"
sudo -u postgres psql -c "SHOW shared_buffers;"
```

---

## 4. 集群搭建：流复制主从架构

最经典的架构：**1 主 N 从，流复制，备库可读**。本例：

| 节点 | IP | 角色 |
|------|-----|------|
| pg-01 | 192.168.1.10 | 主库 |
| pg-02 | 192.168.1.11 | 从库 |
| pg-03 | 192.168.1.12 | 从库 |

### 4.1 主库配置

```ini
# postgresql.conf
listen_addresses = '*'
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
wal_keep_size = 1GB
```

```bash
# 创建复制用户（主库执行）
sudo -u postgres psql
CREATE ROLE replicator WITH LOGIN REPLICATION PASSWORD '***';

# pg_hba.conf 加一行
# host  replication  replicator  192.168.1.11/32  scram-sha-256
# host  replication  replicator  192.168.1.12/32  scram-sha-256
```

### 4.2 从库配置

从库只需装同版本 PG，**不需要 initdb**，数据由主库拷贝：

```bash
# 停掉从库默认实例（Debian 方式，数据目录直接换掉）
sudo systemctl stop postgresql@18-main

# 用 pg_basebackup 从主库拉全量基础备份
sudo -u postgres /usr/lib/postgresql/18/bin/pg_basebackup \
  -h 192.168.1.10 -p 5432 -U replicator \
  -D /var/lib/postgresql/18/main \
  -R -X stream -P -c fast

# -R 自动生成 standby.signal 和连接信息
# -X stream 同步拉取 WAL
```

然后改从库的 `postgresql.conf`：

```ini
hot_standby = on
# 备库只读时防止误写
default_transaction_read_only = on
```

启动：

```bash
sudo systemctl start postgresql@18-main
```

### 4.3 验证复制状态

主库执行：

```sql
SELECT client_addr, state, sync_state,
       sent_lsn, write_lsn, flush_lsn, replay_lsn
FROM pg_stat_replication;
-- state 应为 streaming，sent_lsn 与 replay_lsn 接近
```

从库执行：

```sql
SELECT pg_is_in_recovery();   -- t 表示备库
-- 主库写入测试数据后，从库应能查到
```

### 4.4 复制槽（防止 WAL 被过早回收）

`wal_keep_size` 只兜底，长时间断连的从库会因 WAL 被回收而追不上。用物理复制槽：

```sql
-- 主库执行，槽名自定，每个从库一个
SELECT pg_create_physical_replication_slot('slot_pg02');
```

从库 `primary_conninfo` 里加 `slot_name=slot_pg02`（`-R` 生成的配置在 `postgresql.auto.conf`）。

**注意**：从库永久下线后必须 `SELECT pg_drop_replication_slot('slot_pg02');`，否则主库 WAL 无限堆积撑爆磁盘。

### 4.5 读写分离用法

- 备库默认只读（`pg_is_in_recovery() = t` 时禁止写）
- 应用层把读流量分发到备库（ProxySQL / PgBouncer + 多连接串 / 应用自己路由）
- 注意**复制延迟**：写后立即读可能读不到，用 `pg_stat_replication` 的 `replay_lsn` 差值或 `pg_last_wal_replay_lsn()` 判断延迟
- 延迟敏感的读（如登录后立刻查用户）走主库

### 4.6 故障手动切换（主库挂了）

```bash
# 选 replay 最新的从库提升为主
ssh pg-02 "sudo -u postgres /usr/lib/postgresql/18/bin/pg_ctl promote -D /var/lib/postgresql/18/main"
# 或 SQL：SELECT pg_promote();
```

提升后其他从库要改 `primary_conninfo` 指向新主再重启。自动化方案见下一节。

---

## 5. 集群搭建：Patroni 自动故障转移

生产推荐：**Patroni + etcd（或 Consul）**，自动选主、自动故障转移、备库自动重搭。

架构：3 台机器，每台跑 PostgreSQL + Patroni，etcd 集群（可以用 3 节点或独立部署）。

### 5.1 安装

```bash
# Patroni（以 pip 安装为例，也有各发行版包）
sudo apt install -y python3-pip
sudo pip3 install "patroni[etcd]"

# etcd（单机测试可省略，建议 3 节点集群）
# 参考 etcd 官方文档部署 3 节点
```

### 5.2 配置 /etc/patroni.yml（每台类似，改名字和 IP）

```yaml
scope: pg-cluster
namespace: /service/

restapi:
  listen: 192.168.1.10:8008
  connect_address: 192.168.1.10:8008

etcd3:
  hosts:
    - 192.168.1.10:2379
    - 192.168.1.11:2379
    - 192.168.1.12:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576   # 1MB，延迟超过此值不参与选主
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica
        max_wal_senders: 10
        max_replication_slots: 10
        hot_standby: 'on'
        synchronous_mode: 'off'
  initdb:
    - encoding: UTF8
    - data-checksums

pg_hba:
  - host replication replicator 192.168.1.0/24 scram-sha-256
  - host all all 192.168.1.0/24 scram-sha-256

postgresql:
  listen: 0.0.0.0:5432
  connect_address: 192.168.1.10:5432
  data_dir: /var/lib/postgresql/18/main
  bin_name: /usr/lib/postgresql/18/bin
  authentication:
    superuser:
      username: postgres
      password: postgres
    replication:
      username: replicator
      password: replicator

pg_rewind:
  username: postgres
  password: postgres
```

> Patroni 管理 data_dir，PG 的 postgresql.conf 里大部分参数由 Patroni 下发（DCS 里的 parameters），不要手改。

### 5.3 systemd 启动

```bash
sudo systemctl enable --now patroni
curl http://192.168.1.10:8008/primary   # 当前主库
curl http://192.168.1.10:8008/cluster   # 集群状态 JSON
```

### 5.4 运维要点

- **选主**：主库失联超过 ttl，Patroni 自动提升延迟最小的从库
- **应用连接**：用 Patroni 的 HAProxy/keepalived VIP，或连 `192.168.1.x:8008` 的 `/primary` 发现主库
- **维护模式**：`patronictl edit-config` 设 `maintenance: true` 防止维护时被选主
- **常用命令**：
  ```bash
  patronictl list                          # 集群总览
  patronictl switchover pg-cluster master  # 计划内切换
  patronictl restart pg-cluster member=pg-02
  patronictl reinit pg-cluster member=pg-02  # 重搭坏从库
  ```

其他方案对比：

| 方案 | 特点 |
|------|------|
| Patroni + etcd | 社区事实标准，自动 failover，Python 生态 |
| repmgr | 轻量，C 实现，配置简单，自动 failover 需脚本 |
| pgpool-II | 带连接池/负载均衡/读写分离，多一层组件 |
| 云 RDS | AWS RDS / 阿里云 RDS，免运维，自带主备切换 |

---

## 6. 具体使用方法：日常操作

### 6.1 连接方式

```bash
# psql 交互
psql -h 192.168.1.10 -p 5432 -U appuser -d appdb

# 连接串（应用）
postgresql://appuser:***@192.168.1.10:5432/appdb

# JDBC
jdbc:postgresql://192.168.1.10:5432/appdb

# Python (psycopg)
psycopg.connect("host=192.168.1.10 dbname=appdb user=appuser password=***

# pgAdmin / DBeaver 图形工具按需
```

### 6.2 psql 常用元命令

```
\l              列出所有数据库
\c appdb        切库
\dt             列出表
\dt schema.*    列出指定 schema 的表
\d users        看表结构
\d+ users       看表结构含存储信息
\du             列出角色
\dn             列出 schema
\di             列出索引
\x              展开/折叠显示（宽表必备）
\timing         显示语句耗时
\watch 2        每 2 秒重复执行上条命令
\i file.sql     执行脚本
\e              用编辑器编辑查询
```

### 6.3 库 / 表 / Schema 管理

```sql
-- 库
CREATE DATABASE appdb ENCODING 'UTF8' LC_COLLATE 'C' LC_CTYPE 'C' TEMPLATE template0;
CREATE DATABASE appdb OWNER appuser;

-- Schema（逻辑分组，一个库内多业务）
CREATE SCHEMA billing AUTHORIZATION appuser;

-- 表
CREATE TABLE users (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email       VARCHAR(255) NOT NULL UNIQUE,
    name        TEXT NOT NULL,
    profile     JSONB DEFAULT '{}',
    tags        TEXT[] DEFAULT '{}',
    meta        JSONB,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- 索引
CREATE INDEX idx_users_email ON users (email);
CREATE INDEX idx_users_profile ON users USING gin (profile);        -- JSONB
CREATE INDEX idx_users_created ON users (created_at DESC);
CREATE UNIQUE INDEX idx_users_name_lower ON users (lower(name));    -- 表达式索引

-- 分区表（大表必备）
CREATE TABLE events (
    id      BIGINT GENERATED ALWAYS AS IDENTITY,
    ts      TIMESTAMPTZ NOT NULL,
    payload JSONB
) PARTITION BY RANGE (ts);

CREATE TABLE events_2026q1 PARTITION OF events
    FOR VALUES FROM ('2026-01-01') TO ('2026-04-01');

-- 自动建分区（需要扩展或 cron 脚本）
-- pg_partman 扩展可自动管理

-- 物化视图
CREATE MATERIALIZED VIEW mv_daily_stats AS
SELECT date_trunc('day', ts) AS day, count(*) AS n
FROM events GROUP BY 1;
CREATE UNIQUE INDEX ON mv_daily_stats (day);
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_daily_stats;  -- 需唯一索引

-- 修改
ALTER TABLE users ADD COLUMN phone VARCHAR(32);
ALTER TABLE users RENAME COLUMN phone TO mobile;
ALTER TABLE users DROP COLUMN mobile;
ALTER TABLE events_2026q1 ADD COLUMN src TEXT;   -- 注意分区表加列会级联

-- 删除
DROP TABLE IF EXISTS tmp_audit;
DROP TABLE users CASCADE;    -- CASCADE 连依赖的视图/索引一起删，慎用
```

### 6.4 CRUD 与高级特性

```sql
-- 插入（冲突处理）
INSERT INTO users (email, name) VALUES ('a@b.com', 'Alice')
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name, updated_at = now()
RETURNING id;

-- UPSERT 批量
INSERT INTO users (email, name)
SELECT * FROM staging_users
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name;

-- JSONB 查询
SELECT * FROM users WHERE profile @> '{"vip": true}';       -- 包含
SELECT profile->'addr'->>'city' AS city FROM users;          -- 取字段
SELECT * FROM users WHERE profile->'tags' ? 'admin';         -- 数组含 key

-- 窗口函数
SELECT email, name,
       row_number() OVER (PARTITION BY substr(email, length(email)-4) ORDER BY created_at) AS rn,
       sum(id) OVER (ORDER BY created_at ROWS BETWEEN 3 PRECEDING AND CURRENT ROW) AS moving
FROM users;

-- CTE（含递归）
WITH RECURSIVE tree AS (
    SELECT id, name, parent_id, 1 AS depth
    FROM categories WHERE parent_id IS NULL
  UNION ALL
    SELECT c.id, c.name, c.parent_id, t.depth + 1
    FROM categories c JOIN tree t ON c.parent_id = t.id
)
SELECT * FROM tree;

-- 批量更新 + RETURNING 审计
UPDATE users SET tags = array_append(tags, 'promo')
WHERE created_at > '2026-01-01'
RETURNING id, tags;

-- 生成列 / 约束
ALTER TABLE users ADD CONSTRAINT email_ck CHECK (email ~ '^[^@]+@[^@]+$');
```

### 6.5 事务

```sql
BEGIN;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
  -- 报错自动回滚的话需要 SAVEPOINT 或客户端控制
COMMIT;
-- ROLLBACK;

-- 显式行锁
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;
-- 跳过被锁行（队列消费经典写法）
SELECT * FROM jobs WHERE status = 'pending'
ORDER BY id LIMIT 10 FOR UPDATE SKIP LOCKED;
```

隔离级别：默认 `READ COMMITTED`；`SERIALIZABLE` 用于强一致场景（会有序列化失败需重试）；`READ UNCOMMITTED` 等同 READ COMMITTED。

### 6.6 逻辑复制（跨版本/选表同步）

```sql
-- 主库
CREATE PUBLICATION pub1 FOR TABLE orders, customers;
-- 或 FOR ALL TABLES

-- 从库（订阅端）
CREATE SUBSCRIPTION sub1 CONNECTION 'host=192.168.1.10 dbname=appdb user=replicator password=***'
PUBLICATION pub1;
```

注意：订阅端表要先存在（同构），主键必须有（否则大表冲突解决很慢）；PG16+ 订阅端支持并行 apply。

---

## 7. 用户与权限管理

```sql
-- 角色（用户）
CREATE ROLE appuser LOGIN PASSWORD 'xxx';
CREATE ROLE readonly LOGIN PASSWORD 'xxx';
CREATE ROLE replicator LOGIN REPLICATION PASSWORD 'xxx';
CREATE ROLE app_owner NOLOGIN;          -- 组角色

-- 授权
GRANT app_owner TO appuser;

-- 库级权限
GRANT CONNECT ON DATABASE appdb TO appuser;
GRANT USAGE ON SCHEMA public TO appuser;

-- 表级权限
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO appuser;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO appuser;   -- 用 identity 可省

-- 默认权限（之后新建对象自动带）
ALTER DEFAULT PRIVILEGES IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO appuser;

-- 只读账号示例
GRANT CONNECT ON DATABASE appdb TO readonly;
GRANT USAGE ON SCHEMA public TO readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO readonly;

-- 回收
REVOKE DELETE ON users FROM appuser;

-- 行级安全（多租户）
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_setting('app.tenant_id')::int);
```

---

## 8. 备份与恢复

### 8.1 pg_dump 逻辑备份

```bash
# 整库
pg_dump -h 192.168.1.10 -U postgres -Fc -f appdb_$(date +%F).dump appdb
# -Fc 自定义格式，支持并行恢复和选择性恢复

# 纯 SQL
pg_dump -h 192.168.1.10 -U postgres appdb > appdb.sql

# 只备份结构 / 只数据
pg_dump --schema-only -f schema.sql appdb
pg_dump --data-only -f data.sql appdb

# 单表
pg_dump -t users appdb > users.sql

# 恢复
createdb appdb_new
pg_restore -j 4 -d appdb_new appdb_2026-12-15.dump   # -j 并行恢复
# 或
psql appdb_new < appdb.sql
```

### 8.2 物理备份：pg_basebackup + WAL 归档（PITR）

```bash
# 从库上做基础备份，减轻主库压力
pg_basebackup -h 192.168.1.10 -U replicator -D /backup/base_$(date +%F) \
  -X stream -c fast -F tar -z
```

WAL 归档（主库 postgresql.conf）：

```ini
archive_mode = on
archive_command = 'test ! -f /wal_archive/%f && cp %p /wal_archive/%f'
# 生产推荐 pgbackrest / barman，带校验、加密、并行、保留策略
```

PITR 恢复到指定时间点：

```ini
# 恢复用 postgresql.conf
restore_command = 'cp /wal_archive/%f %p'
recovery_target_time = '2026-12-15 10:30:00+08'
recovery_target_action = 'pause'
# PG12+ 用 standby.signal 或 recovery.signal 标记恢复模式
```

### 8.3 备份策略建议

| 层级 | 手段 | 频率 |
|------|------|------|
| 全量 | pg_basebackup（pgBackRest 增量） | 每周 |
| 增量 | WAL 归档 | 持续 |
| 逻辑 | pg_dump 关键小库 | 每日 |
| 验证 | 定期恢复演练 | 每月 |

> **没验证过恢复的备份等于没有备份。** 至少每季度做一次恢复演练。

---

## 9. 性能调优

### 9.1 先看指标再动手

```sql
-- 缓存命中率（低于 99% 考虑加内存或调参）
SELECT sum(heap_blks_hit) * 100.0 / sum(heap_blks_hit + heap_blks_read) AS hit_ratio
FROM pg_statio_user_tables;

-- 锁等待
SELECT pid, state, wait_event_type, wait_event, query
FROM pg_stat_activity WHERE wait_event IS NOT NULL;

-- 最耗时的语句（需 pg_stat_statements 扩展）
CREATE EXTENSION pg_stat_statements;
SELECT query, calls, mean_exec_time, total_exec_time
FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 20;

-- 表膨胀估计
SELECT relname, n_dead_tup, last_autovacuum
FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 20;

-- 没用过的索引
SELECT indexrelname, idx_scan FROM pg_stat_user_indexes
ORDER BY idx_scan LIMIT 20;   -- PG15+ 可开 track_indexes_usage 精确统计
```

### 9.2 EXPLAIN 读执行计划

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;
```

要点：

- `Seq Scan` 大表 = 缺索引或索引没被用
- `Bitmap Heap Scan` = 中等选择性的正常走法
- `Index Scan` = 走索引，看 `Rows` 估算与实际差距
- `Nested Loop` 外层行数大时爆炸 → 看统计信息是否过期
- `Buffers: shared hit/read` → hit 是缓存命中，read 是读磁盘
- `Rows removed by filter` 很大 → 过滤条件没走索引

### 9.3 常见调优清单

1. **统计信息**：`ANALYZE users;`，大表改完数据跑一下；`default_statistics_target` 调到 500
2. **索引**：WHERE/JOIN/ORDER BY 列建索引；复合索引注意列顺序（等值在前，范围在后）；覆盖索引 `INCLUDE`
3. **work_mem**：排序 spills to disk 时调大（看 `EXPLAIN ANALYZE` 的 `Sort Method: external disk`）
4. **VACUUM**：默认 autovacuum 够用，写密集表可单表调：
   ```sql
   ALTER TABLE orders SET (autovacuum_vacuum_scale_factor = 0.02);
   ```
5. **连接池**：连接数上千必上 **PgBouncer**（transaction 模式），省掉每连接一个进程的开销
6. **分区表**：单表过亿、按时间查询 → 分区 + 分区裁剪
7. **慢查询**：`log_min_duration_statement = 200` 抓出来逐个优化
8. **随机页成本**：SSD 必调 `random_page_cost = 1.1`
9. **PG 18+ 异步 I/O**：SSD/NVMe 环境把 `io_method` 设为 `worker`（默认）或 `io_uring`，顺序扫描和 vacuum 吞吐明显提升；`effective_io_concurrency` 配合调大

---

## 10. 监控与排错

### 10.1 关键系统视图

```sql
SELECT * FROM pg_stat_activity;             -- 当前连接
SELECT * FROM pg_stat_replication;          -- 复制状态
SELECT * FROM pg_stat_database;             -- 库级统计
SELECT * FROM pg_locks;                     -- 锁
SELECT pg_stat_progress_vacuum();           -- vacuum 进度（PG12+）
SELECT pg_stat_progress_create_index();     -- 建索引进度
```

### 10.2 排错套路

```sql
-- 谁被锁了 / 谁阻塞谁
SELECT blocked.pid AS blocked_pid, blocking.pid AS blocking_pid,
       blocked.query AS blocked_query, blocking.query AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_locks bl ON bl.pid = blocked.pid AND NOT bl.granted
JOIN pg_locks gl ON gl.locktype = bl.locktype
     AND gl.relation = bl.relation AND gl.granted
JOIN pg_stat_activity blocking ON blocking.pid = gl.pid;

-- 杀掉长查询
SELECT pg_cancel_backend(pid);    -- 温和取消
SELECT pg_terminate_backend(pid); -- 杀连接
```

### 10.3 监控方案

- **Prometheus + postgres_exporter + Grafana**：标准方案（Prometheus 侧的搭建可参考我之前写的 [Prometheus 监控保姆级教程](/2026-10-24/prometheus-monitoring-guide/)）
- **pgBadger**：分析日志出报告
- 关注指标：连接数、缓存命中、复制延迟、死锁率、慢查询数、表膨胀、WAL 生成速率、磁盘空间

---

## 11. 常用扩展

```sql
CREATE EXTENSION pg_stat_statements;   -- SQL 统计（排错必备）
CREATE EXTENSION pgcrypto;             -- 加密函数、gen_random_uuid()
CREATE EXTENSION citext;               -- 大小写不敏感文本
CREATE EXTENSION pg_trgm;              -- 模糊搜索、相似度
CREATE EXTENSION btree_gin;            -- GIN 支持标量类型
CREATE EXTENSION postgis;              -- 地理信息
CREATE EXTENSION pgvector;             -- 向量检索（AI 场景）
CREATE EXTENSION pg_partman;           -- 自动分区管理
CREATE EXTENSION pgaudit;              -- 审计
```

扩展在 PGDG 源里都有（`postgresql-18-pgvector` 等），装包后 `CREATE EXTENSION`。

---

## 附：生产部署速查清单

- [ ] 版本选择最新稳定版（或 16）
- [ ] `listen_addresses` 限定内网，5432 不对公网开
- [ ] 认证用 scram-sha-256，密码强度够，禁 trust
- [ ] `shared_buffers` ≈ 内存 25%，`effective_cache_size` ≈ 60~75%
- [ ] SSD 调 `random_page_cost = 1.1`
- [ ] `log_min_duration_statement` 抓慢查询
- [ ] 主从流复制 + 复制槽，延迟监控
- [ ] 高可用：Patroni + etcd，或云 RDS
- [ ] WAL 归档（pgBackRest），定期恢复演练
- [ ] 连接池 PgBouncer（连接数大时）
- [ ] 监控：postgres_exporter + Grafana 告警
- [ ] 大表提前规划分区

---

*内容基于 PostgreSQL 官方文档（含 18/19 release notes）与通用生产实践整理，具体参数请结合硬件与负载实测调整。*
