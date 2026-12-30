# Executive Summary — Olist After-Sales Operations, SLA & DSAT Decision System

**Audience:** Operation Manager & Operations Supervisors (Sales · After Sales · Care)  
**Scope:** 99,441 real orders (`98,673` reviewed, `96,096` unique customers, 2016–2018) analyzed via Six Sigma DMAIC, `±3σ` SPC, Portuguese VoC taxonomy, and chronological out-of-time ML.

---

## 1. Baseline Performance & Revenue Exposure

Across **R\$ 16.01M** in marketplace GMV, **77.07%** of evaluated orders achieve CSAT (4–5 stars), **14.69%** end in DSAT (1–2 stars), and **1.24%** fail pre-delivery (`canceled` / `unavailable`), placing **R\$ 2,811,093 (17.56% of GMV)** at risk.

- **Delivery SLA Breach:** **8.11%** (81,124 DPMO · **2.90σ**)
- **Customer DSAT:** **14.69%** (146,899 DPMO · **2.55σ**)
- **First-Time-Right (FTR Proxy):** **73.97%** (260,304 DPMO · **2.14σ**)

---

## 2. Primary Root Causes

1. **Dual DSAT Structure:** Late delivery multiplies DSAT risk **5.86×** (**54.05%** vs. **9.22%** on time), yet **56.10% of all DSAT (8,131 orders)** happens on **on-time deliveries** (vs. **28.57%** late and **15.33%** non-delivered).
2. **Exact SLA Cliff (Day +3 → Day +4):** DSAT sits at **19.12%** during Days 1–3 late, then drops off a cliff (**+42.13 pp**) to **61.25%** at Days 4–7 late and **78.15%–78.79%** beyond Day +7.
3. **Premature Survey Triggers:** **4,967 orders (4.99%)** received review surveys *before* actual parcel delivery and suffered **72.72% DSAT**.
4. **Multi-Seller Split Orders:** Multi-seller orders (`n = 1,261`) record **47.18% DSAT** despite only **1.35%** SLA breach; multi-item orders (`n = 9,528`) hit **26.74% DSAT** vs. **11.27%** single-item.
5. **Process Decay Over Case-Mix:** Monthly `±3σ` SPC p-charts flagged four crisis months (`2017-11` 18.77%, `2017-12` 16.39%, `2018-02` 20.89%, `2018-03` 22.80%). Kitagawa decomposition confirmed **100%+** of each spike was genuine within-segment process degradation (**Rate Effect**), not state or category mix shift.
6. **Portuguese VoC Ownership Split:** Across **10,944** written DSAT orders, **After Sales** owns **53.16%** (Delivery Delay 45.84% + Refund/Support 7.32%; R\$ 1.18M), **Care** owns **17.32%** (Wrong/Missing 11.66% + Defective/Damaged 5.66%; rising to **26.64%** inside Hidden On-Time DSAT), and **Sales** owns **6.97%** (Quality/Listing Mismatch; **9.99%** inside Hidden On-Time DSAT).

---

## 3. Triage Model Gate & Fair Governance

- **Pre-Delivery (`S1`):** Out-of-time Holdout ROC-AUC **0.6531** → **NO-GO** for black-box automation; use transparent rules on seller shipping-limit breaches and multi-seller splits.
- **Delivery-Moment Recovery (`S2`):** Out-of-time Holdout ROC-AUC **0.7219** (Isotonic Calibrated HGB), PR-AUC **0.3305** (**3.41×** base rate), Brier Skill **+14.17%** → **GO for 50/50 A/B Pilot**.
- **Audit Lift:** Targeting the **Top 10%** riskiest deliveries captures **36.60% of DSAT** (**3.66× Lift**) and **46.69% of GMV at Risk** (Top 20%: **49.22% DSAT** and **60.25% GMV at Risk**).
- **Fair Delta & Personas:** Out-of-fold case-mix adjustment across 619 active sellers flags 100 chronic execution gaps (worst Fair Delta **-36.49 pp**), while K-Means (`k = 2`, Silhouette `0.2675`) isolates **161 high-risk sellers** generating **21.03% DSAT** and **R\$ 724K GMV at Risk**.

---

## 4. Projected 60-Day Base-Case Impact & Weekly Controls

- **Projected Lift:** DSAT drops **-3.52 pp** (**14.69% → 11.17%**); CSAT improves from **77.07% → 79.71%**.
- **GMV Protected:** **R\$ 413K/yr** at 1× Olist sample scale (**R\$ 4.13M/yr** at 10× enterprise scale).
- **Weekly RAG Red Thresholds (`+3σ` / `-3σ`):** Overall DSAT **> 18.02%**, SLA Breach **> 10.71%**, Seller Limit Breach **> 11.77%**, Hidden On-Time DSAT **> 12.04%**, Canceled/Unavailable **> 2.28%**, and FTR Proxy **< 69.84%**.
