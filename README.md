<p align="center">
  <img src="./hardening.jpg" alt="Docker Production Hardening" width="100%" />
</p>

# Docker Hardening Baseline

A minimal, production-ready `docker-compose.yml` baseline applying core container security controls out of the box.

## Included Controls
- `user: "101:101"` — Runs the process as a non-root user.
- `read_only: true` — Mounts the container root filesystem as read-only to prevent runtime tampering.
- `cap_drop: ["ALL"]` — Drops all default Linux capabilities, adding back only what is strictly required (`NET_BIND_SERVICE`).
- `no-new-privileges:true` — Blocks privilege escalation via `setuid`/`setgid` binaries.
- `tmpfs` — Provides isolated, in-memory writable paths for runtime cache and PID files.
- `pids_limit` & `memory` limits — Mitigates fork bombs and resource exhaustion DoS.

## Usage
```bash
docker compose up -d
```
