# Task 4.4：Design cost-optimized network architectures

## 1. Data Transfer 計費規則（必背）

| 流量方向 | 費用 |
|---|---|
| Internet → AWS（inbound） | **免費** |
| AWS → Internet（outbound） | **收費**（最貴的一種） |
| **同 AZ** 內，使用 **private IP** | **免費** |
| **跨 AZ**（同 Region） | 收費（雙向各計，約 $0.01/GB） |
| 同 AZ 但使用 **public IP / Elastic IP** | 收費（等同跨 AZ） |
| **跨 Region** | 收費 |
| S3 / 其他服務 → **CloudFront** | **免費** |
| CloudFront → Internet | 收費，但通常**比 EC2/S3 直接出網便宜** |
| 同 Region 的 EC2 → S3 | 免費（但走 NAT Gateway 要付 NAT 處理費） |
| Direct Connect outbound | 比 internet outbound 便宜 |

### 降低傳輸成本的原則
1. **盡量使用 private IP**，避免同 Region 流量繞到 public IP。
2. 頻繁溝通的元件放在**同一 AZ**（但要權衡 HA）。
3. 對外內容使用 **CloudFront** 快取。
4. 存取 S3/DynamoDB 用 **Gateway VPC Endpoint**（免費），不走 NAT Gateway。
5. 減少跨 Region 複寫的資料量。

## 2. NAT Gateway vs NAT Instance

| | NAT Gateway | NAT Instance |
|---|---|---|
| 管理 | 全託管、自動擴展（最高 100 Gbps） | 自己管 EC2、patch、HA |
| 可用性 | AZ 內高可用 | 需自行做 failover |
| 費用 | **每小時 + 每 GB 處理費** | EC2 費用（可用小 instance） |
| Security Group | 不能掛 | 可以 |

- 小流量、成本極度敏感 → NAT instance 可能較便宜，但維運負擔高；**考試多數情況選 NAT Gateway**（除非題目強調最低成本且可接受維運）。

### NAT Gateway 配置
| 配置 | 優點 | 缺點 |
|---|---|---|
| **單一共用 NAT Gateway** | 成本最低 | 該 AZ 故障 → 所有 private subnet 無法出網；其他 AZ 流量要**付跨 AZ 費用** |
| **每個 AZ 一個 NAT Gateway** | **HA**、避免跨 AZ 傳輸費 | 每個 NAT GW 都要付小時費 |

> Production → 每 AZ 一個；Dev/test → 可共用一個省錢。

### 減少 NAT 費用
- S3 / DynamoDB 流量改走 **Gateway Endpoint**（免費）。
- 其他 AWS 服務高流量 → **Interface Endpoint** 可能比 NAT 處理費便宜。
- IPv6 出站用 **Egress-only IGW**（無 NAT 費用）。

## 3. 網路連線選擇（DX vs VPN vs Internet）

| 選項 | 成本 | 適合 |
|---|---|---|
| **Internet** | 最便宜（只有 outbound 傳輸費） | 非敏感、可接受延遲變動 |
| **Site-to-Site VPN** | 每小時連線費 + 傳輸費，低 | 快速建立、加密、中低頻寬、DX 的備援 |
| **Direct Connect** | Port 小時費 + 較低的 outbound 傳輸費 | **大量持續傳輸**（傳輸費省下的錢可抵 port 費）、穩定延遲 |
| Hosted Connection（DX Partner） | 依頻寬（50 Mbps–25 Gbps） | 不需要整條 1/10 Gbps 時更省 |

## 4. 頻寬配置
- **單一 VPN** tunnel ~1.25 Gbps；需要更多 → **多條 VPN + Transit Gateway ECMP** 聚合頻寬。
- **Direct Connect 速度**依實際需求選擇；過大浪費、過小擁塞。可以用多條 DX 做 **LAG**（Link Aggregation Group）。
- Hosted connection 可以只買需要的頻寬。

## 5. Routing / Topology / Peering 成本

