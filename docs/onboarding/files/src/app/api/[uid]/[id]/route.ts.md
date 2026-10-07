# `src/app/api/[uid]/[id]/route.ts`

## What This File Is For
This file handles single-entry API requests for a dynamic content type. It is a dynamic API entry point for record-level operations.

## Why This File Matters
This file is worth studying because it shows how one route can represent multiple lifecycle operations on the same entity: read, update, publish, unpublish, archive, and delete. That makes it a good example of controller branching and workflow design.

## Key Exports / Main Units
- `GET`
  Returns one entry.
- `PUT`
  Either updates values or performs a lifecycle action depending on `?action=...`.
- `DELETE`
  Soft-deletes an entry.

## How It Works
`GET` (`[id]/route.ts:13-20`):
- returns the entry if it exists, whatever its status, to any caller (`18-19`). Drafts, archived entries and soft-deleted entries are all visible anonymously. Only a missing entry gives 404.

`PUT` (`22-79`) branches on `?action=`:
- `publish` requires `entries:publish` (`29-38`). `publishEntry` returns the entry or `null`. It never returns `{ error }`, so this branch can only produce 200 or 404.
- `unpublish` also requires `entries:publish` (`40-49`).
- `archive` requires `entries:archive` (`51-60`).
- no action: requires `entries:update`, needs `body.values`, and calls `updateEntry` (`62-78`). The store merges the patch over the existing values and validates the result.

`DELETE` (`81-94`) requires `entries:delete` and soft-deletes.

The route only picks the permission and maps `null` to 404 and `{ error }` to 400. It expects `store.ts` to own the lifecycle rules, but in this snapshot the store has none: every transition is accepted from every status.

## How It Connects To Other Files
- `store.ts`
  Supplies `getEntry`, `updateEntry`, `publishEntry`, `unpublishEntry`, `archiveEntry`, and `deleteEntry`.
- `cms-api.ts`
  Supplies permission enforcement and response helpers.
- Admin UI pages
  Would eventually call these lifecycle operations when the preview buttons become real actions.

## Important Design Choices
- Use `PUT` with `?action=` for lifecycle transitions
  This is pragmatic, but it mixes resource updates and state-machine actions in one handler.
- Keep state changes in the store
  The route only chooses which domain operation to run.
- Enforce different permissions per action
  That is a strong design instinct.

## Things A Junior Dev Should Notice
- `publish` and `unpublish` both reuse `entries:publish`.
- `archive` has its own permission.
- No transition is refused. `PUT ?action=publish` on a soft-deleted entry makes it `published` again, with `deletedAt` still set (`store.ts:380-399`). `unpublish` on an archived entry quietly turns it back into a draft.
- An unknown `action` value (for example `?action=pubilsh`) falls through to the ordinary update branch (`62`). It does not get a 400.
- A normal update path expects `body.values`; the action paths do not.

## Code Review Lens
Focus on:
- whether each action is protected by the right permission
- whether action branching remains understandable as more lifecycle transitions are added
- whether state transitions should reject illegal transitions instead of just overwriting status

Watch for:
- update logic being bypassed through an action branch
- version/timestamp inconsistency after new lifecycle changes
- ambiguous client behavior if multiple actions become possible
