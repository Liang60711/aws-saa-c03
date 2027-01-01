# Task 3.2：Design high-performing and elastic compute solutions

## 1. EC2 Instance Families
命名：`m7g.xlarge` → `m` 家族、`7` 世代、`g` 處理器/特性（g = Graviton ARM，a = AMD，i = Intel，n = 網路強化，d = 本地 NVMe）、`xlarge` 大小。

| 家族 | 類型 | 用途 |
|---|---|---|
| **T**（t3, t4g） | Burstable（CPU credits） | 低負載偶爾尖峰：dev/test、小型網站 |
| **M** | General purpose | 平衡型：應用伺服器 |
| **C** | **Compute optimized** | 批次處理、高效能 web server、遊戲伺服器、HPC、ML 推論 |
| **R / X / z** | **Memory optimized** | 記憶體內 DB、大型快取、即時大數據分析 |
| **I / D / H** | **Storage optimized** | 高循序/隨機 I/O 的本地儲存：NoSQL、資料倉儲、OLTP |
| **P / G / Trn / Inf** | Accelerated computing | GPU、ML 訓練（P、Trn）、推論（Inf、G）、圖形 |
| **Hpc** | HPC 專用 | 緊密耦合 HPC |

- **Graviton（ARM）**：同等效能更便宜（最多約 40% 價格效能提升）。
- 「Right sizing」：用 **AWS Compute Optimizer** 依實際使用率建議 instance 大小。

### 「Optimized」指的是加強哪種資源（效能），不是成本
| 家族 | 加強的資源 | 意思 |
|---|---|---|
| Compute optimized（C） | **CPU** | CPU 比例特別高 |
| Memory optimized（R/X） | **記憶體** | 記憶體比例特別高 |
| **Storage optimized（I/D/H）** | **本地儲存 I/O** | 本地磁碟的**讀寫效能與容量**特別強 |
| Accelerated computing（P/G） | **GPU / 加速器** | 有 GPU |

- Storage optimized 都附帶 **Instance Store**，原因是**要達到最高 I/O 效能**（本地 NVMe 可達數百萬 IOPS；EBS 走網路，io2 Block Express 上限 256,000），不是為了省錢。
- 只有 D 系列（大容量 HDD）在「每 TB 成本」上有優勢。
- 題目講「最低成本」→ 往 Spot / Savings Plans / gp3 / S3 lifecycle 想，跟 instance 家族無關。

### 名稱後綴（屬性字母）
| 後綴 | 意思 | 例子 |
|---|---|---|
| **a** | **AMD** 處理器（比同級 Intel 便宜約 10%） | t3a、m5a、c5a |
| **g** | **AWS Graviton**（ARM） | t4g、m7g、c7g |
| **i** | Intel 處理器 | m6i、c7i |
| **d** | 附帶本地 NVMe **Instance Store** | m5d、c6gd |
| **n** | 網路強化（更高頻寬） | c5n、m5dn |
| **e** | 額外的記憶體或儲存容量 | r6e、i7ie |
| **z** | 高 CPU 時脈 | m5zn |
| **flex** | Flex instance，價格較低，適合不需持續滿載 CPU 的工作 | m7i-flex |

- 可以組合：`m5dn` = M 家族、第 5 代、有 Instance Store、網路強化。
- 後綴**不是家族**，家族看第一個字母（t3a 仍是 **T 家族**，只是用 AMD CPU）。

## 2. Placement Groups
| 類型 | 說明 | 用途 |
|---|---|---|
| **Cluster** | 同一 AZ、同一機架附近 | **最低延遲、最高網路吞吐**（HPC、緊密耦合） |
| **Spread** | 每台在不同實體機架（每 AZ 最多 7 台） | **關鍵 instance 互相隔離**、降低同時故障風險 |
| **Partition** | 分成多個 partition，partition 間不共用機架（每 AZ 最多 7 個 partition） | 大型分散式系統：**HDFS、HBase、Cassandra、Kafka** |

## 3. 高效能網路
- **Enhanced Networking (ENA)**：最高 100+ Gbps、較低延遲。
- **Elastic Fabric Adapter (EFA)**：HPC / ML 的 **MPI** 低延遲節點間通訊（OS bypass，Linux）。

## 4. Auto Scaling
- **Amazon EC2 Auto Scaling**：針對 EC2 ASG。
- **AWS Auto Scaling**：統一設定多種資源的擴展（ECS service、DynamoDB、Aurora replicas、Spot Fleet）。
- **Application Auto Scaling**：底層機制，支援 ECS、DynamoDB、Lambda provisioned concurrency 等。