| | VPC Peering | Transit Gateway |
|---|---|---|
| 費用 | **沒有小時費**，只付傳輸費（同 AZ 免費、跨 AZ 收費） | **每個 attachment 每小時費** + **每 GB 處理費** |
| 管理 | VPC 多時呈網狀，難管理（n(n-1)/2 條） | Hub-and-spoke，簡單 |
| 選擇 | **少量 VPC、高流量** → peering 較便宜 | **大量 VPC、混合雲** → 較好管理 |

- **AWS PrivateLink**：只暴露特定服務，按 endpoint 小時 + GB 計費。
- **共享 VPC（RAM）**：多帳號共用一個 VPC 的 subnet，**減少 TGW/peering 和 NAT Gateway 數量**。
- 集中 egress：多個 VPC 經 TGW 共用一組 NAT GW（省 NAT 數量，但增加 TGW 處理費，要權衡）。

## 6. 依流量路徑優化（官方點名的情境）
| 路徑 | 優化方式 |
|---|---|
| Region to Region | 減少複寫資料量、壓縮、只複寫必要資料 |
| AZ to AZ | 同 AZ 部署頻繁互動元件、使用 private IP |
| Private to public | Gateway Endpoint / Interface Endpoint 取代 NAT → internet |
| 全球使用者 | **CloudFront**（快取減少 origin 出網）；**Global Accelerator** 改善效能（但有額外費用，只有需要時才用） |
| VPC 存取 AWS 服務 | **VPC endpoints** |

## 7. CDN 與 Edge Caching
- **CloudFront**：
  - 降低 origin 負載與 data transfer 費用（origin → CloudFront 免費）。
  - **Price Class**：只使用部分 edge location（例如 Price Class 100：北美 + 歐洲）→ 更便宜。
  - 提高 cache hit ratio → 更少回源請求。
  - **CloudFront Security Savings Bundle** / flat-rate 方案可降低費用。
- 何時需要 CDN：使用者分散在全球、大量靜態內容、影片、需要降低 origin 出網費用。

## 8. DNS（Route 53）
- Hosted zone 月費 + 查詢費；**Alias record 查詢 AWS 資源免費**（CNAME 查詢收費）→ 能用 Alias 就用 Alias。
- **Route 53 Resolver**：混合雲 DNS（inbound / outbound endpoints），讓地端與 VPC 互相解析。
- Latency / Geolocation routing 讓使用者連到最近的 Region（也降低跨 Region 流量）。

## 9. Throttling 策略
- **API Gateway**：stage / method 層級 throttling、**Usage plans + API keys**（每個客戶不同的配額）→ 防止濫用與成本暴增。
- **AWS WAF rate-based rules**：限制單一 IP 請求數。
- **SQS 緩衝**：平滑尖峰，讓後端用較小規模處理。
- Lambda **reserved concurrency**：限制最大並發，控制成本與下游壓力。

## 10. 檢視既有工作負載的網路優化
- **VPC Flow Logs** + Athena 分析流量來源與去向。
- **Cost Explorer** 依 usage type 查看 data transfer（例如 `DataTransfer-Regional-Bytes` = 跨 AZ）。
- 檢查：閒置的 Elastic IP（**所有 public IPv4 位址都要收費**）、閒置的 NAT GW / LB、未使用的 VPN 連線。
- 檢查是否有流量繞 NAT 存取 S3 → 改成 Gateway Endpoint。

## 考試陷阱速記
- 「private subnet 大量存取 S3，NAT 費用很高」→ **S3 Gateway Endpoint**。
- 「降低全球靜態內容出網成本」→ **CloudFront**。
- 「少數 VPC 之間大量流量，成本最低」→ **VPC Peering**（無小時費）。
- 「數百個 VPC 集中管理」→ Transit Gateway。
- 「每月傳輸數十 TB 到地端，降低成本」→ **Direct Connect**（傳輸費較低）。
- 「Dev 環境 NAT」→ 共用一個 NAT GW；「Prod」→ 每 AZ 一個。
- 「限制 API 客戶的使用量」→ API Gateway **usage plans**。
