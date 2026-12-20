# Task 3.1：Determine high-performing and/or scalable storage solutions

## 1. Amazon S3 效能
- 自動擴展：**每個 prefix** 每秒 3,500 PUT/COPY/POST/DELETE、5,500 GET/HEAD。要更高吞吐 → **分散到多個 prefix**。
- **Multipart upload**：>100 MB 建議使用，>5 GB **必須**使用；可平行上傳、失敗只重傳該 part。單一物件最大 5 TB。
- **S3 Transfer Acceleration**：透過 CloudFront edge 加速**遠距離上傳**到 bucket。
- **Byte-range fetches**：平行下載同一物件的不同區段、或只取部分資料。
- **S3 Select**：用 SQL 只取物件中需要的資料（減少傳輸）。
- 讀取熱門內容 → 前面加 **CloudFront**。
- **S3 Express One Zone**：單一 AZ、**個位數毫秒延遲**的高效能儲存類別（directory bucket），適合 ML 訓練、分析等高頻存取。
- 強一致性：S3 寫入後讀取為 **strong read-after-write consistency**。

## 2. Amazon EBS（Block）

| Volume | 類型 | 基本 IOPS | 最大 IOPS | 用途 |
|---|---|---|---|---|
| **gp3** | SSD | **3,000**（不論容量都有，另含 125 MB/s） | 16,000（可**獨立設定** IOPS 與吞吐） | 一般用途，預設首選；比 gp2 便宜 |
| gp2 | SSD | **3 IOPS/GB**（最低 100）；<1 TB 可 burst 到 3,000 | 16,000（IOPS 隨容量增加，3 IOPS/GB） | 舊一代 |
| **io2 Block Express** | SSD | 無基本值，**自行指定**（Provisioned IOPS，最多 1,000 IOPS/GB） | **256,000** | 關鍵 DB、需要 sub-ms 延遲、高耐久性 |
| io1 | SSD | 無基本值，**自行指定**（Provisioned IOPS，最多 50 IOPS/GB） | 64,000 | 高 IOPS DB |
| **st1** | HDD | 看吞吐量：基本 **40 MB/s per TB**（可 burst 到 250 MB/s per TB） | 500（吞吐優化 ~500 MB/s） | 大數據、log、資料倉儲等**循序讀寫** |
| **sc1** | HDD | 看吞吐量：基本 **12 MB/s per TB**（可 burst 到 80 MB/s per TB） | 250（~250 MB/s） | 冷資料、**最便宜** |

- HDD（st1/sc1）**不能當開機磁碟**。
- EBS **綁定單一 AZ**；要搬到其他 AZ → snapshot → 在目標 AZ restore。
- **Multi-Attach**：io1/io2 可同時掛到同 AZ 最多 16 台 Nitro instance（應用需處理寫入協調）。
- EBS-optimized instance：專用頻寬給 EBS。
- Snapshot 還原後首次讀取較慢 → **Fast Snapshot Restore (FSR)**。

## 3. Instance Store
- 實體連接在主機上的暫存磁碟，**極高 IOPS、超低延遲**。
- **停止/終止/主機故障 → 資料消失**（reboot 保留）。
- 適合：快取、暫存、buffer、可由其他節點重建的資料（例如分散式 DB 複寫）。

## 4. Amazon EFS（File, Linux）
- **NFS v4**、**Linux only**、可同時被**跨 AZ 的數千台** EC2/ECS/Lambda 掛載、自動擴展容量。
- Performance mode：General Purpose（預設、低延遲）、Max I/O（舊，高並行）。
- Throughput mode：**Elastic**（自動依負載，建議）、Provisioned、Bursting。
- Storage class：Standard、Infrequent Access (IA)、Archive；用 **lifecycle policy** 自動搬移省錢。
- 部署：Regional（多 AZ）或 One Zone。

## 5. Amazon FSx 家族
| 服務 | 用途 |
|---|---|
| **FSx for Windows File Server** | **SMB 協定、Windows、Active Directory 整合**、DFS；Single/Multi-AZ |
| **FSx for Lustre** | **HPC、ML、影像處理**，極高吞吐（數百 GB/s）、sub-ms 延遲；可**與 S3 整合**（lazy load S3 資料、寫回 S3）；Scratch（暫存、便宜）vs Persistent（長期、有複寫） |
| **FSx for NetApp ONTAP** | NFS + SMB + iSCSI 多協定、相容 NetApp、快照、去重壓縮 |
| **FSx for OpenZFS** | 從地端 ZFS 遷移、NFS、低延遲 |

## 6. Hybrid Storage（混合雲儲存）
### AWS Storage Gateway
| 類型 | 協定 | 後端 | 用途 |
|---|---|---|---|
| **S3 File Gateway** | NFS / SMB | S3 | 地端用檔案方式存取 S3，本地快取最近使用的資料 |
| **FSx File Gateway** | SMB | FSx for Windows | 地端低延遲存取 FSx（注意：新客戶可用性有變動，以官方為準） |
| **Volume Gateway** – Cached | iSCSI | S3（主資料在雲端，本地快取熱資料） | 擴充地端儲存容量 |
| **Volume Gateway** – Stored | iSCSI | 主資料在地端，非同步備份到 S3（EBS snapshot） | 低延遲存取完整資料集 + 雲端備份 |
| **Tape Gateway** | iSCSI VTL | S3 / Glacier | **取代實體磁帶備份**，備份軟體不用改 |

### 其他
- **AWS DataSync**：線上**大量搬移/同步**資料（NFS、SMB、HDFS、S3 相容、其他雲）到 S3/EFS/FSx，可排程、自動驗證、加密；比自己寫腳本快很多。
- **AWS Transfer Family**：SFTP/FTPS/FTP 到 S3/EFS。
- **AWS Snow Family**：離線大量資料搬遷（網路太慢或太貴時）。

## 7. 選擇指南
| 需求 | 答案 |
|---|---|
| 大量非結構化檔案、靜態網站、資料湖、備份 | **S3** |
| 單台 EC2 的 DB 磁碟、需要高 IOPS | **EBS io2** |
| 一般 EC2 開機/應用磁碟 | **EBS gp3** |
| 多台 Linux 共享檔案、自動擴展 | **EFS** |
| Windows 共享磁碟、SMB、AD | **FSx for Windows** |
| HPC / ML 高吞吐平行檔案系統 | **FSx for Lustre** |
| 暫存、最高 IOPS、可接受資料遺失 | **Instance Store** |
| 地端應用想用 S3 但只會 NFS/SMB | **S3 File Gateway** |
| 地端磁帶備份上雲 | **Tape Gateway** |

## 考試陷阱速記
- 「容量不可預測、要自動擴展的共享檔案系統（Linux）」→ EFS（不是 EBS）。
- 「EBS 需要 > 16,000 IOPS」→ io1/io2（gp3 上限 16,000）。
- 「上傳大檔案到遠方 Region 的 bucket 很慢」→ Multipart upload + **Transfer Acceleration**。
- 「Windows 應用需要共享儲存」→ FSx for Windows（EFS 不支援 Windows）。
