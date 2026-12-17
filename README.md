![Awesome Database Backup & Recovery](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Database Backup & Recovery

> **Curated List of Top Database Backup, Point-in-Time Recovery (PITR), & Disaster Recovery Tools (SaaS & Open-Source)**  
> *Last updated: December 2026*

This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Backup & Recovery**. These tools automate physical and logical snapshots, continuous Write-Ahead Log (WAL) / binlog archiving, point-in-time recovery (PITR), cross-region replication, immutable object storage backups, and rapid disaster recovery across PostgreSQL, MySQL, MariaDB, MongoDB, SQLite, Cassandra, and cloud-native databases.

**Open-source emphasis**: Ideal for DBAs, SREs, platform engineers, and organizations building resilient, zero-lock-in database infrastructure.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global **Enterprise Backup & Recovery Software** market is valued at approximately **$10.6 billion** (growing at ~9.7% CAGR toward **$16.8+ billion** by the late 2020s), driven heavily by ransomware resilience, immutable cloud storage, and multi-cloud database proliferation. The market is **moderately to highly concentrated** at the enterprise core—where a handful of platform leaders (AWS, Veeam, Cohesity-Veritas, Rubrik, and Commvault) command the majority of large-scale enterprise spend—while remaining **fragmented** in the SMB, edge, and open-source segments.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Backup](https://amazon.com)** | Fully managed, policy-based backup service that centralizes and automates data protection across Amazon RDS, Aurora, DynamoDB, DocumentDB, and EC2 databases. | **$0.05/GB-month** (EBS/EFS/S3 warm); **$0.095/GB-month** (RDS); **$0.10/GB-month** (DynamoDB) | **20 GB** free backup storage for RDS/Aurora (up to DB size) & **5 GB/month** EFS (12 months) via AWS Free Tier | **~$128.7B** annual AWS revenue (FY2025) |
| **[MongoDB Atlas Backup & Recovery](https://mongodb.com)** | Fully managed cloud backup service for MongoDB providing continuous incremental snapshots, point-in-time recovery, and cross-region snapshot distribution. | **$0.10/day** (up to **$3/month** cap) for M0 backup add-on; **$8/month** (Flex tier); **$57/month** (M10 Dedicated) | **M0 Free Forever:** 512 MB storage, 100 ops/sec, 500 connections, 10 GB/7-day transfer (manual `mongodump` only) | **~$2.46B** annual revenue (FY2026) / **~$21B** market cap |
| **[Veeam Data Platform](https://veeam.com)** | Enterprise backup, disaster recovery, and ransomware protection platform supporting application-consistent backups for PostgreSQL, MySQL, SQL Server, Oracle, and MongoDB. | **~$95/workload/year** (Essentials tier, sold in packs of 5) | **30-day** full-featured free trial; **Free Community Edition** forever up to **10 workloads** | **>$2B** ARR / **$15B** valuation |
| **[Cohesity DataProtect](https://cohesity.com)** | AI-powered enterprise data protection and backup-as-a-service platform with instant mass restore capabilities for hybrid and multi-cloud database workloads. | **$200–$500+/TB/year** (DPaaS); **$29,000/year** (10 BETB AWS Marketplace package) | **30-day** free trial for cloud-managed DataProtect as a Service | **~$1.5B** ARR (~$1.7B–$2.0B pro forma) / **~$7B–$8B** valuation |
| **[Rubrik Security Cloud](https://rubrik.com)** | Zero-trust data security and backup platform offering automated policy-driven protection, immutable backups, and rapid recovery for enterprise and cloud databases. | **~$130/usable BETB/month** (Foundation list); **$50,000–$68,000/year** typical entry contract | **30-day** free trial (Salesforce AppExchange) or guided PoC for core enterprise platform | **~$1.32B** annual revenue (FY2026) / **~$22B–$25B** market cap |
| **[Commvault Cloud](https://commvault.com)** | Unified cyber resilience and enterprise backup solution covering relational, NoSQL, and cloud-native databases with granular recovery and air-gapped storage. | **$58.50/TB/month** (File & Object); **$70–$90/TB/month** (Database backup) | **30-day** full-featured free trial (no credit card required) | **~$1.18B** annual revenue (FY2026) / **~$6.6B–$7.5B** market cap |
| **[Acronis Cyber Protect](https://acronis.com)** | Integrated cyber protection and backup platform combining automated database snapshots, disaster recovery orchestration, and anti-malware defense. | **$85/year** (base business tier); consumption-based via partners for Cloud | **30-day** full-featured free trial | **~$420M–$560M** est. annual revenue / **>$3.5B** valuation |
| **[HYCU](https://hycu.com)** | Multi-cloud and SaaS data protection platform delivering application-aware, agentless database backup and disaster recovery across AWS, Azure, Google Cloud, and on-premises environments. | **$174.20/month** (25 VMs, ~$6.97/VM/month); **$5,000/year** (Starter Bundle, <100 employees) | **14-day** free trial (software fee waived; cloud infrastructure costs apply) | **~$45M–$60M** est. ARR / **~$250M–$500M** est. valuation |
| **[Clumio](https://clumio.com)** | Air-gapped, cloud-native backup-as-a-service built on AWS for protecting Amazon RDS, DynamoDB, and S3 data lakes with ransomware immutability. | **$0.010–$0.045/GiB-month** (EC2/EBS/RDS/DynamoDB); **$0.025/GiB-month** (S3 Standard) | **30-day** free trial via AWS Marketplace (or up to designated usage credit limit) | Double-digit millions ARR / Acquired by Commvault for **$47M** |
| **[ScaleGrid](https://scalegrid.io)** | Database-as-a-Service (DBaaS) platform providing automated scheduled backups, point-in-time recovery, and custom backup retention for PostgreSQL, MySQL, MongoDB, and Redis. | **$6/month** (BYOC Nano); **$10–$23/month** (Dedicated Hosting) | **7-day** free trial (no credit card required) | **~$2.2M** est. annual revenue |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub stars (descending):

- **[Restic](https://github.com/restic/restic)** [![GitHub stars](https://img.shields.io/github/stars/restic/restic?style=social&color=white)](https://github.com/restic/restic/stargazers) — Modern, secure, and deduplicated backup program written in Go ideal for automating encrypted, verifiable snapshots of database exports to cloud and local repositories.
- **[pg_dump / pg_basebackup (PostgreSQL)](https://github.com/postgres/postgres)** [![GitHub stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers) — Core built-in PostgreSQL utilities for logical SQL/custom-format exports (`pg_dump`) and consistent physical base backups (`pg_basebackup`) for streaming replication and PITR.
- **[Duplicati](https://github.com/duplicati/duplicati)** [![GitHub stars](https://img.shields.io/github/stars/duplicati/duplicati?style=social&color=white)](https://github.com/duplicati/duplicati/stargazers) — Free, open-source backup client that securely stores encrypted, incremental, compressed backups on cloud storage services and remote file servers.
- **[Kopia](https://github.com/kopia/kopia)** [![GitHub stars](https://img.shields.io/github/stars/kopia/kopia?style=social&color=white)](https://github.com/kopia/kopia/stargazers) — Fast, encrypted, and deduplicated open-source backup tool with CLI and GUI interfaces, widely used for backing up database dump directories to S3, B2, GCS, and local storage.
- **[Litestream](https://github.com/benbjohnson/litestream)** [![GitHub stars](https://img.shields.io/github/stars/benbjohnson/litestream?style=social&color=white)](https://github.com/benbjohnson/litestream/stargazers) — Standalone disaster recovery tool for SQLite that continuously replicates database changes to Amazon S3, Azure Blob Storage, GCS, or SFTP for real-time point-in-time recovery.
- **[BorgBackup](https://github.com/borgbackup/borg)** [![GitHub stars](https://img.shields.io/github/stars/borgbackup/borg?style=social&color=white)](https://github.com/borgbackup/borg/stargazers) — Deduplicating archiver providing authenticated encryption and high-ratio compression for efficient daily storage of logical database dumps.
- **[Velero](https://github.com/vmware-tanzu/velero)** [![GitHub stars](https://img.shields.io/github/stars/vmware-tanzu/velero?style=social&color=white)](https://github.com/vmware-tanzu/velero/stargazers) — Open-source Kubernetes backup and migration tool that snapshots persistent volumes and database workloads on clusters and replicates them to object storage.
- **[Mariabackup](https://github.com/MariaDB/server)** [![GitHub stars](https://img.shields.io/github/stars/MariaDB/server?style=social&color=white)](https://github.com/MariaDB/server/stargazers) — Official open-source physical online backup tool for MariaDB Server supporting full and incremental backups without locking tables.
- **[pgBackRest](https://github.com/pgbackrest/pgbackrest)** [![GitHub stars](https://img.shields.io/github/stars/pgbackrest/pgbackrest?style=social&color=white)](https://github.com/pgbackrest/pgbackrest/stargazers) — Reliable, high-performance backup and restore solution for PostgreSQL supporting parallel backup/restore, incremental/differential backups, WAL archiving, and S3/GCS/Azure storage.
- **[WAL-G](https://github.com/wal-g/wal-g)** [![GitHub stars](https://img.shields.io/github/stars/wal-g/wal-g?style=social&color=white)](https://github.com/wal-g/wal-g/stargazers) — Fast archival and restoration tool built in Go for PostgreSQL, MySQL, MariaDB, MongoDB, and Redis with delta backups, compression, encryption, and cloud object storage support.
- **[Barman](https://github.com/EnterpriseDB/barman)** [![GitHub stars](https://img.shields.io/github/stars/EnterpriseDB/barman?style=social&color=white)](https://github.com/EnterpriseDB/barman/stargazers) — Disaster recovery manager for PostgreSQL servers written in Python, enabling remote backups, point-in-time recovery (PITR), and WAL streaming across multiple instances.
- **[mydumper & myloader](https://github.com/mydumper/mydumper)** [![GitHub stars](https://img.shields.io/github/stars/mydumper/mydumper?style=social&color=white)](https://github.com/mydumper/mydumper/stargazers) — High-performance, multi-threaded logical backup and restore toolset for MySQL and MariaDB offering consistent snapshots and parallel table dumping.
- **[MongoShake](https://github.com/alibaba/MongoShake)** [![GitHub stars](https://img.shields.io/github/stars/alibaba/MongoShake?style=social&color=white)](https://github.com/alibaba/MongoShake/stargazers) — Universal data replication and backup platform for MongoDB that captures oplogs for continuous incremental backup and cross-datacenter disaster recovery.
- **[Percona Toolkit](https://github.com/percona/percona-toolkit)** [![GitHub stars](https://img.shields.io/github/stars/percona/percona-toolkit?style=social&color=white)](https://github.com/percona/percona-toolkit/stargazers) — Collection of advanced open-source command-line tools for MySQL, MariaDB, and MongoDB administration, verification, and backup integrity checks.
- **[Percona XtraBackup](https://github.com/percona/percona-xtrabackup)** [![GitHub stars](https://img.shields.io/github/stars/percona/percona-xtrabackup?style=social&color=white)](https://github.com/percona/percona-xtrabackup/stargazers) — Open-source hot backup utility for MySQL, Percona Server, and MariaDB that performs non-blocking physical backups of InnoDB and XtraDB databases.
- **[pg_probackup](https://github.com/postgrespro/pg_probackup)** [![GitHub stars](https://img.shields.io/github/stars/postgrespro/pg_probackup?style=social&color=white)](https://github.com/postgrespro/pg_probackup/stargazers) — Backup and recovery manager for PostgreSQL with page-level incremental backups, validation, and retention policies.
- **[Percona Backup for MongoDB (PBM)](https://github.com/percona/percona-backup-mongodb)** [![GitHub stars](https://img.shields.io/github/stars/percona/percona-backup-mongodb?style=social&color=white)](https://github.com/percona/percona-backup-mongodb/stargazers) — Distributed, low-impact backup and point-in-time recovery solution for MongoDB sharded clusters and replica sets using S3-compatible or filesystem storage.
- **[Medusa (Apache Cassandra)](https://github.com/thelastpickle/cassandra-medusa)** [![GitHub stars](https://img.shields.io/github/stars/thelastpickle/cassandra-medusa?style=social&color=white)](https://github.com/thelastpickle/cassandra-medusa/stargazers) — Command-line tool and service developed by The Last Pickle for managing full and differential backups and restores of Apache Cassandra clusters to cloud object storage.

**💡 Frameworks for building custom systems**: Combine **pgBackRest** or **WAL-G** with **MinIO** (self-hosted S3 object storage), **Prometheus + Grafana** for backup health alerting, and **Kubernetes Operators (CloudNativePG / Velero)** for fully automated, zero-lock-in database disaster recovery.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Backup-Recovery&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Backup-Recovery&type=date&legend=top-left)

## 💖 Support

Thank you for visiting **Awesome Database Backup & Recovery**! If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute new tools or updates
- 📢 **Share** it with your team or community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
