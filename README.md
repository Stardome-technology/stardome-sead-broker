# Stardome SEAD Broker

**Hardware attestation broker for Stardome SEAD.** Wraps the `stardome-client`
binary to perform XMSS attestation signing via Stardome hardware over UART,
submits signed artifacts to the SEAD edge-service `/ingest` API, and resolves
auth tokens for downstream consumers (e.g. IPFS pinning).

Acts as a bridge between the physical Stardome hardware module and the SEAD
service mesh — no firmware changes needed.

## Architecture

```mermaid
sequenceDiagram
    participant User as Client (curl/app)
    participant Broker as sead-broker (:8088)
    participant HW as Stardome HW (UART)
    participant SEAD as edge-service (/ingest)

    User->>Broker: POST /attest (payload_file, [auth_token])
    Broker->>Broker: Resolve token (request > env > auto-gen)
    Broker->>HW: stardome-client attestation (FLAG_SIGN)
    HW-->>Broker: Tree + Attestation CBOR
    Broker->>SEAD: POST /ingest (artifact hex)
    SEAD-->>Broker: receipt_id, payload_hash
    Broker-->>User: {receipt_id, payload_hash, token}
```

### Auth flow (shared secret — recommended)

The broker authenticates `/ingest` to the gateway with a **shared secret**
(the stack's `SEAD_AUTH_SECRET`), passed through as a bearer header.

```mermaid
flowchart LR
    A[SEAD_AUTH_SECRET] -->|SEAD_AUTH_SECRET env| B[Broker]
    C[Client] -->|POST /attest| B
    B -->|Bearer shared-secret| D[gateway /ingest]
```

### Auth flow (auto-generation — development only)

```mermaid
flowchart LR
    A[Broker] -->|no credential| B{shared secret configured?}
    B -->|yes| C[use SEAD_AUTH_SECRET]
    B -->|no| D[no Authorization header / attestation without ingest auth]
```

## Deploy

### Published image (CI)

The image is published by the CI pipeline, not by manual pushes:

- **Image reference:** `ghcr.io/stardome-technology/stardome-sead-broker`
  (public package — pulling needs no `docker login`).
- **Tag policy:**
  - git tag `vX.Y.Z` → `:X.Y.Z` (immutable release tag)
  - push to `main` → `:latest`
  - feature branches publish nothing, so `:latest` always means "last
    deliberate build on `main`". Deployed nodes should pin `:X.Y.Z` rather
    than follow `:latest`.
- **Supported architectures:** `linux/amd64`, `linux/arm64`, `linux/arm/v7`.
  Every tag is a multi-arch manifest list, so `docker pull` resolves the
  correct image on each host automatically (32-bit ARM hosts would otherwise
  fail with "no matching manifest for linux/arm/v7").
- Every published tag passes a Critical vulnerability gate
  (Trivy `--severity CRITICAL --exit-code 1` against the pushed digest).

### Prerequisites

- Docker + Docker Compose plugin
- Stardome hardware module connected via UART
- A running SEAD edge-service (local or remote)
- The `sead-network` Docker network:
  ```bash
  docker network create sead-network 2>/dev/null || true
  ```

### Quick start

```bash
# 1. Configuration — docker-compose.remote.yml REQUIRES a .env next to it
#    (env_file: required). See .env.example for the full contract.
cp .env.example .env && $EDITOR .env
#    At minimum: SEAD_EDGE_URL, EDGE_MODULE_ID, EDGE_ID, EDGE_ORG_ID

# 2. Pull and run
docker compose -f docker-compose.remote.yml pull
docker compose -f docker-compose.remote.yml up -d

# 3. Verify
curl http://localhost:8088/health

# Refresh to the newest published build
docker compose -f docker-compose.remote.yml pull \
  && docker compose -f docker-compose.remote.yml up -d
```

The compose file tracks `:latest`; to pin an immutable release, edit the
`image:` line to the desired `:X.Y.Z` tag before pulling.

## Public ports to open

For an integrator deploying the broker, only one port needs to be reachable
from clients:

- **`8088/tcp`** — broker HTTP API (`/attest`, `/health`, `/status`)

This is the only public port. The broker reaches the SEAD edge-service and the
Stardome hardware over UART internally; no other ports need to be exposed. If
clients are on the same host or Docker network, `8088` can stay closed to the
internet as well.

### Finding the serial device

```bash
# List USB serial devices
ls -la /dev/ttyUSB*
# Or check dmesg for the correct device
dmesg | grep ttyUSB
```

Update `STARDOME_PORT` in `.env` to match your device (default: `/dev/ttyUSB0`).

### Edge service address

The `SEAD_EDGE_URL` can point to:
- The gateway on the same host: `https://<node-lan-ip>:30080` (e.g. `https://192.168.50.101:30080`)
- A remote gateway: `https://<IP>:30080`
- Any reachable SEAD gateway (TLS)

> **Hostname must match the gateway cert's SAN.** The gateway is TLS-only. Set
> `SEAD_EDGE_URL` to a name the gateway certificate is actually valid for:
> - **Public-cert gateway (the reference deployment):** use the **public DNS
>   name** (e.g. `https://edge.stardome.cloud:30080`). The cert is issued by a
>   public CA (Let's Encrypt) with a **DNS SAN only** — an IP address will fail
>   verification. Leave `SEAD_CA_CERT` at the system bundle
>   (`/etc/ssl/certs/ca-certificates.crt`).
> - **Private/self-signed-CA gateway (closed deployments):** use whatever name
>   or IP is in that cert's SAN, and point `SEAD_CA_CERT` at the CA bundle (see
>   below).
>
> Do **not** use `host.docker.internal` — it is never in a gateway cert's SAN.

### Trusting a gateway's TLS cert (closed deployments only)

If the broker calls a SEAD gateway over `https://<node>:30080/...` that presents a
certificate signed by a **private/self-signed CA** (see the SEAD/gateway setup), the
broker must trust that CA. This is only appropriate in **closed, single-operator
deployments**  where every client is under your control.

- Distribute **only `ca.crt`** to clients as the trust anchor. Do **not** distribute
  `ca.srl` (CA working state, not a trust artifact) or any private key.
- This approach is **not advised for public production**: a publicly-reachable
  gateway should use a public cert (e.g. Let's Encrypt) signed by a globally-trusted
  CA, so clients need no manual CA distribution.

#### How the broker container trusts the CA

The compose file already mounts `./certs` read-only into the container at
`/etc/broker/certs` and points `SEAD_CA_CERT` at it. To make the broker trust a
private CA, just drop `ca.crt` into `./certs` (from the local/remote secure ca box) the start/restart the API:

```bash
docker compose -f docker-compose.remote.yml up -d
```

The `SEAD_CA_CERT` env var is `/etc/broker/certs/ca.crt` by default (matching the
mount). If you set `SEAD_EDGE_URL=https://<node>:30080/...` in `.env` and
dropped `ca.crt` in `./certs`, the broker's outbound HTTPS to the gateway will
trust it automatically. Leave `SEAD_CA_CERT` empty and omit the `./certs`
directory to fall back to the system trust store.

> `certs/` is git-ignored in this repo, so the CA bundle will not be committed.

## Configuration

Create a `.env` file (copy from `.env.example` in this repo):

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `STARDOME_CLIENT_PATH` | No | — | Host path to the `stardome-client` binary FILE; mounted at `/opt/stardome/bin/stardome-client` in the container |
| `STARDOME_PORT` | No | `/dev/ttyUSB0` | Serial device for hardware |
| `STARDOME_BAUD` | No | `115200` | UART baud rate |
| `STARDOME_TIMEOUT_MS` | No | `20000` | Hardware signing timeout (ms) |
| `STARDOME_SCHEME` | No | `v1.0.0_0` | CBOR scheme version |
| `SEAD_EDGE_URL` | **Yes** | — | Edge-service ingest endpoint |
| `SEAD_INGEST_TIMEOUT_SEC` | No | `30` | SEAD ingest timeout (s) |
| `EDGE_MODULE_ID` | **Yes** | — | Module ID (hex) |
| `EDGE_ID` | **Yes** | — | Edge device ID (hex) |
| `EDGE_ORG_ID` | **Yes** | — | Organization ID (hex) |
| `SEAD_AUTH_SECRET` | No | — | **Shared secret** for authenticating `/ingest` to the gateway. In the Go-gateway topology this is the **same value as the stack's `SEAD_AUTH_SECRET`** (a bearer the gateway compares as a plain shared secret) — it is **not** a CBOR XMSS token. See "Credentials vs. tokens" below. |
| `SEAD_CA_CERT` | No | `/etc/broker/certs/ca.crt` | Trust anchor for a self-signed/private-CA gateway TLS cert. A `./certs` directory is mounted read-only at `/etc/broker/certs`; leave empty to use the system trust store |
| `GEN_TOKEN_PATH` | No | — | **Deprecated.** gen-token binary path (dev only). Prefer the shared-secret flow (`SEAD_AUTH_SECRET` = `SEAD_AUTH_SECRET`) or edge-service's per-pin token generation |
| `EDGE_ORG_SIGNING_KEY` | No | — | Org XMSS signing key (only needed for legacy gen-token auto-gen) |
| `EDGE_ORG_PUBLIC_KEY` | No | — | Org XMSS public key (only needed for legacy gen-token auto-gen) |
| `EDGE_TOKEN_TTL` | No | `300` | Token TTL (s) |
| `GEN_TOKEN_TIMEOUT_SEC` | No | `1800` | Auto-generation timeout (s) |
| `PAYLOADS_DIR` | No | `/home/ubuntu/payloads` | Host directory mounted at `/data/payloads` (passed through to `stardome-client`) |
| `SIGNATURES_DIR` | No | `/home/ubuntu/signatures` | Host directory mounted at `/data/signatures` (passed through to `stardome-client`) |
| `NODE_NAMES` | No | — | Maps human-readable node names to SEAD edge_id hex values. Format: `NAME=hex,NAME=hex` (comma-separated `name=edge_id_hex` pairs) |
| `REACTOR_ENABLED` | No | `true` (in `.env.example`) | Enable/disable the messaging reactor |
| `REACTOR_POLL_INTERVAL` | No | `2.0` | Seconds between event polls |
| `REACTOR_GATEWAY_OBSERVE` | No | `true` (in `.env.example`) | Observe/fetch via the gateway `:30080` HTTP surface; `false` keeps the co-located sead-core gRPC read |
| `REACTOR_CORE_TARGET` | No | `sead-core:50051` | sead-core gRPC target (co-located compat mode only) |
| `REACTOR_POLICY` | No | `{}` | Local reaction policy: `(msg, sender_edge_id) -> actions` (JSON) |
| `ATTEST_REACTOR_ENABLED` | No | `false` | Enable the **attestation-chain reactor** (separate plane from the messaging reactor). Reuses `REACTOR_POLL_INTERVAL` / `REACTOR_CORE_TARGET` and the hardware signing vars |
| `ATTEST_REACTOR_POLICY` | No | `""` | Attestation-plane policy (JSON). Permits `attest_commit` / `observe_only`; plain `commit` is rejected. Empty → observe-and-verify only (fail-closed) |
| `ATTEST_VERIFY_GATEWAYS` | No | `""` | JSON map of author edge_id hex (or node name) → gateway base URL, used to `POST /verify` a foreign attestation at its author's gateway |
| `ATTEST_CHALLENGE_MAX_ATTEMPTS` | No | `20` | Retry budget for UNAVAILABLE author challenges before the event is dropped as `abandoned_unavailable` (storm containment) |
| `ATTEST_CHALLENGE_BACKOFF_BASE` | No | `2.0` | Exponential backoff base (s) for UNAVAILABLE challenges |
| `ATTEST_CHALLENGE_BACKOFF_CAP` | No | `60.0` | Backoff cap (s) for UNAVAILABLE challenges |

### Token modes

| Mode | Setup | Latency | Use case |
|------|-------|---------|----------|
| **Shared secret** (recommended) | Set `SEAD_AUTH_SECRET` = stack's `SEAD_AUTH_SECRET` | Zero | Production — authenticates broker → gateway `/ingest` |
| **Per-request** | `auth_token` field on `POST /attest` | Zero | Rotate the credential per attestation; overrides env |
| **Auto-generation** | `GEN_TOKEN_PATH` + org keys (legacy) | ~20 min | Development only |

### Credentials vs. tokens (three distinct things)

The SEAD stack uses **one shared secret** and **two token concepts**. They are
frequently conflated; being precise avoids misconfiguration.

| Name | Type | Where | Purpose |
|------|------|-------|---------|
| `SEAD_AUTH_SECRET` | plain shared secret | gateway `.env` | The bearer the gateway accepts (constant-time compare) for `/ingest`, `/pin`, etc. |
| `SEAD_AUTH_SECRET` (broker) | **the shared secret** | broker `.env` | What the broker sends as `Authorization: Bearer` on `/ingest`. Set it to **the same value as `SEAD_AUTH_SECRET`** |
| `gen-token` / `auth_token` (CBOR) | XMSS-signed CBOR token | client → IPFS | Org/per-pin token verified by the gateway `/auth/verify` (Nginx `auth_request`) for IPFS pin operations |

**Key point:** for the broker → gateway `/ingest` path, the credential is the **shared
secret**, **not** a CBOR token. A `gen-token`-produced CBOR token is for **IPFS pinning
verification** (`/auth/verify`), not for the broker's `/ingest` call. If you only run
the broker against the gateway, set `SEAD_AUTH_SECRET` = `SEAD_AUTH_SECRET` and you
don't need `gen-token` at all.

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/attest` | Full attestation flow (sign + ingest + token resolve) |
| `GET` | `/health` | Broker and dependency health status |
| `GET` | `/status` | Hardware module state |

### POST /attest

Request body:

```json
{
  "payload_file": "/path/to/payload.txt",
  "auth_token": "optional-per-request-token"
}
```

- `payload_file` (required, string): Path to a file the hardware should sign.
- `auth_token` (optional, string): Per-request auth token. Takes precedence over
  the `SEAD_AUTH_SECRET` environment variable.

Response (200):

```json
{
  "receipt_id": "2da1d5f1a226cfb899b61b31a55a7385ed8ff80d60bbc62ae35e85d10e3b522c",
  "status": "accepted",
  "payload_hash": "3d62c6d756bf57641c277069b6371ae8039930747cc5752fd53e4ff4a765f901",
  "token": "base64url_token_or_null"
}
```

#### curl examples

**With pre-generated token (env var):**
```bash
curl -X POST http://localhost:8088/attest \
  -H "Content-Type: application/json" \
  -d '{"payload_file": "/data/payloads/my_payload.txt"}'
```

**With per-request token (overrides env):**
```bash
curl -X POST http://localhost:8088/attest \
  -H "Content-Type: application/json" \
  -d '{
    "payload_file": "/data/payloads/my_payload.txt",
    "auth_token": "my_request_token"
  }'
```

**Without any token (field omitted in response):**
```bash
curl -X POST http://localhost:8088/attest \
  -H "Content-Type: application/json" \
  -d '{"payload_file": "/data/payloads/my_payload.txt"}'
```

### GET /health

```bash
curl http://localhost:8088/health
```

Response:
```json
{
  "status": "healthy",
  "dependencies": {
    "stardome_client": {"status": "ok"},
    "sead_edge": {"status": "ok"},
    "gen_token": {"status": "not_configured", "detail": "..."},
    "token_mode": {"status": "pre-generated"}
  }
}
```

### GET /status

```bash
curl http://localhost:8088/status
```

Response:
```json
{
  "hardware": "connected",
  "state": "idle"
}
```

## Integrator Guidance

The broker is designed as a **reference pattern** for integrating Stardome XMSS
hardware with SEAD services. Key customization points:

1. **stardome-client path**: Override via `STARDOME_CLIENT_PATH` or volume-mount
   a custom binary with different command semantics.
2. **Payload selection**: The `payload_file` field lets you
   control what the hardware signs — adapt to your specific payload format.
3. **Credential strategy**: Authenticate `/ingest` to the gateway with the **shared secret** (`SEAD_AUTH_SECRET` = gateway's `SEAD_AUTH_SECRET`). If you need IPFS pinning with a CBOR token, use `gen-token` or edge-service's per-pin token (see above).

### Three configuration layers — read this before adapting anything

The broker's configuration splits into three layers with different authority.
Most integration confusion comes from reading a lower layer as if it were a
higher one.

| Layer | Decided by | Binding on you? | Examples |
| --- | --- | --- | --- |
| **1. Contract** | the broker code | **Yes** — the broker will not work otherwise | `SEAD_EDGE_URL` must reach a SEAD gateway; `STARDOME_PORT` must be a serial device the `stardome-client` can open; the `POST /attest` request/response shape |
| **2. Defaults** | the Compose file | No — overridable | `${STARDOME_PORT:-/dev/ttyUSB0}`, `${PAYLOADS_DIR:-/home/ubuntu/payloads}`, `${SIGNATURES_DIR:-/home/ubuntu/signatures}` |
| **3. Our lab values** | us, for our own hosts | No — not part of the product | `/home/bd/payloads`, `/home/bd/signatures`, `/home/bd/stardome-client/bin/stardome-client` |

Only layer 1 is a requirement. Layer 2 is a convenience so a first run works
without a `.env`. Layer 3 is what we happen to use on our own machines — it is
not a contract and does not constrain anyone else.

Note that `SEAD_EDGE_URL` has **no default**: `docker-compose.remote.yml` uses
`${SEAD_EDGE_URL:?error}`, so Compose refuses to start without it. That is
deliberate — there is no sensible guess for where your gateway lives.

### No user or home directory is required

The broker does **not** require a specific OS user, username, or home directory:

- `docker-compose.remote.yml` does not set `user:`;
- the image runs as its own default user (no `USER` override is applied by the
  Compose file);
- every host path is a variable (`PAYLOADS_DIR`, `SIGNATURES_DIR`,
  `STARDOME_CLIENT_PATH`, `STARDOME_PORT`), not a literal.

Installing the broker on your own machine under your own account is the intended
usage. The `/home/ubuntu/...` values in `docker-compose.remote.yml` are fallbacks
for when the variable is unset, and `.env.example` exposes all of them.

**The one real host requirement is serial device access.** The user running
Compose must be able to open the serial device, which normally means membership
of the `dialout` group:

```bash
ls -l /dev/ttyUSB0        # crw-rw---- 1 root dialout ...
sudo usermod -aG dialout "$USER"   # then log out and back in
```

That requirement is about the device, not the account name.

## Example Flow

1. **Key generation**: Use the `keygen` Docker image (see
   [stardome-sead](https://github.com/Stardome-technology/stardome-sead))
2. **Bootstrap**: Register org + authorize edge via `gen-bootstrap`
3. **Set `SEAD_AUTH_SECRET`** in `.env` to the stack's `SEAD_AUTH_SECRET`
   (the shared secret the broker sends as a bearer on `/ingest`)
4. **Run the broker** and call `POST /attest`

## Git workflow

This repository follows GitHub Flow (https://docs.github.com/en/get-started/using-github/github-flow).
The authoritative rules for contributors and agents are in the `## Git workflow`
section of [AGENTS.md](AGENTS.md).

## Related Repositories

- [stardome-sead](https://github.com/Stardome-technology/stardome-sead) — full SEAD service stack
- [stardome-client](https://github.com/Stardome-technology/stardome-client) — hardware communication client
- [stardome-sead-explorer](https://github.com/Stardome-technology/stardome-sead-explorer) — operational dashboard
- [stardome-sead-p2p](https://github.com/Stardome-technology/stardome-sead-p2p) — P2P discovery sidecar
- [stardome-cbor-schemes](https://github.com/Stardome-technology/stardome-cbor-schemes) — CBOR schema definitions