# Creative Performance Dashboard

**Analytics & BI Dashboards** · Automation & BI Developer

> Which ad creative is actually making money.

**Outcomes:** 17,000+ rows, 376+ campaigns · Twice-daily API sync · Per-strategist row-level security

A media buyer's creative pipeline in Trello and their ad-performance data in RedTrack lived in separate systems, with no way to see combined results across multiple ad accounts. I built an n8n pipeline that pulls both APIs, joins records on a shared Creative ID, and syncs pre-joined data to Google Sheets twice a day. On top of it sits a Looker Studio dashboard with cross-filtering and calculated ROI, CPA, and profit per creative.

Each strategist gets a filtered view of only their own creatives through viewer-email row-level security, so commissions and performance stay private. The pipeline handles more than 17,000 rows across 376 plus campaigns.

**Stack:** `n8n` · `RedTrack` · `Trello` · `Google Sheets` · `Looker Studio`

## Screens

<img src="screens/01-shot.png" width="49%" alt="Creative Performance Dashboard screen 1" />
<img src="screens/02-shot.png" width="49%" alt="Creative Performance Dashboard screen 2" />

---

Interactive case study: https://adnaneautomations.com/#project=creative-performance-dashboard

Part of [adnaneautomations.com](https://adnaneautomations.com). Client names and data are anonymized or fabricated for confidentiality. Architecture and results are real.
