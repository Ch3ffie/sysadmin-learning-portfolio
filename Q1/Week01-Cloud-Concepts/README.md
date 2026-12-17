# Week 1: AZ-900 Cloud Concepts & Pricing Calculator Comparison

Notes and lab files from my first week studying for AZ-900 (mostly Domain 1, plus a quick cost-modeling exercise to get comfortable with the Azure Pricing Calculator).

## What's in this folder
- `README.md` - this page
- `ScenarioA-PAYG.xlsx` - baseline pay-as-you-go estimate exported from the calculator
- `ScenarioB-RI-AHB.xlsx` - same workload with a 3-year reservation and Azure Hybrid Benefit on the VMs
- `az_900_domain1_errorlog.md` - questions I missed on the Microsoft Learn practice assessment (12/14/2026)
- `budget-alert-5usd-redacted.png` - redacted screenshot of my $5/mo Azure Cost Management budget alert (set up 12/16/2026)
- `shared_responsibility_matrix.md` - quick reference for who manages what across on-prem, IaaS, PaaS, and SaaS

## Pricing calculator comparison (East US)

I modeled a simple 3-part setup using the public Azure Pricing Calculator on 12/16/2026:
- 2x Windows `D2s v5` VMs (2 vCPUs, 8 GB RAM, 730 hours/mo)
- Azure SQL Database (Single DB, Hyperscale Serverless, Gen 5, 1 billed vCore, 32 GB storage, LRS)
- Block Blob Storage (GPv2, Hot tier, 1,000 GB, LRS)

| Service | Scenario A (PAYG) | Scenario B (3-yr RI + AHB) | Difference |
| --- | --- | --- | --- |
| VMs (2x D2s v5 Windows) | $274.48/mo | $55.39/mo | -$219.09/mo (-79.8%) |
| Azure SQL Database | $8.38/mo | $8.38/mo | $0 |
| Blob Storage (1,000 GB) | $21.84/mo | $21.84/mo | $0 |
| **Monthly total** | **$304.70** | **$85.61** | **-$219.09 (-71.9%)** |
| **Yearly total (12 mo)** | **$3,656.40** | **$1,027.32** | **-$2,629.08 (-71.9%)** |

SQL Serverless and Blob Storage stayed pay-as-you-go in both sheets, so the entire drop came from the Windows VMs.

## Gotchas & things I'd fix next time
- Originally I picked `B2ms` VMs, but the calculator wouldn't let me pick a 1-year or 3-year reserved option on that size. I switched to `D2s v5` and re-exported Scenario A so both spreadsheets actually compare the same VM hardware.
- A couple of calculator defaults stayed in both exports: SQL defaulted to Hyperscale Serverless (1 billed vCore), and the VM line item kept the default `5 GB outbound data transfer from East US to East Asia` plus `0 managed disks`. For a real quote I'd clean up the egress region and add OS disks so the estimate isn't misleading.
- Practice test check (12/14/2026): I got 13/14 on Domain 1 (92.9%) and 35/50 overall across Domains 1 to 3. The stuff that tripped me up is in `az_900_domain1_errorlog.md` (mainly thinking VNets were PaaS instead of IaaS, mixing up pre-deployment calculators with post-deployment Cost Management, and confusing spending limits with reservations).

## What got done
- Created a personal Azure free account and turned on Microsoft Authenticator MFA (two-step verification) on the root account.
- Set up the `monthly-5USD-lab-alert` Cost Management budget ($5/mo, resets monthly, expires 12/31/2027) with email alerts at 50% actual, 80% actual, and 100% forecasted. (Alert only, not a hard spending cap.)

![Redacted Azure $5 monthly budget alert](./budget-alert-5usd-redacted.png)
