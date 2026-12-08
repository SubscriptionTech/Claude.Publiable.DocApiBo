# GoCardless permissions without customer and bank account IDs

A gateway permission on a `DirectDebitGoCardlessSepaV2` account must carry three GoCardless IDs: the mandate (`KeyGateway`, `MD…`), the customer (`DataGateway.KeyCustomer`, `CU…`), and the customer bank account (`DataGateway.KeyBankAccount`, `BA…`). Without the customer and its bank account, the customer cannot be identified at GoCardless.

## Anomaly found

A production analysis run on 2026-12-01 over businesses 1, 1017, 1123, and 1192 read 147 GoCardless V2 permissions. 145 carry all three IDs, whatever their state. Two return `KeyCustomer` and `KeyBankAccount` set to `null`:

| Permission | State | Business | Segment | Customer | Gateway account | Created |
|------------|-------|----------|---------|----------|-----------------|---------|
| 340191 | `Enabled` | 1 | 2 | 635282 | 3168 | 2026-01-26 23:09 UTC |
| 340195 | `Enabled` | 1 | 2 | 635282 | 3168 | 2026-01-26 23:47 UTC |

Both carry a mandate ID (`KeyGateway` starting with `MD`), a masked IBAN in `NameDisplay`, and no `Country`. Both belong to the same customer and were created 38 minutes apart.

## Questions

1. How were these two permissions created without the GoCardless customer and bank account IDs?
2. Can they be used for a debit in this state, given that both are `Enabled`?
3. Should they be fixed — by filling in `KeyCustomer` and `KeyBankAccount` from the mandate's links at GoCardless — or disabled?

## Documentation

`shared/ProAbonoBO/resources/platform/gateway-permission/index.md` documents `KeyCustomer` and `KeyBankAccount` as always set, and `gateway-permission.create.md` as required on creation. These two permissions are the exceptions.
