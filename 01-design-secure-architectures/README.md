# Domain 1：Design Secure Architectures（30%）

> 官方來源：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03-domain1.html

| Task | 主題 | 筆記 |
|---|---|---|
| 1.1 | Design secure access to AWS resources | [task-1.1-secure-access.md](task-1.1-secure-access.md) |
| 1.2 | Design secure workloads and applications | [task-1.2-secure-workloads.md](task-1.2-secure-workloads.md) |
| 1.3 | Determine appropriate data security controls | [task-1.3-data-security.md](task-1.3-data-security.md) |

---

## Task 1.1：Design secure access to AWS resources

**Knowledge of（需要知道）**
- Access controls and management across multiple accounts（跨多帳號的存取控制）
- AWS federated access and identity services (IAM, AWS IAM Identity Center)（聯合身分）
- AWS global infrastructure (Availability Zones, AWS Regions)
- AWS security best practices (principle of least privilege)（最小權限）
- The AWS shared responsibility model（共同責任模型）

**Skills in（需要會做）**
- 對 IAM users 與 root user 套用最佳實務（MFA）
- 設計包含 IAM users、groups、roles、policies 的授權模型
- 設計 role-based 存取策略（AWS STS、role switching、cross-account access）
- 設計多帳號安全策略（AWS Control Tower、SCPs）
- 判斷何時使用 resource policies
- 判斷何時要將 directory service 與 IAM roles 做 federation

## Task 1.2：Design secure workloads and applications

**Knowledge of**
- Application configuration and credentials security（應用程式設定與憑證安全）
- AWS service endpoints
- Control ports, protocols, and network traffic on AWS
- Secure application access
- Security services 用途（Amazon Cognito、Amazon GuardDuty、Amazon Macie）
- AWS 外部威脅（DDoS、SQL injection）

**Skills in**
- 設計含安全元件的 VPC（security groups、route tables、network ACLs、NAT gateways）
- 網路分段策略（public subnets / private subnets）
- 整合服務保護應用（AWS Shield、AWS WAF、IAM Identity Center、AWS Secrets Manager）
- 保護與 AWS 之間的外部連線（VPN、AWS Direct Connect）

## Task 1.3：Determine appropriate data security controls

**Knowledge of**
- Data access and governance
- Data recovery
- Data retention and classification
- Encryption and appropriate key management

**Skills in**
- 讓 AWS 技術符合 compliance 要求
- 靜態加密（AWS KMS）
- 傳輸加密（ACM + TLS）
- 實作加密金鑰的存取政策
- 實作資料備份與複寫
- 實作資料存取、lifecycle、保護政策
- 輪替加密金鑰、更新憑證
