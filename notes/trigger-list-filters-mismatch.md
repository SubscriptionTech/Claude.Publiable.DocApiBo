# Trigger list filters do not match the documentation

`shared/ProAbonoBO/resources/admin/trigger/trigger.list.md` documents the query parameters of `GET /Notification/Triggers`. Tests made in pre-production on 2026-11-30 (business 1122, 2 191 triggers) contradict it.

## Documented, but ignored by the API

| Parameter | Result with a bound equal to the newest trigger's date |
|-----------|--------------------------------------------------------|
| `dateUpdateMin` | 2 191 — the whole list |
| `dateUpdateMax` | 2 191 — the whole list |

An ignored parameter does not fail: the request succeeds and the list is not filtered.

## Applied by the API, but not documented

| Parameter | Value tried | Result |
|-----------|-------------|--------|
| `typeTrigger` | `SubscriptionRenewed` | 249 |
| `idCustomer` | 825239 | 7 |
| `idCustomerBuyer` | 825239 | 2 |
| `idOffer` | 11326 | 8 |
| `idSubscription` | 636071 | 2 |

Each of them returns `204` (no result) with an unknown ID or value, which confirms that the API applies it. `dateCreationMin` and `dateCreationMax`, already documented, are applied as documented.

## To settle

Decide whether to fix `trigger.list.md`: remove `dateUpdateMin` and `dateUpdateMax`, or keep them if the API is meant to support them (then it is an API bug), and add the five filters above.
