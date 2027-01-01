<h1 align="center">RegalPanel</h1>

<p align="center"><strong>A modern web hosting control panel for Linux servers.</strong><br>
Fast, isolated by design, and built to run hundreds of accounts on one machine.</p>

<p align="center">
  Website: <a href="https://regalpanel.net">regalpanel.net</a> ·
  Tests &amp; evidence: <a href="https://regalpanel.net/tests">regalpanel.net/tests</a>
</p>

---

## What is RegalPanel?

RegalPanel is a control panel that turns a plain Linux server into a full hosting platform. From one clean web interface you create accounts, host websites, run databases, send and receive email, manage DNS, install applications, and take backups — each client fully separated from the others.

It is written in Go, runs as a small set of services, and is designed so that a single server can hold **hundreds of accounts** while idle memory stays low.

> RegalPanel is a young product (first released in 2026). We publish our own measured test results — including the problems we found and fixed — rather than marketing claims. See [Tested, with numbers](#tested-with-numbers) and the honest [What we have **not** tested yet](#what-we-have-not-tested-yet).

---

## Highlights

- **Isolation by design** — every account runs as its own system user inside *RegalCage*, with the files, processes, and secrets of other accounts out of reach.
- **Four web servers, switchable** — nginx, Apache, OpenLiteSpeed, and Caddy, changed from the panel without losing a single request in our tests.
- **Light at rest** — each client's PHP starts on the first visit and sleeps when idle, so a server with hundreds of accounts idles on little memory.
- **Email that reaches the inbox** — Postfix, Dovecot, and Rspamd with DKIM, SPF, DMARC, and BIMI, plus webmail and mailing lists.
- **Backups you can trust** — per-account backups and a full server rebuild from backup onto an empty machine.
- **One-click applications** — WordPress, Laravel, Mage-OS (community Magento), Node.js, and Python apps.
- **Signed, verified updates** — an update is installed only if it carries the maker's signature, checked on the panel before anything from the package runs.

---

## Features in depth

### Accounts &amp; isolation
- One Linux user per account; PHP, cron, and shell all confined to the account's own home.
- **RegalCage**: systemd sandboxing, mount namespaces, and seccomp keep accounts apart. A built-in test (Security → RegalCage) checks, from inside each account, that it cannot see others' files, processes, or secrets.
- **RegalLimits**: per-account CPU, memory, disk I/O, and process limits.

### Websites &amp; PHP
- nginx, Apache, OpenLiteSpeed, or Caddy — switch the whole server with one action.
- Multiple PHP versions side by side, and a different PHP version **per folder**.
- Each client gets their own PHP-FPM service, started on demand and stopped when idle.
- Per-account extension picker, Composer, Git deploys.

### Email
- Postfix + Dovecot + Rspamd, with spam filtering and greylisting.
- DKIM, SPF, DMARC, and BIMI set up automatically; DNSSEC for the zone.
- Webmail, mailing lists, one-click unsubscribe, autoresponders, sieve rules.

### DNS &amp; domains
- Authoritative DNS (BIND), DNSSEC, glue records, subdomains, redirects, aliases.
- Automatic TLS certificates for the website and for `mail.`, `webmail.`, and `panel.` names.

### Databases
- MariaDB and PostgreSQL, phpMyAdmin and Adminer, per-account limits.

### Backups &amp; recovery
- Per-account and whole-server backups (files, databases, mail, configuration).
- Restore a single account, or rebuild an entire lost server onto an empty machine.
- Local and remote backup targets.

### Applications &amp; tools
- One-click WordPress, Laravel, Mage-OS, Node.js, and Python.
- A website builder, a file manager, Web Disk, SSH/SFTP, a firewall, and a WAF (ModSecurity).
- A WHMCS module for automation.

### Security
- Signed updates, verified on the panel before anything runs.
- Malware scanning, fail2ban, brute-force protection, anti-tamper checks.
- Two-factor authentication, passkeys, login-as with full auditing.

---

## Architecture

RegalPanel runs as a few small services:

| Component | Role |
|---|---|
| `rgpaneld` | The web panel and API (admin, reseller, and client interfaces). |
| `rgrootd` | The privileged worker that applies system changes in confined, audited operations. |
| License server | A separate service that issues and verifies licenses and relays signed updates. |

The panel and the root worker are separate on purpose: the web side never holds root, and every privileged action goes through a narrow, audited channel.

**Supported systems:** Ubuntu 24.04 / 26.04 and AlmaLinux / Rocky Linux. **Architecture:** 64-bit (amd64).

---

## Tested, with numbers

These are **our own** measurements on test machines — not an independent audit. Full detail, and how to repeat each test yourself, is on the [tests page](https://regalpanel.net/tests).

**Scale (one 8 GB server):**
- Up to ~560 accounts created on a single 8 GB box (that also ran the test tooling).
- Idle memory stays low thanks to on-demand PHP: ~482 accounts idle on ~1.36 GB; 550 accounts on ~1.55 GB.
- First visit to a sleeping site wakes its PHP in about 1 second (95% under 2.2 s).

**Reliability:**
- Three panel updates in a row with sites live: 94,115 requests, 0 failed.
- Panel stopped completely for 60 seconds: 25,204 requests served, 0 failed (websites do not depend on the panel being up).
- License server unreachable: websites and panel kept working.

**Isolation &amp; recovery:**
- 3,528 isolation checks across 294 accounts, 0 failures.
- A lost server rebuilt from backup onto an empty machine: 11 accounts in 116 seconds; databases identical row by row.

**Code quality:**
- Automatic data-isolation tests: every panel endpoint requested with another client's IDs must refuse.
- Fuzzing of the parts that read outside data: 41.2 million iterations, no crash in the shipped version.
- Go race detector: clean. Known-vulnerability database (govulncheck): none in our code.

---

## What we have **not** tested yet

We keep this list public on purpose.

- No independent/external security audit or penetration test.
- No same-hardware benchmark against cPanel, Plesk, or DirectAdmin — so we do **not** claim to be faster than them.
- No measurement at 1,000–1,500 accounts with realistic concurrent traffic (needs a larger server; in progress).
- No full migration of a real, complex cPanel account in this round.
- No multi-year production history — the product is from 2026.

---

## Screenshots

> Add real screenshots of your panel here (dashboard, RegalCage isolation test, backups, email). Place images in `docs/img/` and reference them below.

| Dashboard | RegalCage isolation | Backups |
|---|---|---|
| `docs/img/dashboard.png` | `docs/img/regalcage.png` | `docs/img/backups.png` |

---

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Security model](docs/SECURITY.md)
- [Testing &amp; evidence](https://regalpanel.net/tests)

---

## Contact

Questions or a security report: **support@regalpanel.net**
(The security address is also published at `/.well-known/security.txt` on every server.)
