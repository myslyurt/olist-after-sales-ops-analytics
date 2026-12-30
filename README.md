<div align="center">

<img src="reports/figures/hero_banner.png" alt="Olist After-Sales Operations DMAIC Hero Banner" width="100%" />

<br />

[![Language: English](https://img.shields.io/badge/LANGUAGE-ENGLISH-0A1628?style=for-the-badge)](README.md)
[![Dil: Türkçe](https://img.shields.io/badge/D%C4%B0L-T%C3%9CRK%C3%87E-008080?style=for-the-badge)](README.tr.md)

[![Open DMAIC Notebook](https://img.shields.io/badge/NOTEBOOK-OPEN%20SELF--CONTAINED%20DMAIC-D97706?style=for-the-badge&logo=jupyter&logoColor=white)](notebooks/olist_after_sales_dmaic.ipynb)
[![Executive Brief](https://img.shields.io/badge/EXECUTIVE%20BRIEF-READ%20SUMMARY-1B365D?style=for-the-badge)](reports/executive/executive_summary.md)

<h1>After-Sales Operations, SLA &amp; DSAT Decision System</h1>

<h3>Moving Beyond Surface Averages: Six Sigma DMAIC, &plusmn;3&sigma; SPC, Portuguese VoC Analytics, Leak-Free Machine Learning, Fair Delta Scorecards &amp; a 30-60-90 Day Execution Roadmap</h3>

<p>
  <img src="https://img.shields.io/badge/Python-3.9+-3776AB?style=flat&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/ML%20Stack-LightGBM%20%2B%20SHAP%20%2B%20Sklearn-0F766E?style=flat" alt="ML Stack" />
  <img src="https://img.shields.io/badge/Six%20Sigma-DMAIC%202.55%CF%83%20%E2%86%92%203.0%CF%83%2B-1E8449?style=flat" alt="Six Sigma DMAIC" />
  <img src="https://img.shields.io/badge/ML%20Audit%20Lift-3.66x%20(Top%2010%25%20%3D%2046.7%25%20GMV%20Risk)-6D28D9?style=flat" alt="ML Audit Lift" />
</p>
<p>
  <img src="https://img.shields.io/badge/Dataset-Olist%2099.4K%20Real%20Orders-1B365D?style=flat" alt="Olist Dataset" />
  <img src="https://img.shields.io/badge/SPC-Kitagawa%20Rate%20vs.%20Mix-C0392B?style=flat" alt="SPC Kitagawa" />
  <img src="https://img.shields.io/badge/VoC%20NLP-10.9K%20Portuguese%20DSAT%20Reviews-B45309?style=flat" alt="Portuguese VoC" />
  <img src="https://img.shields.io/badge/Deliverables-11%20Charts%20%2B%204%20Audit%20CSVs-334155?style=flat" alt="Deliverables" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0EA5E9?style=flat" alt="MIT License" /></a>
</p>

</div>

---

## Project Overview

This portfolio case study builds an end-to-end **Six Sigma DMAIC** and **Explainable Machine Learning** decision system on **99,441 real e-commerce orders** from the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (2016–2018, 9 relational tables).

Even after customers choose the platform and complete checkout, **14.69%** of evaluated orders end in **DSAT (1–2 stars)** and **1.24%** fail before delivery (`canceled` / `unavailable`), placing **R\$ 2.81M (17.56% of total GMV)** at risk. The entire analysis runs inside a single self-contained Jupyter Notebook ([`notebooks/olist_after_sales_dmaic.ipynb`](notebooks/olist_after_sales_dmaic.ipynb)) and translates raw multi-table transaction data into concrete Monday-morning actions for **1 Operation Manager and 3 Supervisors (Sales, After Sales, Care; 20 agents each)**.

---

## What We Measured & What We Achieved

| Focus Area | What We Measured (Verified Real Olist Baseline) | What We Built & Achieved (Decision System Output) |
| :--- | :--- | :--- |
| **Customer Experience & Revenue** | **77.07% CSAT** · **14.69% DSAT** · **73.97% FTR Proxy** · **R\$ 2,811,093 (17.56%) GMV at Risk** across R\$ 16.01M total GMV | Decomposed total DSAT into **56.10% Hidden On-Time DSAT** (`8,131` orders), **28.57% Late Delivery**, and **15.33% Non-Delivered** — aligning all 3 Supervisors around distinct ownership pools |
| **Fulfillment & SLA Capability** | **91.89% OTD** (**8.11%** SLA breach, **2.90σ**) · **9.04%** seller handoff breach · **2.55σ** DSAT capability (`146,899 DPMO`) | Pinpointed the exact **Day +3 → Day +4 SLA Cliff** (+42.13 pp DSAT collapse: `19.12% → 61.25%`) and caught **4,967 premature review surveys** driving **72.72% DSAT** |
| **Process Stability (SPC)** | Four `+3σ` crisis months (`2017-11` 18.77%, `2017-12` 16.39%, `2018-02` 20.89%, `2018-03` 22.80%) | Proved via **Kitagawa decomposition** that **100%+** of every spike was genuine within-segment **process degradation (Rate Effect)** rather than geography or category mix shift |
| **Portuguese VoC & Hidden Friction** | **10,944** written DSAT orders (R\$ 2.16M GMV at Risk); **6,426** written complaints on *on-time* deliveries | Built an auditable Portuguese theme taxonomy attributing **53.16%** to *After Sales*, **17.32%** to *Care* (surging to **26.64%** inside Hidden On-Time DSAT), and **6.97%** to *Sales* |
| **Predictive Triage & Governance** | Strict chronological 80/20 out-of-time split (`76,665` train / `19,167` holdout) with zero target leakage | Honest **Go / No-Go Gate**: **NO-GO** on pre-delivery black-box (`0.6531 AUC` → use transparent rules); **GO** on delivery-moment recovery (`0.7219 AUC`, **3.66× Lift@10%**, capturing **36.60% DSAT** & **46.69% GMV at Risk**) |
| **Fair Partner Governance & ROI** | **619 active sellers** (>=30 evaluated orders) across varying distances, weights, and categories | Created case-mix adjusted **Fair Delta** scorecards (`-36.49 pp` worst gap vs. `+12.45 pp` benchmark) + K-Means personas (`161` chronic breachers) + **60-day Base Case: -3.52 pp DSAT (`14.69% → 11.17%`), R\$ 413K/yr GMV protected** (`R$ 4.13M/yr` at 10× enterprise scale) |

---

## End-to-End DMAIC Decision Architecture

```mermaid
flowchart LR
    A["9 Raw Olist Tables\n(99,441 Orders · 2016-2018)"] --> B["Define\nOrder-Grain Merge\nZero Row Inflation"]
    B --> C["Measure\nZero-Mutation Audit\n3-Layer KPIs & Effect Sizes"]
    C --> D["Analyze\nSLA Cliff · ±3σ SPC\nKitagawa · Portuguese VoC"]
    D --> E["Improve\nLeak-Free ML (S0→S1→S2)\nSHAP · Depth-3 Rules · Fair Delta"]
    E --> F["Control\nK-Means Personas · What-If ROI\nWeekly ±2σ/±3σ RAG Plan"]
    F --> G["Actionable Outputs\n4 Priority Audit CSVs\n30-60-90 Day Playbook"]
```

---

## Executive Q&A: Questions Leadership Asked & Evidence-Backed Answers

**Q1. If 91.89% of delivered orders arrive on time, why is DSAT still 14.69% (R\$ 2.81M GMV at Risk)?**  
> **Because DSAT is two-headed.** Late delivery multiplies DSAT risk **5.86×** (**54.05%** vs. **9.22%** on time), and non-delivered orders reach **78.2%** DSAT. Yet because on-time volume is so large, **56.10% of all DSAT (8,131 orders; 66.25% of delivered DSAT)** happens on **on-time deliveries**. Fixing carriers alone leaves over half of customer dissatisfaction untouched.

**Q2. At what exact point does a late delivery become unrecoverable?**  
> **Between Day +3 and Day +4 past the promised date.** Orders arriving 1–3 days late record **19.12% DSAT** (66.27% CSAT)—proactive recovery still works. Between Days 4 and 7 late, DSAT surges **+42.13 pp** to **61.25%** (CSAT collapses to 27.92%) and plateaus at **78.15%–78.79%** beyond Day +7.

**Q3. Were the Nov 2017 (Black Friday) and Feb–Mar 2018 DSAT surges just a product or state mix shift?**  
> **No — 100% genuine process breakdown.** Symmetric Kitagawa decomposition across both `customer_state` and `primary_category_en` proves that **100%+ of the spike** in every `+3σ` month (`2017-11` through `2018-03`) came from within-segment **Rate Effect** (e.g., `2018-03`: **+8.30 pp Rate** vs. **-0.34 pp Mix** across states).

**Q4. Why do on-time orders still trigger 1-star reviews—and which team owns them?**  
> Three concrete mechanisms emerged directly from the data:
> 1. **Multi-Seller Split Shipments (`n = 1,261`):** DSAT explodes to **47.18%** despite only **1.35%** recorded SLA breach because customers receive Parcel 1 of N and think items are missing (`order_item_count` is the **#2 global SHAP driver**).
> 2. **Premature Review Surveys (`n = 4,967`):** Nearly 5% of buyers received review emails *before* actual delivery, producing **72.72% DSAT**.
> 3. **Product & Picking Defects (Portuguese VoC):** Inside written Hidden On-Time DSAT (`n = 6,426`), **Care**'s ownership rises to **26.64%** (`Wrong/Missing` 17.57% + `Defective/Damaged` 9.07%, **R\$ 361.9K** GMV at Risk), led by bulky categories like `office_furniture` (**18.60% hidden DSAT**) and `bed_bath_table` (**998 hidden DSAT orders**).

**Q5. Can Machine Learning reliably guide proactive outreach—or should we use rules?**  
> **Use transparent rules before dispatch, and calibrated ML at delivery.** On strict out-of-time holdout (`n = 19,167`), pre-delivery ML (`S1`) reaches **0.6531 AUC** (**NO-GO** for standalone automation—use clear rules on seller handoff breaches and multi-seller splits). Delivery-moment ML (`S2`, strictly before review creation) reaches **0.7219 AUC**, **0.3305 PR-AUC** (3.41× base rate), and **+14.17% Brier Skill** (**GO**): contacting just the **Top 10%** riskiest deliveries captures **36.60% of DSAT (3.66× Lift)** and **46.69% of GMV at Risk**.

**Q6. How do we hold sellers accountable without penalizing bulky items or remote routes?**  
> **Case-mix adjusted Fair Delta (`Expected DSAT − Actual DSAT`).** Using out-of-fold calibrated expectations based on distance, state, weight, volume, and category (excluding seller history), we audited **619 active sellers**: **100** show genuine execution failure (worst seller: **59.81% actual vs. 23.32% expected**, Fair Delta **-36.49 pp**), while **220** outperform expectations—including benchmark partners delivering **0.00% DSAT** across ~700 km lanes.

---

## Visual Findings Walkthrough (Real 300 DPI Outputs)

### 1. Baseline Health & The Two-Headed DSAT Paradox
![KPI Baseline and Two-Headed DSAT Paradox](reports/figures/fig02_kpi_baseline_and_paradox.png)
*Left: Baseline Layer-1 & Layer-2 scorecard (`91.9% OTD`, `77.1% CSAT`, `74.0% FTR Proxy`, `17.6% GMV at Risk`, `14.7% DSAT`). Right: Why both After Sales (`54.1%` late DSAT rate) and Care (`56.1%` hidden on-time DSAT volume share) are essential.*

### 2. The Exact SLA Cliff & Six Sigma Process Capability
![SLA Cliff and Six Sigma Capability](reports/figures/fig05_sla_cliff_and_capability.png)
*Left: Customer sentiment holds through Days 1–3 late (`19.1% DSAT`) before collapsing `+42.1 pp` at Days 4–7 (`61.3% DSAT`). Right: Baseline DPMO and short-term Sigma across SLA (`2.90σ`), DSAT (`2.55σ`), and FTR failure (`2.14σ`).*

### 3. Six Sigma `±3σ` SPC `p-Chart` & Kitagawa Special-Cause Decomposition
![SPC p-Chart and Kitagawa Decomposition](reports/figures/fig06_spc_pchart_and_kitagawa.png)
*Left: Four `+3σ` upper special-cause regimes (`2017-11` to `2018-03`) followed by a sustained improvement regime (`2018-04` to `2018-08`). Right: Kitagawa proof that 100%+ of every crisis spike was within-segment Rate degradation.*

### 4. Explainable ML: Global SHAP Drivers & Supervisor Field Playbook Tree
![SHAP and Operations Decision Tree](reports/figures/fig09_shap_and_operations_tree.png)
*Left: Top-12 global SHAP impacts on delivery-moment DSAT led by `delivery_delay_days` (`0.183`), `order_item_count` (`0.181`), `total_lead_days` (`0.177`), and `seller_hist_dsat_rate` (`0.172`). Right: Transparent `max_depth=3` decision tree for floor triage.*

### 5. Case-Mix Adjusted Fair Delta Scorecard & Proactive Audit Lift
![Fair Delta Scorecard and Audit Lift](reports/figures/fig10_fair_delta_and_audit_lift.png)
*Left: 619 active sellers plotted by case-mix expected DSAT vs. actual DSAT (`100` Critical Audit, `299` In-Line, `220` Outperformers). Right: Intervening on the Top 10% riskiest deliveries captures `36.6%` of DSAT (`3.66× Lift`) and `46.7%` of GMV at Risk.*

### 6. Unsupervised Seller Personas & Counterfactual What-If Impact Bridge
![Seller Personas and What-If Bridge](reports/figures/fig11_personas_and_whatif_bridge.png)
*Left: K-Means (`k=2`, Silhouette `0.268`) isolating `161` chronic dispatch/SLA breachers (`21.0% DSAT`, `R$ 724K` GMV at Risk) from `458` reliable partners (`9.5% DSAT`). Right: Counterfactual DSAT and annualized GMV protection across 30/60/90-day scenarios.*

---

## Conclusion & Monday Morning Execution Summary

This analysis demonstrates that **e-commerce DSAT is rarely a single-team problem**. Relying solely on marketplace averages masks three high-leverage realities: a sharp **Day +3 → Day +4 delivery cliff**, a massive **56.1% hidden on-time DSAT pool** driven by multi-seller split parcels and bulky-item defects, and **4,967 self-inflicted premature survey triggers**.

Executing the prioritized **30–60–90 Day Plan**—fixing survey trigger timing on Day 1, piloting the calibrated `S2` Top-10% recovery queue in a 50/50 A/B test, sending split-shipment SMS alerts, auditing the bottom negative Fair-Delta sellers, and governing weekly `±2σ`/`±3σ` RAG limits—projects a **-3.52 pp DSAT reduction (`14.69% → 11.17%`)**, lifts **CSAT to `79.71%`**, and protects **R\$ 413K/year** in GMV at raw Olist sample scale (**R\$ 4.13M/year** at 10× enterprise volume).

---

## Project Structure & Deliverables

```text
olist-after-sales-ops-analytics/
├── README.md                                 # English showcase (this file)
├── README.tr.md                              # Turkish showcase (Türkçe vitrin)
├── LICENSE                                   # MIT License
├── requirements.txt                          # Pinned Python dependencies
├── .gitignore
├── data/
│   ├── raw/                                  # 9 read-only Olist CSV files (Kaggle)
│   └── processed/                            # df_clean.parquet, df_feat.parquet
├── notebooks/
│   └── olist_after_sales_dmaic.ipynb         # 57-cell self-contained DMAIC notebook (0 errors)
└── reports/
    ├── figures/                              # hero_banner.png + 11 multi-panel 300 DPI charts
    ├── tables/                               # 4 actionable audit CSVs
    └── executive/
        └── executive_summary.md              # Concise boardroom brief
```

### Actionable Audit CSVs (`reports/tables/`)
- [`priority_sellers_fair_scorecard.csv`](reports/tables/priority_sellers_fair_scorecard.csv) — Case-mix adjusted Fair Delta scorecard for 619 active sellers (>=30 orders).
- [`high_dsat_categories_audit.csv`](reports/tables/high_dsat_categories_audit.csv) — Category DSAT Pareto with 95% Wilson CIs and GMV at Risk.
- [`ontime_hidden_dsat_care_themes.csv`](reports/tables/ontime_hidden_dsat_care_themes.csv) — Portuguese VoC theme breakdown for on-time delivered DSAT orders.
- [`ml_proactive_recovery_queue.csv`](reports/tables/ml_proactive_recovery_queue.csv) — Top-500 prioritized holdout orders ranked by calibrated `S2` DSAT risk.

---

## How to Reproduce

```bash
# 1. Clone the repository and set up the Python environment
git clone https://github.com/myslyurt/olist-after-sales-ops-analytics.git
cd olist-after-sales-ops-analytics
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 2. Download the Olist dataset into data/raw/
curl -fL -o data/raw/brazilian-ecommerce.zip \
  https://www.kaggle.com/api/v1/datasets/download/olistbr/brazilian-ecommerce
unzip -o data/raw/brazilian-ecommerce.zip -d data/raw/

# 3. Execute the self-contained notebook end-to-end (Restart & Run All)
jupyter nbconvert --to notebook --execute --inplace notebooks/olist_after_sales_dmaic.ipynb
```

---

## Methodological Notes & Limitations

- **No Telephony Logs:** True voice/chat AHT, ACW, ASA, transfer rate, and telephony FCR are absent from Olist and intentionally omitted.
- **Parameterized Staffing Simulation:** The 1 Operation Manager + 3 Supervisors × 20 Agents (60-agent) capacity/cost layer is a transparent simulation over real Olist order volumes, reporting both `1×` Olist sample scale and `10×` enterprise scale.
- **Auditable Portuguese VoC Rules:** Uses explicit Portuguese keyword/regex patterns verified against unmodified raw comments; **22.55%** of written DSAT comments remain honestly labeled as `General / Unclassified`.

---

## License

This project's code, notebook, and analysis are released under the [MIT License](LICENSE). The underlying Olist Brazilian E-Commerce dataset is provided by Olist via Kaggle under its original [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) license.
