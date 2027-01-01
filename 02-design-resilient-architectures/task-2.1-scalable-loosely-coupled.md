# Task 2.1：Design scalable and loosely coupled architectures

## 1. Scaling 基本觀念
- **Vertical scaling（scale up）**：換更大的 instance。有上限、通常需要停機。
- **Horizontal scaling（scale out）**：加更多 instance，搭配 ELB + Auto Scaling。**雲端首選**。
- 要能 horizontal scaling，應用必須 **stateless**：
  - Session 不存在本機 → 存到 **ElastiCache (Redis)** 或 **DynamoDB**。
  - 上傳檔案不存在本機磁碟 → 存到 **S3** 或 **EFS**。
  - ALB **sticky session** 是權宜做法，會讓負載不平均，非最佳解。

## 2. Loose Coupling（解耦）服務比較（必考）

| 服務 | 模式 | 重點 |
|---|---|---|
| **Amazon SQS** | Queue（pull） | 緩衝流量、生產者與消費者獨立擴展；訊息保留 1 分鐘–14 天（預設 4 天）；單一訊息上限 256 KB（更大用 S3 + Extended Client） |
| **Amazon SNS** | Pub/Sub（push） | 一則訊息推給多個 subscriber（SQS、Lambda、HTTP、Email、SMS） |
| **Amazon EventBridge** | Event bus | 依規則路由事件，可接 SaaS 事件、AWS 服務事件、**排程（cron）** |
| **Amazon Kinesis Data Streams** | Stream | 即時、可重播、多個消費者、依 shard 保序 |
| **Amazon MQ** | 託管 ActiveMQ / RabbitMQ | 地端已用 **MQTT/AMQP/STOMP/JMS** 等標準協定，遷移時**不想改程式** |
| **AWS Step Functions** | Workflow | 多步驟流程編排、重試、錯誤處理、人工審核等待 |

### SQS 重點
- **Standard**：幾乎無限吞吐、at-least-once（可能重複）、順序盡力而為。
- **FIFO**：**嚴格順序**、**exactly-once processing**、吞吐有上限（300 TPS，batch 3,000；high throughput mode 更高）；queue 名稱以 `.fifo` 結尾；用 Message Group ID 分組保序。
- **Visibility timeout**：消費者取走後隱藏的時間（預設 30 秒）。處理時間 > timeout → 訊息會被重複處理 → **調大 visibility timeout**。
- **Dead-letter queue (DLQ)**：失敗超過 `maxReceiveCount` 次的訊息移過去。
- **Long polling**（`ReceiveMessageWaitTimeSeconds` 1–20 秒）：減少空回應、降低成本。
- **Delay queue**：訊息延遲 0–15 分鐘才可見。
- Auto Scaling 依 **SQS queue 長度（ApproximateNumberOfMessagesVisible / backlog per instance）** 擴展消費者 EC2。

#### SQS 訊息生命週期
```mermaid
flowchart TD
    P["Producer 送出訊息"] --> D["延遲中，收不到<br/>Delay queue 0–15 分鐘"]
    D -->|"delay 結束（預設 0 秒）"| V["可見，等待取走<br/>Standard / FIFO 決定順序"]
    V -->|"Consumer 取走（Long polling 等訊息）"| H["處理中，對其他 consumer 隱藏<br/>Visibility timeout 倒數"]
    H -->|"處理完成 → DeleteMessage"| X["訊息刪除"]
    H -->|"timeout 到期仍未刪除"| R{"取走次數已達<br/>maxReceiveCount？"}
    R -->|"否"| V
    R -->|"是（有設 DLQ）"| Q["Dead-letter queue"]
```

- Delay queue：取走**前**隱藏；Visibility timeout：取走**後**隱藏。
- 取走 ≠ 刪除：consumer 須呼叫 `DeleteMessage`，否則 timeout 到期後重新可見。
- Visibility timeout 與 DLQ：每次逾時未刪 → 重新取走、次數累加 → 超過 `maxReceiveCount` 進 DLQ。
- 超過保留期限（預設 4 天）→ 不論是否處理過，自動刪除。

