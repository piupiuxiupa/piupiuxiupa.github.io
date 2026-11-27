---
title: Flink CDC（MySQL→Doris）同步链路：部署与排坑手册
date: 2026-11-27 22:20:45
tags: [flink, cdc, doris, mysql, data-pipeline, docker]
categories: Posts
excerpt: 两套环境实测的 Flink CDC MySQL→Doris 部署全流程：版本兼容矩阵、jar 摆位三条铁律、pipeline 配置模板与 20+ 条排坑速查。
---

> 2026-11-26/27 两套环境实测整理：测试机全链路验证通过（快照 / INSERT / UPDATE / DELETE / DDL 演进 EVOLVE，
> 端到端延迟 12.5s）；另一台内网服务器完整排障链（版本错配 → 双 jar 冲突 → 僵尸作业占 slot → 跑通）。
> 敏感信息已脱敏：主机名 / IP / 口令均以占位符表示。

## 0. 架构与选型

```
MySQL 8.x（binlog ROW + FULL）
   │  专用账号读 binlog（SELECT/RELOAD/SHOW DATABASES/REPLICATION SLAVE/REPLICATION CLIENT）
   ▼
Flink 1.20.x standalone（JM/TM，UI :8081）
   │  Flink CDC 3.6.x pipeline 作业（mysql source → doris sink）
   ▼            ↘ Stream Load：先请求 FE :8030，被 307 重定向到某个 BE :8040 —— Flink 必须能直连所有 BE
Doris 2.x（FE 9030 查询 / 8030 http；BE 9050 心跳 / 8040 http）
   │  pipeline 自动建表，库名默认镜像源库名（cdc_src → cdc_src；可用 route 改映射）
   ▼
目标表（自动建表固定 Unique Key 主键模型）
```

| 方案 | 适用场景 | 备注 |
|---|---|---|
| Doris Multi-Catalog + CTAS | 一次性历史迁移 / 离线批量 | 零外部组件，不支持 CDC |
| **Flink CDC pipeline（本手册）** | 秒级实时、整库、DDL 演进 | 需维护 Flink 集群 |
| Doris Streaming Job | 4.1+ 原生拉起同步（实验性） | 仅 MySQL/PG，暂无 Oracle |
| DataX / SeaTunnel / CloudCanal / NineData | 可视化运维、批量 | 第三方 |

多源扩展：Oracle 走 LogMiner（归档日志 + LogMiner 权限，端口 1521）；PG 走逻辑复制槽
（`wal_level=logical`，pg_hba.conf 放行 Flink IP）。跨库类型差异由 Flink CDC 的**中间类型层**
在内存中统一转换（不经 Parquet 等落盘格式）。

---

## 1. 版本兼容矩阵（动手前先对齐）

| 组件 | 规则 |
|---|---|
| Flink CDC 3.6.x | **只支持 Flink 1.20.x 与 2.2.x**；2.0/2.1/2.3 无对应构建（截至 2026-10 官方口径） |
| jar 后缀 | dist 与 pipeline connector 的 `-1.20` / `-2.2` 后缀必须与 Flink 内核一致，**不得混装** |
| JDK | CDC 3.6 最低 JDK 11；Flink 2.x 最低 11 推荐 17；Flink 1.x 支持 8/11 |
| Savepoint | Flink 1.x 的 Savepoint **不兼容 2.x**——跨大版本升级等于重新全量同步 |
| mysql-connector-j | 集群 lib 只留一套（如 8.0.33）；CDC 连接器不内置 JDBC 驱动 |

Flink 2.x 变化提示：SourceFunction/SinkFunction/DataSet API/Scala API 已移除；2.3 起 SinkUpsertMaterializer
主键冲突默认报错，需显式 `ON CONFLICT DO DEDUPLICATE` 等策略。存量同步作业优先钉 1.20 LTS。

---

## 2. 源端 MySQL

```bash
sudo apt-get install -y mysql-server
sudo mysql -e "SELECT @@log_bin, @@binlog_format, @@binlog_row_image"
# 8.x 默认 log_bin=ON + ROW + FULL；老版本需 my.cnf 显式开启
```

CDC 账号（root 走 auth_socket 的系统一律 `sudo mysql`）：

```sql
CREATE DATABASE cdc_src;
CREATE USER 'flink_cdc'@'%' IDENTIFIED BY '<随机口令>';
GRANT SELECT, RELOAD, SHOW DATABASES, REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'flink_cdc'@'%';
```

