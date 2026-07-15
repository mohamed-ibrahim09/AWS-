# 🛡️ Guided Lab: Exploring AWS Identity and Access Management (IAM)

<div align="center">

![AWS](https://img.shields.io/badge/AWS-IAM-orange?style=for-the-badge&logo=amazonaws)
![Level](https://img.shields.io/badge/Level-Associate-red?style=for-the-badge)
![IAM](https://img.shields.io/badge/IAM-Users%20%26%20Groups-blue?style=for-the-badge)
![Policies](https://img.shields.io/badge/Policies-Managed%20%26%20Inline-success?style=for-the-badge)
![EC2](https://img.shields.io/badge/EC2-Access%20Control-yellow?style=for-the-badge)

### 🔐 IAM Users, Groups, Policies & Permission Testing — Hands-On Lab

*A guided, associate-level hands-on lab focused on exploring pre-created IAM users and groups, inspecting managed and inline IAM policies, adding users to groups based on job function, and testing the real-world effects of IAM policies on AWS service access.*

</div>

---

> **📎 Lab Level:** This lab is designed for the **Associate** level.
> **⏱️ Duration:** This lab requires approximately **40 minutes** to complete.

---

# 📖 Overview

In this lab, you explore users and groups and inspect the associated policies in the AWS Identity and Access Management (IAM) service. You also add users to the groups and verify the permissions that are inherited by them.

IAM is one of the most fundamental AWS services — it controls **who** can access **what** in your AWS account. Understanding how users, groups, and policies work together is essential for securing any AWS environment.

The environment simulates a real-world production scenario where organizations require:

* **Role-based access control (RBAC)** to grant permissions based on job function
* **Managed policies** for standardized, reusable permission sets
* **Inline policies** for specific, tightly-scoped permissions
* **Group-based permission inheritance** to simplify user management at scale
* **Least privilege access** to ensure users only have the permissions they need

This lab introduces foundational IAM concepts required for:

* Cloud Security Engineering
* DevOps Engineering
* Solutions Architecture
* Compliance & Governance
* AWS Certified Solutions Architect — Associate (SAA-C03)

---

# 🎯 Lab Objectives

By completing this lab, you will successfully:

* **Explore pre-created IAM users and groups**

  * Navigate the IAM console to review users, their permissions, group memberships, and security credentials.

* **Inspect IAM policies as they were applied to the pre-created groups**

  * Read and understand JSON policy documents, including the Effect, Action, and Resource elements.

* **Follow a real-world scenario, while adding users to groups with specific capabilities enabled**

  * Assign users to groups based on their job function, inheriting group-level permissions.

* **Locate and use the IAM sign-in URL**

  * Find the account-specific IAM sign-in link and use it to test user access.

* **Test the effects of policies on service access**

  * Sign in as different users and verify that permissions allow or deny access to specific AWS services.

---

# 🏢 Business Scenario

Your company is growing its use of AWS services and is using many Amazon EC2 instances and Amazon S3 buckets. You want to give access to new staff based on their job function, as indicated in the following table:

| User | In Group | Permissions |
| :--- | :--- | :--- |
| **user-1** | S3-Support | Read-only access to Amazon S3 |
| **user-2** | EC2-Support | Read-only access to Amazon EC2 |
| **user-3** | EC2-Admin | View, Start, and Stop Amazon EC2 instances |

This scenario demonstrates **role-based access control (RBAC)** — the industry standard for managing permissions in enterprise environments. Instead of assigning policies directly to individual users, you assign policies to groups and then add users to the appropriate group based on their role.

---

# 🛠️ AWS Services Utilized

| Service | Purpose |
| :--- | :--- |
| **🔐 IAM Users** | Individual identities representing people who need AWS access |
| **👥 IAM Groups** | Collections of users that share the same permission set |
| **📜 IAM Policies (Managed)** | Pre-built, reusable policies maintained by AWS or administrators |
| **📝 IAM Policies (Inline)** | Custom policies embedded directly in a single group or user |
| **💻 Amazon EC2** | Target service for testing read-only and admin-level access |
| **🪣 Amazon S3** | Target service for testing read-only access |

---

# 🏗️ Lab Architecture

## Starting Architecture

The lab begins with:
* **Three IAM users** — `user-1`, `user-2`, `user-3` — with no group memberships
* **Three IAM groups** — `S3-Support`, `EC2-Support`, `EC2-Admin` — with pre-attached policies
* **One EC2 instance** — running and available for permission testing
* **S3 buckets** — available for permission testing

## Final Architecture

By the end of the lab, users are assigned to their respective groups and inherit permissions:

```
  ┌──────────────────────────────────────────────────────────────────────────┐
  │                            AWS Account                                   │
  │                                                                          │
  │   ┌─────────────────────────────────────────────────────────────────┐   │
  │   │                    IAM Groups & Policies                         │   │
  │   │                                                                  │   │
  │   │  ┌──────────────┐  ┌──────────────┐  ┌───────────────────────┐ │   │
  │   │  │  S3-Support  │  │ EC2-Support  │  │     EC2-Admin         │ │   │
  │   │  │              │  │              │  │                       │ │   │
  │   │  │ Managed:     │  │ Managed:     │  │ Inline:               │ │   │
  │   │  │ AmazonS3     │  │ AmazonEC2    │  │ EC2-Admin-Policy      │ │   │
  │   │  │ ReadOnly     │  │ ReadOnly     │  │ (Describe/Start/Stop) │ │   │
  │   │  │ Access       │  │ Access       │  │                       │ │   │
  │   │  └──────┬───────┘  └──────┬───────┘  └───────────┬───────────┘ │   │
  │   │         │                 │                       │             │   │
  │   └─────────┼─────────────────┼───────────────────────┼─────────────┘   │
  │             │                 │                       │                  │
  │       ┌─────▼─────┐    ┌─────▼─────┐           ┌─────▼─────┐           │
  │       │  user-1   │    │  user-2   │           │  user-3   │           │
  │       │ S3 Support│    │EC2 Support│           │ EC2 Admin │           │
  │       └───────────┘    └───────────┘           └───────────┘           │
  │                                                                          │
  │   ┌──────────────────┐         ┌──────────────────────────────────┐     │
  │   │  Amazon S3       │         │  Amazon EC2                      │     │
  │   │  (Buckets)       │         │  (Running Instance)              │     │
  │   │  ✅ user-1 read  │         │  ✅ user-2 read  ✅ user-3 admin│     │
  │   │  ❌ user-2 deny  │         │  ❌ user-1 deny                  │     │
  │   └──────────────────┘         └──────────────────────────────────┘     │
  └──────────────────────────────────────────────────────────────────────────┘
```

### IAM Policy Structure

Every IAM policy statement follows this structure:

| Element | Description |
| :--- | :--- |
| **Effect** | Says whether to `Allow` or `Deny` the permissions |
| **Action** | Specifies the API calls that can be made against an AWS service (e.g., `cloudwatch:ListMetrics`) |
| **Resource** | Defines the scope of entities covered by the policy rule (e.g., a specific S3 bucket; an asterisk `*` means any resource) |

---

# 🔍 Task 1 — Exploring Users, Groups, and Inspecting Policies

In this task, you explore the users and groups that were created for you in IAM.

## Step 1: Navigate to IAM Users

* Note the **Region** you are in (displayed in the upper-right corner) — you may need this later
* Navigate to the **IAM console** → **Users**

The following IAM users were pre-created:

| User | Permissions | Group Membership |
| :--- | :--- | :--- |
| **user-1** | None | None |
| **user-2** | None | None |
| **user-3** | None | None |

## Step 2: Inspect user-1

* Choose the name of **user-1**
* Choose the **Permissions** tab

Notice that user-1 **does not have any permissions**.

* Choose the **Groups** tab

Notice that user-1 is **not a member of any groups**.

* Choose the **Security credentials** tab

![Security credentials tab showing user-1 has a console password assigned](assets/lab_security%20crediantials.png)

> **Note:** Notice that user-1 is assigned a **Console password**. This allows the user to access the AWS Management Console. At this point, the user can sign in but has no permissions to do anything — this is the principle of **least privilege** in action.

## Step 3: Inspect the EC2-Support Group

* In the left navigation pane, choose **User groups**
* Choose the name of the **EC2-Support** group
* Choose the **Permissions** tab

This group has a managed policy called **AmazonEC2ReadOnlyAccess** associated with it.

![EC2-Support group with AmazonEC2ReadOnlyAccess managed policy](assets/lab_EC2%20support%20permissions.png)

> **Note:** Managed policies are prebuilt policies (built either by AWS or by your administrators) that can be attached to IAM users and groups. When the policy is updated, the changes to the policy are **immediately applied** against all users and groups that are attached to the policy.

* Choose the link for the **AmazonEC2ReadOnlyAccess** policy
* Choose the **JSON** tab

![AmazonEC2ReadOnlyAccess policy JSON — granting List and Describe permissions](assets/lab_EC2%20Readonlyaccess.png)

This policy grants permission to **List** and **Describe** (view) information about Amazon EC2, Elastic Load Balancing, Amazon CloudWatch, and Amazon EC2 Auto Scaling. This ability to view resources, but not modify them, is ideal for assigning to a **support role**.

## Step 4: Inspect the S3-Support Group

* In the left navigation pane, choose **User groups**
* Choose the name of the **S3-Support** group
* Choose the **Permissions** tab

The S3-Support group has the **AmazonS3ReadOnlyAccess** policy attached.

* Choose the link for the **AmazonS3ReadOnlyAccess** policy
* Choose the **JSON** tab

This policy has permissions to **Get** and **List** for all resources in Amazon S3.

> **Note:** The `AmazonS3ReadOnlyAccess` policy allows users to browse S3 buckets and view object contents, but they **cannot** upload, delete, or modify any objects. This is a standard read-only managed policy maintained by AWS.

## Step 5: Inspect the EC2-Admin Group

* In the left navigation pane, choose **User groups**
* Choose the name of the **EC2-Admin** group
* Choose the **Permissions** tab

![EC2-Admin group with EC2-Admin-Policy inline policy](assets/lab_EC2%20admin%20permissions.png)

This group is **different from the other two**. Instead of a managed policy, the group has an **inline policy**, which is a policy assigned to just one user or group. Inline policies are typically used to apply permissions for **specific situations**.

* Choose the name of the **EC2-Admin-Policy** policy
* Choose the **JSON** tab

This policy grants permission to:

* **Describe** information about Amazon EC2 instances
* **Start** instances
* **Stop** instances

> **Note:** The key difference between managed and inline policies:
> * **Managed policies** are reusable, versioned, and can be attached to multiple users/groups
> * **Inline policies** are embedded directly within a single user, group, or role — if the group is deleted, the inline policy is also deleted

* Choose **Cancel** to close the policy, then choose **Continue**

---

# 👥 Task 2 — Adding Users to Groups

You recently hired staff into roles that require specific AWS access. In this task, you add each user to their appropriate group so they inherit the necessary permissions through the group's attached policy.

> **Note:** Ignore any "not authorized" errors that appear during this task. They are caused by your lab account having limited permissions and don't impact your ability to complete the lab.

## Task 2.1: Add user-1 to the S3-Support Group

You hired **user-1** into a role where they will provide support for Amazon S3.

* In the left navigation pane, choose **User groups**
* Choose the name of the **S3-Support** group
* On the **Users** tab, choose **Add users**
* Select **user-1**, and choose **Add users**

![Adding user-1 to the S3-Support group](assets/lab_adding%20user-1%20to%20group.png)

> **Note:** On the Users tab, verify that user-1 was added to the group. user-1 now inherits the **AmazonS3ReadOnlyAccess** policy — they can view S3 buckets and objects but cannot modify anything.

## Task 2.2: Add user-2 to the EC2-Support Group

You hired **user-2** into a role where they will provide support for Amazon EC2.

* Use the same steps to add **user-2** to the **EC2-Support** group
* Verify that user-2 is now part of the EC2-Support group

> **Note:** user-2 now inherits the **AmazonEC2ReadOnlyAccess** policy — they can view EC2 instances, load balancers, and CloudWatch metrics but cannot start, stop, or terminate any resources.

## Task 2.3: Add user-3 to the EC2-Admin Group

You hired **user-3** as your Amazon EC2 administrator to manage your EC2 instances.

* Use the same steps to add **user-3** to the **EC2-Admin** group
* Verify that user-3 is now part of the EC2-Admin group

> **Note:** user-3 now inherits the **EC2-Admin-Policy** inline policy — they can view, start, and stop EC2 instances.

## Verification

* In the navigation pane, choose **User groups**
* Each group should have a **1** in the **Users** column

| Group | Users | Policy Type | Policy Name |
| :--- | :--- | :--- | :--- |
| **S3-Support** | 1 (user-1) | Managed | AmazonS3ReadOnlyAccess |
| **EC2-Support** | 1 (user-2) | Managed | AmazonEC2ReadOnlyAccess |
| **EC2-Admin** | 1 (user-3) | Inline | EC2-Admin-Policy |

> **Note:** If you do not have a 1 for the Users column for a group, revisit the previous steps to ensure that each user is assigned to a group as shown in the Business Scenario section.

---

# 🧪 Task 3 — Signing In and Testing User Permissions

In this task, you test the permissions inherited by IAM users in the console. You sign in as each user and verify that their group-level policies correctly allow or deny access to specific AWS services.

## Task 3.1: Get the Console Sign-in URL

* In the navigation pane on the left, choose **Dashboard**
* Notice the **Sign-in URL for IAM users in this account** section at the top of the page

The sign-in URL looks similar to:

```
https://123456789012.signin.aws.amazon.com/console
```

* **Copy** the sign-in link to a text editor — you will use it to test each user

> **Note:** This is the **account-specific IAM sign-in URL**. Unlike the root user sign-in page, this URL directs IAM users to a sign-in form pre-populated with the account ID. Each AWS account has a unique 12-digit account ID embedded in this URL.

---

## Task 3.2: Test user-1 Permissions (S3-Support)

* Open a **private/incognito** window in your browser
* Paste the sign-in link and press **ENTER**

Sign in with the following credentials:

| Field | Value |
| :--- | :--- |
| **IAM user name** | `user-1` |
| **Password** | `Lab-Password1` |

### ✅ Test S3 Access — Expected: ALLOWED

* Choose **Services** → **S3**
* Choose the name of one of the buckets and browse the contents

![user-1 successfully browsing S3 bucket contents](assets/lab_user-1%20bucket.png)

> **✅ Result:** user-1 can **view S3 buckets and objects** — because they are a member of the S3-Support group with the **AmazonS3ReadOnlyAccess** policy.

### ❌ Test EC2 Access — Expected: DENIED

* Choose **Services** → **EC2**
* In the left navigation pane, choose **Instances**

![user-1 denied access to EC2 instances — not authorized](assets/lab_user-1%20failed%20to%20intial%20instance.png)

> **❌ Result:** user-1 **cannot see any EC2 instances** — an error message says *"you are not authorized to perform this operation."* This user has no permissions to use Amazon EC2 because the S3-Support group only grants S3 access.

* Sign out user-1: upper-right corner → choose **user-1** → **Sign Out**

---

## Task 3.3: Test user-2 Permissions (EC2-Support)

* Paste the sign-in link into the private browser again
* Sign in with the following credentials:

| Field | Value |
| :--- | :--- |
| **IAM user name** | `user-2` |
| **Password** | `Lab-Password2` |

### ✅ Test EC2 Access (Read-Only) — Expected: ALLOWED

* Choose **Services** → **EC2**
* In the left navigation pane, choose **Instances**

You are now able to see an EC2 instance. However, you **cannot make any changes** to Amazon EC2 resources because you have read-only permissions.

> **Note:** If you cannot see an EC2 instance, your Region might be incorrect. In the upper-right corner of the page, choose the Region name, and then choose the Region that you were in at the beginning of the lab.

### ❌ Test EC2 Stop — Expected: DENIED

* Select the EC2 instance
* Choose **Instance state** → **Stop instance** → **Stop**

![user-2 denied permission to stop EC2 instance — not authorized](assets/lab_user-2%20failed%20to%20stop%20instance.png)

> **❌ Result:** An error message appears: *"You are not authorized to perform this operation."* This demonstrates that the **AmazonEC2ReadOnlyAccess** policy only allows viewing information without making changes.

### ❌ Test S3 Access — Expected: DENIED

* Choose **Services** → **S3**

> **❌ Result:** An error message says *"You don't have permissions to list buckets"* because user-2 does not have permissions to use Amazon S3. The EC2-Support group only grants EC2 read access.

* Sign out user-2: upper-right corner → choose **user-2** → **Sign Out**

---

## Task 3.4: Test user-3 Permissions (EC2-Admin)

* Paste the sign-in link into the private browser again
* Sign in with the following credentials:

| Field | Value |
| :--- | :--- |
| **IAM user name** | `user-3` |
| **Password** | `Lab-Password3` |

### ✅ Test EC2 Access (Admin) — Expected: ALLOWED

* Choose **Services** → **EC2**
* In the left navigation pane, choose **Instances**

An EC2 instance is listed. As an Amazon EC2 Administrator, this user should have permissions to **Stop** the EC2 instance.

> **Note:** If you cannot see an EC2 instance, your Region might be incorrect. In the upper-right corner, choose the Region name and select the Region from the beginning of the lab.

### ✅ Test EC2 Stop — Expected: ALLOWED

* Select the EC2 instance
* Choose **Instance state** → **Stop instance** → **Stop**

![user-3 successfully stopping the EC2 instance — action permitted](assets/lab_user-1%20success%20to%20stop%20instance.png)

> **✅ Result:** This time, the action is **successful** because user-3 has permissions to stop EC2 instances through the **EC2-Admin-Policy**. The Instance state changes to **Stopping** and starts to shut down.

* Close your private browser window

---

# ✅ Lab Validation

The IAM environment was successfully validated through:

* ✅ Explored pre-created **IAM users** (user-1, user-2, user-3) — confirming no initial permissions
* ✅ Reviewed **security credentials** — confirming console password assignment
* ✅ Inspected the **EC2-Support** group — with managed **AmazonEC2ReadOnlyAccess** policy
* ✅ Inspected the **S3-Support** group — with managed **AmazonS3ReadOnlyAccess** policy
* ✅ Inspected the **EC2-Admin** group — with inline **EC2-Admin-Policy** (Describe/Start/Stop)
* ✅ Added **user-1** to the **S3-Support** group
* ✅ Added **user-2** to the **EC2-Support** group
* ✅ Added **user-3** to the **EC2-Admin** group
* ✅ Located and copied the **IAM sign-in URL**
* ✅ Tested **user-1**: ✅ S3 read access | ❌ EC2 access denied
* ✅ Tested **user-2**: ✅ EC2 read access | ❌ EC2 stop denied | ❌ S3 access denied
* ✅ Tested **user-3**: ✅ EC2 read access | ✅ EC2 stop successful

---

# 🏆 Key Learning Outcomes

This lab demonstrates several foundational AWS IAM and access control concepts:

* Understanding the **IAM hierarchy**: Users → Groups → Policies — and how permissions are inherited
* Differentiating between **managed policies** (reusable, AWS-maintained) and **inline policies** (single-use, tightly-scoped)
* Reading and interpreting **JSON policy documents** with Effect, Action, and Resource elements
* Implementing **role-based access control (RBAC)** by assigning users to groups based on job function
* Understanding the **principle of least privilege** — users start with no permissions and gain only what they need
* Experiencing **permission boundaries** first-hand — seeing how policies allow or deny access to specific services
* Using the **IAM sign-in URL** for account-specific user authentication
* Verifying that **group membership drives access** — adding a user to a group immediately grants them the group's permissions

---

# 📚 Conclusion

This lab provides practical, associate-level experience with AWS Identity and Access Management — the cornerstone of AWS security.

The workflow closely mirrors real-world enterprise IAM operations where engineers must:

* **Design group structures** that map to organizational roles and job functions
* **Select the right policy type** (managed vs. inline) based on the use case
* **Apply least privilege access** to ensure users can only perform actions required for their role
* **Test and validate permissions** before granting access to production resources
* **Use IAM sign-in URLs** to manage multi-user access to shared AWS accounts

Mastering these IAM concepts forms a critical foundation for careers in:

* Cloud Security Engineering
* DevOps Engineering
* Solutions Architecture
* Compliance & Governance
* Site Reliability Engineering (SRE)
* Identity & Access Management (IAM) Administration

---

<div align="center">

### 🛡️ Built with AWS Identity & Access Management

**IAM Users • IAM Groups • Managed Policies • Inline Policies • Amazon EC2 • Amazon S3 • RBAC**

</div>
