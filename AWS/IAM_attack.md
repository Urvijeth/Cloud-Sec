# AWS Cloud Security – Attack Vectors & Security Controls

This document covers AWS security fundamentals, common cloud
misconfigurations, privilege escalation, credential exposure,
and their corresponding security controls.

## Table of Contents

1. IAM Principals, Policies & Attack Surface
2. S3 Bucket Recon, Exposure & Exfiltration
3. High-Impact IAM Privilege Escalation
4. EC2 Attack Vectors: IMDSv1 vs IMDSv2
5. Secrets Manager, KMS & Vault Pillaging
6. Important Abbreviations

---

# 1. IAM Principals, Policies & Attack Surface

IAM (Identity and Access Management) is an AWS service
that controls who can access cloud resources and what
actions they can perform.

## 1.2 Long-Lived IAM Keys

Long-lived IAM keys are credentials used to access AWS
programmatically until disabled or deleted.

They consist of:

- Access Key ID: Typically starts with AKIA.
- Secret Access Key: Used to authenticate AWS requests.

### Security Risks

- Credentials exposed in GitHub repositories.
- Credentials exposed in CI/CD logs.
- Unauthorized access to AWS resources.
- Long-term access using compromised credentials.

### Prevention

- Avoid hardcoding credentials.
- Prefer temporary credentials.
- Rotate long-lived access keys when necessary.
- Apply the Principle of Least Privilege.

## 1.3 Temporary STS Tokens

STS (Security Token Service) provides temporary AWS
security credentials with an expiration time.

Temporary credentials consist of:

- Access Key ID: Typically starts with ASIA.
- Secret Access Key.
- Session Token.

### Security Risks

- Temporary credentials exposed through application memory.
- Credential exposure through insecure metadata access.
- Unauthorized access until credentials expire or are revoked.

### Prevention

- Enforce IMDSv2.
- Use short-lived sessions where appropriate.
- Restrict IAM role permissions.
- Monitor suspicious authentication activities.

## 1.4 Permissive Role Trusts

A trust policy defines which identities are allowed
to assume an IAM role.

Wildcard principals may create overly permissive
trust relationships.

### Security Risks

- Unauthorized external identities assuming roles.
- Cross-account unauthorized access.
- Privilege escalation.

### Prevention

- Specify trusted principals.
- Avoid unrestricted wildcard principals.
- Apply appropriate trust policy conditions.
- Regularly audit trust relationships.

## 1.5 Inline and Managed Policies

| Inline Policy | Managed Policy |
|---|---|
| Attached to a single IAM identity | Can be attached to multiple IAM identities |
| Not reusable across identities | Reusable |
| Customer-created | AWS-managed or customer-managed |

### Security Risks

- Excessive permissions.
- Unrestricted wildcard actions and resources.
- Unnecessary administrative privileges.

### Prevention

- Follow the Principle of Least Privilege (PoLP).
- Review IAM policies regularly.
- Remove unnecessary permissions.
- Restrict access to sensitive resources.

---

# 2. S3 Bucket Recon, Exposure & Exfiltration

S3 (Simple Storage Service) is an AWS object storage
service used to store files, backups, logs, images,
and application data.

- Bucket: A container used to store objects.
- Object: A file stored inside an S3 bucket.
- Reconnaissance: Gathering information about a target.
- Exposure: Sensitive information becoming accessible
  to unauthorized users.
- Exfiltration: Unauthorized extraction or transfer of data.

## 2.1 Unauthenticated Bucket Brute-Forcing

Attackers attempt to discover S3 buckets by guessing
possible bucket names without AWS credentials.

DNS and HTTP responses may reveal information about
bucket existence and accessibility.

### Security Risks

- Discovery of exposed S3 buckets.
- Unauthorized access to confidential files.
- Exposure of application data and backups.

### Prevention

- Enable S3 Block Public Access.
- Configure restrictive bucket policies.
- Regularly audit bucket permissions.

## 2.2 AllUsers vs AuthenticatedUsers ACLs

