# LogTech: two field descriptions to confirm

The admin-only LogTechs resource (`GET /Admin/LogTechs` and `GET /Admin/LogTechs/{id}`) was documented on 2026-12-09 in `shared/ProAbonoBO/resources/admin/log-tech/`, from a production sample response and a probe run on pre-production. Two descriptions of its object were inferred, not confirmed by the developers.

| Field | Documented description | What it rests on |
|-------|------------------------|------------------|
| `IdExternalApplication` | GUID of the external application the entry comes from | The field name only. In the production sample, one GUID appears both on background cache entries and on an entry of an API call through an `api-<n>.proabono.com` host, and another GUID on an entry of a backoffice call through `via.proabono.com` by a service account. |
| `DateUpdate` | Time the entry was written (UTC) | The field name, and the API behavior: the list is sorted on `DateUpdate`, newest first, and the `date`, `dateMin`, and `dateMax` filters select on it. On pre-production, `IdUserUpdate` equals `IdUser` in each of the 385 entries inspected, which fits entries never updated after they are written, but does not prove it. |

To settle:

- Ask the developers what `IdExternalApplication` identifies.
- Ask them whether a LogTech can be updated after it is written. If it can, `DateUpdate` is the time of its last update, not the time it was written.

Then correct the `## Object` table in `shared/ProAbonoBO/resources/admin/log-tech/index.md`.
