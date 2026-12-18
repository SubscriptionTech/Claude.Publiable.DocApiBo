# TODO — Performance tips of the API Backoffice

## Explanation

The former API documentation website had a "Performance tips" section. Its tips were moved into the ProAbonoBO shared utility (`shared/ProAbonoBO`), in a new convention file, `shared/ProAbonoBO/specs/convention/performance.md`, one section per tip:

- **Page size** — `sizePage=1000` (default `10`, maximum `1000`) cuts the number of requests of an export.
- **Skipping the count** — `count=false` skips the computation of `TotalItems`; the script then paginates on `Count` and `SizePage`.
- **Skipping the links** — `links=false` skips generating the `Links` of the resources; the `next` link of a list is kept (confirmed by the user).
- **Fetching several resources by ID** — one list call with one `id` parameter per ID replaces one `GET` per resource.
- **Fetching only what changed** — `dateUpdateMin` returns only the resources updated on or after a date, for a synchronisation.

Other changes of the same work:

- `shared/ProAbonoBO/specs/convention/lists.md` — the `count` parameter, the `id` and `dateUpdateMin` filters, the `Links` field of the list envelope (`next`), and a note that `TotalItems` is not computed with `count=false`.
- `shared/ProAbonoBO/specs/convention/objects.md` — a list item carries the `self` link only; `links=false` skips the links of the resources and keeps `next`.
- `shared/ProAbonoBO/specs/convention/index.md` and `shared/ProAbonoBO/specs/index.md` — the new file is listed.
- `shared/ProAbonoBO/CLAUDE.md` — the "Write a script or make an API call" row of "Where to look" points to `performance.md` when a script reads many resources.

Facts the points below rely on:

- The former site stated each tip as valid on every list endpoint (`GET /{area}/{resource}`).
- On several list endpoints of the `platform` and `admin` resource areas, the resource docs state that an unknown query parameter is ignored without error: the list comes back unfiltered. No such statement exists for the `agent` resource area.
- No resource doc and no OpenAPI spec lists `count`, `links` or `id` as a query parameter.
- `shared/ProAbonoBO/specs/CLAUDE.md`: only items marked `Documented: yes` in the resource docs may appear in an OpenAPI spec.
- The former site gave a figure and an exception that no source of the submodule backs: a list request 33% to 200% longer when `TotalItems` is computed, and resources stored in a NoSQL database (`CustomerEvents`) that never return `TotalItems`.

## todo-1 — dateUpdateMin on agent lists

`performance.md` limits `dateUpdateMin` to the list endpoints whose query parameters list it. No main resource of the `agent` area lists it, so the "Fetching only what changed" tip applies to none of them today. A live call on each of their list endpoints settles which of them accept the filter.

Options:

1. Test each list endpoint of the `agent` area that does not list `dateUpdateMin`, and add the parameter row to each one that filters (Recommended): the tip then covers the resources a synchronisation reads most.
2. Keep the docs as they are: the tip stays limited to the list endpoints that document `dateUpdateMin` today.

### Context

- The former site stated that every resource can be filtered on `dateUpdateMin`.
- `shared/ProAbonoBO/resources/platform/gateway-request/gateway-request.list.md:10` states that this endpoint ignores `dateUpdateMin` without error and returns the whole list.
- In the `agent` area, only `feature.list.md` and `subscription-feature.list.md` list `dateUpdateMin`; `customer.list.md`, `subscription.list.md`, `invoice.list.md`, `offer.list.md` and `payment.list.md` do not.
- Test: `GET /Distribution/Customers?idBusiness=<id>&dateUpdateMin=<recent date>` — a filtered list means the filter is accepted, the whole list means it is ignored.
- Adding a parameter row to a resource doc also updates the agent OpenAPI spec (`shared/ProAbonoBO/open-api/CLAUDE.md`, General rule).

## todo-2 — id support on agent lists

`lists.md` and `performance.md` state that every list endpoint accepts `id`, as the former site did. An endpoint that ignores it returns the whole list instead of the requested resources, without error.

Options:

1. Test `id` on the list endpoints of the main `agent` resources, and keep the general statement if each one filters (Recommended): one call settles each endpoint, and a wrong statement makes a script read unrequested data.
2. Restrict `id` to the list endpoints whose query parameters list it, as for `dateUpdateMin`.
3. Keep the general statement without testing.

### Context

- Source of the statement: the former site, `GET /{area}/{resource}?id={id_1}&id={id_2}`.
- No resource doc lists `id` as a query parameter.
- On several `platform` and `admin` list endpoints, an unknown query parameter is ignored without error.
- Location: `shared/ProAbonoBO/specs/convention/lists.md:50`.

#### Before
```
| `id` | Filter by resource ID: repeat the parameter once per ID, …
```
#### After
##### 2
```
| `id` | Filter by resource ID — only on a list endpoint whose query parameters list it: repeat the parameter once per ID, …
```

