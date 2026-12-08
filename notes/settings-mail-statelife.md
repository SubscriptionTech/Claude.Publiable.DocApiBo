# SettingsMail StateLife

## Context

On 2026-11-30, the admin resource SegmentSettingsMail was documented in `shared/ProAbonoBO/resources/platform/segment-settings-mail/`, from a production sample of `GET /Organization/Segments/{segmentId}/SettingsMail`. The mail settings of a segment are its SMTP configuration: `Host`, `Port`, `Username`, `Password`, `From`, `NameDisplay`, `ReplyTo`.

The object also carries a `StateLife` field (value `Ok` in the sample). Its meaning for a mail configuration is unknown. The docs describe it as "State of the mail settings" and copy the six values of the shared `StateLife` enum (`Ok`, `ToModerate`, `DisabledUser`, `DisabledSystem`, `DisabledModeration`, `Deleted`), without knowing which of them apply.

## To settle

1. What `StateLife` means for the mail settings of a segment — for example, whether `Ok` means that the segment's own SMTP server is used, and another value that the ProAbono default mail service is used.
2. Which `StateLife` values can occur on the mail settings; remove the others from the `## SegmentSettingsMail statuses` section of the resource `index.md`. `ToModerate` and `DisabledModeration` look unlikely for an SMTP configuration.
3. Whether `StateLife` is writable with `PATCH /Organization/Segments/{segmentId}/SettingsMail`; it is listed in the request body of `segment-settings-mail.update.md` without confirmation.
