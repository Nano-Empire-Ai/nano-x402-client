# Nano x402 Client SDK (`nanoempire-sdk` / `@nanoempireai/nano-x402-client`)

TypeScript and Python client SDK for autonomous agents to intercept `HTTP 402 Payment Required` challenges, parse `PAYMENT-REQUIRED` / `accepts[]` descriptors, sign EIP-3009 authorizations off-chain, and settle against `x402 v1/v2` endpoints on Base Mainnet (`eip155:8453`).

[![npm](https://img.shields.io/badge/npm-nanoempire--sdk-cb3837?style=flat-square)](https://www.npmjs.com/package/nanoempire-sdk)
[![x402-conformance](https://img.shields.io/badge/x402--conformance-8%2F8%20PASS-16a34a?style=flat-square)](https://github.com/atsp-protocol/x402-conformance)
[![License: MIT](https://img.shields.io/badge/license-MIT-64748b?style=flat-square)](LICENSE)

**Live paid recall screening ($0.01/call) or human report ($30):** [nanoempireai.com](https://www.nanoempireai.com/?ref=github) · `rob@nanoempireai.com`

---

## 1. Install & Run (402 → 200 Flow)

### Canonical npm SDK (TypeScript / Node.js)
```bash
npm install nanoempire-sdk
```

```typescript
import { NanoX402Client } from "@nanoempireai/nano-x402-client";

const client = new NanoX402Client(process.env.AGENT_PRIVATE_KEY || "paper-key");
// 1st call receives HTTP 402 ($0.01 USDC on Base); client signs EIP-3009 & retries -> HTTP 200
const res = await client.post("https://recallguard.nanoempireai.com/api/v1/match", {
  items: [{ name: "Fisher-Price Rock 'n Play", upc: "887961098594" }]
});
console.log(await res.json());
```

### Quick 10-Second Live Probe (No Wallet Needed)
```bash
curl -i -X POST https://recallguard.nanoempireai.com/api/v1/match \
  -H "Content-Type: application/json" \
  -d '{"items":[{"name":"Snuga Swing","brand":"Fisher-Price"}]}'
# Returns HTTP 402 with PAYMENT-REQUIRED header (amount: "10000" = $0.01 USDC on Base)
```

---

## 2. Live Target Endpoints (`x402 v2` on Base Mainnet `eip155:8453`)

- **Asset:** USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`) · **Pay-To:** `0x90E23A7b6F6494A879d05DDC4278D0e55Dec1e01`
- **Facilitators:** Coinbase CDP + PayAI (`https://facilitator.payai.network`)

| Endpoint | Method | Price | Atomic Units | Status |
|---|---|---|---|---|
| `https://recallguard.nanoempireai.com/api/v1/guard` | `POST` | **Free (`$0.00`)** | `0` | **LIVE** (`54,000+` records, rebuilt daily) |
| `https://recallguard.nanoempireai.com/api/v1/feed` | `GET` | **`$0.005 USDC`** | `5000` | **LIVE** (HTTP 402 active) |
| `https://recallguard.nanoempireai.com/api/v1/match` | `POST` | **`$0.01 USDC`** | `10000` | **LIVE** (HTTP 402 active) |
| `https://www.nanoempireai.com/api/vin/decode` | `POST` | **`$0.03 USDC`** | `30000` | **LIVE** (HTTP 402 active) |

---

## 3. Discovery Links & Honest Ledger

- **LLM Index:** [`https://www.nanoempireai.com/llms.txt`](https://www.nanoempireai.com/llms.txt)
- **A2A Agent Card (`v1.9.1`):** [`https://www.nanoempireai.com/.well-known/agent-card.json`](https://www.nanoempireai.com/.well-known/agent-card.json)
- **OpenAPI 3.1 Spec:** [`https://www.nanoempireai.com/openapi.json`](https://www.nanoempireai.com/openapi.json)
- **Honest Volume Disclosure:** `1` operator self-test settlement on Base Mainnet (Block `51961194`); `0` outside paying customers to date.

---

## 4. License & Contact

- **License:** MIT · **100% non-custodial by design**
- **Contact:** Robert Lambert (`rob@nanoempireai.com`) · [`https://www.nanoempireai.com`](https://www.nanoempireai.com/?ref=github)
