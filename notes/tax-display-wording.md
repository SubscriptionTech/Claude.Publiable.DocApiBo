# Wording of the tax display setting

## Context

In the back office, the hosted page settings of a segment carry a choice between "Including tax" and "Before tax". In the API, this choice is the `IsIncludingTaxes` field of the admin resource `SegmentSettingsHostedPage`: `true` is "Including tax", `false` is "Before tax".

The texts of this screen hold English mistakes, and "quoting" is not the usual English noun for a quote.

## Current texts

- **Including tax** — "All displayed prices include taxes. Recommanded for B2C. Tax rate and amount are shown in the invoices."
- **Before tax** — "Displayed prices does not include taxes. Recommanded for B2B. Tax rate and amount are shown in the detailled quoting and the invoices."

## Proposed texts

- **Including tax** — "All displayed prices include taxes. Recommended for B2C. Tax rate and amount are shown in the invoices."
- **Before tax** — "Displayed prices do not include taxes. Recommended for B2B. Tax rate and amount are shown in the detailed quote and the invoices."

Changes:

| Current | Proposed | Reason |
|---------|----------|--------|
| Recommanded | Recommended | Spelling, in each option |
| Displayed prices does not include | Displayed prices do not include | Plural subject |
| detailled | detailed | Spelling |
| quoting | quote | Usual English noun for a quote |

## To do

1. Correct the texts in the back office.
2. Once the back office says "detailed quote", align the description of `IsIncludingTaxes` in `shared/ProAbonoBO/resources/platform/segment-settings-hostedpage/index.md` and `segment-settings-hostedpage.update.md`, which currently say "detailed quoting".
