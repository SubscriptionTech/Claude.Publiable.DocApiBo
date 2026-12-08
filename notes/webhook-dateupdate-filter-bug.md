# Possible bug: dateUpdate filters on webhooks

The list endpoint `GET /Notification/Webhooks` applies the `dateUpdateMin` and `dateUpdateMax` filters, but on a value that does not match the `DateUpdate` it returns for at least one webhook.

## Observed

Pre-production, business 1122, 2026-11-30, bound `2023-06-01T00:00:00Z`:

| Webhook | `DateCreation` returned | `DateUpdate` returned | `dateUpdateMin` result | `dateUpdateMax` result |
|---------|-------------------------|-----------------------|------------------------|------------------------|
| 1733 | 2023-10-10 | 2023-10-10 | included | excluded |
| 1729 | 2023-06-29 | 2023-06-29 | included | excluded |
| 1728 | 2023-02-01 | 2023-02-01 | **included** | **excluded** |
| 1727 | 2023-02-01 | 2023-02-01 | excluded | included |

Webhook 1728 is filtered as if it had been updated after 2023-06-01, while the API returns a `DateUpdate` of 2023-02-01. The `dateCreationMin` and `dateCreationMax` filters match the returned `DateCreation` for all four webhooks.

## Hypotheses

- The filter reads another column than the one returned as `DateUpdate`.
- The returned `DateUpdate` is not the stored one: the record was updated later without the returned value following.

## Consequence for the documentation

`shared/ProAbonoBO/resources/platform/webhook/webhook.list.md` does not document `dateUpdateMin` and `dateUpdateMax`. Once the behavior is explained or fixed, add them, or state their actual meaning.
