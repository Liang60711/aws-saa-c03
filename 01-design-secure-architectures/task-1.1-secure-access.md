# Task 1.1：Design secure access to AWS resources

## 1. Shared Responsibility Model（共同責任模型）

| AWS 負責「**雲端本身**的安全」(Security OF the cloud) | 客戶負責「**雲端裡面**的安全」(Security IN the cloud) |
|---|---|
| 實體機房、硬體、網路基礎設施 | IAM 使用者與權限 |
| Hypervisor、託管服務底層 OS | EC2 的 Guest OS 修補、防火牆設定 |
| Global infrastructure（Region/AZ/Edge） | 資料加密、Security Group、NACL 設定 |

- 服務越「託管」，客戶責任越少：EC2（IaaS）> RDS > Lambda / S3 / DynamoDB。
- 例：RDS 的 DB engine patch 由 AWS 做；EC2 上自建 MySQL 的 patch 由客戶做。

## 2. Global Infrastructure

- **Region**：地理區域，彼此獨立；資料不會自動跨 Region。選 Region 考量：合規/資料主權 → 延遲 → 服務可用性 → 價格。
- **Availability Zone (AZ)**：Region 內 1 個以上獨立機房，低延遲互連。**HA 的基本單位是跨 AZ**。
- **Edge Locations**：CloudFront、Route 53、Global Accelerator 使用。
- Local Zones / Wavelength / Outposts：低延遲或地端需求。

## 3. IAM 核心

### Root user 最佳實務
- 開 **MFA**、不要建立 root 的 access key、日常不使用 root。
- 只有少數事情必須用 root（例如變更帳號設定、關閉帳號、某些帳單設定）。

### Identity 種類
| 類型 | 用途 |
|---|---|
| IAM User | 長期憑證（密碼/access key），盡量少用 |
| IAM Group | 把 user 分組套 policy（Group 不能巢狀、不能被當 principal） |
| **IAM Role** | **臨時憑證**（透過 STS），給 EC2、Lambda、跨帳號、federation 使用 |

> 考試鐵律：**應用程式要存取 AWS → 用 IAM Role（EC2 instance profile / Lambda execution role），絕不把 access key 寫在程式或 EC2 上。**

### Policy 種類
- **Identity-based policy**：掛在 user/group/role 上。
- **Resource-based policy**：掛在資源上（S3 bucket policy、SQS queue policy、KMS key policy、Lambda resource policy），可以指定 `Principal`，**可直接授權其他帳號**。
- **Permission boundary**：限制某個 user/role 能拿到的最大權限。
- **SCP (Service Control Policy)**：AWS Organizations 層級，限制帳號/OU 的最大權限。
- Session policy：AssumeRole 時再縮小權限。

### Policy 評估邏輯
1. 預設全部 **Deny**（implicit deny）
2. 有任何 **explicit Deny → 直接拒絕**（最優先）
3. 有 Allow 且沒被 SCP / boundary 擋掉 → 允許

> **SCP 不授予權限**，只是「上限」。即使 SCP 允許，IAM 沒給 Allow 仍然不能做。SCP 也會影響該帳號的 root user（但不影響 management account）。

### Policy 條件常考
- `aws:SourceIp`、`aws:SourceVpce`（限制只能從某 VPC endpoint 存取）
- `aws:PrincipalOrgID`（限制只有自己 Organization 的帳號能存取 S3 bucket）
- `aws:MultiFactorAuthPresent`（要求 MFA）
- `aws:RequestedRegion`（限制可用 Region）

## 4. Role-based Access / STS

- **AWS STS** 發臨時憑證：`AssumeRole`、`AssumeRoleWithSAML`、`AssumeRoleWithWebIdentity`、`GetSessionToken`（MFA）。
- **Cross-account access**：
  - 帳號 B 建 Role，trust policy 信任帳號 A → 帳號 A 的使用者 `sts:AssumeRole` 切換過去。
  - 或用 resource-based policy 直接授權（例如 S3 bucket policy 允許帳號 A）。
- **Role switching**：Console 中切換角色，常見於多帳號管理。
- 第三方存取你的帳號 → 用 Role + **External ID**（防止 confused deputy）。

## 5. 多帳號安全策略

### AWS Organizations
- 集中管理多帳號：OU 分層、**Consolidated billing**（合併帳單、volume discount 共享、RI/Savings Plans 共享）。
- **SCP** 套在 OU 或帳號上，例如「禁止任何人關閉 CloudTrail」「只允許使用 ap-northeast-1」。

### AWS Control Tower
- 一鍵建立 **landing zone**（多帳號最佳實務環境），底層用 Organizations + SCP + Config + CloudTrail。
- **Guardrails / Controls**：preventive（SCP 實作）、detective（Config rules 實作）。
- 題目出現「快速建立符合最佳實務的多帳號環境」「自動治理新帳號」→ **Control Tower**。

### 其他
- **AWS RAM (Resource Access Manager)**：跨帳號共享資源（例如 Transit Gateway、Subnet、Route 53 Resolver rules）。
- 集中日誌帳號：Organization trail 把所有帳號的 CloudTrail 送到 log archive 帳號的 S3。

## 6. Federation 與身分服務

| 情境 | 解法 |
|---|---|
| 員工用公司帳號（AD / Okta / Entra ID）登入多個 AWS 帳號 | **IAM Identity Center**（前身 AWS SSO） |
| 企業有 SAML 2.0 IdP，要登入單一帳號 | IAM SAML federation → `AssumeRoleWithSAML` |
| 地端 Microsoft AD 要跟 AWS 整合 | **AWS Directory Service**：AD Connector（代理到地端 AD）或 AWS Managed Microsoft AD（雲端託管 AD，可跟地端建 trust） |
| Web / Mobile App 的終端使用者登入 | **Amazon Cognito** |

### Amazon Cognito
- **User Pool**：使用者目錄，負責註冊/登入，發 JWT；可整合 Google/Facebook/SAML。可直接搭配 ALB / API Gateway 驗證。
- **Identity Pool**：把已驗證（或訪客）身分換成 **AWS 臨時憑證**，讓 App 直接存取 S3/DynamoDB。

## 7. Resource Policies 何時用

- 要讓 **其他帳號** 或 **AWS 服務** 存取資源時（例如 S3 bucket policy 允許 CloudFront OAC、SNS topic policy 允許 S3 發事件、Lambda resource policy 允許 API Gateway 呼叫）。
- 跨帳號存取時，resource-based policy 可以不用 AssumeRole（呼叫者保留自己原本的權限）。
- S3 常考：
  - 用 bucket policy 強制 HTTPS：`"Condition": {"Bool": {"aws:SecureTransport": "false"}}` → Deny
  - **S3 Block Public Access** 帳號層級開啟，避免意外公開。
  - ACL 已不建議使用（Object Ownership 預設 BucketOwnerEnforced，ACL 停用）。

## 考試陷阱速記
- 「最小權限」→ 只給特定 Action + 特定 Resource ARN，不要用 `*`。
- 「EC2 要讀 S3」→ IAM Role，不是 access key、不是 bucket ACL。
- 「限制整個帳號不能用某服務/Region」→ SCP。
- 「委派管理員建 role 但不能超出某權限」→ Permission boundary。
- 「稽核誰做了什麼 API 呼叫」→ CloudTrail；「找出被過度授權/對外公開的資源」→ **IAM Access Analyzer**。