ACL (Access Control List) defines access permissions
for S3 buckets and objects.

| ACL Group | Description |
|---|---|
| AllUsers | Anyone on the internet, including unauthenticated users |
| AuthenticatedUsers | Any authenticated AWS account, not just organizational users |

### Security Risks

- Unintentional public access.
- Unauthorized access by external AWS accounts.
- Sensitive data exposure.

### Prevention

- Disable ACLs where possible.
- Enable S3 Block Public Access.
- Use restrictive IAM and bucket policies.

## 2.3 Terraform State & Backup Pillaging

Terraform is an Infrastructure as Code (IaC) tool
used to create and manage cloud infrastructure.

Terraform stores infrastructure information in
a state file called terraform.tfstate.

State files may contain:

- Database passwords.
- API keys.
- Infrastructure configurations.
- Access credentials.

### Security Risks

- Exposure of sensitive Terraform state files.
- Credential leakage through public backups.
- Disclosure of infrastructure information.

### Prevention

- Encrypt Terraform state files.
- Restrict access to state storage.
- Avoid committing state files to GitHub.
- Secure backup storage.

## 2.4 S3 Object Version Mining

S3 Versioning allows multiple versions of an object
to be stored inside a bucket.

Example:

- Version 1: Configuration file containing a password.
- Version 2: Configuration file with the password removed.

The previous version may still contain sensitive information.

### Security Risks

- Exposure of historical credentials.
- Access to previously deleted sensitive information.

### Prevention

- Restrict access to historical object versions.
- Configure appropriate lifecycle policies.
- Rotate or revoke exposed credentials.

---

# 3. High-Impact IAM Privilege Escalation

Privilege Escalation (PrivEsc) is an attack in which
a user gains higher permissions than originally assigned
by exploiting vulnerabilities or misconfigurations.

## 3.1 iam:PassRole + Compute

iam:PassRole allows an authorized identity to pass
an IAM role to an AWS service such as EC2 or Lambda.

### Security Risks

- Indirect access to highly privileged roles.
- Unauthorized access to cloud resources.
- Privilege escalation through compute services.

### Prevention

- Restrict which IAM roles users can pass.
- Apply least privilege to compute permissions.
- Monitor role assignments to AWS services.

## 3.2 iam:CreatePolicyVersion

This permission allows an identity to create a new
version of a customer-managed IAM policy.

### Security Risks

- Unauthorized modification of IAM permissions.
- Escalation to administrative privileges when a
  more permissive policy version becomes active.

### Prevention

- Restrict policy modification permissions.
- Monitor IAM policy version changes.
- Regularly audit customer-managed policies.

## 3.3 iam:UpdateAssumeRolePolicy

This permission allows an identity to modify
an IAM role's trust policy.

### Security Risks

- Unauthorized modification of trust relationships.
- Unintended identities assuming privileged roles.
- Privilege escalation.

### Prevention

- Restrict trust policy modification permissions.
- Audit IAM role trust relationships.
- Specify trusted principals.

## 3.4 sts:AssumeRole Chaining

sts:AssumeRole allows an authorized identity to
temporarily obtain the permissions of another IAM role.

Role chaining means using one assumed role to assume
another role.

### Security Risks

- Unauthorized cross-account access.
- Lateral movement between AWS accounts.
- Potential privilege escalation.

Lateral Movement: Moving from one compromised identity,
system, or account to another.

### Prevention

- Restrict cross-account trust relationships.
- Apply least privilege to role assumption permissions.
- Monitor role assumption using AWS CloudTrail.

## Privilege Escalation Summary

| Permission | Purpose | Security Risk |
|---|---|---|
| iam:PassRole | Pass roles to AWS services | Indirect privilege escalation |
| iam:CreatePolicyVersion | Create policy versions | Permission escalation |
| iam:UpdateAssumeRolePolicy | Modify role trust policies | Unauthorized role assumption |
| sts:AssumeRole | Obtain temporary role credentials | Lateral movement and privilege escalation |

