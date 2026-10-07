# Review Checklists

Each section lists what to look for in a change, then **In this repo** items: places where the current code already gets that point wrong or only partly right, with file:line evidence. Use the second list to calibrate. If a change touches one of those spots, the review should say whether it improves or worsens it.

## Business logic / services
What to look for:
- Does every entry write validate *before* mutating (`validateEntryValues`, `src/lib/cms/store.ts:190-228`)?
- Does every successful write also produce its revision (`pushRevision`) and audit record (`recordAudit`)?
- Are lifecycle rules enforced in the store, not only in a route?

In this repo:
- No lifecycle function checks the entry's current status. `publishEntry` (`src/lib/cms/store.ts:380-399`) will publish a **deleted** entry: the status becomes `published` while `deletedAt` stays set, so the entry reappears in the public list. `updateEntry` (`350-378`) edits archived and deleted entries, and `unpublishEntry` (`401-415`) turns an archived entry back into a draft.
- `publishEntry` never calls `validateEntryValues`. An entry that no longer satisfies its content type, for example after a field became `required`, publishes anyway.
- `archiveEntry` (`432-444`) and `deleteEntry` (`417-430`) write an audit record but no revision, and they do not bump `version`. History cannot show who archived an entry or what it looked like at that point. `unpublishEntry` writes a revision but fires no webhook, unlike create, update, publish and delete.
- `deleteEntry` has no state guard, so deleting an already-deleted entry moves `deletedAt` forward.
- `restoreRevision` (`446-463`) is exported but unused, and it skips validation against the current schema.
- `deleteContentType` (`181-188`) leaves that type's entries orphaned in `store.entries`.

## API routes / controllers
What to look for:
- Is `requirePermission` called before the body is read or anything is mutated?
- Is the body shape checked at the route, and are errors mapped consistently (400 validation, 401 anonymous, 403 forbidden, 404 missing)?
- Does any route copy a request field into a role, a file path, or an `Object.assign`?

In this repo:
- `POST /api/admin/auth/register` (`src/app/api/admin/auth/register/route.ts:6-18`) is anonymous and passes `body.role` through unchanged. Anyone can create an `admin` account.
- `PATCH /api/admin/content-types/[uid]` hands the raw body to `updateContentType` (`src/app/api/admin/content-types/[uid]/route.ts:30-35`), which `Object.assign`s it (`store.ts:176`). That lets a request rewrite `uid` and `id`.
- `PUT /api/[uid]/[id]` with an unrecognized `?action=` silently performs a value update (`src/app/api/[uid]/[id]/route.ts:62-78`).
- `GET /api/[uid]/[id]` (`13-20`) has no visibility rule. It returns drafts, archived entries and soft-deleted entries to anonymous callers, while the list route at least defaults to `published`.
- An unknown content type is 404 on `GET /api/[uid]` but 400 on `POST /api/[uid]`, because `createEntry` returns it as an `{ error }`.

## Auth / permissions / security-sensitive paths
What to look for:
- Is the token-scope mapping specific enough for the action?
- Are reset tokens, session tokens and secrets hashed at rest, single-use and time-limited?
- Does any response or page reveal a secret?

In this repo:
- **Any request that sends `x-demo-role: admin` is treated as the admin user** (`src/lib/server/cms-api.ts:57-71`). The check is unconditional: no environment flag, no production switch. Every `requirePermission` guard in the app can be bypassed with one header. This is the most important finding in the snapshot, and the scope and RBAC findings below only start to matter once it is removed.
- Token scopes are checked by verb only (`cms-api.ts:85-97`). A `write` token therefore passes `contentTypes:delete`, which only the admin role holds (`src/lib/cms/rbac.ts:8`).
- `GET /api/[uid]?publicationState=preview` returns drafts and archived entries to anyone (`src/lib/cms/query.ts:73-77`). The route never resolves the caller (`src/app/api/[uid]/route.ts:6-13`).
- `POST /api/admin/auth/forgot-password` returns the reset token in its JSON body as `previewToken` (`store.ts:517`). Combined with `reset-password`, that is an anonymous takeover of any account whose email is known.
- `resetPassword` never checks `resetExpiresAt` (`store.ts:520-531`). The reset token is also stored in plaintext (`514`).
- Pages under `src/app/admin` have no session check. `src/app/admin/layout.tsx` just returns `children`, and the content pages show drafts and deleted entries straight from the store.
- The admin password is printed on `/` and `/setup` (`src/app/page.tsx:35-36`).
- Webhook "signatures" are the raw shared secret in a header (`store.ts:255`).
- `verifyPassword` compares with `===` (`src/lib/cms/security.ts:19`).

