# Changelog

All notable changes to RegalPanel. Dates are UTC. This is a high-level summary; security entries describe what was fixed, not how to exploit it.

## 1.66.0 — 2027-01-02 — Stable version, amd64 and ARM
- **Stable version** for both processors: amd64 and 64-bit ARM.
- **General security audit of all the code.** Static analysis, known vulnerabilities, race detector and fuzzing on the panel and the license server; the whole test suite also ran for ARM. On a server with 560 accounts: 6,720 isolation checks, 0 failed; 264 addresses of the panel tried with the session of another customer, 0 answered.
- **Fixed (low):** programs of a customer could list folders that hold the names of other customers (databases, PHP sockets, system groups). Only names could be seen, never data. These lists are now closed.
- **Fixed:** if an update was interrupted and the panel went back, some websites could keep settings of the newer version. The version before now writes all of them again.
- Measured: update from 1.65.0 with 560 accounts, 2,110 requests to a website meanwhile, 0 failed.

## 1.65.0 — 2027-01-02 — Full SEO audit in the panel
- **New: SEO audit** (SEO & Speed → SEO audit). Reads up to 200 pages of a website from the server itself, makes more than 90 checks and gives seven marks: technical, content, titles and links, structured data, speed, readiness for AI, pictures. The findings come as a plan, most important first, with the exact pages and a **Repair** button where the server can do it.
- Repeats every week or month on request, compares with the audit before (solved, new, changed pages) and emails the owner if the score falls by 5 points or more.
- With a connected Google account it lists the searches where the website is close to the first page.
- **New: SEO tools.** Live preview of the Google result, a generator for structured data (JSON-LD) and for hreflang codes.
- The report can be downloaded as a page, and all pages as CSV.
- **ARM servers (64-bit):** a package of its own. Tested on Ubuntu 24.04 in an emulated ARM system: installation, a hosting account with PHP, a database and a mailbox, Node.js, and the SEO audit. OpenSearch now takes the ARM build there.
- Measured: 200 pages read and judged in under 3 seconds on a 2-core test server; 5,438 requests to a website during a panel update, 0 failed.

## 1.64.0 — 2027-01-02 — Switching the web server without a second restart
- **Fixed:** if the automatic check ran at the exact moment the web server was being switched, it restarted it once more and websites could answer with error 502 for almost a second. A round now waits for the change to finish.
- Before any automatic repair, the panel checks once more whether the problem is still there.
- When the certificate for webmail is renewed, the web server reads it again without stopping.

## 1.63.0 — 2027-01-02 — Less memory with many accounts
- **Fixed:** the automatic background check woke the PHP of every website at once. It now opens only a few sleeping websites each round and checks the rest without waking them. On a server with about 500 accounts, idle memory drops from several GB to about 1 GB.

## 1.62.0 — 2027-01-01 — Your logo with the Pro license
- With **Pro**, the panel's logo can be replaced with your company's (Appearance → Logo): in the panel, on the sign-in page and in the emails the panel sends. The name, colours and the rest of the brand stay in **Unlimited**.
- **Fixed:** after a move to a license without a brand, the old logo could still appear in the emails sent by the panel.

## 1.61.0 — 2027-01-01 — Faster Caddy and nginx + Apache
- PHP pages on **Caddy** answer **3.6×** faster and on **nginx + Apache 2.6×** faster (measured, 505 websites). Every website keeps its own connections to Apache for a moment; a connection never passes from one client to another, so isolation is unchanged.
- **Caddy:** a change to one website takes 3–4 seconds instead of more than 20, on a server with 505 websites.
- **Fixed:** with more than about 500 websites, nginx did not start after the server rebooted, because the system let it open only 1,024 files.
- Updating the panel uses far less of the processor when there are many clients.
- **Licenses:** your own brand in the panel (name, logo, colours) is now part of **Unlimited** only.

## 1.60.0 — 2027-01-01 — License limits
- The limits of the license are also checked when a subdomain gets a domain name of its own, and common endings such as `com.ro` cannot be added as a domain.
- After a move to a smaller license everything works for 7 days; then only deleting is possible until the server is within the limits. Websites, databases and email do not stop.

## 1.59.0 — 2027-01-01 — What the Free license includes
- The malware scanner, website builder, Cloudflare connection, SEO tools and Google Search Console / Analytics are now part of **Pro** and **Unlimited**. On **Free** they are hidden, refused by the server side, and nothing of them runs in the background.
- Websites already published with the builder stay online.

