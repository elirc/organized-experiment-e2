# `src/lib/cms/store.ts`

## What This File Is For
This file is the domain service layer and the only persistence layer the running app has: an in-memory object on `globalThis` (`store.ts:65-82`). Every API route and every admin page reads or mutates this object. `prisma/schema.prisma` is not used at runtime.

## Why This File Matters
Almost every behavior a user can observe passes through here: entry lifecycle, value validation, revisions, audit records, webhook deliveries, login sessions, password resets, API tokens and media writes. If you understand this file and `src/lib/server/cms-api.ts`, you understand the request path.

## Key Exports / Main Units
- Accessors: `getStoreSnapshot`, `getContentType`, `getEntry`, `listContentTypes`, `listAuditLogs`, `listApiTokens`, `listWebhooks`, `listWebhookDeliveries`, `listRevisions` (`store.ts:86-116`), and `listEntries` (`298-305`). Despite the names, the accessors return **live references** into the store, not copies. `listEntries` builds new projection objects, but each item's `attributes` still points at the entry's own `values` unless `fields=` is used (`query.ts:121-125`).
- Validation: the private `validateEntryValues` (`190-228`).
- Auth: `authenticateLocalUser`, `registerInvitedUser`, `requestPasswordReset`, `resetPassword` (`465-531`), `resolveApiToken` (`570-582`), `resolveSession` (`673-684`).
- Content model: `createContentType`, `updateContentType`, `deleteContentType` (`146-188`).
- Entry lifecycle: `createEntry`, `updateEntry`, `publishEntry`, `unpublishEntry`, `deleteEntry`, `archiveEntry` (`307-444`). `restoreRevision` (`446-463`) is exported, but no route or page calls it.
- Platform: `issueApiToken`, `revokeApiToken`, `createWebhook`, `testWebhook`, `createMediaAsset`, `recordAudit`.
- `canPerform` (`686-693`): maps a user id to `can(role, permission)` from `rbac.ts`.

## How It Works
`validateEntryValues` (`190-228`) walks `contentType.fields`, not the request. For each field it:
1. Takes `rawValues[field.name] ?? field.defaultValue ?? null` (`198`). An omitted field and an explicit `null` are treated the same, and both get the default.
2. Coerces the value with `coerceFieldValue` from `query.ts` (`199`).
3. Checks `required`, text `min`/`max`/`pattern`, and `enum` membership (`201-222`). Errors accumulate, and each field ends up in `coerced` (`224`).
Request keys that are not fields of the content type are silently dropped, because the loop never looks at them.

`createEntry` (`307-348`):
1. Resolve the content type by `uid` or `apiId` (`getContentType`, `102-105`). An unknown type returns `{ error: "Unknown content type." }`, which the route turns into a 400.
2. Validate (`318-321`). The `locale` argument is used as given and is never checked against `getLocales()`.
3. Insert a draft with `version: 1` (`323-340`), then `pushRevision` (`341`), `recordAudit` (`342-345`), and `await triggerWebhook("entry.created")` (`346`).

`updateEntry` (`350-378`) merges `{ ...entry.values, ...rawValues }` before validating (`362`), so omitted fields keep their old values. It has no status guard: archived and deleted entries can be edited.

`publishEntry` (`380-399`) sets `status = "published"` without any status check or validation. It will even "resurrect" a deleted entry, leaving `deletedAt` set. `unpublishEntry` (`401-415`) also has no guard and fires no webhook. `deleteEntry` (`417-430`) and `archiveEntry` (`432-444`) do not bump `version` or write a revision.

Webhooks: `triggerWebhook` (`277-296`) loops over matching active webhooks and **awaits each HTTP delivery in sequence inside the request**. `attemptWebhookDelivery` (`242-275`) sends the raw `webhook.secret` as the `x-northstar-signature` header (`255`) instead of an HMAC. On failure it computes `nextAttemptAt` with exponential backoff (`273`). Nothing ever reads that field to retry. The admin dashboard only displays it (`src/app/admin/page.tsx:54`).

## How It Connects To Other Files
- `demo-data.ts`: `seedStore` deep-clones every seed collection (`67-79`).
- `query.ts`: `applyEntryQuery` for `listEntries`, `coerceFieldValue` for validation, and `listResult` for `listMedia`.
- `security.ts`: password hashing and opaque-token hashing.
- `rbac.ts`: `can`, via `canPerform`.
- `src/lib/server/cms-api.ts`: calls `resolveApiToken`, `resolveSession` and `canPerform`.
- Admin pages under `src/app/admin`: call accessors directly, with no session check (see Code Review Lens).

## Important Design Choices
- **One module, many roles.** Repository, service, validation, policy and side-effect adapter all live here. That makes the module easy to trace, and also makes it the main refactor hotspot.
- **Validate before mutate, for create and update only.** Both build `values` first and return `{ error }` before touching the store. The lifecycle transitions skip validation entirely.
- **Process-local singleton.** The `globalThis.__northstarStore` trick (`65-82`) keeps the store alive across Next.js dev hot reloads. A restart still loses every write, and two server processes would each have their own store.

## Things A Junior Dev Should Notice
- No mutation is atomic with its side effects. In `createEntry`, the entry, revision and audit are committed before the webhook `await`. A slow webhook delays the HTTP response, but it cannot roll the write back.
- `createMediaAsset` (`628-671`) writes `path.join(process.cwd(), env.uploadDir, input.fileName)` (`638-641`), where `fileName` is the client-supplied multipart file name (`src/app/api/admin/media/route.ts:32`). Nothing rejects `../` segments, and there is no size or MIME limit.
- `resetPassword` (`520-531`) finds the user by token but never compares `resetExpiresAt` with the clock. `requestPasswordReset` (`508-518`) stores the reset token in plaintext on the user record and returns it as `previewToken`.
- `registerInvitedUser` (`483-506`) accepts whatever `role` the caller sends, and it sets `status: "active"` despite its name.
- `updateContentType` (`169-179`) uses `Object.assign(contentType, patch)`, where `patch` is the raw PATCH body. Its TypeScript type omits `uid`, but nothing enforces that at runtime, so a request can rename `uid` and orphan that type's entries.
- `deleteContentType` (`181-188`) leaves that type's entries in `store.entries`.
- `authenticateLocalUser` (`465-481`) and `resolveSession` (`673-684`) ignore `user.status`.

## Code Review Lens
Focus on:
- validate-then-mutate ordering in every new write path, including lifecycle transitions
- a status guard on every transition (publish, unpublish, archive, delete)
- whether a new write path also creates its revision and audit records (`archiveEntry` and `deleteEntry` create no revision)
- whether a new accessor hands live store objects to a caller that could mutate them
- any field taken from a request body that reaches `Object.assign`, a file path, or a role
