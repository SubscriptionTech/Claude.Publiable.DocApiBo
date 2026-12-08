# Theme values of the hosted page settings

## Context

The admin resource `SegmentSettingsHostedPage` (`GET` and `PATCH` on `/Organization/Segments/{segmentId}/SettingsHostedPage`, list on `/Organization/Segments/SettingsHostedPage`) is documented in `shared/ProAbonoBO/resources/platform/segment-settings-hostedpage/`.

Its `Theme` field is documented as a free string, "Theme of the hosted pages", with no list of values.

It is not a free string: the back office offers a fixed list of themes.

## Values seen so far

In pre-production, business 1122:

| Value | Segments |
|-------|----------|
| `material-flex` | 1530, 1559 |
| `2025` | 1503 |

The back-office label of each value is unknown.

## To do

1. Get the full list of `Theme` values, with the back-office label of each value — for example, from a screenshot of the theme selector.
2. Add a `## Themes` section with a ``### Theme (`Theme`)`` table to the resource `index.md`, as done for `ModeCatalog`.
3. Add a ``### `Theme` `` table under `## Segment Settings Hosted Page` in `shared/ProAbonoBO/specs/enum.md`.
4. Link the `Theme` description to that section, in the `## Object` table of `index.md` and in the request body table of `segment-settings-hostedpage.update.md`.
