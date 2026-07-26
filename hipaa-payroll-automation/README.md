# HIPAA-Aware Payroll Automation

**Automation & Internal Tools** · Apps Script Developer

> Payroll automation that never touches patient data.

**Outcomes:** 30+ practitioners per cycle · 300+ API calls, no patient data stored · Manual CSV cross-referencing eliminated

A behavioral-health clinic with more than 30 practitioners was cross-referencing CSV exports by hand every billing cycle to calculate clinician pay. I built a HIPAA-aware automation, delivered in three phases from a Python desktop tool to a Google Apps Script web app with a full IntakeQ API integration, which removed the manual exports entirely.

The backend handles rate lookups, CPT validation, reimbursability categorization, and template-based pay summaries. Chunk-based processing works around the six-minute Apps Script execution limit across 100 plus appointments and 300 plus API calls per cycle. It was architected client-blind so no patient data ever enters the system, and shipped with a testing guide and ownership-transfer documentation.

**Stack:** `Google Apps Script` · `IntakeQ API` · `Google Sheets` · `Python`

## Screens

<img src="screens/01-shot.png" width="49%" alt="HIPAA-Aware Payroll Automation screen 1" />

---

Interactive case study: https://adnaneautomations.com/#project=hipaa-payroll-automation

Part of [adnaneautomations.com](https://adnaneautomations.com). Client names and data are anonymized or fabricated for confidentiality. Architecture and results are real.
