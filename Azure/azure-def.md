# 📊 Module 05: Azure Logging, Threat Matrix & Open-Source Security Tools

> **Simple Study Notes** covering **Azure Logging & Monitoring**, the **Azure Threat Research Matrix**, **Open-Source Azure Security Tools**, and **RoadTools (`roadtx` & `roadrecon`) Setup & Usage**.

---

## 1. Azure Logging & Monitoring

### Why Azure Logs Matter
Securing and monitoring Azure logs is essential because they capture critical telemetry about the **health, performance, and security** of your cloud environment. Proper log management helps teams:
* **Detect security breaches** and suspicious API or login activity early
* **Troubleshoot operational issues** across apps, networks, and VMs
* **Meet regulatory compliance** and audit requirements

### Core Azure & Microsoft 365 Log Categories

| Log Source | Log Type | What It Records (Simple Summary) |
| :--- | :--- | :--- |
| **Microsoft 365 (O365)** | **Unified Logs** *(Unified Audit Log)* | User and admin actions across Exchange, SharePoint, OneDrive, and Teams. |
| **Microsoft Entra ID** | **Audit Logs** | Changes made to directory objects (creating users, resetting passwords, modifying groups, assigning roles/apps). |
| **Microsoft Entra ID** | **Sign-In Logs** | Authentication events—who logged in, from what IP/device, whether MFA/Conditional Access succeeded or failed. |
| **Azure Resources** | **Activity Logs** | Control-plane (ARM) operations—who created, updated, or deleted Azure resources (VMs, Storage, Key Vaults). |
| **Azure Resources** | **Metrics** | Numeric performance and health data collected over time (CPU usage, network throughput, latency). |
| **Azure Resources** | **Logs** *(Resource / Diagnostic Logs)* | Detailed internal operational and data-plane events sent to **Azure Monitor / Log Analytics** (KQL queries). |

---

## 2. Azure Threat Research Matrix

The **Azure Threat Research Matrix** organizes attacker techniques across **seven adversarial tactics** in Microsoft Azure and Entra ID:

| Tactic | Key Techniques | What the Attacker Is Doing |
| :--- | :--- | :--- |
| **1. Reconnaissance** | • Port Mapping<br>• IP Discovery<br>• Public Resources<br>• Gather User Information<br>• Gather Application Information<br>• Gather Role Information<br>• Gather Resource Information<br>• Gather Victim Data | Scanning public IPs/ports, finding exposed Blob storage/App Services, and enumerating tenant users, apps, and RBAC roles. |
| **2. Initial Access** | • Valid Credentials<br>• Password Spraying<br>• Malicious Application Consent | Logging in with stolen/phished accounts, spraying common passwords across Entra ID users, or tricking users into approving malicious OAuth apps. |
| **3. Execution** | • Virtual Machine Scripting<br>• Unmanaged Scripting<br>• Managed Device Scripting | Running commands/scripts inside cloud VMs (e.g., `VM RunCommand` / Custom Script Extensions) or managed endpoints. |
| **4. Privilege Escalation** | • Privileged Identity Management (PIM) Role<br>• Elevated Access Toggle<br>• Local Resource Hijack<br>• Principal Impersonation<br>• Azure AD Application | Abusing PIM activations, flipping the Global Admin **Elevate Access** switch, hijacking Managed Identities, or adding secrets to privileged apps. |
| **5. Persistence** | • Account Manipulation<br>• Account Creation<br>• HTTP Trigger<br>• Watcher Tasks<br>• Scheduled Jobs<br>• Network Security Group (NSG) Modification<br>• External Entity Access<br>• Azure Policy | Creating backdoor users/guests, modifying NSG firewall rules, or hiding backdoors inside Function HTTP triggers, Automation Runbooks, or Azure Policies. |
| **6. Credential Access** | • Steal Managed Identity JSON Web Token (JWT)<br>• Steal Service Principal Certificate<br>• Service Principal Secret Reveal<br>• Azure Key Vault Dumping<br>• Resource Secret Reveal | Extracting Managed Identity tokens from IMDS, exporting `.pfx` certificates, reading Key Vault secrets, or dumping Storage/App keys. |
| **7. Impact** | • SAS URI Generation<br>• File Share Mounting<br>• Replication<br>• Soft-Delete Recovery<br>• Azure Backup Delete | Generating unauthorized SAS links for data exfiltration, mounting Azure File Shares, or deleting backups/soft-deleted vaults to cause ransomware impact. |

---

## 3. Open-Source Security & Offensive Tools for Azure

| Tool Name | Operational Role | Primary Offensive / Audit Capability |
| :--- | :--- | :--- |
| **`cloud_enum`** | External OSINT Recon | Brute-forces and discovers **publicly exposed** Azure Storage Accounts, open Blob containers, App Services, and Key Vaults from outside the tenant. |
| **`AzureHound` / `BloodHound`** | Attack Path Mapping | Collects Entra ID and Azure RBAC relationships to visually map the **shortest privilege escalation paths** to `Global Administrator` or `Owner`. |
| **`Prowler`** | CLI Posture Scanner | Automates **CIS Azure Benchmark** security checks, identifying NSG firewall gaps, disabled logging, and RBAC misconfigurations. |
| **`ScoutSuite`** | Offline Surface Audit | Inspects Azure configurations via read-only APIs and generates an **interactive HTML report** detailing Storage ACLs, Key Vault policies, and VMs. |

---

## 4. RoadTools (`roadtx` & `roadrecon`) Guide

**RoadTools** is an open-source Azure AD / Microsoft Entra ID security framework used by red teams and defenders to enumerate, analyze, and visualize tenant data (users, groups, roles, service principals, and app permissions):
* **`roadtx` (ROADtools Token eXchange):** Handles authentication, device-code phishing/login, and token manipulation.
* **`roadrecon`:** Collects tenant directory metadata via the Graph API and hosts a local web GUI to inspect relationships.
