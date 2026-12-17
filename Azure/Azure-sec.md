# 🔷 Module 03: Azure Architecture & Microsoft Entra ID Notes

> **Simple Study Notes** covering **3.1 Azure Architecture & Entra ID** — resource hierarchy, Control vs. Data Plane, Human vs. Non-Human identities, Users, Groups, App Registrations, Service Principals, API Permissions, Managed Identities, and Entra Roles vs. Azure RBAC.

---

## 1. Azure Resource Hierarchy & Blast Radius

Azure organizes identity, governance, billing, and cloud resources into **four hierarchical scopes**:

```text
[ Scope 00: Entra ID Tenant ]     --> Global identity root boundary (users, apps, groups)
              │
              ▼
[ Scope 01: Management Groups ]   --> Enterprise RBAC & policy inheritance layer
              │
              ▼
[ Scope 02: Subscriptions ]       --> Primary billing & workload isolation boundary
              │
              ▼
[ Scope 03: Resource Groups ]     --> Logical containers for VMs, Storage, Key Vaults (via ARM)
```

* **Scope 00 — Entra ID Tenant:** Top-level identity directory for the organization.
* **Scope 01 — Management Groups:** Used to group multiple subscriptions and apply policies/access at scale.
* **Scope 02 — Subscriptions:** Billing and access boundary for workloads (e.g., Prod, Dev, Staging).
* **Scope 03 — Resource Groups:** Folders holding actual Azure resources (VMs, Storage Accounts, Key Vaults) managed via **Azure Resource Manager (ARM)**.

> **Security / Adversary Takeaway:** ARM permissions **cascade downward**. If an attacker compromises permissions at a **Management Group** or **Subscription**, they inherit access to all **Resource Groups** and resources underneath it.

---

## 2. Control Plane vs. Data Plane

Azure separates managing infrastructure from accessing the actual data stored inside services:

| Feature | Control Plane | Data Plane |
| :--- | :--- | :--- |
| **What It Does** | Manages the **resource itself** (configuration, settings, permissions) | Interacts with the **data inside** the resource |
| **Operations** | **CRUD:** Create, Read, Update, Delete resources | **Data Extraction:** Read/write files, query databases, run commands |
| **Core Elements / Services** | **Entra ID**, **ARM**, **Azure Policy**, **RBAC** | **Storage** (Blobs/Files), **VMs**, **SQL Databases**, **Apps** |
| **Example** | Creating a Storage Account or changing its firewall rules | Downloading sensitive files from a Blob container |

### Authentication Methods
* **Azure Portal (GUI):** Entra ID (AAD) Username & Password (+ MFA).
* **Azure CLI / Automation:** Entra ID Username & Password, **Service Principal (Client ID & Secret)**, or **OAuth Access Token**.

---

## 3. Human vs. Non-Human Identities

Microsoft Entra ID manages two broad categories of identities:

* **Human Identities (People):**
  * **Users:** Cloud-Only Users, Guest Users, Synchronized Users
  * **Groups:** Assigned Groups (Role-Assignable: Security & M365) and Dynamic Groups
* **Non-Human Identities (Workloads & Devices):**
  * **Workload Identities:**
    * **App Registration:** Own-Tenant (Single-Tenant) App or Multi-Tenant App
    * **Service Principal (SP):** Application identity inside a tenant
    * **Managed Identity:** Special type of Service Principal with **no associated App Object**
  * **Device Identity:** Laptops, desktops, and mobile devices joined or registered in Entra ID

---

## 4. Entra ID Users

There are **three types of user accounts** in Microsoft Entra ID:

| User Type | Where Created & Managed | How It Works |
| :--- | :--- | :--- |
| **Cloud-Only Users** | Created directly in **Entra ID**; managed only in the cloud | Native cloud accounts (`user@company.onmicrosoft.com` or custom domain). |
| **Guest Users** | Invited from an **external organization** (B2B) | External partners/contractors given limited access to specific resources. |
| **Synchronized Users** | Synced from on-premises **Active Directory (AD DS)** via **Entra ID Connect** | Managed on-premises, but can authenticate to cloud apps and Azure. |

---

## 5. Entra ID Groups

### A. Group Types
* **Security Group:** Focused on **Access Control** (granting permissions to Azure resources, apps, or policies).
* **Microsoft 365 (M365) Group:** Focused on **Collaboration** (gives members a shared Outlook inbox, calendar, SharePoint site, and Teams channel).

### B. Group Membership Types

| Membership Type | How Members Are Added | Who Can Be a Member | Can Assign Entra ID Roles? |
| :--- | :--- | :--- | :---: |
| **Assigned (Static)** | Group Owner/Admin **manually** adds or removes members | Users, Devices, other Groups, Service Principals | **Yes** *(if "Role-Assignable Group" property is enabled)* |
| **Dynamic (Automatic)** | **Automatically** added/removed based on attribute rules (e.g., `Department = Sales`) | Users, Devices, other Groups, Service Principals | **No** *(Roles cannot be assigned to Dynamic Groups)* |

