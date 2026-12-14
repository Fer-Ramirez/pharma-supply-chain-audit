# 💊 Pharma Supply Chain Strategic Audit: Clinical Switch-Risk & Freight ROI

### *Quantifying regional hub bottlenecks, second-line therapy switch exposure, and freight consolidation ROI across $303.9M in at-risk global health shipments*

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Engineering-150458?logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Risk%20Scoring-orange?logo=scikitlearn&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-SCQA%20Dashboard%20(In%20Build)-E97627?logo=tableau&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 🎯 Business Problem

In global antiretroviral (ARV) and HIV diagnostic (HRDT) supply chains, delivery delays represent more than an operational variance — they create a direct clinical-commercial hazard. Auditing `10,324` USAID SCMS shipment records (`2006–2015`) across `43` countries and `73` vendors raised four critical questions:

- How much product value is exposed to severe delivery and freight-efficiency risk?
- Which distribution channels, countries, and vendor corridors concentrate the highest operational risk?
- What incremental second-line therapy liability is associated with first-line ARV shipments delayed `> 10` days?
- Where can supply chain teams intervene first to capture measurable clinical and freight ROI?

---

## 💡 Key Findings

| Area | Finding |
|---|---|
| **Total Risk Exposure** | `604` shipments (`9.9%` of validated deliveries) fall into `Critical` or `High` composite risk tiers (`risk_score >= 0.10`), concentrating **`$303.9M`** in product value |
| **Channel Concentration (`From RDC`)** | Regional distribution centers (`SCMS from RDC`) concentrate **`$255.2M` (`84.0%`)** of total value at risk across `444` critical/high shipments — pointing to a systemic regional hub bottleneck rather than an isolated manufacturer defect |
| **Geographic & Corridor Drivers** | Nigeria (`$80.7M`), Zambia (`$61.0M`), and Mozambique (`$51.4M`) account for **`$193.1M` (`63.5%`)** of total risk via `From RDC` overland corridors (`Truck` delays averaging `20.48` days in Mozambique and `18.32` days in Zambia), while South Africa exhibits the sharpest chronic delay severity (`15.28%` critical) on `Direct Drop` commercial routes (`Aurobindo`: `36.4` avg days late; `CIPLA`: `33.2` days) |
| **Clinical Switch-Risk Liability** | `88.9%` (`$77.36M`, `348` shipments) of volume delayed `> 10` days consists of first-line ARVs (`$61.64M` `From RDC`; `$15.72M` `Direct Drop`), generating an estimated **`$7.73M`** in incremental second-line therapy liability under a `5%` patient switch rate and `3.0x` cost multiplier (`$3.48M–$16.25M` sensitivity range) |
| **Combined SLA & Freight ROI** | A `3`-day delay reduction rescues `56` shipments (`$16.29M`) from crossing the `10`-day threshold (`$1.63M` avoided second-line costs), while consolidating `25%` of reactive air freight (`freight ratio > 20%`) within a `$8.60M` inefficient `From RDC` pool recovers **`$2.15M`** — yielding **`$3.78M`** in combined historical savings |

---

## 🧠 Analytical Approach

1. **Data Engineering & Quality Audit (Python + Pandas)** — Audited `10,324` raw records across `33` columns; standardized delivery dates and numeric types (`0` negative values); classified `4,126` records (`39.97%`) lacking direct numeric freight charges (external billing, embedded product pricing, or ASN/DN cross-references) using explicit traceability flags (`freight_cost_status`).
2. **Feature Engineering & Analytical Dataset (`df_model`)** — Filtered to shipments with valid numeric freight costs and `line_item_value >= $100` (excluding `72` near-zero records / `1.16%` that distorted ratios) to build **`6,126` validated shipments**; computed `days_late` (mean `-6.02` days due to conservative planning buffers), winsorized at P1/P99 (`-125` to `+56` days), derived non-negative `delay_risk` (mean `2.0` days), and winsorized `freight_cost_ratio_capped` at P99 (`8.0064x`, affecting `62` shipments / `1.0%`).
3. **Composite Risk Scoring (`Python — Scikit-learn`)** — Scaled core risk components to `[0, 1]` via `MinMaxScaler` and computed a weighted strategic risk score (`40%` `delay_risk_norm` + `40%` `value_norm` + `20%` `freight_ratio_norm`), segmenting shipments into `Low` (`< 0.05`: `81.0%`), `Medium` (`0.05–0.10`: `9.1%`), `High` (`0.10–0.20`: `5.7%`), and `Critical` (`>= 0.20`: `4.2%`).
4. **Vendor, Country & Corridor Risk Ranking** — Aggregated risk exposure across channels, countries, and vendor-destination corridors, separating volume-driven regional distribution bottlenecks (`From RDC`) from chronic commercial supplier delays (`Direct Drop` ARVs and `Orgenics → Nigeria` HRDT diagnostics at `32.2` avg days late).
5. **Clinical Switch-Risk & Freight ROI Simulation (`2006–2015` Baseline)** — Isolated `$77.36M` in first-line ARVs delayed `> 10` days (excluding `$9.69M` in HRDT diagnostics) and ran sensitivity matrices across patient switch rates (`3%–7%`), second-line cost multipliers (`2.5x–4.0x`), SLA delay reductions (`2–5` days), and consolidation of reactive air freight (`15%–40%` of the `$8.60M` high-ratio `Air`/`Air Charter` pool in `From RDC`).

