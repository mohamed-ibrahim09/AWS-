# 🔒 AWS Security & Encryption — Complete Reference Guide

<div align="center">

![AWS](https://img.shields.io/badge/AWS-Security%20%26%20Encryption-orange?style=for-the-badge&logo=amazonaws)
![KMS](https://img.shields.io/badge/KMS-Key%20Management-blue?style=for-the-badge)
![Shield](https://img.shields.io/badge/Shield-DDoS%20Protection-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Comprehensive-success?style=for-the-badge)

### ⚡ KMS, CloudHSM, SSM Parameter Store, Secrets Manager, ACM, WAF, Shield, GuardDuty, Inspector & Macie

*A deep-dive reference covering encryption patterns, key management, secrets management, certificate management, web application firewalls, DDoS protection, and threat detection services.*

</div>

---

## 📖 Overview

This document covers the AWS Security & Encryption stack — from understanding encryption in transit and at rest, to managing keys with KMS and CloudHSM, storing secrets with SSM Parameter Store and Secrets Manager, provisioning TLS certificates with ACM, protecting applications with WAF and Shield, and detecting threats with GuardDuty, Inspector, and Macie.

---

## 📑 Table of Contents

| # | Section |
|---|---|
| 1 | [Encryption in Flight (TLS/SSL)](#-1-encryption-in-flight-tlsssl) |
| 2 | [Server-Side Encryption at Rest](#-2-server-side-encryption-at-rest) |
| 3 | [Client-Side Encryption](#-3-client-side-encryption) |
| 4 | [AWS KMS Overview](#-4-aws-kms-key-management-service) |
| 5 | [KMS Key Types](#-5-kms-key-types) |
| 6 | [KMS Key Pricing & Rotation](#-6-kms-key-pricing--rotation) |
| 7 | [Copying Snapshots Across Regions](#-7-copying-snapshots-across-regions) |
| 8 | [KMS Key Policies](#-8-kms-key-policies) |
| 9 | [Copying Snapshots Across Accounts](#-9-copying-snapshots-across-accounts) |
| 10 | [KMS Multi-Region Keys](#-10-kms-multi-region-keys) |
| 11 | [DynamoDB Global Tables & MRK](#-11-dynamodb-global-tables--kms-multi-region-keys) |
| 12 | [Global Aurora & MRK](#-12-global-aurora--kms-multi-region-keys) |
| 13 | [S3 Replication — Encryption](#-13-s3-replication--encryption-considerations) |
| 14 | [AMI Sharing via KMS](#-14-ami-sharing-process-encrypted-via-kms) |
| 15 | [SSM Parameter Store](#-15-ssm-parameter-store) |
| 16 | [SSM Parameter Hierarchy](#-16-ssm-parameter-store-hierarchy) |
| 17 | [Standard vs Advanced Tiers](#-17-standard-vs-advanced-parameter-tiers) |
| 18 | [Parameter Policies](#-18-parameter-policies-advanced-tier) |
| 19 | [AWS Secrets Manager](#-19-aws-secrets-manager) |
| 20 | [Secrets Manager — Multi-Region](#-20-secrets-manager--multi-region-secrets) |
| 21 | [AWS Certificate Manager (ACM)](#-21-aws-certificate-manager-acm) |
| 22 | [ACM — Requesting Public Certificates](#-22-acm--requesting-public-certificates) |
| 23 | [ACM — Importing Public Certificates](#-23-acm--importing-public-certificates) |
| 24 | [ACM — Integration with ALB](#-24-acm--integration-with-alb) |
| 25 | [ACM — Integration with API Gateway](#-25-acm--integration-with-api-gateway) |
| 26 | [AWS CloudHSM](#-26-aws-cloudhsm) |
| 27 | [CloudHSM vs KMS](#-27-cloudhsm-vs-kms-comparison) |
| 28 | [AWS WAF](#-28-aws-waf--web-application-firewall) |
| 29 | [WAF — Fixed IP with Load Balancer](#-29-waf--fixed-ip-with-load-balancer) |
| 30 | [AWS Shield](#-30-aws-shield) |
| 31 | [AWS Firewall Manager](#-31-aws-firewall-manager) |
| 32 | [WAF vs Firewall Manager vs Shield](#-32-waf-vs-firewall-manager-vs-shield) |
| 33 | [DDoS Resiliency Best Practices](#-33-ddos-resiliency-best-practices) |
| 34 | [Amazon GuardDuty](#-34-amazon-guardduty) |
| 35 | [Amazon Inspector](#-35-amazon-inspector) |
| 36 | [Amazon Macie](#-36-amazon-macie) |
| 37 | [Exam Traps & Scenario Analysis](#-37-certification-exam-traps--scenario-analysis) |
| 38 | [Production Best Practices](#-38-production-best-practices) |
| 39 | [High-Frequency Exam Facts](#-39-high-frequency-exam-facts) |

---

## 🔐 1. Encryption in Flight (TLS/SSL)

**Encryption in flight** means data is encrypted before sending and decrypted after receiving using TLS certificates.

![Encryption in flight (TLS / SSL)](assets/Encryption%20in%20flight%20(TLS%20%20SSL).png)

| Property | Detail |
| --- | --- |
| **Technology** | TLS (Transport Layer Security) certificates — provides HTTPS |
| **Purpose** | Prevents **Man-in-the-Middle (MITM)** attacks |
| **How it works** | Client encrypts → ciphertext travels over network → server decrypts |
| **Who uses it** | Any service endpoint using HTTPS (ALB, API Gateway, CloudFront, etc.) |

```
  Client                         Server
    │                               │
    │  Encrypts data (🔒)           │
    ├──── Ciphertext over wire ────►│
    │                               │  Decrypts data (🔓)
    │                               │  Reads original data
```

> **Note:** TLS is the successor to SSL. When AWS docs say "SSL," they almost always mean TLS. Make sure your endpoints use **TLS 1.2+** — older versions (TLS 1.0, 1.1, SSL 3.0) are deprecated and insecure.

---

## 💾 2. Server-Side Encryption at Rest

**Server-side encryption** means the server encrypts data after receiving it and decrypts it before sending it back. Data is stored in encrypted form.

![Server-side encryption at rest](assets/Server-side%20encryption%20at%20rest.png)

| Property | Detail |
| --- | --- |
| **When it happens** | After the server receives data, before it's written to disk |
| **Key management** | Encryption/decryption keys are managed by a key service (usually KMS) |
| **Who decrypts** | The server, before returning data to the client |
| **Used by** | S3, EBS, RDS, Redshift, DynamoDB, and many more AWS services |

```
  Client                    AWS Service (e.g., S3)
    │                               │
    ├──── Object via HTTPS ────────►│
    │                               │  Encrypts with Data Key (🔑)
    │                               │  Stores encrypted object (🔒)
    │                               │
    │◄── Retrieval request ─────────│
    │                               │  Decrypts with Data Key (🔑)
    │◄── Returns plaintext ─────────│
```

> **Note:** The data key used for encryption is itself encrypted and stored alongside the data — this is called **envelope encryption**. The server never stores the plaintext key on disk.

---

## 🖥️ 3. Client-Side Encryption

**Client-side encryption** means data is encrypted by the client and the **server never decrypts it**. Only the receiving client can decrypt.

![Client-side encryption](assets/Client-side%20encryption.png)

| Property | Detail |
| --- | --- |
| **Who encrypts** | The client (your application) before sending data |
| **Who decrypts** | Only the receiving client — **never** the server |
| **Server's role** | Stores the encrypted blob — cannot read or modify the data |
| **Technique** | Often uses **Envelope Encryption** (KMS generates data keys) |

```
  Client A                  Storage (S3/FTP)              Client B
    │                            │                           │
    │  Encrypt with Data Key 🔑  │                           │
    ├── Encrypted object (🔒) ──►│  Stores as-is             │
    │                            │  (cannot decrypt)         │
    │                            ├── Encrypted object (🔒) ─►│
    │                            │                           │  Decrypt with Data Key 🔑
    │                            │                           │  Reads original data
```

> **Note:** Client-side encryption gives you the **highest level of control** because AWS never sees your plaintext data. Use it for extremely sensitive data like PII, healthcare records, or financial information where you cannot trust any third party.

---

## 🔑 4. AWS KMS (Key Management Service)

**AWS KMS** is the backbone of encryption across AWS. Anytime you hear "encryption" for an AWS service, it's most likely KMS.

| Feature | Detail |
| --- | --- |
| **Purpose** | AWS manages encryption keys for you |
| **IAM Integration** | Fully integrated — control who can use which keys via IAM policies |
| **Auditing** | All key usage is logged in **CloudTrail** |
| **Service Integration** | Seamlessly integrated with EBS, S3, RDS, SSM, Redshift, and 100+ services |
| **SDK/CLI** | Encryption available via API calls — encrypt/decrypt without managing raw keys |

> **Best Practice:** Never store your secrets in plaintext, especially in your code! Use KMS to encrypt secrets and store the **ciphertext** in code or environment variables. Your app decrypts at runtime by calling the KMS API.

> **Note:** KMS has a **request quota** — default is 5,500–30,000 requests/second depending on the region and key type. If you're doing high-throughput encryption (e.g., encrypting every S3 object in a data pipeline), consider using **data key caching** with the AWS Encryption SDK to reduce KMS API calls.

---

## 🔑 5. KMS Key Types

KMS supports two fundamental key types. The term "KMS Key" is the modern name for what was previously called "Customer Master Key" (CMK).

| Key Type | Description | Access to Raw Key | Use Case |
| --- | --- | --- | --- |
| **Symmetric (AES-256)** | Single key for both encrypt and decrypt | ❌ Never — must use KMS API | All AWS service integrations |
| **Asymmetric (RSA & ECC)** | Public key + Private key pair | Public key: ✅ downloadable. Private key: ❌ Never | Encryption outside AWS, Sign/Verify operations |

### Symmetric Keys (AES-256)

- **Single key** used for both encryption and decryption
- **All AWS services** that integrate with KMS use symmetric keys
- You **never see the key** — all operations go through the KMS API

### Asymmetric Keys (RSA & ECC)

- **Key pair**: public key (encrypt/verify) + private key (decrypt/sign)
- Public key is **downloadable** for use outside AWS
- Private key **never leaves KMS**

> **When to use Asymmetric:** When you need to encrypt data **outside of AWS** — for example, a mobile app or on-premises system that needs to encrypt data but cannot call the KMS API. The public key encrypts locally, and only KMS (with the private key) can decrypt.

---

## 💰 6. KMS Key Pricing & Rotation

### Types of KMS Keys & Cost

| Key Type | Cost | Example |
| --- | --- | --- |
| **AWS Owned Keys** | Free | SSE-S3, SSE-SQS, SSE-DDB (default encryption keys) |
| **AWS Managed Keys** | Free | `aws/rds`, `aws/ebs`, `aws/s3` — created automatically per service |
| **Customer Managed Keys (created in KMS)** | **$1/month** | Keys you create and control in KMS console |
| **Customer Managed Keys (imported)** | **$1/month** | Your own key material imported into KMS |
| **API Calls** | **$0.03 per 10,000 calls** | Every Encrypt/Decrypt/GenerateDataKey call |

### Automatic Key Rotation

| Key Type | Rotation |
| --- | --- |
| **AWS Managed Keys** | ✅ Automatic every **1 year** (mandatory, cannot disable) |
| **Customer Managed Keys** | ✅ Automatic + on-demand (must be **enabled** — off by default) |
| **Imported Keys** | ❌ No automatic rotation — **manual only** using key aliases |

> **Note:** When a key rotates, the **old key material is preserved** so you can still decrypt data encrypted with previous versions. The key ID stays the same — only the backing key material changes. This means rotation is transparent to your applications.

> **Exam Tip:** AWS Owned Keys (like SSE-S3) are completely managed by AWS — you cannot view, audit, or rotate them yourself. If the question asks about **auditing key usage via CloudTrail**, the answer is AWS Managed or Customer Managed Keys.

---

## 🌍 7. Copying Snapshots Across Regions

KMS keys are **region-specific** — they cannot be used outside the region where they were created. When copying encrypted snapshots across regions, **re-encryption** with a different key is required.

![Copying Snapshots across regions](assets/Copying%20Snapshots%20across%20regions.png)

```
  Region: eu-west-2                              Region: ap-southeast-2
  ┌────────────────────┐                         ┌────────────────────┐
  │ EBS Volume         │                         │ EBS Volume         │
  │ Encrypted: Key A   │                         │ Encrypted: Key B   │
  │        │           │                         │        ▲           │
  │        ▼           │                         │        │           │
  │ EBS Snapshot       │    KMS ReEncrypt         │ EBS Snapshot       │
  │ Encrypted: Key A   │ ──────────────────────► │ Encrypted: Key B   │
  └────────────────────┘    (Key A → Key B)      └────────────────────┘
```

> **Note:** The re-encryption happens **automatically** during the copy process — you just specify which KMS key to use in the destination region. AWS handles the decrypt-with-Key-A → encrypt-with-Key-B operation behind the scenes.

---

## 📋 8. KMS Key Policies

**KMS Key Policies** control access to KMS keys, similar to how S3 bucket policies control access to buckets.

| Property | Detail |
| --- | --- |
| **Mandatory** | Unlike S3 bucket policies, you **cannot** control access to a KMS key without a key policy |
| **Default Policy** | Created automatically — gives the **root user** (entire AWS account) complete access to the key |
| **Custom Policy** | Define specific users/roles that can access the key, and who can administer it |
| **Cross-Account** | Custom key policies are **required** for cross-account access to KMS keys |

> **Note:** The Default KMS Key Policy is very permissive — it says "the root user of this account can do anything with this key." This effectively means anyone in the account who has IAM permissions for KMS can use the key. For production, always use **Custom Key Policies** to restrict access to specific roles.

---

## 🔄 9. Copying Snapshots Across Accounts

Sharing encrypted snapshots across AWS accounts requires explicit key policy modifications.

![Copying Snapshots across accounts](assets/Copying%20Snapshots%20across%20accounts.png)

### Step-by-Step Process

| Step | Action |
| --- | --- |
| **1** | Create a snapshot encrypted with your own **Customer Managed Key** (CMK) |
| **2** | Attach a **KMS Key Policy** to authorize the target account for cross-account access |
| **3** | Share the encrypted snapshot with the target account |
| **4** | (Target account) Create a **copy** of the snapshot, encrypting with a CMK in their own account |
| **5** | (Target account) Create a volume from the copied snapshot |

### Required KMS Key Policy for Cross-Account

```json
{
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::TARGET_ACCOUNT_ID:role/RoleName" },
  "Action": ["kms:Decrypt", "kms:CreateGrant"],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:ViaService": "ec2.REGION.amazonaws.com",
      "kms:CallerAccount": "TARGET_ACCOUNT_ID"
    }
  }
}
```

> **Note:** You **cannot** share snapshots encrypted with AWS Managed Keys (e.g., `aws/ebs`) across accounts — only Customer Managed Keys support cross-account key policies. If your snapshot uses an AWS Managed Key, re-encrypt it with a CMK first.

---

## 🌐 10. KMS Multi-Region Keys

**Multi-Region Keys (MRK)** are identical KMS keys replicated across different AWS Regions — same key ID, same key material, same automatic rotation.

![KMS Multi-Region Keys](assets/KMS%20Multi-Region%20Keys.png)

| Property | Detail |
| --- | --- |
| **Key Material** | Same across all regions — encrypt in one, decrypt in another |
| **Cross-Region API Calls** | **Not needed** — use the local replica key for decryption |
| **Management** | Each replica is managed **independently** (key policies, grants, etc.) |
| **Scope** | Multi-Region Keys are **NOT global** — they are a Primary + Replicas model |

### Use Cases

- **Global client-side encryption** — encrypt data in one region, decrypt in any other
- **Encryption for Global DynamoDB tables** — client-side encrypted attributes replicate seamlessly
- **Encryption for Global Aurora** — encrypted columns accessible in any region

> **Note:** Multi-Region Keys are **not the default** — standard KMS keys are single-region. Only create MRKs when you have a genuine multi-region encryption requirement. They cost the same ($1/month per replica), but add complexity. For most workloads, standard per-region keys with re-encryption are simpler.

---

## 🗄️ 11. DynamoDB Global Tables & KMS Multi-Region Keys

When using **client-side encryption** with DynamoDB Global Tables, Multi-Region Keys allow seamless decryption in any region.

![DynamoDB Global Tables and KMS Multi-Region Keys Client-Side encryption](assets/DynamoDB%20Global%20Tables%20and%20KMS%20Multi-Region%20Keys%20Client-Side%20encryption.png)

```
  Client App (us-east-1)                    Client App (ap-southeast-2)
       │                                          ▲
       │ Encrypt SSN with                         │ Decrypt SSN with
       │ Primary MRK 🔑                           │ Replica MRK 🔑
       ▼                                          │
  DynamoDB Table ──── Global Table Replication ──► DynamoDB Table
  (us-east-1)         (encrypted data travels)    (ap-southeast-2)
```

| Step | Action |
| --- | --- |
| **1** | Client app uses **DynamoDB Encryption Client** + Primary MRK to encrypt specific attributes (e.g., SSN) |
| **2** | Encrypted attribute is stored in DynamoDB table |
| **3** | Global Table Replication copies the encrypted data to other regions |
| **4** | Client app in the other region retrieves the encrypted attribute |
| **5** | Decrypts locally using the **Replica MRK** (low-latency, no cross-region call) |

> **Note:** This protects **specific fields** (not the entire item) — even DynamoDB admins with full table access cannot read the encrypted attributes without access to the KMS key. This is a powerful pattern for PII and compliance-sensitive data in multi-region architectures.

---

## 🌐 12. Global Aurora & KMS Multi-Region Keys

The same client-side encryption pattern applies to **Global Aurora** databases, using the **AWS Encryption SDK**.

![Global Aurora and KMS Multi-Region Keys Client-Side encryption](assets/Global%20Aurora%20and%20KMS%20Multi-Region%20Keys%20Client-Side%20encryption.png)

```
  Client App (us-east-1)                    Client App (ap-southeast-2)
       │                                          ▲
       │ Encrypt SSN with                         │ Decrypt SSN with
       │ Primary MRK 🔑                           │ Replica MRK 🔑
       ▼                                          │
  Aurora Table ──── Global DB Replication ──────► Aurora Table
  (us-east-1)       (encrypted columns travel)   (ap-southeast-2)
```

> **Key Difference from DynamoDB:** Aurora with MRK can protect specific columns **even from database administrators** who have full SQL access. The encrypted column values are just opaque blobs to anyone without KMS key access.

---

## 📦 13. S3 Replication — Encryption Considerations

When replicating S3 objects across regions or accounts, encryption type determines what extra configuration is needed.

| Encryption Type | Replicated by Default? | Notes |
| --- | --- | --- |
| **Unencrypted** | ✅ Yes | No extra config needed |
| **SSE-S3** (AWS Owned Key) | ✅ Yes | No extra config needed |
| **SSE-C** (Customer Provided Key) | ✅ Yes | Can be replicated |
| **SSE-KMS** (KMS Managed Key) | ❌ Must enable explicitly | Requires additional IAM and KMS configuration |

### SSE-KMS Replication Requirements

1. Specify which **KMS Key** to use for encryption in the **target bucket**
2. Adapt the **KMS Key Policy** for the target key
3. Create an **IAM Role** with:
   - `kms:Decrypt` permission for the **source** KMS Key
   - `kms:Encrypt` permission for the **target** KMS Key

> **⚠️ Throttling Warning:** High-volume S3 replication with SSE-KMS can cause **KMS throttling errors** because every object requires a KMS API call. Solution: request a **Service Quotas increase** for KMS.

> **Note on Multi-Region Keys:** Even if you use MRKs for source and destination, S3 currently treats them as **independent keys** — the object is still decrypted and re-encrypted during replication. MRKs don't save you KMS API calls for S3 replication.

---

## 🖼️ 14. AMI Sharing Process Encrypted via KMS

Sharing an encrypted AMI across accounts requires careful permission setup for both the AMI and the KMS key.

![AMI Sharing Process Encrypted via KMS](assets/AMI%20Sharing%20Process%20Encrypted%20via%20KMS.png)

### Step-by-Step Process

| Step | Action |
| --- | --- |
| **1** | AMI in Source Account is encrypted with **KMS Key from Source Account** |
| **2** | Modify the image attribute to add a **Launch Permission** for the target account |
| **3** | **Share the KMS Key** used to encrypt the snapshot with the target account |
| **4** | Target account IAM Role/User needs: `DescribeKey`, `ReEncrypt*`, `CreateGrant`, `Decrypt` |
| **5** | Target account launches EC2 and can specify a **new KMS key** in its own account to re-encrypt volumes |

> **Note:** Step 5 is a best practice — always re-encrypt with your own KMS key in the target account. This way, if the source account revokes key access later, your running instances and their volumes are not affected.

---

## 📝 15. SSM Parameter Store

**AWS Systems Manager Parameter Store** provides secure, hierarchical storage for configuration data and secrets.

| Feature | Detail |
| --- | --- |
| **Types** | Plaintext configuration or encrypted secrets (via KMS) |
| **Architecture** | Serverless, scalable, durable |
| **Versioning** | Automatic version tracking of all parameters |
| **Security** | Access controlled through **IAM policies** |
| **Notifications** | Integrated with **Amazon EventBridge** for change alerts |
| **IaC** | Integration with **CloudFormation** for infrastructure-as-code |

```
  Application                SSM Parameter Store              AWS KMS
      │                            │                            │
      ├── Get plaintext config ───►│                            │
      │◄── Returns plaintext ──────│                            │
      │                            │                            │
      ├── Get encrypted secret ───►│── Decrypt request ────────►│
      │                            │◄── Decrypted value ────────│
      │◄── Returns decrypted ──────│                            │
```

> **Note:** SSM Parameter Store checks **IAM permissions** on every `GetParameter` call. This means you can grant different teams access to different parameter paths (e.g., `/prod/` vs `/dev/`) using IAM policies with resource-level conditions.

---

## 📂 16. SSM Parameter Store Hierarchy

Parameters are organized in a **hierarchical path structure**, making it easy to group and retrieve related configurations.

### Path Structure Example

```
  /my-department/
  └── my-app/
      ├── dev/
      │   ├── db-url        → "jdbc:mysql://dev-db:3306/app"
      │   └── db-password   → (encrypted) "dev-secret-123"
      └── prod/
          ├── db-url        → "jdbc:mysql://prod-db:3306/app"
          └── db-password   → (encrypted) "prod-secret-456"
```

### Retrieval APIs

| API | Purpose |
| --- | --- |
| **`GetParameters`** | Retrieve specific parameters by name |
| **`GetParametersByPath`** | Retrieve **all parameters** under a specific path (recursive) |

### Special References

| Path | References |
| --- | --- |
| `/aws/reference/secretsmanager/...` | Directly reference **Secrets Manager** secrets from SSM |
| `/aws/service/ami-amazon-linux-latest/...` | Retrieve latest **public AMI IDs** published by AWS |

> **Note:** Use `GetParametersByPath` with the `--recursive` flag to pull all config for an environment in a single API call. For example, a Lambda function for dev can pull everything under `/my-app/dev/` and a prod Lambda pulls `/my-app/prod/` — same code, different config.

---

## 📊 17. Standard vs Advanced Parameter Tiers

| Feature | Standard Tier | Advanced Tier |
| :--- | :--- | :--- |
| **Total Parameters** | 10,000 (per account/region) | 100,000 |
| **Max Value Size** | 4 KB | 8 KB |
| **Parameter Policies** | ❌ No | ✅ Yes |
| **Cost** | Free | **$0.05 per parameter/month** |

> **Note:** Start with Standard tier — it's free and sufficient for most workloads. Only upgrade to Advanced when you need **Parameter Policies** (TTL/expiration) or hit the 10,000 parameter limit. You can upgrade a parameter from Standard to Advanced, but **you cannot downgrade** it back.

---

## ⏰ 18. Parameter Policies (Advanced Tier)

**Parameter Policies** let you assign lifecycle rules to parameters — useful for enforcing password rotation and compliance.

![Parameters Policies (for advanced parameters)](assets/Parameters%20Policies%20(for%20advanced%20parameters).png)

| Policy Type | What It Does |
| --- | --- |
| **Expiration** | Automatically **deletes** the parameter at a specified timestamp |
| **ExpirationNotification** | Sends an **EventBridge** notification X days **before** the parameter expires |
| **NoChangeNotification** | Sends an **EventBridge** notification if the parameter **hasn't been updated** in X days |

> **Note:** You can assign **multiple policies** to a single parameter. A common pattern: set an Expiration policy for 90 days + an ExpirationNotification at 15 days before expiry → this triggers a Lambda to auto-rotate the secret and update the parameter.

---

## 🔐 19. AWS Secrets Manager

**AWS Secrets Manager** is a dedicated service for managing secrets — designed specifically for database credentials and API keys.

| Feature | Detail |
| --- | --- |
| **Forced Rotation** | Configure automatic rotation every **X days** |
| **Rotation Mechanism** | Uses a **Lambda function** to generate new secrets on rotation |
| **RDS Integration** | Native integration with MySQL, PostgreSQL, and Aurora |
| **Encryption** | All secrets encrypted using **KMS** |
| **Pricing** | **$0.40/secret/month** + **$0.05 per 10,000 API calls** |

### SSM Parameter Store vs Secrets Manager

| Feature | SSM Parameter Store | Secrets Manager |
| --- | --- | --- |
| **Automatic Rotation** | ❌ No built-in rotation | ✅ Native rotation with Lambda |
| **RDS Integration** | ❌ Manual | ✅ Native (auto-rotates DB passwords) |
| **Cost** | Free (Standard) | $0.40/secret/month |
| **KMS Encryption** | Optional | Always encrypted |
| **Cross-Account Sharing** | ❌ | ✅ Via resource policies |

> **Note:** Use **Secrets Manager** for database credentials (especially RDS) — its native rotation + RDS integration is the killer feature. Use **SSM Parameter Store** for general configuration data and non-rotating secrets to save costs.

---

## 🌍 20. Secrets Manager — Multi-Region Secrets

**Multi-Region Secrets** replicate your secrets across multiple AWS Regions, keeping read replicas in sync with the primary.

![AWS Secrets Manager – Multi-Region Secrets](assets/AWS%20Secrets%20Manager%20–%20Multi-Region%20S.png)

| Feature | Detail |
| --- | --- |
| **Sync** | Read replicas stay in sync with the primary secret automatically |
| **Promotion** | A read replica can be promoted to a **standalone secret** (for disaster recovery) |
| **Use Cases** | Multi-region applications, disaster recovery, multi-region databases |

> **Note:** Multi-Region Secrets are critical for **disaster recovery** — if your primary region goes down, promote the replica secret in your DR region and your applications can continue without reconfiguring database credentials.

---

## 📜 21. AWS Certificate Manager (ACM)

**AWS Certificate Manager** lets you provision, manage, and deploy TLS certificates for in-flight encryption (HTTPS).

![AWS Certificate Manager (ACM)](assets/AWS%20Certificate%20Manager%20(ACM).png)

| Feature | Detail |
| --- | --- |
| **Purpose** | Provide HTTPS encryption for websites and APIs |
| **Certificate Types** | Public and Private TLS certificates |
| **Cost** | **Free** for public TLS certificates |
| **Renewal** | Automatic renewal for ACM-provisioned certificates |
| **Integrations** | ELB (CLB, ALB, NLB), CloudFront, API Gateway |
| **⚠️ Limitation** | **Cannot use ACM with EC2** — certificates cannot be extracted from ACM |

```
  ACM provisions/maintains TLS certs
       │
       ▼
  Application Load Balancer (ALB)
  ┌─────────────────────────┐
  │  Terminates HTTPS (443) │ ◄── Client connects via HTTPS
  │  Forwards HTTP (80)     │
  └────────────┬────────────┘
               │
               ▼
  Auto Scaling Group (EC2 Instances)
  ┌──────────────────────────┐
  │  Receives plain HTTP     │
  │  (encryption offloaded)  │
  └──────────────────────────┘
```

> **Note:** The "Cannot use ACM with EC2" limitation is a frequent exam topic. If you need TLS on EC2 directly (e.g., for a self-managed Nginx), you must obtain certificates **outside** ACM (e.g., Let's Encrypt) and install them manually. ACM certificates can only be deployed on managed AWS endpoints (ALB, NLB, CloudFront, API Gateway).

---

## 📝 22. ACM — Requesting Public Certificates

### Process

| Step | Action |
| --- | --- |
| **1** | List domain names — FQDN (e.g., `app.example.com`) or Wildcard (e.g., `*.example.com`) |
| **2** | Select validation method: **DNS Validation** (preferred) or **Email Validation** |
| **3** | Wait for verification (takes a few hours) |
| **4** | Certificate is enrolled — ACM automatically renews **60 days before expiry** |

### Validation Methods

| Method | How It Works | Best For |
| --- | --- | --- |
| **DNS Validation** ✅ | Create a CNAME record in your DNS config (e.g., Route 53) | Automation — set it once, renewal is fully automatic |
| **Email Validation** | AWS sends emails to addresses in the WHOIS database | Manual workflows where you don't control DNS |

> **Note:** Always choose **DNS Validation** if you manage your DNS in Route 53 — ACM can auto-create the CNAME record for you, making the entire certificate lifecycle (provisioning + renewal) fully automated with zero human intervention.

---

## 📥 23. ACM — Importing Public Certificates

If you generate certificates outside ACM (e.g., from a third-party CA), you can import them — but you lose automatic renewal.

![ACM – Importing Public Certificates](assets/ACM%20–%20Importing%20Public%20Certificates.png)

| Property | Detail |
| --- | --- |
| **Automatic Renewal** | ❌ **Not available** for imported certificates |
| **Expiration Alerts** | ACM sends daily events starting **45 days** before expiry (configurable) |
| **AWS Config Rule** | `acm-certificate-expiration-check` — monitors for expiring certificates |
| **EventBridge** | Triggers notifications or automation (Lambda, SNS, SQS) |

### Expiration Monitoring Architecture

```
  Imported Certificate approaching expiry
       │
       ├──► ACM Expiration Events ──► EventBridge ──► SNS/Lambda
       │    (daily, starting 45 days before)
       │
       └──► AWS Config Rule ──► EventBridge ──► Lambda (auto-renew)
            (acm-certificate-expiration-check)
```

> **Note:** If you must use imported certificates, **always set up the monitoring pipeline** — an expired certificate means your site goes down. Use EventBridge + Lambda to auto-import a new certificate from your CA's API before the old one expires.

---

## 🔄 24. ACM — Integration with ALB

![ACM – Integration with ALB](assets/ACM%20–%20Integration%20with%20ALB.png)

```
  Client ──► HTTP request ──► ALB
                                │
                          ┌─────┴─────┐
                          │ HTTP→HTTPS │  Redirect rule (301)
                          │  Redirect  │
                          └─────┬─────┘
                                │
                          ┌─────▼─────┐
                          │   HTTPS   │  ACM provides TLS cert
                          │ Listener  │
                          └─────┬─────┘
                                │
                          ┌─────▼─────┐
                          │ Forward   │  HTTP to backend
                          │ to ASG    │  (EC2 instances)
                          └───────────┘
```

> **Note:** The standard pattern is to create **two listeners** on the ALB: port 80 (HTTP) with a redirect action to HTTPS, and port 443 (HTTPS) with the ACM certificate attached. This ensures all traffic is encrypted without requiring clients to know the HTTPS URL.

---

## 🌐 25. ACM — Integration with API Gateway

To use a custom domain with API Gateway, you must configure a **Custom Domain Name** and attach an ACM certificate.

| Endpoint Type | Certificate Region Requirement | DNS Setup |
| --- | --- | --- |
| **Edge-Optimized** (via CloudFront) | Certificate must be in **us-east-1** | CNAME or **A-Alias** record in Route 53 |
| **Regional** | Certificate must be in the **same region** as the API Stage | CNAME or **A-Alias** record in Route 53 |

> **Exam Trap:** For **Edge-Optimized** API Gateway endpoints, the TLS certificate must be in **us-east-1** regardless of where the API Gateway lives — because CloudFront (which is global) requires it. For **Regional** endpoints, the cert must match the API's region.

> **Note:** Always prefer **A-Alias records** over CNAME records when using Route 53 — Alias records are free (no charge for DNS queries), while CNAME queries are billed. Alias records also work at the zone apex (e.g., `example.com`), while CNAMEs cannot.

---

## 🔧 26. AWS CloudHSM

**AWS CloudHSM** provides dedicated **hardware security modules** (HSMs) — unlike KMS which is software-based and multi-tenant.

| Property | Detail |
| --- | --- |
| **Hardware** | Dedicated, single-tenant HSM device |
| **Key Management** | **You** manage your own encryption keys entirely — not AWS |
| **Compliance** | Tamper-resistant hardware, **FIPS 140-2 Level 3** certified |
| **Key Types** | Symmetric AND asymmetric (including SSL/TLS keys) |
| **Free Tier** | ❌ No free tier |
| **Client Software** | Must use the **CloudHSM Client Software** to interact |
| **High Availability** | Clusters spread across **Multi-AZ** |

### Responsibility Model

```
  ┌─────────────────────────────────────────────┐
  │              AWS CloudHSM                    │
  │                                             │
  │  AWS Manages:          You Manage:          │
  │  ┌──────────────┐     ┌──────────────────┐  │
  │  │ Hardware     │     │ Keys             │  │
  │  │ Firmware     │     │ Users            │  │
  │  │ Patching     │     │ Access Policies  │  │
  │  │ HA (Multi-AZ)│     │ Key Material     │  │
  │  └──────────────┘     └──────────────────┘  │
  │                                             │
  │  CloudHSM Client ◄──── SSL Connection ────► │
  └─────────────────────────────────────────────┘
```

### Integration with AWS Services

CloudHSM integrates with KMS through a **KMS Custom Key Store**:
- Supported on **EBS, S3, RDS** (via KMS)
- **Redshift** supports CloudHSM directly for database encryption
- Good option for **SSE-C** (Server-Side Encryption with Customer-Provided Keys)
- Usage logs available via **CloudTrail**

> **Note:** Choose CloudHSM when you need **full control over key material** and must meet strict compliance requirements (FIPS 140-2 Level 3). For most workloads, KMS is simpler and cheaper. CloudHSM is typically required for financial services, government agencies, and healthcare organizations with specific HSM mandates.

---

## ⚔️ 27. CloudHSM vs KMS Comparison

| Feature | AWS KMS | AWS CloudHSM |
| :--- | :--- | :--- |
| **Tenancy** | Multi-Tenant | **Single-Tenant** |
| **Standard** | FIPS 140-2 Level 3 | FIPS 140-2 Level 3 |
| **Master Keys** | AWS Owned, AWS Managed, Customer Managed | **Customer Managed only** |
| **Key Types** | Symmetric, Asymmetric, Digital Signing | Symmetric, Asymmetric, Digital Signing **& Hashing** |
| **Key Accessibility** | Within the AWS region it's created in | Deployed in a VPC, shareable via **VPC Peering** |
| **Crypto Acceleration** | None | **SSL/TLS Acceleration, Oracle TDE** |
| **Access Control** | AWS IAM | **You create and manage users** |
| **High Availability** | AWS Managed | You add multiple HSMs across AZs |
| **Audit** | CloudTrail, CloudWatch | CloudTrail, CloudWatch, **MFA support** |
| **Free Tier** | ✅ Yes | ❌ No |

> **Exam Tip:** If the question mentions **FIPS 140-2 Level 3**, **dedicated hardware**, **single-tenant**, or **you manage your own keys entirely** → the answer is **CloudHSM**. If it mentions ease of use, AWS-managed, or service integration → **KMS**.

---

## 🛡️ 28. AWS WAF — Web Application Firewall

**AWS WAF** protects web applications from common exploits at **Layer 7 (HTTP)**.

| Property | Detail |
| --- | --- |
| **Layer** | Layer 7 (HTTP) — not Layer 4 (TCP/UDP) |
| **Deploys on** | ALB, API Gateway, CloudFront, AppSync GraphQL, Cognito User Pool |
| **Scope** | Web ACLs are **Regional** except for CloudFront (global) |
| **Rule Groups** | Reusable sets of rules that can be added to multiple Web ACLs |

### Web ACL Rule Types

| Rule Type | What It Does |
| --- | --- |
| **IP Set** | Block/allow up to **10,000 IP addresses** (use multiple rules for more) |
| **HTTP Inspection** | Inspect headers, body, URI strings — protects against SQL injection, XSS |
| **Size Constraints & Geo-Match** | Block requests from specific countries |
| **Rate-Based Rules** | Count request frequency — auto-block IPs exceeding thresholds (DDoS protection) |

> **Note:** WAF **Managed Rules** are pre-built rule sets maintained by AWS and AWS Marketplace sellers. They cover common threats like OWASP Top 10, known bad IPs, and bot detection — saving you from writing rules from scratch.

---

## 🔗 29. WAF — Fixed IP with Load Balancer

**Problem:** WAF doesn't support Network Load Balancer (Layer 4), but you need a **fixed IP** for your application.

**Solution:** Use **AWS Global Accelerator** for fixed IPs → route to an ALB → attach WAF to the ALB.

![WAF – Fixed IP while using WAF with a Load Balancer](assets/WAF%20–%20Fixed%20IP%20while%20using%20WAF%20with%20a%20Load%20Balancer.png)

```
  Users ──► Global Accelerator (Fixed IPs) ──► ALB (WAF attached) ──► EC2 Instances
```

> **Note:** The Web ACL attached to the ALB must be in the **same AWS Region** as the ALB. Global Accelerator provides two static anycast IPs that route to your ALB — giving you both fixed IPs and WAF protection.

---

## 🛡️ 30. AWS Shield

**AWS Shield** protects against **DDoS (Distributed Denial of Service)** attacks.

| Tier | Cost | Features |
| --- | --- | --- |
| **Shield Standard** | **Free** (auto-enabled) | Protection from SYN/UDP floods, reflection attacks, Layer 3/4 attacks |
| **Shield Advanced** | **$3,000/month per org** | Sophisticated attack protection, 24/7 DDoS Response Team (DRT), cost protection |

### Shield Advanced Details

| Feature | Detail |
| --- | --- |
| **Protected Resources** | EC2, ELB, CloudFront, Global Accelerator, Route 53 |
| **Support** | 24/7 access to **AWS DDoS Response Team (DRT)** |
| **Cost Protection** | Protects against higher fees caused by DDoS traffic spikes |
| **Auto-Mitigation** | Automatically creates, evaluates, and deploys **WAF rules** for Layer 7 attacks |

> **Note:** Shield Standard is already active on your account — you don't need to do anything. Shield Advanced is expensive ($3,000/month) but provides **cost protection** — meaning AWS won't charge you for the traffic spike caused by a DDoS attack. This alone can justify the cost for high-traffic applications.

---

## 🏢 31. AWS Firewall Manager

**AWS Firewall Manager** centralizes security rule management across **all accounts in an AWS Organization**.

| Property | Detail |
| --- | --- |
| **Scope** | All accounts in an AWS Organization |
| **Policy Level** | Regional |
| **Auto-Apply** | Rules automatically applied to **new resources** as they are created |

### Managed Security Policies

| Policy Type | Applies To |
| --- | --- |
| **WAF Rules** | ALB, API Gateway, CloudFront |
| **Shield Advanced** | ALB, CLB, NLB, Elastic IP, CloudFront |
| **Security Groups** | EC2, ALB, ENI resources in VPC |
| **Network Firewall** | VPC Level |
| **Route 53 Resolver** | DNS Firewall |

> **Note:** Firewall Manager is the **compliance enforcement** tool — when a new account joins your Organization or a new ALB is created, Firewall Manager automatically applies your baseline WAF rules and Shield Advanced protection. This is essential for large organizations where teams create resources independently.

---

## ⚖️ 32. WAF vs Firewall Manager vs Shield

These three services work **together** for comprehensive protection — each serves a different purpose.

| Service | When to Use |
| --- | --- |
| **WAF alone** | **Granular protection** of individual resources — define specific Web ACL rules |
| **Firewall Manager + WAF** | Use WAF **across multiple accounts**, automate WAF on new resources, centralize management |
| **Shield Advanced** | Adds DDoS response team, advanced reporting, cost protection, and **auto-WAF rule creation** for Layer 7 attacks |

> **Exam Tip:** If the question asks about protecting **a single ALB** with custom rules → **WAF**. If it asks about enforcing WAF rules across **all accounts in an Organization** → **Firewall Manager**. If it mentions **DDoS protection with dedicated support** → **Shield Advanced**.

---

## 🏰 33. DDoS Resiliency Best Practices

![AWS Best Practices for DDoS Resiliency](assets/AWS%20Best%20Practices%20for%20DDoS%20Resiliency.png)

### Edge Location Mitigation

| Best Practice | Service | Protection |
| --- | --- | --- |
| **BP1** | **CloudFront** | Web delivery at the edge — blocks SYN floods, UDP reflection |
| **BP1** | **Global Accelerator** | Access from the edge — integrates with Shield for DDoS protection |
| **BP3** | **Route 53** | DNS resolution at the edge — acts as a DDoS protection layer |

### Infrastructure Layer Defense

| Best Practice | Service | Protection |
| --- | --- | --- |
| **BP7** | **EC2 Auto Scaling** | Scales during traffic surges (flash crowds or DDoS) |
| **BP6** | **Elastic Load Balancing** | Distributes traffic across many EC2 instances |

### Application Layer Defense

| Best Practice | Strategy |
| --- | --- |
| **BP1, BP2** | CloudFront caches static content → protects backend from direct attacks |
| **BP1, BP2** | WAF filters and blocks malicious requests based on signatures |
| **BP1, BP2** | WAF rate-based rules auto-block bad actor IPs |
| **BP1, BP2, BP6** | Shield Advanced auto-deploys WAF rules for Layer 7 mitigation |

### Attack Surface Reduction

| Best Practice | Strategy |
| --- | --- |
| **BP1, BP4, BP6** | **Obfuscate resources** — use CloudFront, API Gateway, ELB to hide backend (Lambda, EC2) |
| **BP5** | **Security Groups & NACLs** — filter traffic at subnet/ENI level |
| **BP4** | **Protect API endpoints** — use Edge-optimized or CloudFront + Regional API Gateway, WAF rules, burst limits, API keys |

> **Note:** The best DDoS strategy is **defense in depth** — use multiple layers simultaneously. CloudFront absorbs volumetric attacks at the edge, WAF filters application-layer attacks, Auto Scaling handles legitimate traffic surges, and Shield Advanced provides expert support and auto-mitigation.

---

## 🕵️ 34. Amazon GuardDuty

**Amazon GuardDuty** is an intelligent threat discovery service that uses **Machine Learning**, anomaly detection, and 3rd-party threat intelligence to protect your AWS account.

![Amazon GuardDuty](assets/Amazon%20GuardDuty.png)

| Feature | Detail |
| --- | --- |
| **Setup** | One-click enable — **30-day free trial**, no software to install |
| **Technology** | Machine Learning algorithms + anomaly detection + 3rd-party data |
| **Response** | EventBridge rules → Lambda or SNS for automated response |
| **Special Detection** | Dedicated finding for **cryptocurrency mining attacks** |

### Input Data Sources

| Data Source | What It Detects |
| --- | --- |
| **CloudTrail Management Events** | Unusual API calls — e.g., unauthorized VPC/subnet creation |
| **CloudTrail S3 Data Events** | Suspicious S3 operations — e.g., mass object deletion |
| **VPC Flow Logs** | Unusual internal traffic, unexpected IP addresses |
| **DNS Logs** | Compromised EC2 instances sending encoded data via DNS queries |
| **Optional** | EKS Audit Logs, RDS & Aurora, EBS, Lambda, S3 Data Events |

```
  Data Sources                   GuardDuty                    Response
  ┌──────────────┐              ┌──────────┐              ┌──────────────┐
  │ CloudTrail   │──────────►   │          │              │ EventBridge  │
  │ VPC Flow Logs│──────────►   │ Findings │──────────►   │    │         │
  │ DNS Logs     │──────────►   │          │              │    ├► Lambda │
  │ EKS/RDS/EBS  │──────────►   └──────────┘              │    └► SNS   │
  └──────────────┘                                        └──────────────┘
```

> **Note:** GuardDuty is **passive** — it analyzes logs and metadata, it does NOT block or prevent attacks. It only generates **findings** (alerts). To take action on findings, you must set up EventBridge rules to trigger Lambda functions that remediate (e.g., isolate a compromised EC2 instance by modifying its security group).

> **Exam Tip:** If the question mentions **cryptocurrency mining detection** or **intelligent threat discovery with ML** → the answer is **GuardDuty**.

---

## 🔍 35. Amazon Inspector

**Amazon Inspector** performs **automated security assessments** on your infrastructure — scanning for vulnerabilities and unintended network exposure.

![Amazon Inspector](assets/Amazon%20Inspector.png)

| Target | How It Works |
| --- | --- |
| **EC2 Instances** | Uses **SSM Agent** — checks OS vulnerabilities + unintended network accessibility |
| **Container Images (ECR)** | Scans images as they are **pushed** to ECR |
| **Lambda Functions** | Scans function code and package dependencies as they are **deployed** |

### Key Features

| Feature | Detail |
| --- | --- |
| **Scanning** | Continuous — rescans when new CVEs are published or packages change |
| **Package Vulnerabilities** | Checks against a database of **CVE** (Common Vulnerabilities & Exposures) |
| **Network Reachability** | Checks if EC2 ports are unintentionally exposed |
| **Risk Score** | Every finding gets a **risk score** for prioritization |
| **Integration** | Reports to **AWS Security Hub** and sends findings to **EventBridge** |

> **Note:** Inspector is **scoped** — it only works with EC2 instances, ECR container images, and Lambda functions. It does NOT scan S3 buckets (that's Macie), RDS databases, or other services. For EC2, the **SSM Agent must be installed and running** — Inspector won't work without it.

> **Exam Tip:** Inspector = **vulnerability scanning** (CVEs, network exposure). GuardDuty = **threat detection** (malicious activity, compromised resources). Don't confuse them.

---

## 🔎 36. Amazon Macie

**Amazon Macie** is a fully managed data security service that uses **machine learning and pattern matching** to discover and protect sensitive data in S3.

![AWS Macie](assets/AWS%20Macie.png)

| Feature | Detail |
| --- | --- |
| **Primary Role** | Discover sensitive data — **PII** (Personally Identifiable Information) |
| **Technology** | Machine Learning + pattern matching |
| **Scope** | **S3 buckets only** |
| **Response** | Findings sent to **Amazon EventBridge** for integration |

```
  S3 Buckets ──► Amazon Macie ──► Discovers PII/Sensitive Data
                                        │
                                        ▼
                                  EventBridge ──► SNS / Lambda / SQS
                                  (notifications & automation)
```

### What Macie Detects

- Credit card numbers, Social Security Numbers
- Passport numbers, driver's license numbers
- Email addresses, phone numbers
- AWS secret keys, API credentials
- Custom data identifiers (regex patterns you define)

> **Note:** Macie is specifically for **S3 data classification** — it tells you what sensitive data exists in your buckets and where. Use it for **compliance** (GDPR, HIPAA, PCI-DSS) to ensure you know where PII is stored. It does NOT encrypt or protect the data — it only discovers and alerts.

---

## 🚨 37. Certification Exam Traps & Scenario Analysis

### 🚨 Trap 1: KMS Key Types for Cross-Account
- **Question:** You need to share an encrypted EBS snapshot with another AWS account. Can you use an AWS Managed Key?
- **Answer:** **No.** Only **Customer Managed Keys** support custom key policies needed for cross-account access. Re-encrypt the snapshot with a CMK first.

### 🚨 Trap 2: ACM Cannot Be Used with EC2
- **Question:** You want to install an ACM certificate on your EC2-based web server.
- **Answer:** **Not possible.** ACM certificates cannot be extracted. Use ACM with ALB/NLB/CloudFront/API Gateway, or get a certificate from a third-party CA (e.g., Let's Encrypt) for EC2.

### 🚨 Trap 3: ACM Certificate Region for Edge-Optimized API Gateway
- **Question:** Your API Gateway is in eu-west-1 with an Edge-Optimized endpoint. Where must the ACM certificate be?
- **Answer:** **us-east-1.** Edge-Optimized endpoints use CloudFront, which requires certificates in us-east-1 regardless of the API Gateway's region.

### 🚨 Trap 4: CloudHSM vs KMS
- **Question:** You need FIPS 140-2 Level 3 compliance with full control over key material.
- **Answer:** **CloudHSM.** While both KMS and CloudHSM support FIPS 140-2 Level 3, only CloudHSM gives you **dedicated, single-tenant hardware** with full key control.

### 🚨 Trap 5: WAF Does Not Support NLB
- **Question:** You want to attach WAF rules to your Network Load Balancer.
- **Answer:** **Not supported.** WAF only works at Layer 7 (HTTP). Use **Global Accelerator** → **ALB** → **WAF** if you need fixed IPs with WAF.

### 🚨 Trap 6: Shield Standard vs Advanced
- **Question:** You need 24/7 DDoS response team support and cost protection during attacks.
- **Answer:** **Shield Advanced.** Shield Standard only provides basic Layer 3/4 protection — no dedicated support, no cost protection.

### 🚨 Trap 7: GuardDuty vs Inspector vs Macie
- **Question:** You want to find PII stored in S3 buckets.
- **Answer:** **Macie.** GuardDuty detects threats/attacks. Inspector scans for vulnerabilities. Macie discovers sensitive data in S3.

### 🚨 Trap 8: SSM Parameter Store vs Secrets Manager for RDS
- **Question:** You need automatic rotation of RDS database credentials.
- **Answer:** **Secrets Manager.** SSM Parameter Store doesn't have built-in rotation. Secrets Manager natively integrates with RDS for auto-rotation.

### 🚨 Trap 9: KMS Multi-Region Keys Are NOT Global
- **Question:** Are KMS Multi-Region Keys truly global keys?
- **Answer:** **No.** They are a Primary + Replicas model — each replica is managed independently with its own key policies and grants. They share key material but are not a single global resource.

### 🚨 Trap 10: Imported Certificates Have No Auto-Renewal
- **Question:** You imported a third-party certificate into ACM. Will it auto-renew?
- **Answer:** **No.** Only ACM-provisioned certificates auto-renew. For imported certs, set up EventBridge monitoring (45 days before expiry) and automate renewal yourself.

---

## ✅ 38. Production Best Practices

### Encryption & Key Management
- **Use SSE-S3 or SSE-KMS by default** — enable default encryption on all S3 buckets and EBS volumes. Never leave data unencrypted at rest.
- **Use Customer Managed Keys for sensitive workloads** — they give you control over key policies, rotation schedules, and CloudTrail auditing.
- **Enable automatic key rotation** on all Customer Managed Keys — rotation is transparent to applications and preserves backward compatibility.
- **Use CloudHSM only when mandated** — for compliance requirements like FIPS 140-2 Level 3 or when regulations require dedicated hardware.

### Secrets Management
- **Use Secrets Manager for database credentials** — native RDS rotation is the killer feature. Don't store DB passwords in SSM Parameter Store.
- **Use SSM Parameter Store for configuration** — it's free, hierarchical, and integrates with CloudFormation. Use it for non-secret config.
- **Set up parameter/secret expiration notifications** — use EventBridge + Lambda to alert and auto-rotate before credentials expire.
- **Use multi-region secrets for DR** — replicate critical secrets to your disaster recovery region.

### Certificate Management
- **Always use DNS validation with Route 53** — fully automated certificate lifecycle with zero human intervention.
- **Monitor imported certificates aggressively** — set up EventBridge + AWS Config alerts at least 45 days before expiry.
- **Use ACM-provisioned certs wherever possible** — free, auto-renewing, and zero operational overhead.

### Web Application Security
- **Deploy WAF on all public-facing ALBs and API Gateways** — start with AWS Managed Rules for OWASP Top 10 coverage.
- **Use Firewall Manager in Organizations** — ensures consistent WAF rules across all accounts and auto-protects new resources.
- **Consider Shield Advanced for high-value applications** — the cost protection and DRT access can save you during a real DDoS attack.

### Threat Detection
- **Enable GuardDuty in all accounts and regions** — it's low-cost and provides ML-based threat detection with minimal configuration.
- **Enable Inspector for all EC2 instances and Lambda functions** — continuous vulnerability scanning catches new CVEs as they're published.
- **Enable Macie for S3 buckets containing user data** — discover PII before a breach, not after.
- **Always connect findings to EventBridge** — automate remediation with Lambda instead of relying on manual review.

---

## 🔥 39. High-Frequency Exam Facts

```
  ┌──────────────────────────────────────────────────────────────────────────┐
  │          SAA-C03 SECURITY & ENCRYPTION EXAM FACTS                       │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  ENCRYPTION FUNDAMENTALS                                                │
  │  ✅ In-flight = TLS/HTTPS, prevents MITM attacks                       │
  │  ✅ At-rest = server encrypts after receiving, uses data keys           │
  │  ✅ Client-side = client encrypts, server NEVER decrypts               │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  KMS                                                                    │
  │  ✅ Symmetric (AES-256) = single key, never exposed, used by AWS svcs  │
  │  ✅ Asymmetric = key pair, public key downloadable                     │
  │  ✅ AWS Owned (free) → AWS Managed (free) → Customer Managed ($1/mo)   │
  │  ✅ KMS keys are REGIONAL — cannot be used outside their region        │
  │  ✅ Multi-Region Keys share key material but are NOT global            │
  │  ✅ Cross-account snapshots require Customer Managed Keys              │
  │  ✅ Key rotation: AWS Managed = auto 1yr, Customer = must enable       │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  CLOUDHSM                                                               │
  │  ✅ Single-tenant dedicated hardware, FIPS 140-2 Level 3               │
  │  ✅ YOU manage keys entirely — AWS manages hardware only               │
  │  ✅ No free tier, integrates with KMS via Custom Key Store             │
  │  ✅ Supports SSL/TLS acceleration and Oracle TDE                       │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  SECRETS MANAGEMENT                                                     │
  │  ✅ SSM Parameter Store = free, hierarchical, no built-in rotation     │
  │  ✅ Secrets Manager = paid, auto-rotation with Lambda, native RDS      │
  │  ✅ Parameter Policies (Advanced tier) = TTL, expiration notifications  │
  │  ✅ Secrets Manager supports multi-region replication                   │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  ACM                                                                    │
  │  ✅ Free public TLS certs, auto-renewal (60 days before expiry)        │
  │  ✅ CANNOT use ACM certs on EC2 — only ALB/NLB/CloudFront/API GW      │
  │  ✅ Imported certs = NO auto-renewal, monitor via EventBridge          │
  │  ✅ Edge-Optimized API GW = cert must be in us-east-1                  │
  │  ✅ DNS Validation preferred — fully automated with Route 53           │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  WAF, SHIELD & FIREWALL MANAGER                                         │
  │  ✅ WAF = Layer 7 (HTTP), deploys on ALB/CloudFront/API GW            │
  │  ✅ WAF does NOT support NLB — use Global Accelerator + ALB            │
  │  ✅ Shield Standard = free, auto-enabled, Layer 3/4 protection         │
  │  ✅ Shield Advanced = $3000/mo, DRT team, cost protection              │
  │  ✅ Firewall Manager = centralized rules across AWS Organizations      │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  THREAT DETECTION                                                       │
  │  ✅ GuardDuty = ML-based threat detection, cryptocurrency mining       │
  │  ✅ Inspector = vulnerability scanning (CVE), EC2/ECR/Lambda only      │
  │  ✅ Macie = S3 sensitive data discovery (PII), ML + pattern matching   │
  │  ✅ All three integrate with EventBridge for automated response        │
  └──────────────────────────────────────────────────────────────────────────┘
```

