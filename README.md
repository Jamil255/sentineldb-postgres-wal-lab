# SentinelDB: PostgreSQL WAL Internals, CDC & PITR Lab


A deep-dive engineering project and lab environment designed to build practical mastery over **80%+ of PostgreSQL Write-Ahead Logging (WAL)** operations. Rather than treating PostgreSQL as a black-box CRUD store, this project forces you to work directly with WAL segment generation, Log Sequence Numbers (LSNs), physical streaming replication, logical decoding (`pgoutput`), slot retention and bloat protection, and Point-in-Time Recovery (PITR).

> **Looking for installation and execution instructions?** See [SETUP.md](SETUP.md) for Docker setup, configuration files, and step-by-step commands to run the project.

---

## Why This Project Exists (Problem & Scope)

In production PostgreSQL systems, outages and performance bottlenecks rarely come from simple `SELECT` queries—they come from **WAL misconfiguration, replication lag, unbounded WAL retention, or unverified recovery procedures**.

The scope of **SentinelDB** is to simulate a realistic high-throughput financial ledger (`accounts`, `orders`, `ledger_entries`) where every state mutation passes through WAL and drives three critical subsystems simultaneously:

1. **High Availability & Failover:** A standby replica continuously streams binary WAL records from the primary and can be promoted during a failure.

2. **Real-Time Change Data Capture (CDC):** A Node.js/TypeScript worker reads logical changes from a replication slot using the `pgoutput` protocol to publish events without polling or heavy database triggers.

3. **Disaster Recovery & PITR:** Completed 16MB WAL segments are continuously archived alongside a base backup so you can rewind the cluster to a specific timestamp or LSN before a destructive mistake.

### What Is In Scope vs. Out of Scope

* **In Scope (~80% of real-world DBA & backend WAL work):** WAL file lifecycle and LSNs, checkpoint and write-amplification tuning, `wal_compression`, `pg_waldump` inspection, streaming replication and timeline promotion, logical publications/slots/replica identities, slot bloat prevention, base backups, and PITR restores.

* **Out of Scope (~20% specialized internals):** Writing custom PostgreSQL C resource managers, multi-master logical conflict resolution internals, and low-level `pg_resetwal` corruption surgery.

---

## System Architecture

```
+---------------------------+       Physical WAL Stream (TCP)      +---------------------------+
|     PostgreSQL Primary    | ===================================> |     PostgreSQL Standby    |
|  wal_level = logical      |     Streaming Replication + TLI    |  Hot Standby / Read-Only  |
|  archive_mode = on        |                                    |  Promotable on Failover   |
+-------------+-------------+                                    +---------------------------+
              |
              |--- Logical Replication Slot (pgoutput) ----------> [ Node.js CDC Worker ] ---> Live Audit / Analytics
              |
              |--- archive_command (16MB WAL Segments) ----------> [ WAL Archive Store ]  ---> pg_basebackup + PITR

```

### Core Components & Responsibilities

* **Primary Database (`pg-primary`):** Processes concurrent writes (`INSERT`, `UPDATE`, `DELETE`) against financial tables. Emits WAL records identified by monotonically increasing 64-bit Log Sequence Numbers (`LSN`), grouped into 16MB segment files inside `pg_wal`.

* **Standby Replica (`pg-standby`):** Connects over the replication protocol (`primary_conninfo`) to stream WAL records in real time. Serves read traffic and acts as a failover target when the primary becomes unavailable.

* **CDC Worker (`cdc-worker`):** Uses PostgreSQL's logical decoding stream (`START_REPLICATION SLOT ... LOGICAL ...`) with the `pgoutput` plugin to decode committed row changes into structured application events without scanning tables.

* **WAL Archiver & Recovery Store (`wal-archive`):** Stores periodic physical base backups (`pg_basebackup`) and every closed 16MB WAL segment via `archive_command`, enabling recovery to any point in time between a base backup and the latest archived segment.

---

## Deep-Dive Project Milestones

### Phase 1: WAL Internals, Tuning & Write Amplification

**Objective:** Understand how PostgreSQL writes changes before data pages are flushed to disk, how checkpoints and Full Page Writes (FPW) affect I/O, and how to inspect WAL internals.

* **Key Concepts:**
  * **WAL & LSNs:** Every change generates a WAL record at a specific byte offset (`LSN`), stored in 16MB files (`00000001000000000000000A`).

  * **Checkpoints & Full Page Writes:** When a checkpoint starts, the first modification to a dirty 8KB page after the checkpoint writes the *entire* page to WAL (`full_page_writes = on`) to protect against torn pages during a crash.

  * **WAL Compression:** Enabling `wal_compression` (`lz4` or `zstd` in modern PostgreSQL) reduces WAL volume—especially full-page writes—at the cost of CPU cycles.

* **Hands-On Tasks:**
  * Run `pgbench` / load scripts to generate 50,000+ concurrent transactions.

  * Watch `pg_wal` segment creation, recycling, and removal as checkpoints complete.

  * Tune `max_wal_size`, `min_wal_size`, and `checkpoint_completion_target` and compare checkpoint frequency and I/O behavior.

  * Inspect raw WAL records with `pg_waldump` and track metrics via `pg_current_wal_lsn()`, `pg_walfile_name()`, and `pg_stat_wal`.

### Phase 2: Physical Streaming Replication & Failover

**Objective:** Keep a hot standby synchronized via binary WAL streaming and practice safe failover and timeline tracking.

