# Task 4.1：Design cost-optimized storage solutions

## 0. 成本管理工具（Domain 4 所有 task 共用）

| 工具 | 用途 |
|---|---|
| **AWS Cost Explorer** | 視覺化**過去**成本與用量、篩選分組、**預測未來 12 個月**、RI / Savings Plans 建議 |
| **AWS Budgets** | 設定預算（成本、用量、RI/SP 使用率與覆蓋率），**超過或預測超過時發通知**；Budget actions 可自動套用 IAM/SCP 限制或停止 EC2/RDS |
| **AWS Cost and Usage Report (CUR)** / Data Exports | **最詳細**的逐小時、逐資源帳單資料，輸出到 S3，用 Athena / QuickSight 分析 |
| **Cost Anomaly Detection** | 用 ML 偵測異常花費 |
| **AWS Compute Optimizer** | 依使用率建議 EC2、ASG、EBS、Lambda、ECS 的 right-sizing |
| **AWS Trusted Advisor** | 最佳實務檢查（成本、效能、安全、容錯、service limits），例如閒置資源、低使用率 EC2 |
| AWS Pricing Calculator | 事前估算架構成本 |

### Cost Management Features
- **Cost allocation tags**：為資源加 tag（如 `Project`、`CostCenter`），在 Billing 中**啟用**後才會出現在報表，用來分攤成本。分為 AWS-generated 與 user-defined。
- **Multi-account billing（Consolidated billing, AWS Organizations）**：
  - 一張帳單；
  - **用量合併計算 volume discount**（例如 S3 階梯價格）；
  - **RI 與 Savings Plans 折扣可跨帳號共享**（可關閉）。
- AWS Cost Categories：自訂成本分類規則。

## 1. S3 儲存類別（必背）

| 類別 | 適用存取模式 | 最低存放天數 | 取回費 | AZ |
|---|---|---|---|---|
| **S3 Standard** | 頻繁存取 | — | 無 | ≥3 |
| **S3 Intelligent-Tiering** | **存取模式未知或會變** | — | 無（有小額監控費） | ≥3 |
| **S3 Standard-IA** | 不常存取但要立即取得 | 30 天 | 有 | ≥3 |
| **S3 One Zone-IA** | 不常存取、**可重建的資料** | 30 天 | 有 | **1** |
| **S3 Glacier Instant Retrieval** | 每季存取一次、要**毫秒**取得 | 90 天 | 有 | ≥3 |
| **S3 Glacier Flexible Retrieval** | 封存，取回 **分鐘到小時**（Expedited 1–5 分、Standard 3–5 小時、Bulk 5–12 小時） | 90 天 | 有 | ≥3 |
| **S3 Glacier Deep Archive** | 長期封存（法規 7–10 年），**最便宜**，取回 **12–48 小時** | 180 天 | 有 | ≥3 |
| S3 Express One Zone | 極低延遲 | — | — | 1 |

- **Intelligent-Tiering**：自動在 Frequent / Infrequent（30 天）/ Archive Instant（90 天）層之間移動；可選開啟 Archive / Deep Archive 層。**不收取回費**。
- 小物件（<128 KB）在 IA 類別按 128 KB 計費、Intelligent-Tiering 不會自動搬移 → 小檔案多時要注意。

## 2. S3 Lifecycle（Data lifecycles / Storage tiering）
- **Transition actions**：例如 30 天 → Standard-IA，90 天 → Glacier Flexible，365 天 → Deep Archive。
- **Expiration actions**：刪除過期物件、刪除**舊版本（noncurrent versions）**、清除**未完成的 multipart upload**（隱藏的成本！）。
- 可依 prefix 或 tag 套用。
- **S3 Storage Class Analysis**：分析存取模式，幫你決定何時轉到 IA。
- **S3 Storage Lens**：整個組織的 S3 用量與成本可視化。

