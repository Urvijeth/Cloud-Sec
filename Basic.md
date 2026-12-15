# ☁️ Module 01: Cloud Computing & Security Fundamentals

> **Overview:** Core concepts of cloud computing, deployment and service models, the Shared Responsibility Model, multi-cloud capability mappings (AWS, Azure, GCP), hierarchical governance guardrails, and foundational defensive security practices.

---
## 🌐  Cloud Computing Fundamentals

**Cloud Computing** is the on-demand delivery of compute, storage, database, networking, and software resources over the internet with **pay-as-you-go pricing**.

### Five Essential Characteristics (NIST SP 800-145)
* **On-Demand Self-Service:** Provision and manage infrastructure (VMs, storage, networks) automatically via web consoles, CLI, or APIs without human intervention from the provider.
* **Broad Network Access:** Resources are accessible over the network using standard protocols and thin/thick client platforms (laptops, mobile devices, workstations).
* **Resource Pooling:** Multi-tenant physical hardware is pooled and dynamically assigned across multiple customers, abstracted and isolated via **hypervisors** and software-defined boundaries.
* **Rapid Elasticity:** Compute and storage capacity can scale outward or inward automatically based on real-time workload demand.
* **Measured Service:** Resource usage is metered transparently with granular billing (per second, minute, GB, or API request).

---

##  Cloud Deployment Models

| Deployment Model | Description | Primary Security Consideration |
| :--- | :--- | :--- |
| **Public Cloud** | Infrastructure owned and operated by third-party hyperscale providers (AWS, Azure, GCP) and shared across tenants. | Strict IAM isolation, encryption, and preventing public exposure misconfigurations. |
| **Private Cloud** | Dedicated cloud infrastructure operated exclusively for a single organization (on-premises or hosted). | Full stack patching, physical security, and hypervisor hardening remain internal. |
| **Hybrid Cloud** | Combines on-premises private infrastructure with public cloud services connected via VPN or dedicated links (e.g., AWS Direct Connect, Azure ExpressRoute). | Consistent identity federation, cross-environment network segmentation, and unified logging. |
| **Multi-Cloud** | Distributing workloads across two or more public cloud providers to avoid vendor lock-in or leverage best-of-breed services. | Managing different IAM syntaxes, policy engines, and centralized posture visibility (CSPM). |

---

## 🛡️  Cloud Service Models & Shared Responsibility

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

##  Cloud Resource Hierarchy & Governance Guardrails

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

## 🧱 Four Core Cloud Security Pillars

Modern cloud security architectures are built around four foundational design principles:

1. **Least Privilege Access:** Grant only the minimal permissions (actions and resources) required for an identity or workload to execute its specific task.
2. **Zero Trust Verification:** Never trust implicit network location; authenticate, authorize, and encrypt **every API call** and request regardless of network origin.
3. **Defense in Depth:** Layer multiple independent security controls—combining strict **IAM policies**, **VPC network isolation**, and **KMS encryption** so no single control failure exposes data.
4. **Security as Code (SaC):** Automate security policy checks, Infrastructure-as-Code (IaC) scanning, and compliance validation directly inside **CI/CD deployment pipelines**.

---

## 📡 Cloud Telemetry, Logging & Threat Detection

> **Core Principle:** Continuous **control-plane telemetry** is mandatory for detecting API abuse, unauthorized configuration changes, and privilege escalation.

* **Control Plane Audit Logs:** Record every management API call (*who did what, when, and from which IP*).
  * **AWS:** `AWS CloudTrail`
  * **Azure:** `Azure Activity Logs` / `Entra ID Audit Logs`
  * **GCP:** `Cloud Audit Logs` (Admin Activity & Data Access)
* **Network Telemetry:** Capture east-west and north-south traffic metadata across virtual networks to detect reconnaissance, lateral movement, and data exfiltration.
  * **Services:** `VPC Flow Logs` (AWS/GCP) and `NSG Flow Logs / Packet Capture` (Azure).
* **Managed Threat Detection:** Continuously analyze control-plane logs, DNS queries, and flow logs using threat intelligence and anomaly detection.
  * **Services:** `Amazon GuardDuty`, `Microsoft Defender for Cloud`, and `GCP Security Command Center`.

---

## 🎯  MITRE ATT&CK Framework for Cloud

The **MITRE ATT&CK Cloud Matrix** maps real-world adversary tactics and techniques targeting cloud control planes, identities, and hosted workloads:

| Tactic | Key Cloud Techniques | ATT&CK ID | Security Impact / Attack Vector |
| :--- | :--- | :---: | :--- |
| **Initial Access** | Valid Accounts: Cloud Accounts | `T1078.004` | Compromised IAM user, root, or federated SSO credentials. |
| **Execution** | Command & Scripting Interpreter / Native API | `T1059` / `T1106` | Executing malicious scripts via cloud CLI, SDKs, or user-data scripts. |
| **Persistence / PrivEsc** | Account Manipulation: Additional Cloud Credentials | `T1098.001` | Attacker generates persistent access keys on an existing IAM user. |
| **Persistence / PrivEsc** | Account Manipulation: Additional Cloud Roles | `T1098.003` | Attacker attaches high-privilege roles/policies to escalate permissions. |
| **Defense Evasion** | Impair Defenses: Disable or Modify Cloud Logs | `T1562.008` | Stopping CloudTrail, deleting flow logs, or operating in unmonitored regions. |
| **Credential Access** | Unsecured Credentials: Credentials In Files | `T1552.001` | Harvesting hardcoded API keys from code repos, S3 buckets, or EC2 user data. |
| **Discovery** | Permission Groups Discovery: Cloud Groups | `T1069.003` | Enumerating IAM roles, groups, and privilege boundaries via `List*`/`Describe*` APIs. |
| **Lateral Movement** | Use Alternate Authentication Material: Application Access Token | `T1550.001` | Reusing stolen OAuth tokens, STS temporary tokens, or IMDSv1 metadata credentials. |
| **Collection** | Data Staged: Remote Data Staging | `T1074.002` | Aggregating sensitive data into an attacker-controlled cloud bucket before exfiltration. |
| **Exfiltration** | Exfiltration Over Web Service: Exfiltration Over Webhook | `T1567.004` | Exfiltrating stolen cloud data over legitimate HTTPS webhooks or cloud APIs. |
| **Impact** | Resource Hijacking (Cryptomining) | `T1496` | Spinning up unauthorized high-CPU/GPU compute instances for cryptojacking. |

---

##  Top Cloud Misconfigurations & Defensive Checklist

* [ ] **Enforce MFA & Lock Down Root:** Enable hardware/virtual MFA on all human accounts and restrict root/global admin usage.
* [ ] **Eliminate Static Credentials:** Use temporary IAM roles and workload identity federation instead of long-lived access keys.
* [ ] **Block Public Storage Exposure:** Enable account-level *Block Public Access* on S3, Azure Blob, and GCS buckets.
* [ ] **Restrict Management Ports:** Never expose SSH (`22`) or RDP (`3389`) to `0.0.0.0/0`; use bastion hosts, AWS SSM Session Manager, or GCP IAP.
* [ ] **Enforce Encryption Everywhere:** Enable KMS encryption at rest for buckets, volumes, and snapshots, and enforce TLS 1.2+ in transit.
* [ ] **Enable Multi-Region Audit Logging:** Ensure CloudTrail / Activity Logs / Audit