These permissions are legitimate AWS features.
Security risks arise when they are excessively granted
or misconfigured.

---

# 4. EC2 Attack Vectors: IMDSv1 vs IMDSv2

EC2 (Elastic Compute Cloud) is an AWS service that
provides virtual servers in the cloud.

IMDS (Instance Metadata Service) allows an EC2 instance
to retrieve information about itself.

IMDS provides information such as:

- Instance ID.
- IP address.
- IAM role information.
- Temporary security credentials.
- Instance configuration and user data.

IMDS Link-Local IP Address: 169.254.169.254

## 4.1 IMDSv1 and Instance Abuse

IMDSv1 uses HTTP GET requests without requiring
a session token.

### SSRF Attack

SSRF (Server-Side Request Forgery) is a vulnerability
that allows an attacker to cause a server to make
unintended requests.

Security Risks:

- Unauthorized access to instance metadata.
- Exposure of temporary IAM credentials.
- Unauthorized access to AWS resources.

Prevention:

- Enforce IMDSv2.
- Prevent SSRF vulnerabilities.
- Restrict IAM role permissions.

### User Data Secrets

User data contains startup scripts used to configure
EC2 instances automatically.

Security Risks:

- Hardcoded passwords in startup scripts.
- Exposure of API keys and credentials.

Prevention:

- Avoid storing credentials in user data.
- Use AWS Secrets Manager.

### Public EBS Snapshots

EBS (Elastic Block Store) provides virtual disk
storage for EC2 instances.

An EBS snapshot is a point-in-time backup of an
EBS volume.

Security Risks:

- Exposure of sensitive files.
- Unauthorized access to application data.
- Credential leakage through public snapshots.

Prevention:

- Block public snapshot sharing.
- Encrypt EBS volumes and snapshots.
- Restrict snapshot permissions.

### SSM Agent Takeover

SSM (AWS Systems Manager) allows administrators
to remotely manage EC2 instances.

ssm:SendCommand is a permission used to execute
commands on managed instances.

Security Risks:

- Unauthorized remote command execution.
- Elevated system access.
- Instance compromise.

Prevention:

- Restrict SSM permissions.
- Monitor command execution activities.
- Apply the Principle of Least Privilege.

## 4.2 IMDSv2 Session Controls

IMDSv2 provides additional security by requiring
a session token before accessing instance metadata.

### PUT Token Requirement

- A PUT request is used to obtain a session token.
- Metadata requests require a valid token.
- The token is provided through the
  X-aws-ec2-metadata-token HTTP header.

### Protection Against Classic SSRF

IMDSv2 helps prevent traditional GET-only SSRF attacks
because a valid session token is required.

### RCE Still Compromises

RCE (Remote Code Execution) allows an attacker
to execute code on a compromised system.

IMDSv2 does not guarantee protection when an attacker
already has sufficient code execution access
inside the EC2 instance.

### Container Hop Limit

The hop limit controls how far an IMDSv2 token
response can travel across network hops.

Security Risks:

- Containers may gain access to host instance metadata.
- Exposure of host IAM role credentials.

Prevention:

- Configure the minimum required hop limit.
- Restrict container access to IMDS.
- Apply least privilege to instance roles.

## 4.3 IMDSv1 vs IMDSv2

| Feature | IMDSv1 | IMDSv2 |
|---|---|---|
| Session Token | Not required | Required |
| HTTP Methods | GET | PUT and GET |
| Session-Based Access | No | Yes |
| SSRF Protection | Weak | Improved |
| Protection Against RCE | No | Not guaranteed |
| Recommended | No | Yes |

IMDSv2 reduces credential exposure through SSRF,
but does not eliminate all EC2 security risks.

---

# 5. Secrets Manager, KMS & Vault Pillaging

This topic focuses on the exposure of sensitive
application credentials and misuse of encryption
permissions after a cloud environment is compromised.

- Post-Exploitation: Activities performed after
  gaining initial access to a system.
- Secrets: Sensitive information such as passwords,
  API keys, and access tokens.
