# ☁️ Module 07: GCP Architecture & IAM Notes

> **Simple Study Notes** covering **GCP Resource Hierarchy**, **Service Accounts**, **GCP Users & Principals**, **Roles & Permissions**, and **IAM Access Architecture & Escalation Risks**.

---

## 1. GCP Resource Hierarchy & IAM Inheritance

Google Cloud organizes resources and permissions into **four hierarchical nodes**:

```text
[ Node 01: Organization Node ]   --> Workspace & Cloud Identity root
              │
              ▼
[ Node 02: GCP Folders ]         --> Nested departmental IAM inheritance
              │
              ▼
[ Node 03: GCP Projects ]        --> Primary API & trust boundary
              │
              ▼
[ Node 04: Cloud Resources ]     --> GCE, GCS, GKE, Secret Manager
```

* **Node 01 — Organization Node:** Top-level root linked to Google Workspace or Cloud Identity.
* **Node 02 — GCP Folders:** Optional nested containers used to group departments, teams, or environments (e.g., `Prod`, `Dev`).
* **Node 03 — GCP Projects:** Primary isolation, billing, API enablement, and trust boundary.
* **Node 04 — Cloud Resources:** Individual services such as Compute Engine (`GCE`), Cloud Storage (`GCS`), Google Kubernetes Engine (`GKE`), and `Secret Manager`.

> **Offensive / Security Takeaway:** Standard GCP IAM **allow policies are strictly additive**—permissions cascade downward from higher nodes, so a child **Project** cannot revoke `Editor` rights inherited from a parent **Folder** or **Organization**. *(Separate **Organization Policies** and **IAM Deny Policies** are required to enforce top-down restrictions.)*

---

## 2. GCP Service Accounts (Non-Human Identities)

A **Service Account (SA)** is a special type of Google account belonging to a **project** rather than a human user. Applications, VMs, and workloads use it to authenticate and access GCP resources.

* **No password** (authenticates via workload credentials/tokens, not interactive login)
* Used by **apps, VMs, and services**
* Granted **IAM permissions** just like a human user

### Key Components
Example email: `my-app-sa@my-project.iam.gserviceaccount.com`
* **IAM Roles:** What the service account is allowed to do
* **Credentials:** How it authenticates (keys or short-lived workload identity tokens)
* **Permissions:** Access control bindings on resources

### Common Use Cases
* **VMs & Compute Instances** (Compute Engine)
* **Cloud Run Services**
* **GKE Workloads**
* **Automation** (Cloud Functions, Workflows)

### How Authentication Works
```text
[ 1. App / Service ] ──► [ 2. Uses SA Credentials ] ──► [ 3. Gets Access Token ] ──► [ 4. Accesses Resources ]
 (VM, Cloud Run)          (SA or Workload Identity)       (Short-lived JWT w/          (Cloud Storage,
                                                           scopes & roles)              BigQuery, etc.)
```

### Types of Service Accounts

| Type | Who Creates & Manages It | Common Usage | Example Email Format |
| :--- | :--- | :--- | :--- |
| **User-Managed SA** | Created and controlled by **you** in your project | Custom apps, VMs, and least-privilege workloads | `my-app-sa@my-project.iam.gserviceaccount.com` |
| **Google-Managed SA** *(Service Agents)* | Created and managed automatically by **Google** | Internal service actions (Compute Engine, GKE, etc.) | `compute@developer.gserviceaccount.com` *(slide example)*; modern service agents use `service-PROJECT_NUMBER@compute-system.iam.gserviceaccount.com` |
| **Default SA** | Created automatically when enabling services (Compute, App Engine) | Attached automatically to default workloads unless overridden | `PROJECT_NUMBER-compute@developer.gserviceaccount.com` |

---

## 3. GCP Users & Principals

**GCP Users** are individual identities that access Google Cloud via the **Console**, **`gcloud` CLI**, or **APIs** based on assigned IAM permissions.

### Types of User Identities (Principals)
Every human or non-human identity assigned access in GCP is called a **principal**:

| Identity Type | Description | Example |
| :--- | :--- | :--- |
| **Google Account Users** | Individual personal Google/Gmail accounts | `user@gmail.com` |
| **Workspace Users** | Managed domain users from Google Workspace | `employee@corp.com` |
| **Cloud Identity Users** | Business or external identities managed via Cloud Identity | `contractor@corp.com` |
| **Service Accounts** *(Non-Human)* | Identities for applications, VMs, and workloads | `compute-sa@...` |

