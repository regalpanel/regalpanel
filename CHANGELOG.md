# Changelog

All notable changes to RegalPanel. Dates are UTC. This is a high-level summary; security entries describe what was fixed, not how to exploit it.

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
