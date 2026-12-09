---
title: "The SIJORI Compute Spillover Trilogy: What Batam Protests, Google’s TNB Clean Energy Deal, and the Schneider–Veolia Alliance Reveal About AI Infrastructure Delivery / 新柔巴算力三角三重奏：從巴淡島抗議、Google 簽約大馬國能到施耐德聯手威立雅，看懂 AI 基建交付的「水電生存戰」"
date: 2026-12-09
tags: [AI Infrastructure, Data Center, Liquid Cooling, SIJORI, TPM, Sustainability, Energy & Water]
---

# The SIJORI Compute Spillover Trilogy: What Batam Protests, Google’s TNB Clean Energy Deal, and the Schneider–Veolia Alliance Reveal About AI Infrastructure Delivery
# 新柔巴算力三角三重奏：從巴淡島抗議、Google 簽約大馬國能到施耐德聯手威立雅，看懂 AI 基建交付的「水電生存戰」

---

## 1. Introduction: Three Mirrors of AI Compute Spillover / 引言：算力外溢後的「三面鏡子」

Over the past few years, Singapore's tight land and power boundaries have pushed massive AI compute demand outward—north into Johor, Malaysia, and south into Batam, Indonesia—shaping the high-profile SIJORI (Singapore–Johor–Batam) compute growth triangle.

過去幾年，新加坡受限於土地面積與能源供給上限，將龐大的 AI 算力需求往外推——向北外溢至馬來西亞柔佛（Johor），向南延伸至印尼巴淡島（Batam），形成了全球矚目的「新柔巴（SIJORI）算力成長三角」。

Many assume compute spillover is simply a logistics and fiber exercise: ship the racks, light up the subsea cables, and go live. Yet three industry developments emerging in late 2026 act as three mirrors reflecting the real physical bottlenecks of hyperscale deployment in Southeast Asia:
* Community protests in Batam, Indonesia, where local residents pushed back as data center expansions strained municipal water and power supplies.
* Google's clean energy agreement with Malaysia's Tenaga Nasional Berhad (TNB), locking in long-term renewable electricity through direct partnership with the national utility giant.
* The Schneider Electric–Veolia liquid cooling alliance, pairing power and cooling hardware expertise with global water and environmental services to roll out lifecycle fluid management ahead of broader industry adoption in 2027.

許多人以為，算力外溢不過是「把伺服器機櫃運過去、把海底光纖接通」的工程問題。然而，2026 年底接連浮現的三則產業新聞，卻像三面鏡子，照出了超大規模資料中心（Hyperscale Data Center）在東南亞落地的真實瓶頸：
* 印尼巴淡島傳出居民抗議，當地社區走上街頭，抗議資料中心擴張排擠了原本就吃緊的民生用水與電力供應。
* Google 與馬來西亞國家能源公司（TNB）達成清潔能源協議，透過與國家級電網巨頭直接合作，為馬來西亞資料中心鎖定長期綠電供應。
* 施耐德電機（Schneider Electric）宣布與威立雅（Veolia）結盟，能源管理與冷卻設備巨頭聯手全球水務環境服務龍頭，計畫在 2027 年全面推廣液冷系統的「全生命週期流體管理」。

Viewed together, these three stories tell one unified truth: as AI racks push past thermal and resource limits, project success no longer hinges solely on securing GPUs—it depends on winning an "inner and outer loop" battle across external resource/community governance and internal lifecycle fluid operations.

把這三件事並排放在一起看，你會發現它們根本是同一個故事的三個切面：當 AI 算力突破物理密度極限時，真正決定專案生死的不再只是買不買得到 GPU，而是能不能同時打贏「外部資源與社區關係」以及「內部全生命週期流體維運」的內外雙環戰役。

---

## 2. The Outer Loop (Batam vs. Malaysia): Without Power, Water, and Social License, Racks Never Power On / 外部戰場（巴淡島 vs. 馬來西亞）：沒有水電與社會許可，機櫃根本通不了電

From a Technical Program Management (TPM) perspective, site-selection criteria are undergoing a structural reset. Traditionally, teams prioritized land acquisition, fiber latency, and power tariffs. Across emerging Southeast Asian compute hubs, however, municipal water capacity, grid resilience, and community social license have shifted from background context to hard constraints sitting directly on the critical path.