---

## 6. App Registration & Service Principal

When an application integrates with Entra ID, two objects are involved:

1. **App Registration (The Blueprint):**
   * Global definition of the application (defines name, redirect URIs, API permissions).
   * Holds **App Credentials** (`Client Secret` or `Certificate`) and an **App ID (Client ID)**.
2. **Enterprise Application / Service Principal (The Local Identity):**
   * The actual identity instance of the app inside a specific tenant.
   * Used to assign permissions (RBAC/Entra roles) and authenticate to resources.

### Key Rules & Portal vs. CLI Differences
* **In Azure Portal:** Creating an App Registration **automatically creates** the Service Principal.
* **In Azure CLI:** Creating an App Registration **does NOT** auto-create the Service Principal—you must **explicitly create** it with a separate command (`az ad sp create`).
* **ID Mapping to Remember:**
  * `App ID (Client ID)` is the **same** on both the App Registration and Service Principal.
  * `Object ID` is **different** (`App Registration Object ID ≠ Service Principal Object ID`).
  * `App Credentials (Secret / Cert)` authenticate the Service Principal.

---

## 7. App Registration — API Permissions

Apps request access to Microsoft Graph or other APIs using two permission models:

| Feature | Delegated Permissions | Application Permissions |
| :--- | :--- | :--- |
| **How the App Acts** | Acts **on behalf of a signed-in user** (`User → App`) | Acts **as itself** with no signed-in user (`App → Resource`) |
| **Consent Required** | **User consent** required (for standard permissions) | **Admin consent** required |
| **Scope of Access** | Limited to what the signed-in user can access | Can access **all users / tenant-wide data** |
| **Examples** | `User.Read`, `Group.Read` | `User.Read.All`, `Mail.ReadWrite.All` |

---

## 8. Azure Managed Identities

**Managed Identities** provide Azure services with an automatic identity in Entra ID so developers **never have to store hardcoded passwords or secrets in code**.

| Type | Lifecycle & Scope | Resource Assignment | Best Use Case |
| :--- | :--- | :--- | :--- |
| **System-Assigned** | Tied directly to **one specific Azure resource** (deleted automatically when the resource is deleted) | Assigned to a **single resource** only (e.g., 1 VM, 1 Function App, 1 Azure SQL) | Single-resource workloads where the identity shouldn't outlive the resource |
| **User-Assigned** | Created as a **standalone Azure resource** with its own independent lifecycle | Can be assigned to **multiple resources** at once | Multiple VMs or apps that need the exact same set of permissions |

---

## 9. Dual Control Planes: Entra Roles vs. Azure RBAC

Azure uses **two separate role systems**—one for identities and one for cloud infrastructure:

| Feature | Microsoft Entra Roles (Identity Plane) | Azure RBAC Roles (Resource Plane) |
| :--- | :--- | :--- |
| **Underlying API** | **Microsoft Graph API** | **Azure Resource Manager (ARM) API** |
| **What It Controls** | Tenant users, groups, apps, domains, licenses | Azure resources (VMs, Storage, Key Vaults, Networks) |
| **Key Built-In Roles** | • **Global Administrator:** Full control over tenant users & apps<br>• **Application Administrator:** Can add secrets/certs to Enterprise Apps<br>• **Privileged Role Administrator:** Can assign Entra roles & grant API consent | • **Owner (`*`):** Full resource control + can assign RBAC roles to others<br>• **Contributor:** Create/modify resources, but **cannot** assign RBAC roles<br>• **User Access Administrator:** Manages RBAC access (can grant `Owner` to anyone) |
| **Key Escalation Risk** | **Tenant Pivot:** A **Global Admin** can elevate themselves to **User Access Administrator** in ARM—pivoting from Identity Plane to full Azure Resource control. | **Custom Role Wildcards:** Overly broad wildcard `Actions` or `DataActions` allow hidden privilege escalation. |


# 🛡️ Module 04: Azure Privilege Escalation, Storage & Key Vault Security

> **Simple Study Notes** covering **Azure Attack Vectors & Security Fundamentals** — high-impact privilege escalation paths, Azure Storage data exposure risks, Key Vault & secrets management abuse, and quick defensive fixes.

---


## 1. High-Impact Azure Privilege Escalation Primitives

Attackers often move from limited Control Plane or identity permissions to full VM or Subscription takeover using four primary escalation vectors:

| Vector | Target Component | Required Permission / Role | Security Impact |
| :--- | :--- | :--- | :--- |
| **01. VM RunCommand** | Azure Virtual Machines | `Contributor` or `Virtual Machine Contributor` | Executes arbitrary OS commands as `SYSTEM` (Windows) or `root` (Linux) |
| **02. App Secret Injection** | Entra ID App Registrations | `Application Owner` or `Application Admin` | Adds a new client secret to impersonate a privileged Service Principal |
| **03. Automation Runbooks** | Azure Automation Accounts | `Contributor` or `Automation Contributor` | Modifies/runs scripts under a privileged Automation Managed Identity |
| **04. Elevate Access Toggle** | Entra ID Tenant Properties | `Global Administrator` | Grants `User Access Administrator` across **all Azure subscriptions** |

