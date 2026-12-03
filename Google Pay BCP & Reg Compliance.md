# Google Pay: High-Availability BCP/DR & Regulatory Compliance Architecture
# Google Pay：高可用業務連續性（BCP/DR）與金融監管合規架構筆記

**Date / 日期:** 2026-12-03  
**Context / 背景:** Architectural synthesis on how Google Pay achieves full redundancy (BCP/DR) under strict payment data localization regulations (e.g., RBI in India, MAS in Singapore), and how dynamic cloud networks produce formal audit trails for financial regulators. / 剖析 Google Pay 如何在嚴格支付資料在地化法規（如印度央行 RBI、新加坡金管局 MAS）下實現完全冗餘（BCP/DR），以及動態雲端網路如何向金融監管產出正式稽核證據鏈。

---

## Key Takeaway / 關鍵總結

> **English:** Google Pay balances planetary-scale network agility with strict financial compliance by combining **Sovereign Data Boundaries** (in-country Multi-AZ / Multi-Region synchronous replication), **Geofenced Cold Potato Routing** (local Edge PoP ingress + private in-country backbone), and a **Formal Compliance Audit Chain** (independent System Audit Reports, timestamped DR failover drills, and immutable policy guardrails).  
> **繁體中文：** Google Pay 透過**「主權資料邊界（境內多可用區／多城市即時同步冗餘）」**、**「地理圍欄冷土豆路由（本地 Edge PoP 接入＋境內私有骨幹）」**與**「正式合規稽核證據鏈（獨立系統稽核報告 SAR、定期 DR 演練實測紀錄與不可篡改政策防呆）」**，同時滿足系統「完全冗餘（Full Redundancy）」與金融監管的「可證明性（Auditability）」。

---

## 1. Sovereign In-Country Redundancy (BCP & DR Architecture)
## 一、 主權資料邊界內的「完全冗餘」架構（BCP 與 DR 設計）

Under strict payment data localization mandates (such as the Reserve Bank of India's *Storage of Payment System Data* directive), primary payment ledgers, backups, and Disaster Recovery (DR) sites **must remain 100% within national borders**. Google Pay cannot rely on cross-border failover (e.g., failing over from India to Singapore) and instead builds full redundancy inside the country:  
在嚴格的支付資料在地化法規（例如印度央行 RBI 規範）下，支付交易帳本、備份與災難備援（DR）站點**必須 100% 留在國境之內**。Google Pay 無法依賴跨境容錯（例如從印度切換至新加坡機房），而是在境內建立完整的雙重冗餘架構：

* **In-Country Multi-AZ & Multi-Region Deployment / 境內多可用區與多城市部署：**  
  In India, Google Cloud operates two distinct regions—**Mumbai (`asia-south1`)** and **Delhi (`asia-south2`)**—each comprising multiple physically isolated Availability Zones (AZs) with independent power, cooling, and fiber feeds.  
  在印度，Google Cloud 建置了 **Mumbai（`asia-south1`）** 與 **Delhi（`asia-south2`）** 兩個獨立雲端區域，每個區域內部皆包含多個電力、冷卻與光纖完全實體隔離的可用區（AZ）。
* **Synchronous Distributed Ledger Replication / 強一致性分散式同步複製：**  
  Core transaction state and ledger data utilize globally consistent distributed database architectures (such as **Cloud Spanner** principles) to replicate synchronously across AZs and paired domestic regions. This ensures near-zero data loss (**RPO ≈ 0**) and sub-minute recovery (**RTO**) during facility or city-level outages without data ever crossing national boundaries.  
  核心交易狀態與帳本採用強一致性分散式資料庫架構（如 **Cloud Spanner** 設計理念），在境內多可用區與雙城市之間進行即時同步複製，確保單一機房斷電或單一城市天災時達成趨近零資料遺失（**RPO ≈ 0**）與極短復原時間（**RTO**），且所有副本自始至終不離開國界。
* **Dedicated Domestic Fiber Backbone / 境內專用光纖骨幹互連：**  
  Inter-region synchronization between Mumbai and Delhi traverses Google’s private domestic optical backbone rather than public internet transit, eliminating external BGP routing leaks or cross-border traffic spillover.  
  Mumbai 與 Delhi 之間的跨區資料同步全程走 Google 在印度境內的私有光纖骨幹，避免公共網際網路路由外溢或跨境繞道風險。

---

## 2. Geofenced Cold Potato Routing & Edge Resilience
## 二、 地理圍欄冷土豆路由與邊緣網路容錯

While Google’s global network uses **Cold Potato Routing** to ingest user traffic at the nearest Edge PoP and carry it over private fiber, regulated payment workloads enforce **geofenced routing policies**:  
雖然 Google 全球網路預設透過 **Cold Potato Routing（冷土豆路由）** 在最近 Edge PoP 吸納流量並走私有骨幹傳輸，但受監管的支付業務會額外加上**「地理圍欄（Geofencing）與本地對等互連」**控管：

```mermaid
flowchart LR
    User["End User (Mobile App)<br/>終端支付用戶"] -->|"Anycast Ingress<br/>就近接入"| PoP1["Local Edge PoP A (Primary)<br/>境內邊緣節點 A（主用）"]
    User -.->|"Automatic Failover<br/>節點異常自動切換"| PoP2["Local Edge PoP B (Backup)<br/>境內邊緣節點 B（備援）"]
    
    subgraph SovereignBoundary["Sovereign Data & Network Boundary (e.g., India) / 國家主權資料與網路邊界"]
        PoP1 -->|"Private Domestic Backbone<br/>境內私有骨幹"| Reg1["Primary Region (Mumbai / asia-south1)<br/>主用區域：多 AZ 同步寫入"]
        PoP2 -->|"Private Domestic Backbone<br/>境內私有骨幹"| Reg2["DR Region (Delhi / asia-south2)<br/>備援區域：熱備援同步"]
        Reg1 <-->|"Synchronous Replication (RPO ≈ 0)<br/>跨城即時同步複製"| Reg2
        Reg1 -->|"Dedicated Financial Leased Line<br/>金融專線對接"| Clearing["Local Clearing Network (e.g., NPCI / UPI)<br/>當地清算網路與合作銀行"]
        Reg2 -.->|"Standby Clearing Link<br/>備援清算專線"| Clearing
    end
