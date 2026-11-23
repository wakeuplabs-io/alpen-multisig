# Backend Deployment Guide

**Audience:** infrastructure teams deploying the Strata Multisig backend.

## Components

| Component | Deploy? | Notes |
|-----------|---------|-------|
| **Orchestrator** | Yes | Rust HTTP service, port `3000`, API under `/api/v1`. Image: [`orchestrator-be/Dockerfile`](../../orchestrator-be/Dockerfile) (build from repo root: `docker build -f orchestrator-be/Dockerfile .`). Run **a single instance**: sign-in sessions live in memory. |
| **PostgreSQL** 15+ | Yes | Stores proposals and signatures. The orchestrator runs its migrations at startup, so its user needs DDL rights on the database. |
| **Bitcoin Core** | Yes, or reuse the node the ASM uses | Must run with `-txindex=1`. Reachable from the orchestrator over RPC. |
| **ASM runner** | No (already deployed) | The orchestrator only needs its RPC URL. |

Health checks: `GET /api/v1/health` (liveness), `GET /api/v1/ready` (Bitcoin RPC reachable).

## Environment variables

### Orchestrator

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DATABASE_URL` | Yes | — | Postgres connection string, e.g. `postgres://user:pass@host:5432/db?sslmode=require` |
| `ORCHESTRATOR_PROFILE` | Yes | — | Set to `production`. Makes startup fail if `DATABASE_URL` is missing, instead of silently using in-memory storage |
| `STRATA_ADMIN_STATE_RPC_URL` | Yes | `http://127.0.0.1:8080` | URL of the deployed ASM runner's RPC |
| `BITCOIN_RPC_URL` | Yes | `http://127.0.0.1:18443` | Bitcoin Core RPC URL |
| `BITCOIN_RPC_USER` | Yes | `rpcuser` | Bitcoin Core RPC user |
| `BITCOIN_RPC_PASS` | Yes | `rpcpass` | Bitcoin Core RPC password |
| `BITCOIN_NETWORK` | Yes | `regtest` | `bitcoin`, `testnet`, `signet` or `regtest`. Must match the node and the ASM |
| `SERVER_HOST` | No | `127.0.0.1` (`0.0.0.0` in the Docker image) | Bind address |
| `SERVER_PORT` | No | `3000` | Bind port |
| `PROPOSAL_EXPIRY_DAYS` | No | `7` | Days before a proposal that was never broadcast expires |
| `AUTH_CHALLENGE_TTL_MS` | No | `120000` (2 min) | Sign-in challenge lifetime |
| `AUTH_SESSION_TTL_MS` | No | `86400000` (24 h) | Session lifetime after sign-in |
| `RUST_LOG` | No | `info` | Log level (`info`, `debug`, …) |

### PostgreSQL

No special settings. Create a database and a user that owns it, then pass them in `DATABASE_URL`.

### Bitcoin Core

These are `bitcoind` flags (or `bitcoin.conf` entries), not environment variables:

| Setting | Value |
|---------|-------|
| `txindex` | `1` (required) |
| `server` | `1` |
| `rpcuser` / `rpcpassword` (or `rpcauth`) | Same credentials as `BITCOIN_RPC_USER` / `BITCOIN_RPC_PASS` |
| `rpcbind` / `rpcallowip` | Allow the orchestrator's host |
| Network | `chain=main`, `signet`, `testnet` or `regtest`, matching `BITCOIN_NETWORK` |
