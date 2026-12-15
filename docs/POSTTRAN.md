# POSTTRAN – Daily Transaction Posting Batch Job

> Source of truth: [`app/jcl/POSTTRAN.jcl`](../app/jcl/POSTTRAN.jcl) and
> [`app/cbl/CBTRN02C.cbl`](../app/cbl/CBTRN02C.cbl). Line numbers below refer to
> those files.

## 1. Overview

POSTTRAN is CardDemo's core batch job. It reads the daily transaction file,
checks each record against the card cross-reference and the account master,
posts valid transactions to the transaction master VSAM file, updates account
and transaction-category balances, and writes rejected records to a GDG reject
file.

| Item    | Value |
| :------ | :---- |
| JCL     | `app/jcl/POSTTRAN.jcl` – job card lines 1-2, one step `STEP15` (line 23) |
| Program | `CBTRN02C` (`app/cbl/CBTRN02C.cbl`), loaded from `STEPLIB DD DSN=AWS.M2.CARDDEMO.LOADLIB` (lines 24-25) |
| Purpose (JCL comment, lines 20-21) | "Process and load daily transaction file and create transaction category balance and update transaction master vsam" |
| Purpose (program header, line 5) | "Post the records from daily transaction file." |

### Where it runs in the batch flow

POSTTRAN runs after the master-file refresh jobs and before `INTCALC`. CICS
must not have the VSAM files open, so `CLOSEFIL` must run first.

```
CLOSEFIL → ACCTFILE → CARDFILE → XREFFILE → CUSTFILE → TRANBKP → DISCGRP
        → TCATBALF → TRANTYPE → DUSRSECJ → POSTTRAN → INTCALC → …
```

This is the order in `scripts/run_full_batch.sh` (Jobs 1-13, lines 12-51).
The README's "Running Batch Jobs" table also lists `POSTTRAN` right before
`INTCALC`.

The schedulers define a shorter chain. CA-7 (`app/scheduler/CardDemo.ca7`,
SCHID 030) runs
`CLOSEFIL → CBPAUP0J → POSTTRAN → WAITSTEP → OPENFIL` (trigger lines 43, 70,
97, 124). That chain has no refresh jobs and no `INTCALC`.

## 2. DD statements (STEP15)

| DD name  | JCL lines | Dataset | Org / attributes | `SELECT` (CBL line) | Open mode (CBL line) | Role |
| :------- | :-------- | :------ | :--------------- | :------------------ | :------------------- | :--- |
| `STEPLIB`  | 24-25 | `AWS.M2.CARDDEMO.LOADLIB` | PDS(E), `DISP=SHR` | – | – | Load library for `CBTRN02C` |
| `SYSPRINT` | 26 | `SYSOUT=*` | – | – | – | System print |
| `SYSOUT`   | 27 | `SYSOUT=*` | – | – | – | Program `DISPLAY` output (counts, errors) |
| `TRANFILE` | 28-29 | `AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS` | KSDS, key `FD-TRANS-ID` X(16), 350-byte record, `DISP=SHR` | 34-38 | `OUTPUT` (256) | Transaction master; posted transactions are written here |
| `DALYTRAN` | 30-31 | `AWS.M2.CARDDEMO.DALYTRAN.PS` | Sequential PS, 350-byte record, `DISP=SHR` | 29-32 | `INPUT` (238) | Daily transaction input |
| `XREFFILE` | 32-33 | `AWS.M2.CARDDEMO.CARDXREF.VSAM.KSDS` | KSDS, key `FD-XREF-CARD-NUM` X(16), 50-byte record, `DISP=SHR` | 40-44 | `INPUT` (275) | Card number → customer/account cross-reference |
| `DALYREJS` | 34-38 | `AWS.M2.CARDDEMO.DALYREJS(+1)` | New GDG generation, `DISP=(NEW,CATLG,DELETE)`, `UNIT=SYSDA`, `RECFM=F,LRECL=430,BLKSIZE=0`, `SPACE=(CYL,(1,1),RLSE)` | 46-49 | `OUTPUT` (293) | Rejected transactions (350-byte record + 80-byte trailer) |
| `ACCTFILE` | 39-40 | `AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS` | KSDS, key `FD-ACCT-ID` 9(11), 300-byte record, `DISP=SHR` | 51-55 | `I-O` (311) | Account master; balances read and rewritten |
| `TCATBALF` | 41-42 | `AWS.M2.CARDDEMO.TCATBALF.VSAM.KSDS` | KSDS, key `FD-TRAN-CAT-KEY` (acct 9(11) + type X(2) + cat 9(4)), 50-byte record, `DISP=SHR` | 57-61 | `I-O` (329) | Transaction-category balances; created or updated |