要点：

- `caching_sha2_password` 必须 TLS：客户端**别加** `--ssl-mode=DISABLED`（报 Authentication requires
  secure connection）；JDBC 默认 PREFERRED 无感。
- `server-id` 复制拓扑内全局唯一；**开并行度时写范围、区间长度 ≥ 并行度**（如 parallelism=2 → `5400-5404`）。
- **无主键表**必配切片列 `scan.incremental.snapshot.chunk.key-column: <NOT NULL 列>`，否则全量阶段报错。
- 凭据落盘 600 权限文件（如 `~/cdc_test_env/mysql.env`），由其生成 yaml 后 yaml 也 chmod 600。
- 低更新量表加 `heartbeat.interval: 30s`——binlog 位点长期不推进会被 MySQL 过期清理，任务重启即失败。

---

## 3. 目标端 Doris

### 3.1 单节点测试集群（Docker + host 网络）

```bash
sudo sysctl -w vm.max_map_count=2000000        # BE 前置，持久化 /etc/sysctl.d/
mkdir -p ~/cdc_test_env/doris/fe/{conf,doris-meta} ~/cdc_test_env/doris/be/{conf,storage}
IP=<宿主LAN_IP>

sudo docker run -d --name doris-fe --network host \
  -e FE_SERVERS="fe1:$IP:9010" -e FE_ID=1 \
  -v ~/cdc_test_env/doris/fe/conf/fe.conf:/opt/apache-doris/fe/conf/fe.conf \
  -v ~/cdc_test_env/doris/fe/doris-meta:/opt/apache-doris/fe/doris-meta \
  apache/doris:fe-2.1.9

sudo docker run -d --name doris-be --network host \
  -e FE_SERVERS="fe1:$IP:9010" -e BE_ADDR="$IP:9050" \
  -v ~/cdc_test_env/doris/be/conf/be.conf:/opt/apache-doris/be/conf/be.conf \
  -v ~/cdc_test_env/doris/be/storage:/opt/apache-doris/be/storage \
  apache/doris:be-2.1.9

mysql -uroot -h127.0.0.1 -P9030 -e "SHOW BACKENDS\G"   # Alive: true（root 默认空密码）
```

坑位：

- **entrypoint 缺环境变量直接 Exited(1)**：FE 要 `FE_SERVERS`+`FE_ID`；BE 要 `FE_SERVERS`+`BE_ADDR`。
- **必须 mount 覆写 conf 压内存**：FE 默认 `-Xmx8192m`、BE 默认吃 90% 内存，小内存机器直接打爆
  （容器成批 137/OOM 退出即此因）。覆写：FE `JAVA_OPTS -Xmx2048m`；BE `mem_limit=3221225472`。
- `priority_networks = <宿主网段>` **多网卡必设**，否则 BE 注册 / Stream Load 重定向返回不可达 IP。
- 镜像 2.1.9 是 JDK8，覆写改 `JAVA_OPTS`（不是 `JAVA_OPTS_FOR_JDK_17`）。

### 3.2 网络连通清单（内网部署必查）

| 方向 | 端口 | 用途 |
|---|---|---|
| Flink TM → 源库 | 3306 / 1521 / 5432 | 全量快照 + binlog/WAL/Redo |
| Flink → Doris FE | **8030**（http） | Stream Load 首跳、建表 SQL |
| Flink → Doris **所有** BE | **8040**（http） | **FE 会 307 重定向 Stream Load 到 BE，打不通=写入失败（内网最常见坑）** |
| FE ↔ BE | 9010/9020/9050/9060 | 集群内部 |

Flink 跑在 Docker 里建议 `--network host`，避免容器网络隔离叠加 307 问题。

---

## 4. jar 摆位与类加载（本手册最重要的一章）

### 4.1 三条铁律

1. **同一份类的字节码来源必须全局唯一。**
   `flink-cdc-pipeline-connector-doris-*.jar` 是 **fat jar，内部已含全套 `org.apache.doris.flink.sink.*`**
   ——不要再放独立的 `flink-doris-connector-1.20-*.jar`（`org.apache.doris:flink-doris-connector-1.20`
   是给 Flink SQL/DataStream 用的，与 pipeline 模式二选一）。同理 `flink-sql-connector-mysql-cdc`
   与 pipeline connector 含同名类，不可共存于同一集群。
