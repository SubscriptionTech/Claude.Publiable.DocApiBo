# Business and segment status enums are incomplete

The admin resources Businesses (`/Organization/Businesses`) and Segments (`/Organization/Segments`) were documented in `shared/ProAbonoBO` on 2026-11-30 from pre-production samples. The API key used could only see one business (1122) and its three segments, all in the same state, so each status enum documents a single value: `Active`.

## Open point

The complete value lists are missing for:

- `Status` and `StateBusiness` of a business — enums `StatusBusiness` and `StateBusiness`.
- `Status` and `StateSegment` of a segment — enums `StatusSegment` and `StateSegment`.

The mapping between each technical state and its functional status is missing as well.

## Verified so far

- The list filters `stateBusiness` and `stateSegment` are applied by the API.
- `status` is not a filter on either list: the API ignores it.

## To settle

Get the values, ideally from the C# enums with their `LocaEN` descriptions, then update:

- `shared/ProAbonoBO/resources/platform/business/index.md` — section *Business statuses*.
- `shared/ProAbonoBO/resources/platform/segment/index.md` — section *Segment statuses*.
- `shared/ProAbonoBO/specs/enum.md` — sections *Businesses* and *Segments*.
