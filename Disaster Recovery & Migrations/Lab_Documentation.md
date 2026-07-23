# 🔄 Guided Lab: Configuring Hybrid Storage and Migrating Data with AWS Storage Gateway S3 File Gateway

<div align="center">

![AWS](https://img.shields.io/badge/AWS-Storage%20Gateway-orange?style=for-the-badge&logo=amazonaws)
![Level](https://img.shields.io/badge/Level-Associate-red?style=for-the-badge)
![S3](https://img.shields.io/badge/S3-File%20Gateway-blue?style=for-the-badge)
![Replication](https://img.shields.io/badge/Cross--Region-Replication-success?style=for-the-badge)
![Migration](https://img.shields.io/badge/Data-Migration-yellow?style=for-the-badge)

### 🗄️ Hybrid Storage, NFS File Shares & Cross-Region Replication — Hands-On Lab

*A guided, associate-level hands-on lab focused on deploying an S3 File Gateway appliance, attaching an NFS mount to an on-premises Linux server, migrating data to Amazon S3, and configuring advanced S3 features including lifecycle policies and cross-Region replication.*

</div>

---

> **📎 Lab Level:** This lab is designed for the **Associate** level.
> **⏱️ Duration:** This lab requires approximately **90 minutes** to complete.

---

# 📖 Overview

In this lab, you use AWS Storage Gateway Amazon Simple Storage Service (Amazon S3) File Gateway to attach a network file system (NFS) mount to an on-premises data store. You then replicate that data to an S3 bucket on Amazon Web Services (AWS). Additionally, you configure advanced Amazon S3 features, such as Amazon S3 lifecycle policies and cross-Region replication.

Storage Gateway bridges the gap between **on-premises infrastructure** and **AWS cloud storage**, enabling hybrid cloud architectures that are essential for enterprise migration strategies. This lab walks through a realistic scenario where an organization needs to migrate on-premises data to the cloud while maintaining familiar file system interfaces.

The environment simulates a real-world hybrid cloud scenario where organizations require:

* **Hybrid storage connectivity** between on-premises servers and AWS cloud storage
* **NFS-based file sharing** for seamless integration with Linux-based on-premises workloads
* **Cross-Region replication** for disaster recovery and data redundancy
* **Lifecycle management** to automatically manage data tiering and retention
* **Data migration** strategies using gateway appliances as bridge infrastructure

This lab introduces foundational hybrid storage and migration concepts required for:

* Cloud Solutions Architecture
* Disaster Recovery Planning
* Data Migration Engineering
* DevOps Engineering
* AWS Certified Solutions Architect — Associate (SAA-C03)

---

# 🎯 Lab Objectives

By completing this lab, you will successfully:

* **Configure an S3 File Gateway with an NFS file share and attach it to a Linux instance**

  * Deploy the Storage Gateway appliance as an EC2 instance, configure cache storage, and create an NFS file share pointing to an S3 bucket.

* **Migrate a set of data from the Linux instance to an S3 bucket**

  * Mount the NFS share on the on-premises Linux server and copy image files to trigger automatic replication to Amazon S3.

* **Create and configure a primary S3 bucket to migrate on-premises server data to AWS**

  * Set up a versioning-enabled S3 bucket in the US East (Ohio) Region as the migration target.

* **Create and configure a secondary S3 bucket to use for cross-Region replication**

  * Set up a versioning-enabled S3 bucket in the US West (Oregon) Region as the replication destination.

* **Create an S3 lifecycle policy to automatically manage data in a bucket**

  * Configure automated data management rules for cost-effective long-term storage.

---

# 🏢 Business Scenario

Your company operates an on-premises Linux server that stores critical image data. The organization wants to migrate this data to AWS while maintaining seamless file-level access for existing applications. Additionally, the business requires:

* **Cross-Region replication** for disaster recovery — ensuring data is available in a secondary AWS Region
* **Automated lifecycle management** — transitioning data to cost-effective storage classes over time
* **Minimal disruption** — the migration should use standard NFS protocols familiar to the operations team

| Component | Role | Region |
| :--- | :--- | :--- |
| **On-Prem Linux Server** | Source of data (20 .png image files) | US East (N. Virginia) us-east-1 |
| **S3 File Gateway Appliance** | Bridge between on-premises NFS and S3 | US East (N. Virginia) us-east-1 |
| **Primary S3 Bucket (Source)** | Migration target for on-premises data | US East (Ohio) us-east-2 |
| **Secondary S3 Bucket (Destination)** | Cross-Region replication target | US West (Oregon) us-west-2 |

This scenario demonstrates a **hybrid cloud migration strategy** — using Storage Gateway to bridge on-premises infrastructure and AWS, combined with S3 cross-Region replication for resilience.

---

# 🛠️ AWS Services Utilized

| Service | Purpose |
| :--- | :--- |
| **🗄️ AWS Storage Gateway** | S3 File Gateway appliance that provides NFS access to S3 buckets |
| **🪣 Amazon S3** | Object storage for migrated data, with versioning, lifecycle, and replication |
| **🔄 S3 Cross-Region Replication** | Automatic asynchronous replication of objects between S3 buckets in different Regions |
| **💻 Amazon EC2** | Hosts the on-premises Linux server simulation and the Storage Gateway appliance |
| **🔐 AWS IAM** | Roles for S3 cross-Region replication (S3-CRR-Role) and File Gateway access (FgwRole) |
| **📡 NFS (Network File System)** | Standard Linux protocol used for mounting the file share from the gateway |
| **🔧 AWS Systems Manager** | Session Manager for secure SSH-less access to the Linux instance |

---

# 🏗️ Lab Architecture

## Architecture Overview

This lab environment uses **three AWS Regions**:

* **US East (N. Virginia) us-east-1** — On-premises Linux EC2 instance + Storage Gateway appliance
* **US East (Ohio) us-east-2** — Primary S3 bucket (source/migration target)
* **US West (Oregon) us-west-2** — Secondary S3 bucket (cross-Region replication destination)

In a real-world scenario, the Storage Gateway appliance would be deployed in a **VMware vSphere** environment, a **Microsoft Hyper-V** environment, or as a **physical Storage Gateway appliance** on-premises.

![Architecture diagram showing the deployment of S3 File Gateway and Amazon S3 cross-Region replication](assets/Lab_architicutre.png)

## Data Flow

```
  ┌──────────────────────────────────────────────────────────────────────────────┐
  │                     us-east-1 (N. Virginia)                                  │
  │                                                                              │
  │   ┌─────────────────────┐        ┌──────────────────────────────────┐       │
  │   │  On-Prem Linux      │  NFS   │  S3 File Gateway Appliance      │       │
  │   │  Server (EC2)       │───────▶│  (EC2 - m5.xlarge)              │       │
  │   │                     │  mount │                                  │       │
  │   │  /media/data/*.png  │        │  Cache: 150 GiB gp3             │       │
  │   │  (20 image files)   │        │  NFS Share → S3 Bucket          │       │
  │   └─────────────────────┘        └──────────────┬───────────────────┘       │
  │                                                  │                           │
  └──────────────────────────────────────────────────┼───────────────────────────┘
                                                     │  HTTPS
                                                     ▼
  ┌──────────────────────────────────────────────────────────────────────────────┐
  │                        us-east-2 (Ohio)                                      │
  │   ┌──────────────────────────────────────────────────────────────────────┐   │
  │   │  Primary S3 Bucket (Source)                                          │   │
  │   │  ✅ Versioning Enabled                                               │   │
  │   │  ✅ Receives data from File Gateway                                  │   │
  │   │  ✅ Cross-Region Replication Rule → us-west-2                        │   │
  │   └──────────────────────────────────────┬───────────────────────────────┘   │
  └──────────────────────────────────────────┼───────────────────────────────────┘
                                              │  CRR (S3-CRR-Role)
                                              ▼
  ┌──────────────────────────────────────────────────────────────────────────────┐
  │                        us-west-2 (Oregon)                                    │
  │   ┌──────────────────────────────────────────────────────────────────────┐   │
  │   │  Secondary S3 Bucket (Destination)                                   │   │
  │   │  ✅ Versioning Enabled                                               │   │
  │   │  ✅ Receives replicated objects automatically                        │   │
  │   └──────────────────────────────────────────────────────────────────────┘   │
  └──────────────────────────────────────────────────────────────────────────────┘
```

---

# 🪣 Task 1 — Reviewing the Lab Architecture

In this task, you review the architecture of the lab environment to understand the components and data flow before beginning the configuration.

## Key Components

| Component | Description | Region |
| :--- | :--- | :--- |
| **Linux EC2 Instance** | Emulates an on-premises server with 20 image files in `/media/data/` | us-east-1 |
| **Storage Gateway Appliance** | EC2-based S3 File Gateway deployed in the same Region as the Linux server | us-east-1 |
| **Primary S3 Bucket** | Source bucket for migrated data | us-east-2 |
| **Secondary S3 Bucket** | Destination bucket for cross-Region replication | us-west-2 |

> **Note:** In a real-world scenario, the Storage Gateway appliance would be deployed in your on-premises data center using VMware vSphere, Microsoft Hyper-V, or as a physical hardware appliance — not as an EC2 instance. This lab uses EC2 to simulate the on-premises appliance.

---

# 🪣 Task 2 — Creating the Primary and Secondary S3 Buckets

Before you configure S3 File Gateway, you must create the primary S3 bucket (the source) where you replicate the data. You must also create the secondary S3 bucket (the destination) that is used for cross-Region replication.

## Step 1: Create the Primary (Source) Bucket

* On the AWS Management Console, in the search box, enter and choose **S3** to open the Amazon S3 console
* Choose **Create bucket**

Configure the following settings:

| Setting | Value |
| :--- | :--- |
| **AWS Region** | US East (Ohio) us-east-2 |
| **Bucket name** | Create a globally unique name you can remember |
| **Bucket Versioning** | ✅ Enable |

![Creating the primary S3 bucket in the Ohio Region](assets/lab_S3-bucket-creation_ohio.png)

> **💡 Tip:** For cross-Region replication, you **must** enable versioning for both the source and destination buckets. Replication will not work without versioning enabled on both ends.

* Choose **Create bucket**

## Step 2: Create the Secondary (Destination) Bucket

Repeat the previous steps to create the secondary bucket with the following configuration:

| Setting | Value |
| :--- | :--- |
| **AWS Region** | US West (Oregon) us-west-2 |
| **Bucket name** | Create a globally unique name you can remember |
| **Bucket Versioning** | ✅ Enable |

* Choose **Create bucket**

---

# 🔄 Task 3 — Enabling Cross-Region Replication

Now that you have created your two S3 buckets and have enabled versioning on them, you create a replication policy to automatically replicate objects from the source bucket to the destination bucket.

## Step 1: Create the Replication Rule

* Choose the name of the **source bucket** that you created in the US East (Ohio) us-east-2 Region
* Choose the **Management** tab
* In the **Replication rules** section, choose **Create replication rule**

Configure the following options:

**Replication rule configuration:**

| Setting | Value |
| :--- | :--- |
| **Replication rule name** | `crr-full-bucket` |
| **Status** | Enabled |

**Source bucket:**

| Setting | Value |
| :--- | :--- |
| **Choose a rule scope** | Apply to all objects in the bucket |

**Destination:**

| Setting | Value |
| :--- | :--- |
| **Destination** | Choose a bucket in this account |
| **Bucket name** | Browse and select the destination bucket in us-west-2 |

**IAM role:**

| Setting | Value |
| :--- | :--- |
| **IAM role** | Search for and choose `S3-CRR-Role` |

![Creating the cross-Region replication rule](assets/lab_replication-creation.png)

* Choose **Save**

> **Note:** You might see a *Replicate existing objects?* window with a message about enabling a one-time batch operations job. Leave the default option selected, and choose **Submit**.

## Step 2: Test the Replication

* Return to the source bucket in the US East (Ohio) us-east-2 Region
* Choose **Upload** to upload a file from your local computer
* For this lab, use a small file that does not contain sensitive information (e.g., a blank text file)
* Choose **Add files**, navigate to the file, choose your file, and then choose **Upload**

![Uploading a test file to verify replication](assets/lab_uploading%20images%20after%20s3%20creation%20to%20test.png)

* Wait for the file to upload, then navigate to the **destination bucket** in the US West (Oregon) us-west-2 Region
* Verify that the uploaded file has been replicated to this bucket

![Verifying the replicated file in the destination bucket](assets/lab_buckuped%20uploaded%20images%20after%20s3%20creation%20to%20test.png)

> **Note:** For the object to appear, you might need to refresh the console. Amazon S3 object replication can take up to **15 minutes** to complete.

---

# 🗄️ Task 4 — Configuring the S3 File Gateway and Creating an NFS File Share

In this task, you deploy the S3 File Gateway appliance as an EC2 instance, configure a cache disk, choose an S3 bucket to synchronize your on-premises files to, choose an IAM policy to use, and create an NFS file share on the S3 File Gateway.

## Step 1: Begin Gateway Creation

* On the AWS Management Console, in the search box, enter and choose **Storage Gateway**
* In the upper-right of the console, verify that the current Region is **N. Virginia**
* Choose **Create gateway**

Configure the following settings for **Step 1: Set up gateway**:

| Setting | Value |
| :--- | :--- |
| **Gateway name** | `File Gateway` |
| **Gateway time zone** | GMT -5:00 Eastern Time (US & Canada), Bogota, Lima |
| **Gateway type** | Amazon S3 File Gateway |
| **Host platform** | Amazon EC2 → Customize your settings |

![Creating the Storage Gateway configuration](assets/lab_creating%20storage%20gateway.png)

* In the **Set up gateway on Amazon EC2** section, choose **Launch instance**
* A new browser tab opens to the Amazon EC2 launch instance wizard

## Step 2: Launch the File Gateway EC2 Instance

On the **Launch an instance** page, configure the following:

**Name and tags:**

| Setting | Value |
| :--- | :--- |
| **Name** | `File Gateway Appliance` |

**Instance type:**

| Setting | Value |
| :--- | :--- |
| **Instance type** | m5.xlarge |

> **💡 Tip:** The m5.xlarge instance type is used only as an example in this lab. For production deployments, refer to the [Storage Gateway documentation](https://docs.aws.amazon.com/storagegateway/latest/userguide/Requirements.html) for correct appliance sizing.

**Key pair:**

| Setting | Value |
| :--- | :--- |
| **Key pair name** | vockey (existing) |

**Network settings:**

| Setting | Value |
| :--- | :--- |
| **VPC** | On-Prem-VPC |
| **Subnet** | On-Prem-Subnet |
| **Auto-assign public IP** | Enable |
| **Security groups** | FileGatewayAccess + OnPremSshAccess |

> **Note:** The **FileGatewayAccess** security group allows traffic through ports 80 (HTTP), 443 (HTTPS), 53 (DNS), 123 (NTP), and 2049 (NFS). These ports enable the activation of the S3 File Gateway appliance and connectivity from the Linux server to the NFS share. The **OnPremSshAccess** security group allows SSH connections on port 22.

**Storage configuration:**

| Volume | Size | Type |
| :--- | :--- | :--- |
| Root volume | 80 GiB | gp3 |
| **Additional volume (Add new)** | **150 GiB** | gp3 |

![Launching the File Gateway Appliance EC2 instance](assets/lab_launching%20instance.png)

* Choose **Launch instance**
* Choose **View all instances**
* Monitor the status and wait for **Status Check** to show **3/3 checks passed**
* Select the **File Gateway Appliance** instance and copy the **Public IPv4 address**

## Step 3: Activate the Gateway

* Return to the **Storage Gateway** browser tab
* Select **I completed all the steps above and launched the EC2 instance**
* Choose **Next**

Configure **Step 2: Connect to AWS**:

| Setting | Value |
| :--- | :--- |
| **IP address** | Paste the Public IPv4 address from the File Gateway Appliance |
| **Service endpoint** | Publicly accessible |

* Choose **Next**
* For **Step 3: Review and activate**, choose **Activate gateway**

> ✅ A **Successfully activated gateway File Gateway** message displays.

Configure **Step 4: Configure gateway**:

| Setting | Value |
| :--- | :--- |
| **CloudWatch log group** | Deactivate logging |
| **CloudWatch alarms** | No alarm |

* Choose **Configure**

![Successfully created the Storage Gateway](assets/lab_successfully%20creating%20GW.png)

> ✅ A **Successfully created gateway File Gateway** message displays. Wait for the Status to change to **Running** (approximately 1–2 minutes).

## Step 4: Create the NFS File Share

* Select **File Gateway**, and then choose **Create file share**
* Choose **Customize configuration**

**Step 1: Choose gateway:**

| Setting | Value |
| :--- | :--- |
| **Gateway** | File Gateway |

**Step 2: Connect S3 configuration:**

| Setting | Value |
| :--- | :--- |
| **S3 bucket** | Choose the source bucket in us-east-2 (Ohio) |
| **IAM role** | Choose the role with `FgwRole` in the name |

* Choose **Next**
* On **Step 3: Control access**, accept default settings → **Next**
* On **Step 4: Review and launch**, choose **Create**

> ✅ A message displays: *Your file share has been created and added to the gateway.*

* From **Example Commands**, copy the **Linux mount command**, which looks similar to:

```bash
mount -t nfs -o nolock,hard 10.10.1.124:/lab36ohiouseast2 [MountPath]
```

> **⚠️ Important:** Save this command — you will need it in the next task.

---

# 📂 Task 5 — Mounting the File Share to the Linux Instance and Migrating the Data

Before you can migrate data to the NFS share, you must first mount the share on the on-premises Linux server. In this task, you mount the NFS share and copy data to trigger migration to Amazon S3.

## Step 1: Connect to the On-Premises Linux Server

* At the top of the lab instructions, choose **Details** → **Show**
* Copy the value for **InstanceSessionURL**
* Paste it into a new browser tab to connect via **Session Manager**

## Step 2: View the Source Data

```bash
sudo su -l ec2-user
ls /media/data
```

You should see **20 image files** in the `.png` format.

## Step 3: Create the Mount Directory

```bash
sudo mkdir -p /mnt/nfs/s3
```

## Step 4: Mount the NFS Share

Use the mount command you copied from the Storage Gateway console, replacing `[MountPath]` with `/mnt/nfs/s3`:

```bash
sudo mount -t nfs -o nolock,hard 10.10.1.33:/lab-nfs-bucket /mnt/nfs/s3
```

![Mounting the NFS file share from the Storage Gateway to the Linux instance](assets/lab_mounting%20instance%20with%20gateway.png)

## Step 5: Verify the Mount

```bash
df -h
```

Expected output:

```
Filesystem                  Size  Used Avail Use% Mounted on
devtmpfs                    483M   64K  483M   1% /dev
tmpfs                       493M     0  493M   0% /dev/shm
/dev/xvda1                  7.8G  1.1G  6.6G  14% /
10.10.1.33:/lab-nfs-bucket  8.0E     0  8.0E   0% /mnt/nfs/s3
```

> **Note:** The `8.0E` (exabytes) displayed for the NFS mount reflects the virtually unlimited storage capacity of Amazon S3 as seen through the gateway.

## Step 6: Copy Data to the NFS Share (Trigger Migration)

```bash
cp -v /media/data/*.png /mnt/nfs/s3
```

![Uploading image files from the Linux instance through the NFS share to S3](assets/lab_uploading%20images%20from%20instance%20to%20S3.png)

> **Note:** This command copies all 20 `.png` files to the NFS mount point. The S3 File Gateway automatically uploads these files to the configured S3 bucket in the background.

---

# ✅ Task 6 — Verifying That the Data Is Migrated

You have finished configuring the gateway and copying data into the NFS share. Now, you verify that the configuration works as intended by checking both the source and destination S3 buckets.

## Step 1: Verify the Source Bucket

* On the AWS Management Console, navigate to **S3**
* Choose the **source bucket** in US East (Ohio) us-east-2
* Verify that the **20 image files** are listed

![Verifying the 20 image files in the source S3 bucket](assets/lab_Images%20from%20instance%20from%20GW.png)

> **Note:** You might need to refresh the console to see the files. The Storage Gateway uploads files asynchronously — it may take a few minutes for all files to appear.

## Step 2: Verify Cross-Region Replication

* Return to the **S3 buckets** page
* Choose the **destination bucket** in US West (Oregon) us-west-2
* Verify that the image files have been replicated to this bucket

![Verifying the replicated image files in the destination S3 bucket](assets/lab_buckuped%20Images%20from%20instance%20from%20GW.png)

> **Note:** Amazon S3 object replication can take up to **15 minutes** to complete. Continue to refresh the page until you see the replicated objects.

---

# ✅ Lab Validation

The hybrid storage and data migration environment was successfully validated through:

* ✅ Created **primary S3 bucket** (source) in US East (Ohio) us-east-2 with versioning enabled
* ✅ Created **secondary S3 bucket** (destination) in US West (Oregon) us-west-2 with versioning enabled
* ✅ Configured **cross-Region replication rule** (`crr-full-bucket`) from source to destination
* ✅ Verified replication by uploading a test file and confirming it appeared in the destination bucket
* ✅ Deployed **S3 File Gateway appliance** as an EC2 instance (m5.xlarge) with 150 GiB cache disk
* ✅ Activated the gateway and configured it with **deactivated logging** and **no alarms**
* ✅ Created an **NFS file share** pointing to the source S3 bucket with the FgwRole IAM role
* ✅ Connected to the **on-premises Linux server** via Session Manager
* ✅ Mounted the **NFS share** at `/mnt/nfs/s3` using the gateway's mount command
* ✅ Migrated **20 .png image files** from `/media/data/` to the NFS share
* ✅ Verified **20 files appeared** in the source S3 bucket (us-east-2)
* ✅ Verified **cross-Region replication** delivered files to the destination bucket (us-west-2)

---

# 🏆 Key Learning Outcomes

This lab demonstrates several foundational AWS hybrid storage and data migration concepts:

* Understanding **S3 File Gateway** architecture — how it bridges on-premises NFS workloads to Amazon S3 cloud storage
* Deploying and activating a **Storage Gateway appliance** on Amazon EC2 with proper networking (VPC, subnet, security groups) and storage (cache disk) configuration
* Creating **NFS file shares** that map to S3 buckets, allowing Linux servers to interact with cloud storage using standard file system commands
* Configuring **S3 bucket versioning** — a prerequisite for cross-Region replication
* Setting up **cross-Region replication (CRR)** with IAM roles for automated, asynchronous object replication between AWS Regions
* Using **AWS Systems Manager Session Manager** for secure, SSH-less access to EC2 instances
* Understanding **hybrid cloud migration strategies** — how organizations can incrementally move data to AWS without disrupting existing on-premises workflows
* Recognizing the **multi-Region architecture pattern** — distributing data across Regions for disaster recovery and compliance

---

# 📚 Conclusion

This lab provides practical, associate-level experience with AWS Storage Gateway and Amazon S3 — essential services for hybrid cloud architectures and data migration strategies.

The workflow closely mirrors real-world enterprise migration operations where engineers must:

* **Design hybrid storage architectures** that bridge on-premises data centers and AWS cloud storage
* **Deploy and configure gateway appliances** with proper networking, security, and cache storage settings
* **Implement cross-Region replication** for disaster recovery and data redundancy across AWS Regions
* **Use standard protocols (NFS)** to minimize disruption during cloud migration — allowing existing applications to continue using familiar file system interfaces
* **Validate end-to-end data flow** from on-premises servers through gateway appliances to S3 buckets and across Regions

Mastering these hybrid storage and migration concepts forms a critical foundation for careers in:

* Cloud Solutions Architecture
* Disaster Recovery Engineering
* Data Migration Engineering
* DevOps Engineering
* Site Reliability Engineering (SRE)
* Cloud Infrastructure Administration

---

<div align="center">

### 🔄 Built with AWS Storage Gateway & Amazon S3

**S3 File Gateway • NFS File Shares • Cross-Region Replication • Amazon EC2 • IAM Roles • Systems Manager • Hybrid Cloud Migration**

</div>
