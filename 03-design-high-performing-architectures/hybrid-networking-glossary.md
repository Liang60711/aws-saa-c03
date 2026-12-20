# 混合雲網路名詞與關係圖（VPN、Direct Connect、VGW、TGW）

> 補充 [Task 3.4](task-3.4-network.md) 第 3、4 節。圖使用 Mermaid（GitHub、VS Code 預覽皆可渲染）。

## 1. 總覽：所有名詞的位置

```mermaid
flowchart LR
    subgraph ONPREM["地端資料中心"]
        RTR["客戶路由器<br/>(AWS 上以 CGW 代表)"]
    end

    subgraph DXL["DX Location（合作機房）"]
        XC["Cross-Connect<br/>(光纖)"]
    end

    subgraph AWS["AWS"]
        VGW["VGW<br/>Virtual Private Gateway"]
        DXGW["DXGW<br/>Direct Connect Gateway（全球）"]
        TGW["TGW<br/>Transit Gateway（Region）"]
        PUB["AWS 公開服務<br/>S3 / DynamoDB"]
        VPC1["VPC-1"]
        VPC2["VPC-2"]
        VPC3["VPC-3"]
        VPC4["VPC-4（其他 Region）"]
    end

    RTR -- "Site-to-Site VPN<br/>(網際網路 + IPsec)" --> VGW
    RTR -- "Site-to-Site VPN" --> TGW
    RTR == "DX 專線<br/>(最後一哩)" ==> XC
    XC == "Private VIF" ==> VGW
    XC == "Private VIF" ==> DXGW
    XC == "Transit VIF" ==> DXGW
    XC == "Public VIF" ==> PUB
    VGW --- VPC1
    DXGW --- VPC4
    DXGW --> TGW
    TGW --- VPC2
    TGW --- VPC3
```

- 細線 = 走網際網路的 VPN；粗線 = Direct Connect 實體專線，以及在專線上切出的 VIF。
- **VGW** 只服務 1 個 VPC；**TGW** 是同一 Region 多個 VPC 的中樞；**DXGW** 讓 DX 跨 Region、跨帳號。

## 2. 名詞定義

### 2.1 連線兩端的端點

| 名詞 | 全名 | 定義 |
|---|---|---|
| **VPC** | Virtual Private Cloud | AWS 上的私有網路，由一段 CIDR 定義 |
| **CGW** | Customer Gateway | AWS 上的一筆**設定資源**，代表地端的實體路由器（記錄其公開 IP、BGP ASN） |
| **VGW** | Virtual Private Gateway | 掛在**單一 VPC** 上的 AWS 端閘道，是 VPN 與 DX Private VIF 的終點 |
| **TGW** | Transit Gateway | Region 層級的 **hub-and-spoke** 網路中樞，支援遞移路由，可接 VPC、VPN、DXGW、其他 Region 的 TGW |
| **DXGW** | Direct Connect Gateway | **全球**資源，讓一條 DX 連到多個 Region、多個帳號的 VPC；**不提供 VPC 之間互通** |

### 2.2 地端到 AWS 的連線

| 名詞 | 定義 |
|---|---|
| **Site-to-Site VPN** | 走網際網路的 IPsec 加密通道；每條連線 **2 個 tunnel**（不同 AZ），每個 tunnel 約 **1.25 Gbps** |
| **Direct Connect (DX)** | 地端到 AWS 的**實體專線**；不走公網、延遲穩定、頻寬大；**預設不加密**；建置要**數週到數月** |
| **DX Location** | AWS 合作的機房，客戶設備與 AWS 路由器在這裡實體對接 |
| **Cross-Connect** | DX Location 機房內，客戶設備接到 AWS 路由器的那條**光纖** |
| **LOA-CFA** | AWS 核發的授權書，交給機房業者施工 Cross-Connect |
| **Dedicated Connection** | 向 AWS 直接申請、**獨佔**的實體 port：1 / 10 / 100 / 400 Gbps |
| **Hosted Connection** | 透過 **DX Partner** 取得，在 Partner 的線路上分一段 VLAN：50 Mbps ～ 25 Gbps |
| **VIF** (Virtual Interface) | 在同一條 DX 實體線上，用 **802.1Q VLAN** 切出的邏輯介面 |
| **Private VIF** | 接 **VGW** 或 **DXGW** → 存取 VPC 私有資源 |
| **Public VIF** | 接 AWS **公開服務**端點 → 用專線存取 S3、DynamoDB 等 |
| **Transit VIF** | 接 **DXGW → TGW** → 一條 DX 通往大量 VPC |

### 2.3 VPC 之間的互連

