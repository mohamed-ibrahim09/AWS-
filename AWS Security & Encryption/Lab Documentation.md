# 🔒 Guided Lab: Encrypting Data at Rest by Using AWS Encryption Options

<div align="center">

![AWS](https://img.shields.io/badge/AWS-Encryption-orange?style=for-the-badge&logo=amazonaws)
![Level](https://img.shields.io/badge/Level-Associate-red?style=for-the-badge)
![KMS](https://img.shields.io/badge/KMS-Key%20Management-blue?style=for-the-badge)
![EBS](https://img.shields.io/badge/EBS-Encrypted%20Volume-success?style=for-the-badge)
![CloudTrail](https://img.shields.io/badge/CloudTrail-Audit%20Logs-yellow?style=for-the-badge)

### 🔑 AWS KMS, S3 Default Encryption, EBS Volume Encryption & CloudTrail Auditing — Hands-On Lab

*A guided, associate-level hands-on lab focused on reviewing Amazon S3 default encryption, creating AWS KMS customer managed keys, encrypting EBS volumes, observing the effects of disabling/enabling encryption keys, auditing key usage with CloudTrail, and configuring automatic key rotation.*

</div>

---

> **📎 Lab Level:** This lab is designed for the **Associate** level.
> **⏱️ Duration:** This lab requires approximately **30 minutes** to complete.

---

# 📖 Overview

In this lab, you review the default data encryption and AWS Key Management Service (AWS KMS) encryption used to encrypt data at rest. You review the default encryption of objects stored in Amazon Simple Storage Service (Amazon S3). You create an AWS KMS key and use it to encrypt objects stored in Amazon Elastic Block Store (Amazon EBS) volumes. You also observe how AWS CloudTrail provides an audit log of AWS KMS key usage and how disabling the key affects data access.

The environment simulates a real-world production scenario where organizations require:

* **Data-at-rest encryption** for regulatory compliance (HIPAA, PCI-DSS, GDPR)
* **Customer managed encryption keys** with full lifecycle control
* **Audit trails** of all encryption key usage for security monitoring
* **Key rotation** to meet periodic cryptographic requirements
* **Access control** through key policies and IAM integration

This lab introduces foundational security concepts required for:

* Cloud Security Engineering
* DevOps Engineering
* Solutions Architecture
* Compliance & Governance
* AWS Certified Solutions Architect — Associate (SAA-C03)

---

# 🎯 Lab Objectives

By completing this lab, you will successfully:

* **Review the default encryption provided by Amazon S3**

  * Understand SSE-S3 (Server-Side Encryption with Amazon S3 managed keys) as the base-level encryption.

* **Access the encrypted Amazon S3 object**

  * Upload an object and access it via its public URL — observing transparent decryption.

* **Create an AWS KMS customer managed key to encrypt and decrypt data at rest**

  * Create a symmetric AES-256 key with defined administrators and users.

* **Create and attach an encrypted data volume on an existing EC2 instance**

  * Provision an EBS volume encrypted with your KMS key and attach it to a running instance.

* **Disable and re-enable an AWS KMS key and observe the effects on data access**

  * Demonstrate that disabling a key blocks all encrypt/decrypt operations on associated resources.

* **Monitor encryption key usage by using CloudTrail event history**

  * Audit KMS API calls including CreateGrant, Decrypt, DisableKey, and GenerateDataKeyWithoutPlaintext.

* **Review key rotation**

  * Enable automatic annual rotation for the customer managed key.

---

# 🏢 Business Scenario

An organization stores sensitive data in AWS and must comply with encryption-at-rest requirements. The security team needs to:

* Ensure all S3 objects are encrypted by default
* Use customer managed encryption keys for EBS volumes to maintain full control
* Audit all encryption key usage for compliance reporting
* Demonstrate that disabling a key immediately blocks access to encrypted data
* Implement automatic key rotation to meet regulatory requirements

To achieve this, the organization uses:

* Amazon S3 (with default SSE-S3 encryption)
* Amazon EC2 & Amazon EBS (encrypted volumes)
* AWS KMS (customer managed symmetric keys)
* AWS CloudTrail (audit logging)

---

# 🛠️ AWS Services Utilized

| Service | Purpose |
| :--- | :--- |
| **🪣 Amazon S3** | Stores image objects with default server-side encryption (SSE-S3) |
| **💻 Amazon EC2** | Hosts the lab instance where the encrypted EBS volume is attached |
| **💾 Amazon EBS** | Provides encrypted block storage volumes using KMS keys |
| **🔑 AWS KMS** | Creates and manages customer managed symmetric encryption keys |
| **📋 AWS CloudTrail** | Provides audit logs of all KMS API calls and key usage events |
| **🔐 IAM** | Controls which roles can administer and use the KMS key |

---

# 🏗️ Lab Architecture

## Starting Architecture

The lab begins with:
* An **S3 bucket** (ImageBucket) to store images — with default SSE-S3 encryption
* An **EC2 instance** (LabInstance) — with an unencrypted root volume
* An **AWS KMS key** to be used for encryption operations

## Final Architecture

By the end of the lab, the architecture includes:

```
  ┌─────────────────────────────────────────────────────────────────────┐
  │                         AWS Cloud                                   │
  │                                                                     │
  │   ┌──────────────┐    ┌──────────────────────────────────────┐     │
  │   │  S3 Bucket   │    │  EC2 Instance (LabInstance)          │     │
  │   │ (ImageBucket)│    │  ┌────────────┐  ┌───────────────┐  │     │
  │   │              │    │  │ Root Volume │  │ Data Volume   │  │     │
  │   │  clock.png   │    │  │ (8 GiB)    │  │ (1 GiB) 🔒   │  │     │
  │   │  SSE-S3 🔒   │    │  │ Unencrypted│  │ KMS Encrypted │  │     │
  │   └──────────────┘    │  └────────────┘  └───────┬───────┘  │     │
  │                       └──────────────────────────┼──────────┘     │
  │                                                  │                 │
  │                              ┌───────────────────▼──────────┐     │
  │                              │        AWS KMS               │     │
  │                              │  Customer Managed Key:       │     │
  │                              │  "MyKMSKey" (AES-256)        │     │
  │                              └───────────────┬──────────────┘     │
  │                                              │                     │
  │                              ┌───────────────▼──────────────┐     │
  │                              │      AWS CloudTrail          │     │
  │                              │  Logs KMS key usage events   │     │
  │                              └──────────────────────────────┘     │
  └─────────────────────────────────────────────────────────────────────┘
```

### How Encrypted EBS Volumes Work

| Step | What Happens |
| :--- | :--- |
| **1** | User attaches encrypted EBS volume to EC2 instance. Instance receives an **encrypted data key** from the volume. |
| **2** | EC2 instance sends a request to **AWS KMS to decrypt** the encrypted data key. |
| **3** | AWS KMS **validates IAM permissions** and sends the **plaintext data key** back to EC2. |
| **4** | EC2 uses the plaintext data key (stored **in memory only**) for all encrypt/decrypt operations on the volume. |

> **Note:** The plaintext data key is **never written to disk** — it exists only in the EC2 instance's memory. If the instance is stopped or the volume is detached, the key in memory is lost. EC2 must request a new decryption from KMS on the next attachment.

---

# 🪣 Task 1 — Reviewing Default Encryption for Objects in an S3 Bucket

In this task, you upload an image file to an S3 bucket and review the default encryption provided by Amazon S3.

## Step 1: Locate the S3 Bucket and Review Encryption Settings

* Navigate to the **Amazon S3 console** → **Buckets**
* Open the bucket containing `imagebucket`
* Choose the **Properties** tab

In the **Default encryption** section, notice:

> **Server-side encryption** is automatically applied to new objects stored in this bucket.

![Default encryption settings on the S3 bucket](assets/lab_ecryption%20in%20the%20bucket%20after%20creation.png)

> **Note:** Since January 2023, Amazon S3 applies **SSE-S3** (Server-Side Encryption with Amazon S3 managed keys) as the **base level of encryption** for every bucket automatically. You don't need to configure anything — all new objects are encrypted by default with AES-256.

## Step 2: Upload a File to the Bucket

* Choose the **Objects** tab → **Upload** → **Add files**
* Select the `clock.png` file
* Expand **Permissions** → Choose **Grant public-read access**
* Acknowledge the warning: *"I understand the risk of granting public-read access"*
* Choose **Upload**

![Uploading the clock image to the S3 bucket](assets/lab_uploading%20the%20clock%20image%20to%20the%20bucket.png)

## Step 3: Review Object Encryption Settings

* Open the `clock.png` object properties

In the **Server-side encryption settings** section, notice:

* **Encryption type:** Server-side encryption with Amazon S3 managed keys (SSE-S3)
* The encryption is enabled and the message reads: *"Server-side encryption protects data at rest."*

![Server-side encryption settings on the object](assets/lab_the%20server%20side%20ecryption%20settings.png)

## Step 4: Access the Encrypted Object

* In the **Object overview** section, choose the **Object URL**

![The image is accessible via the public S3 URL](assets/lab_the%20url%20is%20working%20from%20the%20S3.png)

The clock image opens in a browser tab. The object is encrypted at rest, but Amazon S3 **transparently decrypts** it when accessed — you see the image as if it were unencrypted.

> **Note:** SSE-S3 decryption is fully transparent to the user. When you (or any authorized client) request the object, S3 automatically decrypts it before returning it. You never interact with the encryption key — AWS manages the entire lifecycle of SSE-S3 keys.

---

# 🔑 Task 2 — Creating an AWS KMS Key

In this task, you create a **customer managed AWS KMS key**. This key will be used to generate, encrypt, and decrypt **data keys** that are shared with Amazon EC2 for encrypting EBS volumes.

## Step 1: Navigate to KMS and Create a Key

* Open the **AWS KMS console** → **Customer managed keys** → **Create key**

## Step 2: Configure Key Type

* **Key type:** Symmetric

![Configuring the KMS key — symmetric AES-256](assets/lab_configuring%20the%20key.png)

> **Note:** Symmetric keys use **AES-256** encryption. The key never leaves AWS KMS unencrypted — all cryptographic operations are performed inside KMS. Symmetric keys are required for encrypting EBS volumes, S3 objects (SSE-KMS), and most other AWS service integrations.

## Step 3: Set Key Alias

* **Alias:** `MyKMSKey`
* Choose **Next**

## Step 4: Define Key Administrative Permissions

* For **Key administrators**, search for and select the `voclabs` role

![Defining key administrators](assets/lab_definning%20the%20key%20permissions.png)

> **Note:** **Key administrators** can manage the key (enable, disable, delete, modify policies) but cannot necessarily **use** it for encryption/decryption. Administrative permissions and usage permissions are separate — this is the principle of **separation of duties**.

## Step 5: Define Key Usage Permissions

* For **Key users**, search for and select the `voclabs` role again

![Defining key users](assets/lab_definning%20the%20key%20users.png)

> **Note:** **Key users** are the IAM principals (users/roles) that can use the key for encrypt and decrypt operations. In this lab, the same role is both admin and user — in production, you would typically separate these roles for security.

## Step 6: Review and Finish

* Review the configuration on the **Review** page
* Choose **Finish**

Your `MyKMSKey` is now listed under **Customer managed keys** and is ready for use.

> **Note:** If you see older keys with status **"Pending deletion"**, they are from previous lab attempts. KMS requires a minimum **7-day waiting period** before actually deleting a key — this is a safety mechanism to prevent accidental data loss.

---

# 💾 Task 3 — Creating and Attaching an Encrypted Data Volume on an EC2 Instance

In this task, you create an encrypted EBS volume using the KMS key you just created and attach it to the EC2 instance. When attached, EC2 retrieves the data key from AWS KMS to decrypt the volume data.

## Step 1: Observe the Existing Root Volume

* Navigate to **Amazon EC2 console** → **Instances**
* Note the **Availability Zone** of `LabInstance` (you'll need this later)
* Choose the **Instance ID** link → **Storage** tab

In the **Block devices** section, notice the root volume is **not encrypted**:

![The attached root volume is not encrypted](assets/lab_the%20attached%20volume%20is%20not%20encrypted.png)

> **Note:** The root volume contains the guest operating system. It was created when the EC2 instance launched and uses the default (unencrypted) configuration. In production, you should **always enable default EBS encryption** at the account level so all new volumes are automatically encrypted.

## Step 2: Create a New Encrypted Volume

* Navigate to **Volumes** → **Create volume**
* Configure the following:

| Setting | Value |
| :--- | :--- |
| **Volume type** | Default (gp3) |
| **Size (GiB)** | `1` |
| **Availability Zone** | Same as LabInstance |
| **Encrypt this volume** | ✅ Checked |
| **KMS key** | `MyKMSKey` |

![Creating the encrypted EBS volume with MyKMSKey](assets/lab_creating%20the%20encrypted%20volume.png)

* Choose **Create volume**

> **Note:** The KMS key details displayed during volume creation show the key ARN, alias, and type. The volume will be encrypted using **envelope encryption**: KMS generates a data key, encrypts it with `MyKMSKey`, and stores the encrypted data key with the volume. The plaintext data key is used for actual data encryption and then discarded.

## Step 3: Attach the Volume to the EC2 Instance

* Choose the volume link → **Actions** → **Attach volume**
* For **Instance**, choose your EC2 instance from the dropdown
* A **Device name** is automatically allocated (e.g., `/dev/sdf`)
* Choose **Attach volume**

![Attaching the encrypted volume to the instance](assets/lab_attaching%20the%20volume.png)

## Step 4: Verify Both Volumes on the Instance

* Navigate to **EC2** → **Instances** → select **LabInstance** → **Storage** tab

Two volumes are now attached:

| Volume | Size | Encrypted | KMS Key |
| :--- | :--- | :--- | :--- |
| Root volume | 8 GiB | ❌ No | — |
| Data volume | 1 GiB | ✅ Yes | MyKMSKey (Key ID displayed) |

> **Note:** At this point, the EC2 instance has already communicated with KMS behind the scenes. When the encrypted volume was attached, EC2 sent a **Decrypt** request to KMS to obtain the plaintext data key. KMS validated the IAM permissions and returned the key. EC2 stores this key **in memory** for ongoing encrypt/decrypt operations. You'll see evidence of these API calls in CloudTrail later.

---

# 🚫 Task 4 — Disabling the Encryption Key and Observing the Effects

In this task, you disable the KMS key to demonstrate that **disabling a key immediately blocks all encrypt/decrypt operations** on resources that depend on it.

## Step 1: Disable the KMS Key

* Navigate to the **AWS KMS console** → **Customer managed keys**
* Select **MyKMSKey** → **Key actions** → **Disable**
* Confirm: *"Confirm that you want to disable this key"*
* Choose **Disable key**

![Disabling the MyKMSKey](assets/lab_disabling%20the%20key.png)

> **⚠️ Warning:** Disabling a KMS key is a **reversible** action (unlike scheduling deletion). However, while disabled, **no AWS service can use the key** for any cryptographic operation — all encrypt, decrypt, and generate data key calls will fail.

## Step 2: Detach the Encrypted Volume

To test the effect, you must first detach the volume. This is because EC2 caches the plaintext data key in memory — while the key is in memory, the volume continues to work even if the KMS key is disabled.

* Navigate to **EC2** → **Volumes**
* Choose your encrypted volume → **Actions** → **Detach volume** → **Detach**

> **Note:** Amazon EBS **retains the encrypted data key** for later use. However, the cached plaintext data key in EC2 memory is lost when the volume is detached. On re-attachment, EC2 must request KMS to decrypt the data key again — which will fail if the KMS key is disabled.

## Step 3: Attempt to Re-attach the Volume

* Choose **Actions** → **Attach volume**
* For **Instance**, choose your EC2 instance
* Choose **Attach volume**

**Expected result:** The operation **fails** with an error:

![Volume cannot be attached — KMS key is disabled](assets/lab_can't%20attach%20the%20volume.png)

> *"Volume vol-XXXXXXXXX cannot be attached. The encrypted volume was unable to access the KMS key."*

This confirms that **disabling a KMS key immediately prevents access to all data encrypted with that key**. The encrypted data key stored on the volume cannot be decrypted because the master key (MyKMSKey) is disabled.

## Step 4: Analyze CloudTrail Event History

* Navigate to the **CloudTrail console** → **Event history**

### Review the DisableKey Event

* Choose the **DisableKey** event

![CloudTrail DisableKey event record](assets/lab_cloudtrail%20disable%20key.png)

The event record shows:
* **Event name:** `DisableKey`
* **Event source:** `kms.amazonaws.com`
* **Key ID:** The ARN of `MyKMSKey`
* **Principal:** The `voclabs` role that performed the action

### Review the AttachVolume Failure Event

* Return to **Event history** → choose the **AttachVolume** event

The details show the request to attach the volume was **unsuccessful** because:

1. EC2 detected the volume was encrypted with `MyKMSKey`
2. EC2 contacted KMS to decrypt the data key
3. KMS **denied the request** because the key was disabled
4. The attach operation failed

> **Note:** This is a critical security feature — if a key is suspected of being compromised, you can **immediately disable it** to cut off access to all encrypted data across all services that use it. This is faster and safer than trying to individually revoke access to each encrypted resource.

## Step 5: Re-enable the KMS Key and Re-attach

* Navigate to **AWS KMS console** → **Customer managed keys**
* Select **MyKMSKey** → **Key actions** → **Enable**

![Re-enabling the KMS key](assets/lab_enabling%20the%20key.png)

* Navigate to **EC2** → **Volumes**
* Select your volume → **Actions** → **Attach volume**
* Choose your instance → **Attach volume**

✅ The volume attaches successfully now that the key is re-enabled.

---

# 📋 Task 5 — Analyzing AWS KMS Activity by Using CloudTrail

In this task, you access the CloudTrail event history to find events related to your encryption operations. CloudTrail's audit log functionality is a critical security feature for monitoring how KMS keys are used in your account.

## Step 1: Filter Events by KMS Source

* Navigate to the **CloudTrail console** → **Event history**
* Under **Lookup attributes**, change the dropdown from **Read-only** to **Event source**
* In the search box, enter `kms` → choose **kms.amazonaws.com**

This filters the event history to show **only KMS-related API calls**.

## Step 2: Analyze the CreateGrant Event

* Choose the **CreateGrant** event link

![CreateGrant event record in CloudTrail](assets/lab_creategrant%20in%20cloudtrail.png)

**Analysis:** The `CreateGrant` event allows AWS principals to use KMS keys in cryptographic operations. When you attached the encrypted EBS volume, EC2 sent a `CreateGrant` request to KMS so it could **decrypt the data key**. The grant is a temporary permission that allows EC2 to use the key for the lifetime of the volume attachment.

Key details in the event record:
* **principalId:** The IAM role making the request
* **eventName:** `CreateGrant`
* **keyId:** The ARN of `MyKMSKey`
* **Resources:** The EBS volume object

> **Note:** Grants are a powerful but often misunderstood KMS feature. They provide **temporary, scoped permissions** without modifying the key policy. AWS services like EC2 and RDS use grants internally when they need to encrypt/decrypt data on your behalf.

## Step 3: Analyze the Decrypt Event

* Return to **Event history** → choose a **Decrypt** event

![Decrypt event record in CloudTrail](assets/lab_decrypt%20in%20cloudtrail.png)

**Analysis:** The `Decrypt` event follows a successful `CreateGrant`. The record shows EC2 used `MyKMSKey` to decrypt the encrypted data key. This plaintext data key is then used to encrypt and decrypt the actual data on the EBS volume.

Key details:
* **eventName:** `Decrypt`
* **keyId:** The ARN of `MyKMSKey`
* **Resources:** The EBS volume and KMS key

> **Note:** If you don't see the Decrypt event immediately, wait a few minutes — CloudTrail events can take up to **15 minutes** to appear in the event history.

## Step 4: Review Additional Events

Return to the Event history and examine these additional events:

| Event Name | What Happened |
| :--- | :--- |
| **GenerateDataKeyWithoutPlaintext** | KMS generated an encrypted data key for the EBS volume — the plaintext version was NOT returned (it's provided separately via Decrypt) |
| **RetireGrant** | A previously issued grant was retired after the volume was detached |
| **DisableKey** | You disabled `MyKMSKey` in Task 4 |
| **EnableKey** | You re-enabled `MyKMSKey` in Task 4 |

> **Note:** CloudTrail logs **all** KMS API activity. By evaluating these log entries, you can determine the past usage of any KMS key — who used it, when, and for what purpose. This is essential for **compliance audits** and **incident investigations**. CloudTrail Event History shows the last **90 days** of activity. For longer retention, create a **CloudTrail Trail** to store events in S3.

---

# 🔄 Task 6 — Reviewing Key Rotation

AWS KMS supports **automatic key rotation** only for symmetric encryption KMS keys with key material that AWS KMS creates. Automatic rotation is optional for customer managed KMS keys.

## Step 1: Enable Automatic Rotation

* Navigate to the **AWS KMS console** → **Customer managed keys**
* Choose **MyKMSKey**
* Choose the **Key rotation** tab
* Select **Automatically rotate this KMS key every year**
* Choose **Save**

![Enabling automatic key rotation for MyKMSKey](assets/lab_enabling%20the%20key%20rotation.png)

A confirmation message appears: *"Key rotation updated."*

> **Note:** When automatic rotation is enabled, KMS creates **new key material** for the key every year. However, the **key ID, key ARN, and key alias remain the same** — so your applications and AWS service integrations continue to work without any changes.

### How Key Rotation Works

```
  Year 1: MyKMSKey → Key Material v1  (active for encrypt + decrypt)
  Year 2: MyKMSKey → Key Material v2  (active for encrypt)
                   → Key Material v1  (retained for decrypt only)
  Year 3: MyKMSKey → Key Material v3  (active for encrypt)
                   → Key Material v2  (retained for decrypt only)
                   → Key Material v1  (retained for decrypt only)
```

| Behavior | Detail |
| :--- | :--- |
| **New encryptions** | Always use the **latest** key material |
| **Old data** | Can still be decrypted using the **previous** key material (automatically) |
| **Key ID** | Stays the **same** — rotation is transparent to applications |
| **Frequency** | Every **1 year** (365 days) when enabled |
| **Imported keys** | ❌ Cannot use automatic rotation — must rotate manually using aliases |

> **Note:** Key rotation does NOT re-encrypt existing data. Data encrypted with older key material remains encrypted with that material. When you access old data, KMS automatically uses the correct (older) key material to decrypt it. This is why old key material is **never deleted** — it's retained indefinitely.

---

# 🧪 Lab Validation

The encryption environment was successfully validated through:

* ✅ Reviewing default SSE-S3 encryption on an S3 bucket
* ✅ Uploading and accessing an encrypted S3 object via its public URL
* ✅ Creating a customer managed KMS key (MyKMSKey — AES-256 symmetric)
* ✅ Defining key administrators and key users via IAM roles
* ✅ Creating an encrypted EBS volume using the KMS key
* ✅ Attaching the encrypted volume to an EC2 instance
* ✅ Disabling the KMS key and confirming that volume attachment fails
* ✅ Reviewing CloudTrail events (DisableKey, AttachVolume failure)
* ✅ Re-enabling the KMS key and successfully re-attaching the volume
* ✅ Analyzing CloudTrail events (CreateGrant, Decrypt, GenerateDataKeyWithoutPlaintext)
* ✅ Enabling automatic annual key rotation for MyKMSKey

---

# 🏆 Key Learning Outcomes

This lab demonstrates several foundational AWS security and encryption concepts:

* Understanding the difference between SSE-S3, SSE-KMS, and client-side encryption
* Creating and managing customer managed KMS keys with proper IAM permissions
* Using envelope encryption for EBS volumes (data key + master key architecture)
* Observing the real-world impact of disabling/enabling encryption keys on data access
* Auditing encryption key usage through CloudTrail event history
* Configuring automatic key rotation for compliance requirements
* Understanding the security principle that **disabling a key = instant data lockout**

---

# 📚 Conclusion

This lab provides practical, associate-level experience with AWS encryption services — the backbone of data security in the cloud.

The workflow closely mirrors real-world enterprise security operations where engineers must:

* Ensure all data is encrypted at rest (S3, EBS, RDS)
* Manage encryption keys with proper access controls and separation of duties
* Audit all key usage for compliance and incident response
* Implement key rotation to meet regulatory requirements
* Respond to security incidents by disabling compromised keys

Mastering these encryption concepts forms a critical foundation for careers in:

* Cloud Security Engineering
* DevOps Engineering
* Solutions Architecture
* Compliance & Governance
* Site Reliability Engineering (SRE)
* Security Operations (SecOps)

---

<div align="center">

### 🔒 Built with AWS Cloud Security Infrastructure

**AWS KMS • Amazon S3 • Amazon EBS • Amazon EC2 • AWS CloudTrail • Encryption at Rest**

</div>
