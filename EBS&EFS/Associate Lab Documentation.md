# ☁️ AWS EFS Elastic File System Lab
 
<div align="center">
 
![AWS](https://img.shields.io/badge/AWS-EFS-orange?style=for-the-badge\&logo=amazonaws)
![Level](https://img.shields.io/badge/Level-Associate-red?style=for-the-badge)
![Storage](https://img.shields.io/badge/Storage-File%20Storage-blue?style=for-the-badge)
![NFS](https://img.shields.io/badge/Protocol-NFSv4.1-success?style=for-the-badge)
![EC2](https://img.shields.io/badge/EC2-Linux%20Instance-yellow?style=for-the-badge)
 
### 🗂️ Amazon Elastic File System (Amazon EFS) Hands-On Lab — Associate Level
 
*A guided, associate-level hands-on lab focused on Amazon Elastic File System (Amazon EFS), shared network file storage, NFS mount targets, EC2 integration, and file system performance benchmarking using AWS cloud infrastructure.*
 
</div>
 
---
 
> **📎 Lab Level:** This lab is designed for the **Associate** level.
 
---
 
# 📖 Overview
 
This lab introduces you to Amazon Elastic File System (Amazon EFS) by using the AWS Management Console.
 
Amazon EFS provides a simple, scalable, fully managed, elastic **NFS file system** that can be shared across multiple EC2 instances running in different Availability Zones within the same Region.
 
The environment simulates a real-world production scenario where organizations require reliable shared file storage capable of:
 
* Sharing data across multiple EC2 instances simultaneously
* Scaling storage capacity automatically and elastically
* Delivering consistent, burstable throughput
* Supporting standard Linux NFSv4.1 semantics
* Integrating with multiple Availability Zones for high availability
 
This lab introduces foundational storage concepts required for:
 
* Cloud Engineering
* DevOps Engineering
* Linux System Administration
* Shared Storage Architectures
* Solutions Architecture
 
---
 
# 🎯 Lab Objectives
 
By completing this lab, you will successfully:
 
* **Log in to the AWS Management Console**
 
  * Access AWS services through the console.
 
* **Create an Amazon EFS File System**
 
  * Provision an elastic, shared NFS file system.
 
* **Log in to an Amazon EC2 Instance**
 
  * Connect to an Amazon Linux instance using Session Manager.
 
* **Mount Your File System to Your EC2 Instance**
 
  * Attach and mount EFS using the NFSv4.1 client.
 
* **Examine and Monitor Performance**
 
  * Benchmark throughput using Flexible IO (fio) and CloudWatch.
 
---
 
# 🏢 Business Scenario
 
An organization runs business-critical Linux applications on AWS that require a **shared file system** accessible by multiple EC2 instances at the same time. The organization needs a storage architecture capable of:
 
* Sharing files concurrently across many instances
* Scaling elastically without manual capacity planning
* Providing high availability across Availability Zones
* Delivering burstable performance for spiky workloads
* Using standard, familiar NFS protocols
 
To achieve this, the organization uses:
 
* Amazon EC2
* Amazon EFS File Systems
* EFS Mount Targets
* NFSv4.1 Protocol
* Amazon CloudWatch Monitoring
 
The infrastructure demonstrates enterprise-grade shared storage management concepts commonly used in real-world cloud environments.
 
---
 
# 🛠️ AWS Services Utilized
 
| Service                                     | Purpose                                                          |
| :------------------------------------------ | :-------------------------------------------------------------- |
| **💻 Amazon EC2**                           | Hosts the Amazon Linux virtual machine instance.                |
| **🗂️ Amazon EFS**                          | Provides elastic, shared NFS file storage for EC2 instances.    |
| **🔐 Security Groups**                      | Controls inbound NFS (TCP 2049) access to EFS mount targets.    |
| **🖥️ AWS Systems Manager Session Manager** | Provides secure browser-based terminal access to the instance.  |
| **📊 Amazon CloudWatch**                    | Monitors EFS throughput and performance metrics.               |
 
---
 
# 🧠 Core Amazon EFS Concepts
 
---
 
## 🗂️ Amazon Elastic File System (EFS)
 
Amazon Elastic File System is a fully managed, elastic, shared file storage service for use with AWS Cloud services and on-premises resources.
 
Unlike block storage (EBS) that attaches to a single instance, EFS:
 
* Can be mounted by many EC2 instances simultaneously
* Spans multiple Availability Zones via mount targets
* Scales storage up and down automatically
* Uses standard NFSv4.1 / NFSv4.0 protocols
* Delivers consistent baseline and burstable throughput
 
---
 
# ⚡ Amazon EFS Features
 
| Feature              | Description                                             |
| :------------------- | :----------------------------------------------------- |
| Shared Access        | Mountable by many EC2 instances at once                |
| Elastic Scaling      | Grows and shrinks automatically with your data         |
| Multi-AZ             | Mount targets in each Availability Zone                |
| NFS Compatible       | Standard NFSv4.1 / NFSv4.0 semantics                   |
| Burstable Throughput | Bursts to high throughput for spiky workloads          |
| Lifecycle Management | Transition inactive files to Infrequent Access (IA)    |
 
---
 
# 🔐 Task 1 — Creating a Security Group to Access Your EFS File System
 
The security group associated with a mount target must allow inbound access for **TCP on port 2049 (NFS)**.
 
* In the EC2 console, under **Security Groups**, the Security group ID of the **EFSClient** security group was copied (similar to `sg-03727965651b6659b`).
* A new security group was created and configured:
 
| Setting             | Value                              |
| :------------------ | :--------------------------------- |
| Security group name | `EFS Mount Target`                 |
| Description         | Inbound NFS access from EFS clients |
| VPC                 | `Lab VPC`                          |
 
* Under **Inbound rules**, a rule was added:
 
| Setting | Value                                              |
| :------ | :------------------------------------------------ |
| Type    | NFS                                               |
| Source  | Custom → the copied **EFSClient** security group ID |
 
![](assets/creating%20SG.png)
 
---
 
# 🗂️ Task 2 — Creating an EFS File System
 
EFS file systems can be mounted to multiple EC2 instances that run in different Availability Zones in the same Region, using mount targets created in each Availability Zone.
 
* In the EFS console, **Create file system → Customize** was chosen.
* **Step 1:**
 
  * **Enable Automatic backups** was unchecked.
  * Lifecycle management → **Transition into IA** set to **None**.
  * Tags → Key: `Name`, Value: `My First EFS File System`.
* **Step 2 (Network):**
 
  * VPC: `Lab VPC`.
  * The default security group was detached from each Availability Zone mount target.
  * The **EFS Mount Target** security group was attached to each Availability Zone mount target.
* **Step 3 & 4:** Reviewed the configuration and chose **Create**.
 
![](assets/creating%20efs%201.png)
 
> **Congratulations!** You created a new EFS file system with mount targets in each Lab VPC subnet. The file system state changes to **Available**, followed by the mount targets 2–3 minutes later.
 
---
 
# 🌐 EFS Networking Requirement
 
An EFS file system is accessed through **mount targets** placed inside a VPC. Each mount target lives in an Availability Zone subnet and is protected by a security group that must allow inbound **NFS (TCP port 2049)** traffic.
 
![](assets/network%20in%20efs.png)
 
Both the file system and the VPC must be in the same Region, and the file system can be mounted in only one VPC at a time.
 
---
 
# 🖥️ Task 3 — Connecting to Your EC2 Instance
 
In this task, you connect to your EC2 instance by using the AWS Systems Manager Session Manager sign-in URL.
 
* From **AWS Details**, the value for **InstanceSessionURL** was copied.
* The URL was pasted into a new browser tab to connect to the EC2 instance using Session Manager.
 
![](assets/connecting%20to%20session%20url.png)
 
You are now connected to the instance.
 
---
 
# ⚙️ Task 4 — Creating a Directory and Mounting the EFS File System
 
Amazon EFS supports the NFSv4.1 and NFSv4.0 protocols. The lab EC2 instance already includes a pre-installed NFSv4.1 client.
 
**Install the required utilities:**
 
```bash
sudo su -l ec2-user
sudo yum install -y amazon-efs-utils
```
 
![](assets/install%20the%20required%20utilities.png)
 
**Create a directory for the mount:**
 
```bash
sudo mkdir efs
```
 
* In the EFS console, **My First EFS File System** was opened, and **Attach** was chosen (top-right) to open the Amazon EC2 mount instructions.
 
![](assets/attaching%20the%20EFS.png)
 
* The entire command from the **Using the NFS client** section was copied and run. It looks similar to:
 
```bash
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport fs-bce57914.efs.us-west-2.amazonaws.com:/ efs
```
 
**Verify the mounted file system:**
 
```bash
sudo df -hT
```
 
![](assets/sudo%20df%20-ht.png)
 
The output shows the **Type** and **Size** of the mounted EFS file system, similar to:
 
```text
fs-0e2e45d50de5916b3.efs.us-east-1.amazonaws.com:/ nfs4      8.0E     0  8.0E   0% /home/ec2-user/efs
```
 
---
 
# 📊 Task 5 — Examining the Performance Behavior of Your EFS File System
 
## 🧪 Examining the Performance by Using Flexible IO
 
Flexible IO (fio) is a synthetic I/O benchmarking utility for Linux, automatically installed on the EC2 instance during boot.
 
**Examine the write performance characteristics:**
 
```bash
sudo fio --name=fio-efs --filesize=10G --filename=./efs/fio-efs-test.img --bs=1M --nrfiles=1 --direct=1 --sync=0 --rw=write --iodepth=200 --ioengine=libaio
```
 
![](assets/Examining%20the%20performance%20by%20using%20Flexible%20IO.png)
 
The fio command takes a few minutes to complete. Examine the summary status information for this **WRITE** test.
 
## 📈 Monitoring Performance by Using Amazon CloudWatch
 
* In the CloudWatch console, chose **All Metrics → EFS → File System Metrics**.
* Selected the **PermittedThroughput** metric. The **Peak Throughput** value on the Y-axis (Bytes/Second) should be around **3G**.
* Unchecked **PermittedThroughput** and selected **DataWriteIOBytes**.
* On the **Graphed metrics** tab, set **Statistic = Sum** and **Period = 1 Minute**.
* The peak value is around **7.6G**; dividing this (in bytes) by the duration in seconds (60) gives the write throughput (B/s) during the test.
 
> All file systems deliver a consistent baseline of 50 MiB/s per TiB of storage and can burst to 100 MiB/s (or 100 MiB/s per TiB for file systems larger than 1 TB). Throughput scales linearly and automatically as you add data, and is shared across all connected EC2 instances.
 
> **Congratulations!** You created an EFS file system, mounted it to an EC2 instance, and ran an I/O benchmark test to examine its performance characteristics.
 
---
 
# 🧪 Lab Validation
 
The shared storage environment was successfully validated through:
 
* Creating a security group allowing inbound NFS (TCP 2049)
* Creating an elastic EFS file system with multi-AZ mount targets
* Connecting to the EC2 instance via Session Manager
* Installing EFS utilities and mounting the file system
* Verifying the mount with `sudo df -hT`
* Benchmarking write performance with Flexible IO (fio)
* Monitoring throughput metrics in Amazon CloudWatch
 
---
 
# 🏆 Key Learning Outcomes
 
This lab demonstrates several foundational AWS storage and Linux administration concepts:
 
* Understanding elastic, shared file storage
* Configuring security groups for NFS access
* Creating and mounting EFS file systems
* Using the NFSv4.1 client on Amazon Linux
* Benchmarking file system performance with fio
* Monitoring throughput with Amazon CloudWatch
 
---
 
# 📚 Conclusion
 
This lab provides practical, associate-level experience with AWS shared file storage using Amazon EFS and Linux-based EC2 instances.
 
The workflow closely mirrors real-world enterprise cloud operations where engineers must:
 
* Provision reliable shared storage
* Secure access with proper networking
* Mount and configure Linux file systems
* Measure and understand storage performance
* Maintain scalable, highly available cloud infrastructure
 
Mastering EFS concepts forms a critical foundation for careers in:
 
* Cloud Engineering
* DevOps Engineering
* Linux Administration
* Site Reliability Engineering (SRE)
* Solutions Architecture
* Cloud Security
 
---
 
<div align="center">
 
### ☁️ Built with AWS Cloud Infrastructure
 
**Amazon EFS • EC2 • NFSv4.1 • Mount Targets • CloudWatch • Shared File Storage**
 
</div>
 