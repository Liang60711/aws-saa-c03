# Task 1.2：Design secure workloads and applications

## 1. VPC 安全架構

### 基本元件
| 元件 | 說明 |
|---|---|
| VPC | 私有網路，CIDR 例如 10.0.0.0/16 |
| Subnet | 綁定**單一 AZ**；public subnet = route table 有路由到 IGW |
| Internet Gateway (IGW) | VPC 對外的出入口（雙向） |
| **NAT Gateway** | 讓 private subnet **只能主動出站**上網；放在 public subnet、需要 Elastic IP；**單一 AZ 的資源**，HA 要每個 AZ 一台 |
| Route Table | 決定流量去向，subnet 關聯 route table |
| Egress-only IGW | IPv6 版本的「只出不進」 |
| Bastion host | 放 public subnet 的跳板機（現在更推薦用 **SSM Session Manager**，不用開 22 port） |

### Security Group vs Network ACL vs Network Firewall（必考）

| | Security Group | Network ACL | Network Firewall |
|---|---|---|---|
| 作用層級 | ENI / instance | Subnet | VPC（route table 導流量經過） |
| 狀態 | **Stateful**（回應流量自動允許） | **Stateless**（進出都要設規則，含 ephemeral ports 1024-65535） | **Stateful**（也支援 stateless 規則） |
| 規則 | **只有 Allow** | Allow + **Deny** | Allow + Deny，可過濾**網域**、IDS/IPS |
| 評估 | 全部規則一起評估 | **依編號由小到大**，第一個符合就套用 | 先 stateless 規則，再 stateful 規則 |
| 可參照 | 其他 Security Group ID | 只能用 CIDR | CIDR、**網域**（例如 `*.example.com`） |
| 預設 | 拒絕所有 inbound、允許所有 outbound | 預設 NACL 全部允許 | 需自行建立，依 firewall policy |

> 「封鎖某個特定惡意 IP」→ **NACL Deny**（SG 不能 Deny）。
> 「只允許 App 層存取 DB」→ DB 的 SG inbound 來源設為 **App 層的 SG ID**。
> 「outbound 只允許特定網域」→ **Network Firewall**（SG / NACL 不能填網域）。

### 三層式架構範例
```
Internet → ALB (public subnet, SG: 443 from 0.0.0.0/0)
         → EC2 App (private subnet, SG: 80 from ALB-SG)
         → RDS (private/DB subnet, SG: 3306 from App-SG)
EC2 對外更新套件 → NAT Gateway (public subnet) → IGW
```

## 2. 網路分段策略
- Public subnet：只放需要直接對外的（ALB、NAT GW、Bastion）。
- Private subnet：App、DB。
- 多 VPC 隔離環境（prod/dev 不同 VPC 或不同帳號）。
- **VPC Flow Logs**：記錄 IP 流量（到 CloudWatch Logs / S3），用來排查被拒的連線或稽核。

## 3. AWS Service Endpoints（不走公網存取 AWS 服務）

| | Gateway Endpoint | Interface Endpoint (PrivateLink) |
|---|---|---|
| 支援服務 | **只有 S3、DynamoDB** | 大多數服務（SQS、KMS、Secrets Manager、ECR…）以及 S3 |
| 實作 | Route table 加路由 | 在 subnet 建 **ENI + 私有 IP** |
| 費用 | **免費** | 每小時 + 流量計費 |
| 地端可用 | 否 | **可以**（透過 VPN/DX 存取 ENI） |
| 安全控制 | Endpoint policy | Endpoint policy + Security Group |

- 題目：「private subnet 的 EC2 存取 S3，不經過 internet，成本最低」→ **S3 Gateway Endpoint**。
- S3 bucket policy 可用 `aws:SourceVpce` 限制只能從該 endpoint 存取。
- **AWS PrivateLink** 也可以把自己的服務（NLB 後面）安全地提供給其他 VPC/帳號，不需要 VPC peering。

## 4. 控制 Ports / Protocols / 流量
- SG / NACL 控制 port。
- **AWS Network Firewall**：VPC 層級的 stateful 防火牆、IDS/IPS、網域過濾（例如「只允許 outbound 到特定網域」）。
- **Gateway Load Balancer**：把流量導到第三方虛擬防火牆設備（GENEVE 6081）。
- **Route 53 Resolver DNS Firewall**：過濾惡意網域的 DNS 查詢。

## 5. 外部威脅防護