### SNS + SQS Fan-out
```
Producer → SNS Topic → SQS Queue A → 服務 A
                     → SQS Queue B → 服務 B
                     → Lambda
```
- 一個事件要給多個服務**各自**處理、且要可靠（不遺失）→ **SNS fan-out 到多個 SQS**。
- S3 event 要送到多個目的地 → S3 → SNS → 多個 SQS（或 S3 → EventBridge）。
- SNS FIFO topic 可搭配 SQS FIFO 保序。
- SNS **message filtering**：subscriber 只收符合條件的訊息。

## 3. Event-driven Architecture
- S3 上傳 → 觸發 Lambda 處理（縮圖、轉檔）。
- DynamoDB Streams → Lambda（資料變更觸發後續動作）。
- EventBridge rule：例如「EC2 狀態變更 → 通知」「每天 2 點執行 Lambda」。
- 優點：元件彼此獨立、失敗隔離、各自擴展。

## 4. API 管理 — Amazon API Gateway
- 類型：**REST API**（功能最多：API key、usage plans、request validation、caching）、**HTTP API**（更便宜、更低延遲）、**WebSocket API**（雙向即時）。
- 常見架構：API Gateway → Lambda → DynamoDB（全 serverless）。
- 功能：**throttling**（預設帳號每 Region 10,000 RPS）、**caching**、驗證（IAM、Cognito、Lambda authorizer）、usage plans + API keys。
- Endpoint 類型：Edge-optimized、Regional、Private（只能從 VPC 透過 interface endpoint 存取）。

## 5. Serverless
| 服務 | 重點 |
|---|---|
| **AWS Lambda** | 最長執行 **15 分鐘**；記憶體 128 MB–10 GB（CPU 隨記憶體增加）；依請求計費；可放在 VPC 中存取 RDS；**Provisioned concurrency** 消除冷啟動；**Reserved concurrency** 限制並發 |
| **AWS Fargate** | Serverless 的 container 運算（搭配 ECS 或 EKS），不用管 EC2 |
| DynamoDB、S3、SQS、SNS、API Gateway、Step Functions、EventBridge、Aurora Serverless | 都是 serverless 構件 |

> 長時間（>15 分鐘）執行的工作 → 不能用 Lambda → 改用 **ECS/Fargate、AWS Batch 或 EC2**。

## 6. Containers
- **Amazon ECS**：AWS 原生 container orchestration。Launch type：**EC2**（自己管機器）或 **Fargate**（serverless）。
  - ECS **Task Role**：讓 container 取得 IAM 權限。
- **Amazon EKS**：託管 Kubernetes。題目提到「已經用 Kubernetes」「要可攜、開源」→ EKS。
- **Amazon ECR**：Container image registry。
- **AWS App Runner**：從原始碼或 image 直接部署 web app，最少設定。
- 遷移到 containers 的理由：一致的環境、密度更高、快速部署、微服務。

## 7. Load Balancing（Elastic Load Balancing）

| | ALB | NLB | GWLB |
|---|---|---|---|
| 層級 | **L7**（HTTP/HTTPS/gRPC） | **L4**（TCP/UDP/TLS） | L3（GENEVE） |
| 路由 | path、host、header、query string、HTTP method | port | — |
| 特性 | 可接 Lambda、WAF、Cognito 驗證、WebSocket | **靜態 IP / 每 AZ 可配 Elastic IP**、百萬 RPS、超低延遲、保留來源 IP | 串第三方防火牆/IDS 設備 |
| 典型題 | 微服務依路徑分流（/api、/images） | 遊戲、IoT、需要固定 IP 給客戶白名單 | 流量檢查設備 |

- **Cross-zone load balancing**：ALB 預設開（免費）；NLB 預設關（開了要收跨 AZ 費用）。
- **Connection draining / deregistration delay**：下線前讓進行中的請求完成（詳見下方）。
- Health check 失敗 → 不再送流量給該 target。

