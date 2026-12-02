# saadho-scale-schemas

MongoDB entity schema documentation for the Saadho Scale backend (`scalekt`).

## Structure

```
schemas/
  shipping/       — OrderLedgerV2, OrderLedgerV3, ShipmentCoreDataV2, NdrDetails, NdrLifeCycle, ...
  platform/       — Merchant, ShopifyStore, PickupLocation, Warehouse, MerchantKyc, ...
  remittance/     — CodPayout, BankPayment, BankPaymentApproval, ...
  kam/            — KamUser, KamTask, KamApproval, KamMerchantAssignment, ...
  users/          — Merchant, Admin, AdminStaff, MerchantStaff, OpsUser, Accountant, ...
  auth/           — AdminPlatformRole, MerchantPlatformRole, scopes, allowances
  credit/         — MerchantCreditLedgerEntry
  invoice/        — InvoiceRecord, InvoiceSequenceCounter
  analytics/      — ShipmentDailyStats, PincodeDailyStats
  pipeline/       — PipelineEvent, PipelineApiLog, BulkPlacementOrderSummary
  general/        — FileUpload, Otp, AdminOrderReport, DailyOrderReport, MerchantMisReport
  structure/      — Shared embedded types (BankDetails, LocationDetails, PackageDimensions, ...)
```

## Source

Backend repo: `sadhoo-scale/scalekt`
Entity path: `database/src/main/kotlin/com/saadho/scale/entity/`
