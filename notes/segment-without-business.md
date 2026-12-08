# Segment without business

## Context

On 2026-11-30, while documenting the admin resource SegmentSettingsBilling (`shared/ProAbonoBO/resources/platform/segment-settings-billing/`), the production list `GET /Organization/Segments/SettingsBilling` returned 556 items. Two of them, segments `1596` and `1513`, carry no `IdBusiness` field at all; every other item has one.

The current explanation: a segment loses its `IdBusiness` while a deletion process is in progress. It is not settled which deletion this is — the segment's own, its business's, or either one.

The segment settings docs (SegmentSettings, SegmentSettingsBilling, SegmentSettingsMail, SegmentSettingsPayment, SegmentSettingsRedirection) say only that a field that is not set is absent from the response; none of them mentions this case.

## To discuss with the product and tech teams

1. Which deletion removes `IdBusiness` from a segment: the deletion of the segment, of its business, or both.
2. Whether a segment without `IdBusiness` is a normal transient state, or an anomaly when it lasts — segment `1513` was last updated on 2021-02-11 and segment `1596` on 2021-08-24.
3. Whether the segment settings docs should state the case, and in which resources: SegmentSettingsBilling only, where it was observed, or every segment settings resource, since the same segment record is behind all of them.
