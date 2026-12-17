# Week 01 — Azure Cloud Concepts & FinOps Cost Modeling (`Q1-W01`)

This folder contains the study documentation, error-log analysis, and Azure Pricing Calculator cost optimization deliverables for **Sprint Q1-W01** of my Microsoft Azure Fundamentals (`AZ-900`) and Systems Administration learning roadmap.

---

## Repository Contents

* **`README.md`** — Sprint overview, architecture summary, and FinOps TCO comparison results.
* **`shared-responsibility-matrix.md`** — Reference guide mapping IaaS, PaaS, and SaaS boundaries, deployment models, SLA math, and cloud economics rules.
* **`AZ-900-Domain1-ErrorLog.md`** — Root-cause remediation log from the official Microsoft Learn AZ-900 Practice Assessment (`Domain 1 Score: 13/14 — 92.9%`).
* **`ScenarioA-PAYG.xlsx`** — Baseline Azure Pricing Calculator estimate using standard Pay-As-You-Go compute and licensing.
* **`ScenarioB-RI-AHB.xlsx`** — Optimized Azure Pricing Calculator estimate applying **3-Year Reserved Instances** and **Azure Hybrid Benefit** to steady-state Windows compute.
* **`budget-alert-5usd-redacted.png`** — Verification screenshot of the `$5.00/month` Azure Cost Management budget guardrail (`50% Actual`, `80% Actual`, `100% Forecasted`).

---

## Azure Pricing Calculator TCO Comparison (East US)

**Modeled Workload:**
* **Compute:** 2x Windows `D2s v5` Virtual Machines (`2 vCPUs`, `8 GB RAM`, `730 hours/month`)
* **Database:** Azure SQL Database (`Single Database`, `Serverless`, `Standard-series Gen 5`, `32 GB Storage`, `LRS`)
* **Storage:** Block Blob Storage (`General Purpose v2`, `Hot Tier`, `1,000 GB`, `LRS`)

| Line Item | Scenario A: Pay-As-You-Go | Scenario B: 3-Yr RI + Hybrid Benefit | Monthly Savings |
| :--- | :---: | :---: | :---: |
| **Virtual Machines (`2x D2s v5 Windows`)** | $274.48 / mo | $55.39 / mo | -$219.09 / mo (-79.8%) |
| **Azure SQL Database (Serverless)** | $8.38 / mo | $8.38 / mo | $0.00 / mo (0.0%) |
| **Storage Account (`1,000 GB LRS`)** | $21.84 / mo | $21.84 / mo | $0.00 / mo (0.0%) |
| **Total Monthly Cost** | **$304.70 / mo** | **$85.61 / mo** | **-$219.09 / mo (-71.9%)** |
| **Total Annualized Cost (12 Months)** | **$3,656.40 / yr** | **$1,027.32 / yr** | **-$2,629.08 / yr (-71.9%)** |

### Key FinOps Takeaways
1. **Compute & Licensing Optimization:** Combining a **3-Year Reserved Instance** commitment with **Azure Hybrid Benefit** (reusing existing Windows Server licenses with Software Assurance) cut VM compute expenses by **79.8%** (`$274.48` down to `$55.39/month`).
2. **Pre-Deployment vs. Post-Deployment Tooling:** The **Azure Pricing Calculator** and **TCO Calculator** model spend *before* deployment, whereas **Azure Cost Management + Billing** enforces budgets, forecasts, and cost-allocation tags *after* resources are live.
3. **Guardrails vs. Discounts:** **Azure Reservations** reduce steady-state production costs without affecting VM performance, whereas **Spending Limits** suspend free/sponsored subscriptions once credits are exhausted.
