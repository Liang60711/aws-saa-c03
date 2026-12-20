# Task 3.5：Determine high-performing data ingestion and transformation solutions

## 1. Streaming：Amazon Kinesis 家族（必考）

| 服務 | 用途 | 重點 |
|---|---|---|
| **Kinesis Data Streams (KDS)** | **即時**串流收集 | 毫秒級；以 **shard** 擴展（每 shard 寫入 1 MB/s 或 1,000 筆/s，讀取 2 MB/s）或用 **On-demand 模式**；資料保留 24 小時–365 天、**可重播**；多個 consumer；同 partition key 保序；自己寫 consumer（Lambda、KCL、Flink） |
| **Amazon Data Firehose**（原 Kinesis Data Firehose） | **近即時**載入到目的地 | **全託管、自動擴展、不用寫 consumer**；buffer 後送到 **S3、Redshift、OpenSearch、Splunk、HTTP**；可用 Lambda 轉換；可**轉成 Parquet/ORC**；不能重播 |
| **Amazon Managed Service for Apache Flink**（原 Kinesis Data Analytics） | 串流即時分析 | 用 SQL/Java/Python 即時處理串流 |
| Kinesis Video Streams | 影像串流 | 攝影機影像 |

- **Amazon MSK**：託管 **Apache Kafka**（已有 Kafka 或需要 Kafka 生態系）；MSK Serverless。
- 選擇：
  - 「即時處理、多個應用讀同一串流、可重播」→ **KDS**
  - 「把串流資料存到 S3/Redshift，最少維運」→ **Firehose**
  - 「已用 Kafka」→ **MSK**

## 2. Data Ingestion Patterns（依頻率）
| 頻率 | 方式 |
|---|---|
| 即時（毫秒–秒） | Kinesis Data Streams、MSK |
| 近即時（約 1 分鐘內，依 buffer 設定） | Data Firehose |
| 批次（每小時/每天） | S3 上傳 + Glue job / EMR、DataSync 排程、AWS Batch |
| 一次性大量 | Snow Family、DataSync |
| 資料庫持續同步 | DMS（CDC） |
| SaaS 資料（Salesforce、Slack 等） | **Amazon AppFlow** |

## 3. Data Transfer 服務
| 服務 | 用途 |
|---|---|
| **AWS DataSync** | 地端 NFS/SMB/HDFS/物件儲存 ↔ S3/EFS/FSx，**線上**搬移與排程同步，自動加密與驗證 |
| **AWS Storage Gateway** | 地端應用持續以 NFS/SMB/iSCSI 使用雲端儲存（混合架構，不是一次性搬遷） |
| **AWS Transfer Family** | SFTP/FTPS/FTP/AS2 → S3/EFS |
| **AWS Snowball Edge** | **離線**大量資料（TB–PB），網路太慢時；也可做邊緣運算 |
| S3 Transfer Acceleration | 遠距上傳到 S3 加速 |
| Direct Connect | 長期大量持續傳輸 |

### 大小與速度估算（Sizes and speeds）
- 經驗法則：**網路傳輸需要超過 1 週** → 考慮 Snowball。
- 例：100 TB、1 Gbps 專線（實際 ~80% 利用率）≈ 100×8×1000 Gb ÷ 0.8 Gbps ≈ 1,000,000 秒 ≈ **11.6 天** → Snowball 較快。
- 小量資料（數 GB–數 TB）且頻寬足夠 → DataSync / S3 CLI。

## 4. Data Transformation — AWS Glue
- **Serverless ETL**（Apache Spark / Python shell）。
- **Glue Data Catalog**：中央 metadata 目錄（表結構），Athena、EMR、Redshift Spectrum 共用。
- **Glue Crawler**：自動掃描 S3 資料推斷 schema 建表。
- **Glue DataBrew**：視覺化資料清理（不用寫程式）。
- Glue job bookmarks：只處理新資料。
- **格式轉換 CSV → Parquet**：
  - Glue ETL job，或
  - Firehose 的 record format conversion（JSON → Parquet/ORC），或
  - Athena CTAS（`CREATE TABLE AS SELECT`）。
- **為什麼要 Parquet / ORC**：**columnar** + 壓縮 → Athena/Redshift Spectrum 只掃描需要的欄位 → **查詢更快、成本更低**。再加上 **partition**（例如按日期分資料夾）效果更好。

## 5. 資料處理運算選擇
| 需求 | 服務 |
|---|---|
| Serverless ETL | **Glue** |
| 大規模 Spark/Hadoop、需要控制叢集、用 Spot 壓成本 | **EMR**（EC2 / EKS / Serverless） |
| 簡單事件觸發轉換（小檔案） | Lambda |
| 長時間批次工作 | AWS Batch |
| 串流即時轉換 | Managed Service for Apache Flink、Firehose + Lambda |

## 6. Data Lake
### 架構
```
資料來源 → (Kinesis / Firehose / DataSync / DMS / AppFlow)
        → S3 (raw zone) → Glue ETL → S3 (curated, Parquet, partitioned)
        → Glue Data Catalog
        → Athena / Redshift Spectrum / EMR → Amazon Quick（視覺化）
```

### AWS Lake Formation
- 快速建立 data lake（匯入、清理、編目）。
- **集中細粒度權限**：資料庫/表/**欄位/列/儲存格**層級存取控制，跨帳號共享。
- 題目：「data lake 要控制不同團隊只能看到特定欄位」→ **Lake Formation**。

### 保護 Data Lake 與 Ingestion 入口
- S3：Block Public Access、bucket policy、SSE-KMS 加密、VPC endpoint。
- Kinesis / Firehose：IAM 權限、伺服器端加密（KMS）、**Interface VPC endpoint**（不經公網）。
- API Gateway 作為資料接收入口：Cognito / IAM 驗證、WAF、throttling。
- Transfer Family：限制 IP、使用 VPC endpoint 類型。

## 7. 分析與視覺化
| 服務 | 用途 |
|---|---|
| **Amazon Athena** | **Serverless SQL 直接查詢 S3**（按掃描量計費）；也有 Federated Query 查其他資料來源 |
| **Amazon Redshift** | 資料倉儲；**Redshift Spectrum** 直接查 S3；Redshift Serverless |
| **Amazon Quick**（原 Amazon QuickSight，BI 部分即 Quick Sight） | **BI 儀表板與視覺化**，serverless、可嵌入應用、ML insights |
| **Amazon OpenSearch Service** | 日誌搜尋與分析、全文搜尋、Dashboards |
| Amazon EMR | 大數據處理 |

## 考試陷阱速記
- 「ad-hoc 查詢 S3 上的 log，不想管基礎設施」→ **Athena**。
- 「Athena 查詢太慢太貴」→ 轉成 **Parquet** + **partition** + 壓縮。
- 「即時點擊流分析，多個消費者」→ **Kinesis Data Streams**。
- 「串流資料存到 S3 / Redshift，最少維運」→ **Firehose**。
- 「建立 BI 儀表板」→ **Amazon Quick (QuickSight)**。
- 「data lake 欄位層級權限」→ **Lake Formation**。
- 「從地端 NAS 每天同步檔案到 S3」→ **DataSync**。
- 「PB 級資料搬遷、網路頻寬有限」→ **Snowball Edge**。