### Access Flow
`Sign In (Google Account / Cloud Identity)` ➔ `Assigned Permissions (IAM Roles)` ➔ `Access Resources (Console, CLI, APIs)`

### User Management Tools & Key Concepts
* **Management Tools:** Google Cloud Console, `gcloud` CLI, Cloud Identity, and **Terraform** (add/remove users, assign roles, set up groups, manage access at scale).
* **Key Concepts:**
  * **Roles & Permissions:** Grant specific access to users.
  * **Groups:** Manage access for multiple users at once (recommended over individual bindings).
  * **Least Privilege:** Grant only the minimum access needed.
  * **Access Controls:** Apply IAM policies at the Organization, Folder, or Project level.

---

## 4. GCP Roles & Permissions

A **Role** is a collection of **Permissions** (granular actions such as view, edit, or delete on cloud resources):

```text
Principal (User, Service Account, Group)  +  Role (Permissions)  ──►  Access to Resources
```
*(Target resources include Compute Engine, Cloud Storage, BigQuery, Cloud Run, and more.)*

### Types of Roles

| Role Type | Scope & Purpose | Examples |
| :--- | :--- | :--- |
| **Basic / Primitive Roles** *(Legacy)* | Broad, coarse-grained access across almost all project services *(GCP officially renamed "primitive" roles to **legacy basic roles**)* | `Owner` (`roles/owner`), `Editor` (`roles/editor`), `Viewer` (`roles/viewer`) |
| **Predefined Roles** | Service-specific, least-privilege roles managed by Google | `Storage Object Viewer`, `BigQuery Data Editor` |
| **Custom Roles** | User-defined role bundling only the exact permissions you pick | Custom read-only or deployment-specific role |

### Permission Model
Granular actions generally fall into four groups:
* **`read`:** View resources (`Viewer`)
* **`write`:** Modify resources (`Editor`)
* **`delete`:** Remove resources (`Editor` / `Owner`)
* **`manage`:** Full control including IAM access (`Owner`)

### Role Hierarchy, Inheritance & Access Flow
* **Inheritance:** Permissions flow downward (`Organization` ➔ `Folder` ➔ `Project` ➔ `Resource`, e.g., a Bucket). You can attach **IAM Conditions** (time, IP, or resource attributes) on predefined and custom roles. *(Conditions cannot be attached to legacy basic roles `Owner`, `Editor`, or `Viewer`.)*
* **Access Check Steps:**
  1. A **principal** (user, SA, or group) requests access to a resource.
  2. GCP checks all **IAM roles** bound to the principal at the resource, project, folder, or org level.
  3. GCP evaluates the specific permissions inside those roles (plus any IAM Conditions).
  4. Result: **Allow** or **Deny** access.

---

## 5. IAM Principals, Allow Policies & Security Risks

### High Blast Radius — Basic (Legacy) Roles & Public Principals
* **`Owner` & `Editor`:** Grant thousands of broad permissions across nearly all services in a project.
* **Default Compute SA:** Historically granted the project-wide **`Editor`** role automatically on project creation. *(Organizations created after May 3, 2024 enforce `iam.automaticIamGrantsForDefaultServiceAccounts` by default to stop this grant, though older projects often still carry `Editor`.)*
* **`allUsers` Principal:** Grants access to **anyone on the internet** (unauthenticated).
* **`allAuthenticatedUsers` Principal:** Grants access to **any Google account holder globally**—not just users in your organization.

### Granular Roles, Policy Bindings & Escalation Primitives
* **Policy Binding Tuple:** Connects **`Principal` + `Role` + `Resource` (+ optional `Condition`)**.
* **`setIamPolicy` Permission:** High-risk privilege allowing an attacker to rewrite IAM allow policies and grant themselves `Owner`.
* **`iam.roles.update`:** Lets an attacker escalate privileges by injecting powerful permissions into a custom role they already hold.
* **`testIamPermissions` API:** Allows stealthy enumeration of which permissions an identity holds on a resource (often used during recon without modifying anything or triggering change alerts).

---