| 名詞 | 定義 |
|---|---|
| **VPC Peering** | 兩個 VPC 點對點直連；**不支援遞移路由**；CIDR **不可重疊** |
| **TGW Attachment** | 接到 TGW 的一個連線項目：VPC / VPN / DXGW / TGW Peering / Connect |
| **TGW Peering** | 不同 Region 的 TGW 對接，做跨 Region 互通 |
| **TGW Route Table** | TGW 可有多張路由表，控制哪些 attachment 互通、哪些隔離 |
| **PrivateLink** | 只把**特定服務**透過 VPC Endpoint 公開給其他 VPC；不靠路由互通，**CIDR 可重疊** |

### 2.4 功能與機制

| 名詞 | 定義 |
|---|---|
| **BGP** | 動態路由協定；DX 必用、VPN 可選，用來交換地端與 AWS 的路由 |
| **Route Propagation** | 讓 VGW／TGW 學到的路由自動加進路由表；**VPN 建好卻不通，常是沒開它** |
| **ECMP** | Equal-Cost Multi-Path，多條等成本路徑同時使用；**TGW 支援、VGW 不支援**，用來疊加多條 VPN 頻寬 |
| **VPN CloudHub** | 多個地端站點以 VPN 接到同一個 **VGW**，站點之間經 VGW 互通 |
| **VPN over DX** | 在 DX 上跑 IPsec VPN，補上 DX 不加密的缺點 |
| **MACsec** | Layer 2 加密，只支援部分速度的 Dedicated Connection |
| **IP Multicast** | **TGW 是 AWS 上唯一支援 Multicast 的服務** |
| **Amazon VPC IPAM** | 集中規劃與管理 IP，避免 CIDR 重疊 |

## 3. VGW、CGW 與 Site-to-Site VPN

```mermaid
flowchart LR
    subgraph ONPREM["地端"]
        R["實體路由器"]
    end
    CGW["CGW<br/>(AWS 上代表 R 的設定)"]
    subgraph AWS["AWS / VPC"]
        VGW["VGW"]
        RT["VPC 路由表<br/>（需開 Route Propagation）"]
        EC2["EC2 / RDS"]
    end

    R -. "對應" .- CGW
    R -- "Tunnel 1 (AZ-a)" --> VGW
    R -- "Tunnel 2 (AZ-b)" --> VGW
    VGW -- "傳播地端路由" --> RT
    RT --> EC2
```

- 一條 **Site-to-Site VPN Connection** = CGW ↔ VGW（或 TGW），內含 **2 條 tunnel**。
- **一個 VGW 一次只能掛 1 個 VPC**；VGW 本身不收費，只收 VPN 連線時數與流量。

### VPN CloudHub

```mermaid
flowchart LR
    A["分公司 A"] -- VPN --> VGW["VGW"]
    B["分公司 B"] -- VPN --> VGW
    C["分公司 C"] -- VPN --> VGW
    VGW --- VPC["VPC"]
    A <-. "經 VGW 互通" .-> B
```

## 4. Direct Connect：實體層與邏輯層

```mermaid
flowchart LR
    subgraph PHY["實體層（Connection）"]
        DC["你的資料中心<br/>路由器"]
        LM["最後一哩線路<br/>(電信商 / Partner)"]
        CAGE["DX Location<br/>你或 Partner 的機櫃"]
        XC["Cross-Connect 光纖<br/>(憑 LOA-CFA 施工)"]
        AR["AWS DX 路由器"]
        DC --> LM --> CAGE --> XC --> AR
    end

    subgraph LOG["邏輯層（同一條線用 VLAN 切開）"]
        PV["Private VIF"]
        PUV["Public VIF"]
        TV["Transit VIF"]
    end

    AR --> PV
    AR --> PUV
    AR --> TV
    PV --> VGW["VGW → 1 個 VPC"]
    PV --> DXGW["DXGW → 多 Region 的 VPC"]
    TV --> DXGW2["DXGW → TGW → 大量 VPC"]
    PUV --> S3["S3 / DynamoDB 等公開服務"]
```

**申請流程（Dedicated）**：Console 申請 → AWS 分配 port 並發 **LOA-CFA** → 機房拉 **Cross-Connect** → 處理最後一哩 → 設定 **802.1Q VLAN + BGP** → 建立 **VIF**。實體施工是 DX 慢的原因。

### DX 高可用等級

