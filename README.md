# 🏥 Healthcare Revenue Cycle Dashboard

A **Microsoft Power BI** dashboard that tracks and analyzes healthcare insurance claim denials, appeal outcomes, and revenue recovery — built to give revenue cycle teams clear, actionable visibility into denial trends.

---

## 📊 Dashboard Preview

![Healthcare Revenue Cycle Dashboard](screenshots/dashboard-overview.png)

> **Live data** — Data last updated 8/5/26

---

## 🔍 What This Dashboard Shows

| Visual | Description |
|--------|-------------|
| **Total Denial KPI** | First denial ID (DEN00001) as an anchor reference card |
| **Total Denied Amount** | Sum of all denied amounts — currently **$9.65M** |
| **Appeal Status Donut** | Breakdown of ~6K denials by appeal outcome (Approved / Denied / Pending / Not Filed) |
| **Denial Reason Bar Chart** | Top denial reason codes ranked by frequency (CO18, CO197, CO29, PR96, CO22...) |

### Key Metrics at a Glance
- 🔢 **~6,000** total denial records
- 💰 **$9.65M** total denied amount
- ✅ **72.01%** of appeals were Approved (4.32K)
- ⏳ **8.89%** Pending (0.53K)
- ❌ **9.07%** Denied (0.54K)
- 📋 **10.03%** No appeal filed (0.6K)

---

## 📁 Project Structure

```
healthcare-revenue-cycle-dashboard/
│
├── README.md                              # You are here
├── .gitignore                             # Files to exclude from Git
│
├── data/
│   └── denials.csv                        # Source dataset (~6,000 denial records)
│
├── dashboard/
│   └── HEALTHCARE_REVENUE_CYCLE_BIG_PROJECT.html  # Power BI exported report
│
└── screenshots/
    ├── dashboard-overview.png             # Full dashboard view
    ├── appeal-status-donut.png            # Appeal status donut chart
    ├── denial-reason-bar.png              # Denial reason code bar chart
    ├── total-denial-kpi.png               # Total denial KPI card
    └── total-denied-amount-kpi.png        # Total denied amount KPI card
```

---

## 🗃️ Dataset: `denials.csv`

**~6,000 rows** of synthetic/de-identified healthcare claim denial records.

| Column | Description |
|--------|-------------|
| `claim_id` | Unique identifier for the insurance claim (e.g. CLM000001) |
| `denial_id` | Unique identifier for the denial event (e.g. DEN00001) |
| `denial_reason_code` | Industry-standard denial reason code (CO18, PR96, etc.) |
| `denial_reason_description` | Human-readable explanation of the denial |
| `denied_amount` | Dollar amount denied for that claim |
| `denial_date` | Date the denial was issued |
| `appeal_filed` | Whether an appeal was filed (Yes / No) |
| `appeal_status` | Outcome of the appeal (Approved / Denied / Pending) |
| `appeal_resolution_date` | Date the appeal was resolved |
| `final_outcome` | Final claim outcome (Paid / Unpaid / etc.) |

### Top Denial Reason Codes
| Code | Meaning |
|------|---------|
| **CO18** | Duplicate claim or service |
| **CO197** | Precertification/authorization/notification absent |
| **CO29** | The time limit for filing has expired |
| **PR96** | Non-covered charge(s) |
| **CO22** | This care may be covered by another payer |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Microsoft Power BI** | Dashboard creation and data visualization |
| **Power BI Service** | Publishing and sharing the live report |
| **Power BI Storytelling (PowerPoint Add-in)** | Embedding live Power BI visuals into PowerPoint slides |
| **CSV / Excel** | Source data format |

---

## 🚀 How to Use

### Option 1 — View the Exported Report
Open `dashboard/HEALTHCARE_REVENUE_CYCLE_BIG_PROJECT.html` in a browser to see the exported Power BI report.

### Option 2 — Rebuild in Power BI Desktop
1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. Open Power BI Desktop → **Get Data** → **Text/CSV**
3. Load `data/denials.csv`
4. Recreate the visuals:
   - **Card** — First `denial_id` (min value)
   - **Card** — Sum of `denied_amount`
   - **Donut Chart** — Count of `denial_id` by `appeal_status`
   - **Bar Chart** — Count of `denial_id` by `denial_reason_code` (top 15, descending)
5. Publish to Power BI Service for live sharing

### Option 3 — Power BI Storytelling in PowerPoint
1. Install the **Power BI** add-in from the PowerPoint Insert → Add-ins menu
2. Open your published Power BI report in the add-in
3. Snap live visuals directly onto your slides

---

## 📈 Insights & Findings

1. **CO18 (Duplicate Claims)** is the #1 denial reason — indicating a need for better claim deduplication at submission.
2. **72% appeal approval rate** is strong — suggests denials are often overturned when challenged, pointing to payer errors rather than true claim issues.
3. **~10% of denials have no appeal filed** — represents potential uncollected revenue worth investigating.
4. **CO197 (Missing Authorization)** is the #2 reason — a prior authorization workflow improvement could significantly reduce denials.

---

## 📌 Future Enhancements

- [ ] Add time-series trend chart (denials by month)
- [ ] Add payer-level breakdown
- [ ] Build denial prediction model using denial reason + payer features
- [ ] Add financial recovery rate KPI (recovered $ / total denied $)
- [ ] Connect to live EMR/billing system via API

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

---

## 📄 License

This project uses synthetic/de-identified data for demonstration purposes. Feel free to use and adapt for educational or portfolio use.

---

*Built with ❤️ for Healthcare Revenue Cycle Management*
