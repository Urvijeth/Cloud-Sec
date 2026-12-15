# AWS Architecture & IAM Components

> **Course Notes & Reference Guide** covering **AWS Identity and Access Management (IAM)** architecture — including credential types, IAM Users, Groups, Roles, JSON Policy anatomy, Policy Evaluation Logic, and IAM security hardening best practices.

---

## 🔑  Types of AWS Credentials

AWS authentication relies on two primary categories of credentials depending on whether access is persistent or temporary:

```text
                           [ AWS Credentials ]
                                    │
                 ┌──────────────────┴──────────────────┐
                 ▼                                     ▼
     [ Long-Term Credentials ]             [ Short-Term Credentials ]
        (Persistent / Static)               (Temporary / Dynamic via STS)
                 │                                     │
        ┌────────┴────────┐                            ▼
        ▼                 ▼                  [ Console / CLI / SDK ]
 [ GUI / Console ]  [ CLI / SDK ]            • Access Key ID
 • IAM Username     • Access Key ID          • Secret Access Key
   & Password       • Secret Access Key      • Session Token (Auto-expires)
 • Identity Center
   Username & Pass
```

### Comparison: Long-Term vs. Short-Term Credentials

| Credential Type | Components | Lifetime & Storage | Security Risk & Best Practice |
| :--- | :--- | :--- | :--- |
| **Long-Term (Console / GUI)** | IAM Username + Password (or IAM Identity Center SSO credentials) | Valid until manually changed or rotated | Must be protected with **MFA**; never use the AWS **Root User** for daily tasks. |
| **Long-Term (Programmatic)** | `Access Key ID` + `Secret Access Key` | Valid indefinitely until rotated or revoked | **High risk if leaked** in Git repos or code; avoid static keys in favor of IAM Roles. |
| **Short-Term (Temporary / STS)** | `Access Key ID` + `Secret Access Key` + `Session Token` | Temporary (typically **15 mins to 12 hours**) issued by **AWS STS** | **Recommended standard**—automatically expires and eliminates hardcoded secrets. |

---

## 🏛️  AWS IAM Architecture Overview

**AWS Identity and Access Management (IAM)** is a global AWS service used to securely control **who** (Authentication) can access **which** AWS resources and under **what conditions** (Authorization).

```text
                        ┌───────────────────┐
                        │      AWS IAM      │
                        └─────────┬─────────┘
                 ┌────────────────┼────────────────┐
                 ▼                ▼                ▼
           [ IAM Users ]    [ IAM Groups ]   [ IAM Roles ] ──(Assumed By)──► [ AWS Services ]
                 │                │                │                         (EC2, S3, Lambda)
                 └────────────────┼────────────────┘
                                  ▼
                         [ IAM Policy (JSON) ]
                      (Effect • Action • Resource)
```

* **Authentication (*AuthN*):** Verifies the identity of a principal using credentials (passwords, MFA tokens, access keys, or STS session tokens).
* **Authorization (*AuthZ*):** Evaluates attached IAM policies to determine whether an authenticated request is **Allowed** or **Denied**.
* **Auditability:** Every IAM authentication event and API call is recorded in **AWS CloudTrail** for monitoring and forensic investigation.

---

## 👤 AWS IAM Users

An **IAM User** is a persistent entity created within an AWS account that represents a single person or legacy application requiring dedicated credentials.

### Key Characteristics
* **Unique Identity:** Assigned a unique username, Amazon Resource Name (`ARN`), and dedicated security credentials.
* **No Default Permissions:** Newly created IAM users start with **zero permissions** (implicit deny) until policies or group memberships are assigned.
* **Trackable Activity:** Every console sign-in and API call is logged in **AWS CloudTrail** under that user's ARN.

### Types of IAM Users & Access Methods
* **Human Users:** Real people such as administrators, developers, security analysts, and contractors.
* **Federated Users:** External identities authenticated via an external Identity Provider (**IdP**) using **SAML 2.0**, **OIDC**, or **Active Directory** (via AWS IAM Identity Center).
* **Access Methods:**
  1. **AWS Management Console:** Browser-based GUI login via username, password, and MFA.
  2. **AWS CLI:** Command-line access using IAM Identity Center SSO (recommended) or static access keys.
  3. **AWS SDKs:** Programmatic API calls from applications written in Python (`boto3`), Go, Java, Node.js, etc.

### IAM User Lifecycle
1. **Create:** Provision the user, configure initial credentials (console password or access keys), and assign groups/policies.
2. **Manage:** Enforce MFA, review least-privilege permissions, rotate access keys regularly, and monitor CloudTrail logs.
3. **Deactivate:** Immediately disable console passwords and deactivate access keys when access is temporarily unneeded (e.g., extended leave or project pause).
4. **Delete:** Permanently remove the IAM user and clean up orphaned credentials upon offboarding.

