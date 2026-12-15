# ☁️ Module 01: Cloud Computing & Security Fundamentals

> **Overview:** Core concepts of cloud computing, deployment and service models, the Shared Responsibility Model, multi-cloud capability mappings (AWS, Azure, GCP), hierarchical governance guardrails, and foundational defensive security practices.

---
## 🌐 1. Cloud Computing Fundamentals

**Cloud Computing** is the on-demand delivery of compute, storage, database, networking, and software resources over the internet with **pay-as-you-go pricing**.

### Five Essential Characteristics (NIST SP 800-145)
* **On-Demand Self-Service:** Provision and manage infrastructure (VMs, storage, networks) automatically via web consoles, CLI, or APIs without human intervention from the provider.
* **Broad Network Access:** Resources are accessible over the network using standard protocols and thin/thick client platforms (laptops, mobile devices, workstations).
* **Resource Pooling:** Multi-tenant physical hardware is pooled and dynamically assigned across multiple customers, abstracted and isolated via **hypervisors** and software-defined boundaries.
* **Rapid Elasticity:** Compute and storage capacity can scale outward or inward automatically based on real-time workload demand.
* **Measured Service:** Resource usage is metered transparently with granular billing (per second, minute, GB, or API request).

---

## 🏗️ 2. Cloud Deployment Models

| Deployment Model | Description | Primary Security Consideration |
| :--- | :--- | :--- |
| **Public Cloud** | Infrastructure owned and operated by third-party hyperscale providers (AWS, Azure, GCP) and shared across tenants. | Strict IAM isolation, encryption, and preventing public exposure misconfigurations. |
| **Private Cloud** | Dedicated cloud infrastructure operated exclusively for a single organization (on-premises or hosted). | Full stack patching, physical security, and hypervisor hardening remain internal. |
| **Hybrid Cloud** | Combines on-premises private infrastructure with public cloud services connected via VPN or dedicated links (e.g., AWS Direct Connect, Azure ExpressRoute). | Consistent identity federation, cross-environment network segmentation, and unified logging. |
| **Multi-Cloud** | Distributing workloads across two or more public cloud providers to avoid vendor lock-in or leverage best-of-breed services. | Managing different IAM syntaxes, policy engines, and centralized posture visibility (CSPM). |

---

## 🛡️ 3. Cloud Service Models & Shared Responsibility

Cloud security operates under the **Shared Responsibility Model**, which divides security duties between the Cloud Service Provider (CSP) and the Customer:

* **Cloud Provider:** Responsible for **Security *OF* the Cloud** (physical data centers, hardware, hypervisor, and underlying global network infrastructure).
* **Customer:** Responsible for **Security *IN* the Cloud** (data, identities, access policies, guest OS/configurations, and workloads deployed on the cloud).

> **Key Rule of Thumb:** **IaaS** carries the **highest** customer security responsibility, while **SaaS** carries the **lowest**.

---

### 🔹 IaaS – Infrastructure as a Service
Provides virtualized compute, networking, and storage over the internet.  
**Examples:** `AWS EC2`, `Azure Virtual Machines (VM)`, `Google Compute Engine (GCE)`

* **Customer Manages:**
  * IAM policies, roles, and user permissions
  * Guest Operating System (OS) security, hardening, and patching
  * Virtual firewall rules, Security Groups, NACLs, and network segmentation
  * Application code, runtime, and middleware security
  * Data protection, classification, and encryption (at rest & in transit)
* **Provider Manages:**
  * Physical servers and storage hardware
  * Physical networking and backbone infrastructure
  * Virtualization layer / Hypervisor isolation
  * Physical data center security (guards, biometrics, environmental controls)

---

### 🔹 PaaS – Platform as a Service
Provides managed runtime environments and managed database platforms so developers can deploy code without managing underlying OS or server hardware.  
**Examples:** `AWS RDS`, `Azure App Service`, `Google Cloud Run`

* **Customer Manages:**
  * IAM policies and least-privilege permissions
  * Application code, dependencies, and configuration security
  * Data protection, schema security, and database access controls
  * Service-level access rules, API security, and private network configurations
* **Provider Manages:**
  * Guest Operating System and OS security patching
  * Managed runtime environments and middleware
  * Underlying compute, storage, virtualization, and physical data center security

---

### 🔹 SaaS – Software as a Service
Provides complete, turnkey cloud software applications accessed directly via web browsers or APIs.  
**Examples:** `Microsoft 365`, `Google Workspace`, `Salesforce`

* **Customer Manages:**
  * IAM policies, user provisioning/deprovisioning, and role assignments
  * Multi-Factor Authentication (MFA), SSO, and password/session policies
  * Data access, classification, DLP (Data Loss Prevention), and external sharing permissions
  * Tenant-level application security settings
* **Provider Manages:**
  * Full application maintenance, code, and security patching
  * Operating system, runtime, and database infrastructure
  * Virtualization, physical servers, and data center security

## 🏛️ 6. Cloud Resource Hierarchy & Governance Guardrails

Cloud environments use a nested hierarchy to separate billing, isolate workloads, and enforce top-down security boundaries:

```text
[ Level 01: Organization Root ]          --> Global billing & top-level governance boundary
              │
              ▼
[ Level 02: OU / Management Group ]      --> Departmental policy grouping folders (e.g., Prod, Dev, Security)
              │
              ▼
[ Level 03: Account / Project ]          --> Primary workload & blast-radius isolation boundary
              │
              ▼
[ Level 04: Cloud Resources ]            --> Individual VMs, storage buckets, databases, and VPC networks
```

> **Security Guardrail Rule:** **IAM policies** and **Service Control Policies (SCPs)** / **Organization Policies** cascade **downward** from the **Organization Root** to individual **Cloud Resources**. A deny guardrail applied at a higher level (such as blocking unapproved regions or disabling root account usage) cannot be overridden by administrator permissions at lower levels.

---