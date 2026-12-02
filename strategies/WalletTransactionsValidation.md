# WalletTransactions — Validation Strategy

**Collection:** `wallet_transactions`
**Schema doc:** `schemas/platform/WalletTransactions.md` (saadho-scale-schemas)
**Copy:** MongoDB → MySQL schema `saadho_scale`, table `wallet_transactions`

---

## Assumptions to confirm from data

| # | Assumption | Settled by |
|---|---|---|
| 1 | Only `SUCCESS` rows move the balance | Layer 7 |
| 2 | A row's `status` can change after it is first written | Layer 7 |
| 3 | All amounts are in `INR` | Layer 0 |

---

## Layers

| Layer | Name | Purpose | Frequency |
|---|---|---|---|
| 0 | Source integrity and loading | Copy is complete, exact, stored as integer paise | Every sync run |
| 1 | Balance chain | Each row's balance follows from the previous row | Daily (full history weekly) |
| 2 | Daily sync check | MySQL matches MongoDB for the day | Daily, each morning |
| 3 | Business checks | Each transaction is justified by a business event | Daily (rolling 90 days) |
| 4 | Manual entry controls | Manual credits and debits carry a valid reason | Daily |
| 5 | Month-wise check | Opening + movement = closing per month | 1st of each month |
| 6 | Independent tie-out | Ledger agrees with sources outside it | 1st of each month |
| 7 | Status handling | `PENDING` / `FAILED` treated correctly | Once, then monthly |
| 8 | Severity levels | Priority of each finding | — |
| 9 | Execution and storage | How checks run and where results go | — |

---

## Layer 0 — Source integrity and loading

**Principle:** load every row, never drop one. Rows that fail a check are loaded with a quarantine flag and a reason, and reported. Only a row that physically cannot be stored (for example a missing `_id`) goes to a rejects table.

| Rule | On failure |
|---|---|
| Store money as integer paise (`amount_paise`, `closing_paise`, `BIGINT`) using `round(x * 100)`. Keep the original Double in `amount_raw` / `closing_raw` | — |
| Double within `1e-6` of a two-decimal value | Load, flag `NON_2DP` |
| Required fields present: `merchantId`, `transactionType`, `transactionId`, `amount`, `currency`, `closingBalance`, `status`, `createdAt` | Load, flag |
| `transactionType`, `status`, `reason` are valid enum values | Load, flag `UNKNOWN_ENUM` |
| `amount > 0`, `currency = 'INR'`, `createdAt` not in the future | Load, flag |
| `transactionId` is unique | **Critical** — report, never skip silently with `ON DUPLICATE KEY` |

All later arithmetic is in paise with zero tolerance.

### Sync design

A row's `status` can change after it is written (`PENDING` → `SUCCESS` / `FAILED`) and the schema has no `updatedAt`, so a checkpoint on `createdAt` alone misses those changes. On every run:

1. Re-read a rolling window (default 30 days of `createdAt`) from MongoDB and upsert by `_id`, or use change streams if available.
2. When an upsert changes `status` or a money field, write the old and new values to `wallet_transactions_change_log` (`_id`, field, old value, new value, `seen_at`). A change to `amount` or `closingBalance` on an existing row is itself **Critical** — ledger rows should not be edited.
3. Compute a row hash (MD5 of the key fields joined with `|`, in a fixed order and format) and store it with the row, for Layer 2.

---

## Layer 1 — Balance chain

For each merchant, take `SUCCESS` rows ordered by (`created_at`, `_id`) and compute `delta = closing[n] − closing[n−1]`. For the first row the previous balance is `0` (unless a migrated opening balance was recorded). Require:

- `|delta| = amount`
- the sign of `delta` matches the type

