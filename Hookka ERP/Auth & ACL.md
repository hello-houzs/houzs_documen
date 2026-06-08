---
tags: [hookka, auth, acl, security]
updated: 2026-04-27
---

# Auth & ACL

> [!summary]
> Bearer-token auth backed by a `sessions` table. Permissions are a flat catalogue (e.g. `sales_orders.write`); roles are bags of permissions. Row-level scoping is by **organisation** — not by user — because the system is multi-tenant across HOOKKA INDUSTRIES and OHANA MARKETING (see [[Two Companies One System]]).

## Login flow

```mermaid
sequenceDiagram
    Browser->>Worker: POST /api/auth/login {email,password}
    Worker->>D1: SELECT users WHERE email
    Worker->>Worker: bcrypt.compare
    Worker->>D1: INSERT sessions {token, user_id, expires_at}
    Worker->>Browser: { token, user, permissions, organisations }
    Browser->>Browser: tokenStore.set(token)
    Browser->>Worker: GET /api/auth/bootstrap (Authorization: Bearer …)
    Worker->>Browser: full session payload
```

The token is a 32-byte hex string. It's stored in localStorage; logout deletes the row from `sessions`.

## Public routes

Three endpoints **don't** require a token:

| Path                          | Why public                                  |
| ----------------------------- | ------------------------------------------- |
| `POST /api/auth/login`        | Obvious                                     |
| `GET  /api/auth/bootstrap`    | Validates an existing token (no creds)      |
| `POST /api/auth/invite-accept`| Token from the invitation email             |

Plus — **outside `/api`** — the public tracker route at `/track/:code` (renders SO progress for a delivery code, no auth).

## Middleware

`backend/src/middleware/auth.ts`:

1. Read `Authorization: Bearer <token>`.
2. `SELECT * FROM sessions WHERE token = ? AND expires_at > now()`.
3. Join the user, the user's organisation memberships, and a flattened permission set.
4. Stash on `c.set('user', authed)` for downstream handlers.

The user object exposes:

```ts
type AuthedUser = {
  id: string;
  email: string;
  name: string;
  current_organisation_id: string;       // active org for scoping
  organisations: { id, name, role_id }[]; // for org-switcher UI
  permissions: Set<string>;              // flat
};
```

## Permission catalogue

Lives in `backend/src/services/permissions.ts`. Single flat list of strings — no nesting.

Examples:

```
auth.users.read         auth.users.write       auth.users.invite
sales_orders.read       sales_orders.write     sales_orders.confirm
production.read         production.write       production.print_cards
bom.read                bom.write
pricing.read            pricing.write
customers.read          customers.write
fabrics.read            fabrics.write
materials.read          materials.write
delivery.read           delivery.write         delivery.sign
settings.audit.read     settings.roles.write
```

`DEFAULT_ROLE_PERMISSIONS` ships built-in role bundles: `OWNER` (everything), `OPS_LEAD`, `SALES`, `STORE`, `WORKER`, `DRIVER`. New tenants seed with these; admins can clone + edit per-org.

## Server-side enforcement

Every mutation route gates on permission **before** touching the DB:

```ts
salesOrderRoutes.post(
  "/:id/cancel",
  requirePermission("sales_orders.write"),
  async (c) => {
    const so = await loadSoForOrg(c, c.req.param("id"));
    // …
  }
);
```

`requireAnyPermission([...])` is for routes that accept multiple roles (e.g. a worker dashboard endpoint accessible to both `WORKER` and `OPS_LEAD`).

## Client-side `can()`

Hides UI elements only. **Never** the source of truth.

```tsx
{can("sales_orders.write") && (
  <button onClick={handleCancel}>Cancel order</button>
)}
```

If a user finds a hidden URL, the server still rejects the call.

## Org scoping

The single most important ACL pattern in this codebase. Almost every list query is filtered by `organisation_id = ?` where `?` is the user's `current_organisation_id`.

Organisation switching:

- `POST /api/auth/switch-org { organisation_id }` — flips `sessions.current_organisation_id`
- The org-switcher in the Topbar refreshes the bootstrap payload
- Permissions are per-org: a user can be `OPS_LEAD` in HOOKKA and `SALES` in OHANA

See [[Multi-Org Isolation]] for the full story (including which tables *don't* scope, like users themselves).

## Invitations

`POST /api/auth/invite` creates a row in `invitations` with a one-time token. The email contains `https://app/accept-invite?token=…`. Accepting:

1. Validates the token + expiry.
2. Asks for a password.
3. Creates the user, attaches them to the inviting org with the inviting role.
4. Burns the token.

Token expiry: 7 days. Cron handler in `index.ts:scheduled` cleans up expired ones daily.

## Default dev credentials

```
email:    admin@hookka.my
password: HookkaAdmin123!
```

> [!danger] Rotate before any deployment
> Use Settings → Users → Reset Password, or `/api/users/:id/reset-password`.

See also: [[Multi-Org Isolation]] · [[Two Companies One System]] · [[Settings & Audit]]
