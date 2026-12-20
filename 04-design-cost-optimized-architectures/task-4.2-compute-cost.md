# Task 4.2：Design cost-optimized compute solutions

## 1. EC2 購買選項（必考）

| 選項 | 折扣（約） | 承諾 | 適用 |
|---|---|---|---|
| **On-Demand** | 0% | 無 | 短期、不可預測、**不能中斷**、測試新應用 |
| **Reserved Instances (RI)** | 最高 ~72% | 1 或 3 年 | **穩定、長期**運行（例如 production DB 24/7） |
| **Savings Plans** | 最高 ~72% | 1 或 3 年，承諾**每小時花費金額** | 穩定用量，但想保留彈性 |
| **Spot Instances** | 最高 ~90% | 無，**AWS 可隨時收回（2 分鐘通知）** | **可中斷、容錯**的工作：批次、CI/CD、大數據、無狀態 web |
| **Dedicated Hosts** | — | 可隨需或保留 | **BYOL（以 socket/core 計費的授權）**、合規需要實體主機可見性 |
| **Dedicated Instances** | — | — | 硬體不跟其他客戶共用，但無主機層級控制 |
| **On-Demand Capacity Reservations** | 0%（可搭配 SP/RI 折扣） | 無 | **確保某 AZ 一定有容量**（例如活動當天） |

### RI 細節
- **Standard RI**：折扣最大，可改 AZ、size（同家族，Linux），**不能換 instance family**。
- **Convertible RI**：折扣較小（~66%），**可換 instance family、OS**。
- 付款：All Upfront（最便宜）> Partial Upfront > No Upfront。
- **Regional RI** 有 size flexibility；**Zonal RI** 才有容量保留。
- 用不到的 Standard RI 可以在 **RI Marketplace** 賣掉。

### Savings Plans 細節
- **Compute Savings Plans**：最彈性，適用任何 **EC2 family / Region / OS、Fargate、Lambda**（~66%）。
- **EC2 Instance Savings Plans**：綁定某 Region 的某 instance family（~72%），可換 size/OS/AZ。
- SageMaker Savings Plans。

> 題目：「穩定工作負載，未來可能換 instance type 或改用 Fargate/Lambda」→ **Compute Savings Plans**。

### Spot 重點
- **Spot Fleet / EC2 Fleet**：混合 On-Demand + Spot，多種 instance type 分散風險。
- **ASG mixed instances policy**：例如基本容量用 On-Demand，其他用 Spot；allocation strategy 建議 **price-capacity-optimized**。
- 中斷處理：監聽 interruption notice（EventBridge）、checkpoint、無狀態設計。
- **Spot 不適合**：DB 主節點、不能中斷的關鍵工作。

## 2. 成本最佳化組合策略（常考題型）
```
基本負載（24/7 穩定）    → Reserved Instances / Savings Plans
可預期的尖峰           → On-Demand + Scheduled scaling
可中斷的額外運算         → Spot
```

## 3. 運算服務選擇
| 服務 | 成本特性 | 適用 |
|---|---|---|
| **Lambda** | 按請求數 + 執行時間（GB-秒），**閒置不收費** | 間歇、事件驅動、低到中流量 |
| **Fargate** | 按 vCPU + 記憶體每秒計費，不需管 EC2 | 容器、不想管伺服器；可用 **Fargate Spot** 省 ~70% |
| **EC2** | 依 instance 計費，可搭 RI/SP/Spot | 長期高使用率、需要特定硬體 |
| ECS on EC2 | 高密度裝箱、搭 Spot/RI | 大量容器、穩定負載 |

- 一直滿載高流量的工作 → EC2 + Savings Plans 通常比 Lambda 便宜。
- 低使用率 / 間歇工作 → Lambda 最便宜（不用付閒置時間）。

## 4. Instance Family 與 Size
- **Right-sizing**：使用 **Compute Optimizer** / Cost Explorer 的建議，降級長期低 CPU 使用率的 instance。
- 選對家族：記憶體瓶頸用 R、CPU 瓶頸用 C，避免為了一項資源買大一號的 general purpose。
- **Graviton（ARM）** 提供更好的價格效能。
- **T 系列 burstable**：平均使用率低、偶有尖峰 → 便宜；但持續高 CPU 會耗盡 credits（unlimited 模式會額外收費）。
- Virtualization：現代 instance 基於 **Nitro System**（HVM），效能接近 bare metal；也有 `.metal` 裸機 instance。

## 5. Scaling 策略與成本
- **Horizontal scaling + Auto Scaling**：依需求增減，不為尖峰常態付費。
- **Vertical scaling**：簡單但有上限、需停機。
- **Scheduled scaling**：下班時間把 dev/test 縮到 0。
- **EC2 Hibernation**：把 RAM 內容存到 EBS（需加密的 root volume），停止時不收 instance 費用，**啟動時快速恢復原本記憶體狀態**（適合需要長時間預熱的應用）。
- 非上班時間停止 dev/test instance：**Instance Scheduler on AWS**、EventBridge + Lambda。

## 6. 不同工作負載的可用性需求
| 工作負載 | 建議 |
|---|---|
| Production | Multi-AZ、RI/SP、On-Demand 備援 |
| Non-production（dev/test） | 單 AZ、Spot、非上班時間關機、較小 instance |
| 批次 / 分析 | Spot、AWS Batch |

> 不是每個環境都需要 Multi-AZ，**依業務需求決定**可以省很多錢。

## 7. 負載平衡策略與成本
- **ALB**（L7）：一個 ALB 可用 **host/path-based routing 服務多個應用**，減少 LB 數量。
- **NLB**（L4）：高效能 TCP/UDP。
- **GWLB**：第三方設備。
- 計費：每小時 + LCU（Load Balancer Capacity Unit）。合併多個小服務到同一個 ALB 可以省錢。

## 8. Edge 與 Hybrid 運算
- **Edge processing**：CloudFront Functions（最便宜）、Lambda@Edge → 減少 origin 負載。
- **AWS Outposts**：在地端執行 AWS 服務（資料落地、低延遲），硬體按期付費。
- **AWS Local Zones / Wavelength**：靠近使用者的運算。
- 容器、serverless、微服務 → 提高資源使用率，減少閒置。

## 考試陷阱速記
- 「可以中斷、要最便宜」→ **Spot**。
- 「穩定運行 3 年」→ **3 年 All Upfront RI / Savings Plans**。
- 「穩定使用但未來會改架構（EC2 → Fargate/Lambda）」→ **Compute Savings Plans**。
- 「軟體授權綁定實體 core/socket」→ **Dedicated Hosts**。
- 「要保證特定 AZ 有容量，不想長期承諾」→ **On-Demand Capacity Reservation**。
- 「EC2 CPU 長期 10%」→ right-size（Compute Optimizer）。
- 「dev 環境晚上和週末不用」→ 排程停止 instance。
