# Changelog

Every release of SYCLONE CLOUD, newest first. Downloads and checksums are on the
[Releases](https://github.com/SyCLoNEwoRLD/SYCLONE-CLOUD/releases) page; how to update is in
[docs/operations.md](docs/operations.md).

## 1.0.2 — 2026-11-05

**Server only.** Update the server with `deploy/deploy.sh update`; the Mac program is unchanged.

- The server was put through an adversarial security test. No critical, high or medium problem
  was found, and nothing exposed one user's data to another — see
  [docs/security-tested.md](docs/security-tested.md).
- Two small hardening changes from that test: the server no longer tells visitors who are not
  signed in its exact version, and it refuses requests that carry conflicting host information.

## 1.0.1 — 2026-11-04

**Mac program.** Run the install command again, then `combind repair`.

- Fixed: a file saved the "safe" way (written to a temporary file, then renamed over the
  original — how many editors and macOS's screenshot tool save) could be lost from the drive if
  the save came while the previous version was still being sent.
- A new file is no longer sent empty before the app has written into it.
- The app-data backup keeps going after an update of the program, checks itself every hour, and
  `combind status` says when a backup is overdue.
- One Mac keeps one backup folder, even when the Mac is renamed.
- `deploy/deploy.sh backup` keeps exactly one copy of the server's database, replaced only once
  the new copy checks out whole.
- New: [docs/privacy.md](docs/privacy.md) — what leaves your devices, where it goes, and how to
  check it yourself.

## 1.0.0 — 2026-10-24

The first release: your own iCloud-style drive for the Mac, built from the free storage of your
Google accounts — one end-to-end-encrypted pool, mounted in Finder, with a web app for any
browser and phone.
