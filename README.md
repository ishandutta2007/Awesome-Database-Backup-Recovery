# Awesome-Database-Backup-Recovery
# Awesome-Database-Backup-Recovery

## Top Database Backup & Recovery Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Automated Database Backups, Point-in-Time Recovery (PITR), Disaster Recovery & Data Protection*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Backup & Recovery**. These tools automate physical and logical snapshots, continuous Write-Ahead Log (WAL) / binlog archiving, point-in-time recovery (PITR), cross-region replication, immutable object storage backups, and rapid disaster recovery across relational, NoSQL, and cloud-native databases.

**Examples** include MongoDB Backup and Recovery, Veeam, Rubrik, Cohesity, Commvault, AWS Backup, HYCU, Clumio, Acronis, and ScaleGrid (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, automated WAL archiving, incremental snapshots, and zero-lock-in recovery — ideal for DBAs, SREs, platform engineers, and organizations building resilient database infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas Backup & Recovery](https://mongodb.com)**  
  Fully managed cloud backup service for MongoDB providing continuous incremental snapshots, point-in-time recovery, and cross-region snapshot distribution.

- **[Veeam Data Platform](https://veeam.com)**  
  Enterprise backup, disaster recovery, and ransomware protection platform supporting application-consistent backups for PostgreSQL, MySQL, SQL Server, Oracle, and MongoDB.

- **[Rubrik Security Cloud](https://rubrik.com)**  
  Zero-trust data security and backup platform offering automated policy-driven protection, immutable backups, and rapid recovery for enterprise and cloud databases.

- **[Cohesity DataProtect](https://cohesity.com)**  
  AI-powered enterprise data protection and backup-as-a-service platform with instant mass restore capabilities for hybrid and multi-cloud database workloads.

- **[Commvault Cloud](https://commvault.com)**  
  Unified cyber resilience and enterprise backup solution covering relational, NoSQL, and cloud-native databases with granular recovery and air-gapped storage.

- **[AWS Backup](https://amazon.com)**  
  Fully managed, policy-based backup service that centralizes and automates data protection across Amazon RDS, Aurora, DynamoDB, DocumentDB, and EC2 databases.

- **[HYCU](https://hycu.com)**  
  Multi-cloud and SaaS data protection platform delivering application-aware, agentless database backup and disaster recovery across AWS, Azure, Google Cloud, and on-premises environments.

- **[Clumio](https://clumio.com)**  
  Air-gapped, cloud-native backup-as-a-service built on AWS for protecting Amazon RDS, DynamoDB, and S3 data lakes with ransomware immutability.

- **[Acronis Cyber Protect](https://acronis.com)**  
  Integrated cyber protection and backup platform combining automated database snapshots, disaster recovery orchestration, and anti-malware defense.

- **[ScaleGrid](https://scalegrid.io)**  
  Database-as-a-Service (DBaaS) platform providing automated scheduled backups, point-in-time recovery, and custom backup retention for PostgreSQL, MySQL, MongoDB, and Redis.


## Open-Source GitHub Projects

- **[pgBackRest](https://github.com)**  
  Reliable, high-performance backup and restore solution for PostgreSQL supporting parallel backup/restore, incremental/differential backups, WAL archiving, and S3/GCS/Azure storage.

- **[Barman](https://github.com)**  
  Disaster recovery manager for PostgreSQL servers written in Python, enabling remote backups, point-in-time recovery (PITR), and WAL streaming across multiple instances.

- **[WAL-G](https://github.com)**  
  Fast archival and restoration tool built in Go for PostgreSQL, MySQL, MariaDB, MongoDB, and Redis with delta backups, compression, encryption, and cloud object storage support.

- **[Percona XtraBackup](https://github.com)**  
  Open-source hot backup utility for MySQL, Percona Server, and MariaDB that performs non-blocking physical backups of InnoDB and XtraDB databases.

- **[Percona Backup for MongoDB (PBM)](https://github.com)**  
  Distributed, low-impact backup and point-in-time recovery solution for MongoDB sharded clusters and replica sets using S3-compatible or filesystem storage.

- **[mydumper & myloader](https://github.com)**  
  High-performance, multi-threaded logical backup and restore toolset for MySQL and MariaDB offering consistent snapshots and parallel table dumping.

- **[Litestream](https://github.com)**  
  Standalone disaster recovery tool for SQLite that continuously replicates database changes to Amazon S3, Azure Blob Storage, GCS, or SFTP for real-time point-in-time recovery.

- **[pg_dump / pg_basebackup (PostgreSQL)](https://github.com)**  
  Core built-in PostgreSQL utilities for logical SQL/custom-format exports (`pg_dump`) and consistent physical base backups (`pg_basebackup`) for streaming replication and PITR.

- **[Medusa (Apache Cassandra)](https://github.com)**  
  Command-line tool and service developed by The Last Pickle for managing full and differential backups and restores of Apache Cassandra clusters to cloud object storage.

- **[Mariabackup](https://github.com)**  
  Official open-source physical online backup tool for MariaDB Server supporting full and incremental backups without locking tables.

- **[Velero](https://github.com)**  
  Open-source Kubernetes backup and migration tool that snapshots persistent volumes and database workloads on clusters and replicates them to object storage.

- **[Kopia](https://github.com)**  
  Fast, encrypted, and deduplicated open-source backup tool with CLI and GUI interfaces, widely used for backing up database dump directories to S3, B2, GCS, and local storage.

- **[Restic](https://github.com)**  
  Modern, secure, and deduplicated backup program written in Go ideal for automating encrypted, verifiable snapshots of database exports to cloud and local repositories.

- **[BorgBackup](https://github.com)**  
  Deduplicating archiver providing authenticated encryption and high-ratio compression for efficient daily storage of logical database dumps.

- **[Duplicati](https://github.com)**  
  Free, open-source backup client that stores encrypted, incremental, compressed database backups on cloud storage services and remote file servers via a web interface.

- **[CloudNativePG](https://github.com)**  
  Kubernetes operator for PostgreSQL featuring built-in continuous backup to object stores, volume snapshots, and automated point-in-time recovery.

- **[Zalando Postgres Operator](https://github.com)**  
  Kubernetes operator that manages highly available PostgreSQL clusters with integrated WAL-G continuous archiving and automated S3/GCS disaster recovery.

- **[KubeDB](https://github.com)**  
  Production-grade Kubernetes database operator supporting scheduled snapshots, point-in-time recovery, and stash-based backups for PostgreSQL, MySQL, MongoDB, Redis, and Elasticsearch.

- **[Stash by AppsCode](https://github.com)**  
  Cloud-native backup and recovery solution for Kubernetes workloads, volumes, and databases using Restic under the hood.

- **[Autobase](https://github.com)**  
  Automated PostgreSQL high-availability deployment and management platform with pre-configured pgBackRest backups and disaster recovery workflows.

### Additional Strong Open-Source Options

- **[pg_probackup](https://github.com)** — Backup and recovery manager for PostgreSQL with page-level incremental backups, validation, and retention policies.
- **[OmniDB / pgAdmin Backup Schedulers](https://github.com)** — Web-based administration interfaces for triggering and monitoring PostgreSQL `pg_dump` and `pg_restore` jobs.
- **[MongoDB Database Tools](https://github.com)** — Official open-source CLI utilities (`mongodump`, `mongorestore`, `bsondump`) for logical MongoDB backups.
- **[ClickHouse Backup](https://github.com)** — Tool for easy ClickHouse backup and restore with cloud object storage (S3, GCS, Azure) and incremental snapshot support.
- **[es-dump / Elasticdump](https://github.com)** — Open-source import and export tool for moving and saving Elasticsearch and OpenSearch indices and mappings.

**Frameworks for building custom systems**: Combine **pgBackRest** or **WAL-G** with **MinIO** (self-hosted S3 object storage), **Prometheus + Grafana** for backup health alerting, and **Kubernetes Operators (CloudNativePG / Velero)** for fully automated, zero-lock-in database disaster recovery.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
