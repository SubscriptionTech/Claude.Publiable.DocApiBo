# SettingsBilling open points

## Context

On 2026-11-30, the admin resource SegmentSettingsBilling was documented in `shared/ProAbonoBO/resources/platform/segment-settings-billing/`, from pre-production and production samples of `GET /Organization/Segments/SettingsBilling` and from the "Billing & Invoicing by segment" screen of the back office. Two points could not be settled from those sources.

## To settle

1. **Writable product type fields.** The default product type of new offers is carried by three fields: `FamilyCharge` (for example `"Digital"`), `IdTypeCharge` (for example `1`), and `KeyCharge` (for example `"Digital_media"`). The request body of `segment-settings-billing.update.md` lists all three without confirmation. Check which of them `PATCH /Organization/Segments/{segmentId}/SettingsBilling` accepts, and whether the others are derived — for example, `KeyCharge` computed from `FamilyCharge` and `IdTypeCharge`, or the reverse. Remove the derived fields from the request body.
2. **`IdFeatureCostDriver`.** Present on a few segments only (for example `11561` on segments `1836`, `1844` to `1847`; `48` on segments `3` and `1237`). The docs describe it as "ID of the feature used as the cost driver of the segment", a wording inferred from the field name. Check what the cost driver feature does, and rewrite the description.