Notes:

- The JCL declares `RECFM=F` (fixed, unblocked) for `DALYREJS`.
- The `DALYREJS` GDG base comes from `app/jcl/DALYREJS.jcl` (`LIMIT(5) SCRATCH`).
- All VSAM files use `ACCESS MODE IS RANDOM`, and `DALYTRAN`/`DALYREJS` are
  `SEQUENTIAL`.
- `TRANFILE` is opened `OUTPUT`, not `I-O`. In standard VSAM behaviour, an
  `OUTPUT` open of a KSDS is a load and expects an empty cluster. The
  preceding `TRANBKP` job deletes the KSDS and defines it again empty.

## 3. Processing logic

The main line is in `PROCEDURE DIVISION`, lines 193-234:

1. Display `START OF EXECUTION OF PROGRAM CBTRN02C` (194).
2. Open the six files (195-200):
   `0000-DALYTRAN-OPEN` (236), `0100-TRANFILE-OPEN` (254),
   `0200-XREFFILE-OPEN` (273), `0300-DALYREJS-OPEN` (291),
   `0400-ACCTFILE-OPEN` (309), `0500-TCATBALF-OPEN` (327).
3. `PERFORM UNTIL END-OF-FILE = 'Y'` (202-219):
   - `1000-DALYTRAN-GET-NEXT` (345) reads the next record into
     `DALYTRAN-RECORD`. Status `10` sets `END-OF-FILE = 'Y'`, and any other
     non-`00` status abends.
   - If a record was read: add 1 to `WS-TRANSACTION-COUNT` and clear
     `WS-VALIDATION-FAIL-REASON`/`-DESC` (206-209).
   - `1500-VALIDATE-TRAN` (210).
   - If the reason is 0, run `2000-POST-TRANSACTION` (212). Otherwise add 1
     to `WS-REJECT-COUNT` and run `2500-WRITE-REJECT-REC` (214-215).
4. Close all six files (221-226): `9000-DALYTRAN-CLOSE` (582) through
   `9500-TCATBALF-CLOSE` (674).
5. Display `TRANSACTIONS PROCESSED :` and `TRANSACTIONS REJECTED  :`
   (227-228).
6. Set `RETURN-CODE` to 4 if `WS-REJECT-COUNT > 0` (229-231), display
   `END OF EXECUTION OF PROGRAM CBTRN02C` (232), and `GOBACK` (234).

## 4. Validation rules – `1500-VALIDATE-TRAN` (lines 370-378)

`1500-VALIDATE-TRAN` runs `1500-A-LOOKUP-XREF` (380). It runs
`1500-B-LOOKUP-ACCT` (393) only if the cross-reference lookup passed.

| Code | Description written to trailer | Paragraph (lines) | Condition |
| :--: | :----------------------------- | :---------------- | :-------- |
| 100 | `INVALID CARD NUMBER FOUND` | `1500-A-LOOKUP-XREF` (383-387) | `READ XREF-FILE` with key `DALYTRAN-CARD-NUM` → `INVALID KEY` (card not in XREFFILE) |
| 101 | `ACCOUNT RECORD NOT FOUND` | `1500-B-LOOKUP-ACCT` (394-399) | `READ ACCOUNT-FILE` with key `XREF-ACCT-ID` → `INVALID KEY` |
| 102 | `OVERLIMIT TRANSACTION` | `1500-B-LOOKUP-ACCT` (403-413) | `ACCT-CREDIT-LIMIT < WS-TEMP-BAL`, where `WS-TEMP-BAL = ACCT-CURR-CYC-CREDIT - ACCT-CURR-CYC-DEBIT + DALYTRAN-AMT` |
| 103 | `TRANSACTION RECEIVED AFTER ACCT EXPIRATION` | `1500-B-LOOKUP-ACCT` (414-420) | `ACCT-EXPIRAION-DATE < DALYTRAN-ORIG-TS(1:10)` (field name spelled as in `CVACT01Y`) |