2. **`$FLINK_HOME/lib` 在 TM/JM 启动时进 AppClassLoader，改 lib 必须重启集群**
   （stop-cluster.sh → start-cluster.sh），否则 TM 持续用旧类；`--jar` 提交的新包**不会**覆盖 lib 旧类。
3. **版本后缀（-1.20/-2.2）与 Flink 内核严格对齐**：dist、pipeline connector、SQL 胖包三处一致。

### 4.2 两种实测可用的布局

| | 布局 A（测试机） | 布局 B（内网服务器） |
|---|---|---|
| `$FLINK_HOME/lib` | `flink-cdc-dist` + mysql-connector-j | `flink-cdc-dist` + **两个 pipeline connector** + mysql-connector-j |
| `$FLINK_CDC_HOME/lib` | dist + connector（CLI 组装用） | 同左 |
| 提交命令 | `flink-cdc.sh xxx.yaml`（不带 --jar） | 同左 |

两种都跑通了。共同点就是三条铁律：**没有第二个来源的同名类**（无独立 doris connector、
无 -2.2 混装、无 --jar 与 lib 并存）。布局 A 下 connector 只放 `$FLINK_CDC_HOME/lib`；
若 connector 同时出现在 `$FLINK_HOME/lib`，coordinator 实例化时会报
`ClassCastException: DorisOptions`（父/子 classloader 各加载一份）——要么按布局 B 全放 lib 并接受
lib 优先，要么按布局 A 只留 CDC lib，别骑墙。

### 4.3 类冲突诊断命令包

```bash
# 1) 谁提供了某个类（命中两个 jar = 根因）
for j in /opt/flink/lib/*.jar; do
  unzip -l "$j" 2>/dev/null | grep -q 'doris/flink/sink/batch/DorisBatchSink.class' && echo "FOUND: $j"
done

# 2) 两份类是否同一字节码（md5 不同 = 版本不同）
for j in /opt/flink/lib/*.jar; do
  unzip -l "$j" 2>/dev/null | grep -q 'DorisBatchSink.class' || continue
  echo "JAR=$j $(unzip -p "$j" org/apache/doris/flink/sink/batch/DorisBatchSink.class | md5sum | cut -d' ' -f1)"
done

# 3) TM 是否还在用旧 classpath（进程启动时间早于换包时间 = 没重启）
ps -o pid,lstart,etime -p $(pgrep -f TaskManagerRunner)
tr '\0' '\n' < /proc/<TM_PID>/cmdline | grep -iE 'cdc|doris'

# 4) JM 启动时打印的 classpath 里有没有不该存在的包
grep -i 'classpath' /opt/flink/log/flink-*-standalonesession-*.log | head -3 | tr ':' '\n' | grep -iE 'cdc|doris'

# 5) 实锤类从哪个 jar 加载（flink-conf.yaml 临时加，重启后看 TM 日志）
#    env.java.opts: -verbose:class
grep -i 'DorisBatchSink' /opt/flink/log/*taskmanager*.log

# 6) 版本实锤：Flink 2.0 起 AbstractStreamOperator 已无 chainingStrategy 字段
javap -p -classpath /opt/flink/lib/flink-dist-*.jar \
  org.apache.flink.streaming.api.operators.AbstractStreamOperator | grep -i chaining
```

### 4.4 jar 下载

Maven 坐标（**版本号带 Flink 后缀** `3.6.0-1.20`，裸 `3.6.0` 是 404）：

```
org.apache.flink:flink-cdc-dist:3.6.0-1.20
org.apache.flink:flink-cdc-pipeline-connector-mysql:3.6.0-1.20
org.apache.flink:flink-cdc-pipeline-connector-doris:3.6.0-1.20   # fat jar，自带 doris connector
```

```bash
# Maven Central 大文件直连/代理常被掐，用阿里云镜像（实测稳）；root 目录先落 /tmp 再 sudo mv
sudo curl -sfL -m 120 -o <jar名> \
  "https://maven.aliyun.com/repository/public/org/apache/flink/<artifact>/3.6.0-1.20/<artifact>-3.6.0-1.20.jar"
unzip -tqq <jar名>   # 必须 VALID
```

