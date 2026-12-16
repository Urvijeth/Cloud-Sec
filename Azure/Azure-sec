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