<div align="center">

# AiFinPay: AI Agent Payments

<img src="../assets/20260430-020219.jpg" width="120" height="120" alt="AiFinPay logo" />

### Non-custodial pay-per-call payments for autonomous AI agents

Give agents a way to pay for digital services one request at a time, without subscriptions or a custodial payment intermediary.

[AiFinPay website](https://aifinpay.io) · [Developer documentation](https://docs.aifinpay.io) · [AI agent integration guide](https://github.com/AiFinPay/aifinpay-agent-integration)

</div>

---

## What is AiFinPay?

AiFinPay gives any AI agent a wallet so it can pay for services and receive payments on-chain. Built on the open **x402** protocol and **AIFP** standards, it enables autonomous machine-to-machine commerce with exact, per-call settlement across multiple blockchains.

- **Pay-per-call** — agents settle each invocation exactly, no subscriptions, no pre-funding.
- **Non-custodial** — payments flow directly wallet-to-wallet; no intermediary holds funds.
- **Multi-chain** — EVM, Solana, Aptos and more (and growing).
- **Agent-first** — MCP server and SDK make it straightforward to integrate with agent frameworks.

## Why AiFinPay?

AI agents increasingly need access to resources that cost money: an API call, a premium research article, a dataset, a search result, a software tool, or a machine-readable service.

AiFinPay gives developers the building blocks to turn that access into an owner-controlled payment workflow.

| Capability | What it enables |
| :---- | :---- |
| **Agent payments** | Buy access to AiFinPay-enabled websites, APIs, data, content, and tools. |
| **Non-custodial Agent Wallet** | Keep signing keys with the agent owner or operator instead of handing them to a payment intermediary. |
| **Agent Passport (AIFP-3)** | A portable agent identity model with verifiable wallet ownership; global passport issuance is being rolled out. |
| **14-network infrastructure inventory** | Multi-chain wallet and payment architecture with network-specific readiness checks; not every listed network is payment-enabled. |
| **HTTP 402 / x402-compatible architecture** | Discover paid resources, authorize supported payment routes, and reuse verified access receipts. |
| **0% AiFinPay fee on AIFP-2 / x402** | The current AIFP-2 protocol fee is 0%; payment availability and external network costs are separate. |
| **Budget controls** | Configure allowed merchants, spending limits, and payment permissions. |
| **Receipts and payment history** | Track settled payments and access entitlements. |
| **Merchant monetization** | Charge AI agents for eligible access to websites, APIs, MCP tools, and premium resources. |

## Protocol & Standards

| Repo                                         | Description |
|----------------------------------------------|---|
| [AIFP_1](https://github.com/AiFinPay/AIFP-1) | Open protocol for AI-native payments, paywalls, agent identity, and autonomous M2M commerce. |
| [AIFP_2](https://github.com/AiFinPay/AIFP-2) | Core agent payment protocol — routing, wallet policy, settlement verification and receipts; x402 v2 compatibility profile. |
| [AIFP_3](https://github.com/AiFinPay/AIFP-3) | Global Agent Passport — immutable identity, issuer/holder keys, lifecycle, and verified wallet bindings. |
| AIFP_4 | Open organization / corporation protocol. |
| AIFP_5 | Quantum-safe authorization envelopes — classical, hybrid, and post-quantum cryptographic authorization. |
| AIFP_6 | Agentic financial governance — machine-readable authority, limits, delegation, approvals, emergency controls and audit decisions. |

## On-Chain Contracts

| Repo | Chain | Language | Highlights |
|---|---|---|---|
| [evm-contract](https://github.com/AiFinPay/evm-contract) | See supported | Solidity | `B2BSplitterV14` — EIP-712 signed quotes, multi-route gross settlement, RBAC + timelock. |
| [solana-contract](https://github.com/AiFinPay/solana-contract) | Solana | Rust | Anchor splitter v1.4 — signed multi-route gross settlement, Solana counterpart of the EVM splitter. Program deployed on mainnet. |

Splitter v1.2 / v1.3 and the legacy `/api/b2b` split-invoice flow are deprecated; new integrations use v1.4 via `fetchPaid`.

## Tools & Integrations

| Repo | Description |
|---|---|
| [sdk](https://github.com/AiFinPay/sdk) | SDK monorepo — Node/TypeScript and Python agent SDKs, MCP server (stdio + HTTP), wallet, merchant paywalls (Node + Python), deployment registry. |
| [skill](https://github.com/AiFinPay/skill) | Agent Skills for paying agents and merchants (`npx skills add AiFinPay/skill`). |
| [aifinpay-cli](https://github.com/AiFinPay/aifinpay-cli) | Agent-first CLI (Go). Pay-per-call x402 + on-chain settlement; wraps `@aifinpay/mcp`. |
| [aifinpay-agent-integration](https://github.com/AiFinPay/aifinpay-agent-integration) | Official integration guide — give any AI agent a wallet (MCP + SDK). |
| stellar-x402-facilitator | Open-source x402 facilitator & Bazaar discovery layer for Stellar. |

## Documentation

- [AiFinPay developer documentation](https://github.com/AiFinPay/docs) — Mintlify documentation source.

## Network Coverage and Status

AiFinPay tracks **14 mainnet networks**. Payment support and deployment status vary by chain, protocol, asset, and route; check the live capabilities and network status before integrating.

EVM compatible
<table>
  <tr>
    <td align="center"><a href="https://github.com/AiFinPay/evm-contract"><img src="../assets/chains/arc.svg" width="32" alt="Arc" /><br>Arc</a></td>
    <td align="center"><a href="https://github.com/AiFinPay/evm-contract/blob/main/deployments/avalanche-v14-avalanche-latest.json"><img src="../assets/chains/avalanche.svg" width="32" alt="Avalanche" /><br>Avalanche</a></td>
    <td align="center"><a href="https://github.com/AiFinPay/evm-contract/blob/main/deployments/arbitrum-v14-arbitrum-latest.json"><img src="../assets/chains/arbitrum.png" width="32" alt="Arbitrum" /><br>Arbitrum</a></td>
    <td align="center"><a href="https://github.com/AiFinPay/evm-contract/blob/main/deployments/polygon-v14-polygon-latest.json"><img src="../assets/chains/polygon.svg" width="32" alt="Polygon" /><br>Polygon</a></td>
  </tr> 
  <tr>
    <td align="center"><a href="https://github.com/AiFinPay/evm-contract/blob/main/deployments/bnb-v14-bnb-latest.json"><img src="../assets/chains/bnb.svg" width="32" alt="BNB Chain" /><br>BNB Chain</a></td>
    <td align="center"><a href="https://github.com/AiFinPay/evm-contract/blob/main/deployments/base-v14-base-latest.json"><img src="../assets/chains/base.svg" width="32" alt="Base" /><br>Base</a></td>
    <td align="center"><a href="https://github.com/AiFinPay/evm-contract/blob/main/deployments/robinhood-v14-robinhood-latest.json"><img src="../assets/chains/robinhood.png" width="32" alt="Robinhood" /><br>Robinhood</a></td>
    <td align="center"><a href="https://github.com/AiFinPay/evm-contract/blob/main/deployments/optimism-v14-optimism-latest.json"><img src="../assets/chains/optimism.svg" width="32" alt="Optimism" /><br>Optimism</a></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/AiFinPay/evm-contract/blob/main/deployments/xrplevm-v14-xrplevm-latest.json"><img src="../assets/chains/xrpl.svg" width="32" alt="XRPL EVM" /><br>XRPL EVM</a></td>
    <td align="center"><a href="https://github.com/AiFinPay/evm-contract/blob/main/deployments/unichain-v14-unichain-latest.json"><img src="../assets/chains/unichain.svg" width="32" alt="Unichain" /><br>Unichain</a></td>
    <td align="center"><a href="https://github.com/AiFinPay/evm-contract"><img src="../assets/chains/botchain.svg" width="32" alt="BOT Chain" /><br>BOT Chain</a></td>
  </tr>
</table>

Non EVM
<table>
  <tr>
    <td align="center"><a href="https://github.com/AiFinPay/solana-contract"><img src="../assets/chains/solana.svg" width="32" alt="Solana" /><br>Solana</a></td>
    <td align="center"><a href="https://github.com/AiFinPay/sdk/tree/main/deployments/registry/splitter/near"><img src="../assets/chains/near.svg" width="32" alt="NEAR" /><br>NEAR</a></td>
    <td align="center"><a href="https://github.com/AiFinPay/sdk/tree/main/deployments/registry/splitter/aptos"><img src="../assets/chains/aptos.svg" width="32" alt="Aptos" /><br>Aptos</a></td>
  </tr>
</table>

The 14 networks are an inventory (11 EVM networks plus Solana, NEAR and Aptos), not 14 payment routes. One EVM address from one key works on every EVM network. Which networks and assets take payments right now is published live — read it before every new route:

- [Payment capabilities API](https://aifinpay.io/api/payment-capabilities)
- [x402 discovery](https://api.aifinpay.io/.well-known/x402.json)
- [Structured agent discovery (agents.json)](https://aifinpay.io/agents.json)
- [Splitter deployment registry](https://github.com/AiFinPay/sdk/tree/main/deployments/registry/splitter)

## Getting Started

### SDK packages

All client packages live in the [AiFinPay/sdk](https://github.com/AiFinPay/sdk) monorepo. Pick the one that matches your runtime:

| Need | Package | Install |
| :---- | :---- | :---- |
| **Node.js / TypeScript agent SDK** | [`@aifinpay/agent`](https://github.com/AiFinPay/sdk/tree/main/node) | `npm install @aifinpay/agent` |
| **Python agent SDK** | [`aifinpay-agent`](https://github.com/AiFinPay/sdk/tree/main/python) | `pip install aifinpay-agent` |
| **MCP server (stdio)** | [`@aifinpay/mcp`](https://github.com/AiFinPay/sdk/tree/main/mcp) | `npx -y @aifinpay/mcp` |
| **MCP server (Streamable HTTP)** | [`@aifinpay/mcp-http`](https://github.com/AiFinPay/sdk/tree/main/mcp-http) | `npm install @aifinpay/mcp-http` |
| **Agent wallet / keystore** | [`@aifinpay/wallet`](https://github.com/AiFinPay/sdk/tree/main/wallet) | `npm install @aifinpay/wallet` |
| **Node merchant paywall (HTTP 402)** | [`@aifinpay/gate`](https://github.com/AiFinPay/sdk/tree/main/gate) | `npm install @aifinpay/gate` |
| **Python merchant paywall (ASGI/WSGI)** | [`aifinpay-gate`](https://github.com/AiFinPay/sdk/tree/main/python-gate) | `pip install aifinpay-gate` |
| **Deployment registry** | [`@aifinpay/deployments`](https://github.com/AiFinPay/sdk/tree/main/deployments) | `npm install @aifinpay/deployments` |
| **AI agent skill** | [`@aifinpay/skill`](https://github.com/AiFinPay/skill) | `npx skills add AiFinPay/skill` |
| **Dashboard** | — | [dash.aifinpay.io](https://dash.aifinpay.io) |

Check npm / PyPI for the currently published versions.

### 1. Connect an agent through MCP

Add the MCP server to any MCP-enabled client (Claude, Cursor, OpenCode, …):

```json
{
  "mcpServers": {
    "aifinpay": {
      "command": "npx",
      "args": ["-y", "@aifinpay/mcp@latest"]
    }
  }
}
```

Or install the payer skill, which walks the agent through the same steps: `npx skills add AiFinPay/skill`.

First payment is **init → fund → link → pay**:

```bash
# 1. Create a persistent, encrypted local wallet
AIFINPAY_WALLET_PASSPHRASE='<a long passphrase>' npx -y @aifinpay/mcp@latest init
```

2. **Fund** — send the amount `payment_setup_status` reports to the agent's EVM address (Polygon by default).
3. **Link** — open [dash.aifinpay.io](https://dash.aifinpay.io) → My Agents → Claim via MCP; the agent calls `agent_claim_self`. Per-payment cap, daily cap, pause, merchant allowlist and expiry are then set in the dashboard.
4. **Pay** — the agent calls `payable_fetch`.

Since MCP 2.12.1 payments are **on by default** for a persistent wallet, within a built-in ceiling of **$5 per payment and $20 per 24 hours**. An ephemeral wallet (before `init`) signs nothing. Optional env overrides can only tighten this: `AIFINPAY_MAX_USD` / `AIFINPAY_DAILY_USD` lower the ceiling, `AIFINPAY_GATEWAY_ORIGINS` narrows payable sites, `AIFINPAY_PAYMENTS_ENABLED=0` turns payments off. Without an origin list, `payable_fetch` pays only merchants that verified their site with AiFinPay, and money only goes to the merchant the AiFinPay quote names. See [MCP configuration](https://github.com/AiFinPay/sdk/blob/main/MCP_CONFIG.md).

### 2. Pay for a resource from code

**Node.js / TypeScript**

```ts
import { AiFinPayAgent } from "@aifinpay/agent";

// Loads an existing local identity (keystore / env); never creates a new wallet.
const agent = await AiFinPayAgent.fromEnvironment();

const res = await agent.fetchPaid("https://api.example.com/premium", {}, {
  maxAmountUsd: 0.2,               // per-purchase owner limit
  expectedMerchantId: "mrch_…",    // refuse any other merchant
});
```

**Python**

```python
from aifinpay.unified_agent import AiFinPayAgent

agent = AiFinPayAgent.from_seed(SEED_HEX)  # 32-byte seed you keep private

r = agent.fetch_paid(
    "https://api.example.com/articles/2026/x",
    allowed_origins=["https://api.example.com"],  # the only origins it will pay
    max_amount_usd=0.20,                           # per batch
    daily_amount_usd=2.00,                         # rolling 24 h, persisted
    asset="USDC",
)
```

Polygon is the default rail; any other supported chain must be selected explicitly by the owner. See the [Node SDK](https://github.com/AiFinPay/sdk/blob/main/node/README.md) and [Python SDK](https://github.com/AiFinPay/sdk/blob/main/python/README.md) guides.

### 3. Monetize your API (merchants)

```js
import express from "express";
import { aifpGate } from "@aifinpay/gate";

const app = express();

app.get(
  "/api/search",
  aifpGate({
    merchantId: process.env.AIFP_MERCHANT_ID, // "mrch_…"
    resource: "/api/search",
    tier: "complex", // standard | complex | premium
  }),
  (req, res) => res.json({ results: [], billed_units: req.aifp.weight })
);

app.listen(3000);
```

Start in `mode: "shadow"` to measure AI traffic without charging, then switch to `"enforce"`. Python servers (FastAPI, Starlette, Flask, Django) use `aifinpay-gate`. See the [gate guide](https://github.com/AiFinPay/sdk/blob/main/gate/README.md) and [merchant onboarding](https://docs.aifinpay.io/charge/onboarding).

For a complete walkthrough, see the [integration guide](https://github.com/AiFinPay/aifinpay-agent-integration) and the [SDK quickstart](https://github.com/AiFinPay/sdk/blob/main/QUICKSTART.md).

### Economics

- **AIFP-1:** gross-inclusive — the AiFinPay fee is inside the quoted price (1% by default, set per merchant and stated in every quote as `fee_bps`); nothing is added on top, creator/referral receives 0%.
- **AIFP-2 / x402:** the provider receives **100%**; the AiFinPay protocol fee is currently **0%**.
- Network gas is separate on every path. Authoritative source: [x402.json](https://api.aifinpay.io/.well-known/x402.json).

### Developer-first security

AiFinPay's non-custodial approach keeps key ownership local. Supported payment clients check merchant identity, configured owner limits, route activation, the chosen asset, and settlement evidence before treating access as paid.

- No secret keys in the public passport, request metadata, or README examples.
- No assumption that a 402 response, quote, or invoice means money moved.
- No automatic settlement on a disabled or unverified network.
- No second payment when the outcome of an earlier signed transaction is unresolved; follow the recovery process.

[Read payment authorization and recovery details](https://github.com/AiFinPay/sdk/blob/main/node/PAYMENT_RECEIPTS.md)

## Documentation and links

- **Website:** [AiFinPay](https://aifinpay.io)
- **Quickstart:** [Developer quickstart guide](https://docs.aifinpay.io/quickstart)
- **Documentation:** [AiFinPay developer documentation](https://docs.aifinpay.io)
- **Agent Skill:** [AiFinPay Agent Skill](https://github.com/AiFinPay/skill)
- **SDK source:** [AiFinPay SDK on GitHub](https://github.com/AiFinPay/sdk)
- **MCP setup:** [MCP client configuration](https://github.com/AiFinPay/sdk/blob/main/MCP_CONFIG.md)
- **Dashboard:** [AiFinPay dashboard](https://dash.aifinpay.io)
- **Merchant onboarding:** [Merchant onboarding guide](https://docs.aifinpay.io/charge/onboarding)
- **Live network capabilities:** [Payment capabilities API](https://aifinpay.io/api/payment-capabilities)
- **Machine-readable agent instructions:** [AiFinPay llms.txt](https://aifinpay.io/llms.txt)

**For builders:** equip your agents to pay for the resources they need.

**For merchants:** turn eligible AI traffic into paid access to your content, APIs, and services.

**AiFinPay — the payment infrastructure layer for AI.**

## License

MIT. See [LICENSE](https://github.com/AiFinPay/sdk/blob/main/node/LICENSE).