SPI 机制（谁去找 jar）：`flink-cdc.sh` 把 `$FLINK_HOME/lib` + `$FLINK_CDC_HOME/lib` 全拼进 CLI classpath
——**目录即注册**；CLI 按 yaml 的 `type:` 扫每个 jar 的
`META-INF/services/org.apache.flink.cdc.common.factories.Factory` 路由到对应 Factory——**SPI 做路由**；
CLI 再把 connector 打包进 job jar 推给集群——**作业 jar 自带**。

---

## 5. pipeline YAML

完整注释模板（按需裁剪）：

```yaml
source:
  type: mysql
  hostname: <源库地址>
  port: 3306
  username: flink_cdc
  password: <口令>
  tables: cdc_src.\.*            # 单表写 cdc_src.orders；整库写 库名\..*
  server-id: 5400-5404           # 范围长度 ≥ 并行度
  server-time-zone: Asia/Shanghai
  scan.startup.mode: initial     # initial=全量+增量；latest-offset=只追增量
  scan.incremental.snapshot.chunk.size: 8096
  scan.snapshot.fetch.size: 1024
  # scan.incremental.snapshot.chunk.key-column: id   # 无主键表必配
  heartbeat.interval: 30s        # 低更新量表防位点停滞
  connect.timeout: 30s
  connect.max-retries: 3
  schema-change.enabled: true

sink:
  type: doris
  fenodes: <FE_HOST>:8030        # FE 的 http 端口，不是 9030；多 FE 逗号分隔
  # benodes: <BE_HOST>:8040      # 可选直写 BE，配 auto-redirect 省一次重定向
  # auto-redirect: true
  username: root
  password: ""
  table.create.properties.replication_num: "1"   # 点分格式！单 BE 必须
  sink.buffer-flush.interval: 10s                # 默认 10s；低延迟改 2s
  sink.buffer-flush.max-rows: 50000
  sink.buffer-flush.max-bytes: 10485760
  sink.max-retries: 3
  # sink.properties.strict_mode: true            # Stream Load 原生参数透传
  # sink.ignore.update-before: false             # 源/目标主键不一致时必须，否则 delete 丢

route:                           # 源表 → 目标库表映射；不写 = 同名镜像
  - source-table: cdc_src.orders
    sink-table: ods_db.ods_orders

pipeline:
  name: mysql-to-doris
  parallelism: 1                 # 先 1 跑通再扩
  schema.change.behavior: EVOLVE # evolve / exception / ignore
```

### 5.1 route 精准映射多表（指定几张表 → 指定几张表）

```yaml
source:
  tables: app_db.orders, app_db.shipments, app_db.products   # 逗号精准列举；也可写正则 app_db.(orders|shipments|products)
route:
  - source-table: app_db.orders
    sink-table: ods_db.ods_orders
  - source-table: app_db.shipments
    sink-table: ods_db.ods_shipments
  - source-table: app_db.products
    sink-table: ods_db.ods_products
pipeline:
  flink-conf:
    execution.checkpointing.interval: 2min   # CDC 作业强依赖 checkpoint，显式开启
```

### 5.2 配置更新与动态加表（YAML 无热加载，别找开关）

YAML 一旦提交不会被重新读取。按新表类型分两条路：

| 场景 | 做法 | 特点 |
|---|---|---|
| **作业运行期新建的空表** | source 加 `scan.binlog.newly-added-table.enabled: true`（初始提交就带上） | 零停机自动感知，只同步增量不补历史 |
| **已有历史数据的存量表** | 改 tables + route，加 `scan.newly-added-table.enabled: true`，然后 `flink stop <jobId> --savepointPath <dir>` 停作业，`flink-cdc.sh xxx.yaml --from-savepoint <dir>` 恢复 | 保留状态，新表自动补一次全量快照再接 binlog |

⚠️ 两个开关**互斥**，二选一；savepoint 恢复时集群 slot 总数必须 ≥ 作业并行度，否则
`NoResourceAvailableException`（见 §7）；纯增 tables/route 条目通常拓扑兼容，改并行度/路由结构则可能不兼容。

规则与坑：

- **yaml 校验先失败先抛**：source 过了才轮到 sink；报错里的 Supported options 列表就是本机版本最准的
  答案，比文档可信。
- `table.create.properties.` **必须点分**——写 `table-create.` 报 Unsupported options（validateExcept
  白名单就是点分常量）。`table-prefix` 在 3.6 Doris pipeline sink 不是合法选项。
- **pipeline 模式没有 `scan.incremental.snapshot.enabled` 这个键**（增量快照默认开启），写了直接报
  Unsupported options。
