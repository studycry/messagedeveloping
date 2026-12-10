# Shared authentication

Status: active. This file defines the one login rule for every project in the
ecosystem. Each project must follow it. A project may add rules, but it may not
weaken these.

## 1. Model

- Exactly one owner per deployment. No usernames, no user records, no
  registration, no sharing.
- One password protects the whole site.
- Authentication does not add multi-user support. It is a lock, not an account
  system.
- Each deployment has its own password and its own secrets. Nothing is shared
  between deployments.

## 2. Password storage

- The password is stored only as a salted hash in the project secret
  `USER_PASSWORD_HASH`.
- The hash string carries its algorithm, parameters and salt, so any
  implementation can reproduce the comparison, for example:
  `pbkdf2$sha256$100000$<salt-base64>$<hash-base64>`.
- Plaintext passwords are never stored: not in the repository, not in the
  deployment config (for example `wrangler.toml`), not in the database, not in
  logs.
- The hash never leaves the server.

## 3. Sign-in

- HTTPS only.
- The password is sent once, at sign-in, and is never kept in the browser
  afterwards.
- The server compares the submitted password against the hash in constant time
  (`crypto.subtle.timingSafeEqual` in Workers, `timingSafeEqual` in Node). The
  comparison must not reveal how close a guess was.
- Every failed sign-in gives the same answer, whether the password was wrong or
  anything else went wrong. No session is issued.
- Sign-in is a POST request. It has no side effects other than setting the
  session cookie.

## 4. Session

- A successful sign-in returns a session cookie that is self-contained: an
  absolute expiry plus a signature the server can verify.
- Cookie value is `exp.signature`: `exp` is a Unix timestamp, and
  `signature = base64url(HMAC-SHA-256(key, exp))`.
- The key is derived from the password hash, not from a separate secret:
  `key = HKDF-SHA-256(USER_PASSWORD_HASH, info="session")`. A plain HMAC keyed
  with the hash string is also acceptable.
- There is no separate session secret and no session table. The password hash
  is the only key material.
- The password hash itself never appears in the cookie.
- The browser cannot forge, extend, or alter the cookie. Changing `exp`
  invalidates the signature.
- Every page request and every API request verifies the signature and the
  expiry on the server, before doing any work. Signatures are compared in
  constant time.
- On failure: a page request redirects to the login page, then returns to the
  requested page after a successful login. An API request returns 401.
- Hiding UI elements is not access control.
- Cookie flags: `HttpOnly`, `Secure`, `SameSite=Lax`. `Max-Age` matches `exp`.
- A session survives a page reload and expires on its own.
- Every browser that signs in receives its own cookie. Any number may exist at
  the same time, and the server keeps no record of them. Signing out clears
  only the cookie of the browser that signed out.
- Changing the password changes the key, so every existing session becomes
  invalid. This is the only revocation mechanism and the only way to log out
  everywhere.
- Signing out clears the cookie.

## 5. Extra verification (optional, per deployment)

- Additional verification is deployment-specific and lives in a file named
  `private-verify.md`.
- If that file does not exist, the password is the only check.
- If it exists, the implementation must follow it exactly.
- The file ships with the project and is deployment-neutral: it names no
  secret, and every secret it needs comes from the environment. A deployer may
  replace its contents for their own instance.
- Adding or changing it must not require changing routes. The check lives
  behind one function.
- The extra check runs before the password check. On rejection it issues no
  session, runs no password comparison, and reveals nothing about why.

## 6. Public routes

- Every page and every API route requires a session, except the login page, its
  assets, and the login endpoint.
- A project may declare extra public read-only routes, but only GET routes that
  never accept a write.
- Public routes must be listed in the project's `requirements.md`, so the
  exception is explicit and reviewable.

## 7. Rules

- R1. Exactly one owner. No usernames, no registration, no sharing.
- R2. Every page and API route requires a session, except the login page, its
  assets, the login endpoint, and routes declared public by the project.
- R3. An unauthenticated page request redirects to the login page and returns to
  the requested page after a successful login. An unauthenticated API request
  returns 401.
- R4. A session survives a page reload and expires on its own. Signing out ends
  it immediately.
- R5. A wrong password is rejected without revealing why, and without issuing a
  session.
- R6. Extra verification, when present, runs first and reveals nothing.
- R7. Sensitive work happens on the server. No secret is ever sent to the
  browser.

## 8. Must never happen

- A plaintext password in the repository, config, database, or logs.
- A session cookie the browser can forge, extend, or shorten the expiry of.
- A secret inside client-side code.
- A "logged in" flag in local storage or a query parameter.
- A write accepted from an unauthenticated request.

## 9. Per-deployment settings

These are chosen by each deployment. This file does not fix them.

- Session lifetime. Browsers cap cookie lifetime at about 400 days; longer
  values are silently shortened.
- Brute-force handling. If none is used, the password must be long and random,
  because it is the only lock and sessions last a long time.
- Password scope. One password per deployment by default. Sharing one password
  across deployments is single sign-on and needs a shared cookie domain or a
  central auth service.
- Each project records its chosen values in its own `requirements.md`.