## todo-3 — More IDs than sizePage

What a list call returns when it passes more `id` parameters than `sizePage` is not documented: either the first page holds `sizePage` resources and the rest follows on the next pages, or the API adapts the page size.

Options:

1. Tell the script to set `sizePage` to at least the number of IDs (Recommended): it holds whatever the API does, without a test.
2. Test a call with 11 IDs and no `sizePage`, then document the observed behaviour.
3. Keep the text as it is.

### Context

- Location: `shared/ProAbonoBO/specs/convention/performance.md:28`.
- The default `sizePage` is `10`, its maximum `1000` (`lists.md`, Pagination).
- The former site's sample passed 3 IDs without `sizePage` and got `"SizePage": 3`; it shows no case past 10 IDs.

#### Before
```
The response is a paginated list holding those resources.
```
#### After
##### 1
```
The response is a paginated list holding those resources: set `sizePage` to at least the number of IDs, so that a single page holds them all.
```

## todo-4 — Maximum number of IDs

Whether a list call accepts a maximum number of `id` parameters is not known. A limit can come from the API, or from the URL length the server accepts.

Options:

1. Ask the API team for the limit and document it in `performance.md` (Recommended): a script fetching many IDs needs it to split them into batches.
2. Leave the limit undocumented.

### Context

- Location: `shared/ProAbonoBO/specs/convention/performance.md`, section "Fetching several resources by ID" (line 26).
- Neither the former site nor the resource docs state a limit.

## todo-5 — Parameters in each endpoint doc

`count`, `links` and `id` are documented in the convention files only. The agent OpenAPI spec, and the website API reference generated from it, show a parameter only when the resource docs list it. The outcome of todo-2 decides whether `id` goes in every list doc.

Options:

1. Add `count`, `links` and `id` to each `*.list.md`, `links` to each `*.get.md`, then add them to each OpenAPI spec as shared `components/parameters`, and add `count=false` to the Pagination bullet of each `info.description` (Recommended): the resource docs already repeat `page` and `sizePage` in each list doc, and it is the only path to the OpenAPI specs.
2. Keep them in the convention files only: no OpenAPI spec and no generated API reference page shows them.

### Context

- `shared/ProAbonoBO/specs/CLAUDE.md`: only items marked `Documented: yes` in the resource docs may appear in an OpenAPI spec.
- `shared/ProAbonoBO/specs/convention/CLAUDE.md`: when a convention restated in `info.description` changes, that list is updated in each OpenAPI spec.
- The Pagination convention changed (`count`); the Pagination bullet of each `info.description` was left as is because of the first rule.
- Locations: `shared/ProAbonoBO/open-api/pa-bo-openapi-0.1.0.yaml:32` and `shared/ProAbonoBO/open-api/pa-bo-platform-openapi-0.1.0.yaml:34`.
- 33 `*.list.md` files exist under `shared/ProAbonoBO/resources/`.

#### Before
```
* **Pagination** — 1-based, through `page` and `sizePage`. `sizePage=0`
returns the total count only, without fetching any item.
```
#### After
##### 1
```
* **Pagination** — 1-based, through `page` and `sizePage`. `sizePage=0`
returns the total count only, without fetching any item; `count=false`
returns the items without computing the total count.
```

## todo-6 — TotalItems with count=false

What `TotalItems` holds when the request sets `count=false` is not known: the field can be absent, `null`, or `0`.

Options:

1. Absent.
2. `null`.
3. `0`.

### Context

- Location: `shared/ProAbonoBO/specs/convention/lists.md:34`.
- `performance.md:11` only tells the script not to read `TotalItems`, which holds in every case.
- One list call with `count=false` settles it.

#### Before
```
… Not computed when the request sets `count=false`. |
```
#### After
##### 1
```
… Absent when the request sets `count=false`. |
```
##### 2
```
… `null` when the request sets `count=false`. |
```
##### 3
```
… `0` when the request sets `count=false`: never read it as a count. |
```

## todo-7 — next link with count=false

Whether the `next` link of the list envelope is still present when the request sets `count=false` is not known.

Options:

1. `next` is kept: the script follows `next`, and a page without it is the last one.
2. `next` is removed: the script keeps paginating on `Count`, and the text stays.

### Context

- `next` is present when a next page exists: each list sample with more items than its page holds it, no sample whose page holds every item does (`lists.md:38`).
- The user confirmed that `links=false` does not remove `next`.
- Location: `shared/ProAbonoBO/specs/convention/performance.md:13`–`16`.

#### Before
```
Without `TotalItems`, the script paginates on `Count`:

- A page whose `Count` is lower than `SizePage` is the last one.
- While `Count` equals `SizePage`, the script requests the next page, which can hold no item.
```
#### After
##### 1
```
Without `TotalItems`, the script follows the `next` link of each page: a page without `next` is the last one.
```

