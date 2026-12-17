# AZ-900 Domain 1 Practice Assessment — Error Log

**Assessment Date:** December 14, 2026  
**Domain 1 Score (Describe Cloud Concepts):** 13 / 14 (92.9% — Target >= 85% Met)  
**Overall Practice Assessment Score:** 35 / 50 (70.0% across Domains 1–3)  

---

## Missed & Cost-Management Remediation Log

### 1. Question 14 — Virtual Networks Service Classification
* **Exam Objective:** 1.3 — Describe cloud service types
* **Question Prompt:** Which type of cloud service are virtual networks?
* **My Answer:** Platform as a Service (PaaS)
* **Correct Answer:** Infrastructure as a Service (IaaS)
* **Why It Tricked Me:** Because Azure manages the physical routers and software-defined networking fabric behind the scenes, it felt like a managed platform rather than raw server hardware.
* **Corrective Rule:** Core compute, storage, and networking primitives—specifically **Azure Virtual Machines**, **Azure Virtual Networks (VNets)**, and **Azure Storage**—belong to **IaaS** because the customer defines CIDR address spaces, subnets, route tables, and Network Security Groups (NSGs).

---

### 2. Question 36 — Pre-Deployment Calculators vs. Post-Deployment Cost Management
* **Exam Objective:** 3.1 — Describe cost management in Azure
* **Question Prompt:** Which two features are available by using Azure Cost Management + Billing?
* **My Answer:** Estimate the total cost of ownership before resources are deployed *(incorrect)* + Generate historical reports and forecast future usage *(correct)*
* **Correct Answer:** Create and manage budgets + Generate historical reports and forecast future usage
* **Why It Tricked Me:** I grouped all Azure financial tools together instead of separating pre-deployment estimation from post-deployment billing governance.
* **Corrective Rule:** **Azure Cost Management + Billing** operates **after** deployment to monitor live spend, generate historical cost reports, forecast future usage, and enforce budget alerts. Estimating costs **before** deployment is handled by the **Azure Pricing Calculator** and **Total Cost of Ownership (TCO) Calculator**.

---

### 3. Question 38 — Cost Reduction for Steady-State Production VMs
* **Exam Objective:** 3.1 — Describe cost management in Azure
* **Question Prompt:** Your organization plans to deploy several production virtual machines that will have consistent resource usage throughout the year. What can you use to minimize the costs of the virtual machines without reducing the functionality of the virtual machines?
* **My Answer:** Spending limits
* **Correct Answer:** Azure Reservations
* **Why It Tricked Me:** I confused setting a cap on spending with getting a lower rate on predictable 24/7 compute.
* **Corrective Rule:** **Spending limits** are a hard $0-overage circuit breaker on Azure Free/sponsored subscriptions that **suspend the subscription and shut down VMs** when credits run out. **Azure Reservations** commit to 1-year or 3-year capacity for steady-state workloads, reducing compute costs by up to 72% with zero loss of VM functionality.