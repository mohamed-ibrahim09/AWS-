# 🌐 Guided Lab: Creating a VPC

<div align="center">

![AWS](https://img.shields.io/badge/AWS-VPC-orange?style=for-the-badge&logo=amazonaws)
![Level](https://img.shields.io/badge/Level-Associate-red?style=for-the-badge)
![VPC](https://img.shields.io/badge/VPC-Networking-blue?style=for-the-badge)
![Subnets](https://img.shields.io/badge/Subnets-Public%20%26%20Private-success?style=for-the-badge)
![EC2](https://img.shields.io/badge/EC2-App%20Server-yellow?style=for-the-badge)

### 🔧 VPC, Subnets, Internet Gateway, Route Tables & Security Groups — Hands-On Lab

*A guided, associate-level hands-on lab focused on building a custom VPC from scratch, creating public and private subnets, attaching an internet gateway, configuring route tables, creating security groups, and launching an application server to validate the network configuration.*

</div>

---

> **📎 Lab Level:** This lab is designed for the **Associate** level.
> **⏱️ Duration:** This lab requires approximately **30 minutes** to complete.

---

# 📖 Overview

Traditional networking is difficult. It involves equipment, cabling, complex configurations, and specialist skills. Amazon Virtual Private Cloud (Amazon VPC) hides the complexity and facilitates the deployment of secure private networks.

This lab shows you how to build your own virtual private cloud (VPC) and deploy resources. You will manually create each networking component — VPC, subnets, internet gateway, route tables, and security groups — to understand how they work together to form a functional cloud network.

The environment simulates a real-world production scenario where organizations require:

* **Network isolation** to logically separate workloads in the cloud
* **Public subnets** for internet-facing resources (web servers, load balancers)
* **Private subnets** for backend resources that must remain isolated (databases, application logic)
* **Internet gateways** to enable communication between VPC resources and the internet
* **Security groups** to control inbound and outbound traffic at the instance level

This lab introduces foundational networking concepts required for:

* Cloud Solutions Architecture
* Network Engineering
* DevOps Engineering
* Security Engineering
* AWS Certified Solutions Architect — Associate (SAA-C03)

---

# 🎯 Lab Objectives

By completing this lab, you will successfully:

* **Deploy a VPC**
  * Create a custom VPC with a /16 CIDR block providing over 65,000 IP addresses.

* **Create a public subnet**
  * Configure a subnet with auto-assign public IPv4 and route to the internet.

* **Create a private subnet**
  * Configure an isolated subnet with no direct internet access.

* **Create an internet gateway and attach it to the VPC**
  * Enable internet connectivity for resources in the public subnet.

* **Create an application server to test the VPC**
  * Launch an EC2 instance and verify connectivity through the public subnet.

---

# 🏢 Business Scenario

Your organization is deploying a new application on AWS and needs a custom network architecture. The network must include:

* A **public-facing subnet** where the web application server will be accessible from the internet
* A **private subnet** for backend resources that must not be directly accessible from the internet
* Proper **routing configuration** so that only the public subnet can reach the internet
* **Firewall rules** (security groups) that allow only HTTP traffic to the application server

You will build this network from scratch, deploying each component manually to understand the full VPC networking stack.

---

# 🛠️ AWS Services Utilized

| Service | Purpose |
| :--- | :--- |
| **🌐 Amazon VPC** | Creates an isolated virtual network for AWS resources |
| **🔀 Subnets** | Divides the VPC into public and private address ranges |
| **🚪 Internet Gateway** | Enables internet access for resources in the public subnet |
| **🗺️ Route Tables** | Directs network traffic between subnets and the internet |
| **🛡️ Security Groups** | Acts as a virtual firewall controlling inbound/outbound traffic |
| **💻 Amazon EC2** | Hosts the application server for testing VPC connectivity |

---

# 🏗️ Lab Architecture

## Final Architecture

At the end of this lab, your architecture will look like the following:

![Final Architecture — VPC with Public and Private subnets and Application Server](assets/Lab_Final-archititcure.png)

```
  ┌──────────────────────────────────────────────────────────────────────────┐
  │                          VPC: Lab VPC                                    │
  │                        CIDR: 10.0.0.0/16                                │
  │                                                                          │
  │   ┌────────────────────────────┐   ┌────────────────────────────────┐   │
  │   │    Public Subnet           │   │     Private Subnet             │   │
  │   │    CIDR: 10.0.0.0/24      │   │     CIDR: 10.0.2.0/23         │   │
  │   │                            │   │                                │   │
  │   │   ┌────────────────────┐  │   │   (Isolated — no internet     │   │
  │   │   │   App Server (EC2) │  │   │    access by design)           │   │
  │   │   │   Security: App-SG │  │   │                                │   │
  │   │   │   HTTP (Port 80)   │  │   │                                │   │
  │   │   └─────────┬──────────┘  │   │                                │   │
  │   │             │              │   │                                │   │
  │   └─────────────┼──────────────┘   └────────────────────────────────┘   │
  │                 │                                                        │
  │       ┌─────────▼──────────┐                                            │
  │       │  Public Route Table │                                            │
  │       │  0.0.0.0/0 → IGW   │                                            │
  │       └─────────┬──────────┘                                            │
  │                 │                                                        │
  │       ┌─────────▼──────────┐                                            │
  │       │   Internet Gateway  │                                            │
  │       │   (Lab IGW)         │                                            │
  │       └─────────┬──────────┘                                            │
  └─────────────────┼──────────────────────────────────────────────────────┘
                    │
                    ▼
               🌍 Internet
```

### How a Public Subnet Works

| Step | What Makes a Subnet Public |
| :--- | :--- |
| **1** | Create an **internet gateway** and attach it to the VPC |
| **2** | Create a **route table** with a route sending `0.0.0.0/0` traffic to the internet gateway |
| **3** | **Associate** the route table with the subnet |
| **4** | Ensure instances have **public IP addresses** (auto-assign or Elastic IP) |

> **Note:** A private subnet simply lacks a route to an internet gateway. Its route table only contains the local route (`10.0.0.0/16 → local`), keeping all traffic within the VPC.

---

# 🌐 Task 1 — Creating a VPC

A VPC is a virtual network dedicated to your AWS account. It is logically isolated from other virtual networks in the AWS Cloud. You can launch AWS resources, such as EC2 instances, into the VPC.

## Step 1: Navigate to VPC Console

* Navigate to the **Amazon VPC console**
* In the left navigation pane, choose **Your VPCs**

> **Note:** A default VPC is provided so that you can launch resources as soon as you start using AWS. However, you will now create your own custom VPC.

## Step 2: Create the VPC

* Choose **Create VPC**

![Creating the Lab VPC with 10.0.0.0/16 CIDR block](assets/lab_create%20VPC.png)

| Setting | Value |
| :--- | :--- |
| **Name tag** | `Lab VPC` |
| **IPv4 CIDR** | `10.0.0.0/16` |

* Choose **Create VPC**

> **Note:** The VPC CIDR block `10.0.0.0/16` includes all IP addresses that start with `10.0.x.x`. It contains more than **65,000 addresses**. You will later divide these addresses into separate subnets.

## Step 3: Enable DNS Hostnames

* Choose **Actions** → **Edit VPC settings**

![Enabling DNS hostnames on the Lab VPC](assets/Lab_Enabling%20DNS%20hostname.png)

* For **DNS settings**, select **Enable DNS hostnames**
* Choose **Save**

> **Note:** This assigns friendly DNS names (e.g., `ec2-52-42-133-255.us-west-2.compute.amazonaws.com`) to EC2 instances launched in the VPC. You can also add more meaningful DNS names later using Amazon Route 53.

---

# 🔀 Task 2 — Creating Subnets

A subnet is a subrange of IP addresses in the VPC. AWS resources can be launched into a specified subnet. Use a **public subnet** for resources that must be connected to the internet, and use a **private subnet** for resources that must remain isolated from the internet.

## Task 2.1: Creating a Public Subnet

* In the left navigation pane, choose **Subnets** → **Create subnet**

![Creating the Public Subnet with 10.0.0.0/24 CIDR block](assets/lab_create%20public%20subnet.png)

| Setting | Value |
| :--- | :--- |
| **VPC ID** | `Lab VPC` |
| **Subnet name** | `Public Subnet` |
| **Availability Zone** | Choose the **first** AZ in the list |
| **IPv4 subnet CIDR block** | `10.0.0.0/24` |

* Choose **Create subnet**

> **Note:** The VPC has a CIDR block of `10.0.0.0/16` (all `10.0.x.x`), while this subnet has `10.0.0.0/24` (only `10.0.0.x`). The subnet is **smaller** than the VPC because of the `/24` range — it provides 256 addresses.

### Enable Auto-assign Public IP

* Select **Public Subnet** → **Actions** → **Edit subnet settings**
* Select **Enable auto-assign public IPv4 address**
* Choose **Save**

> **Note:** Although this subnet is named "Public Subnet," it is **not yet public**. A public subnet must have an internet gateway, which you attach in the next task.

## Task 2.2: Creating a Private Subnet

* Choose **Create subnet**

![Creating the Private Subnet with 10.0.2.0/23 CIDR block](assets/lab_create%20private%20subnet.png)

| Setting | Value |
| :--- | :--- |
| **VPC ID** | `Lab VPC` |
| **Subnet name** | `Private Subnet` |
| **Availability Zone** | Choose the **first** AZ in the list |
| **IPv4 subnet CIDR block** | `10.0.2.0/23` |

* Choose **Create subnet**

> **Note:** The `10.0.2.0/23` CIDR block includes all IP addresses from `10.0.2.x` to `10.0.3.x` — providing **512 addresses**. This is larger than the public subnet because most resources should be kept private unless they specifically must be accessible from the internet.

---

# 🚪 Task 3 — Creating an Internet Gateway

An internet gateway is a horizontally scaled, redundant, and highly available VPC component. It allows communication between instances in a VPC and the internet. It imposes no availability risks or bandwidth constraints on network traffic.

An internet gateway serves two purposes:

1. **Provide a target in route tables** that connects to the internet
2. **Perform NAT** (Network Address Translation) for instances with public IPv4 addresses

## Step 1: Create the Internet Gateway

* In the left navigation pane, choose **Internet gateways** → **Create internet gateway**

| Setting | Value |
| :--- | :--- |
| **Name tag** | `Lab IGW` |

* Choose **Create internet gateway**

![Creating and viewing the Lab IGW internet gateway](assets/Lab_IGW.png)

## Step 2: Attach to the VPC

* Choose **Actions** → **Attach to VPC**
* For **Available VPCs**, choose **Lab VPC**
* Choose **Attach internet gateway**

> **Note:** Although you created an internet gateway and attached it to your VPC, you must also configure the public subnet's **route table** so that it uses the internet gateway. This is done in the next task.

---

# 🗺️ Task 4 — Configuring Route Tables

A route table contains a set of rules, called **routes**, that determine where network traffic is directed. Each subnet in a VPC must be associated with a route table. If a subnet is associated with a route table that has a route to an internet gateway, it is known as a **public subnet**.

## Step 1: Rename the Private Route Table

* In the left navigation pane, choose **Route tables**
* Select the route table associated with **Lab VPC**
* Rename it to `Private Route Table`

> **Note:** This route table only has a local route (`10.0.0.0/16 → local`), meaning all traffic stays within the VPC. This makes it a private route table.

## Step 2: Create a Public Route Table

* Choose **Create route table**

![Creating the Public Route Table for Lab VPC](assets/Lab_Public%20Route%20table.png)

| Setting | Value |
| :--- | :--- |
| **Name** | `Public Route Table` |
| **VPC** | `Lab VPC` |

* Choose **Create route table**

## Step 3: Add an Internet Route

* In the **Routes** tab, choose **Edit routes**
* Choose **Add route**

![Adding the 0.0.0.0/0 route to the internet gateway](assets/Lab_Editing%20Routes.png)

| Setting | Value |
| :--- | :--- |
| **Destination** | `0.0.0.0/0` |
| **Target** | Internet Gateway → `Lab IGW` |

* Choose **Save changes**

> **Note:** The `0.0.0.0/0` destination means **"all traffic not matching any other route."** This sends all internet-bound traffic to the internet gateway while keeping VPC-internal traffic on the local route.

## Step 4: Associate with the Public Subnet

* Choose the **Subnet associations** tab → **Edit subnet associations**
* Select **Public Subnet**
* Choose **Save associations**

> **Note:** The public subnet is now truly **public** because it has a route table entry that sends traffic to the internet through the internet gateway.

### Summary: Creating a Public Subnet

| Step | Action |
| :--- | :--- |
| **1** | Create an **internet gateway** |
| **2** | Create a **route table** |
| **3** | Add a route directing `0.0.0.0/0` to the internet gateway |
| **4** | Associate the route table with the subnet |

---

# 🛡️ Task 5 — Creating a Security Group for the Application Server

A security group acts as a **virtual firewall** for instances to control inbound and outbound traffic. Security groups operate at the **instance level** (elastic network interface), not at the subnet level. Each instance can have its own firewall.

## Step 1: Create the Security Group

* In the left navigation pane, choose **Security groups** → **Create security group**

![Creating the App-SG security group with HTTP inbound rule](assets/lab_Security%20Group.png)

| Setting | Value |
| :--- | :--- |
| **Security group name** | `App-SG` |
| **Description** | `Allow HTTP traffic` |
| **VPC** | `Lab VPC` |

### Inbound Rules

* Choose **Add rule**

| Setting | Value |
| :--- | :--- |
| **Type** | HTTP |
| **Source** | Anywhere-IPv4 (`0.0.0.0/0`) |
| **Description** | `Allow web access` |

* Choose **Create security group**

> **Note:** The inbound rules permit HTTP (port 80) traffic from anywhere on the internet. The default outbound rule allows all traffic out. This is appropriate for a public-facing web server.

---

# 💻 Task 6 — Launching an Application Server in the Public Subnet

To test that your VPC is correctly configured, you now launch an EC2 instance into the public subnet and confirm that you can access it from the internet.

## Step 1: Launch the Instance

* Navigate to the **Amazon EC2 console** → **Launch instance**

![Launching the App Server EC2 instance in the public subnet](assets/lab_create%20instance.png)

| Setting | Value |
| :--- | :--- |
| **Name** | `App Server` |
| **AMI** | Amazon Linux 2023 AMI |
| **Instance type** | `t2.micro` |
| **Key pair** | `vockey` |
| **VPC** | `Lab VPC` |
| **Subnet** | `Public Subnet` |
| **Security group** | `App-SG` (select existing) |
| **IAM instance profile** | `Inventory-App-Role` |

### User Data Script

In the **Advanced details** section, paste the following **User data**:

```bash
#!/bin/bash
# Install Apache Web Server and PHP
dnf install -y httpd wget php-fpm php-mysqli php-json php php-devel
dnf install -y mariadb105-server
# Download Lab files
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-200-ACACAD-3-113230/06-lab-mod7-guided-VPC/s3/scripts/al2023-inventory-app.zip -O inventory-app.zip
unzip inventory-app.zip -d /var/www/html/
# Download and install the AWS SDK for PHP
wget https://docs.aws.amazon.com/aws-sdk-php/v3/download/aws.zip
unzip aws.zip -d /var/www/html
# Turn on web server
systemctl enable httpd
systemctl start httpd
```

* Choose **Launch instance**

## Step 2: Verify the Instance

* Wait until the **App Server** instance shows **2/2 checks passed** in the Status check column
* Select **App Server** → copy the **Public IPv4 DNS** value

## Step 3: Test Connectivity

* Open a new browser tab and paste the **Public IPv4 DNS** value

![Inventory application loaded successfully — VPC correctly configured](assets/Lab_Result%20from%20the%20instance.png)

> **✅ Result:** The **Inventory application** is displayed with the message *"Please configure Settings to connect to database."* This confirms that:
> * The VPC was correctly created
> * The public subnet has internet access through the internet gateway
> * The route table correctly directs traffic to the internet gateway
> * The security group allows HTTP traffic on port 80
> * The EC2 instance is running and accessible from the internet

> **Note:** If the application does not appear, wait 60 seconds and refresh the page. The EC2 instance needs time to boot and execute the user data script.

---

# ✅ Lab Validation

The VPC environment was successfully validated through:

* ✅ Created a custom **VPC** (`Lab VPC`) with CIDR `10.0.0.0/16`
* ✅ Enabled **DNS hostnames** on the VPC
* ✅ Created a **Public Subnet** with CIDR `10.0.0.0/24` and auto-assign public IP
* ✅ Created a **Private Subnet** with CIDR `10.0.2.0/23`
* ✅ Created an **Internet Gateway** (`Lab IGW`) and attached it to the VPC
* ✅ Created a **Public Route Table** with `0.0.0.0/0 → Lab IGW` route
* ✅ Associated the **Public Route Table** with the Public Subnet
* ✅ Renamed the default route table to **Private Route Table**
* ✅ Created a **Security Group** (`App-SG`) allowing HTTP traffic from anywhere
* ✅ Launched an **EC2 instance** (`App Server`) in the Public Subnet
* ✅ Verified the **Inventory application** is accessible from the internet via public DNS

---

# 🏆 Key Learning Outcomes

This lab demonstrates several foundational AWS networking concepts:

* Understanding **VPC architecture** — the foundation of all AWS networking
* Differentiating between **public subnets** (internet-routable) and **private subnets** (isolated)
* Understanding **CIDR notation** and how to divide IP address ranges into subnets
* Creating and attaching an **internet gateway** to enable internet connectivity
* Configuring **route tables** to control traffic flow between subnets and the internet
* Using **security groups** as instance-level firewalls with inbound/outbound rules
* Launching **EC2 instances** in specific subnets and verifying network connectivity
* Understanding that a subnet becomes public only when it has a **route to an internet gateway**

---

# 📚 Conclusion

This lab provides practical, associate-level experience with building a custom VPC from scratch — the foundational networking skill for any AWS deployment.

The workflow closely mirrors real-world cloud networking operations where engineers must:

* **Design network architectures** with proper isolation between public and private resources
* **Configure routing** to control how traffic flows between subnets and the internet
* **Implement security controls** at the network and instance level
* **Validate connectivity** before deploying production workloads
* **Understand the relationship** between VPCs, subnets, route tables, gateways, and security groups

Mastering these VPC concepts forms a critical foundation for careers in:

* Cloud Solutions Architecture
* Network Engineering
* DevOps Engineering
* Security Engineering
* Site Reliability Engineering (SRE)
* Cloud Infrastructure Management

---

<div align="center">

### 🌐 Built with AWS Networking Infrastructure

**Amazon VPC • Subnets • Internet Gateway • Route Tables • Security Groups • Amazon EC2**

</div>