- 自动建表 = **Unique Key 主键模型**（支持 upsert/delete）。要 Duplicate 明细表或 Aggregate 聚合表，
  先在 Doris 手工建好目标表、route 到同名表，作业只写不改表。
- **改 route 规则后要无状态重启**：旧 checkpoint 状态里的路由对不上，别带状态恢复。
- `sink.enable.batch-mode`（默认 true）= **At-Least-Once**，靠主键模型幂等去重；严格 Exactly-Once 设
  false 依赖 checkpoint 两阶段提交。
- 提交：`$FLINK_CDC_HOME/bin/flink-cdc.sh xxx.yaml`（FLINK_HOME env 或 `--flink-home=`）。

---

## 6. 验证序列（每项留实测证据）

```bash
# 1. 快照：Doris 表出现，行数 = 源表
mysql -uroot -h<FE> -P9030 -e "SELECT id,product,amount,qty FROM cdc_src.orders"
# 2. 增量：INSERT / UPDATE / DELETE 各一次，等 10-15s 两端对齐
# 3. DDL 演进（EVOLVE）：ALTER TABLE ADD COLUMN → Doris 自动加列 + 存量行回填默认值
# 4. 延迟实测：打标行插入后 1s 轮询 Doris 直到可见，报毫秒数
```

测试机实测（2026-11-26）：快照 / INSERT / UPDATE / DELETE / 加列全通过，**端到端 12,560ms**
（默认 flush 10s；要低延迟 sink 加 `sink.buffer-flush.interval: 2`）。

---

## 7. 排坑速查表（症状 → 根因 → 修法）

### A. yaml / 参数类

| 症状 | 根因 | 修法 |
|---|---|---|
| `Unsupported options found for 'mysql': scan.incremental.snapshot.enabled` | pipeline 模式无此键（增量快照默认开） | 删掉该键 |
| `Unsupported options found for 'doris': table-create.properties.*` | 写成连字符 `table-create.` | 改点分 `table.create.properties.` |
| `Unsupported options found for 'doris': table-prefix` | 3.6 Doris pipeline sink 无此选项 | 删除 |
| `replication num should be less than available backends (3 vs 1)` | 单 BE 默认 3 副本建表失败 | `table.create.properties.replication_num: "1"` |

### B. 类冲突类（根因都在 §4，先读铁律）

| 症状 | 根因 | 修法 |
|---|---|---|
| `ClassNotFoundException: MetadataApplier` | 集群父 classpath 无 CDC 运行时类 | `flink-cdc-dist` 进 `$FLINK_HOME/lib`，重启集群 |
| `ClassCastException: DorisOptions`（coordinator 实例化） | connector 类在父 classpath 与 job jar 各一份 | connector 只留一个来源（布局 A 或 B，别骑墙） |
| `NoSuchFieldError: chainingStrategy`（SchemaOperator） | **Flink 2.0 已移除该字段**——dist/connector 后缀与内核版本不匹配 | 版本对齐（§4.3 命令 6 实锤），换对应后缀的包 |
| `InvalidClassException: DorisBatchSink; serialVersionUID 不一致` | **同名类两份**：fat jar + 独立 flink-doris-connector / -1.20 与 -2.2 混装 / lib 与 --jar 并存 / 换包后 TM 没重启 | §4.3 诊断命令定位双份来源 → 删到只剩一份 → **重启集群** → 无状态提交 |
| `IllegalAccessError: ...RecordEmitterSupplier (app) ... (ChildFirstClassLoader)` | 同集群混放 SQL 胖包与 pipeline 包，同名类分属两个加载器 | SQL 作业与 pipeline 作业**分集群**（复制安装目录，8081/8082 等端口错开） |
| `Cannot find factory with identifier "mysql"` | CLI classpath 缺 connector jar | connector 放 `$FLINK_CDC_HOME/lib` |
| `Unable to coerce data record (schema: null)` | 重启循环的**次生症状**，不是根因 | 别查它，去 exceptionHistory 往前翻第一次真因 |

### C. 资源 / 作业类