Done correctly here, as a model to copy:
- API tokens and sessions are stored only as SHA-256 hashes, and the plaintext is shown once (`store.ts:471-480`, `539-556`).
- Revoked and expired API tokens and expired sessions are rejected at lookup (`store.ts:570-582`, `673-684`).

## Async code / side effects
What to look for:
- What happens to the core write if a side effect fails or hangs?
- Are side effects awaited inside the request when they could be queued?

In this repo:
- `triggerWebhook` awaits each delivery sequentially inside the request (`store.ts:277-296`). The response waits on every subscriber's HTTP latency, and `fetch` has no timeout (`250-258`).
- A failed delivery gets a `nextAttemptAt` (`273`), but the only thing that reads it is a label on the admin dashboard (`src/app/admin/page.tsx:54`). Nothing retries.
- Webhook URLs are not restricted, so the server will POST to any host, including internal addresses (`createWebhook`, `584-598`). That is a server-side request forgery (SSRF) risk.
- Media uploads join the client file name into a disk path without sanitizing it (`store.ts:638-641`). A name containing `../` escapes `public/uploads`. There is also no size or MIME limit.

## Database schema and persistence logic
What to look for:
- Does a change assume the Prisma schema is live? It is not. Nothing imports a Prisma client.
- Which invariants would need a DB constraint once persistence exists?

In this repo:
- `uid` and `apiId` uniqueness exist only in the schema. At runtime, `createContentType` accepts duplicates, and the newest one shadows the old (`store.ts:102-105`, `160`).
- `version` increments are not compare-and-set. Once writes are async against a database, two concurrent updates to the same entry would both read version N.

## Frontend / UI
What to look for:
- Does a component assume a field (such as `title`) exists for every content type?
- Is a placeholder action presented as if it works?

In this repo:
- `EntryFormPreview` falls back to a read-only `<input>` for any field type it does not special-case (`src/components/content/entry-form-preview.tsx:43-54`). Its action buttons are not wired.

## Types, contracts, validation
What to look for:
- Is a TypeScript `Omit`/`Pick` being relied on as if it were runtime validation?
- Does a new permission string get both a grant (in `rbac.ts`) and a check (in a route)?

In this repo:
- `updateContentType`'s parameter type omits `uid`, but the route passes `any` JSON, so the omission enforces nothing.
- `coerceFieldValue` turns a missing `number` into `0` (`Number(null)`) and a missing `boolean` into `false` (`src/lib/cms/query.ts:167-172`), and it does this *before* the `required` check (`store.ts:198-204`). A required number or boolean field can therefore never fail as "required", and `Number("abc")` stores `NaN`.
- Editors are granted `webhooks:read` (`src/lib/cms/rbac.ts:36`), but no route checks it.

## Tests and coverage
What exists: nothing. This snapshot has no test files, no test runner in `package.json`, and no `test` script. The store is a `globalThis` singleton (`store.ts:65-82`), so a future suite must reset it between tests, for example by restoring a `structuredClone` of the seed data.

Highest-value first tests (each item is a known weakness above):
- `x-demo-role: admin` on a guarded route
- anonymous `publicationState=preview`, and anonymous `GET /api/[uid]/[id]` on a draft
- publish after delete
- auth routes (register, forgot-password, reset-password)
- token scope versus content-type routes
- the media upload path
- webhook failure and timeout behavior
- the unauthenticated admin pages
- `deleteEntry` and `archiveEntry` history
