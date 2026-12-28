# Task 1.3：Determine appropriate data security controls

## 1. S3 加密（一層一層選）

```mermaid
flowchart TD
    Q1{"誰加密？"} -->|客戶，上傳前| C["Client-side"]
    Q1 -->|S3，收到後| Q2{"SSE：金鑰放哪？"}
    Q2 -->|S3| S3["SSE-S3"]
    Q2 -->|客戶自己| SC["SSE-C"]
    Q2 -->|KMS| Q3{"SSE-KMS：哪種 KMS key？"}
    Q3 -->|不用管| AM["AWS managed key"]
    Q3 -->|要自訂| CMK["Customer managed key (CMK)"]
```

### 第 1 層：誰加密

| | Client-side | Server-side (SSE) |
|---|---|---|
| 誰加密 | **客戶**，上傳前 | **S3**，收到後 |
| AWS 會接觸明文 | **✗** | ✓ |

### 第 2 層：SSE 的金鑰放哪

| | SSE-S3 | SSE-KMS | SSE-C |
|---|---|---|---|
| 金鑰位置 | S3 管理 | KMS | **客戶自己保管**，每次請求提供 |
| 讀取權限 | `s3:GetObject` | `s3:GetObject` + **`kms:Decrypt`** | `s3:GetObject` + 提供金鑰 |
| 稽核金鑰使用 | ✗ | **✓** CloudTrail | ✗ |
| 金鑰費用 | **不另收費** | KMS API 費用 | 不另收費 |
| 關鍵字 | 預設、最省事 | 控制誰能解密、稽核 | AWS 不儲存金鑰、必須 HTTPS |

- SSE-KMS 多一道關卡：只有 S3 讀取權限、沒有 `kms:Decrypt` → **打不開檔案**。
- SSE-KMS 上傳需要 `kms:GenerateDataKey`。
- SSE-KMS 大量讀寫 → 費用高 / throttling → **S3 Bucket Key**。
- DSSE-KMS：SSE-KMS 的雙層加密版，法規要求時用。

## 2. 金鑰管理

### 服務比較：KMS vs CloudHSM

| | KMS | CloudHSM |
|---|---|---|
| 硬體 | AWS 代管，共用 | **專屬硬體、single-tenant** |
| 維運 | **最小** | 自行管理 HSM 叢集、使用者、金鑰 |
| 金鑰控制 | 透過 KMS 管理 | **客戶完全掌控，AWS 無法存取** |
| 費用 | 用量計費（CMK 另有月費） | 硬體按小時，貴 |

- KMS custom key store：KMS 介面，背後接 CloudHSM。

### KMS key 種類（第 3 層）

| | AWS owned key | AWS managed key (`aws/s3`…) | **Customer managed key (CMK)** |
|---|---|---|---|
| 誰管理 | AWS（看不到） | AWS | **客戶** |
| 改 key policy / 停用 / 刪除 | ✗ | ✗ | **✓** |
| 跨帳號分享 | ✗ | ✗ | **✓** |
| 輪替 | AWS 決定 | 自動，每年 | 可開自動（預設 1 年，90–2560 天）或手動 |
| 費用 | 免費 | 免月費，API 計費 | 月費 + API |

> ⚠️ CMK ≠ SSE-C：CMK 放在 **KMS**，客戶只是管理；SSE-C 的金鑰完全由客戶保管。

### KMS 重點
- **Key policy**：每把 key 都有，是存取控制的主要依據；key policy 允許帳號後，IAM policy 才生效。**Grants** 做臨時授權。
- **Envelope encryption**：data key 加密資料，KMS key 加密 data key；KMS 直接加密上限 4 KB。
- KMS key 是 **Region 範圍**；跨 Region 解密 → **Multi-Region key**。
- 跨帳號分享加密的 snapshot / AMI → 用 **CMK**，並在 key policy 授權對方帳號。
- 自動輪替：key ID 不變，舊資料仍可解密；imported key material **不支援自動輪替** → 建新 key，alias 指向新 key。
- 刪除有 7–30 天等待期。

## 3. 其他服務的靜態加密

| 服務 | 何時能加密 | 既有未加密資料怎麼辦 |
|---|---|---|
| **EBS** | 建立時；可開 **encryption by default**（每個 Region 分別設定，不影響既有 volume） | snapshot → 加密複製 → 建新 volume |
| **RDS** | **只能建立時** | snapshot → 加密複製 → restore 成新 DB |
| EFS | 建立時 | 建新的加密 EFS，再搬資料 |
| **DynamoDB** | 預設加密（AWS owned / managed / CMK 可選） | – |

