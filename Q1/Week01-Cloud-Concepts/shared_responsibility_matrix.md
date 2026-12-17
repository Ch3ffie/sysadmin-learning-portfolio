# Azure Shared Responsibility Matrix & Domain 1 Decision Rules

**Certification Track:** Microsoft Certified: Azure Fundamentals (AZ-900)  
**Domain:** Domain 1 — Describe Cloud Concepts (25–30% of Exam)  
**Author:** Systems Administration Learning Portfolio  

---

## 1. Shared Responsibility Ownership Matrix

Responsibility shifts dynamically between **Microsoft (Cloud Provider)** and the **Customer** depending on the cloud service model selected:

| Responsibility Layer | On-Premises | IaaS (e.g., Azure VMs, VNets) | PaaS (e.g., App Service, Azure SQL DB) | SaaS (e.g., Microsoft 365, Dynamics 365) |
| :--- | :---: | :---: | :---: | :---: |
| **Information and Data** | Customer | Customer | Customer | Customer |
| **Devices (Mobile & PCs)** | Customer | Customer | Customer | Customer |
| **Accounts and Identities** | Customer | Customer | Customer | Customer |
| **Identity and Directory Infrastructure** | Customer | Customer | Shared | Microsoft |
| **Applications** | Customer | Customer | Customer | Microsoft |
| **Network Controls** | Customer | Customer | Shared | Microsoft |
| **Operating System (Patching & Hardening)** | Customer | Customer | Microsoft | Microsoft |
| **Physical Hosts & Hypervisor** | Customer | Microsoft | Microsoft | Microsoft |
| **Physical Network** | Customer | Microsoft | Microsoft | Microsoft |
| **Physical Datacenter** | Customer | Microsoft | Microsoft | Microsoft |

### Core Exam Boundary Rules
1. **Always Customer (All Models):** You **never** outsource ownership of your **data**, **end-user devices**, or **user accounts/identities**—even in SaaS.
2. **Always Microsoft (All Cloud Models):** Microsoft **always** manages physical datacenter security, physical network cabling, physical hosts, and the underlying Hyper-V hypervisor.
3. **The OS Patching Boundary:** In **IaaS**, the customer patches and secures the guest operating system. Moving to **PaaS** or **SaaS** transfers OS patching and runtime maintenance to Microsoft.
4. **Networking Classification Rule:** Core virtualized network primitives—specifically **Azure Virtual Networks (VNets)**, subnets, route tables, and Network Security Groups (NSGs)—belong to **IaaS**.

---

## 2. Cloud Deployment Models Decision Table

| Deployment Model | Infrastructure Ownership | Primary Use Case |
| :--- | :--- | :--- |
| **Public Cloud** | Owned and operated by a third-party cloud provider (Microsoft); shared multi-tenant hardware delivered over the internet. | Rapid elasticity, zero CapEx hardware overhead, global regional reach. |
| **Private Cloud** | Dedicated exclusively to a single organization (on-premises datacenter or dedicated hosted hardware). | Strict regulatory isolation, legacy hardware dependencies, full physical control. |
| **Hybrid Cloud** | Combines on-premises infrastructure (private cloud) with public cloud services via VPN Gateway or ExpressRoute. | Bursting workloads to Azure, keeping sensitive data local while running web tiers in Azure. |

---

## 3. Cloud Economics, Reliability & Scaling Rules

* **CapEx vs. OpEx:**
  * **Capital Expenditure (CapEx):** Upfront, one-time spending on physical hardware/infrastructure that depreciates over time.
  * **Operational Expenditure (OpEx):** Consumption-based, pay-as-you-go billing for cloud services with no upfront hardware purchase.
* **Scalability vs. Elasticity:**
  * **Scalability:** Ability to increase or decrease capacity—either **vertically** (resizing CPU/RAM on one VM) or **horizontally** (adding/removing VM nodes).
  * **Elasticity:** Automatic, real-time scaling up/out during demand spikes and scaling back down/in when traffic drops.
* **High Availability (HA) vs. Disaster Recovery (DR):**
  * **High Availability:** Keeping services online with minimal interruption during local hardware/datacenter failures (e.g., deploying across **Availability Zones**).
  * **Disaster Recovery:** Restoring applications and data after a major regional catastrophe (e.g., **Region Pairs**, geo-redundant backups).
* **SLA Downtime Anchor Numbers (30-Day / 43,200-Minute Month):**
  * **99.9% ("Three Nines"):** ~43.2 minutes downtime/month (~8.76 hours/year)
  * **99.95%:** ~21.6 minutes downtime/month
  * **99.99% ("Four Nines"):** ~4.32 minutes downtime/month (~52.6 minutes/year)
  * **99.999% ("Five Nines"):** ~26 seconds (0.43 minutes) downtime/month
  * **Composite SLA Rule:** Multiply dependent service SLAs together ($0.999 \times 0.999 = 99.8\%$); chaining dependent services always lowers overall availability.
