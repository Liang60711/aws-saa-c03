# Domain 4：Design Cost-Optimized Architectures（20%）

> 官方來源：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03-domain4.html

| Task | 主題 | 筆記 |
|---|---|---|
| 4.1 | Design cost-optimized storage solutions | [task-4.1-storage-cost.md](task-4.1-storage-cost.md) |
| 4.2 | Design cost-optimized compute solutions | [task-4.2-compute-cost.md](task-4.2-compute-cost.md) |
| 4.3 | Design cost-optimized database solutions | [task-4.3-database-cost.md](task-4.3-database-cost.md) |
| 4.4 | Design cost-optimized network architectures | [task-4.4-network-cost.md](task-4.4-network-cost.md) |

> 四個 task 都共同要求：**AWS cost management service features**（cost allocation tags、multi-account billing）與 **cost management tools**（AWS Cost Explorer、AWS Budgets、AWS Cost and Usage Report）。這部分統一整理在 Task 4.1 筆記開頭。

---

## Task 4.1：Design cost-optimized storage solutions
**Knowledge of**
- Access options（S3 **Requester Pays**）
- Cost management features / tools
- Storage services 用途（Amazon FSx、Amazon EFS、Amazon S3、Amazon EBS）
- Backup strategies
- Block storage options（HDD vs SSD volume types）
- Data lifecycles
- Hybrid storage（AWS DataSync、AWS Transfer Family、AWS Storage Gateway）
- Storage access patterns
- Storage tiering（物件儲存的冷層）
- Storage types（object、file、block）

**Skills in**
- 設計儲存策略（批次上傳 vs 個別上傳到 S3）
- 決定正確的儲存容量
- 決定傳資料到 AWS 的最低成本方式
- 判斷何時需要 storage auto scaling
- 管理 S3 object lifecycles
- 選擇備份/封存方案
- 選擇資料遷移服務
- 選擇儲存層級
- 選擇資料 lifecycle
- 選擇最具成本效益的儲存服務

## Task 4.2：Design cost-optimized compute solutions
**Knowledge of**
- Cost management features / tools
- Global infrastructure（AZ、Region）
- 購買選項（Spot Instances、Reserved Instances、Savings Plans）
- Distributed compute（edge processing）
- Hybrid compute（AWS Outposts）
- Instance types / families / sizes（memory optimized、compute optimized、virtualization）
- 運算使用率優化（containers、serverless、microservices）
- Scaling strategies（auto scaling、hibernation）

**Skills in**
- 選擇負載平衡策略（ALB L7 vs NLB L4 vs GWLB）
- 決定擴展方法（horizontal vs vertical、EC2 hibernation）
- 選擇具成本效益的運算服務（AWS Lambda、Amazon EC2、AWS Fargate）
- 判斷不同工作負載需要的可用性（production vs non-production）
- 選擇 instance family
- 選擇 instance size

## Task 4.3：Design cost-optimized database solutions
**Knowledge of**
- Cost management features / tools
- Caching strategies
- Data retention policies
- Database capacity planning（capacity units）
- Database connections and proxies
- Database engines（heterogeneous / homogeneous migrations）
- Database replication（read replicas）
- Database types（relational vs non-relational、Amazon Aurora、Amazon DynamoDB）

**Skills in**
- 設計備份與保留政策（snapshot 頻率）
- 選擇 DB engine（MySQL vs PostgreSQL）
- 選擇具成本效益的 DB 服務（DynamoDB vs Amazon RDS、serverless）
- 選擇具成本效益的 DB 類型（time series、columnar format）
- 將 schema 與資料遷移到不同位置或不同引擎

## Task 4.4：Design cost-optimized network architectures
**Knowledge of**
- Cost management features / tools
- Load balancing（ALB）
- NAT gateways（NAT instance vs NAT gateway 成本）
- Network connectivity（private lines、dedicated lines、VPNs）
- Network routing, topology, and peering（AWS Transit Gateway、VPC peering）
- Network services（DNS）

**Skills in**
- 設定 NAT gateway 類型（單一共用 vs 每 AZ 一個）
- 設定網路連線（AWS Direct Connect vs VPN vs internet）
- 設定路由以降低傳輸成本（Region 間、AZ 間、private 到 public、AWS Global Accelerator、VPC endpoints）
- 判斷 CDN 與 edge caching 的策略需求
- 檢視既有工作負載的網路優化
- 選擇 throttling 策略
- 選擇網路設備的頻寬配置（單一 VPN vs 多條 VPN、Direct Connect 速度）
