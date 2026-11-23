# Backend Deployment Guide

**Audience:** infrastructure / operations teams deploying and running the Strata Multisig backend.

This guide covers what the orchestrator backend needs, how to configure it, how to stand up a test environment, and what changes for a production deployment. For the HTTP contract see the [API Reference](./api-reference.md); for system design see the [Architecture Overview](./architecture-overview.md).

## 1. What you are deploying

The **orchestrator** is a stateless-ish Rust (Axum) HTTP service. Its only job is off-chain coordination: signers create proposals, submit signatures, and coordinate who broadcasts. It **never holds keys and never broadcasts transactions** — signing happens on hardware wallets and broadcasting happens in the desktop app. If the orchestrator is unavailable, signers can still aggregate signatures and broadcast manually.

```
 Desktop app (each signer)
        │  HTTPS  /api/v1
        ▼
 ┌──────────────┐   JSON-RPC   ┌─────────────────────┐   RPC + ZMQ   ┌──────────────┐
 │ Orchestrator │ ───────────▶ │ ASM runner          │ ────────────▶ │ Bitcoin Core │
 │  :3000       │              │ (strata-asm-runner) │               │ -txindex=1   │
 └──────┬───────┘   RPC        │  :8080              │               └──────────────┘
        │  ─────────────────────────────────────────────────────────────▶ ▲
        ▼                                                                 
 ┌──────────────┐
 │ PostgreSQL   │  durable proposal storage
 └──────────────┘
```

| Component | Required | Role |
|-----------|----------|------|
| **Orchestrator** (`orchestrator-be`, binary `server`) | Yes | HTTP API on port 3000 (`/api/v1`) |
| **PostgreSQL** (15+) | Yes for any shared/persistent environment | Stores proposals, signatures, broadcast attempts. Without it the service falls back to in-memory storage and loses everything on restart |
| **ASM runner** (`strata-asm-runner`, from the `asm` git submodule) | Yes | Source of truth for authority membership (who may sign for which authority) and on-chain governance state |
| **Bitcoin Core** | Yes | Used by the orchestrator for readiness, activation heights, and confirming which commit/reveal pair was mined. **Must run with `-txindex=1`** and ZMQ `hashblock` enabled for the ASM runner |
| **Electrs** | Desktop app only | Esplora/Electrum indexer the desktop wallet uses. Not used by the orchestrator |

### Operational characteristics

- **Run a single replica.** Auth challenges and bearer sessions are held in process memory. Multiple replicas behind a load balancer would reject sessions issued by another instance. A restart signs everyone out (they sign in again with their wallet; proposals are unaffected because they live in Postgres).
- **No background workers.** On-chain state (enactment, confirmations) is reconciled on demand when proposals are read, so there is no scheduler to run.
- **Migrations run automatically at startup** (embedded in the binary via `sqlx::migrate!`). The DB user therefore needs DDL rights on its schema. Migrations are forward-only.
- **CORS is open** (`allow_origin: *`) because the client is a desktop app, not a website. Access control is the bearer session, not origin.
- **No built-in TLS or rate limiting.** Terminate TLS and apply any rate limits at a reverse proxy / load balancer.

## 2. Configuration

All configuration is via environment variables (a `.env` file in the working directory is also read). Template: [`orchestrator-be/.env.example`](../../orchestrator-be/.env.example).

| Variable | Default | Required | Notes |
|----------|---------|----------|-------|
| `SERVER_HOST` | `127.0.0.1` | — | Use `0.0.0.0` in containers (the Dockerfile sets this) |
| `SERVER_PORT` | `3000` | — | |
| `DATABASE_URL` | unset → in-memory | Yes (shared envs) | `postgres://user:pass@host:5432/db?sslmode=require` |
| `ORCHESTRATOR_PROFILE` | unset | Recommended | Set to `production` to make the service **refuse to start** without `DATABASE_URL` (prevents silently running in-memory) |
| `STRATA_ADMIN_STATE_RPC_URL` | `http://127.0.0.1:8080` | Yes | ASM runner JSON-RPC endpoint |
| `BITCOIN_RPC_URL` | `http://127.0.0.1:18443` | Yes | Bitcoin Core RPC |
| `BITCOIN_RPC_USER` / `BITCOIN_RPC_PASS` | `rpcuser` / `rpcpass` | Yes | Use real credentials outside local dev |
| `BITCOIN_NETWORK` | `regtest` | Yes | One of `bitcoin`, `testnet`, `signet`, `regtest`. Must match the node and the ASM params |
| `PROPOSAL_EXPIRY_DAYS` | `7` | — | Off-chain expiry window for proposals that are not broadcast |
| `AUTH_CHALLENGE_TTL_MS` | `120000` (2 min) | — | Lifetime of a sign-in challenge |
| `AUTH_SESSION_TTL_MS` | `86400000` (24 h) | — | Bearer session lifetime |
| `RUST_LOG` | `info` | — | Log filter, e.g. `info`, `debug`, `orchestrator_be=debug,tower_http=info` |