---

## 🛠 Tools & Skills

- **Python** — Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn (`MinMaxScaler`)
- **Risk & Financial Modeling** — Composite risk scoring, winsorization, sensitivity analysis, clinical switch-risk & freight ROI simulation
- **Data Visualization (In Build)** — Tableau 3-page SCQA executive dashboard architecture (`Executive Risk Overview` → `Bottleneck & Corridor Diagnostics` → `Clinical Switch-Risk & ROI Simulator`)
- **Domain Expertise** — Pharmaceutical & global health supply chain operations (ARV & HIV diagnostics)

---

## 🎯 Strategic Recommendations

**Pillar 1 — Regional Hub Buffer Optimization (`From RDC` — Immediate)**
Recalibrate safety stock and dispatch lead-time buffers for high-exposure overland corridors serving Mozambique (`20.48` avg days late), Zambia (`18.32` days), and Nigeria (`$193.1M` combined risk exposure) to relieve the `84.0%` concentration of value at risk in `From RDC`.

**Pillar 2 — Reactive Air Freight Consolidation (Short-Term)**
Shift emergency, high-ratio `Air` (`8.95%` aggregate freight rate) and `Air Charter` (`4.72%`) shipments (`freight_cost_ratio_capped > 20%`) toward scheduled consolidated shipments or `Truck` (`3.21%` rate) — capturing an estimated **`$2.15M`** at `25%` consolidation (`$1.29M–$3.44M` range).

**Pillar 3 — Corridor-Specific Vendor SLA Governance (`Direct Drop` — Short-Term)**
Enforce binding delivery SLAs and quarterly vendor scorecards on chronic commercial bottlenecks — specifically `Aurobindo → South Africa` (`36.4` avg days late, `$10.2M` at risk), `CIPLA → South Africa` (`33.2` days, `$4.4M`), and `Orgenics → Nigeria` (`32.2` days, `$4.8M`).

**Pillar 4 — Early-Warning Schedule Deviation Triggers (Medium-Term)**
Deploy automated `5`-day schedule-deviation alerts on priority first-line ARV shipments to trigger proactive expediting before crossing the `10`-day clinical stockout threshold — protecting `$16.29M` in ARV value and avoiding **`$1.63M`** in second-line therapy costs at a `3`-day SLA improvement.

---

## 📁 Project Structure
```text
pharma-supply-chain-audit/
│
├── Notebook/
│   └── pharma_supply_chain_audit.ipynb   # Full 5-phase ETL, risk scoring & simulation notebook
│
├── Data/
│   └── dataset_link.txt                  # SCMS Delivery History source reference (10,324 rows)
│
├── Images/                               # Risk tier, corridor & ROI simulation charts
│
├── Dashboard/
│   └── scqa_dashboard_spec.md            # 3-page Tableau SCQA architecture (In Build)
│
└── README.md
```

---

## ▶️ How to Run

### Local Environment

```bash
git clone [https://github.com/Fer-Ramirez/pharma-supply-chain-audit](https://github.com/Fer-Ramirez/pharma-supply-chain-audit)
cd pharma-supply-chain-audit
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook
```

> **Note:** The notebook loads the SCMS Delivery History CSV from a local directory. Ensure the source file referenced in `Data/dataset_link.txt` is placed in the working directory before executing.

---

## ⚠️ Data Quality & Limitations

- **Missing factory dispatch dates.** The dataset records scheduled and actual delivery dates rather than factory dispatch dates; true transit `lead_time` was intentionally omitted to avoid false precision.
- **Freight billing exclusions.** `4,126` records (`39.97%`) lacking direct numeric freight charges and `72` micro-value shipments (`< $100`) were excluded from `df_model` (`n = 6,126`) and documented via explicit traceability flags.
- **Observational & scenario-based modeling.** Risk scores and clinical switch-risk outputs reflect directional scenario estimates parameterized on historical `2006–2015` volumes rather than causal clinical claims.
- **Tableau dashboard status.** The 3-page SCQA interactive dashboard architecture is fully specified and currently **In Build**.

---

## 🎯 Final Takeaway

Supply chain risk in global health logistics is structurally asymmetric: `9.9%` of shipments account for **`$303.9M`** in product exposure, and delays exceeding `10` days on first-line ARVs compound logistics inefficiencies into downstream second-line treatment costs.

**Pairing targeted `3`-day SLA improvements on priority corridors with a `25%` consolidation of reactive air freight is projected to recover `$3.78M` (`$1.63M` clinical + `$2.15M` logistics) — making the case across risk scoring, corridor diagnostics, and financial simulation.**