## 1.58.0 — 2027-01-01 — Free, Pro and Unlimited licenses; sender logos fixed
- **Free license**: EUR 0, does not expire, 5 customer accounts, 5 websites, 5 databases, 1 administrator. **Pro** (EUR 15.99/month) has 50 accounts and every feature; **Unlimited** (EUR 28.99/month) has no limits. Prices exclude VAT. See [pricing](https://www.regalpanel.net/pricing/).
- The limits are in the signed license and enforced by the panel's server side: the WAF, RegalMail, white label and custom RegalCage rules are refused on Free. Isolation between accounts is the same in every license.
- Fixed: sender logos in the webmail never appeared in 1.57.1 — the picture was requested outside the session address. They now show, with the site's icon as a fallback, and **only when DMARC passed**, so a forged sender never gets a brand's logo.

## 1.57.1 — 2027-01-01 — DNS TTL, webmail BIMI, security hardening
- DNS zone editor: TTL choices like Cloudflare (Auto, 1 min … 12 hr) plus **1 day**. "Auto" uses the zone's default TTL.
- Webmail now shows the **sender domain's BIMI logo** next to received mail — looked up and sanitized on the server, so the reader's IP is never exposed to the logo host.
- License server: a **parallel nulled/tamper watch** reads the activation log for copied/shared keys and scanners, emails the operator with full attribution (license, customer, IP, geo zone, machine), and auto-blocks clear scanners (a small WAF on the agent endpoints). It never auto-blocks a known customer.
- Hardening: the panel databases are no longer world-readable (0640, datadir 0750).
- Security self-audit on a test server: 0 critical/high; cross-tenant isolation confirmed from the API.

## 1.57.0 — 2027-01-01 — Stable: 1,000 accounts, Ubuntu 26.04
- **Stable release.** Code review of the panel and the license server, plus `go vet`, the full test suite, and `govulncheck`, all clean on both.
- Fixed: nginx would not start on Ubuntu 26.04 — nginx 1.25.1+ rejects the old `listen ... http2` directive; the panel now writes `http2 on;` on new nginx. After the fix nginx served all 1,000 sites.
- Measured on a 16 GB / 4-core server at **1,000 accounts**: 1,000 of 1,000 sites served on every web server (nginx, OpenLiteSpeed, Apache, Caddy), 0 failed; 720 isolation checks, 0 failures; idle ~3–3.4 GB. A panel update with 1,000 sites keeps client sites up (graceful reload); only the admin panel restarts briefly.
- License: confirmed a client cannot raise their own package or add servers — plan limits are inside the signed, machine-bound lease, server count is enforced server-side, and package/limit endpoints are admin/reseller only.

## 1.56.0 — 2027-01-01 — Scale: hundreds of accounts on one server
- Each client's PHP now starts on the first visit and sleeps when idle, so a server with hundreds of accounts starts on little memory instead of starting every service at once.
- Account creation stays fast even with hundreds of accounts on the server.
- On nginx, each client's service names (mail, webmail, panel) sit in one block to use less memory.
- Measured on an 8 GB server (memory shared with the test tooling): up to ~560 accounts; ~482 accounts idle on ~1.36 GB; first visit wakes PHP in ~1 s. 1,000–1,500 with heavy concurrent traffic needs more memory and was not measured.

## 1.55.0 — 2027-01-01 — Security review
- Updates: the installed panel now verifies the maker's signature (offline key), the program hashes, and the version/architecture **before anything from a package runs** — the license server alone is no longer enough to push code.
- Resellers: an already-open client session is closed when the reseller loses the client or the right to enter accounts.
- Website mail: an unusually written header could bypass the sender check — fixed.
- Webmail: per-mailbox limits on pending attachments; the "verified sender" mark is trusted only when this server made the check.
- Internal-address filtering unified across every request the panel makes to user-supplied addresses.

## 1.54.0 — 2026-12-31 — Email deliverability, applications, all languages
- One-click unsubscribe on bulk mail (Gmail/Yahoo requirement); BIMI logo checked from outside the server.
- One-click Laravel 13 and Mage-OS (community Magento); per-account OpenSearch search engine.
- Node.js/Python apps no longer receive a visitor-supplied IP in front of the real one.
- Complete translations in 38 languages, including the long help texts.
- Measured load test with 300 accounts on one server; findings fixed.

## 1.53.0 — 2026-12 — Measured tests, restore fixes, HTTP/3
- Restore that could stop halfway is fixed; rebuild onto an empty server hardened; recovery-key handling fixed.
- HTTP/3 via Cloudflare.
- All fixed SQL statements covered by an automatic test.

---

_Older versions added language coverage and incremental fixes. For the measured test results and the honest list of what has not been tested, see the [tests page](https://regalpanel.net/tests)._
