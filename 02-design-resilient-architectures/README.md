# Domain 2：Design Resilient Architectures（26%）

> 官方來源：https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03-domain2.html

| Task | 主題 | 筆記 |
|---|---|---|
| 2.1 | Design scalable and loosely coupled architectures | [task-2.1-scalable-loosely-coupled.md](task-2.1-scalable-loosely-coupled.md) |
| 2.2 | Design highly available and/or fault-tolerant architectures | [task-2.2-high-availability-fault-tolerance.md](task-2.2-high-availability-fault-tolerance.md) |

---

## Task 2.1：Design scalable and loosely coupled architectures

**Knowledge of**
- API creation and management (Amazon API Gateway, REST API)
- AWS managed services 用途（AWS Transfer Family、Amazon SQS、AWS Secrets Manager）
- Caching strategies（快取策略）
- Microservices 設計原則（stateless vs stateful）
- Event-driven architectures（事件驅動）
- Horizontal scaling and vertical scaling
- Edge accelerators（CDN）
- 將應用遷移到 containers
- Load balancing（ALB）
- Multi-tier architectures
- Queuing and messaging（publish/subscribe）
- Serverless（AWS Fargate、AWS Lambda）
- Storage types（object、file、block）
- Container orchestration（Amazon ECS、Amazon EKS）
- 何時使用 read replicas
- Workflow orchestration（AWS Step Functions）

**Skills in**
- 依需求設計 event-driven、microservice、multi-tier 架構
- 決定架構中各元件的擴展策略
- 判斷達成 loose coupling 所需的服務
- 判斷何時用 containers
- 判斷何時用 serverless
- 依需求推薦 compute、storage、networking、database 技術
- 使用 purpose-built 服務

## Task 2.2：Design highly available and/or fault-tolerant architectures

**Knowledge of**
- AWS global infrastructure（AZ、Region、Amazon Route 53）
- AWS managed services 用途（Amazon Comprehend、Amazon Polly）
- 基本網路概念（route tables）
- DR 策略（backup and restore、pilot light、warm standby、active-active failover、RPO、RTO）
- Distributed design patterns
- Failover strategies
- Immutable infrastructure
- Load balancing（ALB）
- Proxy concepts（Amazon RDS Proxy）
- Service quotas and throttling（例如為 standby 環境設定 service quotas）
- Storage options and characteristics（durability、replication）
- Workload visibility（AWS X-Ray）

**Skills in**
- 決定確保基礎設施完整性的自動化策略
- 判斷跨 Region / AZ 達成 HA / 容錯所需的服務
- 依業務需求找出 HA 的關鍵指標
- 消除 single point of failure
- 確保資料耐久與可用（backups）
- 依業務需求選擇 DR 策略
- 在無法修改程式的情況下，用 AWS 服務提升 legacy 應用的可靠度
- 使用 purpose-built 服務