```mermaid
flowchart TB
    subgraph L1["一般：DX + VPN 備援（最便宜）"]
        O1["地端"] == DX ==> A1["AWS"]
        O1 -- "VPN（網際網路）" --> A1
    end
    subgraph L2["High Resiliency：2 個 DX Location 各 1 條"]
        O2["地端"] == "Location 1" ==> A2["AWS"]
        O2 == "Location 2" ==> A2
    end
    subgraph L3["Maximum Resiliency：2 個 DX Location 各 2 條"]
        O3["地端"] == "Loc1-a" ==> A3["AWS"]
        O3 == "Loc1-b" ==> A3
        O3 == "Loc2-a" ==> A3
        O3 == "Loc2-b" ==> A3
    end
```

## 5. DX 與 Site-to-Site VPN 的關係

兩者是**各自獨立的服務**，沒有強制依賴。一起用時有兩種組合：

```mermaid
flowchart LR
    subgraph P["組合 ①：並聯（VPN 當備援，互不依賴）"]
        R1["地端路由器"] == "DX（主要）" ==> G1["VGW / TGW"]
        R1 -- "VPN（備援，網際網路）" --> G1
    end
    subgraph S["組合 ②：串聯 VPN over DX（VPN 依賴 DX）"]
        R2["地端路由器"] == "DX 專線<br/>內含 IPsec tunnel" ==> G2["TGW（Transit VIF + Private IP VPN）<br/>或 VPN 公開端點（Public VIF）"]
    end
```

| 關係 | 依賴性 | 目的 |
|---|---|---|
| 各自單獨使用 | 無 | — |
| VPN 當 DX 備援（並聯） | 無，兩條獨立路徑 | 高可用、省成本 |
| VPN over DX（串聯） | **VPN 依賴 DX** | 加密 + 專線穩定 |

**同時存在時流量走哪條？** AWS 路由優先順序：

1. 最長前綴 (longest prefix match)
2. VPC 路由表中的靜態路由
3. **DX 的 BGP 路由**
4. VPN 的靜態路由
5. VPN 的 BGP 路由

→ 前綴一樣長時，**DX 一定優先於 VPN**。

## 6. Transit Gateway 與 VPC 互連方式

### 沒有 TGW vs 有 TGW

```mermaid
flowchart LR
    subgraph MESH["VPC Peering：N×(N-1)/2 條，且不可遞移"]
        a1["VPC-A"] --- b1["VPC-B"]
        a1 --- c1["VPC-C"]
        a1 --- d1["VPC-D"]
        b1 --- c1
        b1 --- d1
        c1 --- d1
    end
    subgraph HUB["Transit Gateway：N 條，可遞移"]
        T["TGW"]
        a2["VPC-A"] --- T
        b2["VPC-B"] --- T
        c2["VPC-C"] --- T
        d2["VPC-D"] --- T
        vpn["地端 VPN（ECMP）"] --- T
        dx["DXGW（Transit VIF）"] --- T
        T --- tp["其他 Region 的 TGW<br/>(TGW Peering)"]
    end
```

- TGW **多個 VPC 互連**、**雲地混合**兩種都能做，最常見是兩者一起。
- 只有 1 個 VPC 的雲地混合 → **VGW** 就夠；VPC 多或要 ECMP → **TGW**。
- 跨帳號共享 TGW → **AWS RAM**。

### 用 TGW 路由表做隔離

```mermaid
flowchart LR
    PROD["Prod VPC"] --- RT1["TGW 路由表：Prod"]
    DEV["Dev VPC"] --- RT2["TGW 路由表：Dev"]
    RT1 --> SHARED["Shared Services VPC"]
    RT2 --> SHARED
    PROD x--x DEV
```

Prod 與 Dev 都能到 Shared Services，但彼此不互通。

### CIDR 重疊

```mermaid
flowchart LR
    A["VPC-A<br/>10.0.0.0/16"] --- T["TGW 路由表<br/>10.0.0.0/16 → VPC-A"]
    B["VPC-B<br/>10.0.0.0/16"] -. "可接上，但路由<br/>不會被傳播 → 不通" .- T
```

| 互連方式 | CIDR 可重疊？ |
|---|---|
| VPC Peering | ❌ 連 peering 都建不起來 |
| Transit Gateway | ⚠️ 可 attach，但重疊網段**無法路由** |
| PrivateLink | ✅ 可以（不靠路由） |

重疊時的解法：**PrivateLink**（考試最常見）、**Private NAT Gateway**、重新規劃 IP。

## 7. 總比較

