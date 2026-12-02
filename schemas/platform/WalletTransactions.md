# WalletTransactions

**Collection:** `wallet_transactions`
**Source:** `database/src/main/kotlin/com/saadho/scale/entity/platform/WalletTransactions.kt`

Ledger of all wallet movements for a merchant — debits, credits, refunds, manual adjustments. Every entry carries a closing balance snapshot at the time of the transaction.

---

## Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `_id` | `String` | auto | MongoDB document ID |
| `merchantId` | `String` | yes | Merchant this transaction belongs to |
| `transactionType` | `WalletTransactionsType` | yes | Nature of transaction (see enum below) |
| `transactionId` | `String` | yes | Unique transaction identifier |
| `amount` | `Double` | yes | Transaction amount (always positive; direction implied by `transactionType`) |
| `currency` | `String` | yes | Currency code (e.g. `INR`) |
| `closingBalance` | `Double` | yes | Wallet balance after this transaction |
| `status` | `WalletTransactionsStatusType` | yes | Current status of transaction |
| `remittanceId` | `String?` | no | COD remittance that triggered a credit entry |
| `orderId` | `String?` | no | Order ID linked to this transaction |
| `referenceNumber` | `String?` | no | External reference (e.g. bank ref, courier ref) |
| `reason` | `AdminWalletReasonType?` | no | Reason code — set only on manual admin entries |
| `note` | `String?` | no | Free-text note (admin-entered) |
| `file` | `S3FileUploadLedger?` | no | Supporting document uploaded by admin |
| `orderLedgerIds` | `List<String>?` | no | Batch order ledger IDs (used for batch shipment charges) |
| `createdAt` | `Instant` | auto | Creation timestamp (defaults to `Instant.now()`) |

---

## Enums

### WalletTransactionsType

Direction of each type (credit = money added, debit = money deducted):

| Value | Direction | Description |
|---|---|---|
| `RECHARGE` | **Credit** | Merchant topped up wallet |
| `SHIPMENT_REFUND` | **Credit** | Refund for a cancelled/failed shipment |
| `RTO_SETTLEMENT` | **Credit** | COD settlement on RTO |
| `MANUAL_CREDIT` | **Credit** | Manual credit by admin |
| `CREDIT_REPAY` | **Credit** | Repayment against credit drawn |
| `SHIPMENT_CHARGE` | **Debit** | Charge deducted for placing a shipment |
| `WEIGHT_DISCREPANCY_CHARGE` | **Debit** | Excess weight charge applied |
| `MANUAL_DEBIT` | **Debit** | Manual debit by admin |
| `BATCH_SHIPMENT_CHARGE` | **Debit** | ⚠️ Deprecated — legacy DB value only |
| `REFUND` | **—** | ⚠️ Deprecated — legacy DB value only |
| `WITHDRAWAL` | **—** | ⚠️ Deprecated — legacy DB value only |
| `CREDIT_DRAW` | **—** | ⚠️ Deprecated — legacy DB value only |

> Credit types set: `RECHARGE`, `SHIPMENT_REFUND`, `RTO_SETTLEMENT`, `MANUAL_CREDIT`, `CREDIT_REPAY`

---

### WalletTransactionsStatusType

| Value | Description |
|---|---|
| `SUCCESS` | Transaction processed successfully |
| `PENDING` | Awaiting processing |
| `FAILED` | Transaction failed |

---

### AdminWalletReasonType

Populated only when `transactionType` is `MANUAL_CREDIT` or `MANUAL_DEBIT`:

| Value | Description |
|---|---|
| `COURIER_REFUND` | Refund received from courier |
| `MANUAL_RECHARGE` | Direct recharge by admin |
| `PENALTY` | Penalty applied to merchant |
| `WEIGHT_ADJUSTMENT` | Weight discrepancy correction |
| `RTO_CHARGES` | RTO handling charges |
| `RTO_COD_REFUND` | COD refund on RTO |
| `SHIPMENT_CHARGE` | Manual shipment charge adjustment |

---

## Embedded Types

### S3FileUploadLedger

Attached when admin uploads supporting document for a manual transaction.

| Field | Type | Description |
|---|---|---|
| `bucket` | `String` | S3 bucket name |
| `objectKey` | `String` | S3 object key |
| `fileName` | `String?` | Original file name |
| `contentType` | `S3FileContentType` | MIME type enum |
| `size` | `Int?` | File size in bytes |
| `s3VersionId` | `String?` | S3 version ID |

---

## Notes

- `closingBalance` is a **snapshot** at write time — not recomputed on read. Source of truth for balance history.
- `amount` is always stored positive. Direction determined by `transactionType` (credit vs debit set).
- `remittanceId` links to `CodPayout` — present only on `RTO_SETTLEMENT` type entries.
- `orderLedgerIds` is a list — used when a single charge covers multiple orders (batch placement).
- Do not use deprecated `transactionType` values in new code; they exist only for historical DB records.