Behaviour worth knowing:

- The 102 check uses the current-cycle credit minus debit plus the new
  amount. It does not use `ACCT-CURR-BAL`.
- Checks 102 and 103 both run. If a record fails both, the 103 values
  overwrite the 102 values, so the reject is recorded as **103**.
- Line 377 (`* ADD MORE VALIDATIONS HERE`) marks where the authors meant
  further checks to go.

## 5. Posting – `2000-POST-TRANSACTION` (lines 424-444)

First the program copies the `DALYTRAN-*` fields into `TRAN-RECORD`
(`CVTRA05Y`) (425-436). It then runs `Z-GET-DB2-FORMAT-TIMESTAMP` (692) and
moves the result into `TRAN-PROC-TS` (437-438). After that it performs three
steps in order (440-442):

| Step | Paragraph (lines) | What it does |
| :--- | :---------------- | :----------- |
| 1 | `2700-UPDATE-TCATBAL` (467-501) | Builds key `XREF-ACCT-ID` + `DALYTRAN-TYPE-CD` + `DALYTRAN-CAT-CD` and reads TCATBALF. If the key is not found (status `23`), it displays `TCATBAL record not found for key : … .. Creating.` and runs `2700-A-CREATE-TCATBAL-REC` (503-524): `INITIALIZE`, set the key, `ADD DALYTRAN-AMT TO TRAN-CAT-BAL`, `WRITE`. If found, it runs `2700-B-UPDATE-TCATBAL-REC` (526-542): `ADD DALYTRAN-AMT TO TRAN-CAT-BAL`, `REWRITE`. A read status other than `00`/`23` abends. |
| 2 | `2800-UPDATE-ACCOUNT-REC` (545-560) | `ADD DALYTRAN-AMT TO ACCT-CURR-BAL`. If `DALYTRAN-AMT >= 0`, it adds the amount to `ACCT-CURR-CYC-CREDIT`, otherwise to `ACCT-CURR-CYC-DEBIT`. Then it rewrites the account record (`ACCOUNT-RECORD` was read in `1500-B-LOOKUP-ACCT`). |
| 3 | `2900-WRITE-TRANSACTION-FILE` (562-579) | `WRITE FD-TRANFILE-REC FROM TRAN-RECORD`. Any status other than `00` abends. |

`Z-GET-DB2-FORMAT-TIMESTAMP` (692-705) turns `FUNCTION CURRENT-DATE` into a
26-character DB2 timestamp `YYYY-MM-DD-HH.MM.SS.hh0000` (layout at lines
149-174).

## 6. Reject handling – `2500-WRITE-REJECT-REC` (lines 446-465)

- `REJECT-RECORD` (176-178) = `REJECT-TRAN-DATA` X(350) + `VALIDATION-TRAILER` X(80) = 430 bytes. This matches `LRECL=430`.
- `DALYTRAN-RECORD` goes into the 350-byte data part. `WS-VALIDATION-TRAILER`
  (180-182) goes into the trailer: `WS-VALIDATION-FAIL-REASON` 9(04) +
  `WS-VALIDATION-FAIL-REASON-DESC` X(76).
- `WRITE FD-REJS-RECORD FROM REJECT-RECORD` (451). A status other than `00`
  displays `ERROR WRITING TO REJECTS FILE` and abends.

## 7. Return codes and abends

