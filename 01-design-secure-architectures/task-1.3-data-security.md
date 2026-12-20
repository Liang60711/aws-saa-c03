# Task 1.3：Determine appropriate data security controls

## 1. 靜態加密（Encryption at Rest）— AWS KMS

### KMS 金鑰類型
| 類型 | 管理者 | 輪替 | Key policy 可改 | 費用 |
|---|---|---|---|---|
| AWS owned key | AWS（看不到） | AWS | 否 | 免費 |
| AWS managed key (`aws/s3`, `aws/ebs`…) | AWS | 自動（每年） | **否** | 免月費，API 呼叫計費 |
| **Customer managed key (CMK)** | 客戶 | 可開自動輪替（預設 1 年，可設 90–2560 天）或手動 | **可以** | 月費 + API |

- 需要「控制誰能用金鑰」「跨帳號分享加密資料」「自訂輪替」→ **Customer managed key**。
- **跨帳號分享加密的 EBS snapshot / AMI** → 必須用 CMK，並在 key policy 授權對方帳號（AWS managed key 不能分享）。
- **Envelope encryption**：KMS 產生 data key 加密資料，data key 再用 KMS key 加密；KMS 直接加密上限 4 KB。
- KMS key 是 **Region 範圍**；需要跨 Region → **Multi-Region keys**。
- 刪除 KMS key 有 7–30 天等待期。

### KMS Key Policy
- 每個 KMS key 都有 key policy（resource-based），**是存取控制的主要依據**。
- 需在 key policy 允許帳號後，IAM policy 才能生效。
- 可用 **grants** 做臨時、程式化授權。

### AWS CloudHSM
- **單一租戶**專屬硬體 HSM、FIPS 140-2 Level 3、**客戶完全掌控金鑰，AWS 無法存取**。
- 題目出現「法規要求專屬 HSM」「客戶自行管理金鑰，AWS 不能碰」→ CloudHSM（或 KMS custom key store 背後接 CloudHSM）。

### 各服務加密重點
| 服務 | 重點 |
|---|---|
| **S3** | 預設 SSE-S3 加密；SSE-KMS（可稽核金鑰使用）；**DSSE-KMS**（雙層）；SSE-C（客戶提供金鑰，必須 HTTPS）；client-side encryption |
| **EBS** | 建立時決定是否加密；可設定**帳號層級預設加密**；未加密 volume → snapshot → 複製時加密 → 建新 volume |
| **RDS** | **只能在建立時**啟用加密；未加密 DB → snapshot → copy snapshot（加密）→ restore |
| **DynamoDB** | 預設加密（AWS owned / managed / CMK 可選） |
| EFS | 建立時啟用靜態加密；傳輸加密用 mount helper TLS |

## 2. 傳輸加密（Encryption in Transit）
- **AWS Certificate Manager (ACM)**：免費的公開 SSL/TLS 憑證、**自動續約**。
  - 可整合：ELB、CloudFront、API Gateway 等。**不能直接裝在 EC2 上**（公開憑證不能匯出）。
  - **CloudFront 用的 ACM 憑證必須在 us-east-1**。
  - 匯入的第三方憑證**不會自動續約**，需要自行監控（ACM 會發到期事件，AWS Config rule 可檢查）。
- 強制 HTTPS：
  - S3 bucket policy 拒絕 `aws:SecureTransport = false`
  - CloudFront Viewer Protocol Policy：Redirect HTTP to HTTPS
  - ALB listener HTTP → redirect HTTPS
- RDS：使用 SSL/TLS 連線；可用參數強制（例如 `rds.force_ssl`）。

## 3. Data Access & Governance
- **S3 存取控制層次**：IAM policy、bucket policy、S3 Access Points、Block Public Access、VPC endpoint policy。
- **S3 Object Lock**：WORM（Write Once Read Many）
  - **Compliance mode**：任何人（含 root）在保留期內都不能刪改。
  - **Governance mode**：有特殊權限的人可以覆寫。
  - **Legal hold**：無期限保留，直到移除。
- **S3 Glacier Vault Lock**：Glacier vault 的 WORM 政策，鎖定後不可變更。
- **S3 Versioning + MFA Delete**：防止誤刪或惡意刪除。
- **AWS Lake Formation**：資料湖的集中權限控管（欄位/列層級）。
- **Amazon Macie**：自動分類與找出 S3 敏感資料（data classification）。

## 4. 資料保留與分類（Retention & Classification）
- 用 **tags** 標記資料分類（例如 `Classification=Confidential`）。
- **S3 Lifecycle**：自動轉儲存類別或過期刪除（滿足保留期政策）。
- 法規要求保留 X 年且不可刪改 → **S3 Object Lock (Compliance mode)** 或 Glacier Vault Lock。
- CloudWatch Logs 可設保留天數。

## 5. Data Recovery、Backup、Replication
| 需求 | 解法 |
|---|---|
| 集中管理多服務備份、跨帳號/跨 Region 複製備份 | **AWS Backup**（backup plan、vault、**Backup Vault Lock** 防刪除） |
| S3 跨 Region 複寫 | **S3 CRR**（需雙邊開 Versioning） |
| S3 同 Region 複寫（例如複製 log 到另一帳號） | **S3 SRR** |
| 已存在物件也要複寫 | **S3 Batch Replication** |
| RDS 自動備份 | 保留 1–35 天、可 point-in-time restore |
| RDS 跨 Region DR | Cross-Region read replica 或跨 Region 複製自動備份 / snapshot |
| EBS | Snapshot（增量、存在 S3），可用 **Data Lifecycle Manager** 自動排程；**Recycle Bin** 防誤刪 |
| DynamoDB | PITR（35 天內任意時間點）、on-demand backup、Global Tables |

## 6. Compliance
- **AWS Artifact**：下載 AWS 的合規報告（SOC、PCI、ISO）及簽署協議（BAA 等）。
- **AWS Config**：持續評估資源設定是否合規、可自動修正（SSM Automation）。
- **AWS Audit Manager**：持續收集稽核證據。
- CloudTrail：
  - 預設保留 90 天 event history；長期保存要建 **trail** 寫到 S3。
  - 開啟 **log file integrity validation** 防竄改。
  - Organization trail 收集所有帳號。

## 7. 金鑰輪替與憑證更新
- KMS CMK：開啟 **automatic key rotation**（key ID 不變，舊資料仍可解密）。
- 匯入金鑰材料（imported key material）的 KMS key **不支援自動輪替** → 手動輪替（建新 key，用 alias 指向新 key）。
- Secrets Manager：自動輪替 DB 密碼。
- ACM：公開憑證自動續約；匯入的要自己更新。

## 考試陷阱速記
- 「要知道誰在什麼時候用了金鑰（稽核）」→ SSE-KMS（CloudTrail 會記錄 KMS API 呼叫），不是 SSE-S3。
- 大量 SSE-KMS 請求造成 KMS throttling / 成本高 → 開啟 **S3 Bucket Key**。
- 「未加密的 RDS 要加密」→ 不能直接開，要 snapshot → copy 加密 → restore。
- Read replica 的加密狀態跟 primary 一樣（未加密 primary 不能建加密 replica）。
- 「防止任何人刪除備份，連 root 也不行」→ S3 Object Lock Compliance mode / AWS Backup Vault Lock (compliance mode)。
