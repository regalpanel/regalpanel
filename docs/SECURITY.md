# Security model

RegalPanel is built so that accounts are isolated, privileged actions are narrow and audited, and updates cannot be forged.

## Isolation between accounts

- One Linux user per account; nothing runs as a shared web user across clients.
- **RegalCage** uses systemd sandboxing, mount namespaces, a private `/tmp`, and seccomp to keep each account's files, processes, and secrets out of reach of the others.
- A built-in test (Security → RegalCage) runs from inside each account and checks that isolation holds. In our tests: 6,720 checks across 560 accounts, 0 failures.

## Least privilege

- The web panel (`rgpaneld`) runs unprivileged.
- Only `rgrootd` runs as root, and it exposes a fixed set of typed, validated operations — not a general command channel. Every operation is audited.

## Updates cannot be forged

- Every update package is signed by the maker with an offline key.
- The installed panel verifies that signature — plus hashes of the programs, and the version and architecture — **before anything from the package runs**. A package signed with any other key is refused and nothing changes.
- The license server alone is not enough to push code: even a compromised license server cannot install root code on panels.

## Other protections

- Two-factor authentication and passkeys for the panel.
- fail2ban and brute-force protection on the login and on services.
- A WAF (ModSecurity) in front of websites.
- Malware scanning and anti-tamper checks.
- "Login as" a client is fully audited, and the session ends if the client moves to another reseller or the reseller loses the right.

## What we have not done

- No independent/external security audit or penetration test yet. We say so plainly on the [tests page](https://regalpanel.net/tests) and welcome one.

## Reporting a problem

Email **support@regalpanel.net**. The address is also published at `/.well-known/security.txt` on every server.
