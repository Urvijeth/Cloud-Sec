# 🛠️ Cloud Security Posture Management (CSPM) & Governance Tools

> **Overview:** Open-source cloud security tools used to audit multi-cloud configurations, map attack surfaces, verify CIS compliance benchmarks, query cloud assets via SQL, and enforce automated remediation guardrails.

---
## 🔹 2. Prowler — Automated CIS Benchmark & Compliance Auditing

**What It Is:**  
**Prowler** is an open-source Cloud Security Posture Management (CSPM) tool designed to perform automated security assessments, auditing, incident response checks, and continuous compliance monitoring.

**Why It Is Used:**
* **Automated CIS Benchmark Verification:** Evaluates cloud environments against hundreds of pre-built checks aligned with **CIS (Center for Internet Security) Benchmarks** for AWS, Azure, GCP, and Kubernetes.
* **Multi-Framework Compliance Mapping:** Automatically maps technical findings to major regulatory standards including **PCI-DSS, HIPAA, GDPR, SOC 2, ISO 27001, and NIST 800-53**.
* **Actionable Remediation Guidance:** Flags specific misconfigurations (e.g., root account without MFA, unencrypted S3 buckets, overly permissive Security Groups) alongside exact CLI commands and documentation links to fix them.
* **SIEM & Security Hub Integration:** Exports findings in **JSON, CSV, HTML, and ASFF (AWS Security Finding Format)** for direct ingestion into AWS Security Hub or external SIEM pipelines.

---

## 🔹 3. ScoutSuite — Multi-Cloud Attack Surface & Posture Reporting

**What It Is:**  
**ScoutSuite** (developed by NCC Group) is an open-source multi-cloud security auditing tool that inspects cloud configurations via read-only API calls to assess an organization's overall security posture.

**Why It Is Used:**
* **Unified Multi-Cloud Attack Surface Report:** Aggregates configuration metadata across multiple cloud providers into a **single, portable, interactive HTML dashboard** that visually highlights high-risk exposures.
* **Non-Intrusive Read-Only Auditing:** Queries cloud management APIs without deploying agents or altering infrastructure, making it safe for production environments and external security audits.
* **Deep Visibility into Blind Spots:** Surfaces complex architectural weaknesses—such as orphaned network interfaces, overly broad IAM trust policies, exposed storage containers, and weak encryption settings—categorized by severity (*Danger* vs. *Warning*).
* **Offline Report Portability:** Once data is collected, the generated HTML report can be analyzed offline by auditors, penetration testers, or stakeholders without needing live console access.

---

## 🔹 4. Cloud Custodian (`c7n`) — YAML-Based Governance & Auto-Remediation

**What It Is:**  
**Cloud Custodian** (a CNCF project) is a stateless rules engine for managing public cloud accounts and resources using human-readable **YAML policy definitions**.

**Why It Is Used:**
* **Real-Time Auto-Remediation:** Goes beyond passive detection by automatically taking corrective actions when a rule is violated (e.g., revoking public access on an S3 bucket, terminating unapproved instances, or encrypting unencrypted volumes).
* **Declarative Governance as Code:** Security and governance rules are written in clean **YAML files**, allowing teams to version-control policies in Git and deploy them through CI/CD pipelines.
* **Event-Driven & Scheduled Enforcement:** Integrates natively with cloud event buses (such as **AWS CloudTrail + EventBridge / Lambda**, **Azure Event Grid**, and **GCP Eventarc**) to remediate drift within seconds of resource creation.
* **Unified Security, Tagging & FinOps:** Combines security guardrails, mandatory resource tagging enforcement, and cloud cost optimization (e.g., stopping idle dev instances off-hours) into a single toolset.

---

## 🔹 5. Steampipe — SQL-Powered Cloud Asset Querying

**What It Is:**  
**Steampipe** (created by Turbot) is an open-source, zero-ETL cloud asset inventory and query tool that translates live cloud provider APIs into relational **PostgreSQL tables**.

**Why It Is Used:**
* **Query Live APIs with Standard SQL:** Eliminates the need to write custom Python (`boto3`) or Bash scripts to inspect cloud resources—security engineers can run standard `SELECT`, `JOIN`, and `WHERE` SQL queries directly against AWS, GCP, and Azure APIs.
* **Cross-Account & Cross-Cloud Correlation:** Easily joins data across services and providers in one query (e.g., correlating IAM users without MFA against their active access keys and attached administrator policies).
* **Instant Threat Hunting & Incident Response:** Enables rapid ad-hoc investigation during incidents (e.g., finding every public IP, open port `22`, or specific IAM role across dozens of accounts in seconds).
* **Dashboard & Benchmark Mods:** Pairs with **Powerpipe** to run pre-built CIS, SOC 2, and NIST compliance benchmarks powered by SQL queries.

---

## 🔄 6. How These Four Tools Work Together in Practice

1. **Discover & Hunt (`Steampipe`):** Run ad-hoc SQL queries across AWS/GCP/Azure accounts to inventory assets and investigate specific exposure questions immediately.
2. **Audit Attack Surface (`ScoutSuite`):** Generate a visual, point-in-time multi-cloud posture report to identify architectural weaknesses and high-risk misconfigurations.
3. **Verify Compliance (`Prowler`):** Run automated CIS Benchmark and regulatory compliance scans to track posture scores and generate audit evidence.
4. **Enforce & Remediate (`Cloud Custodian`):** Deploy YAML policies to automatically block or fix recurring misconfigurations in real time so drift cannot persist.

---
