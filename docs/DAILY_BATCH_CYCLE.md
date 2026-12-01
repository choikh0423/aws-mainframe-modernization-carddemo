# CardDemo Daily Batch Cycle — Operations Runbook

## 1. Document Control

| Field            | Value |
|:-----------------|:------|
| Application      | CardDemo (AWS Mainframe Modernization sample credit card system) |
| Component        | Daily (end-of-day) batch cycle |
| Platform         | z/OS — JES2 batch, CICS region `CICSAWSA`, VSAM |
| Scheduler        | CA-7 (export: [`app/scheduler/CardDemo.ca7`](../app/scheduler/CardDemo.ca7)); manual/demo driver: [`scripts/run_full_batch.sh`](../scripts/run_full_batch.sh) |
| JCL location     | [`app/jcl/`](../app/jcl/) (optional modules: [`app/app-transaction-type-db2/jcl/`](../app/app-transaction-type-db2/jcl/), [`app/app-authorization-ims-db2-mq/jcl/`](../app/app-authorization-ims-db2-mq/jcl/)) |
| Load library     | `AWS.M2.CARDDEMO.LOADLIB` |
| Related docs     | [README — Running Batch Jobs](../README.md#running-batch-jobs), [README — Batch Components](../README.md#batch-components) |

## 2. Purpose

The daily batch cycle performs CardDemo's end-of-day processing. It:

1. **Quiesces CICS files** — closes the VSAM files held by CICS region `CICSAWSA` so batch has exclusive access.
2. **Refreshes VSAM masters** — deletes, redefines and reloads the account, card, cross-reference, customer, disclosure group, category balance, transaction type and user security files from their flat-file (`.PS`) sources, and backs up and empties the transaction master.
3. **Posts transactions** — validates and posts the daily transaction file to the transaction master, updating account and category balances (`CBTRN02C`).
4. **Calculates interest** — computes interest and fees from category balances and disclosure group rates and writes system-generated transactions (`CBACT04C`).
5. **Produces statements** — builds customer statements in text and HTML (`CBSTM03A`) and converts the text statement to PDF (`TXT2PDF1`).
6. **Rebuilds indexes** — merges backed-up and system transactions back into the transaction master and rebuilds its alternate index.
7. **Reopens files** — reopens the VSAM files in CICS so online processing can resume.

## 3. Batch Flow

```mermaid
flowchart TD
    CLOSEFIL["CLOSEFIL<br/>Close CICS files (SDSF / CEMT)"]

    subgraph REFRESH["Data refresh (IDCAMS delete / define / REPRO)"]
        ACCTFILE["ACCTFILE<br/>Account master"]
        CARDFILE["CARDFILE<br/>Card master + AIX"]
        XREFFILE["XREFFILE<br/>Card xref + AIX"]
        CUSTFILE["CUSTFILE<br/>Customer master"]
        TRANBKP1["TRANBKP<br/>Back up + redefine transaction master"]
        DISCGRP["DISCGRP<br/>Disclosure groups"]
        TCATBALF["TCATBALF<br/>Category balances"]
        TRANTYPE["TRANTYPE<br/>Transaction types"]
        DUSRSECJ["DUSRSECJ<br/>User security"]
    end

    POSTTRAN["POSTTRAN<br/>CBTRN02C — post daily transactions"]
    INTCALC["INTCALC<br/>CBACT04C — interest calculation"]
    TRANBKP2["TRANBKP<br/>Back up transaction master"]
    COMBTRAN["COMBTRAN<br/>SORT — combine backup + system transactions"]
    TRANIDX["TRANIDX<br/>IDCAMS — define/build transaction AIX"]
    CREASTMT["CREASTMT<br/>CBSTM03A — produce statements"]
    TXT2PDF1["TXT2PDF1<br/>Statement text to PDF"]
    OPENFIL["OPENFIL<br/>Reopen CICS files (SDSF / CEMT)"]

    CLOSEFIL --> REFRESH
    REFRESH --> POSTTRAN
    POSTTRAN --> INTCALC
    INTCALC --> TRANBKP2
    TRANBKP2 --> COMBTRAN
    COMBTRAN --> TRANIDX
    TRANIDX --> CREASTMT
    CREASTMT --> TXT2PDF1
    TXT2PDF1 --> OPENFIL
```

> **Note:** `scripts/run_full_batch.sh` does not submit `CREASTMT` or `TXT2PDF1`; it goes from `TRANIDX` straight to `OPENFIL`. In CA-7 the statement jobs run in their own `CLOSEFIL → CREASTMT → TXT2PDF1 → WAITSTEP → OPENFIL` chain (see [§6](#6-dependencies-and-scheduling)). The diagram shows the logical end-of-day order.

## 4. Job Details by Phase

Descriptions follow the README job table. The Program/Utility column comes from the `EXEC PGM=` statements in the JCL. Where the JCL and the README disagree, the JCL is shown and the difference is noted.

### 4.1 Phase 1 — File Quiesce

| Job      | Program / Utility | Description |
|:---------|:------------------|:------------|
| CLOSEFIL | SDSF (`CEMT SET FIL(...) CLO` on `CICSAWSA`) | Close VSAM files in CICS: `TRANSACT`, `CCXREF`, `ACCTDAT`, `CXACAIX`, `USRSEC`. The README lists `IEFBR14`; the JCL runs `PGM=SDSF`. |

### 4.2 Phase 2 — Data Refresh

| Job      | Program / Utility | Description |
|:---------|:------------------|:------------|
| ACCTFILE | IDCAMS | Refresh Account Master: delete/define `ACCTDATA.VSAM.KSDS` and REPRO from `ACCTDATA.PS`. |
| CARDFILE | SDSF, IDCAMS | Refresh Card Master: closes `CARDDAT`/`CARDAIX` itself, reloads `CARDDATA.VSAM.KSDS` from `CARDDATA.PS`, defines and builds the AIX and PATH, then reopens the files. |
| XREFFILE | IDCAMS | Account, card and customer cross-reference: reloads `CARDXREF.VSAM.KSDS` from `CARDXREF.PS` and defines/builds its AIX and PATH. |
| CUSTFILE | SDSF, IDCAMS | Refresh Customer Master: closes `CUSTDAT` itself, reloads `CUSTDATA.VSAM.KSDS` from `CUSTDATA.PS`, then reopens it. |
| TRANBKP  | IDCAMS (via `REPROC` proc) | Refresh Transaction Master: REPRO `TRANSACT.VSAM.KSDS` to GDG `TRANSACT.BKUP(+1)`, delete the KSDS and its AIX, then define an empty KSDS. |
| DISCGRP  | IDCAMS | Load Disclosure Group file: `DISCGRP.VSAM.KSDS` from `DISCGRP.PS`. |
| TCATBALF | IDCAMS | Refresh Transaction Category Balance: `TCATBALF.VSAM.KSDS` from `TCATBALF.PS`. |
| TRANTYPE | IDCAMS | Load Transaction Type file: `TRANTYPE.VSAM.KSDS` from `TRANTYPE.PS`. |
| DUSRSECJ | IEFBR14, IEBGENER, IDCAMS | Initial load of the User Security file: builds `USRSEC.PS` from in-stream data, then defines and loads `USRSEC.VSAM.KSDS`. |

### 4.3 Phase 3 — Core Processing

| Job      | Program / Utility | Description |
|:---------|:------------------|:------------|
| POSTTRAN | CBTRN02C | Transaction processing job: posts `DALYTRAN.PS` to `TRANSACT.VSAM.KSDS`, updates `ACCTDATA` and `TCATBALF`, and writes rejects to GDG `DALYREJS(+1)`. |
| INTCALC  | CBACT04C (`PARM='2022071800'`) | Run interest calculations from `TCATBALF`, `ACCTDATA`, `DISCGRP` and `CARDXREF` (and its AIX path). Writes system transactions to GDG `SYSTRAN(+1)`. |
| TRANBKP  | IDCAMS (via `REPROC` proc) | Back up the transaction database to `TRANSACT.BKUP(+1)`, then delete and redefine an empty `TRANSACT.VSAM.KSDS`. |
| COMBTRAN | SORT, IDCAMS | Combine transaction files: sorts `TRANSACT.BKUP(0)` + `SYSTRAN(0)` by `TRAN-ID` into `TRANSACT.COMBINED(+1)`, then REPROs that into `TRANSACT.VSAM.KSDS`. |
| TRANIDX  | IDCAMS | Define the AIX for the transaction file: `TRANSACT.VSAM.AIX`, PATH `TRANSACT.VSAM.AIX.PATH`, and BLDINDEX. |
| CREASTMT | IDCAMS, SORT, IEFBR14, CBSTM03A | Produce transaction statements: sorts transactions into `TRXFL.SEQ` / `TRXFL.VSAM.KSDS`, then `CBSTM03A` writes `STATEMNT.PS` (text) and `STATEMNT.HTML`. |
| TXT2PDF1 | IKJEFT1B (REXX `TXT2PDF`) | Converts `STATEMNT.PS` to `AWS.M2.CARDDEMO.STATEMNT.PS.PDF`. Not in the README job table. |

### 4.4 Phase 4 — Reopen

| Job      | Program / Utility | Description |
|:---------|:------------------|:------------|
| OPENFIL  | SDSF (`CEMT SET FIL(...) OPE` on `CICSAWSA`) | Open files in CICS: `TRANSACT`, `CCXREF`, `ACCTDAT`, `CXACAIX`, `USRSEC`. The README lists `IEFBR14`; the JCL runs `PGM=SDSF`. |
| WAITSTEP | COBSWAIT | Wait job for a given time (PARM in centiseconds). CA-7 runs it before `OPENFIL`. |

## 5. Execution Order (`scripts/run_full_batch.sh`)

The script FTPs each JCL member to JES (`quote site filetype=JES`) through a tunnel on `localhost:2121`. It does not check job completion; the only pacing is the `sleep` between submissions.

| Script # | Job      | Wait after submit | Phase |
|:---------|:---------|:------------------|:------|
| 1        | CLOSEFIL | 5 s               | File quiesce |
| 2        | ACCTFILE | —                 | Data refresh |
| 3        | CARDFILE | —                 | Data refresh |
| 4        | XREFFILE | —                 | Data refresh |
| 5        | CUSTFILE | —                 | Data refresh |
| 6        | TRANBKP  | —                 | Data refresh |
| 7        | DISCGRP  | —                 | Data refresh |
| 8        | TCATBALF | —                 | Data refresh |
| 9        | TRANTYPE | —                 | Data refresh |
| 11       | DUSRSECJ | 5 s ("Data Refresh Complete") | Data refresh |
| 12       | POSTTRAN | 10 s              | Core processing |
| 13       | INTCALC  | 5 s               | Core processing |
| 14       | TRANBKP  | —                 | Core processing |
| 15       | COMBTRAN | 5 s               | Core processing |
| 15       | TRANIDX  | 5 s               | Core processing |
| 16       | OPENFIL  | —                 | Reopen |

> **Numbering quirk (cosmetic):** the script's echo labels skip **Job 10** and use **Job 15** twice (COMBTRAN and TRANIDX). Execution order is not affected; 16 jobs are submitted.
>
> **Not submitted by the script:** `CREASTMT` and `TXT2PDF1`. Submit them manually after `TRANIDX` and before `OPENFIL`, or rely on the CA-7 chain.

## 6. Dependencies and Scheduling

The CA-7 export (`app/scheduler/CardDemo.ca7`) defines job-completion triggers (`TRIGGERED JOBS`). All jobs use `JCLLIB=&CARDDEMOPRODJCL` and system `CARDDEMO`. Each chain below ends with `OPENFIL`.

| SCHID | Trigger chain (job → triggered job) |
|:------|:-----------------------------------|
| 030   | `CLOSEFIL` → `CBPAUP0J` → `POSTTRAN` → `WAITSTEP` → `OPENFIL` |
| 030   | `CLOSEFIL` → `TRANTYPE` → `WAITSTEP` → `CLOSEFIL1` (SCHID 031) and `CLOSEFIL2` (SCHID 032) |
| 031   | `CLOSEFIL1` → `TRANCATG` → `WAITSTEP` → `CLOSEFIL` (SCHID 030) |
| 032   | `CLOSEFIL2` → `TCATBALF` → `WAITSTEP` → `CLOSEFIL` (SCHID 030) |
| 030   | `CLOSEFIL` → `READACCT` → `READCARD` → `READCUST` → `READXREF` → `WAITSTEP` → `OPENFIL` |
| 030   | `CLOSEFIL` → `CREASTMT` → `TXT2PDF1` → `WAITSTEP` → `OPENFIL` |
| 031   | `CLOSEFIL` → `PRTCATBL` → `WAITSTEP` → `OPENFIL` |

Key points:

- **CLOSEFIL triggers CBPAUP0J and TRANTYPE.** CBPAUP0J (purge expired authorizations) comes before POSTTRAN in the posting chain.
- **CREASTMT triggers TXT2PDF1.** PDF conversion runs only after the statements are created.
- **The chains end with OPENFIL**, each through a `WAITSTEP` delay.
- `CLOSEFIL1` and `CLOSEFIL2` are CA-7 job names that run JCL member `CLOSEFIL`.
- The CA-7 export does not include `ACCTFILE`, `CARDFILE`, `XREFFILE`, `CUSTFILE`, `TRANBKP`, `DISCGRP`, `DUSRSECJ`, `INTCALC`, `COMBTRAN` or `TRANIDX`. Their order comes from `run_full_batch.sh` and the README.

Data dependencies that the order must respect:

| Job      | Depends on | Reason |
|:---------|:-----------|:-------|
| POSTTRAN | ACCTFILE, XREFFILE, TCATBALF, TRANBKP (refresh) | Reads `CARDXREF`, updates `ACCTDATA`/`TCATBALF`, writes to the redefined `TRANSACT` KSDS. |
| INTCALC  | POSTTRAN, DISCGRP | Uses posted category balances and disclosure group rates. |
| TRANBKP  | INTCALC    | Backs up the posted transaction master before it is rebuilt. |
| COMBTRAN | TRANBKP, INTCALC | Reads `TRANSACT.BKUP(0)` and `SYSTRAN(0)`. |
| TRANIDX  | COMBTRAN   | TRANBKP deletes the AIX; it must be rebuilt over the reloaded KSDS. |
| CREASTMT | TRANIDX, CUSTFILE, ACCTFILE, XREFFILE | Reads the final transaction master and the customer, account and xref masters. |
| TXT2PDF1 | CREASTMT   | Converts `STATEMNT.PS`. |
| OPENFIL  | All of the above | CICS must not reopen files while batch still updates them. |

## 7. Key Datasets

All datasets use the high-level qualifier `AWS.M2.CARDDEMO` unless noted.

| Dataset | Type | Written by | Read by |
|:--------|:-----|:-----------|:--------|
| `AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS` | VSAM KSDS (CICS `ACCTDAT`) | ACCTFILE, POSTTRAN | INTCALC, CREASTMT |
| `AWS.M2.CARDDEMO.CARDDATA.VSAM.KSDS` (+ `.AIX`, `.AIX.PATH`) | VSAM KSDS + AIX (CICS `CARDDAT`/`CARDAIX`) | CARDFILE | Online |
| `AWS.M2.CARDDEMO.CARDXREF.VSAM.KSDS` (+ `.AIX`, `.AIX.PATH`) | VSAM KSDS + AIX (CICS `CCXREF`/`CXACAIX`) | XREFFILE | POSTTRAN, INTCALC, CREASTMT |
| `AWS.M2.CARDDEMO.CUSTDATA.VSAM.KSDS` | VSAM KSDS (CICS `CUSTDAT`) | CUSTFILE | CREASTMT |
| `AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS` (+ `.AIX`, `.AIX.PATH`) | VSAM KSDS + AIX (CICS `TRANSACT`) | TRANBKP (define), POSTTRAN, COMBTRAN, TRANIDX (AIX) | TRANBKP, CREASTMT |
| `AWS.M2.CARDDEMO.DISCGRP.VSAM.KSDS` | VSAM KSDS | DISCGRP | INTCALC |
| `AWS.M2.CARDDEMO.TCATBALF.VSAM.KSDS` | VSAM KSDS | TCATBALF, POSTTRAN | INTCALC |
| `AWS.M2.CARDDEMO.TRANTYPE.VSAM.KSDS` | VSAM KSDS | TRANTYPE | Online |
| `AWS.M2.CARDDEMO.USRSEC.VSAM.KSDS` | VSAM KSDS (CICS `USRSEC`) | DUSRSECJ | Online sign-on |
| `AWS.M2.CARDDEMO.<file>.PS` (ACCTDATA, CARDDATA, CARDXREF, CUSTDATA, DISCGRP, TCATBALF, TRANTYPE, USRSEC) | Sequential source files | — (USRSEC.PS by DUSRSECJ) | Refresh jobs |
| `AWS.M2.CARDDEMO.DALYTRAN.PS` | Sequential daily transactions | External feed | POSTTRAN |
| `AWS.M2.CARDDEMO.DALYREJS(+1)` | GDG, LIMIT(5) (`DALYREJS.jcl`) | POSTTRAN | Operations review |
| `AWS.M2.CARDDEMO.TRANSACT.BKUP(+1)` | GDG, LIMIT(5) (`DEFGDGB.jcl`) | TRANBKP | COMBTRAN (`(0)`), restore |
| `AWS.M2.CARDDEMO.SYSTRAN(+1)` | GDG, LIMIT(5) (`DEFGDGB.jcl`) | INTCALC | COMBTRAN (`(0)`) |
| `AWS.M2.CARDDEMO.TRANSACT.COMBINED(+1)` | GDG, LIMIT(5) (`DEFGDGB.jcl`) | COMBTRAN | COMBTRAN (REPRO to KSDS) |
| `AWS.M2.CARDDEMO.TRXFL.SEQ` / `TRXFL.VSAM.KSDS` | Work files | CREASTMT | CREASTMT (`CBSTM03A`) |
| `AWS.M2.CARDDEMO.STATEMNT.PS` / `STATEMNT.HTML` | Statement output | CREASTMT | TXT2PDF1 / distribution |
| `AWS.M2.CARDDEMO.STATEMNT.PS.PDF` | PDF statement | TXT2PDF1 | Distribution |
| `AWS.M2.CARDDEMO.LOADLIB` | Load library (STEPLIB) | Build | POSTTRAN, INTCALC, CREASTMT, WAITSTEP |
| `AWS.M2.LBD.TXT2PDF.LOAD` / `.EXEC` | TXT2PDF load and REXX libraries | — | TXT2PDF1 |

Run `DEFGDGB` (and `DALYREJS` for the reject GDG) once before the first cycle so the GDG bases exist.

## 8. Recovery and Rerun Notes

- **Restoring online access:** if the cycle abends after `CLOSEFIL`, the CICS files stay closed. After fixing or bypassing the failure, run `OPENFIL` to reopen `TRANSACT`, `CCXREF`, `ACCTDAT`, `CXACAIX` and `USRSEC`. `CARDFILE` and `CUSTFILE` reopen their own files (`CARDDAT`, `CARDAIX`, `CUSTDAT`) in their last step. If either fails before that step, reopen those files with CEMT.
- **Transaction master restore:** every `TRANBKP` run writes a new `TRANSACT.BKUP(+1)` generation before it deletes the KSDS (LIMIT 5, so the last five backups are kept). To restore, redefine `TRANSACT.VSAM.KSDS` (TRANBKP `STEP10`), REPRO the chosen generation back in, then run `TRANIDX` to rebuild the AIX.
- **Refresh jobs are idempotent:** `ACCTFILE`, `CARDFILE`, `XREFFILE`, `CUSTFILE`, `DISCGRP`, `TCATBALF`, `TRANTYPE` and `DUSRSECJ` delete, redefine and reload from their `.PS` sources, so they can be rerun from the top.
- **Not idempotent:** `POSTTRAN` updates balances in `ACCTDATA` and `TCATBALF`. Before rerunning it, reload those files (ACCTFILE, TCATBALF) and the transaction master (TRANBKP) to avoid double posting. Each rerun of `TRANBKP`, `INTCALC`, `COMBTRAN` or `POSTTRAN` also creates a new GDG generation, which moves the `(0)` reference that `COMBTRAN` reads.
- **TRANIDX after TRANBKP:** `TRANBKP` deletes `TRANSACT.VSAM.AIX`, so rerun `TRANIDX` after any `TRANBKP` or `COMBTRAN` rerun, before `CREASTMT` and `OPENFIL`.
- **CREASTMT:** the job deletes and recreates its work files and `STATEMNT.PS`/`.HTML` on every run, so it can be rerun. Rerun `TXT2PDF1` after it.
- **Script runs:** `run_full_batch.sh` does not wait for job completion. Check each job's return code in JES before continuing, and rerun from the failed job.

## 9. Related Optional Jobs

| Job      | Program / Utility | Optional module | Purpose | JCL |
|:---------|:------------------|:----------------|:--------|:----|
| CREADB21 | DSNTEP4 (via IKJEFT01) | Db2: Transaction Type Mgmt | Creates the CardDemo Db2 database and loads tables. Job card name is `CREADB2`. | [`CREADB21.jcl`](../app/app-transaction-type-db2/jcl/CREADB21.jcl) |
| TRANEXTR | DSNTIAUL (via IKJEFT01), IEBGENER | Db2: Transaction Type Mgmt | Backs up `TRANTYPE.PS`/`TRANCATG.PS` to GDGs and extracts the latest Db2 transaction types and categories. Run before `TRANTYPE`/`TRANCATG`. | [`TRANEXTR.jcl`](../app/app-transaction-type-db2/jcl/TRANEXTR.jcl) |
| CBPAUP0J | CBPAUP0C (IMS BMP via DFSRRC00, PSB `PSBPAUTB`) | IMS-DB2-MQ: Pending Authorizations | Purges expired authorizations. Triggered by `CLOSEFIL` in CA-7 SCHID 030, before `POSTTRAN`. | [`CBPAUP0J.jcl`](../app/app-authorization-ims-db2-mq/jcl/CBPAUP0J.jcl) |
