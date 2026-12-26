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

### AssumeRole 需要的權限（兩邊都要設定）
以 user `alice` 要 assume `AdminRole` 為例：

| Policy | 掛在誰身上 | 管什麼 | 範例內容 |
|---|---|---|---|
| **呼叫方的 permissions policy**（identity-based） | 呼叫方 `alice` | alice **能不能呼叫** `sts:AssumeRole` | `Allow sts:AssumeRole` on `arn:...:role/AdminRole` |
| **Role 的 trust policy**（resource-based） | 被 assume 的 role | role **願不願意讓 alice 扮演** | `Principal: alice` + `Action: sts:AssumeRole` |
| **Role 的 permissions policy** | 被 assume 的 role | 扮演成功後**能做什麼** | 例如 `AdministratorAccess` |

- 前兩個決定**能不能 assume 成功**，第三個決定 **assume 之後的權限**。
- **Permissions policy** 是統稱（授予權限的 policy），呼叫方和 role 身上都有，別搞混。
- 一個 role 有 **1 份 trust policy** + **多份 permissions policy**。
- 呼叫方本身是 role（role chaining）→ 看**呼叫方 role 的 permissions policy** 是否允許 `sts:AssumeRole`。

| 情境 | 呼叫方的 permissions policy | Role trust policy |
|---|---|---|
| 跨帳號 | ✅ 必須 | ✅ 必須 |
| 同帳號，trust policy 直接寫 user/role ARN | 不需要 | ✅ 必須 |
| 同帳號，trust policy 寫 `arn:aws:iam::<帳號>:root` | ✅ 必須 | ✅ 必須 |

> `:root` 是「信任整個帳號，由帳號自己的 IAM 決定誰能 assume」，不是只有 root user。

- 把 role 交給 AWS 服務（EC2、Lambda、ECS）的人需要 **`iam:PassRole`**。
- 傳入 session tags → 需要 `sts:TagSession`；設定 source identity → 需要 `sts:SetSourceIdentity`。

### 誰可以呼叫 STS
- IAM user、IAM role（**role chaining，新 session 最長 1 小時**）、AWS 服務、SAML/OIDC 外部身分、IAM Identity Center 使用者。
- ❌ **Root user 不能 `AssumeRole`**。

### STS API 與身分鏈
```mermaid
flowchart LR
    A["IAM user access key"] -->|"AssumeRole"| R["role 的權限"]
    A -->|"GetSessionToken（MFA）"| U["自己的權限"]
    S["SAML assertion"] -->|"AssumeRoleWithSAML"| R
    O["OIDC token"] -->|"AssumeRoleWithWebIdentity"| R
    SSO["SSO 登入"] -->|"sso:GetRoleCredentials"| R
    R --> T["臨時憑證<br/>ASIA... + SessionToken"]
    U --> T
    T -->|"SigV4 簽章"| API["呼叫 AWS API"]
```
- SAML / OIDC / SSO **不需要 AWS 憑證**，可以全程只用臨時憑證。
- Access token ≠ access key：token 要先換成 access key 才能呼叫 API。
- Role chaining 的 session **最長 1 小時**。

### 請求流程
```mermaid
sequenceDiagram
    participant Me as 我
    participant STS
    participant B as 資源（例如 S3）
    Note over Me,STS: 請求 1（用自己的憑證簽章）
    Me->>STS: sts:AssumeRole
    STS->>STS: 驗證簽章 + 呼叫方 permissions policy + role trust policy
    STS-->>Me: role 的臨時憑證
    Note over Me,B: 請求 2（用 role 臨時憑證簽章）
    Me->>B: s3:GetObject
    B->>B: 驗證簽章 + role permissions policy + resource policy
    B-->>Me: 結果
```
- **取得臨時憑證 ＝ 扮演角色**，都在請求 1 完成；驗證身分內建在每個請求中。

```mermaid
flowchart LR
    Q{"有未過期的<br/>role 臨時憑證？"} -->|"有"| One["直接存取資源<br/>1 個請求"]
    Q -->|"沒有"| Two["AssumeRole + 存取資源<br/>2 個請求"]
    P["IAM user 本身有權限<br/>（同帳號 admin）"] --> One2["直接存取<br/>1 個請求"]
```
- 每個請求都即時評估權限；憑證外洩 → **Revoke active sessions**。

### 「Profile」兩種意思
- **CLI profile**（`~/.aws/config`）：只是設定檔，**不是身分**。
  - 可放 IAM user 的 access key。
  - 可設 `role_arn` + `source_profile`（+ `mfa_serial`）→ CLI 自動用 source 身分呼叫 `AssumeRole`。
  - 可設 SSO（`aws sso login`），不需長期 key（**推薦**）。
