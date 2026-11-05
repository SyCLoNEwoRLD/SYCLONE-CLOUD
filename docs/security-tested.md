# Attacked on purpose — what held

SYCLONE CLOUD was put through a hard, adversarial security test of its server (the *hub*) — the
part that stands on the public internet. Four independent testers attacked it at once, each from a
different angle, sending real requests and reading the responses. This page is the result: what
was thrown at it, what held, and the few small things worth tightening. No source code is shown —
only requests anyone can send and the answers the server gave, so you can repeat any of it
yourself.

## The headline

- **No critical, high, or medium problem was found.**
- **Nothing exposed a file, a file name, a key, a session, or one user's data to another** — the
  end-to-end-encryption boundary held under every probe.
- **60 distinct protections were confirmed by live request/response**, across sign-in, isolation,
  request-forgery, enumeration resistance, input handling, and rate-limiting.
- The ten things found were all **low** or **hardening** (defence-in-depth) — none of them lets
  anyone read your data. They are listed in full below; nothing is hidden.

The test ran against a throwaway copy with fake data and a fake Google, never a real server, so
no one's files were ever at risk during it.

## What was attacked

| Angle | What it tried |
|---|---|
| **Unauthenticated surface** | Every route hit with no sign-in; error and version leaks; header/Host tricks to confuse routing |
| **Sign-in, sessions, request-forgery, invitations** | Account-name guessing; driving the sign-in/two-factor state machine out of order; CSRF and cross-portal cookies; reusing and guessing invitation links |
| **Injection, traversal, parsing** | Reading files outside the web root; SQL metacharacters and overflows in every id; oversized and deeply nested bodies; header and content-type tricks |
| **Rate-limiting, lockout, resilience** | Forging the client address to dodge limits; brute-force and lockout behaviour; slow and large requests |

## What held (a sample of the 60)

Every one of these was confirmed by a real request:

**Nothing comes out without a valid sign-in.** Every protected route — your spaces, files, Google
accounts, the whole admin side — answers an unsigned request with `401`, never data. Asking for
space `1`, space `999999999`, or a nonsense id all give the *same* `401`: the server checks your
sign-in before it even looks at what you asked for, so there is no way to probe what exists.

**One user can't become another, and can't guess who exists.** Sign-in with a real name and with
a made-up name return byte-for-byte the same answer — there is no way to tell a real account from
a fake one. The same holds for password recovery. The sign-in and two-factor steps refuse to run
out of order, and asking for an "owner" invitation with no session is simply refused — the role
comes from the invitation on the server, never from the request.

**The two sites stay apart, and other sites can't drive them.** Each portal answers only to its
own address (a wrong one gets `421`); the admin API does not exist on the user site and vice
versa; forged `X-Forwarded-Host` / absolute-URL tricks cannot move a request across. Every
state-changing request must prove it came from the app itself (`403` otherwise), the server
answers no cross-origin preflight, and sends no CORS headers — a web page on another site cannot
make your browser act on your account.

**Bad input bounces off.** Path-traversal (`../`, encoded variants, absolute paths) cannot reach
the config or any file outside the web root. Every database query uses bound parameters — SQL
metacharacters in an id do nothing. An oversized body gets `413`; deeply nested JSON, junk
content-types and unknown fields get a clean `400`; no probe produced a `500` or a crash, and no
error ever revealed an internal detail or a stack trace.

**Guessing is throttled and can't be dodged by lying about your address.** Repeated bad sign-ins
lock out quickly (`429` with a wait that doubles); a `X-Forwarded-For` the server is told to
ignore cannot split the counters; invitation links are 256-bit random and never sent to the
server (they live in the part of the URL after `#`). Two-factor guessing needs the password first
and is then capped per account.

**Every response is locked down.** A strict Content-Security-Policy, `frame-ancestors 'none'`,
`nosniff`, `X-Frame-Options: DENY`, `no-referrer`, a tight Permissions-Policy, and no `Server`
header — on every response, errors included.

## Everything that was found (nothing hidden)

All ten are **low** or **hardening**. None reads, decrypts, or exposes your data.

| # | What | Level | Does it risk your data? |
|---|---|---|---|
| 1 | The sign-in page showed the exact version number to anyone | low | No — a fingerprinting aid only. **Fixed in 1.0.2:** the anonymous response no longer carries the build version. |
| 2 | A request with two `Host:` headers was accepted (first one used) instead of refused | hardening | No — the production front end rejects these already. **Fixed in 1.0.2:** the hub now refuses a duplicate-`Host` request (`421`) too. |
| 3 | A missing route answers `404` while a real-but-protected one answers `401` | hardening | No — the route list is already in the public web app; leaks no data. |
| 4 | The host check compares the name but not the port | hardening | No — intentional: the front end terminates TLS on `:443` and forwards to the hub, so the port in the `Host` is not the hub's; each portal is still a separate service answering only its own name. |
| 5–7 | Per-address rate-limit, per-client lockout and IP-blocking key on the address the front end reports | hardening | No — the shipped setup has the front end overwrite that address and the server refuse any non-local connection, so it can't be forged in practice. |
| 8–9 | A stranger can briefly lock *one* account name out of new-device sign-in by failing it many times | low | No — it's the flip side of brute-force protection (the account keeps working on its known devices); it never exposes anything. |
| 10 | Two minor name-guessing / counter edge cases reasoned from the code (not reproducible live) | hardening | No — noted for a future tightening. |

The two **1.0.2** fixes above were confirmed by re-running the attack afterwards: `/v1/meta`
no longer returns a `version`, and a request carrying two `Host:` headers now gets `421`.

## Check it yourself

Set up your own server (**[server guide](server.md)**), then from any computer — `cloud.…` is
your user site, `admin.…` your admin site:

```sh
# Protected data needs a sign-in — this returns 401, never your files:
curl -s -o /dev/null -w '%{http_code}\n' https://cloud.<your-host>/v1/spaces      # 401

# A real name and a made-up one give the identical answer (no account guessing):
curl -s -X POST https://cloud.<your-host>/v1/auth/login/start -H 'content-type: application/json' \
  -H 'x-combind-request: 1' -d '{"handle":"you","message":"x"}'
curl -s -X POST https://cloud.<your-host>/v1/auth/login/start -H 'content-type: application/json' \
  -H 'x-combind-request: 1' -d '{"handle":"nobody-xyz","message":"x"}'   # same 400, same body

# A page on another site can't act on your account (missing the app's own header → 403):
curl -s -o /dev/null -w '%{http_code}\n' -X POST https://cloud.<your-host>/v1/me   # 403

# The security headers on every response:
curl -s -D - -o /dev/null https://cloud.<your-host>/ | grep -i -E 'content-security|x-frame|referrer|permissions-policy'
```

## What this does and does not prove

- It shows how the server **behaves** from the outside, which is what an attacker on the internet
  sees. It is a behaviour test, not a line-by-line audit, and the program is not open source.
- It covers the **server**. Remember from **[Your data stays yours](privacy.md)**: the web app is
  served *by* your server, so whoever runs the server is trusted for the browser experience — on
  your own server that is you. The Mac program never runs code from the server, and your password
  and keys never leave your device.
- Found something we missed? Please report it privately — **[SECURITY.md](../SECURITY.md)**.
