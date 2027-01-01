# Task 2.2：Design highly available and/or fault-tolerant architectures

## 1. HA vs Fault Tolerance
- **High Availability (HA)**：盡量不中斷，故障時短暫切換（例如 RDS Multi-AZ failover 約 1–2 分鐘）。
- **Fault Tolerance**：元件故障時**完全不中斷**（成本更高，例如 active-active）。
- 核心手法：**消除 single point of failure（SPOF）**，所有層都跨多個 AZ。

## 2. 各層 HA 做法
| 層 | 做法 |
|---|---|
| DNS | **Route 53**（100% SLA）+ health checks + failover routing |
| Edge | CloudFront（可設 **origin failover**：origin group 主備） |
| 負載平衡 | ELB 本身跨多 AZ、託管高可用 |
| 運算 | **Auto Scaling Group 跨至少 2 個 AZ**，health check 失敗自動替換 |
| 單台 EC2 自動恢復 | CloudWatch alarm + **EC2 auto recovery**（同 IP、同 instance ID） |
| DB | **RDS Multi-AZ**、Aurora（6 份資料跨 3 AZ）、DynamoDB（自動跨 3 AZ） |
| 儲存 | S3（跨 ≥3 AZ，One Zone-IA 除外）、EFS Standard（跨多 AZ）；EBS 只在單一 AZ → 靠 snapshot |
| NAT | 每個 AZ 一個 NAT Gateway |

## 3. RDS 高可用
### RDS Multi-AZ
- **Multi-AZ DB instance**：standby 在另一 AZ，**同步複寫**；故障自動 failover（DNS endpoint 不變）；**standby 不能讀**。
- **Multi-AZ DB cluster**（MySQL / PostgreSQL）：1 writer + **2 個可讀的 standby**，failover 更快（通常 < 35 秒）。
- 觸發 failover 的情況：AZ 故障、primary 故障、instance type 變更、OS patching。

### Multi-AZ vs Read Replica（必考）
| | Multi-AZ | Read Replica |
|---|---|---|
| 目的 | **HA / DR** | **擴展讀取效能** |
| 複寫 | 同步 | 非同步 |
| 可讀 | 否（instance 部署）| 可以 |
| 跨 Region | 否 | 可以 |
| Failover | 自動 | 需手動 promote |

### Amazon Aurora
- Storage 自動跨 **3 AZ 存 6 份**，可容忍失去 2 份仍可寫、失去 3 份仍可讀。
- 最多 15 個 Aurora Replicas，failover 通常 < 30 秒（replica 被 promote）。
- **Aurora Global Database**：跨 Region（最多 5 個次要 Region），複寫延遲通常 < 1 秒，**RPO ~1 秒、RTO < 1 分鐘**。
- **Aurora Serverless v2**：依負載自動調整容量。

### Amazon RDS Proxy（Proxy concepts）
- 連線池（connection pooling），減少 DB 連線數 → 適合 **Lambda 大量短連線**造成 DB 連線耗盡。
- **縮短 failover 時間**（最多約 66%），應用不需處理 DNS 變更。
- 可強制 IAM 驗證、憑證放 Secrets Manager。
- 位於應用與 DB 之間，應用改連 Proxy endpoint，程式幾乎不用改。
- 只能從 VPC 內存取，不能公開到外網。
- 不快取查詢結果：重複查詢 → ElastiCache；讀取量大 → Read Replica。
- 關鍵字：`too many connections`、Lambda + RDS、頻繁開關連線、縮短 failover 且不改程式 → RDS Proxy。

### DynamoDB
- 自動跨 3 AZ。
- **Global Tables**：多 Region、**multi-active（每個 Region 都可寫）**，用於全球低延遲 + DR。

## 4. Route 53（Global Infrastructure 的 DNS 部分）

| Routing policy | 用途 |
|---|---|
| Simple | 單一資源 |
| **Failover** | 主備：primary 健康檢查失敗 → 切到 secondary（**active-passive DR**） |
| Weighted | 依比例分流（藍綠部署、A/B 測試） |
| **Latency-based** | 導到延遲最低的 Region |
| **Geolocation** | 依使用者所在國家/洲（內容在地化、合規限制） |
| Geoproximity | 依地理距離 + bias 調整流量（需 Traffic Flow） |
| Multivalue answer | 回傳多個健康的 IP（簡易的 client-side LB，不是 ELB 替代） |
| IP-based | 依來源 IP CIDR 路由 |

- **Health checks**：監控 endpoint、其他 health checks（calculated）、或 CloudWatch alarm（用於私有資源）。
- **Alias record**：可指向 AWS 資源（ELB、CloudFront、S3 website、API Gateway），**可用在 zone apex（example.com）**，查詢免費；CNAME 不能用在 apex。

## 5. Disaster Recovery 策略（必考）

| 策略 | 說明 | RTO / RPO | 成本 |
|---|---|---|---|
| **Backup & Restore** | 只備份資料到另一 Region，災難時再建環境 | 小時級 | 最低 |
| **Pilot Light** | 核心資料持續複寫（DB 運作中），**運算資源關閉/不存在**，災難時再啟動擴展 | 數十分鐘 | 低 |
| **Warm Standby** | 完整環境以**縮小規模持續運行**，災難時 scale up | 分鐘級 | 中 |
| **Multi-site Active/Active** | 兩邊都滿載服務流量 | 接近 0 | 最高 |