| | VGW | TGW | DXGW | VPC Peering | PrivateLink |
|---|---|---|---|---|---|
| 範圍 | 單一 VPC | 單一 Region（可 peering 跨 Region） | 全球 | 兩個 VPC | 服務提供者 → 使用者 |
| 連 VPC 數 | 1 | 數千 | 多個（跨 Region/帳號） | 1 對 1 | 不限 |
| VPC 之間互通 | ❌ | ✅ | ❌ | ✅（僅這兩個） | ❌（只開放服務） |
| 遞移路由 | ❌ | ✅ | ❌ | ❌ | N/A |
| ECMP | ❌ | ✅ | — | — | — |
| CIDR 重疊 | — | ⚠️ 不能路由 | — | ❌ | ✅ |
| 接 VPN | ✅ | ✅ | ❌ | — | — |
| 接 DX | Private VIF | 經 DXGW（Transit VIF） | Private / Transit VIF | — | — |

| | Site-to-Site VPN | Direct Connect |
|---|---|---|
| 線路 | 網際網路 | 實體專線 |
| 加密 | ✅ IPsec | ❌ 預設無（VPN over DX / MACsec） |
| 頻寬 | 每 tunnel ~1.25 Gbps（TGW + ECMP 可疊加） | 1～400 Gbps（Dedicated）；50 Mbps～25 Gbps（Hosted） |
| 延遲 | 不穩定 | 穩定 |
| 建置時間 | 分鐘到小時 | 數週到數月 |
| 成本 | 低 | 高 |

## 8. 考試關鍵字對照

| 題目描述 | 答案 |
|---|---|
| 地端 VPN 連**單一 VPC** | CGW + **VGW** + Site-to-Site VPN |
| VPN 建好但 EC2 連不到地端 | 開 **Route Propagation**／檢查路由表、SG |
| 多個分公司低成本互通 | **VPN CloudHub** |
| 提高 VPN 頻寬 | **TGW + ECMP**（多條 VPN） |
| 數十／數百個 VPC + 地端，簡化管理 | **Transit Gateway** |
| transitive routing、hub-and-spoke | **Transit Gateway** |
| 需要 IP Multicast | **Transit Gateway** |
| 只有 2～3 個 VPC、成本最低 | **VPC Peering** |
| CIDR 重疊，要存取對方某個服務 | **PrivateLink** |
| 穩定延遲、大量資料、不走公網 | **Direct Connect** |
| 馬上就要連線 | **Site-to-Site VPN**（不是 DX） |
| DX 要加密 | **VPN over DX**（或 MACsec） |
| DX 的低成本備援 | **Site-to-Site VPN** |
| DX 最高可用性 | **2 個 DX Location × 2 條連線** |
| 一條 DX 連多個 Region 的 VPC | **Direct Connect Gateway** |
| DX 連大量 VPC | **DXGW + Transit VIF + TGW** |
| 透過 DX 存取 S3 | **Public VIF** |

## 附錄：Pilot Light 與資料庫複寫機制

> DR 策略完整比較見 [Task 2.2 第 5 節](../02-design-resilient-architectures/task-2.2-high-availability-fault-tolerance.md)。

```mermaid
flowchart LR
    subgraph PRI["主要 Region（正常運作）"]
        APP1["應用層 EC2 / ASG"]
        DB1["主資料庫"]
        APP1 --> DB1
    end
    subgraph DR["DR Region（Pilot Light）"]
        APP2["應用層：關機 / desired = 0<br/>或只有 AMI + CloudFormation"]
        DB2["Read Replica / Global DB 次要叢集<br/>（持續運行）"]
    end
    DB1 == "持續非同步複寫" ==> DB2
    R53["Route 53 failover"] -.-> APP1
    R53 -. "災難時切換" .-> APP2
```

- **資料一直在同步，伺服器需要時才開**：RPO 低（秒到分鐘），RTO 數十分鐘。
- 與 **Warm Standby** 的差別：Warm Standby 的應用層是以**縮小規模持續運行**，可以處理流量。

| 引擎 | 跨 Region 複寫機制 |
|---|---|
| RDS MySQL / MariaDB | **binlog**（非同步、邏輯複寫） |
| RDS PostgreSQL | **WAL** streaming replication |
| RDS Oracle | **redo log**（Oracle Data Guard） |
| RDS SQL Server | Always On Availability Groups（非同步） |
| **Aurora Global Database** | **儲存層傳送 redo log**，不經引擎；延遲通常 < 1 秒，RPO ~1 秒、RTO ~1 分鐘 |
| DynamoDB Global Tables | 變更紀錄非同步多 Region 複寫，last-writer-wins |
| S3 CRR | 物件非同步複製；**RTC** 保證 99.99% 在 15 分鐘內 |

考試不考 binlog／WAL 細節，只要記得：跨 Region Replica 是**非同步**、DR 時要 **promote**；要極低 RPO/RTO 選 **Aurora Global Database**；Multi-AZ 是 HA，跨 Region 才是 DR。