- **EC2 Instance Profile**：把 IAM role 掛到 EC2 的容器，程式透過 IMDS 自動取得臨時憑證，呼叫方是 EC2 服務。

### 跨帳號：Resource-based policy vs AssumeRole
| | Resource-based policy | AssumeRole |
|---|---|---|
| 身分 | **保留原本身分與權限** | **放棄原本權限**，只剩 role 的權限 |
| 授權條件 | 呼叫方的 permissions policy + 資源的 resource-based policy **兩邊都允許** | 呼叫方的 permissions policy + role 的 trust policy |
| 典型考題 | 「跨帳號複製資料，同時要存取自己帳號的資源」 | 「切換到另一個帳號操作多項服務」 |

## 5. 多帳號安全策略

### AWS Organizations
- 集中管理多帳號：OU 分層、**Consolidated billing**（合併帳單、volume discount 共享、RI/Savings Plans 共享）。
- **SCP** 套在 OU 或帳號上，例如「禁止任何人關閉 CloudTrail」「只允許使用 ap-northeast-1」。

### AWS Control Tower
- 一鍵建立 **landing zone**（多帳號最佳實務環境），底層用 Organizations + SCP + Config + CloudTrail。
- **Guardrails / Controls**：preventive（SCP 實作）、detective（Config rules 實作）。
- 題目出現「快速建立符合最佳實務的多帳號環境」「自動治理新帳號」→ **Control Tower**。

### 其他
- **AWS RAM (Resource Access Manager)**：跨帳號共享資源的服務，由**資源擁有者帳號**設定分享；資源建一次，多帳號共用（Transit Gateway、Subnet、Route 53 Resolver rules）。
  - 可分享給帳號、OU、Organization；擁有權不變。
  - 網路資源共用 → RAM；S3 資料存取 → bucket policy。
- 集中日誌帳號：Organization trail 把所有帳號的 CloudTrail 送到 log archive 帳號的 S3。

## 6. Federation 與身分服務

| 情境 | 解法 |
|---|---|
| 員工用公司帳號（AD / Okta / Entra ID）登入多個 AWS 帳號 | **IAM Identity Center**（前身 AWS SSO） |
| 企業有 SAML 2.0 IdP，要登入單一帳號 | IAM SAML federation → `AssumeRoleWithSAML` |
| 地端 Microsoft AD 要跟 AWS 整合 | **AWS Directory Service**：AD Connector（代理到地端 AD）或 AWS Managed Microsoft AD（雲端託管 AD，可跟地端建 trust） |
| Web / Mobile App 的終端使用者登入 | **Amazon Cognito** |

### Amazon Cognito
- **目的**：幫 Web / Mobile App 處理**終端使用者（客戶）的會員系統**，不用自己寫註冊、登入、忘記密碼、Email/簡訊驗證、MFA、社群登入、token 管理，也不用自己處理讓 App 安全存取 AWS 資源。

| | User Pool | Identity Pool |
|---|---|---|
| 解決的問題 | **你是誰**（登入） | **能用哪些 AWS 資源** |
| 本質 | 使用者目錄（會員資料庫） | 把身分換成 AWS 臨時憑證（背後是 STS） |
| 產出 | JWT | AccessKey + SecretKey + SessionToken |
| 典型用途 | 登入後呼叫自己的 API（ALB / API Gateway 驗證 JWT） | App 直接存取 S3 / DynamoDB |
| 訪客 | ✗ | ✓ 支援未登入訪客（給較小權限） |

- 範例（照片分享 App）：
  1. 用 Google 登入 → User Pool 發 JWT
  2. 呼叫 API Gateway → 用 User Pool 驗證 JWT
  3. JWT 交給 Identity Pool → 換到臨時憑證
  4. 直接上傳到 S3，只能寫自己的資料夾 `s3://bucket/${cognito-identity.amazonaws.com:sub}/*`
- 注意：ALB / API Gateway 驗證 JWT 是保護**自己的 API**；要存取 **AWS 資源**，必須經過 Identity Pool 換成臨時憑證。

### Cognito vs IAM Identity Center
| | Cognito | IAM Identity Center |
|---|---|---|
| 給誰用 | App 的**終端使用者 / 客戶**（可能上百萬人） | **公司員工**（workforce） |
| 登入後去哪 | 你的 App | AWS Console / CLI（多帳號） |

- 🔑 **考試關鍵字**：
  - **mobile app / web app users / customers / sign-up / social login (Google, Facebook)** → Cognito User Pool
  - **app 直接存取 S3 / DynamoDB / guest access / temporary AWS credentials for app users** → Cognito Identity Pool
  - **workforce / employees / multiple accounts / SSO** → 不是 Cognito，是 IAM Identity Center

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