| Outcome | How it happens | Lines |
| :------ | :------------- | :---- |
| RC 0 | Every record was posted (`WS-REJECT-COUNT = 0`); `RETURN-CODE` is left at 0 | 229-231 |
| RC 4 | One or more records were rejected | 229-231 |
| Abend U999 | Any open, read, write, rewrite or close fails. The paragraph displays an error message, moves the status to `IO-STATUS`, runs `9910-DISPLAY-IO-STATUS`, then runs `9999-ABEND-PROGRAM`, which calls `CEE3ABD` with `ABCODE = 999`, `TIMING = 0` | 707-711 |

`9910-DISPLAY-IO-STATUS` (714-727) prints `FILE STATUS IS: NNNN` followed by
the status as 4 digits. Numeric statuses are padded (`00xx`). For non-numeric
statuses or class `9` statuses, the second byte is shown as its binary value.

## 8. Copybooks

| Copybook | `COPY` line | Record | Length | Used for |
| :------- | :---------: | :----- | :----: | :------- |
| `CVTRA06Y` | 102 | `DALYTRAN-RECORD` | 350 | Daily transaction input |
| `CVTRA05Y` | 107 | `TRAN-RECORD` | 350 | Transaction master output |
| `CVACT03Y` | 112 | `CARD-XREF-RECORD` | 50 | Card cross-reference lookup |
| `CVACT01Y` | 121 | `ACCOUNT-RECORD` | 300 | Account master read/rewrite |
| `CVTRA01Y` | 126 | `TRAN-CAT-BAL-RECORD` | 50 | Transaction-category balance |

## 9. Flowchart

```mermaid
flowchart TD
    A([START CBTRN02C]) --> B["Open DALYTRAN, TRANFILE, XREFFILE,<br/>DALYREJS, ACCTFILE, TCATBALF"]
    B --> C["1000: Read next DALYTRAN record"]
    C -->|EOF| K["Close all six files"]
    C -->|record read| D["1500-A: Look up card in XREFFILE"]
    D -->|not found| R100["Reason 100"]
    D -->|found| E["1500-B: Read ACCTFILE by XREF-ACCT-ID"]
    E -->|not found| R101["Reason 101"]
    E -->|found| F{"Over limit? (102)<br/>Past expiry? (103)"}
    F -->|either fails| R10x["Reason 102 / 103"]
    F -->|passes| P1["2700: Create or update TCATBALF balance"]
    R100 --> REJ["2500: Write 350 + 80 byte reject<br/>to DALYREJS(+1)"]
    R101 --> REJ
    R10x --> REJ
    P1 --> P2["2800: Update ACCT-CURR-BAL and<br/>cycle credit/debit, REWRITE ACCTFILE"]
    P2 --> P3["2900: Write TRAN-RECORD with<br/>DB2 TRAN-PROC-TS to TRANFILE"]
    P3 --> C
    REJ --> C
    K --> L["Display processed / rejected counts"]
    L --> M{"Rejects > 0?"}
    M -->|yes| RC4([RC = 4])
    M -->|no| RC0([RC = 0])
    B -. any I/O error .-> AB([CEE3ABD abend 999])
    P1 -. I/O error .-> AB
    P3 -. I/O error .-> AB
    REJ -. I/O error .-> AB
```

## 10. Quirks in the source

These are taken directly from the code. They are recorded so a migration can
decide whether to keep or fix each one.

- **Reason 109 is set but ignored.** On `INVALID KEY`, the `REWRITE` in
  `2800-UPDATE-ACCOUNT-REC` (554-559) moves 109 / `ACCOUNT RECORD NOT FOUND`
  into the validation fields. Nothing reads those fields afterwards. The
  transaction is still written to TRANFILE, and the program neither rejects
  nor abends.
- **Wrong status on the reject-file close error.** `9300-DALYREJS-CLOSE`
  displays `XREFFILE-STATUS` instead of `DALYREJS-STATUS` (line 649).
- **Category balance first, then account, then transaction.** If the
  TRANFILE write fails, the job abends after TCATBALF and ACCTFILE have
  already been updated for that record. Nothing is rolled back.
- **102 is replaced by 103.** See §4.
