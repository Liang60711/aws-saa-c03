# Task 4.3：Design cost-optimized database solutions

## 1. DynamoDB vs RDS 成本選擇
| 情境 | 較省錢的選擇 |
|---|---|
| 簡單 key-value 存取、流量不穩定、需要 serverless | **DynamoDB On-demand** |
| 穩定、可預測的高流量 key-value | **DynamoDB Provisioned + Auto Scaling**（+ Reserved capacity） |
| 需要複雜 SQL、JOIN、交易 | RDS / Aurora |
| 關聯式但**間歇性/不可預測**使用（dev/test、偶爾使用的應用） | **Aurora Serverless v2**（依 ACU 計費、可縮小） |
| 穩定的關聯式 DB 24/7 | RDS/Aurora + **Reserved Instances** |

- **DynamoDB Standard-IA table class**：很少存取的資料表，儲存費更低（讀寫費稍高）。
- DynamoDB **TTL** 自動刪除過期資料（不耗 WCU）→ 降低儲存費。

## 2. Database Capacity Planning
- **RDS**：選對 instance class（可用 **Performance Insights / Compute Optimizer** 判斷）；**gp3** 儲存通常比 io1/io2 便宜，只有真的需要高 IOPS 才用 Provisioned IOPS。
- **RDS Storage Auto Scaling**：不必預先配置大容量。
- **DynamoDB**：計算 RCU/WCU；eventually consistent 讀取只需一半 RCU → 不需要強一致時更省。
- **Aurora**：I/O 很高的工作負載考慮 **Aurora I/O-Optimized**（不另計 I/O 費用）；一般則用 Aurora Standard。

## 3. 快取降低 DB 成本
- 用 **ElastiCache** 承接重複讀取 → 可以用**較小的 DB instance**、減少 read replicas。
- **DAX** 減少 DynamoDB RCU 消耗。
- CloudFront / API Gateway caching 減少到後端的請求。
- 快取比加大 DB 或加 replica 便宜，是常見的「最具成本效益」答案。

## 4. Database Connections and Proxies
- **RDS Proxy**：連線池 → 不必為了連線數升級 DB instance；適合 Lambda。
- 減少連線開銷 = 可以用較小的 instance。

## 5. Read Replicas 與成本
- Read replica 按 instance 計費（與 primary 一樣），**跨 Region 複寫還要付傳輸費**。
- **同 Region 內 RDS 複寫到 read replica 不收傳輸費**。
- 先評估快取能否解決，再考慮 replica。
- Aurora replicas 共用 storage → 加 replica 不會增加儲存費。

## 6. 備份與保留政策
- RDS 自動備份保留 1–35 天；**備份儲存在不超過 DB 總容量時免費**（同 Region）。
- Manual snapshots 不會自動刪除 → 定期清理或用 **AWS Backup** 的 lifecycle（移到 cold storage、過期刪除）。
- **Snapshot 頻率**依 RPO 決定：RPO 越小 → 備份越頻繁 → 成本越高。
- 長期保留：**匯出 RDS snapshot 到 S3（Parquet 格式）**，再用 lifecycle 轉到 Glacier。
- DynamoDB：PITR（持續備份）按用量收費；長期保留用 on-demand backup 或 AWS Backup。

## 7. Data Retention Policies
- 依法規決定保留期限，**過期資料刪除或封存**：
  - DynamoDB TTL
  - S3 Lifecycle expiration
  - CloudWatch Logs retention 設定
  - 歷史資料從 OLTP DB 移到 S3（便宜）再用 Athena 查詢

## 8. 選擇具成本效益的 DB 類型
| 資料類型 | 選擇 | 理由 |
|---|---|---|
| 時間序列（IoT、指標） | **Amazon Timestream** | 專為時序資料設計，自動分層（memory → magnetic），比通用 DB 便宜 |
| 大規模分析、聚合查詢 | **Redshift**（**columnar** 格式、壓縮）或 Athena + Parquet | columnar 只讀需要的欄位 |
| 偶爾查詢的歷史資料 | **S3 + Athena** | 只付掃描費，無常駐成本 |
| 間歇性關聯式 | Aurora Serverless v2 | 用多少付多少 |
| 高流量 key-value | DynamoDB | 免管理、按用量 |

- **Redshift**：RA3 節點（運算與儲存分離）、Redshift Serverless、Reserved nodes、**Concurrency Scaling**、暫停/恢復叢集。

## 9. DB Engine 與授權成本
- **商用引擎（Oracle、SQL Server）授權費高** → 遷移到 **Aurora PostgreSQL / MySQL** 等開源引擎可大幅降低成本（heterogeneous migration）。
- RDS 授權模式：**License Included** vs **BYOL**（Oracle）。
- MySQL vs PostgreSQL 本身都免授權費；選擇取決於功能需求。

## 10. Schema 與資料遷移
| 遷移類型 | 工具 |
|---|---|
| Homogeneous（同引擎） | 原生工具（mysqldump、pg_dump、native backup/restore）或 **AWS DMS** |
| Heterogeneous（不同引擎） | **AWS SCT / DMS Schema Conversion** 轉 schema + **DMS** 搬資料 |
| 持續複寫、最小停機 | DMS **CDC** |
| 搬到不同 Region / 帳號 | Snapshot copy、DMS、Aurora Global Database |
| 大量資料 + 頻寬不足 | Snowball Edge + DMS |

## 考試陷阱速記
- 「流量不可預測的關聯式 DB，要省錢」→ **Aurora Serverless v2**。
- 「穩定 24/7 的 RDS」→ **RDS Reserved Instances**。
- 「讀取重複、DB 太貴」→ 先加 **ElastiCache**。
- 「Oracle 授權太貴」→ 遷移到 **Aurora PostgreSQL**（SCT + DMS）。
- 「IoT 時序資料」→ **Timestream**。
- 「長期保存 DB 備份最便宜」→ 匯出到 S3 → Glacier / Deep Archive。
- 「DynamoDB 舊資料自動刪除」→ **TTL**。
