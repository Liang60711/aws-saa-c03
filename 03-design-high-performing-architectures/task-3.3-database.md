# Task 3.3：Determine high-performing database solutions

## 1. 資料庫類型選擇（Purpose-built databases）

| 類型 | 服務 | 典型用途 |
|---|---|---|
| Relational (OLTP) | **Amazon RDS**（MySQL、PostgreSQL、MariaDB、Oracle、SQL Server、Db2）、**Amazon Aurora** | 交易系統、ERP、需要 JOIN 與 ACID |
| Key-value / Document | **Amazon DynamoDB** | 高擴展、毫秒延遲、serverless：遊戲、購物車、session、IoT |
| In-memory | **Amazon ElastiCache**（Redis OSS / Valkey / Memcached）、**Amazon MemoryDB** | 快取、排行榜、session；MemoryDB = 有耐久性的 Redis 主資料庫 |
| Data warehouse (OLAP) | **Amazon Redshift** | 大規模分析、**columnar 儲存**、BI 報表 |
| Document (MongoDB 相容) | **Amazon DocumentDB** | JSON 文件、從 MongoDB 遷移 |
| Wide-column (Cassandra 相容) | **Amazon Keyspaces** | 從 Cassandra 遷移 |
| Graph | **Amazon Neptune** | 社群網路、推薦引擎、詐欺偵測（關聯關係） |
| Time series | **Amazon Timestream** | IoT 感測器、監控指標 |
| Ledger | Amazon QLDB（已宣布停止服務，考題若出現：不可竄改、可驗證的交易紀錄） | 帳本 |
| Search | **Amazon OpenSearch Service** | 全文搜尋、log 分析 |

## 2. Amazon RDS 效能
- **Instance type**：依記憶體/CPU 需求選（db.r 系列記憶體優化）。
- **Storage**：gp3（一般）、**io1/io2 Provisioned IOPS**（I/O 密集的 OLTP）；**Storage auto scaling** 自動擴容量。
- **Read Replicas**：分散讀取（最多 15 個）；報表查詢導到 replica。
- **RDS Proxy**：連線池，解決大量連線（Lambda）問題。
- **Performance Insights**：找出 DB 效能瓶頸（哪些 SQL 最耗資源）。
- **RDS Custom**：需要存取底層 OS / DB（Oracle、SQL Server 客製化）。

### MySQL vs PostgreSQL（官方點名的比較）
| | MySQL | PostgreSQL |
|---|---|---|
| 強項 | 簡單、讀取快、生態系廣、web 應用 | 進階 SQL、複雜查詢、JSON/JSONB、擴充（PostGIS 地理資訊） |
| 選擇 | 一般 web/CMS | 複雜分析查詢、地理空間、需要嚴格標準 |
- 考試通常重點在：**題目要求的引擎/功能是否被支援**（例如需要 PostGIS → PostgreSQL；需要 SQL Server 授權功能 → RDS for SQL Server）。

## 3. Amazon Aurora
- MySQL / PostgreSQL 相容，效能約 MySQL 5 倍、PostgreSQL 3 倍。
- Storage 自動擴展到 **128 TiB**，6 份跨 3 AZ。
- Endpoints：**Cluster (writer) endpoint**、**Reader endpoint**（自動負載平衡到 replicas）、Custom endpoint（例如把分析查詢導到大型 replica）。
- **Aurora Serverless v2**：秒級自動調整容量（ACU），適合**不可預測/間歇**負載。
- **Aurora Global Database**：跨 Region 低延遲讀取 + DR。
- **Aurora Auto Scaling**：依 CPU/連線數自動增減 Aurora Replicas。
- **Aurora I/O-Optimized**：I/O 費用高的工作負載，改用固定價格不計 I/O。
- **Babelfish**：讓 Aurora PostgreSQL 理解 SQL Server 的 T-SQL。

## 4. Amazon DynamoDB
- Serverless、**單位數毫秒**延遲、自動跨 3 AZ。
- 單一 item 上限 **400 KB**（大物件存 S3，DynamoDB 存指標）。
- Primary key：Partition key 或 Partition key + Sort key。**選高 cardinality 的 partition key**，避免 hot partition。
- Index：**GSI**（不同的 partition key，可隨時建立）、**LSI**（同 partition key 不同 sort key，**只能在建表時建立**）。

### 容量模式（Capacity planning）
| 模式 | 適用 |
|---|---|
| **On-demand** | 流量**不可預測**、新應用、尖峰差異大；按請求計費 |
| **Provisioned**（+ Auto Scaling） | 流量**可預測**、穩定 → 較便宜；可買 reserved capacity |
- **RCU**：1 RCU = 每秒 1 次 strongly consistent 讀取（4 KB）或 2 次 eventually consistent 讀取。
- **WCU**：1 WCU = 每秒 1 次寫入（1 KB）。
- 超過容量 → `ProvisionedThroughputExceededException`（throttling）。

### 其他功能
- **DAX**：DynamoDB 專用 in-memory 快取 → **微秒級**讀取，幾乎不用改程式（詳見下方）。
- **DynamoDB Streams**：item 變更事件 → Lambda。
- **Global Tables**：多 Region multi-active。
- **TTL**：自動刪除過期 item（免費）。
- PITR、匯出到 S3（不耗 RCU）。

### DAX（DynamoDB Accelerator）⭐ 常考

**是什麼**：DynamoDB **專用**的全託管 in-memory 快取，讀取延遲從**毫秒級 → 微秒級**。