## 3. 存取選項
- **Requester Pays**：由**下載者**付資料傳輸與請求費用（bucket 擁有者只付儲存）。適合分享大型資料集給其他 AWS 帳號。請求者必須是已驗證的 AWS 帳號。
- **S3 Access Points**：簡化大量應用的存取管理。
- CloudFront 前置 S3：降低 S3 請求數與 data transfer 費用（S3 → CloudFront 傳輸免費）。

## 4. 批次上傳 vs 個別上傳
- S3 按**請求次數**收費 → 大量小檔案個別 PUT 成本高。
- 優化：在來源端**先合併/壓縮成大檔**再上傳、使用 **Firehose buffer** 合併小筆資料、或用 S3 Batch Operations 處理大量物件。
- 大檔案用 multipart upload；記得 lifecycle 清除失敗的 multipart。

## 5. Block Storage 成本
| 需求 | 最便宜選擇 |
|---|---|
| 一般 SSD | **gp3**（比 gp2 約便宜 20%，IOPS/吞吐獨立設定，不用為了 IOPS 加大容量） |
| 大量循序讀取（log、大數據） | **st1** |
| 冷資料、很少存取 | **sc1** |
| 高 IOPS 才用 | io2 |

- 刪除未掛載的 EBS volume、舊 snapshot（**Data Lifecycle Manager** 自動清理）。
- **EBS Snapshots Archive**：很少用的 snapshot 移到封存層，便宜約 75%（最少 90 天，還原需 24–72 小時）。
- EBS **Elastic Volumes**：線上調整大小/類型 → 先配小一點，需要時再加。

## 6. 正確容量與 Storage Auto Scaling
- 不要過度配置：EBS 依實際用量調整；**EFS / S3 按實際用量計費**（無需預先配置）。
- **RDS Storage Auto Scaling**：容量不足時自動擴增，避免一開始配太大。
- FSx：選適當的 throughput capacity；FSx for Windows 可選 HDD 降成本；啟用**資料去重**。
- **EFS lifecycle management**：不常用檔案自動移到 EFS IA / Archive（可省約 90%+）。

## 7. 備份與封存方案
| 需求 | 解法 |
|---|---|
| 集中、跨服務備份政策 | **AWS Backup**（可設定移到 cold storage） |
| 長期合規封存、最低成本 | **S3 Glacier Deep Archive** |
| 取代地端磁帶 | **Tape Gateway** → S3 Glacier / Deep Archive |
| 備份需偶爾快速取回 | Glacier Instant Retrieval |

## 8. 資料遷移的最低成本方式
| 情境 | 選擇 |
|---|---|
| 頻寬足夠、持續同步 | **DataSync**（按 GB 計費） |
| 資料量極大（數十 TB–PB）、頻寬有限、一次性 | **Snowball Edge**（**流入 AWS 的傳輸免費**，按裝置/天數計費） |
| 檔案透過 SFTP 送進來 | Transfer Family |
| 地端應用持續使用雲端儲存 | Storage Gateway |
| 小量 | 直接透過 internet 上傳（**inbound data transfer 免費**） |

## 9. 最具成本效益的儲存服務
- 物件、大量、便宜 → **S3**（再搭配 lifecycle）。
- 共享 Linux 檔案 → EFS + IA lifecycle；只在單 AZ 且可接受 → **EFS One Zone**。
- Windows 共享 → FSx for Windows（HDD 選項更便宜）。
- 暫存 → Instance Store（已含在 instance 價格中）。

## 考試陷阱速記
- 「存取模式不可預測」→ **Intelligent-Tiering**。
- 「30 天後很少存取，但要立即取得」→ Standard-IA（One Zone-IA 只有在資料可重建時才選）。
- 「保存 7 年，很少讀取，最便宜」→ **Glacier Deep Archive**。
- 「分享大型資料集，讓對方付下載費」→ **Requester Pays**。
- 「S3 成本莫名其妙很高」→ 檢查舊版本（versioning）和未完成的 multipart upload。
- 「找出各部門的花費」→ **Cost allocation tags** + Cost Explorer。
- 「花費超過預算時通知」→ **AWS Budgets**。
