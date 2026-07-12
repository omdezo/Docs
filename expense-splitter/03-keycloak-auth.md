# Expense Splitter, Keycloak: Login and the Custom Theme

The biggest piece of new tech in the whole project. **Keycloak** is an open-source
identity provider. Think of it as a self-hosted Auth0: it owns the login screen,
the passwords, and the tokens. This page explains why I used it, how my server
works with it, and the custom branded theme I built for it (English + Arabic).

## Why hand login to someone else?

The spec asked for basic authentication. I went a step further and let Keycloak own
the whole identity problem. What I get out of that deal:

- **My server never sees or stores a password.** Keycloak handles credentials,
  hashing, lockouts after failed attempts, password resets. All problems I no
  longer have to solve.
- My server's only auth job is **checking tokens**. Every protected request comes
  with `Authorization: Bearer <JWT>`, and I verify the signature, the issuer, the
  audience, and the expiry.
- **Permissions stay mine.** Who is admin of which group, who is verified, who is
  the global admin: all of that lives in my own database.

One sentence to remember the split: **Keycloak answers "who are you?", my database
answers "what are you allowed to do?"**

## The realm, imported automatically

Keycloak's unit of configuration is called a **realm**. Mine is named
`expense-splitter`, lives in `keycloak/realm-export.json`, and gets imported
automatically on first boot (`start-dev --import-realm`). It contains:

- A **public client** called `expense-splitter-api` with direct access grants
  turned on. That's the OAuth2 password grant, which lets my server trade a
  username and password for tokens on the user's behalf.
- An **audience mapper**, so every access token carries
  `aud: expense-splitter-api`. Without it the audience check on my side would be
  pointless, because Keycloak tokens don't include a useful audience by default.
- Two **seed users**: `admin@expense-splitter.local` / `admin` (this one becomes
  the global admin) and `alice@expense-splitter.local` / `alice`.
- The theme settings (login, account, and email all point to my theme) and
  internationalization turned on for English and Arabic.

> A gotcha I learned the hard way: changes to the realm JSON only apply on a
> **fresh** import. To re-import you have to wipe Keycloak's database volume.

![Keycloak admin console](../assets/screenshots/expense-splitter/keycloak-admin-console.png)
*The expense-splitter realm in the Keycloak admin console.*

## Flow 1: checking tokens (the middleware)

Every protected route goes through `middleware/auth.go` and `middleware/jwt.go`.

### Getting the token out of the request

```go
raw, err := bearerToken(c.Request())      // strip "Bearer " from the header
identity, err := a.jwt.Validate(raw)      // the full validation
c.Set(identityContextKey, identity)       // save it for the handler
return next(c)
```

Handlers later call `middleware.GetIdentity(c)` to read the caller's identity
(subject, email, name) back out of the request context.

### Validating the JWT

`JWTValidator.Validate` runs four separate checks:

```go
// 1. Signature, against Keycloak's published signing keys (JWKS)
kf, err := v.keys()                                  // fetched lazily, then cached
token, err := v.parser.ParseWithClaims(raw, mc, kf.Keyfunc)

// 2. Only strong algorithms are accepted (set once at construction):
jwt.NewParser(jwt.WithValidMethods([]string{"RS256", "RS384", "RS512", "ES256", ...}))

// 3 + 4. Issuer and audience:
if _, ok := v.issuers[iss]; !ok { return ErrInvalidToken }
if v.cfg.Audience != "" && !audienceContains(mc["aud"], v.cfg.Audience) { ... }
```

The new ideas here:

- **JWKS** (JSON Web Key Set). Keycloak publishes its public signing keys at a
  known URL. The `keyfunc` library downloads and caches them, and handles key
  rotation for me. My server never holds a shared secret; it checks real
  signatures against public keys.
- **The algorithm allow-list** blocks the classic `alg: none` token trick and
  algorithm-confusion attacks.
- **Lazy key fetching.** The keys are downloaded on the first request, not at
  boot (guarded by a mutex). That's on purpose: Keycloak takes about a minute to
  boot, and this way my server doesn't care who starts first. If the keys can't
  be fetched the client gets a 503 ("provider unavailable"), which is a different
  thing from a 401 ("your token is bad").

### The issuer-mismatch problem (worth writing down)

This is a classic Docker + Keycloak trap. Inside the Compose network, Keycloak is
`http://keycloak:8080`. From my machine, it's `http://localhost:8081`. A token's
`iss` (issuer) field is the URL the *client* used to log in. But my server fetches
the signing keys over the *internal* address. If the code assumes "the issuer must
equal the URL I fetch keys from", every token gets rejected.

My fix: treat them as two independent settings.

```yaml
KEYCLOAK_JWKS_URL: http://keycloak:8080/realms/expense-splitter/protocol/openid-connect/certs
KEYCLOAK_ISSUERS:  http://localhost:8081/realms/expense-splitter,http://keycloak:8080/realms/expense-splitter
```

Keys always come from the internal address (always reachable), and the issuer
check accepts a **list** of trusted values, both the outside URL and the inside
one. That's why the env var is plural.

## Flow 2: my server calling Keycloak