### ELB Health Check
| | EC2 status check | ELB health check |
|---|---|---|
| 檢查對象 | 機器、底層硬體 | 應用程式是否正常回應 |
| 應用程式當掉但 EC2 仍在執行 | 偵測不到 | 偵測得到（HTTP/HTTPS） |
| ASG 採用 | 預設 | **需手動啟用** |

- ALB：HTTP/HTTPS，檢查指定路徑（例如 `/health`），預設回 `200` 為健康。
- NLB：TCP / HTTP / HTTPS；TCP 只確認 port 可連，偵測不到 5xx。
- ELB 只停止送流量，**替換機器由 ASG 負責**。
- **Health check grace period**（ASG 設定）：新機器啟動後，暫不因檢查失敗而被替換的時間。
- `/health` 避免檢查共用依賴（例如 DB）：DB 短暫斷線 → 全部 unhealthy → ASG 整批替換。

**考試關鍵字**
- ALB 標記 unhealthy，ASG 卻沒替換 → ASG 啟用 **ELB health check**
- 新機器剛啟動就不斷被終止 → 調長 **health check grace period**
- NLB 後面的應用程式出錯沒被發現 → TCP 檢查改成 HTTP/HTTPS

### Gateway Load Balancer（GWLB）
- 用途：流量透明地導到第三方檢查設備（防火牆、IDS/IPS），應用程式不用改。
- GWLB 只負責轉送與分流，檢查由後端設備執行；設備可水平擴展，故障自動避開。
- **GWLB Endpoint**：流量入口，由 route table 指向；設備可集中在獨立 VPC，供多個 VPC 共用。
- 協定：**GENEVE，port 6081**。

```
Internet → IGW → GWLB Endpoint → GWLB → 防火牆設備
                      │  ↑                  │
                      │  └──── 檢查後返回 ───┘
                      └→ 應用程式
```

- 關鍵字：第三方 virtual appliance、transparent 流量檢查 → GWLB；AWS 託管防火牆 → Network Firewall；SQL Injection / XSS → WAF。

### Deregistration Delay（Connection Draining）
**一句話**：target 要從 Load Balancer 移除時，**不要立刻切斷**，先停止送「新」請求，再給「進行中」的請求一段時間跑完。

- 名稱：ALB / NLB（target group 設定）叫 **Deregistration delay**；CLB 叫 **Connection draining**，兩者是同一個概念。
- **預設 300 秒**，可以設 **0–3600 秒**。

```
target 開始 deregister（例如 ASG scale-in、部署替換、手動移除）
   │
   ├─ 新請求：立刻停止轉送到這台 ✋，改送到其他健康的 target
   ├─ 進行中的請求：繼續處理 ⏳，直到完成或超過 delay 時間
   │
   └─ 全部完成或時間到 → target 正式移除 → ASG 才 terminate 這台
```

**沒有這個機制會怎樣**：使用者正在上傳檔案或結帳時，機器被直接關掉 → 請求失敗、出現 5xx 錯誤。

**什麼時候會觸發**
- ASG **scale-in**（縮減機器）
- **部署更新**（instance refresh、rolling update、blue/green 切換）
- 手動把 target 從 target group 移除
- （注意：health check 失敗的 target 也會停止收新流量）

**怎麼設定時間**
| 情境 | 建議 |
|---|---|
| 請求很短（一般 API，幾百毫秒） | **調小**（例如 30 秒）→ 縮減與部署更快 |
| 長請求（大檔案上傳/下載、長時間處理、WebSocket） | **調大**，確保請求跑完 |
| 設為 0 | 立刻移除，不等待（可能中斷進行中的請求） |

**考試關鍵字**
- 「scale-in 或部署時，使用者的請求被中斷 / 出現錯誤」→ 啟用或**調大 deregistration delay**
- 「縮減或部署太慢，因為一直在等」→ **調小 deregistration delay**
- 跟 ASG **lifecycle hook** 的區別：deregistration delay 處理「**LB 層的進行中請求**」；lifecycle hook 處理「**機器關閉前要做的事**」（例如把 log 存到 S3）。

## 8. Caching 策略

