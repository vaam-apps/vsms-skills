# The human login flow, end to end

> **Corrected 2026-12-03, checked against vsms `aecdc9f`.** The console side of
> this flow is gone: vsms#445 (2026-10-27) deleted `middleware.ts`,
> `lib/{oidc,session,sso,sso-discovery}.ts`, `app/api/auth/*` and `app/login/*`,
> and the console now signs every request with a paired browser key
> (`vsms-console`). The gateway side (`POST /login`, the `authorization_code`
> grant) exists again only behind `human_login:` (VSA-4a); see the first section
> of `SKILL.md`. The steps below are history, kept so a reader of an old tree is
> not misled.

1. **`GET /login`** — middleware mints and encrypts a PKCE/state/nonce
   transaction into a short-lived cookie. It **must** happen in middleware:
   Next.js allows `cookies().set()` only in a Server Action, Route Handler or
   Middleware, never a plain Server Component render.
2. **The login page** — a plain `<form method="post">`, no client JS.
3. **`POST /api/auth/login`** — reads the txn cookie server-side and **never
   trusts the form** for `state` or `codeChallenge`. Calls the gateway's `POST
/login`. On success it redirects the **browser** to the returned URL — a
   genuine HTTP redirect, not a JSON response, so `state` is verified on a real
   callback.
4. **`GET /api/auth/callback`** — verifies `state` against the cookie, exchanges
   the code with the real `code_verifier`, and **verifies the `id_token`**:
   signature via the gateway's own JWKS, `iss`, `aud`, `exp`, and **`nonce`**.
   Then an encrypted session cookie.

**Single sign-on enters through the same transaction.** "Sign in with Keycloak"
(shown only when the gateway's discovery document carries
`vsms_sso_login_endpoint`) is a plain link to `GET /api/auth/sso`, which mints a
**fresh** `vsms_oidc_txn` on every click and redirects the browser to the
gateway's `GET /login/sso/start` instead of POSTing a password to `/login`.
Step 4 then runs unchanged — same `state` check, same `/token` exchange, same
`id_token` verification — with one addition: the callback route handles a
refusal arriving as `?error=...&state=...` **first**, verifying `state` against
the cookie (so a forged error link cannot clear someone's in-progress login)
and sending the browser to `/login?error=sso_failed` or `sso_unavailable`, both
deliberately generic. The password form is always present. See
`references/sso.md`.

Both cookies are `jose` JWE, `HttpOnly`, `Secure` in production, `SameSite=Lax`.

`frontends/apps/admin/lib/oidc.ts` is deliberately **Edge-and-Node-portable**
because `middleware.ts` runs on Edge and cannot opt into Node — if the two had
separate implementations they would silently drift.

## What the library gives you, and what it does not

`authkestra-op` supports `authorization_code` + PKCE fully: S256-only (it
rejects `plain`, and rejects a method with no challenge), exact `redirect_uri`
matching, and the matching verifier check at `/token`. All of it was already
exercised by the library's own tests before this deployment ran it.

What it does **not** give you: a login form, or any way to establish the
`Identity` that `handle_authorize` requires. That is the piece `POST /login`
supplies.

The in-memory authorization-code and refresh-token stores are the **right**
choice here, not a shortcut: one `serve` process, a code lives at most 60s, and
a lost refresh token on restart just forces a re-login.

## Provisioning

- `sms-gateway seed-console-client` registers the console's `OauthClient` with
  `tokenEndpointAuthMethod: none` — a public BFF client; PKCE is the protection,
  and no column could hold a shared secret anyway.
- `sms-gateway provision-user` creates a `User` + `UserCredential` and generates
  a random password, printed once. **There is deliberately no `--password`
  flag** — it would land in shell history and the process list, the exact
  exposure `--key-out` exists to avoid.
- **No migration seeds the six roles.** The first `owner` is bootstrapped by
  hand, the same bootstrapping problem the signing key has.

## Not wired up

- **Rate limiting on `/login` itself** — the class of gap already closed for
  `/token`. (The two SSO routes do have limiters; `/login` still does not.)
- **`lastLoginAt` is never stamped by the password path.** `schema.cstack`'s
  `User` comment says a successful login stamps it; `authenticate_user` does
  not, and nothing else on this path does. SSO sign-in stamps it (2026-10-19).
- **`Session.role` is stamped `""`** — the `id_token` carries no role claim by
  design. Cosmetic; never a security boundary.
- **Scope widening is now refused at `/authorize`.** A requested scope not in
  `client.scopes` is a hard `invalid_scope`; an older library version copied it
  verbatim into the token. The console's seeded scopes and requested scopes match
  exactly today — the next person seeding a narrower or differently-cased string
  will get a refusal that is the new code working, not a bug.
