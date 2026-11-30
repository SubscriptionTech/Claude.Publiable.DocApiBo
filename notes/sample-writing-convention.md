# Convention for writing samples

The resource docs in `shared/ProAbonoBO/resources/` carry JSON samples in their `## Sample` sections. No convention says which values a sample may take from real data and which must be fictitious:

- `shared/ProAbonoBO/specs/structure/CLAUDE.md` only asks for a "realistic JSON payload".
- `shared/ProAbonoBO/specs/authoring.md` only excludes `Documented: no` fields from samples.

## Why it came up

On 2026-11-30, the admin resources Gateway*, Businesses, Segments, BusinessAddressBilling, BusinessSettingsBilling, and Agents were documented from pre-production samples. The raw data carried:

- personal data — names, emails, postal addresses, phone numbers, tax IDs;
- secrets — agent keys, gateway credentials, customer portal tokens;
- pre-production hosts — `pp.proabono.com`, `pp-api-<id>.proabono.com`, `pp-customer-portal.proabono.com`.

Each case was handled one by one: fictitious people and addresses, `example.com` emails, invented UUIDs, `<token>` in place of portal tokens, while pre-production hosts were kept in the Businesses and Segments samples.

## Questions

1. Should a convention for writing samples be created?
2. Should an entry be created in the specs backlog to write it? Only the local specs have a backlog (`specs/backlog/`); the ProAbonoBO specs, where the convention would apply, have none.

## Possible content, if created

- Values kept from real data: IDs, dates, states, enum values.
- Fictitious values: people, emails (`@example.com`), postal addresses, phone numbers, tax IDs, IBANs (a test IBAN), keys and UUIDs.
- Forbidden: any real secret or token, replaced by a placeholder such as `<token>`.
- Environment URLs: which environment a sample may show.
- Location: a *Samples* section in `shared/ProAbonoBO/specs/authoring.md`.
