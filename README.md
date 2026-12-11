<p align="center">
  <img src="images/banner.svg" alt="Azure SQL Database Migration & Disaster Recovery" width="100%">
</p>

# Azure SQL Database Migration & Disaster Recovery

![Microsoft Azure](https://img.shields.io/badge/Microsoft-Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Azure SQL Database](https://img.shields.io/badge/Azure-SQL%20Database-0078D4?style=flat-square)
![Database Migration Service](https://img.shields.io/badge/Database%20Migration-Service-7FBA00?style=flat-square)
![Steps](https://img.shields.io/badge/steps-16-50E6FF?style=flat-square)
![Screenshots](https://img.shields.io/badge/screenshots-13-50E6FF?style=flat-square)

Two SQL Server databases moved off a Windows VM into **Azure SQL Database** with **Database Migration Service** in offline mode, validated row by row against the source, then put through a real cross-region **disaster-recovery cycle**: Active Geo-Replication to a secondary in a second region, a planned failover, a write made while the secondary was primary, and a failback.

Every step below was executed in the portal and captured. Nothing here is a plan.

**Read it as a document:** open [`docs/index.html`](docs/index.html). One self-contained file, dark, with the architecture animated in code. No build, no dependencies. It also works as a GitHub Pages site (see below).

---

## Architecture

```
Australia East                            Sweden Central            Australia East
┌──────────────────────────┐             ┌───────────────────────┐   ┌────────────────────────┐
│ SQL Server 2025 on a VM  │   offline   │ Azure SQL Database    │   │ Azure SQL Database     │
│ LabSales · LabOps        │ ──────────► │ Primary               │──►│ Secondary (readable)   │
│ VM-MARWAN-SQL01          │     DMS     │ geo-replication lag 0 │   │ sql-marwan-dr-mh01     │
└──────────────────────────┘             └───────────────────────┘   └────────────────────────┘
                                                    ◄── planned failover 14:48:01 UTC / failback 14:57:28 UTC ──►
```

The animated version of this diagram is in the document, not a screenshot of one.

## What this project proves

- **A real migration, not a plan.** `LabSales` and `LabOps` were migrated from SQL Server 2025 on a VM to Azure SQL Database with DMS in offline mode, and the target was validated against the source baseline: **3 · 4 · 1** and **2** rows, foreign key present, `DBCC CHECKCONSTRAINTS` clean.
- **Replication measured, not assumed.** The `LabSales` geo-replica reached `Readable` in Australia East and `sys.dm_geo_replication_link_status` reported `replication_lag_sec = 0` at **14:44:39 UTC**.
- **A full failover cycle.** Planned failover at **14:48:01 UTC**, a write made while Australia East was primary at **14:54:17 UTC**, planned failback at **14:57:28 UTC**, and a write on the primary again at **15:00:24 UTC**.
- **Honest about what is unfinished.** The Failover Group was designed and explained, never created. RPO/RTO were not measured. Both are left out of this repository on purpose rather than dressed up.

## Phases

| Phase | What it covers | Status |
| --- | --- | --- |
| A · Source | Resource group, Windows VM, SQL Server 2025, the two databases, the migration login | ✅ Complete |
| B · Migration | Primary Azure SQL server, firewall rule, DMS with a self-hosted runtime, offline migration, validation | ✅ Complete |
| C · Disaster recovery | DR server in Australia East, geo-replica, measured lag, planned failover, write on the secondary, failback | ✅ Complete |
| D · Failover Group | Designed and explained only | ⛔ Not built |
| E · RPO/RTO | Not measured | ⛔ Not included |

## The 16 steps

<details>
<summary><b>01 · Create the resource group</b> — <code>marwan-DR</code></summary>

Portal → Resource groups → Create. Everything below lives inside it, so the whole build can be deleted in one move.
</details>

<details>
<summary><b>02 · Build the source: a Windows VM with SQL Server 2025</b></summary>

Portal → Virtual machines → Create `VM-marwan-SQL01`, Windows Server 2022, then RDP in and install SQL Server 2025 Developer with SSMS. Instance online, SSMS connected to `localhost`.
</details>

<details>
<summary><b>03 · Create the two source databases and load the sample rows</b></summary>

SSMS → run the setup script. `LabSales`: 3 Customers, 4 Orders, 1 DrProbe. `LabOps`: 2 DrProbe.
</details>

<details>
<summary><b>04 · Create the migration login</b></summary>

A SQL login used only by DMS, with the permissions the migration needs on both databases.
</details>

<details>
<summary><b>05 · Create the primary Azure SQL server</b></summary>

`sql-cloudmart-primary-mh01` in Sweden Central, Standard S0. The two databases land here.
</details>

<details>
<summary><b>06 · Open the firewall to the source VM</b></summary>

Firewall rule `Allow-CloudMart-Client` so DMS can reach the target from the VM's public IP.
</details>

<details>
<summary><b>07 · Create DMS and its self-hosted integration runtime</b></summary>

Azure Database Migration Service plus a self-hosted IR on the VM. The IR must be registered and online before a migration can run.
</details>

<details>
<summary><b>08 · Run the offline migration</b></summary>

DMS project, source and target connections, both databases selected, offline mode. Started and monitored in the portal.
</details>

<details>
<summary><b>09 · Confirm the migration completed</b></summary>

Status **Succeeded** at **14:03 UTC** for both databases.
</details>

<details>
<summary><b>10 · Validate the target against the source</b></summary>

The same counts on Azure SQL Database as on the VM, foreign key and constraints clean.
</details>

<details>
<summary><b>11 · Create the DR logical server in a second region</b></summary>

`sql-marwan-dr-mh01` in Australia East, same tier and size, with its own firewall rule.
</details>

<details>
<summary><b>12 · Create the Active Geo-Replication secondary</b></summary>

`LabSales` → Data management → Replicas → Create replica, targeting the Australia East server. Waited for seeding to finish.
</details>

<details>
<summary><b>13 · Measure the replication lag</b></summary>

`sys.dm_geo_replication_link_status` on the primary: `replication_lag_sec = 0` at **14:44:39 UTC**, state `CATCH_UP`.
</details>

<details>
<summary><b>14 · Perform a planned failover</b></summary>

Planned failover of `LabSales` to Australia East at **14:48:01 UTC**. The secondary became primary and writable.
</details>

<details>
<summary><b>15 · Write while the secondary is primary</b></summary>

An insert run against `sql-marwan-dr-mh01` at **14:54:17 UTC**, read back to confirm it landed.
</details>

<details>
<summary><b>16 · Fail back and verify the write survives</b></summary>

Planned failback at **14:57:28 UTC**, then an insert on the primary at **15:00:24 UTC**. Both rows present afterwards.
</details>

## Evidence

| Claim | Number | When (UTC) |
| --- | --- | --- |
| Source row counts | 3 · 4 · 1 and 2 | before migration |
| Migration finished | Succeeded | 14:03 |
| Target validated against source | identical counts, FK and constraints clean | after migration |
| Replication lag | `replication_lag_sec = 0` | 14:44:39 |
| Planned failover | secondary became primary | 14:48:01 |
| Write on the secondary | insert read back | 14:54:17 |
| Planned failback | primary restored | 14:57:28 |
| Write on the primary | insert read back | 15:00:24 |

## Screenshots

| | |
| --- | --- |
| ![Source row counts](images/11-source-row-counts-on-localhost-labsales.jpg) <br> **Source counts on the VM** | ![DMS in progress](images/42-dms-marwan-lab-at-13-56.jpg) <br> **DMS running** |
| ![DMS completed](images/45-dms-marwan-lab-after-completion.jpg) <br> **Migration succeeded** | ![Target counts](images/43-the-same-labsales-counts-after-the-migration-now-read.jpg) <br> **Same counts on Azure SQL** |
| ![LabOps on Azure SQL](images/44-labops-drprobe-on-azure-sql-database.jpg) <br> **LabOps landed** | ![DR server](images/46-overview-of-the-dr-logical-server-sql-marwan-dr-mh01.jpg) <br> **DR server, Australia East** |
| ![Replicas view](images/50-labsales-replicas-view.jpg) <br> **Geo-replica in the portal** | ![Lag query](images/52-sys-dm-geo-replication-link-status-on-sql-cloudmart.jpg) <br> **Measured lag** |
| ![After failover](images/53-labsales-replicas-page-after-the-planned-failover.jpg) <br> **After the planned failover** | ![Write on secondary](images/54-the-after-failover-insert-run-against-sql-marwan-dr-mh01.jpg) <br> **Write in Australia East** |
| ![After failback](images/58-the-after-failback-insert-on-the-primary-sql-cloudmart.jpg) <br> **After the failback** | ![Final write](images/57-select-from-dbo-drprobe-order-by-probeid-on-the-sweden.jpg) <br> **Final write on the primary** |

SQL Server 2025 setup inside the VM: [06-sql-server-2025-setup-complete.jpg](images/06-sql-server-2025-setup-complete.jpg)

## Prerequisites

- An Azure subscription with permission to create resource groups, VMs, Azure SQL servers and Database Migration Service.
- A Windows Server 2022 VM with SQL Server 2025 and SSMS (or any SQL Server you can reach from a self-hosted integration runtime).
- DMS must be created **in the same region as the target server**, otherwise the target server list comes back empty.
- The DR server needs the same tier and size as the primary; matching compute keeps the replication lag low.

## Publish it as a site (GitHub Pages)

1. Push the repository.
2. Settings → Pages → Source: **Deploy from a branch** → Branch: `main`, folder `/docs`.
3. The document is live at `https://<user>.github.io/azure-sql-migration-disaster-recovery/`.

## What this repository does not claim

- The Failover Group was designed and explained, never created.
- RPO and RTO were not measured.
- No cost figures are included.

Repository contents: `README.md`, `docs/index.html`, `images/` (13 screenshots at full quality).
