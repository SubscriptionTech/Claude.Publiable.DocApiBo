# Meaning of IsFailure on a webhook notification

The admin resource WebhookNotifications (`/Notification/WebhookNotifications`), documented in `shared/ProAbonoBO` on 2026-11-30, returns an `IsFailure` boolean on every notification. Its meaning is unknown.

## Observed

Production data, 2026-11-30:

- `IsFailure` was `false` on every notification looked at, including notifications whose latest sending returned an error — for example, notification 13739248, sent twice, with `StatusLatestSending` set to `500`.
- The number of notifications with `IsFailure` set to `true` was not counted.

## Current documentation

`shared/ProAbonoBO/resources/platform/webhook-notification/index.md` describes the field as "Whether the notification is marked as failed. It can be `false` while `StatusLatestSending` is an error code".

## To settle

Find out when `IsFailure` becomes `true` — for example, once the retries are exhausted — then update the `IsFailure` row of the object table.
