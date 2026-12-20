# AWS Certified Solutions Architect - Associate (SAA-C03) 讀書筆記

> 考試範圍來源（官方 Exam Guide）：
> https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html
> 擷取日期：2026-12-19

## 考試資訊

| 項目 | 內容 |
|---|---|
| 題數 | 65 題（50 題計分 + 15 題不計分，不會標示哪些不計分） |
| 題型 | Multiple choice（4 選 1）、Multiple response（5 個以上選項選 2 個以上） |
| 時間 | 130 分鐘 |
| 分數 | 100–1000，**720 及格** |
| 計分模型 | Compensatory：不必每個 domain 都及格，總分過就好 |
| 猜題 | 不倒扣，**每題都要作答** |
| 語言 | 含繁體中文 |
| 費用 | 150 USD |

## 四個 Domain 與比重

| # | Domain | 比重 | 約計分題數 | 目錄 |
|---|---|---|---|---|
| 1 | Design Secure Architectures | **30%** | ~15 | [01-design-secure-architectures](01-design-secure-architectures/README.md) |
| 2 | Design Resilient Architectures | 26% | ~13 | [02-design-resilient-architectures](02-design-resilient-architectures/README.md) |
| 3 | Design High-Performing Architectures | 24% | ~12 | [03-design-high-performing-architectures](03-design-high-performing-architectures/README.md) |
| 4 | Design Cost-Optimized Architectures | 20% | ~10 | [04-design-cost-optimized-architectures](04-design-cost-optimized-architectures/README.md) |

## 目錄結構

```
aws-saa-c03/
├── README.md                                  ← 本檔（總覽）
├── 01-design-secure-architectures/
│   ├── README.md                              ← 官方範圍（原文 + 中文）
│   ├── task-1.1-secure-access.md
│   ├── task-1.2-secure-workloads.md
│   └── task-1.3-data-security.md
├── 02-design-resilient-architectures/
│   ├── README.md
│   ├── task-2.1-scalable-loosely-coupled.md
│   └── task-2.2-high-availability-fault-tolerance.md
├── 03-design-high-performing-architectures/
│   ├── README.md
│   ├── task-3.1-storage.md
│   ├── task-3.2-compute.md
│   ├── task-3.3-database.md
│   ├── task-3.4-network.md
│   ├── hybrid-networking-glossary.md          ← VPN/DX/VGW/TGW 名詞與關係圖
│   └── task-3.5-data-ingestion.md
└── 04-design-cost-optimized-architectures/
    ├── README.md
    ├── task-4.1-storage-cost.md
    ├── task-4.2-compute-cost.md
    ├── task-4.3-database-cost.md
    └── task-4.4-network-cost.md
```

## 建議讀書順序

1. Domain 1（比重最高，且 IAM／VPC 是所有題目的基礎）
2. Domain 2（解耦、HA、DR，跟 Domain 1 一起占 56%）
3. Domain 3（服務選型：儲存、DB、網路、資料分析）
4. Domain 4（多數內容與 Domain 3 重疊，換成「最便宜」的角度複習）

## 通用解題心法

- 題目關鍵字決定答案方向：
  - **least operational overhead** → 託管服務、Serverless
  - **most cost-effective** → Spot／Savings Plans／S3 Lifecycle／Gateway Endpoint
  - **highly available** → Multi-AZ、ALB + Auto Scaling 跨 AZ
  - **decouple** → SQS／SNS／EventBridge
  - **real-time** → Kinesis Data Streams；**near real-time 送到 S3** → Data Firehose
- 先刪掉「技術上做不到」的選項，再從剩下的挑「最符合題目限制條件」的。
- 題目沒要求的功能不要多加（多加 = 多成本 / 多維運）。