## 6. Quick Defensive & Hardening Checklist

* [ ] **Avoid Basic Roles (`Owner` / `Editor`):** Replace them with **Predefined** or **Custom** least-privilege roles bound directly to specific resources rather than the entire project.
* [ ] **Harden Default Service Accounts:** Create one dedicated **User-Managed SA** per workload, remove `Editor` from default Compute/App Engine SAs (after migrating workloads), and enforce the `iam.automaticIamGrantsForDefaultServiceAccounts` Org Policy.
* [ ] **Block Public Principals:** Monitor and prevent unintended `allUsers` and `allAuthenticatedUsers` bindings on Cloud Storage buckets, BigQuery datasets, and Cloud Run/Functions.
* [ ] **Use Groups & IAM Conditions:** Assign roles to Google Groups instead of individual users, and apply time/IP **IAM Conditions** where appropriate.
* [ ] **Audit Privilege Escalation Permissions:** Restrict and alert on `*.setIamPolicy`, `iam.roles.update`, and unexpected `serviceAccountKey` creation across folders and projects.



# 🔓 Module 08: GCP Attack Surface (Service Accounts, GCS & Secrets)

> **Simple Study Notes** covering **4.2 GCP Attack Surface: SAs, GCS & Secrets** — high-impact IAM privilege escalation primitives, Service Account & metadata impersonation, Cloud Storage (GCS) data exposure, Secret Manager / Cloud KMS abuse, and defensive hardening controls.

---



## 1. High-Impact GCP IAM Privilege Escalation Primitives

Four core IAM permissions let an attacker move from limited access to high-privilege Service Account (SA) or Project takeover:

| ID | Permission | How the Escalation Works | Primary Risk |
| :--- | :--- | :--- | :--- |
| **PRIVESC 01** | `iam.serviceAccounts.actAs` | Attach a higher-privilege Service Account to a newly created GCE VM or Cloud Function. | Code run on that workload inherits the attached SA's OAuth tokens and permissions. |
| **PRIVESC 02** | `iam.serviceAccounts.getAccessToken` | Mint short-lived OAuth2 access tokens directly via the IAM Credentials API. | Immediate impersonation of the target SA without needing to launch compute or create keys. |
| **PRIVESC 03** | `iam.serviceAccountKeys.create` | Generate persistent JSON private keys for a target Service Account. | Long-term external access to the SA outside GCP until manually revoked or disabled. |
| **PRIVESC 04** | `deploymentmanager.deployments.create` | Deploy resources through Cloud Deployment Manager using an overly privileged Google APIs service agent (often granted legacy `Editor`/`Owner` in older projects). | Indirect resource creation or IAM modification with elevated project-level privileges. |

> **Current Status Note (2026):** Google Cloud Deployment Manager reached end of support on **March 31, 2026** (support discontinued April 1, 2026; maximum support extension ends March 31, 2027), though legacy environments and assessments may still reference this path.

---

## 2. Service Accounts, IMDS & Identity Impersonation

> **Core Concept:** In GCP, **Service Accounts** act as **both identities and resources**—meaning IAM permissions can be granted *to* an SA and *on* an SA, enabling multi-hop impersonation and metadata token theft.

### Four Key Impersonation & Metadata Vectors

1. **GCE Metadata Server (IMDS):**
   * Query `http://metadata.google.internal/computeMetadata/v1/` with the required header:
     ```http
     Metadata-Flavor: Google
     ```
   * From a compromised VM or SSRF with header injection, attackers can retrieve instance details, attached service account emails, and short-lived OAuth2 access tokens.
2. **Legacy `cloud-platform` Scope:**
   * When a VM is configured with the broad `cloud-platform` access scope, its instance OAuth token can exercise the **full set of IAM permissions** attached to its Service Account (rather than restricting it to specific APIs like read-only storage).
3. **SSH-in-Browser Takeover:**
   * Attackers with compute metadata write access can inject their own **SSH public keys** into project-wide or instance-level `ssh-keys` metadata to gain shell access (often escalating to `root` depending on OS configuration).
4. **Cross-Project Impersonation:**
   * Using the **Service Account Token Creator** role granted on a Service Account in another project, an attacker can pivot laterally across project boundaries by minting tokens for the remote SA.

---

## 3. Cloud Storage (GCS) Security & Data Exposure