The orchestrator rejects `mock://` ASM URLs in release builds, so a misconfiguration cannot bypass on-chain authorization checks.

## 3. Health checks

| Endpoint | Use as | Behaviour |
|----------|--------|-----------|
| `GET /api/v1/health` | Liveness probe | `200 {"status":"ok"}` while the process is up |
| `GET /api/v1/ready` | Readiness probe | `200 {"status":"ready"}` if Bitcoin Core RPC answers; `503` otherwise. It does **not** check the ASM runner or Postgres (Postgres is checked at startup — the service exits if it cannot connect or migrate) |

To verify the ASM runner directly:

```bash
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"strata_asm_getStatus","id":1}' http://<asm-host>:8080/
```

At startup the orchestrator logs whether the Bitcoin node has a transaction index:

| Log line | Meaning / action |
|----------|------------------|
| `bitcoin node keeps a transaction index (-txindex)` | OK |
| `WARN ... still building its transaction index` | Node is syncing its index; confirmation checks for proposals with multiple broadcast attempts are degraded until it finishes |
| `ERROR ... runs without -txindex` | Restart `bitcoind` with `-txindex=1` (requires reindex) |

## 4. Standing up a test environment

The repository ships a Docker Compose stack in [`staging/`](../../staging/) that builds and runs Bitcoin Core (regtest), Electrs, the ASM runner, the orchestrator, and a small regtest helper API (mine blocks / faucet). This is the fastest way to get a working test server.

**Host:** any Linux VM with Docker + Compose plugin; 2 vCPU / 4 GB RAM / 30 GB disk is enough for regtest. First build takes ~10 minutes (Rust compile). The repository has a git submodule (`asm`, from `alpenlabs/asm`), so clone with submodules.

```bash
git clone --recurse-submodules https://github.com/wakeuplabs-io/alpen-multisig.git
cd alpen-multisig
```

Two variants:

| File | Postgres | When to use |
|------|----------|-------------|
| `staging/docker-compose.local.yml` | Bundled `postgres:15` container | Self-contained test server — **recommended to start** |
| `staging/docker-compose.yml` | External (e.g. managed Postgres) via `DATABASE_URL` | When you already have a database |

**Self-contained:**

```bash
docker compose -f staging/docker-compose.local.yml up -d --build
docker compose -f staging/docker-compose.local.yml ps          # all services healthy
curl http://localhost:3000/api/v1/health
curl http://localhost:3000/api/v1/ready
```

**External Postgres:**

```bash
cp staging/.env.example staging/.env    # set DATABASE_URL; staging/.env is git-ignored
docker compose -f staging/docker-compose.yml up -d --build
```

On first start the Bitcoin container mines 101 regtest blocks and the ASM container generates its genesis params from block 101; subsequent restarts reuse the Docker volumes. `docker compose ... down -v` wipes the chain and starts fresh.

| Port | Service | Expose to |
|------|---------|-----------|
| 3000 | Orchestrator API | Testers' desktop apps (ideally via HTTPS proxy) |
| 60401 | Electrs | Testers' desktop apps (wallet balance / UTXOs) |
| 18443 | Bitcoin RPC | Testers' desktop apps (broadcast) — restrict by IP |
| 3001 | regtest helper API (mine / faucet) | Testers only — restrict by IP |
| 8080 | ASM RPC | Internal only (orchestrator); restrict by IP if exposed |
| 5432 | Postgres (local variant) | Not published |

> **The staging stack uses fixed development credentials** (`user`/`password` for Bitcoin RPC) and a regtest chain with test signer sets in [`staging/asm-params.template.json`](../../staging/asm-params.template.json). It is for testing only. Restrict all ports to trusted IPs in your firewall / security group.

