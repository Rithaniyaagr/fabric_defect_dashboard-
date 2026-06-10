 🧵 Fabric Defect Detection — Power BI Dashboard

A fully interactive Power BI-style dashboard built from YOLOv8 fabric defect detection model results.

 📊 Dashboard Features

- ✅ Bar Charts — Precision, Recall, F1-Score by Defect Type
- ✅ Line Trend — mAP50 vs mAP50-95 vs Accuracy
- ✅ Heatmap Table — Color-coded metric cells
- ✅ Donut Chart — Defect distribution by Severity
- ✅ Slicers — Filter by Zone, Line, Severity, Defect
- ✅ Conditional Formatting — Threshold alerts (🟢 ≥70% / 🟡 65–69% / 🔴 <65%)
- ✅ KPI Cards — Live average metrics

---

📁 Files

| File | Description |
|------|-------------|
| `fabric_defect_dashboard.html` | Full interactive dashboard |
| `fabric_defects_powerbi.csv` | Clean dataset for Power BI import |
| `fabric_defect_output.jpg` | Sample defect detection image |

---

🚀 How to Use

Option 1 — View in Browser
- Open `fabric_defect_dashboard.html` directly in Chrome
- Press `F11` for fullscreen presentation mode

Option 2 — Embed in Power BI
1. This dashboard is hosted via **GitHub Pages**
2. Open **Power BI Desktop**
3. Click **Insert → Web content**
4. Paste the GitHub Pages URL below:
```
https://yourusername.github.io/your-repo-name/fabric_defect_dashboard.html
```
5. Resize the web content visual to fill the canvas
6. Done ✅

Option 3 — Import CSV into Power BI
1. Open Power BI Desktop
2. Click **Get Data → Text/CSV**
3. Select `fabric_defects_powerbi.csv`
4. Build your own visuals using the clean dataset

---

 📌 Dataset

| Column | Description |
|--------|-------------|
| Defect | Type of fabric defect detected |
| Precision | Model precision score (%) |
| Recall | Model recall score (%) |
| F1_Score | Harmonic mean of Precision & Recall |
| mAP50 | Mean Average Precision at IoU 50% |
| mAP50_95 | Mean Average Precision at IoU 50–95% |
| Accuracy | Overall detection accuracy (%) |
| Zone | Production zone (Zone-A / B / C) |
| ProductionLine | Line number (Line-1 / 2 / 3) |
| Severity | Defect severity (High / Medium / Low) |

---
 🎯 Defects Detected

- loose-thread
- Fly yarn
- hole
- Open-seam
- spot

---

⚠️ Threshold Alerts

| Metric | Target | Current Status |
|--------|--------|----------------|
| Precision | ≥ 70% | 🟡 68.42% — Below target |
| Recall | ≥ 65% | 🔴 64.75% — Alert |
| F1-Score | ≥ 65% | 🟡 66.53% — Moderate |
| mAP50 | ≥ 70% | 🟢 71.88% — On target |
| Accuracy | ≥ 70% | 🟡 69.14% — Below target |

---
 🛠️ Built With

- YOLOv8 — Object Detection Model
- HTML / CSS / JavaScript — Dashboard UI
- Chart.js — Interactive Charts
- Power BI — Enterprise Dashboard Integration

---

📅 Date

June 10, 2026

---

> 💡 **Tip:** Replace `yourusername` and `your-repo-name` in the Power BI URL with your actual GitHub username and repository name.
