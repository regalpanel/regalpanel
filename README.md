<div align="center">

<img src="docs/img/regalpanel-logo.svg" alt="RegalPanel" width="120">

# RegalPanel

**A web hosting control panel for Linux VPS and dedicated servers — free for 5 accounts.**
Websites, email, DNS, SSL, databases, backup and WordPress, with resellers and WHMCS. An alternative to cPanel &amp; WHM, Plesk and DirectAdmin.

<a href="https://www.regalpanel.net">Website</a> ·
<a href="https://www.regalpanel.net/demo/">Live demo</a> ·
<a href="https://www.regalpanel.net/free-hosting-control-panel/">Free license</a> ·
<a href="https://www.regalpanel.net/docs/">Documentation</a> ·
<a href="https://www.regalpanel.net/tests/">Tests &amp; evidence</a> ·
<a href="docs/ARCHITECTURE.md">Architecture</a> ·
<a href="docs/SECURITY.md">Security</a>

![Made with Go](https://img.shields.io/badge/built_with-Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Platforms](https://img.shields.io/badge/Linux-Ubuntu_%7C_Debian_%7C_AlmaLinux_%7C_Rocky-1a2350?style=flat-square&logo=linux&logoColor=white)
![Web servers](https://img.shields.io/badge/web-nginx_%7C_Apache_%7C_OpenLiteSpeed_%7C_Caddy-0073e6?style=flat-square)
![Status](https://img.shields.io/badge/status-actively_developed-f5b70a?style=flat-square)

</div>

<p align="center">
  <img src="docs/img/en-admin-home.png" alt="RegalPanel admin dashboard" width="90%">
</p>

---

## What is RegalPanel?

**Official website: [www.regalpanel.net](https://www.regalpanel.net)**

RegalPanel turns a plain Linux server into a full hosting platform. From one clean web interface you create accounts, host websites, run databases, send and receive email, manage DNS, install applications, and take backups — with **every client fully separated from the others**.

It is written in Go, runs as a few small services, and is designed so that a single server can hold **hundreds of accounts** while idle memory stays low.

> 🔎 **We publish our own measured test results** — including the problems we found and fixed — instead of marketing claims. See [Tested, with numbers](#-tested-with-numbers) and the honest [What we have not tested yet](#-what-we-have-not-tested-yet).

---

## ✨ Highlights

| | |
|---|---|
| 🔒 **Isolation by design** | Every account runs as its own system user inside **RegalCage** — others' files, processes, and secrets are out of reach. |
| 🔁 **Four web servers** | nginx, Apache, OpenLiteSpeed, and Caddy — switch the whole server from the panel, without dropping a request. |
| ⚡ **Light at rest** | Each client's PHP starts on the first visit and sleeps when idle, so hundreds of accounts idle on little memory. |
| ✉️ **Inbox-ready email** | Postfix, Dovecot, and Rspamd with DKIM, SPF, DMARC, and BIMI — plus webmail and mailing lists. |
| 💾 **Backups you can trust** | Per-account backups and a full server rebuild from backup onto an empty machine. |
| ⚡ **One-click apps** | WordPress, Laravel, Mage-OS, Node.js, and Python. |
| 🛡️ **Signed updates** | An update installs only if it carries the maker's signature, verified on the panel before anything runs. |

---

## ✅ Requirements

| | |
|---|---|
| **Operating system** | Ubuntu 22.04 / 24.04 / 26.04 LTS, Debian 12 / 13, AlmaLinux or Rocky Linux 9 / 10 |
| **Architecture** | 64-bit: amd64 and ARM64 |
| **Server** | A clean install — don't pre-install Apache, MySQL, PHP, etc.; RegalPanel sets them up |
| **Access** | `root` over SSH, and one static IPv4 address |
| **DNS** | A hostname that points to the server (the installer checks it and can wait for DNS) |
| **License** | None needed to start: the installer activates [the Free license](https://www.regalpanel.net/free-hosting-control-panel/) by itself. For Pro and Unlimited, a license key |
| **Memory** | Runs on modest hardware; ~2 GB to try, **4 GB+** for real hosting, more as accounts grow |
| **Disk** | ~20 GB for the system, plus room for your accounts' data |

> These are practical guidelines, not a hard spec. How many accounts a server holds depends on how many are active at once — see [Tested, with numbers](#-tested-with-numbers).


---

## 💶 Licenses and pricing

| | **Free** | **Pro** | **Unlimited** |
|---|:---:|:---:|:---:|
| **Price per server** | **€0**, no expiry | **€15.99** / month | **€28.99** / month |
| Customer accounts | 5 | 50 | unlimited |
| Websites (domains) | 5 | unlimited | unlimited |
| Databases | 5 | unlimited | unlimited |
| Administrators and support staff | 1 | unlimited | unlimited |
| Web servers, PHP, Node.js, Python, WordPress, SSL | ✅ | ✅ | ✅ |
| Mail server, Roundcube webmail, DNS, DNSSEC | ✅ | ✅ | ✅ |
| Account isolation, firewall, encrypted backup | ✅ | ✅ | ✅ |
| Resellers, API, WHMCS module, migration | ✅ | ✅ | ✅ |
| RegalMail (our own webmail, calendar, contacts) | — | ✅ | ✅ |
| WAF (ModSecurity with OWASP rules) | — | ✅ | ✅ |
| Malware scanner | — | ✅ | ✅ |
| Website builder | — | ✅ | ✅ |
| Cloudflare connection | — | ✅ | ✅ |
| SEO tools, Google Search Console and Analytics | — | ✅ | ✅ |
| The panel with your company's logo | — | ✅ | ✅ |
| Your own brand in the panel (name, logo, colours) | — | — | ✅ |
| Custom RegalCage rules | — | ✅ | ✅ |

The Free license is tied to the server's IPv4 address, one per address, and is deleted automatically after 14 days without activity. Order [Pro](https://www.regalhost.eu/store/regalpanel-license/license-regalpanel-pro) or [Unlimited](https://www.regalhost.eu/store/regalpanel-license/license-regalpanel-unlimited). Full table: **[regalpanel.net/pricing](https://www.regalpanel.net/pricing/)**

---

## 🚀 Install in one command

On a clean Linux server, over SSH as **root**. **Free license, no key and no account:**

```bash
curl -fsSL https://license.regalhost.eu/install.sh | bash -s -- --free
```

**With a Pro or Unlimited key** (press Enter at the key for the Free license):

```bash
curl -fsSL https://license.regalhost.eu/install.sh | bash
```

The installer asks for the panel hostname and an email. It checks that the hostname points to the server, tells you exactly which DNS record is missing, and can wait for DNS to propagate. With no other answers it sets up **nginx, PHP 8.5/8.4/8.3, MariaDB, DNS, email + webmail, FTP, phpMyAdmin, Node.js and Python**. At the end it prints the panel address, the `admin` user, and a one-time password.

**Unattended install** (answers on the command line):

```bash
umask 077; echo YOUR-LICENSE-KEY > /root/license.txt
curl -fsSL https://license.regalhost.eu/install.sh | bash -s -- \
  --key-file=/root/license.txt --hostname=panel.your-domain.com --email=you@your-domain.com
```

| Option | What it does |
|---|---|
| `--web=nginx` | web server: `nginx`, `apache`, `hybrid` (nginx + Apache), or `caddy` |
| `--php=8.5,8.4` | PHP versions, newest first |
| `--minimal` | skip email, DNS, and FTP (add them later from the panel) |
| `--help` | all options |

> The installer verifies the panel's signature by itself. You can also verify the installer against the key published on a separate domain — see [Verify](https://www.regalpanel.net/verify-license/) and the [documentation](https://www.regalpanel.net/docs/).


---

## 📸 A look inside

### Switch the web server with one click
nginx, Apache, OpenLiteSpeed, or Caddy — the whole server changes over in seconds.

![Web server switch](docs/img/en-webserver-switch.png)

### Backups &amp; recovery
Per-account and whole-server backups; restore one account or rebuild a lost server.

![Backups](docs/img/en-backups.png)

### Webmail &amp; email
![Webmail](docs/img/en-webmail.png)

<table>
<tr>
<td width="50%"><strong>Automatic TLS</strong><br><img src="docs/img/en-autossl.png" alt="AutoSSL"></td>
<td width="50%"><strong>An account at a glance</strong><br><img src="docs/img/en-account.png" alt="Account"></td>
</tr>
<tr>
<td width="50%"><strong>Databases</strong><br><img src="docs/img/en-database-new.png" alt="New database"></td>
<td width="50%"><strong>Mail routing &amp; DNS</strong><br><img src="docs/img/en-mailrouting.png" alt="Mail routing"></td>
</tr>
<tr>
<td width="50%"><strong>Resellers</strong><br><img src="docs/img/en-resellers.png" alt="Resellers"></td>
<td width="50%"><strong>Signed updates</strong><br><img src="docs/img/en-updates.png" alt="Updates"></td>
</tr>
</table>

---

## 🧩 Features in depth

**Accounts &amp; isolation** — one Linux user per account; PHP, cron, and shell confined to the account's home. **RegalCage** (systemd sandboxing, mount namespaces, seccomp) keeps accounts apart, with a built-in test that verifies it from inside each account. **RegalLimits** caps CPU, memory, disk I/O, and processes per account.

**Websites &amp; PHP** — nginx / Apache / OpenLiteSpeed / Caddy, switchable; multiple PHP versions side by side and a different PHP **per folder**; a per-account PHP-FPM service started on demand; extension picker, Composer, Git deploys.

**Email** — Postfix + Dovecot + Rspamd; DKIM, SPF, DMARC, BIMI and DNSSEC set up automatically; webmail, mailing lists, one-click unsubscribe, autoresponders, sieve rules.

**DNS &amp; domains** — authoritative DNS (BIND), DNSSEC, subdomains, redirects, aliases; automatic TLS for the site and for `mail.`, `webmail.`, and `panel.` names.

**Databases** — MariaDB and PostgreSQL, phpMyAdmin and Adminer, per-account limits.

**Backups &amp; recovery** — per-account and whole-server backups (files, databases, mail, config); restore one account or rebuild a lost server; local and remote targets.

**Apps &amp; tools** — one-click WordPress, Laravel, Mage-OS, Node.js, Python; a website builder, file manager, Web Disk, SSH/SFTP, firewall, WAF (ModSecurity), and a WHMCS module.

**Billing &amp; automation (WHMCS)** — a WHMCS module provisions a hosting account automatically after checkout, then suspends, reactivates, changes the package, and terminates it on command. The client sees their tools right inside the WHMCS service page. Works with **WHMCS 7.0+** and needs no ionCube; set it up under **Integrations → API &amp; billing**.

**Security** — signed and verified updates, malware scanning, fail2ban, brute-force protection, anti-tamper checks, two-factor authentication, passkeys, and audited "login as".

---

## 🏗️ Architecture

RegalPanel runs as a few small services so the web side never holds root:

| Component | Role |
|---|---|
| `rgpaneld` | The web panel and API (admin, reseller, client). Runs unprivileged. |
| `rgrootd` | The privileged worker — a fixed set of typed, audited operations. No general command channel. |
| License server | Issues and verifies licenses and relays signed updates. |

**Supported:** Ubuntu 22.04 / 24.04 / 26.04, Debian 12 / 13, AlmaLinux / Rocky Linux 9 / 10 · **Architecture:** 64-bit: amd64 and ARM64. More in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## 📊 Tested, with numbers

Our **own** measurements on test machines — not an independent audit. Full detail, and how to repeat each test, on the [tests page](https://www.regalpanel.net/tests/).

**Security self-audit (our own, not a third party):** a read-only audit on a test server — code review plus automated checks of authorization, tenant isolation, TLS, the licensing, injection/traversal/SSRF, open-relay/open-resolver, and the kernel sandbox — found **0 critical or high issues**, and **cross-tenant isolation was confirmed from the API** (a logged-in client cannot read another account's data). A third-party audit is still **not** done.

**Scale (one 16 GB server, 4 cores — 1,000 accounts)**
- **1,000 of 1,000 websites served on every web server** (nginx, OpenLiteSpeed, Apache, Caddy), **0 failed**.
- **720 isolation checks, 0 failures** at 1,000 accounts.
- Idle at 1,000 accounts: **~3–3.4 GB**; at the peak, with all PHP awake at once, memory approaches the box's 16 GB — so the ceiling is how many clients are active at once, not how many exist.
- All four web servers isolate clients equally; the speed of each is in the table below.
- A panel update with 1,000 sites keeps the **client sites up** (configs are rewritten while the running server keeps serving, then a graceful reload); only the admin panel restarts for a few seconds.

**Web server speed (version 1.61.0, 2 cores, 8 GB, 505 websites)**

| PHP requests per second | Before 1.61.0 | Now |
|---|---:|---:|
| nginx | — | **1,844** |
| OpenLiteSpeed | — | **1,636** |
| nginx + Apache | 547 | **1,426** |
| Apache | 1,181 | **1,239** |
| Caddy | 301 | **1,071** |

Median of 3 runs, 0 failed; traffic on 20 websites, 20 requests at a time over kept connections, the test program on the same machine. With a new connection for every request: nginx 1,615, OpenLiteSpeed 1,318, nginx + Apache 1,204, Caddy 847, Apache 370. Do not compare with the 16 GB server above.

**Scale (one 8 GB server)**
- Up to **~560 accounts** created on a single 8 GB box (that also ran the test tooling).
- Idle memory stays low thanks to on-demand PHP: **~482 accounts idle on ~1.36 GB**; 550 on ~1.55 GB.
- First visit to a sleeping site wakes its PHP in **~1 s** (95% under 2.2 s).

**Reliability**
- Three panel updates in a row with sites live: **94,115 requests, 0 failed**.
- Panel stopped for 60 s: **25,204 requests served, 0 failed** (sites don't depend on the panel being up).

**Isolation &amp; recovery**
- **6,720 isolation checks** across 560 accounts (1.66.0), **0 failures**.
- A lost server rebuilt from backup onto an empty machine: **11 accounts in 116 s**, databases identical row by row.

**Code quality**
- Per-endpoint data-isolation tests; **41.2 M** fuzzing iterations with no crash in the shipped version; Go race detector clean; `govulncheck` finds none in our code.

---

## 🧭 What we have **not** tested yet

We keep this public on purpose.

- ✅ Our own full security audit passed on a test server (0 critical/high; cross-tenant isolation confirmed from the API). ❌ It has **not** yet been audited by an independent/third-party security firm.
- ❌ No same-hardware benchmark vs cPanel / Plesk / DirectAdmin — so we do **not** claim to be faster.
- ⏳ No measurement at 1,500 accounts, or large sites with many real concurrent visitors (1,000 accounts measured — see above).
- ⏳ No full migration of a real, complex cPanel account in this round.
- 🕒 No multi-year production history — the product is from 2026.

---

## 🔁 Coming from another panel

Accounts are moved over SSH or from backup files, with websites, databases, mailboxes, DNS, cron jobs and passwords.

- [cPanel alternative](https://www.regalpanel.net/cpanel-alternative/) and [what a cPanel license costs in 2027](https://www.regalpanel.net/cpanel-price/)
- [Plesk alternative](https://www.regalpanel.net/plesk-alternative/) · [DirectAdmin alternative](https://www.regalpanel.net/directadmin-alternative/)
- [CyberPanel alternative](https://www.regalpanel.net/cyberpanel-alternative/) · [HestiaCP alternative](https://www.regalpanel.net/hestiacp-alternative/) · [CloudPanel alternative](https://www.regalpanel.net/cloudpanel-alternative/) · [aaPanel alternative](https://www.regalpanel.net/aapanel-alternative/)
- [Side-by-side comparison of 8 panels](https://www.regalpanel.net/compare/)

---

## 📚 Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Security model](docs/SECURITY.md)
- [Changelog](CHANGELOG.md)
- [Tests &amp; evidence](https://www.regalpanel.net/tests/)

## 📬 Contact

Questions or a security report: **support@regalpanel.net** (also at `/.well-known/security.txt` on every server).
