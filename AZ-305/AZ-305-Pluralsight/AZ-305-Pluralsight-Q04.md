[Exam: Designing Microsoft Azure Infrastructure Solutions (AZ-305)](https://app.pluralsight.com/assessment-pe/designing-microsoft-azure-infrastructure-solutions-az-305/exam)

Each attempt is randomly generated. Retake the exam to gain confidence.
You have 14 days to complete each attempt before it expires.

---

# Q04

A financial services company plans to migrate its on-premises Microsoft SQL Server database 
to an Azure SQL Managed Instance. The database supports a critical, 24/7 application, and 
the migration must be performed with minimal downtime. The on-premises database is several 
terabytes in size. 

What migration strategy should you recommend?

Select one answer option below.

### OPTION 01
A bulk data export and import using Bulk Copy Program (BCP) utility

### OPTION 02
An offline migration using Azure Database Migration Service (DMS)

### OPTION 03
A backup and restore migration

### OPTION 04
An online migration using Azure Database Migration Service (DMS)

---

## Answer

**OPTION 04: An online migration using Azure Database Migration Service (DMS)**

### Why the selected answer is correct

An online migration is the best match for a critical database that must remain available 
with minimal downtime. Azure Database Migration Service can migrate SQL Server to Azure SQL Managed Instance 
while keeping the source and target databases synchronized during the migration.

The initial migration can proceed with the application still running. The workload is switched to 
Azure SQL Managed Instance only after the data is migrated and a final synchronization/cutover is performed. 
This approach makes the cutover the shortest part of the migration and avoids taking the several-terabyte 
database offline for the entire transfer.

Microsoft describes DMS online migrations to Azure SQL Managed Instance as migrations with minimal downtime. 
DMS supports assessment and migration activity for this target and is therefore more suitable than a manual 
data-only or backup-restore method for this scenario.

### Why each unselected answer is incorrect

- **OPTION 01 - A bulk data export and import using Bulk Copy Program (BCP):** 
BCP is designed to bulk copy data between SQL Server and data files or other data stores. 
It does not provide a complete database migration for all schemas, database objects, data types, and security objects 
by itself. It can also require considerable application changes and downtime while data is exported, imported, 
and reconciled. BCP may be useful as a data-loading tool, but it is not the recommended strategy for 
this online migration of a critical SQL Server database.

- **OPTION 02 - An offline migration using Azure Database Migration Service (DMS):** 
DMS itself is a valid migration tool, but the offline mode is not the best fit for minimal-downtime requirements. 
In an offline migration, the application is taken offline during migration because the source database is not being continuously synchronized and cut over with an online migration. It can be appropriate for applications that permit a planned outage, but that conflicts with the requirement for minimal downtime.

- **OPTION 03 - A backup and restore migration:** 
Restoring a native SQL Server backup to Azure SQL Managed Instance is a supported migration method, but 
it is generally a point-in-time, offline migration approach. It requires uploading and restoring potentially 
several terabytes of backup data and then redirecting the application. The database may need to remain unavailable 
during backup, upload, restore, validation, and cutover, so it is not as suitable as an online DMS migration for 
a 24/7 critical database.

### References

1. [What is Azure Database Migration Service?](https://learn.microsoft.com/azure/dms/dms-overview) - Microsoft describes DMS as a service for seamless migrations with minimal downtime for online migrations and identifies Azure SQL Managed Instance online migration support.

2. [Tutorial: Migrate SQL Server to Azure SQL Managed Instance online using Azure DMS](https://learn.microsoft.com/azure/dms/tutorial-sql-server-managed-instance-online) - Provides the online migration process for SQL Server to Azure SQL Managed Instance.

3. [Migration overview: From SQL Server](https://learn.microsoft.com/data-migration/sql-server/overview) - Explains the available migration methods and that method selection depends on the target platform and acceptable application downtime.

4. [Migration guide: SQL Server to Azure SQL Managed Instance](https://learn.microsoft.com/azure/azure-sql/migration-guides/managed-instance/sql-server-to-managed-instance-guide) - Compares Azure SQL migration options and explains that migration method selection depends on the target and acceptable downtime.

5. [Quickstart: Restore a database to Azure SQL Managed Instance with SSMS](https://learn.microsoft.com/azure/azure-sql/managed-instance/restore-sample-database-quickstart) - Shows a native SQL Server backup restore to Azure SQL Managed Instance and describes restore as an asynchronous operation whose duration depends on the backup size.

6. [bcp utility](https://learn.microsoft.com/sql/tools/bcp-utility) - Describes the BCP utility as a command-line tool for importing and exporting data between SQL Server and a data file.

---

# Azure Database Migration Guidance

[Migrate SQL Server workloads to Azure SQL Database and Azure SQL Managed Instance | DP-300 | Video 5 Microsoft Learn](https://www.youtube.com/watch?v=z6KXV9HEa-o)  

[Azure Database Migration Guides Step-by-step guidance for modernizing your data assets](https://learn.microsoft.com/en-us/data-migration/)  

| Migration option | Mode | Notes |
| --- | --- | --- |
| Azure Database Migration Service | Offline | Recommended |
| Azure Migrate | Offline | |
| Transactional replication | Online | |
| Import Export Wizard/BACPAC | Offline | |
| Bulk copy (bcp utility) | Offline | |
| Azure Data Factory | Offline | |

## Detailed Breakdown of Migration Options

The image lists six **Azure SQL Database** migration options (as shown in the screenshot, 
noting that while Azure Database Migration Service supports online migrations in some scenarios, 
the slide labels it as **Offline** and **recommended** for that specific flow).

1. **Azure Database Migration Service (DMS) — Offline (Recommended in slide)**

* **How it works:** 
A managed Azure service that guides, automates, and orchestrates schema and data migrations 
using a Self-Hosted Integration Runtime when on-premises schema/data access is needed.

* **Strengths:** 
Repeatable, tracked migrations with less manual scripting than raw utilities; 
fits well into automated CLI/PowerShell/portal runbooks.

* **Trade-offs:** Requires provisioning/registering Azure migration resources and network/runtime connectivity; offline mode requires a cutover window where writes are paused.

---

2. **Azure Migrate — Offline**

* **How it works:** 
A centralized discovery, assessment, and migration hub in Azure used to 
inventory workloads, evaluate readiness/sizing, and execute migrations.

* **Strengths:** 
Strongest when you are planning across multiple servers/databases or 
broader infrastructure rather than a one-off database copy.

* **Trade-offs:** 
Heavier governance/setup overhead for a single small database; 
offline execution still entails downtime during cutover.

---

3. **Transactional replication — Online**

* **How it works:** 
Initializes the target with a snapshot and continuously replicates 
committed changes from the source database so the Azure SQL target 
stays in sync while writes continue. 
Once caught up, applications repoint connection strings.

* **Strengths:** Minimizes downtime for active OLTP systems.

* **Trade-offs:** 
Higher operational complexity (distributor placement, snapshot locking, 
push-subscription constraints, and replication lag monitoring).

---

4. **Import Export Wizard / BACPAC — Offline**

* **How it works:** 
Exports a database's schema and data into a single `.bacpac` snapshot file 
(via `SSMS/SqlPackage/portal`) and imports it into Azure SQL Database.

* **Strengths:** 
Simple, portable artifact—great for dev/test seeding, archiving, or moving smaller databases 
without standing up replication.

* **Trade-offs:** 
Point-in-time snapshot with no built-in incremental catch-up; 
transactionally consistent exports can be slow, resource-heavy, or 
brittle on very large databases (often requiring `SqlPackage` tuning above ~150–200 GB).

---

5. **Bulk copy (`bcp` utility) — Offline**

* **How it works:** 
A command-line utility that exports/imports raw table data in batches 
typically alongside separately scripted/deployed DDL schema.

* **Strengths:** 
High-throughput, scriptable, and granular — ideal when you only want specific tables, partitions, or filtered subsets.

* **Trade-offs:** 
Doesn't manage full database-level orchestration, dependencies, or 
CDC catch-up out of the box; requires careful handling of constraints, 
indexes, and parallelism.

---

6. **Azure Data Factory (ADF) — Offline**

* **How it works:** 
Cloud data integration pipelines (Copy activity / mapping flows, often with 
a Self-Hosted Integration Runtime for on-prem sources) that move and optionally 
transform data into Azure SQL.

* **Strengths:** 
Best when migration overlaps with `ETL/ELT transformations`, cross-source consolidation, or 
selective column/row shaping.

* **Trade-offs:** 
Pipeline authoring, IR sizing, and orchestration cost more to set up than a straightforward 
database lift-and-shift.

---

## Comparison & When to Use Each

* **Downtime tolerance:** 
Choose **Transactional replication** when an outage window is unacceptable; 
choose one of the **Offline** options when a maintenance window is fine.

* **Scope & automation:** 
**Azure Migrate** shines for fleet discovery and multi-database planning; 
**DMS** is the default guided migrator for database cutovers.

* **Portability vs. throughput:** 

- **BACPAC** optimizes for a single self-contained snapshot; 
- **`bcp`** optimizes for raw table-level speed; 
- **ADF** optimizes for transformation and heterogeneous ingestion.

* **Operational note (2026):** 
Keep post-migration steps in your runbook—recreating/rebuilding logins, SQL Server Agent jobs 
(e.g., elastic jobs), statistics updates, and validation queries—and note that legacy tools 
like Data Migration Assistant and Azure Data Studio have been retired in favor of SSMS, 
Azure portal, CLI/PowerShell, and VS Code SQL extensions.

---

### Examples

* **DMS (Offline):** 
Migrating a 300 GB production database over a scheduled weekend maintenance window where you want progress tracking and repeatable cutover steps.

* **Azure Migrate (Offline):** Inventorying dozens of on-prem SQL instances to right-size vCore/DTU targets before scheduling phased waves.
* **Transactional replication (Online):** Moving a 24/7 order-processing database where dropping writes for hours isn't viable.


* **Import Export Wizard / BACPAC (Offline):** Cloning a 25 GB staging database into Azure for QA or creating a portable schema+data snapshot.


* **Bulk copy (`bcp`):** Backfilling only the last 5 years of telemetry rows into a pre-created Azure SQL table using parallel scripts.


* **Azure Data Factory (Offline):** Consolidating data from on-prem ERP tables, CSV drops, and legacy SQL extracts—masking PII in flight—into a single Azure SQL reporting database.

---

## Summary Table (Markdown Code for Your Repo)

| Option | Mode (per slide) | Best For | Key Advantage | Main Trade-off | Example Scenario |
| --- | --- | --- | --- | --- | --- |
| Azure Database Migration Service | Offline (recommended) | Guided, repeatable DB migrations | Managed orchestration & tracking | Requires cutover window & setup | Weekend migration of a production DB with tracked cutover |
| Azure Migrate | Offline | Discovery, assessment & wave planning | Fleet-level readiness & sizing | Overhead for single small DBs | Auditing multiple SQL instances before Azure sizing |
| Transactional replication | Online | Near-zero-downtime cutovers | Continuous sync while DB stays live | Replication/snapshot operational complexity | 24/7 transactional DB that cannot pause writes |
| Import Export Wizard/BACPAC | Offline | Small DBs, dev/test copies, portability | Single self-contained snapshot file | No incremental sync; slower at large scale | Seeding a QA/sandbox DB from a point-in-time export |
| Bulk copy (bcp utility) | Offline | Selective, high-speed table loads | Fast CLI batching & script control | Manual DDL, constraints & orchestration | Loading filtered historical tables into pre-built schema |
| Azure Data Factory | Offline | ETL/ELT & multi-source ingestion | Built-in transformation & pipelines | Pipeline/IR authoring & runtime overhead | Shaping/masking data from multiple sources into SQL |
```[cite: 1]

```
---