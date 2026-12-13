# Changelog

Every release of SYCLONE CLOUD, newest first. Downloads and checksums are on the
[Releases](https://github.com/SyCLoNEwoRLD/SYCLONE-CLOUD/releases) page; how to update is in
[docs/operations.md](docs/operations.md).

## 1.0.3 — 2026-12-13

**Server and Mac program.** Update the server with `deploy/deploy.sh update`; on the Mac, run the
install command again, then `combind repair`.

- **Much faster downloads from the web app.** Downloading a folder (or many files) as a ZIP used
  to fetch every file separately, with two round trips across the world per file: a folder of
  thousands of small photos or documents could crawl at a few kilobytes a second. The web app now
  asks the server where up to 500 files are in a single request, reads neighbouring files from
  Google together, and keeps four reads going at once. Large single files are read up to 48 MiB
  ahead, and the pieces of a file spread over several Google accounts are fetched at the same time.
- Everything is still read straight from Google into your browser and decrypted there: the server
  never sees your file contents, and no download goes through it.
- The deployment scripts work beside other websites that sort after COMBIND's on the same server
  (for example a mail server's web interface). COMBIND's site only needs not to be the first one
  nginx reads; every other site's answers are still compared before and after each change and put
  back automatically on any difference.
- Security updates of components: the built-in SQLite database engine (CVE-2026-119375), and the
  `serde_json`, `url` and `rustix` libraries.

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