| Direction | Types |
|---|---|
| Credit (delta positive) | `RECHARGE`, `SHIPMENT_REFUND`, `RTO_SETTLEMENT`, `MANUAL_CREDIT`, `CREDIT_REPAY` |
| Debit (delta negative) | `SHIPMENT_CHARGE`, `WEIGHT_DISCREPANCY_CHARGE`, `MANUAL_DEBIT`, `BATCH_SHIPMENT_CHARGE` |
| Amount only (`\|delta\| = amount`) | `REFUND`, `WITHDRAWAL`, `CREDIT_DRAW` — observed direction is reported so it can be documented |

```sql
-- Layer 1: balance chain breaks (MySQL 8)
WITH d AS (
  SELECT _id, merchant_id, created_at, transaction_type,
         amount_paise, closing_paise,
         closing_paise - COALESCE(LAG(closing_paise) OVER w, 0) AS delta_paise
  FROM wallet_transactions
  WHERE status = 'SUCCESS'
  WINDOW w AS (PARTITION BY merchant_id ORDER BY created_at, _id)
)
SELECT * FROM d
WHERE ABS(delta_paise) <> amount_paise
   OR (transaction_type IN ('RECHARGE','SHIPMENT_REFUND','RTO_SETTLEMENT',
                            'MANUAL_CREDIT','CREDIT_REPAY') AND delta_paise < 0)
   OR (transaction_type IN ('SHIPMENT_CHARGE','WEIGHT_DISCREPANCY_CHARGE',
                            'MANUAL_DEBIT','BATCH_SHIPMENT_CHARGE') AND delta_paise > 0);
```

**Ordering re-test.** `created_at` is set when the object is created, not when the write commits, so rows can be out of order. For each break row, look for a row of the same merchant whose closing balance ± this row's amount equals this row's closing balance, within a short window (default 60 seconds). If the rebuilt chain has no break, report an **ordering warning** (Medium), not a balance error (Critical).

**Rounding.** A break of exactly 1 paise is reported as Low.

---

## Layer 2 — Daily sync and operational check

Run each morning. Days follow IST (UTC+05:30); timestamps are stored in UTC and converted for grouping. Each run covers D-1 and re-runs D-2, so rows created late on a day and synced after the first check are still caught.

| Check | Rule |
|---|---|
| Sync completeness | Row count and `SUM(amount_paise)` grouped by `transaction_type` **and** `status`, MySQL vs MongoDB, same day |
| Exact copy | Compare row hashes. Full comparison for D-1 and D-2, random sample of 1,000 older rows |
| Deleted in source | Rows in MySQL for the window but missing in MongoDB — **Critical** |
| Operational links | `SHIPMENT_CHARGE` and `WEIGHT_DISCREPANCY_CHARGE` have `orderId`; `BATCH_SHIPMENT_CHARGE` has `orderLedgerIds`; `RTO_SETTLEMENT` has `remittanceId`; `RECHARGE` has `referenceNumber` |
| Stuck `PENDING` | `PENDING` rows older than 24 hours are reported |

---

## Layer 3 — Business checks

The arithmetic checks prove balances add up. They do not prove each transaction should exist.

| Check | Rule | Severity |
|---|---|---|
| Duplicate shipment charge | At most one `SUCCESS` `SHIPMENT_CHARGE` per (`merchantId`, `orderId`), unless a documented re-attempt or re-ship rule allows more | High |
| Refund exceeds charge | Total `SHIPMENT_REFUND` for an order must not exceed total charges for that order | Critical |
| Refund without charge | A `SHIPMENT_REFUND` must follow a charge for the same order (charge `createdAt` earlier) | High |
| Duplicate settlement | Each `remittanceId` appears on at most one `RTO_SETTLEMENT` row | Critical |
| Recharge uniqueness | Each `RECHARGE` `referenceNumber` appears once | Critical |