### How Each Vector Works
* **Vector 01 — VM RunCommand:**  
  Anyone with **Contributor** access on a VM can invoke the Azure `RunCommand` API (`Microsoft.Compute/virtualMachines/runCommand/action`) to run PowerShell or Bash scripts directly inside the VM without needing SSH/RDP credentials. Because commands run as **`SYSTEM` / `root`**, the attacker can steal the VM's **Managed Identity** token from the local metadata service.
* **Vector 02 — App Secret Injection:**  
  Users listed as **Owners** of an App Registration (or `Application Administrators` in Entra ID) can generate a brand-new **Client Secret** or upload a certificate. They can then log in as that Service Principal (`Client ID + new Secret`) and inherit all Entra ID and Azure RBAC permissions assigned to the app.
* **Vector 03 — Automation Runbooks:**  
  Azure **Automation Accounts** execute scheduled or triggered scripts (**Runbooks**) that frequently run with high-privilege Subscription-level Managed Identities. Compromising a `Contributor` lets an attacker edit a runbook to assign themselves `Owner` over the subscription.
* **Vector 04 — Elevate Access Toggle:**  
  In Microsoft Entra ID, a **Global Administrator** can flip on **"Access management for Azure resources"**. This temporarily gives the Global Admin the **User Access Administrator** role at the Root Scope (`/`), letting them assign themselves `Owner` on every subscription in the tenant.

---

## 2. Azure Storage Security & Data Exposure

Misconfigured Azure Storage Accounts frequently expose sensitive files, credentials, and infrastructure backups:

| Attack Vector | How It Works | Primary Impact |
| :--- | :--- | :--- |
| **Anonymous Container Enumeration** | Appending `?restype=container&comp=list` to a public Blob container URL | Lists all filenames in the container in XML format so attackers can download everything |
| **Shared Access Signature (SAS) Leaks** | Hardcoded or long-lived SAS URLs exposed in public client-side JavaScript or repos | Anyone with the SAS URL gains read/write access until the token expires |
| **Storage Account Master Keys** | Calling `listKeys` via ARM (`Microsoft.Storage/storageAccounts/listKeys/action`) | Retrieves root storage keys that **completely bypass Blob RBAC controls** |
| **VHD & Terraform State Pillaging** | Downloading exposed `.vhd` VM disk images or `terraform.tfstate` files | Offline extraction of Windows/Linux password hashes (`.vhd`) or plaintext secrets (`.tfstate`) |

### Key Takeaways
* **Control Plane vs. Data Plane Bypass:** Even if a `Contributor` is blocked from reading blobs via Azure RBAC, having permission to run **`listKeys`** gives them the Storage Account's master access keys—bypassing RBAC entirely.
* **High-Value Files to Protect:** Always restrict access to backup containers storing **VM disk snapshots (`.vhd`)** and Infrastructure-as-Code state files (**`terraform.tfstate`**), as Terraform state files store resource secrets in plaintext.

---

## 3. Key Vault & Secrets Management Abuse

> **Core Concept:** Compromising an identity with **Control Plane `Contributor`** rights on a Key Vault can allow an attacker to self-grant **Data Plane** access to read secrets, keys, and certificates.

```text
[ Control Plane: Contributor ] ──(setPolicy)──► [ Legacy Access Policy ] ──► [ Data Plane: Secret Get/List ]
```

### Four Key Vault Abuse Techniques

1. **Legacy Access Policies (`setPolicy` Abuse):**
   * Older Key Vaults use **Vault Access Policies** instead of Azure RBAC.
   * A Control Plane **Contributor** can run `setPolicy` (`Microsoft.KeyVault/vaults/write`) on the vault to add themselves with **Secret `Get` and `List`** permissions, immediately reading all stored secrets.
2. **Key Vault RBAC Model (Modern Protection):**
   * Newer Key Vaults use **Azure RBAC**, which strictly separates Control Plane management from Data Plane secret reading.
   * A standard `Contributor` **cannot** read secrets or edit RBAC roles—reading secrets requires **`Key Vault Secrets Officer`** (or `Key Vault Secrets User`), or **`User Access Administrator`** / **`Owner`** to assign roles.
3. **Certificate PFX Export:**
   * If a certificate in Key Vault is marked as **exportable**, an attacker with Certificate `Get` permissions can download the full **`.pfx` file** (including the **private key**).
   * This private key can be abused for **TLS spoofing** or **AD CS** client certificate impersonation.
4. **App Service Key Vault References (Kudu SCM):**
   * Azure App Services often pull secrets from Key Vault using `@Microsoft.KeyVault(...)` syntax in Application Settings, which Azure resolves into **environment variables**.
   * An attacker with access to the App Service **Kudu SCM debug console** (`https://<app-name>.scm.azurewebsites.net`) can view environment variables and extract the resolved plaintext secrets.

---