**Pointing the desktop app at the server:** the orchestrator URL can be set per user in the app's node settings (it overrides the build-time default `VITE_ORCHESTRATOR_BASE_URL`). Use `http(s)://<host>:3000/api/v1`. The Bitcoin RPC and Electrs endpoints are configured the same way.

## 5. Production deployment

The staging images are **not** production artifacts (the ASM image embeds regtest config). For production:

### Orchestrator

- Build with [`orchestrator-be/Dockerfile`](../../orchestrator-be/Dockerfile) from the repository root:
  ```bash
  docker build -f orchestrator-be/Dockerfile -t strata-multisig-orchestrator:<version> .
  ```
  Build from a release tag. The Rust toolchain is pinned in `rust-toolchain.toml`.
- Set `ORCHESTRATOR_PROFILE=production`, real `DATABASE_URL`, real Bitcoin RPC credentials, and `BITCOIN_NETWORK` to the target network.
- Run exactly one instance, with a restart policy. Put it behind a TLS-terminating reverse proxy; only `/api/v1/*` needs to be reachable by signers.
- Supply secrets (`DATABASE_URL`, `BITCOIN_RPC_PASS`) from your secret manager — never commit them.

### PostgreSQL

- Managed Postgres 15+ is fine. Data volume is small (one row per proposal, signature and broadcast attempt).
- Enable automated backups / point-in-time recovery. Proposals in flight (collected signatures not yet broadcast) exist only here.
- The orchestrator opens up to 10 connections.

### Bitcoin Core

- Full node on the target network with `-txindex=1`, `-server=1`, and `-zmqpubhashblock=tcp://<addr>:28332` (consumed by the ASM runner).
- RPC bound to the private network only, with strong credentials or `rpcauth`.
- Mainnet with `txindex` needs roughly 1 TB of disk; allow time for initial sync.

### ASM runner

- Build `strata-asm-runner` from the `asm` submodule at the commit pinned in this repository.
- It needs a config file (RPC bind, data paths, Bitcoin RPC + ZMQ endpoints) and a **params file for the target network** (anchor block, governance signer sets and thresholds, confirmation depths). The staging files [`asm-config-regtest.toml`](../../staging/asm-config-regtest.toml) and [`asm-params.template.json`](../../staging/asm-params.template.json) show the shape; production values (real signer sets, anchor block) must come from Alpen.
- Persist its data directory (`asm_path`, `moho_path`). Keep its RPC on the private network — only the orchestrator needs it.

## 6. Operations

### Upgrades

1. Back up Postgres.
2. Build/pull the new orchestrator image for the release tag.
3. Restart the container. Migrations apply automatically; watch logs for `failed to run database migrations`.
4. Check `/api/v1/health` and `/api/v1/ready`. Signers will need to sign in again.

Rollback: migrations are forward-only, so rolling back the binary across a schema change requires restoring the pre-upgrade backup.

### Logs

Logs go to stdout (tracing). Collect them with your container log driver. Each HTTP request is logged by the trace layer; raise verbosity with `RUST_LOG=debug` when troubleshooting.

### Common issues

| Symptom | Check |
|---------|-------|
| Service exits at startup with `failed to connect to postgres` | `DATABASE_URL`, network path, TLS mode (`sslmode`) |
| Service exits with `DATABASE_URL is required when ORCHESTRATOR_PROFILE=production` | Set `DATABASE_URL` |
| `/ready` returns 503 | Bitcoin RPC URL / credentials / node reachable |
| Sign-in fails with 401 for a valid signer | Signer's address must be in the ASM's current signer set for the selected authority; check ASM is reachable and synced; challenge may have expired (`AUTH_CHALLENGE_TTL_MS`) |
| All users suddenly signed out | Orchestrator restarted (sessions are in memory) — expected |
| Proposal stuck in broadcasting | Check the broadcasting signer's desktop logs; the broadcast slot is claimed via `POST /proposals/:id/broadcast/claim` and progress reported via `PATCH /proposals/:id/broadcast` |
| Confirmation not detected for a proposal with several broadcast attempts | Bitcoin node missing or still building `-txindex` (see startup log) |

## Related documents

- [API Reference](./api-reference.md)
- [Architecture Overview](./architecture-overview.md)
- [Proposal Lifecycle States](./proposal-lifecycle-states.md)
- [Local Dev Smoke Test Guide](./local-dev-smoke-test-guide.md) — running the full stack from source on a developer machine
- [Security Review Summary](./security-review-summary.md)