```sql
-- Refund exceeds charge (individual charges only)
SELECT merchant_id, order_id,
       SUM(CASE WHEN transaction_type = 'SHIPMENT_CHARGE'
                THEN amount_paise ELSE 0 END) AS charged_paise,
       SUM(CASE WHEN transaction_type = 'SHIPMENT_REFUND'
                THEN amount_paise ELSE 0 END) AS refunded_paise
FROM wallet_transactions
WHERE status = 'SUCCESS' AND order_id IS NOT NULL
GROUP BY merchant_id, order_id
HAVING refunded_paise > charged_paise;
```

---

## Layer 4 — Manual entry controls

`MANUAL_CREDIT` and `MANUAL_DEBIT` are entered by people, so they carry the highest risk of error.

| Check | Severity |
|---|---|
| `reason` missing on a manual entry | High |
| `reason` set on a non-manual type | Low |
| `reason` does not match the direction (table below) | High |

| Reason | Expected type | Note |
|---|---|---|
| `COURIER_REFUND` | `MANUAL_CREDIT` | |
| `MANUAL_RECHARGE` | `MANUAL_CREDIT` | Should have a `referenceNumber` or `file` |
| `RTO_COD_REFUND` | `MANUAL_CREDIT` | |
| `PENALTY` | `MANUAL_DEBIT` | |
| `RTO_CHARGES` | `MANUAL_DEBIT` | |
| `SHIPMENT_CHARGE` | `MANUAL_DEBIT` | Check the order is not also charged by the system |
| `WEIGHT_ADJUSTMENT` | Either | Credit when a weight charge is reversed, debit when added |

> **Schema gap:** nothing records who created a manual entry. Without a `createdBy` (and ideally `approvedBy`) field there is no audit trail and no way to enforce a second approval. See open point 7.

---

## Layer 5 — Month-wise check

- **Continuity:** this month's opening balance equals last month's closing balance. Months with no rows carry the previous closing forward.
- **Roll-forward:** opening + credits − debits = closing, per merchant and month.

Both follow automatically when Layer 1 passes. They are kept as a monthly summary, not as independent controls.

---

## Layer 6 — Independent tie-out

The only checks that compare the ledger with something outside it. Assumption: these sources exist (open point 1).

| Check | Frequency |
|---|---|
| Latest `closingBalance` equals the merchant's stored wallet balance | Daily |
| Monthly `RECHARGE` totals match the payment gateway or bank statement | Monthly |
| Monthly `RTO_SETTLEMENT` totals match COD remittance (`CodPayout`) records | Monthly |
| Monthly shipment charges match courier invoices or the orders ledger | Monthly |

Without an independent source, the month-wise check provides no additional assurance and the report should say so.

---

## Layer 7 — Status handling (`PENDING` and `FAILED`)

The schema does not say whether these rows change the balance, or whether a status can change later. Settle both from data:

```sql
SELECT status, COUNT(*) FROM wallet_transactions GROUP BY status;
```

1. Compare `closingBalance` of sample `PENDING` and `FAILED` rows with the previous `SUCCESS` row.
2. Balance did not move → exclude them from Layer 1 and assert `delta = 0` for them.
3. Balance moved → include them in the chain.
4. From the change log, measure how often `PENDING` later becomes `SUCCESS` or `FAILED`, and how long it takes. This sets the rolling re-read window in Layer 0.
5. If a row becomes `SUCCESS` later, check whether its `closingBalance` reflects the balance at creation or at success. If at success, order the chain by the time it became `SUCCESS`.
6. Track the `FAILED` rate per merchant per day and alert on spikes.

---

## Layer 8 — Severity levels

| Severity | Examples |
|---|---|
| **Critical** | Duplicate `transactionId`. Balance break that survives the ordering re-test. Latest closing balance differs from the stored wallet balance. MySQL and MongoDB counts, sums or hashes differ. Row deleted in source. Amount or closing balance edited on an existing row. Refund exceeds charge. Duplicate settlement or recharge reference |
| **High** | Missing operational link. Duplicate shipment charge. Refund without charge. Manual entry without reason or with a reason that does not match its direction. Negative balance (if not allowed). A `FAILED` row that moved the balance |
| **Medium** | Ordering warning. Stuck `PENDING` row. New rows using deprecated types. Quarantined rows (`NON_2DP`, `UNKNOWN_ENUM`) |
| **Low** | 1-paise rounding break. `reason` set on a non-manual type. Unusual amounts (statistical outliers) |