| 威脅 | 服務 |
|---|---|
| DDoS (L3/L4) | **AWS Shield Standard**（免費、自動開啟） |
| 大型 DDoS (L3/L4 強化 + L7 需搭配 WAF)、需要 24/7 專家（SRT）、DDoS 費用保護 | **AWS Shield Advanced** |
| SQL injection、XSS、惡意 bot、依 IP/國家封鎖、rate limiting (L7) | **AWS WAF** |
| 集中管理多帳號的 WAF/Shield/SG 規則 | **AWS Firewall Manager** |

- **WAF 可以掛在**：CloudFront、ALB、API Gateway、AppSync、Cognito User Pool（**不能掛 NLB**）。
- WAF rate-based rule：同一 IP 過多請求就封鎖。
- **Shield 保護層級**：Standard = L3/L4；Advanced = L3/L4 強化 + **L7（透過 WAF，可自動產生 WAF 規則，支援 CloudFront/ALB）**。口訣：**L3/L4 靠 Shield，L7 靠 WAF**。
- 抗 DDoS 架構：CloudFront + Route 53 + Shield + WAF + Auto Scaling（吸收流量）。

## 6. 安全服務用途對照（必背）

| 服務 | 一句話 |
|---|---|
| **Amazon GuardDuty** | 威脅偵測：分析 CloudTrail、VPC Flow Logs、DNS logs，用 ML 找異常（挖礦、惡意 IP、憑證外洩） |
| **Amazon Macie** | 用 ML 找出 **S3 裡的敏感資料（PII）** |
| **Amazon Inspector** | 自動掃描 EC2、ECR 映像、Lambda 的**軟體弱點 (CVE)** 與網路曝露 |
| **AWS Security Hub** | 集中彙整安全發現、對照合規標準（CIS、PCI DSS） |
| **Amazon Detective** | 調查、分析安全事件的根因 |
| **AWS Config** | 記錄資源設定變化、用 rules 檢查合規（例如「所有 S3 必須加密」） |
| **AWS CloudTrail** | 記錄**誰在什麼時候呼叫了哪個 API** |
| **IAM Access Analyzer** | 找出被分享到外部的資源、產生最小權限 policy |
| **Amazon Cognito** | App 使用者的註冊、登入、存取控制 |

### Inspector vs GuardDuty（易混淆）

| | Inspector | GuardDuty |
|---|---|---|
| 比喻 | 健康檢查 | 監視器 |
| 找什麼 | **弱點**（還沒出事） | **可疑行為**（正在發生） |
| 關鍵字 | CVE、vulnerability、未修補軟體 | 惡意 IP、挖礦、憑證外洩、異常 API 呼叫 |

> ⚠️ 看到 EC2 不要直接選 Inspector，兩者都會用在 EC2：問**弱點** → Inspector；問**行為** → GuardDuty。

## 7. Application Credentials 安全

| | AWS Secrets Manager | SSM Parameter Store |
|---|---|---|
| 用途 | 密碼、API key、DB 憑證 | 設定值、也可存 SecureString |
| **自動輪替** | **有**（RDS/Aurora/Redshift/DocumentDB 原生整合，其他用 Lambda） | 沒有內建輪替 |
| 費用 | 每個 secret 收費 | Standard 免費 |
| 跨 Region 複寫 | 有 | 無 |

> 題目：「DB 密碼需要定期自動輪替」→ **Secrets Manager**。
> 「存放設定值，成本最低」→ **Parameter Store**。

## 8. 安全的外部連線

| 方式 | 特性 |
|---|---|
| **AWS Site-to-Site VPN** | 走 internet、**IPsec 加密**、幾分鐘就能建好、頻寬有限（每 tunnel ~1.25 Gbps） |
| **AWS Direct Connect (DX)** | 專線、穩定低延遲、**預設不加密**、建置需數週(物理實體網路) |
| DX + VPN | 在 DX 上跑 IPsec VPN → 專線 + 加密 |
| DX + MACsec | 10/100 Gbps 專用連線的 L2 加密 |
| AWS Client VPN | 個別使用者（員工筆電）連到 VPC |

> 「需要穩定連線且加密」→ Direct Connect + VPN（或 MACsec）。
> 「Direct Connect 的備援，成本低」→ Site-to-Site VPN 作 backup。

## 考試陷阱速記
- NAT Gateway 是 AZ 層級，要 HA 每個 AZ 一個，並讓各 AZ private subnet 指向自己 AZ 的 NAT GW。
- NAT Gateway **不能**掛 Security Group；NAT instance 可以（但要關 source/dest check，現在少用）。
- 不想開 SSH port 又要登入 EC2 → **Systems Manager Session Manager**。
- CloudFront 只讓特定國家存取 → CloudFront geo restriction 或 WAF geo match。
