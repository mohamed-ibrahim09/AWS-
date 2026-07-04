# ☁️ AWS S3 Static Website & Data Management Lab

<div align="center">

![AWS](https://img.shields.io/badge/AWS-S3-orange?style=for-the-badge\&logo=amazonaws)
![Storage](https://img.shields.io/badge/Storage-Object%20Storage-blue?style=for-the-badge)
![Website](https://img.shields.io/badge/Static-Website%20Hosting-success?style=for-the-badge)
![Replication](https://img.shields.io/badge/Cross--Region-Replication-yellow?style=for-the-badge)

### 🗂️ Amazon S3 Hands-On Static Website, Versioning & Disaster Recovery Lab

*A comprehensive challenge lab focused on Amazon Simple Storage Service (Amazon S3), static website hosting, bucket policies, object versioning, lifecycle management, and cross-Region replication using AWS cloud infrastructure.*

</div>

---

# 📖 Overview

This lab focuses on building and protecting a static website using Amazon Simple Storage Service (Amazon S3) while implementing architectural best practices to protect and manage data.

The lab follows the story of the **café** — a small husband-and-wife business that sells desserts and coffee. Their employee, Nikhil, is tasked with creating the café's first web presence to expand community awareness of what the café has to offer.

The environment simulates a real-world production scenario where organizations require reliable object storage systems capable of:

* Hosting a public static website
* Protecting objects from accidental overwrite and deletion
* Managing the data lifecycle to optimize storage costs
* Replicating critical data across Regions for disaster recovery

This lab introduces foundational storage concepts required for:

* Cloud Engineering
* DevOps Engineering
* Web Hosting & Static Sites
* Disaster Recovery
* Solutions Architecture

---

# 🎯 Lab Objectives

By completing this lab, you will successfully:

* **Host a Static Website by Using Amazon S3**

  * Create and configure an S3 bucket for static website hosting.

* **Protect Your Data with Amazon S3**

  * Enable versioning to prevent accidental overwrite and deletion.

* **Implement a Data Lifecycle Strategy**

  * Transition and expire previous object versions automatically.

* **Implement a Disaster Recovery (DR) Strategy**

  * Enable cross-Region replication to a destination bucket.

* **Apply a Bucket Policy**

  * Grant public read-only access to website objects.

* **Understand Durable Object Storage**

  * Learn how S3 provides highly durable and available storage.

---

# 🏢 Business Scenario

Frank and Martha own and operate a small café that sells desserts and coffee. Their daughter, Sofía, and their employee, Nikhil, also work at the café. The café has a single location in a large city and a reputation for high-quality desserts and coffees.

The café currently has no marketing strategy and no web presence. Sofía suggests expanding community awareness of what the café offers. To achieve this, the team decides to build a website and adopt cloud computing services.

To achieve this, the organization uses:

* Amazon S3 Static Website Hosting
* S3 Bucket Policies
* S3 Object Versioning
* S3 Lifecycle Policies
* S3 Cross-Region Replication

The infrastructure demonstrates enterprise-grade storage management concepts commonly used in real-world cloud environments.

---

# 🛠️ AWS Services Utilized

| Service                          | Purpose                                                            |
| :------------------------------- | :---------------------------------------------------------------- |
| **🗂️ Amazon S3**                | Hosts the static website and stores all website objects durably.  |
| **🌐 S3 Static Website Hosting** | Serves the `index.html` document directly to public visitors.     |
| **🔐 S3 Bucket Policy**          | Grants public read-only access to website objects.                |
| **🕒 S3 Versioning**             | Preserves multiple versions of objects to protect against loss.   |
| **♻️ S3 Lifecycle Rules**        | Transitions and expires previous object versions to reduce cost.  |
| **🔁 S3 Cross-Region Replication** | Replicates objects to a destination bucket in another Region.   |

---

# 🧠 Core Amazon S3 Concepts

---

## 🗂️ Amazon Simple Storage Service (Amazon S3)

Amazon S3 is a highly durable, scalable object storage service designed to store and retrieve any amount of data from anywhere.

Unlike block storage, S3 stores data as objects within buckets and:

* Provides 99.999999999% (11 nines) durability
* Scales automatically with no capacity planning
* Supports static website hosting
* Supports versioning, lifecycle rules, and replication
* Offers fine-grained access control with policies

---

# ⚡ Amazon S3 Features

| Feature                | Description                                              |
| :--------------------- | :------------------------------------------------------ |
| Static Website Hosting | Serve HTML/CSS/images directly from a bucket            |
| High Durability        | Data is redundantly stored across facilities            |
| Object Versioning      | Preserve, retrieve, and restore every object version    |
| Lifecycle Management   | Automatically transition and expire objects             |
| Cross-Region Replication | Replicate objects to a bucket in another Region        |
| Bucket Policies        | Fine-grained, JSON-based access control                 |

---

# 🌐 Challenge 1 — Launching a Static Website

Sofía would like the café to have a website that visually showcases the café's offerings, along with business details such as location, business hours, and telephone number. Taking on the role of **Nikhil**, you use Amazon S3 to create a basic website for the café.

---

# 📦 Task 1 — Extracting the Lab Files

In this task, you extract the files that you need to create the static website.

* Download the `.zip` file that you need for this lab.
* Extract the files to your computer.
* Notice that you have an `index.html` file and an `images` folder that contains image files.

---

# 🪣 Task 2 — Creating an S3 Bucket to Host the Website

In this task, you create an S3 bucket and configure it to host your static website.

An S3 bucket was created in the **US East (N. Virginia) `us-east-1`** Region to host the static website.

![](assets/creating%20the%20first%20bucket.png)

| Setting            | Value                          |
| :----------------- | :----------------------------- |
| Region             | `us-east-1` (N. Virginia)      |
| Block Public Access | Cleared                       |
| Object Ownership   | ACLs enabled                   |

Static website hosting was then enabled on the bucket, using `index.html` as the index document.

![](assets/static%20website%20setting.png)

---

# 📤 Task 3 — Uploading Content to the S3 Bucket

In this task, you upload the static files to your S3 bucket.

The `index.html` file along with the CSS and images folders were uploaded to the S3 bucket.

![](assets/uploaded%20files%20on%20the%20first%20bucket.png)

In a separate browser tab, the static website endpoint link was opened, displaying the café website.

![](assets/cafe%20static%20websie.png)

> **Question 1:** When viewing the website after Task 3, do you see the page in the browser?

---

# 🔐 Task 4 — Creating a Bucket Policy to Grant Public Read Access

Frank plans to create many new pastries for the café, each requiring a public image. Instead of making each object public manually, a bucket policy was created to automatically grant read-only permission to public anonymous users using the bucket policy editor.

![](assets/bucket%20policy.png)

After applying the policy, the café website became publicly accessible.

> **Congratulations!** You now have a static website for the café.

---

# 🕒 Challenge 2 — Protecting Website Data

As the number of café offerings expands, the website will need frequent updates. Olivia, an AWS solutions architect and regular customer, advises implementing a strategy to prevent accidental overwrite and deletion of website objects.

---

# 🔄 Task 5 — Enabling Versioning on the S3 Bucket

In this task, you enable versioning on your S3 bucket and confirm that it works.

* Versioning was enabled on the S3 bucket (note: once enabled, versioning cannot be disabled).
* In a text editor, the `index.html` file was modified:

  * The first `bgcolor="aquamarine"` was changed to `bgcolor="gainsboro"`.
  * The `bgcolor="orange"` was changed to `bgcolor="cornsilk"`.
  * The second `bgcolor="aquamarine"` was changed to `bgcolor="gainsboro"`.
* The updated file was saved and uploaded to the S3 bucket.

Reloading the website tab displayed the updated colors:

![](assets/cafe%20static%20websie%20after%20editing.png)

Choosing **Show versions** on the bucket confirmed that both versions of the `index.html` file were listed:

![](assets/versions%20on%20the%20first%20bucket.png)

> **Question 2:** What is another way to ensure maximum protection and prevent the accidental deletion of a preserved version?

---

# ♻️ Challenge 3 — Optimizing Storage Costs

With versioning enabled, the size of the S3 bucket will continue to grow as new objects and versions are uploaded. To save costs, a strategy was implemented to retire older versions.

---

# 🗂️ Task 6 — Setting Lifecycle Policies

In this task, you set lifecycle policies to automatically move older versions of objects to **S3 Standard-Infrequent Access (S3 Standard-IA)** and eventually expire them.

Two separate rules were configured in the website bucket's lifecycle configuration.

**Rule 1 — Move previous versions of all source bucket objects to S3 Standard-IA after 30 days:**

![](assets/first%20rule%20in%20lifecycle%20policy.png)

**Rule 2 — Permanently delete previous versions of the objects after 365 days:**

![](assets/second%20rule%20in%20lifecycle%20policy.png)

This lifecycle configuration moves previous versions of source bucket objects to S3 Standard-IA after 30 days and permanently deletes them after 365 days.

---

# 🌎 Challenge 4 — Enhancing Durability and Planning for DR

Olivia explains that **cross-Region replication** is another feature of Amazon S3 that can be used to back up and archive critical data across Regions.

---

# 🔁 Task 7 — Enabling Cross-Region Replication

In this task, you enable cross-Region replication on your source S3 bucket.

A second bucket (the destination bucket) was created in a **different Region — US East (Ohio) `us-east-2`** — and versioning was enabled on it.

![](assets/new%20s3%20bucket%20in%20ohio%20region.png)

On the source bucket, a replication rule was created that:

* Replicates the entire source bucket.
* Uses **CafeRole** for the IAM role, granting S3 permission to read objects from the source bucket and replicate them to the destination bucket.

![](assets/replica%20rule.png)

> **Note:** `CafeRole` allows the actions `s3:ListBucket`, `s3:ReplicateObject`, `s3:ReplicateDelete`, `s3:ReplicateTags`, and `s3:Get*` on all S3 resources. In production, restrict this policy to only the source and destination buckets.

> **Question 3:** Do you see the objects from your source bucket in the destination bucket?

A minor change was then made to the `index.html` file and uploaded to the source bucket, giving the object **three versions**:

![](assets/three%20versions%20of%20index.png)

The new object was confirmed to have replicated to the destination bucket in the Ohio Region:

![](assets/replicated%20html%20on%20ohio%20bucket.png)

Finally, the latest version of the object was deleted from the source bucket.

> **Question 4:** Was the version that you just deleted from your source bucket also deleted from your destination bucket?

---

# 🧪 Lab Validation

The storage environment was successfully validated through:

* Creating an S3 bucket and enabling static website hosting
* Uploading website content and viewing the live site
* Applying a bucket policy for public read access
* Enabling versioning and confirming multiple versions
* Configuring two lifecycle rules for transition and expiration
* Creating a destination bucket in another Region
* Enabling cross-Region replication with CafeRole
* Confirming replicated objects in the destination bucket

---

# 🏆 Key Learning Outcomes

This lab demonstrates several foundational AWS storage and web hosting concepts:

* Hosting static websites with Amazon S3
* Managing public access with bucket policies
* Protecting data with object versioning
* Optimizing costs with lifecycle management
* Implementing disaster recovery with cross-Region replication
* Understanding AWS data protection and DR workflows

---

# 📚 Conclusion

This lab provides practical experience with AWS object storage management using Amazon S3 for static website hosting and data protection.

The workflow closely mirrors real-world enterprise cloud operations where engineers must:

* Deliver reliable public-facing web content
* Protect business-critical data
* Implement lifecycle and cost-optimization strategies
* Plan for disaster recovery across Regions
* Maintain durable cloud storage

Mastering Amazon S3 concepts forms a critical foundation for careers in:

* Cloud Engineering
* DevOps Engineering
* Web & Static Site Hosting
* Site Reliability Engineering (SRE)
* Solutions Architecture
* Cloud Security

---

<div align="center">

### ☁️ Built with AWS Cloud Infrastructure

**Amazon S3 • Static Website Hosting • Versioning • Lifecycle Policies • Cross-Region Replication • Disaster Recovery**

</div>