從大型基礎設施專案管理（Technical Program Management, TPM）的視角來看，資料中心選址的評估邏輯正在發生劇烈洗牌。過去我們看土地取得、光纖延遲（Latency）與電價；但在東南亞這類新興算力樞紐，區域自來水管網餘裕、電網承載力與社區的「社會許可（Social License）」，已經從背景條件變成會直接卡死關鍵路徑（Critical Path）的硬約束。

The Batam protests serve as a stark warning: when data center buildouts outpace local civic infrastructure, operators risk losing not just sustainability scores, but their social license to operate—stalling equipment delivery, commissioning, and commercial service dates.

巴淡島的抗議事件就是最直接的警訊：如果資料中心園區的擴建速度遠超當地民生基礎設施的負荷，企業失去的不只是環保評鑑分數，而是地方社群的信任。抗議一旦爆發，設備進場、試車與商轉時程全都會被迫順延。

By contrast, Google's agreement with Malaysia's state utility TNB illustrates how hyperscalers de-risk the outer loop upfront. Rather than treating grid power as a passive utility hookup, Google converted a major external dependency into a structured, long-term clean energy partnership—securing reliable power aligned with 24/7 carbon-free goals while avoiding zero-sum competition with local residential supply.

反觀 Google 在馬來西亞的做法，則示範了超大規模雲端業者如何「拆彈」。透過直接與馬來西亞國營電力巨頭 TNB 簽署清潔能源協議，Google 實際上是把原本高度不確定的「外部公共資源依賴（External Dependency）」轉化為「結構性長期合作」——不僅確保了穩定且符合 24/7 減碳目標的綠電來源，更避免在電力吃緊時陷入與民生用電零和博弈的輿論風暴。

| Dimension / 維度 | Batam Community Protests / 巴淡島社區抗議 | Google × TNB Clean Energy Deal / Google × 大馬國能協議 | Schneider Electric × Veolia Alliance / 施耐德 × 威立雅結盟 |
| :--- | :--- | :--- | :--- |
| Arena / 戰場位置 | Outer Loop (Civic water/power & community) / 外部環境（社區與民生資源） | Outer Loop (National grid & clean energy) / 外部環境（國家電網與綠電架構） | Inner Loop (Data hall liquid cooling & chemistry) / 內部機房（液冷系統與水化學維運） |
| Core Tension / 核心問題 | Rapid buildouts straining local water and power supply / 算力擴張排擠當地有限水電，引發社區反彈 | High-density compute meeting strict clean power & grid limits / 高密度算力對穩定供電與減碳合規的龐大需求 | Operators buying liquid hardware without fluid chemistry expertise / AI 機櫃轉向液冷後，營運商缺乏流體管理與環保處置能力 |
| Delivery Takeaway / 交付啟示 | Losing social license stalls critical-path schedules / 喪失「社會許可」將直接卡死上線時程 | Upfront utility partnerships de-risk grid and ESG gates / 前置鎖定長期綠電協議，降低電網與 ESG 風險 | Handover shifts from hardware turn-on to lifecycle fluid SLA / 交付標準從「硬體通電」升級為「全生命週期流體服務」 |

---

## 3. The Inner Loop (Schneider × Veolia): Buying Liquid Hardware Is Easy; Managing Fluid Lifecycles Is Hard / 內部戰場（施耐德 × 威立雅）：買得到液冷硬體，卻管不好「流體的生命週期」

Once external power is secured and closed-loop liquid cooling is deployed to drive down Water Usage Effectiveness (WUE)—relieving pressure on local water supplies—the next challenge moves inside the data hall.

解決了外部電力來源，並透過導入閉環式（Closed-Loop）液冷大幅壓低耗水率（WUE）、減輕對外部水源的依賴後，挑戰緊接著回到資料中心牆內。

With liquid cooling projected to enter more than half of new data center projects by 2030, operators face an uncomfortable capability gap: traditional data center teams know power, networking, and servers, but rarely specialize in water chemistry or industrial waste-fluid compliance.

隨著先進 AI 處理器熱功耗不斷攀升，產業普遍預期到 2030 年，超過一半的新建資料中心都將採用液冷技術。但問題來了：傳統資料中心維運團隊懂電力、懂網路、懂伺服器，卻普遍不懂「水化學」與「工業廢液處置」。