- Vault Pillaging: Unauthorized extraction of secrets
  from secure storage systems.

## 5.1 AWS Secrets Manager

AWS Secrets Manager is a service used to securely
store, retrieve, and rotate sensitive credentials.

It stores:

- Database passwords.
- API keys.
- Application credentials.
- Access tokens.

secretsmanager:GetSecretValue is an IAM permission
that allows an authorized identity to retrieve
stored secrets.

### Security Risks

- Unauthorized access to production database passwords.
- Exposure of application credentials.
- Excessive secret retrieval permissions.

### Prevention

- Apply the Principle of Least Privilege.
- Enable automatic secret rotation where supported.
- Restrict secret retrieval permissions.
- Monitor access using AWS CloudTrail.

## 5.2 SSM Parameter Store

SSM Parameter Store is used to store application
configurations and sensitive information.

### Parameter Types

| Type | Description |
|---|---|
| String | Normal text and configuration values |
| StringList | Comma-separated values |
| SecureString | Sensitive values encrypted using KMS |

### Security Risks

- Excessive parameter access permissions.
- Unauthorized decryption of sensitive values.
- Exposure of application configurations.

### Prevention

- Use SecureString for sensitive parameters.
- Restrict parameter access using IAM policies.
- Configure appropriate KMS keys.
- Monitor parameter access activities.

## 5.3 Lambda Environment Variables

AWS Lambda is a serverless computing service that
executes code without requiring server management.

Environment variables store configuration information
required by applications.

Examples:

- Database hostname.
- Database username.
- Application configuration values.

### Security Risks

- Hardcoded passwords in environment variables.
- Exposure of API keys.
- Unauthorized access to sensitive function configurations.

### Prevention

- Store credentials in AWS Secrets Manager.
- Restrict Lambda configuration access.
- Avoid hardcoding sensitive information.
- Apply least privilege to Lambda execution roles.

## 5.4 Cross-Account KMS Decrypt

KMS (Key Management Service) is an AWS service used
to create and manage cryptographic keys for encrypting
and decrypting data.

### Basic Encryption Process

Original Data
    |
    v
Encryption using a KMS-managed key
    |
    v
Encrypted Data
    |
    v
Authorized Decryption
    |
    v
Original Data

Cross-account decryption means allowing an authorized
identity from another AWS account to use a KMS key
for decryption.

### Security Risks

- Misconfigured KMS key policies.
- Excessive cross-account permissions.
- Unauthorized decryption of sensitive data.
- Exposure of shared encrypted snapshots.

### Prevention

- Restrict KMS key policies.
- Audit cross-account permissions.
- Monitor KMS decryption activities.
- Apply the Principle of Least Privilege.

Sharing an encrypted snapshot alone does not
automatically grant decryption access. Appropriate
KMS key policies and permissions are also required.

## Secrets Management Summary

| Service | Purpose | Security Risk |
|---|---|---|
| Secrets Manager | Store and rotate credentials | Credential theft |
| SSM Parameter Store | Store configurations and secrets | Sensitive parameter exposure |
| Lambda Environment Variables | Store application configurations | Hardcoded credential exposure |
| KMS | Manage cryptographic keys | Unauthorized decryption |

---

# 6. Important Abbreviations

| Abbreviation | Full Form |
|---|---|
| STS | Security Token Service |
| EC2 | Elastic Compute Cloud |
| S3 | Simple Storage Service |
| EBS | Elastic Block Store |
| IMDS | Instance Metadata Service |
| SSRF | Server-Side Request Forgery |
| RCE | Remote Code Execution |
| SSM | AWS Systems Manager |
| KMS | Key Management Service |
| RDS | Relational Database Service |
| CI/CD | Continuous Integration / Continuous Delivery or Deployment |
| PoLP | Principle of Least Privilege |
| SCP | Service Control Policy |
| PrivEsc | Privilege Escalation |

Note: AKIA and ASIA are AWS access key ID prefixes,
not abbreviations with official full forms.

---
