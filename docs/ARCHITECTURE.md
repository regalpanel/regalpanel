# Architecture

RegalPanel is split into a few small services so that the part exposed to the web never holds root.

## Services

### `rgpaneld` — the panel and API
Serves the admin, reseller, and client interfaces and the HTTP API. It runs as an unprivileged user. It never changes the system directly; it asks the root worker to do so through a narrow internal channel.

### `rgrootd` — the privileged worker
The only component that runs as root. It exposes a fixed set of typed operations (create account, apply site, write mail, run backup, …). Each operation validates its input, does one job, and is audited. There is no general "run this command" entry point.

### License server
A separate service that issues and verifies licenses and relays signed update packages. A panel keeps working for a grace period if the license server is unreachable, and websites never depend on it.

## Why the split

- The web side is the most exposed, so it holds no privileges.
- Every privileged action is a named, validated operation, which keeps the attack surface small and every change auditable.
- A broken or compromised license server cannot push code to panels: updates are verified against an offline signing key on the panel itself before anything from a package runs.

## Per-account model

Each account is a Linux user. Its websites, PHP, cron jobs, and shell sessions all run as that user, inside **RegalCage**:

- systemd sandboxing (`ProtectHome`, `ProtectSystem`, `InaccessiblePaths`, …)
- mount namespaces and a private `/tmp`
- seccomp system-call filtering
- cgroup limits for CPU, memory, disk I/O, and process count (**RegalLimits**)

PHP runs as a per-account service that is socket-activated: it starts on the first request and is stopped again when idle, so hundreds of accounts cost little memory at rest.

## Supported platforms

- Ubuntu 24.04 LTS / 26.04 LTS
- AlmaLinux / Rocky Linux
- 64-bit: amd64 and ARM64
