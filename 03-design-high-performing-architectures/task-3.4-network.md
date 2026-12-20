# Task 3.4：Determine high-performing and/or scalable network architectures

## 1. Edge Networking：CloudFront vs Global Accelerator（必考）

| | **Amazon CloudFront** | **AWS Global Accelerator** |
|---|---|---|
| 本質 | CDN，**快取內容**在 edge | 透過 AWS 骨幹網路**加速連線**，不快取 |
| 協定 | HTTP / HTTPS / WebSocket | **TCP / UDP**（任何應用） |
| IP | 動態 IP | **2 個固定 Anycast 靜態 IP** |
| Failover | Origin group failover | 跨 Region endpoint **秒級 failover**（health check） |
| 用途 | 網站、靜態/動態內容、影片串流、API | **遊戲（UDP）、IoT、VoIP**、需要固定 IP 白名單、多 Region 快速切換 |

### CloudFront 重點
- Origins：S3、ALB、EC2、API Gateway、任何 HTTP 伺服器（custom origin）、MediaStore。
- **OAC (Origin Access Control)**：只允許 CloudFront 存取 S3（取代舊的 OAI），S3 bucket 保持私有。
- **Signed URLs / Signed Cookies**：限制付費/私人內容存取（單一檔案用 signed URL；多檔案用 signed cookies）。
- Cache behaviors：依路徑設定不同的快取與 origin（/static/* → S3，/api/* → ALB）。
- **Cache invalidation** 立即更新內容；或用版本化檔名。
- Cache hit ratio 提升：減少 cache key 中的 header/cookie/query string。
- Geo restriction（地理封鎖）、Field-level encryption、Price class（限制 edge 範圍省錢）。

## 2. 網路設計（Subnet tiers、Routing、IP addressing）
- **VPC CIDR**：/16（65,536 個 IP）到 /28（16 個 IP）。
- 每個 subnet **AWS 保留 5 個 IP**（前 4 個 + 最後 1 個）。例：/24 → 可用 251 個。
- 規劃 CIDR 時要**避免與地端或其他 VPC 重疊**（重疊就不能 peering / 路由）。
- 可以為 VPC 加 **secondary CIDR** 擴充 IP。
- 典型 subnet 分層：Public（ALB、NAT）/ Private App / Private DB，**每層至少跨 2 個 AZ**。
- IPv6：全部是 public 位址；private subnet 出站用 **Egress-only IGW**。
- Route table 依**最長前綴（most specific）**優先。

## 3. VPC 互連

| 方式 | 特性 | 適用 |
|---|---|---|
| **VPC Peering** | 一對一、**不具遞移性 (non-transitive)**、CIDR 不能重疊、可跨帳號/Region | 少量 VPC 互連 |
| **AWS Transit Gateway** | **Hub-and-spoke**、具遞移性、可連上千個 VPC + VPN + Direct Connect；支援 **ECMP**（多條 VPN 聚合頻寬）、multicast、跨 Region peering | 大量 VPC、混合雲集中路由 |
| **AWS PrivateLink** | 單向提供服務（NLB/GWLB 後面）給其他 VPC，透過 interface endpoint；CIDR 可重疊 | SaaS 服務提供、只暴露特定服務 |
| VPC Lattice | 應用層服務對服務連線 | 微服務跨 VPC/帳號 |

> A↔B、B↔C peering，**A 不能透過 B 到 C** → 需要 A↔C peering 或改用 Transit Gateway。

## 4. Hybrid 連線（AWS VPN、Direct Connect）

> 名詞定義與關係圖：[hybrid-networking-glossary.md](hybrid-networking-glossary.md)

| | Site-to-Site VPN | Direct Connect |
|---|---|---|
| 建置時間 | 分鐘 | 數週到數月 |
| 走公網 | 是（IPsec 加密） | 否（專線） |
| 頻寬 | 每 tunnel ~1.25 Gbps（可用 TGW ECMP 聚合） | 1 / 10 / 100 / 400 Gbps（dedicated）；hosted 50 Mbps–25 Gbps |
| 延遲穩定性 | 隨網路波動 | **穩定、一致** |
| 加密 | 有 | 預設無（可加 VPN 或 MACsec） |

- **Direct Connect Gateway**：一條 DX 連到**多個 Region 的多個 VPC**。
- DX 高可用：**兩個 DX location 各兩條連線**（最高韌性），或 DX + VPN 備援。
- VIF：**Private VIF**（到 VPC）、**Public VIF**（到 AWS 公開服務如 S3）、**Transit VIF**（到 Transit Gateway）。
- **AWS VPN CloudHub**：多個分公司透過 VPN 經 AWS 互通。
- **Accelerated Site-to-Site VPN**：透過 Global Accelerator 提升 VPN 效能（需 TGW）。

## 5. 資源擺放（Placement）
- 使用者在哪 → Region 選擇（延遲）、CloudFront / Global Accelerator。
- 多層架構：同 Region 不同 AZ 分散（HA），但 **AZ 間流量要收費**。
- 需要最低延遲的節點 → Cluster placement group。
- 需要靠近地端 → Outposts / Local Zones。

## 6. Load Balancing 策略（延伸 Task 2.1）
| 需求 | 選擇 |
|---|---|
| HTTP 路徑/主機路由、微服務、容器 | **ALB** |
| 極高效能、TCP/UDP、固定 IP、保留 client IP | **NLB** |
| 第三方網路設備 | **GWLB** |
| 全球多 Region、固定 IP、快速 failover | **Global Accelerator**（前面接 ALB/NLB） |
| DNS 層級分流 | **Route 53** routing policies |

- ALB 需要固定 IP → **NLB 前置 ALB**（NLB target type 可以是 ALB）或 Global Accelerator。
- ALB 支援 **host-based routing**（多網域共用一個 ALB）與 **SNI**（多張 TLS 憑證）。

## 7. 可擴展的網路設計
- CIDR 預留足夠空間；未來可能多 VPC → 規劃不重疊的位址。
- 用 **Transit Gateway** 取代網狀 peering。
- 使用 **AWS IPAM** 集中管理 IP 位址。
- 共享 VPC：透過 **AWS RAM 共享 subnets** 給多個帳號。

## 考試陷阱速記
- 「UDP 遊戲、全球玩家、低延遲」→ **Global Accelerator**。
- 「靜態內容全球加速、減少 origin 負載」→ **CloudFront**。
- 「客戶要把我們的 IP 加白名單」→ NLB（Elastic IP）或 Global Accelerator（靜態 IP）。
- 「數十個 VPC + 地端互連」→ **Transit Gateway**。
- 「把服務只開放給其他帳號的 VPC，不開放整個網路」→ **PrivateLink**。
- 「需要立即連線，長期用專線」→ 先 VPN，DX 建好後 VPN 做備援。
