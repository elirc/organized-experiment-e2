# `src/lib/cms/query.ts`

## What This File Is For
This file handles list-query behavior for content entries. It is a query helper module.

## Why This File Matters
This file teaches how the app translates HTTP query parameters into data filtering, sorting, pagination, projection, and limited relation population. That is a common source of subtle bugs in real applications.

## Key Exports / Main Units
- `listResult`
  Builds the shared paginated list response shape.
- `applyEntryQuery`
  Main query pipeline for content list endpoints.
- `coerceFieldValue`
  Converts some user-provided values into field-type-aware representations.

## How It Works
`applyEntryQuery` (`query.ts:49-113`) runs this pipeline:
1. Normalize query input into `URLSearchParams` (`toMap`, `10-25`).
2. Read `locale`, `publicationState`, `page`, `pageSize`, `sort`, `fields` and `populate` (`55-61`). `page` and `pageSize` go through bare `Number()` with no validation or cap. `pageSize=0` makes `pageCount` `Infinity` (`45`), a non-numeric `page` yields `NaN` and an empty page, and `pageSize=100000` returns everything.
3. Keep only this content type's entries (`67`).
4. Apply locale filtering (`69-71`), then publication state (`73-77`). `preview` keeps every non-deleted status, including drafts and archived entries. Anything else keeps only `published`.
5. Apply `filters[field]=value` (`79-91`). Query strings are normalized with `normalizeValue` (`27-32`), so `"true"` becomes a boolean and `"10"` becomes a number. String-to-string comparison is a case-insensitive substring match.
6. Sort (`93-105`). The sort key is looked up with `sortField in left.values`, then on the entry record. There is no tie-break, and values are compared as strings, so `10` sorts before `9`. Because `in` also sees inherited keys, `sort=constructor` reads `Object` off the prototype instead of a field.
7. Count `total` **after** filtering and **before** slicing (`107-109`), so `meta.total` describes the filtered set.
8. Project (`selectFields`, `115-139`). Without `fields=`, `attributes` is the entry's own `values` object, not a copy (`125`). With `populate=*`, relation and media values are wrapped as `{ ref, type, target }` (`141-165`).

**Nobody decides whether a caller may use `preview`.** This file trusts the parameter, and `src/app/api/[uid]/route.ts:10-11` passes the raw search params through without resolving the caller. An anonymous `GET /api/article?publicationState=preview` therefore lists drafts and archived entries.

The important subtlety is that this file does not actually load related records. `populate=*` currently decorates values with reference metadata rather than fetching target objects.

## How It Connects To Other Files
- `store.ts`
  Calls `applyEntryQuery` from `listEntries` (`store.ts:298-305`), uses `coerceFieldValue` inside `validateEntryValues` (`store.ts:199`), and uses `listResult` for `listMedia` (`store.ts:626`).
- `contracts.ts`
  Supplies entry and content-type shapes.
- Public content routes
  Depend on the output structure this file returns.

## Important Design Choices
- Query logic is separate from route logic
  This keeps public API handlers small.
- Filtering is metadata-aware but still generic
  The same logic can work across multiple content types.
- Population is intentionally shallow
  That keeps the learning scaffold simpler, but also means "populate" is not full relation hydration.

## Things A Junior Dev Should Notice
- Default behavior shows only `published`. `preview` shows drafts and archived entries too, but never deleted ones.
- `populate=*` does not load related entries. It only labels the stored IDs.
- String filtering uses case-insensitive substring matching, not exact matching.
- Sorting can use either entry metadata fields or values inside `entry.values`.
- `coerceFieldValue` (`167-185`) lives here but is used on the **write** path by `store.ts:199`. It handles `number`, `boolean` and `json`; every other type passes through unchanged. `number` is a bare `Number(value)`, so `null` becomes `0` and `"abc"` becomes `NaN`, and neither is rejected. A JSON string that fails to parse is silently kept as the raw string (`175-178`). It does not raise a field error.
- Filters can name any key, including keys that are not fields of the content type. `filters[secret]=x` simply matches nothing; it is not rejected.

## Code Review Lens
Focus on:
- correctness of filter semantics
- consistency between documented API behavior and actual query behavior
- whether pagination and sorting remain deterministic enough for clients

Watch for:
- filters that work for strings but not booleans or numbers
- route parameters being passed through without validation
- `populate` or `fields` options exposing more than intended