| 層級 | 服務 |
|---|---|
| Edge（靜態內容、API） | **Amazon CloudFront** |
| API | API Gateway caching |
| Application / Session | **Amazon ElastiCache**（Redis OSS / Valkey / Memcached） |
| DynamoDB 讀取 | **DAX**（微秒級） |
| DB 讀取分流 | RDS / Aurora **Read Replicas** |

- **Lazy loading (cache-aside)**：讀不到才去 DB 撈並寫入快取；可能有舊資料 → 配 TTL。
- **Write-through**：寫 DB 時同時更新快取；資料新但多寫入成本。

## 9. Read Replicas 什麼時候用
- **讀多寫少**的工作負載，把讀取（報表、分析查詢）分流到 replica。
- **非同步複寫** → 可能有些微延遲（eventual consistency）。
- RDS：最多 15 個（MySQL/MariaDB/PostgreSQL/Oracle/SQL Server 各有限制）；可跨 Region；**可以 promote 成獨立 DB**（DR 用）。
- Aurora：最多 15 個，共用 storage，延遲極低；**Reader endpoint** 自動分散讀取。
- 注意：Read replica 是**擴展讀取**，不是 HA 的主要方式（HA 用 **Multi-AZ**）。

## 10. Storage Types
| 類型 | 服務 | 特性 |
|---|---|---|
| **Object** | S3 | 無限容量、HTTP 存取、11 個 9 耐久性、不能直接 mount 當檔案系統 |
| **File** | EFS（Linux/NFS）、FSx（Windows SMB、Lustre、NetApp ONTAP、OpenZFS） | 多台同時掛載、共享 |
| **Block** | EBS、Instance Store | 單台 EC2 掛載（io1/io2 可 Multi-Attach）、低延遲、綁 AZ |

## 11. Multi-tier 架構
```
Route 53 → CloudFront → ALB → Auto Scaling Group (EC2, 跨多 AZ)
                                    → ElastiCache
                                    → RDS Multi-AZ (+ Read Replica)
靜態檔 → S3（CloudFront origin）
```

## 12. 其他託管服務用途
- **AWS Transfer Family**：託管 **SFTP / FTPS / FTP / AS2**，後端是 S3 或 EFS。題目：「合作夥伴用 SFTP 上傳檔案，不想管伺服器」→ Transfer Family。
- **AWS Step Functions**：編排多個 Lambda / 服務，有視覺化流程、內建重試；Standard（長時間，最長 1 年）vs Express（高量、短時間）。
- **AWS Batch**：批次運算，自動管理 EC2 / Spot / Fargate 資源。

### Step Functions：Standard vs Express
| | Standard | Express |
|---|---|---|
| 最長時間 | **1 年** | **5 分鐘** |
| 執行保證 | **exactly-once** | 非同步：at-least-once；同步：at-most-once |
| 計費 | 狀態轉換次數 | 執行次數、時間、記憶體 |
| 執行紀錄 | 主控台可查每一步 | 需送 CloudWatch Logs |
| 人工審核（callback） | 支援 | 不支援 |

- Express 非同步可能重複執行 → 動作須冪等。
- 建立後不能轉換類型，需重建。
- 可混用：Standard 管整體流程，量大且短的步驟交給 Express。

**考試關鍵字**
- 長時間執行、人工審核、不可重複（例如扣款）、稽核紀錄 → Standard
- 高流量、短時間、IoT / 串流資料處理、省成本 → Express
- API Gateway 呼叫後需立即取得結果 → Synchronous Express

## 考試陷阱速記
- 「突發流量造成後端過載 / 訂單不能遺失」→ 前面加 **SQS** 緩衝。
- 「需要嚴格順序且不重複」→ **SQS FIFO**。
- 「一個事件通知多個系統」→ **SNS fan-out**。
- 「多步驟流程且要協調、等待人工審核」→ **Step Functions**。
- 「從地端 RabbitMQ/ActiveMQ 遷移，不改程式」→ **Amazon MQ**。
- 「把 monolith 拆成微服務、不想管伺服器」→ ECS on Fargate 或 Lambda。