Besides checking tokens, my server also makes calls **to** Keycloak
(`server/keycloak/client.go`), so API users never have to talk to Keycloak
directly:

### Login (the password grant)

`POST /auth/login` wraps Keycloak's token endpoint:

```go
form := url.Values{
	"grant_type": {"password"},
	"client_id":  {c.cfg.ClientID},
	"username":   {username},
	"password":   {password},
}
// POST {base}/realms/{realm}/protocol/openid-connect/token
```

The response (access token, refresh token, expiry) goes straight back to the
caller. Wrong credentials come back from Keycloak as a 401, which I turn into my
own clean error: `{"code":"unauthorized","message":"invalid email or password"}`.

### Register (the admin API)

`POST /auth/register` creates the user inside Keycloak using its admin REST API:

1. Get an admin token from the **master** realm (the `admin-cli` client with the
   bootstrap admin credentials).
2. `POST /admin/realms/expense-splitter/users` with the new user's JSON (enabled,
   permanent password, email marked verified).
3. Keycloak answers `201` with a `Location: .../users/<uuid>` header. That UUID is
   the user's **subject** (`sub`), and I immediately use it to create the matching
   row in my own `users` table.

One detail that cost me time: Keycloak's default user profile **requires both a
first and last name**. If you create a user without them, every later login fails
with "Account is not fully set up". So my client fills in fallbacks:

```go
if first == "" {
	if i := strings.Index(email, "@"); i > 0 { first = email[:i] }
}
if last == "" { last = first }
```

## Linking Keycloak users to my users table

My `users` table has a `keycloak_id` column that is unique but allowed to be empty
(migration 0002). The linking logic in `services/registration.go` handles three
cases, in order:

```go
// 1. Already linked? We're done.
switch p, err := s.principalByKeycloakID(ctx, id.Subject); ...

// 2. A row with this email exists but has no keycloak_id yet
//    (for example: the SEEDED admin). Claim it.
linked, err := qtx.LinkUserKeycloakID(ctx, ...)

// 3. Nothing exists at all: create a fresh users row.
created, err := qtx.CreateUser(ctx, ...)
```

Case 2 is the subtle one, and it's how the **default global admin** works. The
seeder (`./server seed`) inserts a users row with `is_global_admin = true` but no
`keycloak_id`, because it can't know it yet. The first time the admin logs in
through Keycloak and calls `POST /register`, their token's subject claims that
row. The SQL only matches `WHERE email = ... AND keycloak_id IS NULL`, so the
claim can only ever happen once. Nobody can steal an already-linked account.

## The custom theme: branding the login page

Keycloak serves its own login and account pages, so making them look like my app
means building a **theme**. Mine lives in `keycloak/themes/expense-splitter/` and
gets baked into a custom image:

```dockerfile
FROM quay.io/keycloak/keycloak:26.1
COPY themes/ /opt/keycloak/themes/
```

### CSS only, safe across upgrades

My login theme declares `parent=keycloak.v2`, meaning it **inherits** Keycloak's
modern login pages and only overrides colors and text. I didn't copy any template
files, so a Keycloak upgrade can't break my theme:

```properties
# theme.properties
parent=keycloak.v2
import=common/keycloak
styles=css/styles.css css/custom.css   # this list replaces the parent's, so re-list the base then add mine
locales=en,ar
```

The branding itself is about 50 lines of CSS that override PatternFly variables:

```css
:root {
  --es-brand: #2563eb;
  --es-brand-dark: #1e40af;
  --pf-v5-global--primary-color--100: var(--es-brand);
  --pf-v5-global--link--Color: var(--es-brand);
}
body.login-pf-page {
  background: linear-gradient(135deg, #eef2ff 0%, #e0f2fe 100%) !important;
}
```

Plus custom text in `messages_en.properties` and `messages_ar.properties`, like
"Sign in to Expense Splitter", with full **Arabic and right-to-left layout**. Add
`?ui_locales=ar` to any login URL to see it.

### The account-theme trap

One gotcha that cost me real time: the **account console** theme must use
`parent=keycloak.v3` (that's the React-based console). If you point it at the
login base (`keycloak.v2`), the console breaks with a 401. Login themes and
account themes have different required parents.

To see the themed login in a browser:
`http://localhost:8081/realms/expense-splitter/account` (it redirects you to the
branded sign-in page).

![Branded login page](../assets/screenshots/expense-splitter/keycloak-login-theme.png)
*The custom Keycloak login page (English).*

![Arabic RTL login](../assets/screenshots/expense-splitter/keycloak-login-ar.png)
*The same login with `?ui_locales=ar` (Arabic, RTL).*

## Trying it from the terminal

```bash
make kc-token          # fetches an access token with curl and prints it

TOKEN=$(make -s kc-token)
curl http://localhost:8080/me -H "Authorization: Bearer $TOKEN"
# {"subject":"...","email":"admin@expense-splitter.local","local_user":{...}}
```

Access tokens die after about 5 minutes. If you get `invalid token`, it usually
just means "log in again".

![GET /me with a token](../assets/screenshots/expense-splitter/me-endpoint.png)
*Fetching a token and calling `/me`.*