## todo-8 — Status of an empty page

When the last page is full (`Count` equals `SizePage`), the script requests the next page, which holds no item. Whether the API then answers `204` or `200` with an empty `Items` is not known. Settle todo-7 first: if option 1 wins there, this text is deleted.

Options:

1. `204`.
2. `200` with an empty `Items`.

### Context

- Each `*.list.md` documents `204 — no result`, without stating whether a page past the last one counts as no result.
- Location: `shared/ProAbonoBO/specs/convention/performance.md:16`.
- Test: a list call with `page` set past the last page.

#### Before
```
- While `Count` equals `SizePage`, the script requests the next page, which can hold no item.
```
#### After
##### 1
```
- While `Count` equals `SizePage`, the script requests the next page, which can hold no item: the API then answers `204`.
```
##### 2
```
- While `Count` equals `SizePage`, the script requests the next page, which can hold no item: the API then answers `200` with an empty `Items`.
```

## todo-9 — Figure on the count cost

The former site stated that computing `TotalItems` adds between 33% and 200% to the duration of a list request. `performance.md` states it without figures.

Options:

1. Keep the wording without figures (Recommended): no source in the submodule backs them, and they vary with the table and the filters.
2. Restore the figures of the former site.

### Context

- Location: `shared/ProAbonoBO/specs/convention/performance.md:11`.
- Source of the figures: the former site only.

#### Before
```
Computing `TotalItems` lengthens a list request, the more so as the table is large and the filters complex.
```
#### After
##### 2
```
Computing `TotalItems` adds between 33% and 200% to the duration of a list request, the more so as the table is large and the filters complex.
```

## todo-10 — Resources without TotalItems

The former site stated that resources stored in a NoSQL database never return `TotalItems`, citing `CustomerEvents`. No resource named `CustomerEvents` exists under `shared/ProAbonoBO/resources/`, so the exception was left out. The same line is changed by todo-6.

Options:

1. No documented resource is in that case: the text stays.
2. Name the documented resources in that case.

### Context

- Every list sample in the resource docs holds `TotalItems`, including `log-tech.list.md` (`"TotalItems": 52211`).
- Settled by the API team, or by a list call per candidate resource.
- Location: `shared/ProAbonoBO/specs/convention/lists.md:34`.

#### Before
```
… Not computed when the request sets `count=false`. |
```
#### After
##### 2
```
… Not computed when the request sets `count=false`. Never returned by `<resource>.list`, whose data is stored in a NoSQL database. |
```

## todo-11 — PageEnvelope in each OpenAPI spec

The `PageEnvelope` schema has no `DateGenerated` and no `Links`, while `lists.md` and the list samples hold them.

Options:

1. Add `DateGenerated` and `Links` to each copy of `PageEnvelope` (Recommended): the generated API reference then shows every field of a list response.
2. Leave the schema as it is.

### Context

- Copies: `shared/ProAbonoBO/open-api/pa-bo-openapi-0.1.0.yaml:3540` (agent OpenAPI spec) and `shared/ProAbonoBO/open-api/pa-bo-platform-openapi-0.1.0.yaml:4270` (platform OpenAPI spec).
- `shared/ProAbonoBO/open-api/CLAUDE.md`, Shared components: a change to a shared component is applied to its copy in every other OpenAPI spec, in the same edit.
- A `Link` schema exists in each OpenAPI spec (`pa-bo-openapi-0.1.0.yaml:3478`, `pa-bo-platform-openapi-0.1.0.yaml:4219`).
- `DateGenerated` and `Links` are documented in `shared/ProAbonoBO/specs/convention/lists.md:37`–`38`.

#### Before
```
        TotalItems:
          type: integer
          description: Total number of items matching the request, across all pages.
```
#### After
##### 1
```
        TotalItems:
          type: integer
          description: Total number of items matching the request, across all pages.
        DateGenerated:
          type: string
          format: date-time
          description: Date and time the response was generated (ISO 8601, UTC).
        Links:
          type: array
          description: >-
            Links of the list. `next` holds the path of the next page, and is
            present when a next page exists.
          items:
            $ref: '#/components/schemas/Link'
```

## todo-12 — Performance page on the website

The website does not show the tips. Adding them takes a page spec under `specs/functional/pages/`, a row in `specs/pipeline/authoring.md`, then the page. The page restates the outcome of todo-1 to todo-10, so it comes after them.

Options:

1. Ask for a proposal of the page (Recommended): the former site had this section, and the website is the public documentation of the API Backoffice.
2. Keep the tips in the submodule only: Claude applies them in the scripts it writes, and readers of the website never see them.

### Context

- `specs/pipeline/authoring.md` lists the hand-written sections of the website: Introduction, Authentication, Concepts, Guides.
- `CLAUDE.md` of the project: the website and the local specs stay in sync, and a page spec in `specs/functional/pages/` is the sole source of its page.