- **RPO (Recovery Point Objective)**：可接受**遺失多少時間的資料**（跟備份/複寫頻率有關）。
- **RTO (Recovery Time Objective)**：可接受**停機多久**（跟恢復速度有關）。
- **AWS Elastic Disaster Recovery (DRS)**：持續區塊層級複寫地端/雲端伺服器到 AWS，RPO 秒級、RTO 分鐘級，適合 **legacy 應用不能改程式** 的情況。
- 備援環境別忘了 **Service Quotas**：DR Region 要先申請好足夠的配額（例如 EC2 vCPU 數），否則災難時開不出機器。

### AWS Elastic Disaster Recovery（DRS）
```
來源伺服器（裝 agent）→ 持續複寫 → Staging area（小型 EC2 + EBS）
                                         │ 演練 / failover
                                         └→ 啟動完整規格 EC2
```
- 來源：地端、其他雲、EC2（跨 Region / 跨 AZ）。
- 平常只付 staging area 與 DRS 費用，完整規格 EC2 在演練或 failover 時才啟動。
- 可還原到過去時間點（例如勒索軟體感染前）；來源修復後可 failback。

| | DRS | AWS Backup | AWS MGN |
|---|---|---|---|
| 用途 | 災難備援 | 集中管理備份、保留政策 | 一次性搬遷（lift-and-shift） |
| 複寫 | 持續 | 定期為主 | 持續，切換後結束 |

- 關鍵字：地端 / legacy 伺服器、不改程式、RPO 秒級 + RTO 分鐘級、低成本 → DRS。

## 6. Auto Scaling 與 Immutable Infrastructure
- **Auto Scaling Group (ASG)**：min / desired / max；跨多 AZ；health check 可用 EC2 或 **ELB health check**（建議搭 ELB 時用 ELB health check）。
- 擴展政策：
  - **Target tracking**：維持某指標（例如 CPU 50%）— 最簡單、最常選。
  - Step / Simple scaling：依 alarm 階梯式。
  - **Scheduled**：已知時段（每天 9 點上班尖峰）。
  - **Predictive**：用 ML 預測週期性流量提前擴展。
- **Launch template**（取代 launch configuration）。
- **Immutable infrastructure**：不在現有機器上修改，而是用新 AMI 建新 instance 取代（**instance refresh**、blue/green 部署）。
- **Golden AMI**：預先裝好軟體 → 開機更快（縮短擴展時間）。
- **Warm pools**：預先初始化好的 instance，加速 scale out。

## 7. 自動化確保基礎設施完整性
- **AWS CloudFormation**：IaC，可在其他 Region 快速重建環境（DR 關鍵）；StackSets 跨帳號/Region 部署。
- **AWS Config** + 自動修正（remediation）。
- **AWS Systems Manager**：Patch Manager、Run Command、Automation。
- **AWS Elastic Beanstalk**：PaaS，快速部署 web app，自動處理 ELB/ASG。

## 8. Workload Visibility
- **Amazon CloudWatch**：metrics、logs、alarms、dashboards。EC2 **記憶體與磁碟使用率**需要裝 **CloudWatch agent**（預設不收集）。
- **AWS X-Ray**：分散式追蹤，找出微服務中哪一段慢或出錯。
- **AWS Health Dashboard**：AWS 服務事件與影響你帳號的事件。

## 9. Storage 耐久性與複寫
| 服務 | 耐久/可用 |
|---|---|
| S3 Standard | 11 個 9 耐久性，跨 ≥3 AZ |
| S3 One Zone-IA | 單一 AZ，AZ 損毀資料會遺失 |
| EBS | AZ 內複寫；靠 snapshot 跨 AZ/Region |
| EFS Standard | 跨多 AZ；EFS One Zone 只在一個 AZ |
| FSx for Windows | Single-AZ 或 **Multi-AZ** 部署 |

## 10. 提升 Legacy 應用的可靠度（不能改程式）
- 放在 **ALB + ASG**（至少 min=max=1 也能自動替換壞掉的機器）。
- 用 **RDS Proxy** 處理 DB 連線問題。
- 前面加 **SQS** 或 CloudFront 減輕壓力。
- 用 **Elastic Disaster Recovery** 做 DR。
- 共享檔案改放 **EFS / FSx**，讓多台機器共用。

## 11. Purpose-built AI 服務（Domain 2 範例提到）
| 服務 | 用途 |
|---|---|
| Amazon Comprehend | NLP：情緒分析、實體擷取、PII 偵測 |
| Amazon Polly | 文字轉語音 (TTS) |
| Amazon Transcribe | 語音轉文字 |
| Amazon Translate | 翻譯 |
| Amazon Rekognition | 圖片/影片辨識（人臉、物件、不當內容） |
| Amazon Textract | 從文件擷取文字與表格 (OCR) |
| Amazon Lex | 聊天機器人 |
| Amazon SageMaker AI | 建立/訓練/部署自訂 ML 模型 |
| Amazon Bedrock | 生成式 AI 基礎模型 |

## 考試陷阱速記
- 「HA 的 DB」→ Multi-AZ；「提升讀取效能」→ Read Replica；「跨 Region DR + 低 RPO」→ Aurora Global Database / DynamoDB Global Tables。
- 「Lambda 連 RDS 連線數爆掉」→ **RDS Proxy**。
- 「RPO 數小時、成本最低」→ Backup & Restore；「RTO 分鐘級、平時縮小規模運行」→ Warm Standby；「只有 DB 持續複寫」→ Pilot Light。
- 「主站掛了自動切到靜態維護頁（S3）」→ Route 53 **failover routing** + health check。
- ASG 只放在一個 AZ = 不是 HA。
