# GitHub Upload Guide

Follow these steps to publish this project to GitHub.

---

## Step 1 — Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in
2. Click the **+** icon (top right) → **New repository**
3. Fill in:
   - **Repository name:** `healthcare-revenue-cycle-dashboard`
   - **Description:** `Power BI dashboard tracking healthcare claim denials, appeal outcomes, and revenue recovery`
   - **Visibility:** Public (or Private)
   - ✅ Check **Add a README file** — NO (we already have one)
4. Click **Create repository**

---

## Step 2 — Upload Files via GitHub Website (No Git required)

1. On your new empty repo page, click **uploading an existing file**
2. Drag and drop **all files and folders** from this project:
   - `README.md`
   - `.gitignore`
   - `data/denials.csv`
   - `dashboard/HEALTHCARE_REVENUE_CYCLE_BIG_PROJECT.html`
   - `screenshots/` (add your screenshots here)
3. Add a commit message: `Initial commit: Healthcare Revenue Cycle Dashboard`
4. Click **Commit changes**

---

## Step 3 — Upload via Git (Command Line)

```bash
# Navigate to your project folder
cd healthcare-revenue-cycle-dashboard

# Initialize Git
git init

# Add all files
git add .

# Make the first commit
git commit -m "Initial commit: Healthcare Revenue Cycle Dashboard"

# Connect to your GitHub repo (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/healthcare-revenue-cycle-dashboard.git

# Push to GitHub
git branch -M main
git push -u origin main
```

---

## Step 4 — Add Screenshots

Upload your dashboard screenshots to the `screenshots/` folder on GitHub:
- Drag them into the folder via the GitHub web UI, OR
- Add them locally and `git push`

Screenshots referenced in README:
| File name | What to upload |
|-----------|---------------|
| `dashboard-overview.png` | Full dashboard screenshot (Image 1 or Image 8) |
| `appeal-status-donut.png` | Donut chart close-up (Image 5) |
| `denial-reason-bar.png` | Bar chart close-up (Image 6) |
| `total-denial-kpi.png` | KPI card — DEN00001 (Image 3) |
| `total-denied-amount-kpi.png` | KPI card — 9.65M (Image 4) |

---

## Step 5 — Make it Look Great

After pushing, consider adding:
- **Topics/tags** on GitHub: `power-bi`, `healthcare`, `revenue-cycle`, `data-visualization`, `dashboard`
- **GitHub Pages** (optional): host the HTML report as a live page
  - Go to **Settings → Pages → Source: main branch / dashboard folder**