### 擴展指標的選擇
| 工作類型 | 建議指標 |
|---|---|
| Web 應用 | ALB `RequestCountPerTarget`、CPU |
| 佇列消費者 | **SQS backlog per instance**（佇列訊息數 ÷ instance 數） |
| 記憶體密集 | 自訂 CloudWatch metric（需 CloudWatch agent） |

- **Cooldown / instance warmup**：避免剛擴展完又連續觸發。
- 開機太慢 → 使用 **Golden AMI** 或 **Warm pools**。

### Target Tracking
- 設定目標值（例如平均 CPU 50%），ASG 自動加減機器維持；CloudWatch alarm 自動建立。
- 指標須隨機器數反向變動（加機器 → 數值下降）：
  - 適合：平均 CPU、`ALBRequestCountPerTarget`、backlog per instance
  - 不適合：ALB 總請求數、queue 訊息總數
- I/O 等待型工作（等外部 API、DB）：CPU 低但工作堆積 → 不用 CPU 當指標。

**考試關鍵字**
- 維持 CPU 在某百分比、設定最簡單 → Target tracking
- SQS 訊息堆積、CPU 很低、沒有 scale out → 改用 **backlog per instance**

## 5. Lambda 效能調校
- **記憶體 128 MB–10,240 MB；CPU 與記憶體成比例** → CPU 密集的函式增加記憶體可以變快（且可能總成本更低）。
- 最長 15 分鐘、/tmp 暫存最多 10 GB。
- **冷啟動**：用 **Provisioned Concurrency**（或 Java 用 SnapStart）。
- 並發上限預設每 Region 1,000（可申請提高）；**Reserved concurrency** 保留/限制某函式並發。
- Lambda 放 VPC 中時要存取網際網路 → 需要 **NAT Gateway**（Lambda 在 VPC 中沒有 public IP）。
- **Lambda@Edge / CloudFront Functions**：在 edge 執行程式（改 header、URL rewrite、A/B 測試）。CloudFront Functions 更輕量、更便宜。

## 6. Containers
| 選擇 | 何時用 |
|---|---|
| ECS on **Fargate** | 不想管伺服器、按 task 計費 |
| ECS on **EC2** | 需要特定 instance（GPU）、想用 RI/Spot 壓成本、需控制主機 |
| **EKS** | 已有 Kubernetes、多雲可攜性 |
| EKS Anywhere / ECS Anywhere | 在地端跑 |

- ECS Service Auto Scaling：依 CPU / 記憶體 / ALB 請求數調整 task 數。
- EKS 的節點擴展：Cluster Autoscaler 或 **Karpenter**。

## 7. 批次與大數據運算
| 服務 | 用途 |
|---|---|
| **AWS Batch** | 批次工作（任意長度，不受 15 分鐘限制），自動配置 EC2/Spot/Fargate，依 job queue 排程 |
| **Amazon EMR** | 託管 **Hadoop / Spark / Hive / Presto / HBase** 大數據處理；可用 Spot task nodes 省錢；EMR Serverless |
| **AWS Glue** | Serverless **ETL**（Spark），data catalog |
| AWS ParallelCluster | 建立 HPC 叢集 |

## 8. 分散式運算與 Edge
- **CloudFront + Lambda@Edge**：在離使用者最近的地方處理請求。
- **AWS Outposts**：AWS 硬體放在客戶機房（低延遲存取地端系統、資料落地要求）。
- **AWS Local Zones**：把運算放到大城市附近（個位數 ms 延遲）。
- **AWS Wavelength**：放在 5G 電信網路邊緣。
- **AWS Global Accelerator**：讓全球使用者透過 AWS 骨幹網路連到你的應用。

## 9. 解耦讓元件獨立擴展
```
Web tier (ASG) → SQS → Worker tier (ASG，依 queue 深度擴展)
```
- 前端尖峰時 SQS 吸收流量，後端按自己速度處理。
- 用 SNS/EventBridge 讓多個下游服務獨立訂閱。

## 考試陷阱速記
- 「HPC 節點間需最低延遲」→ **Cluster placement group + EFA**。
- 「關鍵少量 instance 不能同時故障」→ **Spread placement group**。
- 「Lambda 執行太慢且是 CPU 密集」→ **增加記憶體**。
- 「工作超過 15 分鐘」→ 不是 Lambda → Batch / ECS / EC2。
- 「Spark / Hadoop」→ EMR；「serverless ETL」→ Glue。
- 「記憶體使用率要用來擴展」→ 安裝 CloudWatch agent 推自訂指標。