Misconfigured **Google Cloud Storage (GCS)** buckets and legacy settings frequently expose sensitive files, credentials, and build artifacts:

| Risk Area | How Exposure Happens | Security Impact |
| :--- | :--- | :--- |
| **`allUsers` & `allAuthenticatedUsers`** | Public IAM bindings applied to a bucket | Exposes bucket contents to unauthenticated (`allUsers`) or any-Google-account (`allAuthenticatedUsers`) XML/JSON API listing and downloads. |
| **Fine-Grained ACLs vs. Uniform Access** | Legacy object-level ACLs remain active on a bucket | Individual files can remain publicly readable even when bucket-level IAM policies appear private. |
| **HMAC Interoperability Keys** | Creating S3-compatible HMAC keys linked to a Service Account | Provides persistent, long-lived credentials for stealthy GCS access and data exfiltration via S3 tools. |
| **Cloud Build & GCR Artifact Buckets** | Over-permissive access to CI/CD staging or container image buckets | Allows attackers to pull staging archives, source code, and container image layers (which may hold hardcoded secrets). |

> **Current Status Note (2026):** **Container Registry (GCR)** shut down on **March 18, 2025** (GKE stopped reading images stored in Container Registry starting June 3, 2025), replaced by **Artifact Registry** (which also serves `gcr.io` URLs). Legacy staging buckets and Artifact Registry repositories should both be audited.

---

## 4. Secret Manager & Cloud KMS Exploitation

> **Core Concept:** Compromising an identity with **Secret Accessor** or **KMS CryptoKey Decrypter** privileges unlocks production API keys, database credentials, and encrypted application data.

### Four Secret & Credential Pillaging Paths

* **`secretmanager.versions.access`:**  
  Allows reading the **latest and historical versions** of stored secrets (API keys, DB passwords, service credentials) in Secret Manager—meaning rotated secrets remain exposed if old versions are still enabled.
* **Cloud KMS Decryption Abuse (`cloudkms.cryptoKeyVersions.useToDecrypt`):**  
  Permits calling the KMS API to decrypt encrypted blobs, backups, or configuration files using the target cryptographic key (without ever exporting the key material itself).
* **Instance Startup Scripts:**  
  Extracts plaintext credentials, tokens, or connection strings embedded in GCE `startup-script` metadata (accessible via the metadata server or Compute Engine API).
* **Cloud Functions Environment Variables (`cloudfunctions.functions.get`):**  
  Enumerates function configuration metadata to read plaintext runtime environment variables holding API keys or database credentials.

---

## 5. Quick Defensive & Hardening Checklist

* [ ] **Block Unmanaged Keys & HMAC Keys:** Enforce the **`iam.managed.disableServiceAccountKeyCreation`** Org Policy constraint (which disables both external SA JSON keys and Cloud Storage HMAC keys; enforced by default for organizations created on or after May 3, 2024).
* [ ] **Enforce Public Access Prevention on GCS:** Enable **`storage.publicAccessPrevention`** via Org Policy (and directly on sensitive buckets) to block `allUsers` and `allAuthenticatedUsers` grants. *(Remember: it overrides existing public grants rather than deleting them, so clean up stale bindings too.)*
* [ ] **Enable Uniform Bucket-Level Access:** Disable legacy object and bucket ACLs so permissions are managed solely through bucket-level Cloud IAM (and IAM Conditions).
* [ ] **Lock Down Metadata Endpoints & Scopes:** Keep legacy metadata endpoints disabled (`disable-legacy-endpoints=TRUE`), restrict VM access scopes to minimum needed APIs, and avoid storing secrets inside GCE startup scripts or Cloud Functions environment variables.
* [ ] **Rotate & Disable Old Secret Versions:** Store secrets in Secret Manager with least-privilege access, destroy obsolete secret versions after rotation, and strictly limit `iam.serviceAccounts.actAs`, `getAccessToken`, `secretmanager.versions.access`, and `cloudkms.cryptoKeyVersions.useToDecrypt`.
* [ ] **Retire Deprecated Services:** Migrate off **Cloud Deployment Manager** and legacy **Container Registry (GCR)** buckets to supported alternatives (e.g., **Artifact Registry** for container images), and audit CI/CD staging buckets.

---
