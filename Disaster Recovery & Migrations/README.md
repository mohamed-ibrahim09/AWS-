# 🔄 Disaster Recovery & Migrations — Complete Reference Guide

<div align="center">

![AWS](https://img.shields.io/badge/AWS-Disaster%20Recovery-orange?style=for-the-badge&logo=amazonaws)
![DMS](https://img.shields.io/badge/DMS-Database%20Migration-blue?style=for-the-badge)
![Backup](https://img.shields.io/badge/Backup-Centralized-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Comprehensive-success?style=for-the-badge)

### ⚡ DR Strategies, DMS, SCT, MGN, DRS, AWS Backup, VMware Cloud & Data Transfer Patterns

*A deep-dive reference covering disaster recovery strategies (Backup & Restore, Pilot Light, Warm Standby, Hot Site), database migrations with DMS and SCT, application migrations with MGN, elastic disaster recovery with DRS, centralized backups, and large-scale data transfer patterns.*

</div>

---

## 📖 Overview

This document covers the AWS Disaster Recovery & Migrations stack — from understanding RPO/RTO metrics and choosing the right DR strategy, to migrating databases with DMS and SCT, rehosting applications with MGN, protecting workloads with Elastic Disaster Recovery, centralizing backups with AWS Backup, extending VMware environments to AWS, and planning large-scale data transfers.

---

## 📑 Table of Contents

| # | Section |
|---|---|
| 1 | [Disaster Recovery Overview](#-1-disaster-recovery-overview) |
| 2 | [DR Strategies Spectrum](#-2-disaster-recovery-strategies-spectrum) |
| 3 | [Backup & Restore](#-3-backup--restore-high-rpo) |
| 4 | [Pilot Light](#-4-pilot-light) |
| 5 | [Warm Standby](#-5-warm-standby) |
| 6 | [Hot Site / Multi-Site](#-6-hot-site--multi-site-approach) |
| 7 | [All AWS Multi-Region](#-7-all-aws-multi-region) |
| 8 | [DR Tips & Best Practices](#-8-disaster-recovery-tips--best-practices) |
| 9 | [AWS Elastic Disaster Recovery (DRS)](#-9-aws-elastic-disaster-recovery-drs) |
| 10 | [AWS Database Migration Service (DMS)](#-10-aws-database-migration-service-dms) |
| 11 | [DMS Sources & Targets](#-11-dms-sources--targets) |
| 12 | [AWS Schema Conversion Tool (SCT)](#-12-aws-schema-conversion-tool-sct) |
| 13 | [DMS — Continuous Replication & Multi-AZ](#-13-dms--continuous-replication--multi-az) |
| 14 | [RDS & Aurora MySQL Migrations](#-14-rds--aurora-mysql-migrations) |
| 15 | [RDS & Aurora PostgreSQL Migrations](#-15-rds--aurora-postgresql-migrations) |
| 16 | [On-Premise Strategy with AWS](#-16-on-premise-strategy-with-aws) |
| 17 | [AWS Backup](#-17-aws-backup) |
| 18 | [AWS Application Discovery Service](#-18-aws-application-discovery-service) |
| 19 | [AWS Application Migration Service (MGN)](#-19-aws-application-migration-service-mgn) |
| 20 | [VMware Cloud on AWS](#-20-vmware-cloud-on-aws) |
| 21 | [Transferring Large Amounts of Data](#-21-transferring-large-amounts-of-data-into-aws) |
| 22 | [Exam Traps & Scenario Analysis](#-22-certification-exam-traps--scenario-analysis) |
| 23 | [Production Best Practices](#-23-production-best-practices) |
| 24 | [High-Frequency Exam Facts](#-24-high-frequency-exam-facts) |

---

## 🌪️ 1. Disaster Recovery Overview

**Disaster Recovery (DR)** is about preparing for and recovering from any event that negatively impacts business continuity or finances.

| Recovery Scenario | Description | Cost |
| --- | --- | --- |
| **On-Premise → On-Premise** | Traditional DR — maintain a secondary data center | 💰💰💰 Very expensive |
| **On-Premise → AWS Cloud** | Hybrid recovery — leverage cloud elasticity | 💰💰 Moderate |
| **AWS Region A → AWS Region B** | Cloud-native DR — fastest to implement | 💰 Most cost-effective |

### Key Metrics: RPO & RTO

![RPO and RTO](assets/RPO%20and%20RTO.png)

| Metric | Full Name | Measures | Think of it as... |
| --- | --- | --- | --- |
| **RPO** | Recovery Point Objective | Maximum acceptable **data loss** (measured in time) | "How much data can I afford to lose?" |
| **RTO** | Recovery Time Objective | Maximum acceptable **downtime** (measured in time) | "How long can my system be down?" |

```
  ◄──────── RPO ────────►                 ◄──────── RTO ────────►
                         │                 │
  Last backup ──────────► DISASTER ────────► Full recovery
                         │                 │
  (data since last       │                 (time to get back
   backup is LOST)       │                  to normal)
```

> **Note:** RPO and RTO are **business decisions**, not technical ones. A CEO might say "we can't lose more than 1 hour of data" (RPO = 1 hour) and "we need to be back online within 15 minutes" (RTO = 15 minutes). Your job as an architect is to pick the DR strategy that meets these targets at the lowest cost.

> **Exam Tip:** Lower RPO/RTO = higher cost. The exam often asks you to choose the **most cost-effective** strategy that still meets the stated RPO/RTO requirements.

---

## 📊 2. Disaster Recovery Strategies Spectrum

AWS offers four main DR strategies, ordered from **cheapest/slowest** to **most expensive/fastest**.

![Disaster Recovery Strategies](assets/Disaster%20Recovery%20Strategies.png)

| Strategy | RPO | RTO | Cost | Description |
| --- | --- | --- | --- | --- |
| **Backup & Restore** | Hours | Hours | 💰 Lowest | Restore from backups when disaster strikes |
| **Pilot Light** | Minutes | Minutes–Hours | 💰💰 Low | Critical core always running, scale up on disaster |
| **Warm Standby** | Seconds–Minutes | Minutes | 💰💰💰 Medium | Full system at minimum size, scale up on disaster |
| **Hot Site / Multi-Site** | Near-zero | Seconds–Minutes | 💰💰💰💰 Highest | Full production running in parallel |

```
  ◄─── Cheaper ──────────────────────────────────────── Expensive ───►
  ◄─── Slower Recovery ──────────────────────────────── Faster ──────►

  Backup &        Pilot          Warm           Hot Site /
  Restore         Light          Standby        Multi-Site
    │               │               │               │
    ▼               ▼               ▼               ▼
  Hours RPO       Minutes RPO    Seconds RPO     Near-zero RPO
  Hours RTO       Mins-Hrs RTO   Minutes RTO     Seconds RTO
```

> **Note:** There is no "best" strategy — it depends entirely on your business requirements. A personal blog can tolerate hours of downtime (Backup & Restore). A payment processing system needs near-zero downtime (Hot Site). Most real-world architectures land on **Pilot Light** or **Warm Standby** as the best cost/recovery tradeoff.

---

## 💾 3. Backup & Restore (High RPO)

The simplest and cheapest DR strategy — back up your data regularly and restore it when disaster strikes.

![Backup and Restore (High RPO)](assets/Backup%20and%20Restore%20(High%20RPO).png)

### From On-Premise to AWS

```
  Corporate Data Center                     AWS Cloud
  ┌──────────────────┐                     ┌──────────────────┐
  │  Data Center     │  AWS Storage        │  Amazon S3       │
  │  Servers & DBs   │──Gateway / ────────►│  (Standard)      │
  │                  │  Snowball            │       │          │
  └──────────────────┘                     │       ▼ Lifecycle │
                                           │  S3 Glacier      │
                                           │  (Long-term)     │
                                           └──────────────────┘
```

### Within AWS

```
  AWS Cloud (Normal Operations)             AWS Cloud (After Disaster)
  ┌──────────────────┐                     ┌──────────────────┐
  │  EC2 Instances   │  Scheduled          │  Restore AMIs    │
  │  EBS Volumes     │──Snapshots──────►   │  Restore EBS     │
  │  RDS Databases   │  to S3              │  Restore RDS     │
  │  Redshift        │                     │  from Snapshots   │
  └──────────────────┘                     └──────────────────┘
```

| Aspect | Detail |
| --- | --- |
| **RPO** | High — depends on backup frequency (hours to daily) |
| **RTO** | High — time to restore from snapshots (hours) |
| **Cost** | 💰 Lowest — only pay for storage (S3/Glacier) |
| **Best for** | Non-critical systems, dev/test environments, compliance archives |

> **Note:** The RPO of this strategy equals your **backup frequency**. If you back up every 24 hours, your maximum data loss is 24 hours. If you back up every hour, your maximum data loss is 1 hour. More frequent backups = lower RPO but higher storage costs.

---

## 🔥 4. Pilot Light

A **small, critical version** of your application is always running in the cloud — just enough to keep the "pilot light" on.

![Disaster Recovery – Pilot Light](assets/Disaster%20Recovery%20–%20Pilot%20Light.png)

```
  Normal Operations                         After Disaster
  ┌──────────────────┐                     ┌──────────────────┐
  │ Corporate DC     │    Data             │ AWS Cloud        │
  │                  │───Replication──────► │                  │
  │  App Servers ✅   │    (continuous)     │  RDS (running) ✅ │
  │  Database ✅      │                     │  EC2 (stopped) ⏸️ │
  │                  │                     │       │          │
  └──────────────────┘                     │       ▼ START    │
        Route 53 ──────────────────────────│  EC2 (running) ✅ │
        (DNS failover)                     │  Route 53 → AWS  │
                                           └──────────────────┘
```

| Aspect | Detail |
| --- | --- |
| **RPO** | Minutes — continuous data replication to cloud DB |
| **RTO** | Minutes to hours — time to start EC2 instances and reroute DNS |
| **Cost** | 💰💰 Low — only the database runs 24/7; compute is off |
| **Key Feature** | Database is **always running**; EC2 instances are **provisioned but stopped** |
| **Best for** | Core business systems where data loss must be minimal |

> **Note:** The name "Pilot Light" comes from gas heaters — the small flame that's always burning so the heater can ignite quickly. Similarly, your database (the critical core) is always running, so recovery only requires starting the application servers and switching DNS. This is **significantly faster** than Backup & Restore because you skip the database restore step entirely.

---

## 🌡️ 5. Warm Standby

The **full system** is running in the cloud, but at **minimum capacity**. Upon disaster, you scale up to production load.

![Warm Standby](assets/Warm%20Standby.png)

```
  Normal Operations                         After Disaster
  ┌──────────────────┐                     ┌──────────────────┐
  │ Corporate DC     │    Data             │ AWS Cloud        │
  │                  │───Replication──────► │                  │
  │  App Servers ✅   │    (continuous)     │  RDS Secondary ✅ │
  │  Database ✅      │                     │  EC2 ASG (min) ✅ │
  │  (production)    │                     │       │          │
  └──────────────────┘                     │       ▼ SCALE UP │
        Route 53 ──────────────────────────│  EC2 ASG (prod) ✅│
        (DNS failover)                     │  RDS (promoted)  │
                                           │  Route 53 → AWS  │
                                           └──────────────────┘
```

| Aspect | Detail |
| --- | --- |
| **RPO** | Seconds to minutes — continuous replication |
| **RTO** | Minutes — just scale up, no need to start from scratch |
| **Cost** | 💰💰💰 Medium — full system runs at minimum size 24/7 |
| **Key Feature** | Everything is **running** but at **minimum capacity** (e.g., 1 small EC2 instead of 10 large) |
| **Best for** | Business-critical apps that need fast recovery but can't justify full active-active |

> **Note:** The difference between Pilot Light and Warm Standby is subtle but important. **Pilot Light** = only the database runs; application servers are stopped. **Warm Standby** = everything runs (DB + app servers), just at smaller scale. Warm Standby is faster because you only need to **scale up** existing resources, not **start** them.

---

## 🔥🔥 6. Hot Site / Multi-Site Approach

**Full production** runs simultaneously on-premise AND in AWS in an **Active-Active** configuration.

![Multi Site / Hot Site Approach](assets/Multi%20Site%20%20Hot%20Site%20Approach.png)

```
  Active-Active (Normal Operations)
  ┌──────────────────┐     Route 53      ┌──────────────────┐
  │ Corporate DC     │◄───(weighted/─────►│ AWS Cloud        │
  │                  │    failover)       │                  │
  │  App Servers ✅   │                    │  EC2 (full) ✅    │
  │  Database ✅      │◄──Data Repl──────►│  RDS (full) ✅    │
  │  (full prod)     │   (Active-Active)  │  (full prod)     │
  └──────────────────┘                    └──────────────────┘
         │                                        │
         └──── Both serve production traffic ─────┘
```

| Aspect | Detail |
| --- | --- |
| **RPO** | Near-zero — active-active replication |
| **RTO** | Seconds to minutes — just reroute traffic |
| **Cost** | 💰💰💰💰 Highest — full production in two locations |
| **Key Feature** | **Active-Active** — both sites serve real traffic simultaneously |
| **Best for** | Mission-critical systems (payments, healthcare, financial trading) |

> **Note:** In a true Active-Active setup, Route 53 distributes traffic to **both** locations during normal operations. If one side fails, Route 53 simply stops routing to the failed site — users experience minimal or no disruption. This is the gold standard for DR but costs roughly **2x** your infrastructure budget.

---

## 🌐 7. All AWS Multi-Region

The cloud-native version of Hot Site — **full production running across multiple AWS Regions**.

![All AWS Multi Region](assets/All%20AWS%20Multi%20Region.png)

```
  Region A (us-east-1)                     Region B (eu-west-1)
  ┌──────────────────┐     Route 53      ┌──────────────────┐
  │  EC2 (full) ✅    │◄───(active/──────►│  EC2 (full) ✅    │
  │                  │    active)         │                  │
  │  Aurora Global   │                    │  Aurora Global   │
  │  (Primary) ✅     │◄──Replication────►│  (Secondary) ✅   │
  └──────────────────┘                    └──────────────────┘
         │                                        │
         └── Both regions serve live traffic ─────┘
```

| Aspect | Detail |
| --- | --- |
| **RPO** | Near-zero — Aurora Global replication (< 1 second lag) |
| **RTO** | Seconds — Route 53 failover + Aurora promotion |
| **Database** | **Aurora Global Databases** — primary in Region A, secondary in Region B |
| **Routing** | Active-Active with Route 53 |
| **Best for** | Global SaaS platforms, financial services, any system requiring < 1 minute RTO |

> **Note:** Aurora Global Databases replicate data across regions with typically **less than 1 second** of lag. If Region A fails, you promote the secondary Aurora cluster in Region B to primary — this takes about **1 minute**. Combined with Route 53 health checks and failover routing, you can achieve near-zero downtime.

---

## 💡 8. Disaster Recovery Tips & Best Practices

### Backup

| Strategy | Implementation |
| --- | --- |
| **EBS** | Automated snapshots, cross-region copy |
| **RDS** | Automated backups + manual snapshots |
| **S3** | Lifecycle policies (S3 → S3-IA → Glacier), Cross-Region Replication |
| **On-Premise** | AWS Snowball (bulk) or Storage Gateway (continuous) |

### High Availability

| Strategy | Implementation |
| --- | --- |
| **DNS** | Route 53 health checks + failover routing across regions |
| **Databases** | RDS Multi-AZ, ElastiCache Multi-AZ |
| **Storage** | EFS (multi-AZ), S3 (11 nines durability) |
| **Network** | Site-to-Site VPN as fallback for Direct Connect failure |

### Replication

| Strategy | Implementation |
| --- | --- |
| **Databases** | RDS Cross-Region Read Replicas, Aurora Global Databases |
| **On-Premise → AWS** | Database replication from on-prem to RDS |
| **Storage** | Storage Gateway for continuous on-prem data replication |

### Automation

| Strategy | Implementation |
| --- | --- |
| **Infrastructure** | CloudFormation / Elastic Beanstalk to recreate entire environments |
| **Recovery** | CloudWatch alarms → auto-recover/reboot EC2 instances |
| **Custom** | Lambda functions for customized automation workflows |

### Chaos Engineering

| Practice | Description |
| --- | --- |
| **Netflix Simian Army** | Randomly terminates EC2 instances in production to test resilience |
| **AWS Fault Injection Simulator** | AWS-native service for controlled chaos experiments |

> **Note:** Chaos Engineering is not just a Netflix novelty — it's a **proven methodology** for finding weaknesses before they cause real outages. Start small: terminate one EC2 instance in a non-critical environment and verify your Auto Scaling and health checks respond correctly. Then gradually increase scope.

---

## 🛡️ 9. AWS Elastic Disaster Recovery (DRS)

**AWS Elastic Disaster Recovery** (formerly CloudEndure Disaster Recovery) provides continuous block-level replication of your servers to AWS.

![AWS Elastic Disaster Recovery (DRS)](assets/AWS%20Elastic%20Disaster%20Recovery%20(DRS).png)

| Feature | Detail |
| --- | --- |
| **Formerly** | CloudEndure Disaster Recovery |
| **Function** | Recover physical, virtual, and cloud-based servers into AWS |
| **Replication** | **Continuous block-level** replication (seconds of delay) |
| **Failover** | Minutes to recover to production |
| **Failback** | ✅ Supports failback to on-premises after the disaster is resolved |

### Architecture

```
  Corporate Data Center                    AWS Cloud
  ┌──────────────────┐                    ┌─────────────────────────────┐
  │  Source Servers   │  AWS Replication   │  Staging Area               │
  │  (physical/      │──Agent ──────────► │  (low-cost EC2 + EBS)       │
  │   virtual/cloud) │  continuous        │         │                   │
  │                  │  replication        │         │ Failover          │
  └──────────────────┘  (seconds)         │         ▼ (minutes)        │
                                          │  Production                │
         ◄──── Failback ─────────────────│  (Target EC2 + EBS)        │
         (after disaster resolved)        └─────────────────────────────┘
```

### Use Cases

- Protect critical databases (Oracle, MySQL, SQL Server)
- Protect enterprise applications (SAP)
- **Ransomware protection** — recover to a clean point-in-time
- Migrate workloads with minimal downtime

> **Note:** DRS uses a **staging area** with low-cost EC2 instances and EBS volumes to keep costs down during normal operations. Only when you initiate a failover do full-size production instances spin up. This makes it much cheaper than maintaining a full Hot Site. The key differentiator from MGN is that DRS is for **disaster recovery** (failover + failback), while MGN is for **permanent migration** (cutover, no failback).

---

## 🗄️ 10. AWS Database Migration Service (DMS)

**AWS DMS** enables you to migrate databases to AWS quickly and securely while the **source database remains fully available** during migration.

| Feature | Detail |
| --- | --- |
| **Availability** | Source DB remains **online** during migration — zero downtime |
| **Resilience** | Self-healing — automatically recovers from errors |
| **Homogeneous** | Same engine → same engine (e.g., Oracle → Oracle) |
| **Heterogeneous** | Different engine → different engine (e.g., SQL Server → Aurora) |
| **Replication** | Supports **Continuous Data Replication** via CDC (Change Data Capture) |

### Architecture

```
  Source DB ──────► EC2 Instance (DMS) ──────► Target DB
  (on-prem/        (Replication Instance)      (RDS/Aurora/
   cloud/RDS)      runs the migration task      Redshift/etc.)
```

> **Note:** You must create an **EC2 instance** running DMS to perform the replication tasks — this is the "Replication Instance." Choose the instance size based on your data volume and migration complexity. For large databases, use a **larger instance class** (e.g., `dms.r5.xlarge`) to avoid performance bottlenecks.

> **Exam Tip:** DMS requires a **Replication Instance** (EC2). If a question mentions migrating a database to AWS with zero downtime and continuous replication → **DMS**.

---

## 🔌 11. DMS Sources & Targets

DMS supports a wide range of source and target databases.

### Sources

| Category | Databases |
| --- | --- |
| **On-Premises / EC2** | Oracle, MS SQL Server, MySQL, MariaDB, PostgreSQL, MongoDB, SAP, DB2 |
| **Azure** | Azure SQL Database |
| **AWS** | Amazon RDS (all engines including Aurora), Amazon S3, DocumentDB |

### Targets

| Category | Databases |
| --- | --- |
| **On-Premises / EC2** | Oracle, MS SQL Server, MySQL, MariaDB, PostgreSQL, SAP |
| **AWS Relational** | Amazon RDS (all engines including Aurora) |
| **AWS Analytics** | Redshift, OpenSearch Service, Kinesis Data Streams, Apache Kafka |
| **AWS NoSQL** | DynamoDB, DocumentDB, Amazon Neptune |
| **AWS Storage** | Amazon S3 |
| **Other** | Redis, Babelfish |

> **Note:** DMS supports **more targets than sources** — notice that Redshift, DynamoDB, Kinesis, Kafka, and OpenSearch are **target-only**. You can use DMS to stream database changes into analytics pipelines (DynamoDB/Kinesis/Kafka) in real-time using CDC.

---

## 🔀 12. AWS Schema Conversion Tool (SCT)

**AWS SCT** converts your database schema from one engine to another — required for **heterogeneous migrations**.

| Migration Type | Example |
| --- | --- |
| **OLTP** | SQL Server or Oracle → MySQL, PostgreSQL, Aurora |
| **OLAP** | Teradata or Oracle → Amazon Redshift |

### When to Use SCT

| Scenario | Need SCT? |
| --- | --- |
| Oracle → Aurora PostgreSQL | ✅ **Yes** — different engines |
| SQL Server → MySQL | ✅ **Yes** — different engines |
| PostgreSQL (on-prem) → RDS PostgreSQL | ❌ **No** — same engine, different platform |
| MySQL (on-prem) → RDS MySQL | ❌ **No** — same engine, different platform |

> **Key Rule:** You do **NOT** need SCT if you are migrating the **same DB engine**. Moving PostgreSQL from on-premises to RDS PostgreSQL is a **homogeneous migration** — the engine is still PostgreSQL; RDS is just the managed platform. SCT is only needed when the **engine changes**.

> **Note:** For compute-intensive schema conversions, use **larger EC2 instances** to optimize the conversion speed. SCT is installed **on a server in your environment** (not a managed service) — it runs as a desktop application that connects to both source and target databases.

---

## 🔄 13. DMS — Continuous Replication & Multi-AZ

### Continuous Replication Architecture

![DMS - Continuous Replication](assets/DMS%20-%20Continuous%20Replication.png)

```
  Corporate Data Center                    AWS VPC
  ┌──────────────────┐                    ┌─────────────────────────────┐
  │  Oracle DB       │  AWS SCT           │  Public Subnet              │
  │  (Source)        │──(Schema ─────────►│  DMS Replication Instance   │
  │                  │   Conversion)       │  (Full Load + CDC)         │
  └──────────────────┘                    │         │                   │
                                          │         ▼                   │
                                          │  Private Subnet             │
                                          │  Amazon RDS for MySQL       │
                                          │  (Target)                   │
                                          └─────────────────────────────┘
```

### DMS Multi-AZ Deployment

When Multi-AZ is enabled, DMS maintains a **synchronous standby replica** in a different Availability Zone.

```
  AZ-A                                    AZ-B
  ┌──────────────────┐  Synchronous      ┌──────────────────┐
  │  DMS Replication │──Replication──────►│  DMS Standby     │
  │  Instance        │◄─────────────────│  Replica          │
  │  (Primary)       │                    │  (Standby)       │
  └──────────────────┘                    └──────────────────┘
```

| Advantage | Detail |
| --- | --- |
| **Data Redundancy** | Standby replica in a different AZ |
| **I/O Performance** | Eliminates I/O freezes during backups |
| **Latency** | Minimizes latency spikes |

> **Note:** DMS Multi-AZ is for **high availability of the replication process itself** — it ensures that if the primary DMS instance fails, the standby takes over without losing progress. This does NOT affect the source or target databases — it only protects the migration pipeline.

---

## 🐬 14. RDS & Aurora MySQL Migrations

### RDS MySQL → Aurora MySQL

| Option | Method | Speed | Downtime |
| --- | --- | --- | --- |
| **Option 1** | DB Snapshot from RDS MySQL → Restore as Aurora MySQL | Fast | Brief (snapshot + restore time) |
| **Option 2** | Create Aurora Read Replica from RDS MySQL → Promote when lag = 0 | Slower | Minimal (promote is quick) |

### External MySQL → Aurora MySQL

| Option | Method | Speed |
| --- | --- | --- |
| **Option 1** | **Percona XtraBackup** → S3 → Create Aurora MySQL from S3 | ⚡ Faster |
| **Option 2** | Create Aurora MySQL DB → Use `mysqldump` to import | 🐌 Slower |

> **Note:** Option 2 (Aurora Read Replica) for RDS → Aurora is elegant because it allows you to **test the Aurora cluster** while the original RDS instance continues serving traffic. When the replication lag reaches 0, promote the Aurora replica — this causes a brief outage (seconds to minutes) as DNS switches. However, this approach can **take time and cost money** because you're running both databases simultaneously until promotion.

> **General Rule:** Use **DMS** if both the source and target databases are up and running simultaneously — DMS provides continuous replication with CDC, which is ideal for live migrations with zero downtime.

---

## 🐘 15. RDS & Aurora PostgreSQL Migrations

### RDS PostgreSQL → Aurora PostgreSQL

| Option | Method | Speed | Downtime |
| --- | --- | --- | --- |
| **Option 1** | DB Snapshot from RDS PostgreSQL → Restore as Aurora PostgreSQL | Fast | Brief |
| **Option 2** | Create Aurora Read Replica from RDS PostgreSQL → Promote when lag = 0 | Slower | Minimal |

### External PostgreSQL → Aurora PostgreSQL

| Option | Method |
| --- | --- |
| **Option 1** | Create backup → Upload to S3 → Import using **`aws_s3` Aurora extension** |

> **Note:** The PostgreSQL migration path is nearly identical to MySQL, but the external import uses the **`aws_s3` Aurora extension** instead of Percona XtraBackup. This extension allows Aurora PostgreSQL to directly import data from S3 buckets.

> **General Rule:** Same as MySQL — use **DMS** if both databases are up and running for a live, zero-downtime migration.

---

## 🏢 16. On-Premise Strategy with AWS

AWS provides several services for organizations that want to integrate on-premises infrastructure with the cloud.

| Service | Function |
| --- | --- |
| **Amazon Linux 2 AMI as VM** | Download Amazon Linux 2 AMI as a VM (`.iso`) for VMware, KVM, VirtualBox, Hyper-V |
| **VM Import / Export** | Migrate existing VMs into EC2; create DR copies of on-prem VMs; export EC2 VMs back to on-prem |
| **Application Discovery Service** | Gather info about on-prem servers (utilization, dependencies) to plan migrations; tracked via **Migration Hub** |
| **DMS** | Replicate databases: On-prem → AWS, AWS → AWS, AWS → On-prem |
| **Application Migration Service (MGN)** | Incremental replication of live on-prem servers to AWS |

> **Note:** VM Import/Export is a **two-way** capability — you can bring VMs into AWS and also export them back. This is useful for DR scenarios where you want to maintain the ability to fall back to on-premises. However, for permanent migrations, **MGN is preferred** over VM Import/Export because MGN provides continuous replication and a cleaner cutover process.

> **Exam Tip:** If the question mentions "discover on-premises servers before migration" → **Application Discovery Service**. If it mentions "plan and track the overall migration" → **Migration Hub**. If it mentions "rehost servers with minimal downtime" → **MGN**.

---

## 📦 17. AWS Backup

**AWS Backup** is a fully managed service to **centrally manage and automate backups** across AWS services — no custom scripts or manual processes needed.

### Supported Services

| Category | Services |
| --- | --- |
| **Compute & Storage** | Amazon EC2, Amazon EBS, Amazon S3 |
| **Databases** | Amazon RDS (all engines), Aurora, DynamoDB, DocumentDB, Neptune |
| **File Systems** | Amazon EFS, Amazon FSx (Lustre & Windows File Server) |
| **Hybrid** | AWS Storage Gateway (Volume Gateway) |

### Backup Plans

You create **Backup Plans** that define:

| Setting | Options |
| --- | --- |
| **Frequency** | Every 12 hours, daily, weekly, monthly, cron expression |
| **Backup Window** | Time window for backup execution |
| **Cold Storage Transition** | Never, Days, Weeks, Months, Years |
| **Retention Period** | Always, Days, Weeks, Months, Years |

### Key Capabilities

| Feature | Detail |
| --- | --- |
| **Cross-Region** | ✅ Copy backups to other AWS Regions |
| **Cross-Account** | ✅ Copy backups to other AWS accounts |
| **PITR** | ✅ Point-in-Time Recovery for supported services |
| **On-Demand** | ✅ Manual backup triggers |
| **Tag-Based** | ✅ Automatically assign backup plans based on resource tags |

### AWS Backup Vault Lock

![AWS Backup Vault Lock](assets/AWS%20Backup%20Vault%20Lock.png)

| Feature | Detail |
| --- | --- |
| **WORM** | Enforces **Write Once Read Many** state for all backups in the vault |
| **Protection** | Defends against inadvertent or malicious delete operations |
| **Retention** | Prevents updates that shorten or alter retention periods |
| **Root User** | ⚠️ Even the **root user CANNOT delete backups** when enabled |

```
  AWS Backup
  ┌──────────────────────────────────────────────┐
  │  Backup Plan                                  │
  │  (frequency, window, retention)               │
  │         │                                     │
  │         ▼                                     │
  │  Backup Vault                                 │
  │  ┌────────────────────────────────────────┐   │
  │  │  Backup Vault Lock (WORM) 🔒           │   │
  │  │                                        │   │
  │  │  Recovery Points:                      │   │
  │  │  ├── EC2 Snapshot (2024-01-15)         │   │
  │  │  ├── RDS Snapshot (2024-01-15)         │   │
  │  │  ├── EFS Backup (2024-01-15)          │   │
  │  │  └── DynamoDB Backup (2024-01-15)     │   │
  │  │                                        │   │
  │  │  ❌ Cannot delete (not even root!)     │   │
  │  │  ❌ Cannot shorten retention           │   │
  │  └────────────────────────────────────────┘   │
  └──────────────────────────────────────────────┘
```

> **Note:** Backup Vault Lock is designed for **compliance use cases** (HIPAA, PCI-DSS, financial regulations) where you must prove that backups cannot be tampered with. Once a vault lock is applied in **compliance mode**, it cannot be removed — not even by the root user, not even by AWS Support. This is intentionally irreversible.

> **Exam Tip:** If a question mentions "prevent anyone including root from deleting backups" → **AWS Backup Vault Lock**. This is a very high-frequency exam question.

---

## 🔍 18. AWS Application Discovery Service

**Application Discovery Service** helps you plan migration projects by gathering information about your on-premises data centers.

### Discovery Methods

| Method | Type | What It Gathers |
| --- | --- | --- |
| **Agentless Discovery** | AWS Agentless Discovery Connector | VM inventory, configuration, performance history (CPU, memory, disk usage) |
| **Agent-Based Discovery** | AWS Application Discovery Agent | System config, system performance, running processes, **network connections between systems** |

```
  On-Premises Data Center                  AWS Cloud
  ┌──────────────────────┐                ┌──────────────────┐
  │  Server A            │  Discovery     │  Application     │
  │  ├── Agent/Connector │──Data ────────►│  Discovery       │
  │  Server B            │                │  Service         │
  │  ├── Agent/Connector │──Data ────────►│       │          │
  │  Server C            │                │       ▼          │
  │  └── Agent/Connector │──Data ────────►│  Migration Hub   │
  └──────────────────────┘                │  (visualization) │
                                          └──────────────────┘
```

| Comparison | Agentless | Agent-Based |
| --- | --- | --- |
| **Install** | VMware connector (no agent on each VM) | Install agent on each server |
| **Depth** | Surface-level (VM config + performance) | Deep (processes, network connections) |
| **Best for** | Quick inventory scan | Detailed dependency mapping |
| **Output** | VM metadata | Application dependency graphs |

> **Note:** The **agent-based** method is more thorough because it captures **network connections between systems** — this is critical for understanding application dependencies. For example, it can reveal that Server A talks to Database B on port 3306, which tells you they must migrate together. The **agentless** method is faster to deploy but only gives you surface-level metrics.

> **Exam Tip:** Both methods feed data into **AWS Migration Hub**, which provides a single place to track the progress of migrations across multiple AWS tools (DMS, MGN, etc.).

---

## 🚀 19. AWS Application Migration Service (MGN)

**AWS MGN** (formerly CloudEndure Migration, replacing AWS Server Migration Service/SMS) is a **lift-and-shift (rehost)** solution for migrating applications to AWS.

![AWS Application Migration Service (MGN)](assets/AWS%20Application%20Migration%20Service%20(MGN).png)

| Feature | Detail |
| --- | --- |
| **Formerly** | CloudEndure Migration → now AWS MGN |
| **Replaces** | AWS Server Migration Service (SMS) |
| **Migration Type** | Lift-and-shift (**rehost**) |
| **Targets** | Physical, virtual, and cloud-based servers |
| **Downtime** | **Minimal** — continuous replication until cutover |

### Architecture

```
  Corporate Data Center                    AWS Cloud
  ┌──────────────────┐                    ┌─────────────────────────────┐
  │  Source Servers   │  AWS Replication   │  Staging Area               │
  │  (OS/Apps/DBs)   │──Agent ──────────► │  (low-cost EC2 + EBS)       │
  │                  │  continuous        │         │                   │
  │                  │  replication        │         │ Cutover           │
  └──────────────────┘                    │         ▼ (one-time)       │
                                          │  Production                │
                                          │  (Target EC2 + EBS)        │
                                          └─────────────────────────────┘
```

### MGN vs DRS — Key Difference

| Feature | MGN | DRS |
| --- | --- | --- |
| **Purpose** | Permanent **migration** (move to AWS) | **Disaster recovery** (protect on-prem) |
| **Direction** | One-way: on-prem → AWS | Two-way: on-prem ↔ AWS |
| **Failback** | ❌ No failback (it's a permanent move) | ✅ Supports failback |
| **Final Step** | **Cutover** (decommission source) | **Failover** (keep source for failback) |

> **Note:** MGN and DRS look architecturally identical (both use replication agents, staging areas, and target instances), but they serve **fundamentally different purposes**. MGN is for when you want to **permanently move** to AWS. DRS is for when you want to **keep running on-premises** but have AWS as a safety net. Don't confuse them on the exam.

---

## ☁️ 20. VMware Cloud on AWS

**VMware Cloud on AWS** allows customers to extend their on-premises VMware vSphere environments to the AWS Cloud.

![VMware Cloud on AWS](assets/VMware%20Cloud%20on%20AWS.png)

| Feature | Detail |
| --- | --- |
| **Stack** | VMware vSphere, vSAN, and NSX running on **dedicated AWS infrastructure** |
| **Integration** | Direct access to AWS services (EC2, S3, Direct Connect, FSx, RDS, Redshift) |
| **Management** | Managed through the same **vCenter** tools teams already use |

### Use Cases

| Use Case | Description |
| --- | --- |
| **Migration** | Migrate VMware vSphere-based workloads to AWS without re-architecting |
| **Hybrid Workloads** | Run production across VMware private, public, and hybrid cloud environments |
| **Disaster Recovery** | Use AWS as a DR target for VMware workloads |

```
  On-Premises                              AWS Cloud
  ┌──────────────────┐                    ┌──────────────────────────────┐
  │  vCenter          │                    │  VMware Cloud on AWS         │
  │  ┌──────────────┐│    Extend          │  ┌──────────────────────┐   │
  │  │ vSphere VMs  ││───────────────────►│  │ vSphere, vSAN, NSX  │   │
  │  │              ││                    │  │                      │   │
  │  └──────────────┘│                    │  └──────────┬───────────┘   │
  │                  │                    │             │ Integrates    │
  └──────────────────┘                    │             ▼               │
                                          │  AWS Services               │
                                          │  (EC2, S3, RDS, FSx, DX)    │
                                          └──────────────────────────────┘
```

> **Note:** VMware Cloud on AWS is **NOT** just running VMs on EC2. It runs the full VMware software stack (vSphere, vSAN, NSX) on **dedicated, bare-metal AWS infrastructure**. This means your VMware administrators can use their existing tools and skills without retraining. The key benefit is seamless integration with native AWS services alongside your VMware workloads.

---

## 📡 21. Transferring Large Amounts of Data into AWS

### Example Scenario

**Transfer 200 TB of data** to the cloud with a **100 Mbps** internet connection.

| Method | Setup Time | Transfer Time | Notes |
| --- | --- | --- | --- |
| **Internet / Site-to-Site VPN** | Immediate | **~185 days** | Simple but extremely slow for large datasets |
| **Direct Connect (1 Gbps)** | Over 1 month | **~18.5 days** | Faster, but long initial provisioning |
| **AWS Snowball** | 1-2 weeks | **~1 week** (end-to-end) | Physical device shipped to you; can combine with DMS |

```
  200 TB Data Transfer Comparison

  Internet (100 Mbps):  ████████████████████████████████████████  ~185 days
  Direct Connect (1G):  ████████                                  ~18.5 days
  Snowball:             ██                                        ~1 week
```

### Recommendation

| Scenario | Best Option |
| --- | --- |
| **One-time bulk transfer** (TB-scale) | 📦 **AWS Snowball** — fastest end-to-end |
| **Ongoing replication** | 🔄 **Site-to-Site VPN** or **Direct Connect + DMS/DataSync** |
| **Hybrid** (bulk + ongoing) | 📦 Snowball for initial load → 🔄 DMS/DataSync for ongoing CDC |

> **Note:** The math is straightforward: 200 TB × 8 bits/byte = 1,600,000 Gbits ÷ 0.1 Gbps = 16,000,000 seconds ÷ 86,400 seconds/day ≈ **185 days**. This is why physical data transfer (Snowball) exists — at petabyte scale, it's literally faster to FedEx a hard drive than to upload over the internet. This concept is often tested on the exam.

> **Exam Tip:** If the question mentions "large one-time data transfer" + "takes too long over the internet" → **Snowball**. If it mentions "ongoing replication after initial transfer" → **DMS or DataSync over Direct Connect**.

---

## 🚨 22. Certification Exam Traps & Scenario Analysis

### 🚨 Trap 1: Pilot Light vs Warm Standby
- **Question:** Your DR strategy has the database always running in AWS and EC2 instances provisioned but stopped. What strategy is this?
- **Answer:** **Pilot Light.** In Warm Standby, EC2 instances would be **running** (at minimum capacity), not stopped.

### 🚨 Trap 2: SCT Not Needed for Same Engine
- **Question:** You're migrating PostgreSQL from on-premises to RDS PostgreSQL. Do you need AWS SCT?
- **Answer:** **No.** SCT is only needed for **heterogeneous** migrations (different engines). Same engine = no schema conversion needed.

### 🚨 Trap 3: DMS Requires a Replication Instance
- **Question:** Can DMS migrate databases without any infrastructure?
- **Answer:** **No.** You must provision an **EC2-based Replication Instance** running DMS. This is NOT a serverless service.

### 🚨 Trap 4: MGN vs DRS
- **Question:** You want to migrate servers permanently to AWS with minimal downtime.
- **Answer:** **MGN.** DRS is for disaster recovery (temporary failover + failback). MGN is for permanent migration (cutover + decommission source).

### 🚨 Trap 5: Backup Vault Lock — Root Can't Delete
- **Question:** A compliance requirement states that no one, including administrators, should be able to delete backups.
- **Answer:** **AWS Backup Vault Lock** in compliance mode. Even the root user cannot delete or modify backups.

### 🚨 Trap 6: Discovery Service — Agent vs Agentless
- **Question:** You need to map network dependencies between on-premises servers before migration.
- **Answer:** **Agent-based Discovery.** The agentless method only captures VM inventory and performance — it does NOT capture network connections between systems.

### 🚨 Trap 7: Snowball for Large Data Transfers
- **Question:** You need to transfer 200 TB to AWS. Your internet is 100 Mbps. What's fastest?
- **Answer:** **AWS Snowball** (~1 week). Internet would take ~185 days. Even Direct Connect at 1 Gbps takes ~18.5 days plus setup time.

### 🚨 Trap 8: Active-Active vs Active-Passive
- **Question:** Route 53 distributes traffic to both on-premises and AWS simultaneously. Which DR strategy?
- **Answer:** **Hot Site / Multi-Site (Active-Active).** If only one site serves traffic at a time, it would be Warm Standby or Pilot Light (Active-Passive).

### 🚨 Trap 9: Aurora Read Replica Promotion
- **Question:** You created an Aurora Read Replica from RDS MySQL. When should you promote it?
- **Answer:** When the **replication lag is 0**. Promoting while lag > 0 means losing the un-replicated data.

### 🚨 Trap 10: DRS Formerly CloudEndure
- **Question:** A question references "CloudEndure Disaster Recovery" — what is the current service name?
- **Answer:** **AWS Elastic Disaster Recovery (DRS).** CloudEndure was rebranded. Similarly, CloudEndure Migration became **AWS MGN**, and AWS SMS was replaced by MGN.

---

## ✅ 23. Production Best Practices

### DR Strategy Selection
- **Match RPO/RTO to business requirements** — don't overspend on Hot Site if Pilot Light meets your SLAs.
- **Start with Pilot Light or Warm Standby** — they offer the best cost/recovery tradeoff for most applications.
- **Use Aurora Global Databases for multi-region DR** — sub-second replication makes it ideal for cloud-native architectures.
- **Test your DR plan regularly** — a DR plan that hasn't been tested is not a plan, it's a hope.

### Database Migrations
- **Use DMS with CDC for live migrations** — zero downtime and continuous data sync until cutover.
- **Use SCT only for heterogeneous migrations** — don't add complexity for same-engine moves.
- **Enable DMS Multi-AZ for critical migrations** — protects the replication pipeline from AZ failures.
- **Prefer Aurora Read Replica for RDS→Aurora** — wait for lag = 0, then promote for a clean cutover.

### Application Migrations
- **Use Application Discovery Service before migration** — understand dependencies before moving anything.
- **Use agent-based discovery for complex environments** — network dependency mapping prevents migration surprises.
- **Use MGN for lift-and-shift** — continuous replication minimizes downtime during cutover.
- **Track everything in Migration Hub** — single pane of glass for all migration progress.

### Backup Strategy
- **Enable AWS Backup for all production workloads** — centralized, automated, tag-based backup management.
- **Use cross-region and cross-account backups** — protects against regional outages and account compromise.
- **Enable Backup Vault Lock for compliance** — immutable backups that even root can't delete.
- **Set up lifecycle transitions to cold storage** — reduce costs for long-term retention.

### Data Transfer
- **Use Snowball for bulk initial loads** — physical transfer beats internet for TB+ datasets.
- **Use Direct Connect + DMS/DataSync for ongoing** — reliable, high-bandwidth continuous replication.
- **Combine Snowball + DMS for hybrid approach** — initial bulk via Snowball, then CDC for ongoing changes.

---

## 🔥 24. High-Frequency Exam Facts

```
  ┌──────────────────────────────────────────────────────────────────────────┐
  │          SAA-C03 DISASTER RECOVERY & MIGRATIONS EXAM FACTS              │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  DR FUNDAMENTALS                                                        │
  │  ✅ RPO = max data loss (time), RTO = max downtime (time)              │
  │  ✅ Lower RPO/RTO = higher cost — always choose most cost-effective    │
  │  ✅ 4 strategies: Backup & Restore → Pilot Light → Warm → Hot Site    │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  DR STRATEGIES                                                          │
  │  ✅ Backup & Restore: highest RPO, cheapest, restore from S3/snapshots │
  │  ✅ Pilot Light: DB runs 24/7, EC2 stopped, start on disaster          │
  │  ✅ Warm Standby: full system at MIN size, scale up on disaster        │
  │  ✅ Hot Site: full prod active-active, near-zero RTO, most expensive   │
  │  ✅ Multi-Region: Aurora Global + Route 53 active-active               │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  DRS & MGN                                                              │
  │  ✅ DRS (Elastic Disaster Recovery) = failover + failback (DR)         │
  │  ✅ MGN (Application Migration Service) = cutover (permanent move)     │
  │  ✅ Both use replication agents + staging areas + target instances      │
  │  ✅ DRS was CloudEndure DR, MGN was CloudEndure Migration / SMS        │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  DMS & SCT                                                              │
  │  ✅ DMS = database migration, source stays online, requires EC2        │
  │  ✅ DMS supports CDC (Change Data Capture) for continuous replication   │
  │  ✅ SCT = schema conversion for heterogeneous migrations only          │
  │  ✅ Same engine migration = NO SCT needed (PostgreSQL → RDS PG = no)   │
  │  ✅ DMS Multi-AZ = HA for replication instance, NOT for databases      │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  DATABASE MIGRATIONS                                                    │
  │  ✅ RDS → Aurora: Snapshot restore OR Read Replica (promote at lag=0)  │
  │  ✅ External MySQL → Aurora: Percona XtraBackup → S3 (fastest)         │
  │  ✅ External PostgreSQL → Aurora: backup → S3 → aws_s3 extension      │
  │  ✅ General rule: use DMS if both DBs are up and running               │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  AWS BACKUP                                                             │
  │  ✅ Centralized backup across EC2/EBS/S3/RDS/Aurora/DynamoDB/EFS/FSx   │
  │  ✅ Cross-region + cross-account backups supported                     │
  │  ✅ Backup Vault Lock = WORM, root CANNOT delete, compliance mode      │
  │  ✅ Tag-based policies for automatic backup plan assignment             │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  DISCOVERY & MIGRATION PLANNING                                         │
  │  ✅ Application Discovery Service: agentless (VMs) vs agent (deep)     │
  │  ✅ Agent-based captures network connections (dependency mapping)       │
  │  ✅ Migration Hub = single pane for tracking all migrations             │
  ├──────────────────────────────────────────────────────────────────────────┤
  │  VMWARE & DATA TRANSFER                                                 │
  │  ✅ VMware Cloud on AWS = full vSphere stack on dedicated AWS hardware  │
  │  ✅ Snowball: ~1 week for 200TB vs ~185 days over 100 Mbps internet    │
  │  ✅ Ongoing replication: Site-to-Site VPN or DX + DMS/DataSync         │
  │  ✅ Hybrid approach: Snowball (initial) + DMS/DataSync (ongoing)       │
  └──────────────────────────────────────────────────────────────────────────┘
```