* **Key Concepts:**
  * **Streaming Replication:** The standby's `walreceiver` pulls WAL records from the primary's `walsender` and applies them via its startup process.

  * **Timelines (`TLI`):** When a standby is promoted to primary, PostgreSQL increments the timeline ID (e.g., `00000001` $\rightarrow$ `00000002`) so WAL histories from divergent branches never collide.

* **Hands-On Tasks:**
  * Configure replication credentials, `pg_hba.conf`, and `primary_conninfo`.

  * Measure write lag, flush lag, and replay lag in bytes and time using `pg_stat_replication` and `pg_stat_wal_receiver`.

  * Simulate a primary crash (`docker kill pg-primary`), promote `pg-standby`, and verify the new timeline in WAL filenames and logs.

### Phase 3: Real-Time CDC via Logical Decoding

**Objective:** Build a streaming consumer that captures row-level mutations from WAL and handles replication slot lifecycle safely.

* **Key Concepts:**
  * **Publications & `pgoutput`:** A `PUBLICATION` defines which tables/operations (`insert`, `update`, `delete`) are exposed logically; `pgoutput` formats those changes into PostgreSQL's standard logical replication wire protocol.

  * **Replica Identity:** By default (`DEFAULT`), `UPDATE` and `DELETE` WAL entries only guarantee primary/unique key columns; setting `REPLICA IDENTITY FULL` includes all previous column values.

  * **Slot Retention & Bloat:** Unlike physical replication without slots, a **logical replication slot** forces PostgreSQL to retain WAL segments from its `restart_lsn` until a consumer acknowledges progress (`confirmed_flush_lsn`). If the consumer stops, `pg_wal` can fill the disk.

* **Hands-On Tasks:**
  * Create a publication for `orders` and `ledger_entries` and initialize a logical slot via `pg_create_logical_replication_slot`.

  * Implement the Node.js CDC worker to parse `BEGIN`, `INSERT`, `UPDATE`, `DELETE`, and `COMMIT` messages and advance the LSN cleanly.

  * **Failure Drill:** Stop the CDC worker while running heavy writes, watch retained WAL grow on `pg_replication_slots`, and configure `max_slot_wal_keep_size` to cap disk growth.

### Phase 4: Continuous Archiving & Point-in-Time Recovery (PITR)

**Objective:** Execute a full disaster recovery workflow to roll back accidental data loss to a precise moment before the incident.

* **Key Concepts:**
  * **Base Backup + WAL Replay:** A `pg_basebackup` captures a consistent starting snapshot of the data directory, while archived WAL segments provide every subsequent change.

  * **Recovery Targets:** Using `recovery.signal`, `restore_command`, and `recovery_target_time` (or `recovery_target_lsn`), PostgreSQL replays archived WAL up to the target point and stops cleanly.

* **Hands-On Tasks:**
  * Enable `archive_mode = on` and configure `archive_command` to copy completed WAL segments into the archive directory.

  * Take a base backup with `pg_basebackup` and record a timestamp/LSN baseline.

  * Run a destructive mistake (such as an unconditioned `DELETE FROM ledger_entries;`), then restore the base backup and replay WAL to just before the delete.

### Phase 5: Advanced WAL Edge Cases

**Objective:** Test boundary behaviors in PostgreSQL durability and transaction horizons.

* **Hands-On Tasks:**
  * **Unlogged Tables:** Create an `UNLOGGED` staging/session table, benchmark write throughput against logged tables, crash the database, and confirm the table is automatically truncated on recovery because its changes are not WAL-logged.

  * **Long-Running Idle Transactions:** Start a transaction (`BEGIN;`), perform a small read/write, and leave the session idle during heavy updates elsewhere. Observe how the oldest active snapshot (`xmin`) affects cleanup and how long-lived transactions interact with WAL and `VACUUM`.

---

## WAL Command & Diagnostic Cheat Sheet

| Purpose | SQL Query / CLI Command |
| :--- | :--- |
| **Current WAL LSN** | `SELECT pg_current_wal_lsn();` |
| **Active WAL segment filename** | `SELECT pg_walfile_name(pg_current_wal_lsn());` |
| **Cluster WAL statistics** | `SELECT * FROM pg_stat_wal;` |
| **Replica byte lag (on primary)** | `SELECT client_addr, state, pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes FROM pg_stat_replication;` |
| **Slot status & retained WAL** | `SELECT slot_name, slot_type, active, restart_lsn, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained_wal FROM pg_replication_slots;` |
| **Force a checkpoint** | `CHECKPOINT;` |
| **Rotate to next WAL file** | `SELECT pg_switch_wal();` |
| **Inspect binary WAL records** | `pg_waldump -p /var/lib/postgresql/data/pg_wal <WAL_FILENAME>` |

---

## Repository Structure

```text
sentineldb-postgres-wal-lab/
├── README.md                   # Project vision, architecture, milestones, and WAL reference
├── SETUP.md                    # Setup guide, configuration templates, and run commands
├── docker-compose.yml          # Primary, standby, and WAL archive services
├── postgres/
│   ├── primary/
│   │   ├── postgresql.conf     # WAL, replication, and archiving settings
│   │   └── pg_hba.conf         # Client and replication auth rules
│   └── init.sql                # Ledger schema, replica identity, and publications
├── cdc-worker/
│   ├── package.json
│   └── src/
│       └── index.ts            # Logical replication consumer (pgoutput)
└── scripts/
    ├── load-test.sh            # Workload & pgbench runner
    └── simulate-pitr.sh        # Backup, failure, and PITR drill helper
```
