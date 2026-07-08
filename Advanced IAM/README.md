# 🔐 Advanced IAM — Complete Reference Guide

<div align="center">

![AWS](https://img.shields.io/badge/AWS-Advanced%20IAM-orange?style=for-the-badge&logo=amazonaws)
![Organizations](https://img.shields.io/badge/Organizations-Multi--Account-blue?style=for-the-badge)
![SCP](https://img.shields.io/badge/SCP-Governance-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Comprehensive-success?style=for-the-badge)

### ⚡ AWS Organizations, IAM Policies, Identity Center, Directory Services & Control Tower Blueprint

*A deep-dive reference covering AWS Organizations, SCPs, IAM Conditions, Permission Boundaries, Policy Evaluation Logic, IAM Identity Center, Directory Services, and AWS Control Tower.*

</div>

---

## 📖 Overview

This document covers the advanced IAM and governance stack — from managing multiple AWS accounts with Organizations and SCPs, to fine-grained IAM conditions, permission boundaries, policy evaluation logic, Single Sign-On with IAM Identity Center, Active Directory integration, and compliance automation with Control Tower.

---

## 📑 Table of Contents

| # | Section |
|---|---|
| 1 | [AWS Organizations Overview](#-1-aws-organizations-overview) |
| 2 | [Organizations — Structure & OUs](#-2-aws-organizations--structure--ous) |
| 3 | [Organizations — Advantages & SCPs](#-3-aws-organizations--advantages--scps) |
| 4 | [SCP Hierarchy Example](#-4-scp-hierarchy-example) |
| 5 | [SCP Blocklist & Allowlist Strategies](#-5-scp-examples--blocklist-and-allowlist-strategies) |
| 6 | [AWS Organizations — Tag Policies](#-6-aws-organizations--tag-policies) |
| 7 | [IAM Conditions](#-7-iam-conditions) |
| 8 | [IAM for S3](#-8-iam-for-s3) |
| 9 | [Resource Policies & aws:PrincipalOrgID](#-9-resource-policies--awsprincipalorgid) |
| 10 | [IAM Roles vs Resource-Based Policies](#-10-iam-roles-vs-resource-based-policies-cross-account) |
| 11 | [Amazon EventBridge — Security](#-11-amazon-eventbridge--security) |
| 12 | [IAM Permission Boundaries](#-12-iam-permission-boundaries) |
| 13 | [Permission Boundaries vs SCPs](#-13-iam-permission-boundaries-vs-scps) |
| 14 | [IAM Policy Evaluation Logic](#-14-iam-policy-evaluation-logic) |
| 15 | [Example IAM Policy — Deny Override](#-15-example-iam-policy--deny-override-rule) |
| 16 | [AWS IAM Identity Center](#-16-aws-iam-identity-center) |
| 17 | [IAM Identity Center — Architecture](#-17-iam-identity-center--architecture) |
| 18 | [IAM Identity Center — Fine-Grained Permissions](#-18-iam-identity-center--fine-grained-permissions--abac) |
| 19 | [AWS Directory Services](#-19-aws-directory-services) |
| 20 | [IAM Identity Center — Active Directory Setup](#-20-iam-identity-center--active-directory-setup) |
| 21 | [AWS Control Tower](#-21-aws-control-tower) |
| 22 | [Control Tower — Guardrails](#-22-aws-control-tower--guardrails) |
| 23 | [Exam Traps & Scenario Analysis](#-23-certification-exam-traps--scenario-analysis) |
| 24 | [Production Best Practices](#-24-production-best-practices) |
| 25 | [High-Frequency Exam Facts](#-25-high-frequency-exam-facts) |

---

## 🏢 1. AWS Organizations Overview

**AWS Organizations** is a global service that lets you manage **multiple AWS accounts** from a single management point.

![AWS Organizations](assets/AWS%20Organizations.png)

| Property | Detail |
| --- | --- |
| **Management Account** | The main/root account — has full control, SCPs do not apply to it |
| **Member Accounts** | All other accounts — can only belong to **one** organization |
| **Billing** | **Consolidated Billing** — single payment method across all accounts |
| **Cost Benefits** | Volume discounts aggregated across accounts (EC2, S3, etc.) |
| **Savings Plans** | Shared Reserved Instances and Savings Plans discounts across accounts |
| **Automation** | API available to automate AWS account creation |

> **Exam Tip:** The Management Account is **never** restricted by SCPs — it always retains full administrator permissions.

---

## 🌲 2. AWS Organizations — Structure & OUs

**Organizational Units (OUs)** allow you to group accounts into a hierarchy for easier policy management.

![Organizational Units (OU) - Examples](assets/Organizational%20Units%20(OU)%20-%20Examples.png)

```
  Root OU
  └── Management Account
      ├── Business Unit OUs
      │     ├── Sales OU       → member accounts
      │     ├── Retail OU      → member accounts
      │     └── Finance OU     → member accounts
      ├── Environmental OUs
      │     ├── Prod OU        → member accounts
      │     ├── Dev OU         → member accounts
      │     └── Test OU        → member accounts
      └── Project-Based OUs
            ├── Project 1 OU   → member accounts
            ├── Project 2 OU   → member accounts
            └── Project 3 OU   → member accounts
```

> **Key Rule:** Policies applied to an OU cascade down to **all** accounts and child OUs beneath it.

---

## 🛡️ 3. AWS Organizations — Advantages & SCPs

### Advantages of Multi-Account Strategy

- Use **multiple accounts** instead of multiple VPCs in one account for stronger isolation
- Apply **tagging standards** across accounts for billing attribution
- Enable **CloudTrail** on all accounts and send logs to a central S3 account
- Send **CloudWatch Logs** to a central logging account
- Establish **Cross Account Roles** for admin purposes across accounts

### Service Control Policies (SCPs)

**SCPs** are IAM-like policies applied at the **OU or Account level** to restrict what Users and Roles can do — even if their own IAM policies allow it.

| Property | Detail |
| --- | --- |
| **Applies to** | Users and Roles in member accounts |
| **Does NOT apply to** | The **Management Account** (always has full power) |
| **Default behavior** | SCPs do **not allow anything by default** — like IAM, an explicit Allow is required |
| **Evaluation** | Must have an explicit Allow from Root → through each OU → to the target account |

> **Think of SCPs as a guardrail** — they define the maximum permissions an account can have, but the actual permissions still require IAM policies to grant them.

---

## 📊 4. SCP Hierarchy Example

![SCP Hierarchy](assets/SCP%20Hierarchy.png)

| Account | Effective Permissions |
| --- | --- |
| **Management Account** | Can do **anything** — SCPs never apply |
| **Account A** | Can do anything **EXCEPT S3** (Deny from Sandbox OU) **AND EXCEPT EC2** (explicit Deny) |
| **Account B & C** | Can do anything **EXCEPT S3** (Deny from Sandbox OU) |
| **Account D** | Can access **EC2** only |
| **Prod OU / Account E & F** | Can do **anything** (no restrictive SCPs in path) |

```
  Root OU  (FullAWSAccess SCP)
  │
  ├── Management Account  → ✅ Anything (SCPs don't apply)
  │
  ├── Sandbox OU  (Deny S3)
  │     ├── Account A  (Deny EC2)  → ✅ Everything EXCEPT S3 + EC2
  │     └── Account B, C           → ✅ Everything EXCEPT S3
  │
  ├── Dev OU  (Deny EC2)
  │     └── Account D  (Allow EC2) → ✅ EC2 only (Deny from parent wins)
  │
  └── Prod OU  (no extra SCP)
        └── Account E, F           → ✅ Anything
```

---

## 🔒 5. SCP Examples — Blocklist and Allowlist Strategies

![SCP Examples Blocklist and Allowlist strategies](assets/SCP%20Examples%20Blocklist%20and%20Allowlist%20strategies.png)

### Blocklist Strategy (Default Allow + Explicit Deny)

```json
{
  "Effect": "Allow",
  "Action": "*",
  "Resource": "*"
},
{
  "Effect": "Deny",
  "Action": "dynamodb:*",
  "Resource": "*"
}
```
**Result:** Everything is allowed EXCEPT DynamoDB. Easier to maintain — just add Deny statements for what you want to block.

### Allowlist Strategy (Default Deny + Explicit Allow)

```json
{
  "Effect": "Allow",
  "Action": ["ec2:*", "cloudwatch:*"],
  "Resource": "*"
}
```
**Result:** ONLY EC2 and CloudWatch are allowed. More restrictive — nothing works unless explicitly listed.

| Strategy | When to Use |
| --- | --- |
| **Blocklist** | Most permissions allowed; block a few specific services |
| **Allowlist** | Strict environment; only a known set of services permitted |

---

## 🏷️ 6. AWS Organizations — Tag Policies

**Tag Policies** help you **standardize tags** across all resources in your AWS Organization.

| Feature | Detail |
| --- | --- |
| **Purpose** | Enforce consistent tagging across all accounts and resources |
| **Define** | Specify tag keys and their allowed values |
| **Audit** | Generate reports listing all tagged/non-compliant resources |
| **Integration** | Works with **AWS Cost Allocation Tags** and **Attribute-Based Access Control (ABAC)** |
| **Enforcement** | Prevents non-compliant tagging operations on specified services |
| **Monitoring** | Use **EventBridge** to monitor and alert on non-compliant tag events |

> **Note:** Tag Policies have **no effect on resources that have no tags** — they only apply when a tag operation is attempted.

---

## 🎯 7. IAM Conditions

IAM Conditions let you add **context-based restrictions** to your IAM policies — making them trigger only when specific conditions are met.

![IAM Conditions1](assets/IAM%20Conditions1.png)

![IAM Conditions2](assets/IAM%20Conditions2.png)

| Condition Key | Purpose | Example Use |
| --- | --- | --- |
| **`aws:SourceIp`** | Restrict by client IP address | Allow API calls only from your corporate IP range |
| **`aws:RequestedRegion`** | Restrict by AWS region | Allow actions only in `eu-central-1` and `eu-west-1` |
| **`ec2:ResourceTag`** | Restrict by resource tag | Allow start/stop only on instances tagged `Project=DataAnalytics` |
| **`aws:MultiFactorAuthPresent`** | Require MFA | Deny stopping/terminating EC2 if MFA is not present |

### Example: Enforcing MFA for Sensitive Actions

```json
{
  "Effect": "Deny",
  "Action": ["ec2:StopInstances", "ec2:TerminateInstances"],
  "Resource": "*",
  "Condition": {
    "BoolIfExists": {
      "aws:MultiFactorAuthPresent": "false"
    }
  }
}
```

---

## 🪣 8. IAM for S3

S3 permissions operate at **two distinct levels** — bucket-level and object-level — and each requires a **different ARN format**.

![IAM for S3](assets/IAM%20for%20S3.png)

| Permission | ARN Format | Applies To |
| --- | --- | --- |
| **`s3:ListBucket`** | `arn:aws:s3:::test` | Bucket level — lists objects in the bucket |
| **`s3:GetObject`** | `arn:aws:s3:::test/*` | Object level — read individual objects |
| **`s3:PutObject`** | `arn:aws:s3:::test/*` | Object level — upload/write objects |
| **`s3:DeleteObject`** | `arn:aws:s3:::test/*` | Object level — delete individual objects |

> **Common Mistake:** Using the bucket ARN (`arn:aws:s3:::test`) for object-level permissions like `GetObject` will **fail**. Object permissions require the `/*` wildcard suffix.

---

## 🌐 9. Resource Policies & `aws:PrincipalOrgID`

**`aws:PrincipalOrgID`** is a condition key you can use in **any resource policy** to restrict access exclusively to accounts that belong to your AWS Organization.

![Resource Policies & awsPrincipalOrgID](assets/Resource%20Policies%20%26%20awsPrincipalOrgID.png)

```json
{
  "Effect": "Allow",
  "Principal": "*",
  "Action": "s3:PutObject",
  "Resource": "arn:aws:s3:::my-bucket/*",
  "Condition": {
    "StringEquals": {
      "aws:PrincipalOrgID": ["o-yyyyyyyyyy"]
    }
  }
}
```

**Result:** Only principals from accounts within the organization `o-yyyyyyyyyy` can write to this bucket. All external AWS accounts — even with valid credentials — are denied.

> **Use Case:** Centralized logging or data lake buckets that should only accept data from your own organization's accounts.

---

## 🔄 10. IAM Roles vs Resource-Based Policies (Cross Account)

Two patterns exist for cross-account access. They have fundamentally different permission behaviors.

![IAM Roles vs Resource Based Policies](assets/IAM%20Roles%20vs%20Resource%20Based%20Policies.png)

### Pattern 1: IAM Role (Proxy Method)

```
  User in Account A
        │  Assumes Role in Account B
        ▼
  [ Role in Account B ]
        │  User GIVES UP Account A permissions
        │  User TAKES ON Account B Role permissions
        ▼
  Resource in Account B
```

- The user **gives up their original permissions** and assumes the role's permissions
- Works for any resource type

### Pattern 2: Resource-Based Policy (Direct Method)

```
  User in Account A
        │  Access granted by bucket policy in Account B
        ▼
  [ S3 Bucket in Account B ]
        │  User KEEPS Account A permissions
        │  ALSO gets access granted by the bucket policy
        ▼
  Can access Account A AND Account B resources simultaneously
```

- The principal **does NOT give up their own permissions**
- Supported by: S3 buckets, SNS topics, SQS queues, Lambda, etc.

### When to Use Which

| Scenario | Pattern |
| --- | --- |
| Scan DynamoDB in Account A + write to S3 in Account B at the same time | **Resource-Based Policy** (keeps both sets of permissions) |
| User only needs to operate in Account B context | **IAM Role** |
| Resource doesn't support resource-based policies | **IAM Role** |

---

## ⚡ 11. Amazon EventBridge — Security

When an EventBridge rule triggers a target, it needs **permissions to invoke that target**. The method depends on the target type.

| Target Type | Permission Method | Example |
| --- | --- | --- |
| **Lambda, SNS, SQS, S3, API Gateway** | **Resource-based policy** | Lambda resource policy: `Allow EventBridge to invoke` |
| **EC2 Auto Scaling, SSM Run Command, ECS Tasks** | **IAM Role** | EventBridge assumes a role that has permissions to call the target |

```
  EventBridge Rule triggers
        │
        ├── Lambda Function    → Resource-based policy on Lambda
        ├── SNS Topic          → Resource-based policy on SNS
        ├── SQS Queue          → Resource-based policy on SQS
        │
        └── EC2 Auto Scaling   → IAM Role (EventBridge assumes it)
            ECS Task           → IAM Role
            SSM Run Command    → IAM Role
```

---

## 🚧 12. IAM Permission Boundaries

**IAM Permission Boundaries** set the **maximum permissions** an IAM user or role can ever receive — regardless of what their identity policies grant.

| Property | Detail |
| --- | --- |
| **Applies to** | Users and Roles only — **NOT groups** |
| **Function** | Defines an upper ceiling of allowed permissions |
| **Result** | Effective permissions = **intersection** of boundary + identity policy |
| **Managed via** | AWS Managed Policy or Customer Managed Policy |

### How the Intersection Works

```
  IAM Permission Boundary allows:  S3, CloudWatch, EC2
  Identity-based Policy allows:    IAM actions

  Effective Permissions:
  ┌──────────────────────────┐     ┌──────────────────────────┐
  │  Boundary                │  ∩  │  Identity Policy         │
  │  S3, CloudWatch, EC2     │     │  IAM actions             │
  └──────────────────────────┘     └──────────────────────────┘
                    │
                    ▼
         Result: NO PERMISSIONS
         (IAM actions not in boundary; S3/EC2 not in identity policy)
```

### Use Cases

- **Delegate to non-admins:** Let a team lead create IAM users, but only within their own permission boundary
- **Developer self-service:** Developers can assign policies to themselves — but cannot escalate beyond their boundary
- **Single user restriction:** Restrict one specific user without touching the whole account (use boundary instead of SCPs)

---

## 📐 13. IAM Permission Boundaries vs. SCPs

All three layers must agree for a permission to be **effective**.

```
  Effective Permissions = intersection of ALL three:

  ┌─────────────────────┐
  │  Organizations SCP  │  ← Account-level ceiling
  └─────────┬───────────┘
            │ ∩
  ┌─────────▼───────────┐
  │  Permission Boundary│  ← User/Role-level ceiling
  └─────────┬───────────┘
            │ ∩
  ┌─────────▼───────────┐
  │  Identity Policy    │  ← What the policy actually grants
  └─────────────────────┘
            │
            ▼
     Effective Permission
```

| Layer | Set By | Scope |
| --- | --- | --- |
| **SCP** | AWS Organizations | Entire account or OU |
| **Permission Boundary** | IAM administrator | Individual user or role |
| **Identity Policy** | IAM user/role policy | Specific actions granted |

> **Rule:** A permission is only **allowed** if ALL three layers permit it. A Deny at any layer blocks the action.

---

## ⚖️ 14. IAM Policy Evaluation Logic

When a request is made, AWS evaluates all applicable policies in a **strict sequence**. The first explicit Deny wins immediately.

![IAM Policy Evaluation Logic](assets/IAM%20Policy%20Evaluation%20Logic.png)

```
  Request arrives
        │
        ▼
  1. Explicit DENY exists in any policy?
        │ YES → ❌ DENY (explicit Deny)
        │ NO  ↓
  2. Organizations SCP — does it Allow?
        │ NO  → ❌ DENY (implicit Deny)
        │ YES ↓
  3. Resource-based policy — does it Allow?
        │ YES → ✅ ALLOW (resource policy alone is sufficient)
        │ NO  ↓
  4. Identity-based policy — does it Allow?
        │ NO  → ❌ DENY (implicit Deny)
        │ YES ↓
  5. IAM Permission Boundary — does it Allow?
        │ NO  → ❌ DENY (implicit Deny)
        │ YES ↓
  6. Session policy — does it Allow?
        │ NO  → ❌ DENY (implicit Deny)
        │ YES ↓
        ✅ ALLOW
```

### Evaluation Steps Summary

| Step | Policy Type | If No Allow |
| --- | --- | --- |
| 1 | **Explicit Deny check** | Deny immediately |
| 2 | **Organizations SCP** | Implicit Deny |
| 3 | **Resource-based policy** | Continue to next step |
| 4 | **Identity-based policy** | Implicit Deny |
| 5 | **Permission Boundary** | Implicit Deny |
| 6 | **Session policy** | Implicit Deny |
| 7 | **All passed** | ✅ Allow |

> **Key Insight:** An explicit Deny **always wins** over any Allow, at any step. This is why the Deny check is evaluated first.

---

## 🚫 15. Example IAM Policy — Deny Override Rule

Understanding how Deny and Allow statements interact within the same policy is critical.

**Scenario:** A policy contains:
- Statement 1: `Deny` → `sqs:*`
- Statement 2: `Allow` → `sqs:DeleteQueue`
- Statement 3: `Allow` → `ec2:DescribeInstances`

| Action | Result | Reason |
| --- | --- | --- |
| `sqs:DeleteQueue` | ❌ **DENY** | Statement 1 explicitly Denies `sqs:*` — the explicit Deny overrides the Allow |
| `sqs:SendMessage` | ❌ **DENY** | Covered by `sqs:*` Deny |
| `ec2:DescribeInstances` | ✅ **ALLOW** | Not part of any Deny — Allow in Statement 3 applies |

> **Golden Rule:** An explicit `Deny` **always overrides** any `Allow` for the same action, even in the same policy document.

---

## 🔑 16. AWS IAM Identity Center

**AWS IAM Identity Center** (formerly AWS Single Sign-On / SSO) provides **one login** for all your AWS accounts and business applications.

![AWS IAM Identity Center – Login Flow](assets/AWS%20IAM%20Identity%20Center%20%E2%80%93%20Login%20Flow.png)

| Feature | Detail |
| --- | --- |
| **SSO Scope** | All AWS accounts in Organizations, business cloud apps, SAML 2.0 apps, EC2 Windows Instances |
| **Business Apps** | Salesforce, Box, Microsoft 365, and any SAML2.0-enabled application |
| **Identity Sources** | Built-in Identity Center store, Active Directory, Okta, OneLogin |

### Login Flow

```
  User enters credentials
        │
        ▼
  IAM Identity Center Portal
        │  Authenticates against identity source
        ▼
  User sees list of AWS Accounts / Applications
        │  Selects an account
        ▼
  Granted permissions (e.g., AdministratorAccess)
        │
        ▼
  Redirected to AWS Management Console
```

---

## 🏗️ 17. IAM Identity Center — Architecture

![AWS IAM Identity Center](assets/AWS%20IAM%20Identity%20Center.png)

![IAM Identity Center](assets/IAM%20Identity%20Center.png)

```
  Browser / User
        │
        ▼
  IAM Identity Center
  ┌─────────────────────────────────────────────┐
  │  Identity Source                            │
  │  (Built-in Store / Active Directory / Okta) │
  │              │                              │
  │              ▼                              │
  │  Permission Sets                            │
  │  (Collections of IAM Policies)              │
  └─────────────────────────────────────────────┘
        │
        ├──► AWS Accounts (via SSO)
        ├──► Business Cloud Apps (Salesforce, Box, M365)
        └──► Custom SAML 2.0 Applications
```

### Permission Sets & Group Assignment

| Concept | Detail |
| --- | --- |
| **Permission Set** | A collection of IAM policies assigned to a user or group for AWS access |
| **Group: Developers** | Assigned `ReadOnlyAccess` to Prod Accounts, `FullAccess` to Dev Accounts |
| **Group: Admins** | Assigned `AdministratorAccess` to all accounts |
| **Assignment scope** | Permission Sets are attached to specific OUs or individual accounts |

---

## 🎛️ 18. IAM Identity Center — Fine-Grained Permissions & ABAC

### Multi-Account Permissions

Manage access across all AWS Organization accounts using **Permission Sets** — collections of IAM policies assigned to users/groups.

### Application Assignments

Provide SSO to SAML 2.0-compatible apps by supplying the required URLs, certificates, and metadata through IAM Identity Center.

### Attribute-Based Access Control (ABAC)

ABAC grants permissions based on **user attributes** stored in the Identity Center identity store.

| Attribute Example | Value |
| --- | --- |
| Cost Center | `engineering` |
| Job Title | `developer` |
| Locale | `us-east-1` |

```
  User attribute: CostCenter = "engineering"
        │
        ▼
  IAM policy with condition:
  "StringEquals": { "identitystore:CostCenter": "engineering" }
        │
        ▼
  Grants access to engineering resources automatically

  When user moves to "finance" department:
  → Update user attribute only
  → Access permissions update automatically (no policy rewrite needed)
```

> **ABAC Advantage:** Define permissions **once** — update access by changing user attributes instead of rewriting policies.

---

## 📁 19. AWS Directory Services

### What is Microsoft Active Directory (AD)?

![What is Microsoft Active Directory (AD)](assets/What%20is%20Microsoft%20Active%20Directory%20(AD).png)

Active Directory is a **Windows Server** feature providing centralized identity and access management.

| AD Concept | Description |
| --- | --- |
| **Objects** | User Accounts, Computers, Printers, File Shares, Security Groups |
| **Trees** | Group of objects sharing a namespace |
| **Forest** | Group of Trees sharing a schema |
| **Purpose** | Centralized security management — create accounts, assign permissions |

### AWS Directory Service Types

![AWS Directory Services](assets/AWS%20Directory%20Services.png)

| Type | Description | On-Premises Integration |
| --- | --- | --- |
| **AWS Managed Microsoft AD** | Create your own AD in AWS; manage users locally; supports MFA | ✅ Can establish **trust** with on-premises AD |
| **AD Connector** | Directory Gateway (proxy) that redirects to on-premises AD; supports MFA | ✅ Users managed on on-premises AD |
| **Simple AD** | AD-compatible managed directory — standalone in AWS | ❌ Cannot join with on-premises AD |

```
  On-Premises AD ◄────── Trust ──────► AWS Managed Microsoft AD
                                              │
                                         IAM Identity Center
                                              │
                                         AWS Accounts & Apps
```

---

## 🔗 20. IAM Identity Center — Active Directory Setup

Two options for connecting IAM Identity Center to an existing Active Directory:

| Scenario | Method |
| --- | --- |
| **AWS Managed Microsoft AD** | Integration is available **out of the box** — just connect in the console |
| **Self-Managed (On-Premises) AD** | Option 1: Create a **Two-way Trust Relationship** using AWS Managed Microsoft AD |
| | Option 2: Create an **AD Connector** (proxy) to your on-premises directory |

```
  IAM Identity Center
        │
        ├──► AWS Managed Microsoft AD  (out-of-the-box)
        │
        └──► Self-Managed AD
              ├── Two-way Trust via AWS Managed Microsoft AD
              └── AD Connector (proxy gateway)
```

---

## 🏰 21. AWS Control Tower

**AWS Control Tower** is the easiest way to set up and govern a **secure, compliant multi-account AWS environment** based on AWS best practices.

| Feature | Detail |
| --- | --- |
| **Foundation** | Uses **AWS Organizations** to create and manage accounts |
| **Setup** | Automates environment setup in a few clicks |
| **Governance** | Ongoing policy management via **guardrails** |
| **Compliance** | Detects policy violations and remediates them automatically |
| **Visibility** | Interactive compliance dashboard |

```
  AWS Control Tower
  ┌──────────────────────────────────────────────────┐
  │  Landing Zone (governed multi-account environment)│
  │                                                  │
  │  ┌──────────────────┐  ┌────────────────────┐   │
  │  │  Management OU   │  │  Sandbox OU         │   │
  │  │  Log Archive     │  │  Individual member  │   │
  │  │  Audit accounts  │  │  accounts           │   │
  │  └──────────────────┘  └────────────────────┘   │
  │                                                  │
  │  Guardrails enforce compliance across all OUs    │
  └──────────────────────────────────────────────────┘
```

---

## 🚦 22. AWS Control Tower — Guardrails

**Guardrails** provide ongoing governance for your Control Tower environment. Two types exist:

![AWS Control Tower – Guardrails](assets/AWS%20Control%20Tower%20%E2%80%93%20Guardrails.png)

| Type | Mechanism | Example |
| --- | --- | --- |
| **Preventive Guardrail** | Uses **SCPs** | Restrict which AWS Regions accounts can use |
| **Detective Guardrail** | Uses **AWS Config** | Identify untagged resources across all accounts |

### Detective Guardrail Workflow

```
  AWS Config monitors member accounts
        │  Detects non-compliant resource (e.g., untagged EC2)
        ▼
  Config Rule → NON_COMPLIANT state triggered
        │
        ▼
  SNS notification sent to Admin
        │
        ├──► Admin receives alert
        │
        └──► Lambda invoked to auto-remediate
                    │  (e.g., add missing tags automatically)
                    ▼
              Resource brought into compliance
```

---

## 🚨 23. Certification Exam Traps & Scenario Analysis

### 🚨 Trap 1: SCPs Apply to Management Account
- **Question:** You apply a Deny SCP to the Root OU. Does it restrict the Management Account?
- **Answer:** **No.** SCPs **never apply** to the Management Account — it always retains full permissions regardless of any SCP.

### 🚨 Trap 2: SCPs Don't Grant Permissions
- **Question:** You attach a permissive SCP to an account. A user in that account can now perform the action?
- **Answer:** **No.** SCPs define the **maximum** allowed permissions — they don't grant anything. The user still needs an IAM policy that explicitly allows the action.

### 🚨 Trap 3: Permission Boundaries Don't Apply to Groups
- **Question:** You set a Permission Boundary on an IAM Group to limit its permissions.
- **Answer:** **Invalid.** Permission Boundaries only work on **Users and Roles** — not Groups.

### 🚨 Trap 4: Explicit Deny Always Wins
- **Question:** A policy has `Deny sqs:*` and `Allow sqs:DeleteQueue`. Can the user delete SQS queues?
- **Answer:** **No.** The explicit Deny on `sqs:*` overrides the Allow on `sqs:DeleteQueue`. Explicit Deny always wins.

### 🚨 Trap 5: Role vs Resource-Based Policy for Cross-Account
- **Question:** A user in Account A needs to scan DynamoDB in Account A AND write to S3 in Account B simultaneously.
- **Answer:** Use a **Resource-Based Policy** on the S3 bucket. With an IAM Role, the user gives up Account A permissions. With a resource policy, they keep both sets of permissions.

### 🚨 Trap 6: CNAME for S3 Object vs Bucket Permissions
- **Question:** You grant `s3:GetObject` using the ARN `arn:aws:s3:::my-bucket`. Will it work?
- **Answer:** **No.** Object-level permissions require the ARN with `/*`: `arn:aws:s3:::my-bucket/*`. The bucket ARN alone only applies to bucket-level actions like `s3:ListBucket`.

### 🚨 Trap 7: AD Connector vs AWS Managed AD
- **Question:** You want users managed entirely on-premises to access AWS resources. Which directory type?
- **Answer:** **AD Connector** — it's a proxy that redirects authentication to your on-premises AD. Users remain in on-premises AD. AWS Managed Microsoft AD creates its own directory in AWS.

### 🚨 Trap 8: Control Tower Guardrail Types
- **Question:** You want to prevent accounts from launching resources in unauthorized regions. Which guardrail?
- **Answer:** **Preventive Guardrail** (uses SCPs). Detective guardrails detect non-compliance after the fact using Config — they don't prevent the action.

---

## ✅ 24. Production Best Practices

### AWS Organizations & SCPs
- **Use the Blocklist strategy by default** — start with `FullAWSAccess` SCP and add explicit Deny statements for what you want to block. Easier to maintain than an allowlist.
- **Always create a dedicated Log Archive account** — send CloudTrail logs from all member accounts to one central, locked-down S3 bucket.
- **Use `aws:PrincipalOrgID` in S3 bucket policies** — prevents cross-organization data leakage by ensuring only your organization's accounts can write to shared buckets.
- **Apply SCPs at the OU level, not the account level** — managing policies at the OU level keeps your SCP count manageable as you scale.

### IAM Conditions & Policies
- **Always enforce MFA with `aws:MultiFactorAuthPresent`** on destructive actions (terminate instances, delete buckets, modify IAM policies).
- **Use `aws:RequestedRegion` to restrict regions** — deny all actions outside your approved regions at the SCP level to prevent accidental or malicious resource creation in unexpected regions.
- **Use `aws:SourceIp` for administrative actions** — restrict IAM key usage to known corporate IP ranges for admin-level permissions.

### Permission Boundaries
- **Use boundaries when delegating IAM management** — allow team leads to create users/roles for their team without the risk of privilege escalation.
- **Document your boundaries** — permission boundaries are invisible to IAM policy simulators by default; document them clearly so future admins understand why certain actions fail.

### IAM Identity Center
- **Use IAM Identity Center over IAM users for human access** — never create long-lived IAM user credentials for employees. Use SSO with temporary credentials instead.
- **Assign Permission Sets at the OU level where possible** — use group membership in your identity store to control access, not individual assignments.
- **Use ABAC for dynamic environments** — when users frequently change teams or projects, ABAC reduces policy maintenance overhead.

### AWS Control Tower
- **Enable Control Tower from day one on new AWS environments** — retrofitting governance is much harder than setting it up initially.
- **Use Detective Guardrails with Lambda auto-remediation** — don't just alert on non-compliance; auto-remediate where safe (e.g., tag missing resources, enable encryption).
- **Never delete the Log Archive or Audit accounts** — these are foundational to Control Tower's governance model.

---

## 🔥 25. High-Frequency Exam Facts

```
  ┌──────────────────────────────────────────────────────────────────────────┐
  │          SAA-C03 ADVANCED IAM & ORGANIZATIONS EXAM FACTS                 │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  AWS ORGANIZATIONS                                                       │
  │  ✅ Management Account is NEVER restricted by SCPs                       │
  │  ✅ Member accounts can only belong to ONE organization                  │
  │  ✅ SCPs do not grant permissions — they only restrict them              │
  │  ✅ SCPs require explicit Allow from root through each OU to account     │
  │  ✅ Consolidated Billing — single payment, aggregated volume discounts   │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  IAM CONDITIONS & POLICIES                                               │
  │  ✅ aws:SourceIp — restrict by client IP                                 │
  │  ✅ aws:RequestedRegion — restrict by AWS region                         │
  │  ✅ aws:MultiFactorAuthPresent — enforce MFA for sensitive actions       │
  │  ✅ ec2:ResourceTag — restrict by resource tag                           │
  │  ✅ s3:ListBucket → bucket ARN. s3:GetObject → bucket/* ARN              │
  │  ✅ Explicit Deny ALWAYS overrides any Allow in any policy               │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  PERMISSION BOUNDARIES                                                   │
  │  ✅ Boundaries apply to Users and Roles — NOT Groups                     │
  │  ✅ Effective permissions = SCP ∩ Boundary ∩ Identity Policy             │
  │  ✅ Boundary limits max permissions — doesn't grant anything itself      │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  CROSS-ACCOUNT ACCESS                                                    │
  │  ✅ IAM Role: user gives up original permissions, takes role permissions │
  │  ✅ Resource-Based Policy: user KEEPS original permissions               │
  │  ✅ aws:PrincipalOrgID restricts resource access to org members only     │
  │  ✅ EventBridge → Lambda/SNS/SQS = resource policy                       │
  │  ✅ EventBridge → EC2/ECS/SSM = IAM Role                                │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  IAM IDENTITY CENTER                                                     │
  │  ✅ Single SSO for all AWS accounts, SAML 2.0 apps, EC2 Windows         │
  │  ✅ Permission Sets = collections of IAM policies for users/groups       │
  │  ✅ ABAC = permissions based on user attributes (title, dept, etc.)      │
  │  ✅ AD Connector = proxy to on-premises AD (users stay on-premises)      │
  │  ✅ AWS Managed Microsoft AD = creates real AD in AWS, supports trusts   │
  │  ✅ Simple AD = standalone, cannot join on-premises AD                   │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  CONTROL TOWER                                                           │
  │  ✅ Built on AWS Organizations                                           │
  │  ✅ Preventive Guardrail = SCP (blocks non-compliant actions)            │
  │  ✅ Detective Guardrail = AWS Config (detects non-compliant state)       │
  │  ✅ Guardrail violations → SNS → Lambda auto-remediation                 │
  └──────────────────────────────────────────────────────────────────────────┘
```