That gap explains why Schneider Electric and Veolia joined forces. In direct-to-chip liquid cooling, filling the loop and powering on pumps is only day one:
* Galvanic corrosion and elastomer degradation happen when mixed-metal loops (copper/aluminum cold plates, stainless steel manifolds, brass/polymer quick-disconnects) and EPDM/FKM seals face drifting coolant chemistry or depleted corrosion inhibitors under sustained thermal loads, leading to pitting or slow weeping leaks.
* Micro-channel clogging occurs because high-power GPU cold plates rely on ultra-narrow micro-channels where minor biofouling, mineral scaling, or installation debris can spike differential pressure and trigger thermal throttling.
* End-of-life environmental compliance requires regulated recovery, purification, and disposal workflows rather than simply draining spent coolants containing inhibitors or glycols.

這正是能源管理巨頭施耐德電機與全球水務環境龍頭威立雅跨界聯姻的深層原因。在液冷時代，冷卻系統不是「把水灌進去、通電會轉」就沒事了：
* 多金屬電偶腐蝕與材料老化：冷板（Copper/Aluminum）、不鏽鋼管路與快拆接頭（QDC）的密封圈（如 EPDM/FKM）若與冷卻液化學特性不匹配，或緩蝕劑隨高溫消耗殆盡，就會引發點蝕與微滲漏（Weeping）。
* 微通道（Micro-channel）堵塞風險：高密度 GPU 冷板的流道極為狹窄，一點點生物膜、水垢或施工殘留微粒，就足以讓局部壓差飆升、晶片過熱降頻甚至損毀。
* 全生命週期的環保合規：含有緩蝕劑或乙二醇的冷卻液在劣化汰換時，無法像普通自來水一樣直接排放，必須經過專業的淨化、回收與法規處置。

By pairing Schneider's cooling hardware and digital monitoring with Veolia's water treatment, corrosion control, and fluid disposal services, the alliance marks a clear industry shift: data center competitiveness is moving from one-off CapEx hardware sales to continuous lifecycle fluid operations.

施耐德提供冷卻硬體與數位監控軟體，威立雅補上水質監測、腐蝕抑制與廢液處理的環境服務，兩者合體宣告了一件事：未來的資料中心競爭，已經從「一次性硬體買賣」，轉向「全生命週期的流體維運服務（Lifecycle Fluid Management）」。

---

## 4. Three Practical Takeaways for Infrastructure TPMs / 給基礎設施 TPM 的 3 個實戰提醒

To navigate both external resource boundaries and internal fluid complexity, infrastructure delivery teams should push governance upstream:
* Start utility and water gates ahead of hardware procurement by initiating clean energy PPAs, grid interconnection studies, and closed-loop water-conservation designs before rack purchase orders, alongside early civic infrastructure impact reviews.
* Write fluid chemistry into commissioning acceptance criteria so handover goes beyond temperature and flow checks to verify chemical loop flushing, conductivity/pH/inhibitor baselines, and automated leak-isolation valve triggers.
* Build cross-domain SLA governance across IT, MEP, utilities, and environmental engineering so equipment vendors and water-treatment specialists operate under unified SLAs from day one.

面對這場橫跨「外部水電紅線」與「內部流體工程」的雙重考驗，大型基礎設施專案交付團隊（TPM）需要把治理邊界再往前推一步：
* 前期選址與架構（Upstream）比採購更關鍵：在東南亞新興樞紐建置算力，綠電購電協議（PPA）、電網併網評估與閉環節水設計，必須比機櫃採購更早啟動；同時需將社區基礎設施承載力納入早期風險清單。
* 驗收標準（Acceptance Criteria）必須納入「水化學基線」：液冷系統的調試（Commissioning）不能只測出風溫度與流量，必須把管路化學清洗、電導度與 pH 值基準、緩蝕劑濃度，以及漏液感測器連動自動隔離閥測試寫進交付門檻。
* 建立跨界 SLA 治理框架：未來的資料中心營運不再是純 IT 或純傳統機電（MEP）的事，TPM 必須提早把「能源供應商、冷卻設備商、水化學與環保服務商」拉進同一個責任矩陣與維運合約中，確保系統上線後具備長期的化學監測與資源循環韌性。