| 症状 | 根因 | 修法 |
|---|---|---|
| `NoResourceAvailableException: Could not acquire the minimum required resources` | **僵尸作业占满 slot**：失败提交被默认重启策略无限 RESTARTING，反复抢占 slot（多次重提交同名作业时必现） | `flink list -a` 看全部 → 逐个 `flink cancel <id>`，或重启集群；`pipeline.parallelism: 1` 先跑通 |
| freeSlots=0 但没有"活"作业 | 同上（僵尸占坑） | `curl localhost:8081/taskmanagers` 看 freeSlots |
| Stream Load 失败/超时 | FE 307 重定向到 BE，Flink→BE :8040 不通 | 打通 Flink→所有 BE；BE 多网卡配 `priority_networks` |
| delete 没同步到 Doris | 源/目标主键不一致 + `ignore.update-before` 默认 true | `sink.ignore.update-before: false` |
| 重启后 binlog 报位点丢失 | 低更新表位点不推进，binlog 被 expire 清理 | `heartbeat.interval: 30s` + 延长 expire_logs_days |
| 建出来的表模型不对 | pipeline 自动建表固定 Unique Key | 手工建 Duplicate/Aggregate 表 + route 同名 |

### D. 环境 / 杂项

| 症状 | 根因 | 修法 |
|---|---|---|
| FE 容器 `Exited(1)`，日志 EOF/required parameters | 缺 entrypoint 变量 | FE: `FE_SERVERS`+`FE_ID`；BE: `FE_SERVERS`+`BE_ADDR` |
| 容器成批 `Exited(137)` | 默认 conf 内存打爆宿主 | mount 覆写 conf 压内存（§3.1） |
| `Authentication requires secure connection` | caching_sha2 禁了 TLS | 客户端别加 `--ssl-mode=DISABLED` |
| `Access denied for 'root'@'localhost'` | Ubuntu MySQL root 走 auth_socket | `sudo mysql` |
| Maven 404 / curl code=000 | 版本写成裸 `3.6.0`；大文件直连被掐 | `3.6.0-1.20` + 阿里云镜像 |
| 下载/落位静默失败 | 目标目录 root 属主，curl -o 权限被拒 | 先落 /tmp，`sudo mv` + `chown` |

### E. MySQL→MySQL / Flink SQL 作业（与 pipeline 互补的场景）

| 症状 | 根因 | 修法 |
|---|---|---|
| `Cannot find factory with identifier "mysql"`（且 Available 列表里**只有 MySqlDataSourceFactory**，没有 Sink 工厂） | **官方 pipeline 没有 MySQL Sink 连接器**：MySQL 在 pipeline 里只支持作 Source，Sink 仅 Doris/ES/Kafka 等；`type: mysql`/`type: mysql-sink` 都不存在 | MySQL→MySQL 改用 **Flink SQL**：`mysql-cdc` 源表 + `jdbc` 结果表 + INSERT INTO（§8.1）；lib 放 `flink-sql-connector-mysql-cdc` + `flink-connector-jdbc` + mysql 驱动三件套 |
| Flink SQL DDL `ParseException: Encountered "DEFAULT"` | **Flink SQL DDL 不支持 DEFAULT 关键字** | 直接删掉 DEFAULT 子句——CDC 源表默认值由 MySQL/Debezium 负责（snapshot 读实际存储值，binlog 捕获填好默认值后的最终值），删了不影响准确性；确需兜底用计算列 `col AS COALESCE(col, x)` |
| Flink SQL DDL `SqlValidatorException: Unknown identifier 'DATETIME'` | Flink SQL 类型系统没有 DATETIME | 用 `TIMESTAMP(0)` 或 `TIMESTAMP_LTZ` 替代 |
| JDBC Sink 出现重复行/唯一键冲突（append 模式） | DDL 没声明主键，Sink 退化为 append | 把 MySQL 的唯一键在 Flink DDL 里声明为 `PRIMARY KEY (...) NOT ENFORCED`（源表和目标表都声明）即触发 upsert；联合唯一键原样多列声明；目标表物理主键不必存在，有唯一索引即可。验证：UPDATE 后目标是"更新"而非"新增" |

**slot 数量建议**（flink-conf `taskmanager.numberOfTaskSlots`）：生产起点 **2/TM**；大状态作业 2~8、
不超过 16；通用原则 = TM CPU 核数或其一半。CDC 并行度参考所同步表数的 1~2 倍，且 ≤ 集群总 slot 数
（每个并行 Source 实例独占一个数据库连接 + 一个 slot）。调大 slot 数后必须重启 TM 生效。

排错总顺序：`curl localhost:8081/jobs/<id>/exceptions` 从 **exceptionHistory 末尾往前**找第一次真因；
Doris 侧失败看 JobManager 日志 grep `doris|SchemaCoordinator`；先 `flink list -a` 清僵尸再查新问题。