```
應用程式（DAX client）
     │
     ▼
┌──────────┐   cache hit → 直接回傳（微秒級）
│ DAX 叢集  │
└──────────┘   cache miss ↓（取回後寫入快取）
     │
     ▼
 DynamoDB（個位數毫秒）
```

- 讀取：先查 DAX，命中就直接回傳；沒命中才查 DynamoDB，並把結果放進快取。
- 寫入：**write-through**，寫入會經過 DAX 寫到 DynamoDB，同時更新快取。

**最大賣點：幾乎不用改程式**
- DAX 的 API **與 DynamoDB 相容**，只要把 DynamoDB SDK client 換成 **DAX client**、endpoint 指向 DAX 叢集，`GetItem`、`Query` 等程式碼都不用改。
- 改用 ElastiCache 的話，要自己寫「先查快取，沒有再查 DB，再寫回快取」的邏輯。

| 項目 | 說明 |
|---|---|
| 延遲 | **微秒級** |
| 部署 | 叢集放在 **VPC** 內，建議跨多 AZ（1 個 primary 加多個 read replica 節點） |
| 快取類型 | **Item cache**（`GetItem`、`BatchGetItem`）、**Query cache**（`Query`、`Scan` 結果） |
| TTL | 預設 5 分鐘 |
| 一致性 | 只對 **eventually consistent** 讀取有效；**strongly consistent 讀取會直接穿過 DAX 去查 DynamoDB，不會被快取** |
| 額外效益 | 讀取不打到 DynamoDB → **省 RCU**、解決 **hot key（熱門 item）** 造成的 throttling |

**DAX vs ElastiCache（必考比較）**

| | **DAX** | **ElastiCache（Redis OSS / Valkey）** |
|---|---|---|
| 適用對象 | **只能用在 DynamoDB** | 任何資料來源（RDS、API、計算結果） |
| 改程式 | 幾乎不用（換 client） | 要自己寫快取邏輯 |
| 快取內容 | DynamoDB 的 item 和 query 結果 | 任何東西，包括**應用程式算完的聚合結果** |
| 其他功能 | 無 | Session store、排行榜、Pub/Sub、豐富資料結構 |

**不適合用 DAX 的情況**
- **寫入為主**的工作負載（快取對寫入沒有幫助）。
- 需要 **strongly consistent 讀取**。
- 讀取分散、很少重複讀同一筆（cache hit 率低）。
- 應用程式不在 VPC 內（DAX 只能從 VPC 內存取）。

**考試關鍵字**
- 「DynamoDB」+「**microsecond**」→ **DAX**
- 「DynamoDB 讀取量大、熱門 item 被 throttle，**不想改程式 / 最少開發工作**」→ **DAX**
- 「減少 DynamoDB 讀取的 RCU 成本」→ **DAX**
- 「快取 RDS 查詢結果、session、排行榜」→ ElastiCache，**不是** DAX

## 5. 快取整合（Caching）
| | ElastiCache for Redis OSS / Valkey | ElastiCache for Memcached |
|---|---|---|
| 資料結構 | 豐富（list、set、sorted set → **排行榜**） | 簡單 key-value |
| 持久化 / 備份 | 有 | 無 |
| 複寫 / Multi-AZ / 自動 failover | 有 | 無 |
| Pub/Sub | 有 | 無 |
| 多執行緒 | — | 有 |
| 選擇 | **大多數情況選 Redis** | 簡單、多執行緒快取、不需持久化 |

- **ElastiCache Serverless**：免容量規劃。
- 快取策略：Lazy loading、Write-through、TTL（見 Task 2.1）。
- 常見題：「RDS 讀取壓力大、相同查詢重複」→ **ElastiCache**（或 Read Replica）；「session 共享」→ ElastiCache。

## 6. Data Access Patterns
| 模式 | 解法 |
|---|---|
| **Read-intensive** | Read replicas、ElastiCache、DAX、CloudFront |
| **Write-intensive** | 擴大 instance / Provisioned IOPS、DynamoDB（水平擴展寫入）、**SQS 緩衝寫入**、Aurora |
| 大量分析查詢 | Redshift、Athena；不要打 OLTP 主庫 |

## 7. 資料庫遷移
- **Homogeneous**（同引擎，例如 Oracle → RDS for Oracle、MySQL → Aurora MySQL）：可用原生工具或 **AWS DMS**。
- **Heterogeneous**（不同引擎，例如 Oracle → Aurora PostgreSQL）：先用 **AWS SCT（Schema Conversion Tool）或 DMS Schema Conversion** 轉換 schema，再用 **DMS** 搬資料。
- **DMS CDC（Change Data Capture）**：持續複寫變更 → 接近零停機遷移。
- 來源 DB 在遷移期間仍可運作。

## 考試陷阱速記
- 「需要 SQL JOIN、交易」→ RDS / Aurora；「每秒百萬請求、key-value、serverless」→ DynamoDB。
- 「DynamoDB 讀取要微秒級」→ **DAX**（不是 ElastiCache）。
- 「流量無法預測的 DynamoDB」→ **On-demand**；「流量穩定，要省錢」→ Provisioned + Auto Scaling。
- 「Aurora 讀取擴展自動化」→ Aurora Auto Scaling + Reader endpoint。
- 「Oracle 轉 PostgreSQL」→ SCT + DMS。
- 「OLAP / 資料倉儲 / columnar」→ Redshift。
