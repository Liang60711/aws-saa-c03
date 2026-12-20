# Domain 3：Design High-Performing Architectures（24%）

> 官方來源：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03-domain3.html

| Task | 主題 | 筆記 |
|---|---|---|
| 3.1 | Determine high-performing and/or scalable storage solutions | [task-3.1-storage.md](task-3.1-storage.md) |
| 3.2 | Design high-performing and elastic compute solutions | [task-3.2-compute.md](task-3.2-compute.md) |
| 3.3 | Determine high-performing database solutions | [task-3.3-database.md](task-3.3-database.md) |
| 3.4 | Determine high-performing and/or scalable network architectures | [task-3.4-network.md](task-3.4-network.md) |
| 3.5 | Determine high-performing data ingestion and transformation solutions | [task-3.5-data-ingestion.md](task-3.5-data-ingestion.md) |

---

## Task 3.1：Determine high-performing and/or scalable storage solutions
**Knowledge of**
- Hybrid storage solutions
- Storage services 用途（Amazon S3、Amazon EFS、Amazon EBS）
- Storage types（object、file、block）

**Skills in**
- 選擇符合效能需求的儲存服務與設定
- 選擇能隨未來需求擴展的儲存服務

## Task 3.2：Design high-performing and elastic compute solutions
**Knowledge of**
- Compute services 用途（AWS Batch、Amazon EMR、AWS Fargate）
- Global infrastructure 與 edge services 支援的分散式運算
- Queuing and messaging（publish/subscribe）
- Scalability（Amazon EC2 Auto Scaling、AWS Auto Scaling）
- Serverless（AWS Lambda、Fargate）
- Container orchestration（Amazon ECS、Amazon EKS）

**Skills in**
- 解耦工作負載讓元件獨立擴展
- 找出觸發擴展的指標與條件
- 選擇合適的運算選項與功能（EC2 instance types）
- 選擇合適的資源類型與大小（例如 Lambda 記憶體）

## Task 3.3：Determine high-performing database solutions
**Knowledge of**
- Global infrastructure（AZ、Region）
- Caching（Amazon ElastiCache）
- Data access patterns（read-intensive vs write-intensive）
- Database capacity planning（capacity units、instance types、Provisioned IOPS）
- Database connections and proxies
- Database engines 用途（heterogeneous / homogeneous migrations）
- Database replication（read replicas）
- Database types（serverless、relational vs non-relational、in-memory）

**Skills in**
- 設定 read replicas
- 設計資料庫架構
- 選擇 DB engine（MySQL vs PostgreSQL）
- 選擇 DB type（Amazon Aurora、Amazon DynamoDB）
- 整合快取

## Task 3.4：Determine high-performing and/or scalable network architectures
**Knowledge of**
- Edge networking（Amazon CloudFront、AWS Global Accelerator）
- Network 設計（subnet tiers、routing、IP addressing）
- Load balancing（ALB）
- Network connection options（AWS VPN、AWS Direct Connect、AWS PrivateLink）

**Skills in**
- 建立各種架構的網路拓撲（global、hybrid、multi-tier）
- 設計可擴展的網路設定
- 決定資源的擺放位置
- 選擇負載平衡策略

## Task 3.5：Determine high-performing data ingestion and transformation solutions
**Knowledge of**
- Data analytics / visualization（Amazon Athena、AWS Lake Formation、Amazon Quick）
- Data ingestion patterns（frequency）
- Data transfer（AWS DataSync、AWS Storage Gateway）
- Data transformation（AWS Glue）
- Secure access to ingestion access points
- 符合需求的大小與速度
- Streaming（Amazon Kinesis）

**Skills in**
- 建立並保護 data lakes
- 設計 data streaming 架構
- 設計 data transfer 方案
- 實作視覺化策略
- 選擇資料處理運算（Amazon EMR）
- 選擇 ingestion 設定
- 資料格式轉換（.csv → .parquet）
