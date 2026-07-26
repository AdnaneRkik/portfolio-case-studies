# Shopify to Supplier Order Pipeline

**Web Apps & AI Systems** · n8n Workflow Architect

> Orders in, print-supplier jobs out, tracking back to customers, automatically.

**Outcomes:** 5-workflow pipeline · 37 carriers, 327 tests, 100% pass · Full order-to-tracking lifecycle automated

An art ecommerce store was forwarding every order to three print-on-demand suppliers by hand and copying tracking numbers back to customers one at a time. I built a five-workflow n8n system that captures orders through Shopify webhooks into Airtable, parses each supplier's confirmation email for production status and tracking, and syncs tracking back to the customer automatically, including a print API integration with multi-panel artwork lookup and duplicate prevention.

Carrier data arrived inconsistently across suppliers, so I built a three-layer carrier normalization covering 37 carriers, tested against 327 cases at a 100 percent pass rate. Status updates post to the team as interactive Google Chat cards.

**Stack:** `n8n` · `Airtable` · `Shopify API` · `Google Chat` · `Print-on-demand API`

## Screens

<img src="screens/01-shot.png" width="49%" alt="Shopify to Supplier Order Pipeline screen 1" />

---

Interactive case study: https://adnaneautomations.com/#project=shopify-supplier-pipeline

Part of [adnaneautomations.com](https://adnaneautomations.com). Client names and data are anonymized or fabricated for confidentiality. Architecture and results are real.
