# Meaning of IdNamespace on a business

The admin resource Businesses (`/Organization/Businesses`), documented in `shared/ProAbonoBO` on 2026-11-30, returns an `IdNamespace` integer on every business — for example, `2679` for business 1122 in pre-production. The list endpoint accepts an `idNamespace` filter, and the API applies it.

## Open point

What a namespace is, and how it relates to a business, is unknown. The documentation describes the field only as "ID of the namespace of the business".

The request bodies also guess how the field is written: `IdNamespace` is listed as writable on `POST` and read-only on `PATCH`, without confirmation.

## To settle

Find out what a namespace is and whether `IdNamespace` can be set or changed, then update:

- `shared/ProAbonoBO/resources/platform/business/index.md` — the `IdNamespace` row of the object table.
- `shared/ProAbonoBO/resources/platform/business/business.list.md` — the `idNamespace` query parameter.
- `shared/ProAbonoBO/resources/platform/business/business.create.md` and `business.update.md` — request body tables.