---

## Layer 9 — Execution and storage

- One script runs all layers; each check returns only failing rows.
- Results are saved to `validation_results`: `run_date`, `check`, `merchant_id`, transaction `_id`, `severity`, `details`.
- The API reads from `validation_results` (for example `GET /validation/daily?date=YYYY-MM-DD`).
- Corrections are made in the source application as new adjusting entries, never by editing existing rows, so the ledger stays append-only and auditable. The MySQL copy is never corrected by hand.

---

## Implementation order

1. Load the data and run the status review (Layer 7).
2. Build Layer 0: paise columns, quarantine flags, rolling re-read, change log, row hashes.
3. Build the Layer 1 chain test and ordering re-test, and the `validation_results` table.
4. Add the Layer 2 daily sync check, including the MongoDB vs MySQL hash comparison.
5. Add Layer 3 business checks, starting with refund-exceeds-charge and duplicate settlement.
6. Add Layer 4 manual entry controls.
7. Add Layers 5 and 6 and connect any independent sources found.
8. Expose `validation_results` through the API.

---

## Corner cases to test

- Two transactions for one merchant with identical timestamps.
- A merchant's first-ever transaction (no previous balance; opening is 0 unless migrated).
- A row that is `PENDING` at one sync and `SUCCESS` or `FAILED` at the next.
- A row created at 23:59:59 IST that arrives in MongoDB after the morning check.
- Months or days with no transactions.
- Deprecated transaction types in historical data.
- A manual entry with reason and file attached; one with neither.
- An order refunded twice, or refunded more than it was charged.
- Amounts with more than two decimals in the MongoDB source (for example GST at 18%).
- A merchant with a negative balance.

---

## Open points

| # | Question | Affects |
|---|---|---|
| 1 | Is there a stored merchant wallet balance, or another independent source, to reconcile against? | Whether Layer 6 gives real assurance |
| 2 | Do `PENDING` and `FAILED` rows move the balance? | Layers 1 and 7 |
| 3 | Is a negative balance or credit drawdown allowed? | Negative balance check severity |
| 4 | Are `createdAt` values in UTC, and should a day follow IST? | Day boundaries in Layers 2, 5 and 6 |
| 5 | Can MongoDB be re-read at any time for comparison? Are change streams available? | Sync design and Layer 2 |
| 6 | Can a row's `status` (or any other field) change after it is first written? When a row becomes `SUCCESS` later, is `closingBalance` updated? | Re-read window, chain ordering (Layers 0, 1, 7) |
| 7 | Can the developers add `createdBy` (and `approvedBy`) to manual entries? | Audit trail for Layer 4 |
| 8 | Does `CREDIT_REPAY` increase or decrease the wallet? What direction did `REFUND`, `WITHDRAWAL` and `CREDIT_DRAW` have? | Sign rules in Layer 1 |
| 9 | Can an order legitimately be charged more than once (re-attempt, re-ship, reverse pickup)? | Duplicate charge rule in Layer 3 |

---

## Notes

- `closingBalance` is a **snapshot** written by the application, not recomputed on read. The balance chain checks that snapshot against the amounts.
- `amount` is always positive. Direction comes from `transactionType`, so every sign check depends on the credit and debit lists in Layer 1.
- Deprecated `transactionType` values (`BATCH_SHIPMENT_CHARGE`, `REFUND`, `WITHDRAWAL`, `CREDIT_DRAW`) exist only for historical records. They are accepted but reported when they appear on new rows.
- Ledger rows are never edited or deleted. Any change to a stored amount or balance is a finding.
