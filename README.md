# 🚦 MoRTH Road Accident Analytics & AI Risk Prediction

> [!NOTE]
> A research-grade analytics platform for Indian road accident records using MoRTH taxonomies: data hygiene, exploratory charts, statistical associations, a Random-Forest risk predictor and downloadable reports.

## 🚀 Live application

**https://morth-accident-analytics.onrender.com**

> [!TIP]
> Free-tier Render services sleep after inactivity; the first request may take ~30 seconds to wake the server.

## ✨ Capabilities

| Module | What it does |
|---|---|
| Non-destructive intake | Upload CSV/XLSX; raw files stay byte-for-byte unchanged |
| Schema auto-detection | Maps diverse police/FIR headers to canonical MoRTH fields |
| EDA dashboard | Chart.js views for state, year, weather, road, vehicle, day/night |
| Statistics | Pearson / Cramer's matrices, OLS slopes, YoY analysis |
| ML risk predictor | Random Forest with metrics, feature importance, what-if simulator |
| Reports | Downloadable PDF and printable HTML research reports |
| Honesty checks | Observed facts and probabilistic predictions are clearly separated |

## 🧱 Structure

- `app/` — Flask server, agents, analytics, reports, live routes and UI
- `01_RAW_DATA/`, `02_VERIFIED_DATA/` — provenance-tracked source material
- `phase*.py`, `probe*.py` — reproducible research pipeline stages
- `tests/` — automated QA suite (23 checks)

## ▶️ Run locally

```powershell
python -m pip install -r requirements.txt
python run.py
```

## 📄 Research

See `LIVE_DEPLOYMENT_VERIFICATION.md`, `ML_METHODOLOGY.md` and `FINAL_BTECH_RESEARCH_REPORT.md` in this repository.

---

Built by [MALIK1525](https://github.com/MALIK1525).