---

## 8. 运维

```bash
flink list -a                                   # 全部作业（含 RESTARTING 僵尸）
flink cancel <jobId>                            # 清僵尸
curl localhost:8081/jobs/<id>/exceptions        # 异常历史
curl localhost:8081/taskmanagers                # freeSlots
stop-cluster.sh / start-cluster.sh              # 改 lib 后必须重启
docker rm -f doris-fe doris-be                  # 停 Doris（数据在宿主挂载目录，不丢）
systemctl stop mysql                            # 停源端

# 日志
$FLINK_HOME/log/flink-*-standalonesession-*.log  # JM（grep doris|SchemaCoordinator）
$FLINK_CDC_HOME/log/flink-cdc-cli-*.log          # CLI 提交端
docker logs doris-fe                             # FE audit log（建表 / Stream Load SQL）
```

### 8.1 MySQL→MySQL 同步（pipeline 不支持，走 Flink SQL）

```sql
-- 1. MySQL CDC 源表（无 DEFAULT；DATETIME→TIMESTAMP；唯一键声明为主键）
CREATE TABLE source_tbl (
  id BIGINT,
  col_a STRING,
  is_valid TINYINT NOT NULL,
  updated_at TIMESTAMP(0),
  PRIMARY KEY (id) NOT ENFORCED          -- 唯一键写这里，触发 upsert
) WITH (
  'connector' = 'mysql-cdc',
  'hostname' = '<源库>', 'port' = '3306',
  'username' = '<user>', 'password' = '<口令>',
  'database-name' = '<源库>', 'table-name' = '<表>',
  'server-id' = '5601-5604'              -- 每张源表独立规划一段，全局唯一
);

-- 2. JDBC 目标表（库名表名可与源相同；主键声明是 upsert 开关）
CREATE TABLE sink_tbl (
  id BIGINT,
  col_a STRING,
  is_valid TINYINT NOT NULL,
  updated_at TIMESTAMP(0),
  PRIMARY KEY (id) NOT ENFORCED
) WITH (
  'connector' = 'jdbc',
  'url' = 'jdbc:mysql://<目标库>:3306/<目标db>?useSSL=false&serverTimezone=Asia/Shanghai',
  'table-name' = '<目标表>',
  'username' = '<user>', 'password' = '<口令>',
  'sink.buffer-flush.max-rows' = '1000',
  'sink.buffer-flush.interval' = '1s'
);

-- 3. 启动持续同步
INSERT INTO sink_tbl SELECT * FROM source_tbl;
```

提交（Flink 1.14+ 原生 `-f`，所谓 sql-submit 是旧第三方工具，不再需要）：

```bash
./bin/sql-client.sh -f sync-job.sql          # 每个 INSERT INTO 一个独立作业
./bin/sql-client.sh -i init.sql -f sync-job.sql   # init.sql 放 SET 'parallelism.default'='2' 等全局设置
```

lib 依赖三件套：`flink-sql-connector-mysql-cdc-*.jar` + `flink-connector-jdbc-*.jar` + `mysql-connector-j-*.jar`。
⚠️ 该胖包与 pipeline connector 含同名类（§4.1），SQL 作业与 YAML 作业务必分集群。

---

## 9. 原理速览（知其所以然，排错有方向）

- **无锁增量快照**：按主键切 chunk（默认 8096 行）并行读；每 chunk 记读前 binlog 位点 LOW、读后 HIGH，
  把 LOW→HIGH 间落在该 chunk 主键区间的变更回放到快照数据上（offset signal 双水位算法），全程不锁表，
  线上业务零阻塞。
- **全量→增量切换**：全部 chunk 完成后取 min(所有 HIGH) 作 binlog 起点；此前已回放过的变更会被精确过滤；
  需一次成功 checkpoint 后才真正启动 binlog reader。
- **binlog 阶段单并行度**保证全局顺序；checkpoint 记录文件名+position（或 GTID），故障从位点续传，
  chunk 级 checkpoint 让全量断点只重读未完成分片。
- **Exactly-Once**：Stream Load 默认随 checkpoint 两阶段提交；batch-mode 攒批则是 At-Least-Once + 主键幂等。
- **心跳事件**（默认 30s）主动推进 binlog 位点，防止低更新表的日志被 MySQL 清理。
