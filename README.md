# Attesta — Backend API
**Off-Chain Indexer, Credential Event Service & Proof Aggregation API**

This repository contains the Node.js backend for **Attesta** — a privacy-first on-chain verifiable credential registry built on Stellar. The backend handles all off-chain responsibilities: indexing credential issuance and revocation events from the registry contract, aggregating credential status data, serving proof verification results to the frontend, and managing institution metadata — all while ensuring no raw credential data is ever stored or transmitted server-side.

> **Monorepo siblings:**
> - Frontend → [`attesta-web`](https://github.com/your-org/attesta-web)
> - Smart Contracts → [`attesta-contracts`](https://github.com/your-org/attesta-contracts)

---

## 🚀 Features

- Contract event indexer — tracks credential issuance, revocation, and expiry events in real time
- Credential status cache — fast off-chain lookups backed by on-chain truth
- Institution registry mirror — maintains an indexed list of registered institutions and their permitted credential types
- Proof aggregation API — serves commitment hashes and verification results to frontend clients
- Revocation alert service — notifies affected users when a credential is revoked
- Key rotation tracker — indexes institution public key changes for audit history
- REST API — clean endpoints for the frontend dashboard and third-party verifier integrations
- **Zero raw credential storage** — only commitment hashes and public metadata are persisted

---

## 🛠 Prerequisites

- **Node.js** v18 or higher — [Download](https://nodejs.org/)
- **npm** or **yarn**
- **PostgreSQL** — for persisting indexed credential events and institution metadata
- **Redis** *(optional)* — for caching credential status lookups
- Deployed `attesta-contracts` on Stellar testnet (registry + issuer contract IDs required)

---

## 📦 Installation

```bash
git clone https://github.com/your-org/attesta-api.git
cd attesta-api
npm install
```

---

## ⚙️ Environment Setup

Create `.env` in the project root:

```env
PORT=3001
NODE_ENV=development

# Stellar Network
STELLAR_NETWORK=testnet
SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
HORIZON_URL=https://horizon-testnet.stellar.org

# Contracts (from attesta-contracts deployment)
REGISTRY_CONTRACT_ID=YOUR_DEPLOYED_REGISTRY_CONTRACT_ID
ISSUER_CONTRACT_ID=YOUR_DEPLOYED_ISSUER_CONTRACT_ID

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/attesta

# Optional
REDIS_URL=redis://localhost:6379

# Event Indexer
EVENT_POLL_INTERVAL_MS=5000
INDEXER_START_LEDGER=0

# Revocation Alerts
REVOCATION_WEBHOOK_URL=YOUR_WEBHOOK_URL
ALERT_EMAIL_FROM=alerts@attesta.app

# Security
API_KEY_SECRET=YOUR_API_KEY_SECRET
PROOF_VERIFICATION_WINDOW_S=300
```

---

## 🗄 Database Setup

### Run Migrations

```bash
npm run migrate
```

### Seed Institution List *(optional)*

```bash
npm run seed:institutions
```

---

## 🚀 Running the API

### Development

```bash
npm run dev
```

API will be running at `http://localhost:3001`

### Production

```bash
npm run build
npm start
```

### Verify

```bash
curl http://localhost:3001/health
curl http://localhost:3001/api/institutions
```

---

## 🔄 Background Services

| Service | Description | Interval |
|---|---|---|
| Event Indexer | Polls registry contract for new issuance, revocation, and expiry events | Every 5 seconds |
| Status Cache Refresher | Syncs credential status cache with latest on-chain state | Every 30 seconds |
| Key Rotation Tracker | Monitors issuer contract for institution key rotation events | Every 60 seconds |
| Revocation Alert Worker | Dispatches webhook and email alerts on credential revocation | On event |
| Expiry Monitor | Flags credentials approaching their expiry window | Every 1 hour |

### Manually Trigger a Full Re-index

```bash
curl -X POST http://localhost:3001/api/admin/reindex
```

---

## 🌐 API Reference

### Credentials

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/credentials/:credentialId` | Get credential status and metadata |
| `GET` | `/api/credentials/:credentialId/commitment` | Get on-chain commitment hash |
| `POST` | `/api/credentials/verify` | Submit a proof hash for verification |
| `GET` | `/api/credentials/issued/:institutionKey` | List credentials issued by an institution |

### Institutions

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/institutions` | List all registered institutions |
| `GET` | `/api/institutions/:publicKey` | Get institution detail and permitted types |
| `GET` | `/api/institutions/:publicKey/history` | Get key rotation and issuance history |

### Verification

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/verify` | Verify a credential proof against on-chain commitment |
| `GET` | `/api/verify/:credentialId/status` | Get current verifiability status of a credential |

### Admin

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/admin/reindex` | Trigger a full contract event re-index |
| `GET` | `/api/admin/status` | Background worker status and last-run timestamps |

---

## 🔐 Privacy Architecture

Attesta's backend is designed around a **zero raw data principle**:

- The API never requests, accepts, stores, or logs raw credential content (e.g. names, license numbers, personal identifiers)
- Only **commitment hashes**, **credential IDs**, **issuer public keys**, and **credential types** are persisted in the database
- Proof generation is handled entirely client-side in the frontend — the API only receives the resulting hash for on-chain comparison
- All database records are append-only for audit integrity — soft deletes only, no hard purges of indexed events

---

## 📁 Project Structure

```text
/
├── src/
│   ├── api/                  # Express route handlers
│   ├── services/
│   │   ├── indexer/          # Contract event indexer
│   │   ├── cache/            # Credential status cache layer
│   │   ├── alerts/           # Revocation alert and notification workers
│   │   ├── verification/     # Proof verification service
│   │   └── institutions/     # Institution registry mirror
│   ├── db/                   # Database models and migrations
│   ├── stellar/              # Stellar SDK and Soroban client helpers
│   └── index.ts              # App entry point
├── tests/                    # Unit and integration tests
├── .env                      # Environment variables (not committed)
└── package.json
```

---

## 🧪 Testing

### Unit Tests

```bash
npm test
```

### Verification Service Tests

```bash
npm run test:verification
```

### Integration Tests

Requires deployed contracts and a running PostgreSQL instance:

```bash
npm run test:integration
```

### With Coverage

```bash
npm run test:coverage
```

---

## 🐛 Troubleshooting

**`Event indexer not picking up new credentials`**
1. Confirm `REGISTRY_CONTRACT_ID` matches the deployed contract on testnet
2. Verify `SOROBAN_RPC_URL` is reachable and returning responses
3. Check `INDEXER_START_LEDGER` — if set too high it may be skipping early events
4. Check Stellar testnet status: https://status.stellar.org

**`Proof verification returning invalid`**
1. Confirm the credential ID exists in the registry index — run a manual re-index if recently issued
2. Verify the commitment hash in the database matches what is stored on-chain
3. Check that `PROOF_VERIFICATION_WINDOW_S` has not been set too low for time-bound proofs

**`Institution not found`**
1. Confirm the institution was registered via `attesta_issuer::register_institution` on-chain
2. Trigger a re-index: `curl -X POST http://localhost:3001/api/admin/reindex`
3. Verify the institution public key format is correct (Stellar G-address)

**`Database connection error`**
1. Confirm PostgreSQL is running and `DATABASE_URL` is correct
2. Run `npm run migrate` to ensure all migrations have been applied

**`Horizon polling timeout`**
1. Verify `HORIZON_URL` is correct in `.env`
2. Check Stellar testnet status: https://status.stellar.org
3. Try the alternative RPC: `https://soroban-testnet.stellar.org:443`

---

## 📚 Resources

- [Stellar Documentation](https://developers.stellar.org/docs/build/smart-contracts)
- [Soroban Docs](https://soroban.stellar.org/docs)
- [Horizon API Reference](https://developers.stellar.org/api/horizon)
- [W3C Verifiable Credentials Spec](https://www.w3.org/TR/vc-data-model/)
- [Attesta Frontend Repo](https://github.com/your-org/attesta-web)
- [Attesta Contracts Repo](https://github.com/your-org/attesta-contracts)

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for TypeScript coding standards, Git workflow, and the PR process.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

**Built with ❤️ on Stellar**
