# Your data stays yours

There is no service of ours behind SYCLONE CLOUD. Everything runs on what you own: your Mac,
your server, your Google accounts, and a Google OAuth client you create yourself. Nothing is ever
sent to us, the publishers — and you do not have to take our word for it: everything below can be
checked on your own machines.

## What reaches us

**Nothing.**

- There is no account with us, no sign-up with us and no licence key.
- No part — the Mac program, the server or the web app — has telemetry, analytics, crash
  reporting or update checks.
- GitHub is contacted only when you run the install or update command yourself, to download a
  release and its checksums. GitHub serves the files; we see only an anonymous download count per
  file, as on every GitHub project.

## Where each part connects — the complete list

| Part | Connects to | Why |
|---|---|---|
| Mac program (`combind`) | your server (`cloud.…`) | sign-in, the files tree, access to your Google accounts |
| | `www.googleapis.com` | reads and writes your encrypted pieces, with short-lived access your server grants |
| Web app, in the browser | your server | everything |
| | `www.googleapis.com` | uploads and downloads of encrypted pieces straight to Google |
| | `accounts.google.com` | only while you connect a Google account: Google's own sign-in page |
| Server (the hub) | `oauth2.googleapis.com`, `openidconnect.googleapis.com`, `www.googleapis.com` | your Google accounts, through your own OAuth client |
| Server (certbot) | Let's Encrypt | the free certificate for your two names |
| Install and update commands | `github.com`, `raw.githubusercontent.com`, `objects.githubusercontent.com` | the release and its checksums — only when you run them |
| nip.io names, if you use them | nip.io's name servers | turn `cloud.203-0-113-10.nip.io` into your server's address; nothing else goes there, and with your own domain not even that |

Whatever goes to Google is encrypted on your device first, contents and names alike: Google, your
server and we only ever see ciphertext.

## Check it yourself

**1. The web app can only talk to your server and Google — your browser enforces it.** Your
server sends a Content-Security-Policy with every page, and the browser refuses any connection
it does not list:

```sh
curl -s -D - -o /dev/null https://cloud.203-0-113-10.nip.io/ | grep -i content-security-policy
```

It shows `default-src 'self'` and `connect-src 'self' https://www.googleapis.com` — your server
and Google, nothing else. In the browser you can watch every request too: Developer Tools →
Network.

**2. The Mac program talks to your server and Google only.** While the drive runs:

```sh
lsof -nP -a -c combind -i TCP
```

You see `127.0.0.1` (Finder talking to the drive on your Mac), your server's address and, while
files move, Google's. For a lasting watch, a firewall app such as
[LuLu](https://objective-see.org/products/lulu.html) asks about every new connection.

**3. The server talks to Google only.** On the server:

```sh
ss -tnp | grep combind-hub
```

Apart from nginx on the loopback, every connection goes to Google, port 443.

**4. You run exactly the published program.** The install and update commands check every
download against the release's `SHA256SUMS`; by hand:

```sh
shasum -a 256 -c SHA256SUMS
```

So everyone runs the same files, and anyone can check any release as above.

## What only you hold

| | Where |
|---|---|
| Your password and your recovery key | only with you: the password never leaves your device (OPAQUE), not even to your own server |
| The hub key | `/var/lib/combind/hub.key`, made on your server when you install it |
| Your Google OAuth client and its secret | made by you in your Google account; only in `/etc/combind/hub.toml` on your server |
| Your files | encrypted, in your Google accounts |

## Whom you trust

- **Us, for what the programs do.** The source is not public, so the checks above show what the
  programs do rather than every line of them. Every release is published with its checksums and
  can be checked the same way by you or anyone.
- **Whoever runs the server, for the web app.** The web app comes from the server each time you
  open it, so whoever controls the server controls what it runs. On your own server that is you;
  on someone else's — a family member's — you trust them. The Mac program never runs anything
  from the server.