- RDS read replica 加密狀態跟 primary 一樣（未加密 primary 不能建加密 replica）。

## 4. 傳輸加密（Encryption in Transit）

### ACM 憑證

| | ACM 簽發的公開憑證 | 匯入的第三方憑證 |
|---|---|---|
| 自動續約 | **✓**（建議 DNS 驗證） | **✗**，自行監控更新（到期事件、AWS Config rule） |

- 可整合 ELB、CloudFront、API Gateway；ACM **不能直接部署到 EC2**。
- **CloudFront 的憑證必須在 `us-east-1`**；ALB 的憑證與 ALB 同 Region。

### 強制加密連線

| 服務 | 做法 |
|---|---|
| S3 | bucket policy：`aws:SecureTransport = false` → deny |
| CloudFront | Viewer Protocol Policy：Redirect HTTP to HTTPS |
| ALB | HTTP listener redirect 到 HTTPS |
| RDS | SSL/TLS 連線，參數強制（例如 `rds.force_ssl`） |
| EFS | mount helper 使用 TLS |

## 5. 資料保護

### 誤刪後救回

| 功能 | 對象 |
|---|---|
| **Versioning**（加 MFA Delete：永久刪除版本需 MFA） | S3 |
| Recycle Bin | EBS snapshot、AMI |

### 保留期內不准刪（WORM）

| 功能 | 對象 |
|---|---|
| **S3 Object Lock** | S3 object |
| Glacier Vault Lock | Glacier vault |
| **Backup Vault Lock** | AWS Backup 的備份 |

### Object Lock 保留模式

| | Compliance | Governance |
|---|---|---|
| 誰能繞過 | **沒有人（含 root）** | 有特殊權限的人 |

- **Legal hold**：與保留模式獨立，無期限，直到移除。

## 6. 備份與複寫

### 備份 / 還原

| 服務 | 做法 |
|---|---|
| RDS | 自動備份 1–35 天，可 point-in-time restore |
| **DynamoDB** | **PITR**（35 天內任意時間點）、on-demand backup |
| EBS | Snapshot（增量），**Data Lifecycle Manager** 自動排程 |

- 集中管理多種服務、跨帳號 / 跨 Region 複製備份 → **AWS Backup**。

### 跨 Region

| 服務 | 做法 |
|---|---|
| S3 | **CRR** |
| RDS | Cross-Region read replica、複製自動備份 / snapshot |
| DynamoDB | Global Tables |
| EBS | 複製 snapshot |

### S3 複寫

| | CRR | SRR |
|---|---|---|
| 範圍 | 跨 Region | 同 Region（例如複製 log 到另一帳號） |

- 雙邊都要開 Versioning；只複寫新物件，既有物件 → **S3 Batch Replication**。

## 7. 資料治理

- **存取控制**
  - S3：IAM policy、bucket policy、Access Points、Block Public Access、VPC endpoint policy
  - 資料湖（欄位 / 列層級）：**Lake Formation**
- **分類**
  - 找出 S3 敏感資料：**Macie**
  - 標記資料：**Tags**（例如 `Classification=Confidential`）
- **保留期限**
  - S3：**Lifecycle** 自動轉儲存類別、過期刪除
  - CloudWatch Logs：設定保留天數

## 8. 合規與稽核

| 服務 | 用途 |
|---|---|
| **CloudTrail** | **誰**呼叫了哪個 API |
| **AWS Config** | 資源**設定**是否合規，可自動修正（SSM Automation） |
| **Audit Manager** | 持續收集稽核證據 |
| **Artifact** | 下載 **AWS 的**合規報告（SOC、PCI、ISO）、簽署協議（BAA） |

- CloudTrail：預設保留 90 天；長期保存 → 建 **trail** 寫到 S3；**log file integrity validation** 防竄改；Organization trail 收集所有帳號。

## 考試陷阱速記
- 稽核金鑰使用紀錄 → **SSE-KMS**，不是 SSE-S3。
- 有 `s3:GetObject` 卻 Access Denied → 檢查 **`kms:Decrypt`**。
- KMS 費用高 / throttling → **S3 Bucket Key**。
- 自動輪替 DB 密碼 → **Secrets Manager**。
- 未加密的 RDS 要加密 → 不能直接開，走 snapshot。
- 連 root 都不能刪 → **Compliance mode**（S3 Object Lock / Backup Vault Lock）。
