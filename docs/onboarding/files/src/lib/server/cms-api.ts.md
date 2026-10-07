# `src/lib/server/cms-api.ts`

## What This File Is For
This file provides route-layer server helpers: JSON response helpers, actor resolution, permission enforcement, and system metadata. It is a server-boundary helper module.

## Why This File Matters
This file teaches where HTTP concerns should stop and domain logic should begin. It also shows how this codebase distinguishes between authentication and authorization.

## Key Exports / Main Units
- `SESSION_COOKIE`
  The cookie name used for local session auth.
- `RequestActor`
  Union describing the kinds of callers the app recognizes.
- `json`, `notFound`, `badRequest`, `forbidden`, `unauthorized`
  Small response helpers to keep routes consistent.
- `resolveActor`
  Resolves the request as a user session, API token, or demo-role shortcut.
- `requirePermission`
  Enforces authorization for route handlers.
- `cmsMeta`
  Returns version/features/plugin metadata for system endpoints.

## How It Works
`resolveActor` (`cms-api.ts:36-74`) tries three sources in order and returns the first match:
1. `Authorization: Bearer <token>`. The token is hashed and looked up with `resolveApiToken` (`39`), which rejects revoked and expired tokens (`store.ts:570-582`). The result is `{ kind: "token", scopes, label }`.
2. The `northstar_session` cookie. `resolveSession` (`51`) rejects expired sessions. The result is `{ kind: "user", user }`.
3. `x-demo-role: admin` (`57-71`). This is **unconditional**: there is no environment flag and no production check, and `env.ts` is not even imported here. Any anonymous client that sends this one header becomes the admin user. (The canonical repo later gated this behind an opt-in, non-production flag. This snapshot predates that.)

An invalid bearer token does not fail the request. Resolution falls through to the cookie, then to anonymous (`null`).

`requirePermission` (`76-104`) returns either the actor or a ready-made `Response`. Callers check `actor instanceof Response`.
- No actor: 401 (`81-83`).
- Token actor: the permission's **verb** is mapped to a scope (`85-97`). `*:read` needs `read`. `create`, `update`, `delete`, `publish` and `archive` need `write`. `manage` scope allows everything. The domain half of the key (`entries`, `contentTypes`, `tokens`, ...) is ignored.
- User actor: `canPerform(user.id, permission)`, which uses the role table in `rbac.ts` (`99-101`). The demo actor's id is `user_admin`, so `canPerform` looks up the seeded admin and passes every check.

`cmsMeta` (`106-119`) feeds `GET /api/system/meta` and the plugin count on `src/app/page.tsx:54`.

## How It Connects To Other Files
- `store.ts`
  Supplies token/session resolution and role-permission checks.
- `rbac.ts`
  Is used indirectly through `canPerform`.
- Route handlers under `src/app/api`
  Use these helpers for most boundary behavior.
- `src/app/page.tsx` and `src/app/api/system/meta/route.ts`
  Read `cmsMeta`.

## Important Design Choices
- Keep auth helpers out of individual routes
  This avoids duplicated permission logic.
- Treat user sessions and API tokens as different actor kinds
  This makes it harder to accidentally blur their permissions.
- Provide small response helpers
  This keeps route handlers focused on control flow.

## Things A Junior Dev Should Notice
- `resolveActor` returning an actor is not enough; `requirePermission` still has to check what that actor is allowed to do.
- Token authorization is scope-based, not role-based.
- The `x-demo-role` shortcut is always on. It mints an admin actor with no password for any caller, which makes every other check in this file advisory. Removing it, or gating it behind an explicit non-production flag, is the first fix any review of this file should ask for.
- Because token checks look only at the verb, a `write`-scope token passes `contentTypes:create`, `contentTypes:update` and `contentTypes:delete`. Only admins have those as a role.
- Not every mutating route calls `requirePermission`. `src/app/api/admin/auth/register`, `forgot-password` and `reset-password` are anonymous by design, and the admin pages under `src/app/admin` never call `resolveActor` at all.

## Code Review Lens
Focus on:
- whether new routes consistently use `requirePermission`
- whether actor resolution order is intentional
- whether token-scope rules are too broad or too narrow (domain-blind verb mapping, `85-97`)

Watch for:
- adding convenience shortcuts that weaken the auth boundary
- returning different response shapes for similar errors
- expanding token powers without carefully reviewing scope mapping