---

## 👥 AWS IAM Groups

An **IAM Group** is a logical collection of IAM users that share similar job functions and access requirements (e.g., `Developers`, `SecurityAuditors`, `SysAdmins`).

### How IAM Groups Work
* You attach one or more **IAM Policies** directly to the group—every IAM user added to that group automatically inherits those permissions.
* **Example (`dev-access` Group):** Instead of attaching `S3: ReadWrite`, `EC2: Full Access`, and `CloudWatch: ReadOnly` separately to Alice, Bob, and Charlie, you attach those policies once to the `Developer Group` and add all three users.

### Key Benefits & Constraints
* **Centralized Management:** Update permissions in a single place to affect an entire team simultaneously.
* **Enforces Least Privilege & Separation of Duties:** Prevents permission creep and reduces the risk of misconfiguring individual user policies.
* **Important Rules:**
  * Groups can **only contain IAM Users** (groups **cannot** be nested inside other groups).
  * An IAM Group is **not a true principal**—it cannot be referenced as a `Principal` inside a resource-based policy (like an S3 Bucket Policy).

---

## 🎭 AWS IAM Roles

An **IAM Role** is a trusted identity with defined permissions that does **not** have permanent credentials (no password or static access keys). Instead, it is **assumed** dynamically by trusted principals to obtain **short-term temporary credentials** via **AWS STS (`AssumeRole`)**.

### How an IAM Role Works
Every IAM Role consists of two distinct policy components:
1. **Trust Policy (Resource-Based):** Defines **who** is allowed to assume the role (e.g., an EC2 service, an IAM user, another AWS account, or an OIDC provider).
2. **Permissions Policy (Identity-Based):** Defines **what** the assumed role is allowed to do once assumed (e.g., read objects from a specific S3 bucket).

```text
[ Trusted Principal ] ──(sts:AssumeRole)──► [ IAM Role ] ──(Temporary STS Token)──► [ AWS Resources ]
 (EC2, Lambda, User,                       (Trust + Perms)                          (S3, RDS, DynamoDB)
  Cross-Account, SSO)
```

### Four Primary Types of IAM Roles

| Role Type | Trusted Principal | Common Use Case |
| :--- | :--- | :--- |
| **Service Role** | AWS Services (`ec2.amazonaws.com`, `lambda.amazonaws.com`) | Allows EC2 instances, Lambda functions, or ECS tasks to call other AWS APIs securely. |
| **Cross-Account Role** | Another AWS Account (Organization, partner, or third-party) | Grants centralized security/audit accounts read access to workload accounts without creating duplicate users. |
| **Identity Provider (IdP) Role** | External Enterprise IdP (Okta, Microsoft Entra ID, Google) | Enables corporate Single Sign-On (SSO) using **SAML 2.0** or **OIDC** federation. |
| **Web Identity Role** | Mobile or Web App Users (Amazon Cognito, Login with Amazon, Google) | Lets mobile/web app end-users access temporary AWS resources directly without backend proxies. |

---

## 🧩 Types of IAM Policies

| Policy Type | Where It Is Attached | Primary Purpose & Example |
| :--- | :--- | :--- |
| **Identity-Based Policy** | Attached to **IAM Users, Groups, or Roles** | Defines *what that identity can do*. Includes **AWS Managed**, **Customer Managed**, and **Inline** policies. |
| **Resource-Based Policy** | Attached directly to an **AWS Resource** | Defines *who can access that resource* (includes a `Principal` element). Examples: **S3 Bucket Policy**, **KMS Key Policy**, **Lambda Resource Policy**. |
| **Permissions Boundary** | Attached to an **IAM User or Role** | Sets the **maximum ceiling** of permissions an identity can ever have—even if an attached identity policy grants broader access. Common in delegated admin workflows. |
| **Service Control Policy (SCP)** | Attached to **AWS Organizations Root, OUs, or Accounts** | Organization-wide governance guardrails restricting maximum available actions across multiple AWS accounts (e.g., blocking `cloudtrail:StopLogging`). |

---

## ⚖️  IAM Policy Evaluation Logic

Whenever any principal makes an API request in AWS, the IAM enforcement engine evaluates all applicable policies in a strict sequence:

```text
[ 1. Receive Request ] ──► [ 2. Gather All Policies ] ──► [ 3. Evaluate Rules ] ──► [ 4. Final Decision ]
 (Who, What, Resource,      (SCPs, Resource Policies,      (Explicit Deny?           (Allow or Deny)
  Request Context)           Boundaries, Identity)          Explicit Allow?)
```
---