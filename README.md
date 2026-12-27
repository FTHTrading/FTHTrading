# UnyKorn LLC

**Non-Custodial Institutional Backend Financial Infrastructure & Multi-Chain Settlement Rails**

**Verified GitHub Organization:** [`@unykorn-org`](https://github.com/unykorn-org) (DNS-verified: `unykorn.org`, `genesis402.com`, `unykorn.ai`, `digitalgiant.xyz`) · **Sponsors:** [GitHub Sponsors](https://github.com/sponsors/FTHTrading)

> **Rails, Not Vaults.** We operate sovereign L1 record chains, x402 pay-per-call agent payment rails, cryptographic settlement verifiers, ERC-7540/ERC-3643 RWA smart contracts, evidence-gated compliance engines, and multi-tenant institutional control planes directly from GitHub. Build your own frontend on top — we supply the live rails.

---

## Live Production Infrastructure & Endpoints

| Surface | Live Endpoint | Architecture |
|---|---|---|
| **UnyKorn Record Chain Gate (`eip155:37332`)** | `https://chain.unykorn.ai/gate/` | Two-chain verifiable record & Besu L1 settlement gate |
| **UnyKorn Record Chain Explorer** | `https://chain.unykorn.ai/explorer` | Live block, transaction, and anchor record explorer (`eip155:37332`) |
| **Genesis402 Pay-Per-Call Protocol** | `https://genesis402.com/` | 380-route OpenAPI payable catalog over x402 / MPP (micro-USDC on Base `eip155:8453`) |
| **Genesis402 One** | `https://one.genesis402.com/` | Licensed copies that carry their parent's DNA (patent pending). Run by Genesis402 DAO LLC. [What's proven](https://one.genesis402.com/proven.html) |
| **Hosted MCP Server** | `https://twin.unykorn.org/mcp` | Live Model Context Protocol endpoint for autonomous AI agent settlement |
| **ERC-8004 Autonomous Agent Fleet** | `https://twin.unykorn.org/agents` | Agents registered on Base, Solana and the UnyKorn Record Chain |

---

## Quickstart: Use Live Rails in 30 Seconds

### 1. Connect via MCP (`genesis402-mcp@0.4.0`)
- **Hosted Streamable HTTP (Zero Install):** `https://twin.unykorn.org/mcp`
- **Local CLI / stdio (npm + Official MCP Registry):**
  ```bash
  npx -y genesis402-mcp@0.4.0
  ```
- **Claude Code Pre-Transaction Address Check Plugin:**
  ```text
  /plugin marketplace add FTHTrading/genesis402-plugins
  /plugin install genesis402@genesis402
  ```

### 2. One-Click Settlement & Receipt Verifiers (CLI & GitHub Actions)
- **Verify `btc402` Settlement Records:**
  ```bash
  npx github:FTHTrading/btc402-verify <digest|receipt.json>
  ```
  Or in GitHub Actions: `uses: FTHTrading/btc402-verify@main`
- **Verify `genesis402-receipt-v1` Receipts in CI:** `uses: FTHTrading/402-truth@main`

---

## Institutional Backend Infrastructure Catalog (6 Public Open-Source Rails & 8 Licensed Private Systems)

### 1. Open-Source x402 & Autonomous Agent Payment Rails (Public Repositories)
| Repository | Architecture & Capability | Verification | License |
|---|---|---|---|
| [`genesis402-agent-kit`](https://github.com/FTHTrading/genesis402-agent-kit) | `genesis402-mcp@0.4.0` (npm + Official MCP Registry) and x402/MPP pay-per-call agent kit with caller-signed quote guard on Base and XRPL. | ![CI](https://github.com/FTHTrading/genesis402-agent-kit/actions/workflows/ci.yml/badge.svg) Docker + CodeQL | All rights reserved |
| [`genesis402-plugins`](https://github.com/FTHTrading/genesis402-plugins) | Live Claude Code plugin and framework integrations (ElizaOS, Coinbase AgentKit, LangChain, OpenClaw) for pre-transaction address checks. | ![CI](https://github.com/FTHTrading/genesis402-plugins/actions/workflows/ci.yml/badge.svg) 191/191 tests | All rights reserved |
| [`genesis402-stellar-facilitator`](https://github.com/FTHTrading/genesis402-stellar-facilitator) | Non-custodial x402 payment facilitator for Stellar USDC via Soroban auth entries, atomic settlement contract, and Bazaar-style discovery. | ![CI](https://github.com/FTHTrading/genesis402-stellar-facilitator/actions/workflows/ci.yml/badge.svg) 23/23 Soroban tests | Apache-2.0 |
| [`btc402-verify`](https://github.com/FTHTrading/btc402-verify) | Zero-dependency cryptographic verifier for btc402 x402 settlement records (Ed25519 signature, key history, canonical digest, Base USDC). | ![CI](https://github.com/FTHTrading/btc402-verify/actions/workflows/ci.yml/badge.svg) 51/51 zero-install tests | All rights reserved |
| [`402-truth`](https://github.com/FTHTrading/402-truth) | `genesis402-receipt-v1` specification and zero-dependency offline verifier for Ed25519 signatures, RFC 6962 proofs, and x402 lifecycles. | ![Tests](https://github.com/FTHTrading/402-truth/actions/workflows/test.yml/badge.svg) 21/21 tests | All rights reserved |
| [`truth-adapters-`](https://github.com/FTHTrading/truth-adapters-) | Translation-only observation adapters, x402-gated witness gateway, read-only verifier, and MCP server on the frozen truth substrate. | ![CI](https://github.com/FTHTrading/truth-adapters-/actions/workflows/ci.yml/badge.svg) 76/76 zero-dep tests | All rights reserved |

> Private repositories below are maintained under commercial institutional license. Request due-diligence read access or commercial licensing via ops@unykorn.org.

### 2. Institutional RWA Smart Contracts & DePIN Protocols (Private — Commercial License)
| Repository | Architecture & Capability | Stack | License |
|---|---|---|---|
| `smart-contract-builder` | 40+ non-custodial institutional Solidity contracts for ERC-7540/ERC-3643 RWA issuance, compliance registries, treasury policy, and settlement rails. | Solidity / Foundry | MIT |
| `poly-avalanche-launch` | Non-custodial Foundry EVM institutional RWA minting rail for Polygon and Avalanche with OpenZeppelin v5 compliance templates and audit schemas. | Solidity / Foundry | MIT |
| `GA-RWA-EDGE` | Zero-dependency Solidity RWA infrastructure for edge data centers, QROF equity, PPA-anchored deals, ERC-3643 compliance, 4-eyes custody adapter, and CMBS. | Solidity 0.8.36 | MIT |
| `Energy-Token` | Verifiable DePIN solar energy protocol with Chainlink Functions kWh oracle minting, hardware NFT registry, P2P escrow, and DAO timelock. | Solidity / Chainlink | MIT |

### 3. Compliance, Multi-Tenant Control Plane & Simulation Engines (Private — Commercial License)
| Repository | Architecture & Capability | Verification | License |
|---|---|---|---|
| `whitelabel` | Multi-tenant institutional control plane reference with PostgreSQL RLS, anti-self-approval quorum policy engine, and SHA-256 audit hash chaining. | 21/21 tests | MIT |
| `TEV` | Evidence-gated compliance and refusal engine for RWA tokenization with hash-chained witness ledger, IPFS anchoring, and YAML rulepacks. | 5 TypeScript services + CI green | MIT |
| `Genesis` | Deterministic multi-agent economic simulation engine in Rust (15 crates) with dual-chain cryptographic anchoring, replay verification, and x402 settlement. | `cargo check --workspace` | MIT |
| `UnyKorn-Carbon` | Portfolio carbon accounting and SREC valuation CLI engine using EPA eGRID and GHG emission factors for private company portfolios. | Typecheck + CLI + CI green | MIT |

---

## Architecture & Security Standards

Every public repository in this portfolio adheres to strict institutional engineering invariants:
- **Non-Custodial Software Infrastructure:** No omnibus vaults, pooled fund-holding, or unlicensed broker-dealer execution logic.
- **Integer-Only Financial Math:** Token, fee, cap-table, and settlement paths use deterministic integer arithmetic (`uint256`, `u128`/`i128`, `BigInt`).
- **Hardened Supply Chain:** `main` branch protection (no force-push or branch deletion), GitHub Secret Scanning + Push Protection, Dependabot vulnerability alerts + automated security fixes, `SECURITY.md`, `.env.example`, and zero GitHub Pages attack surface.

---

## Commercial Licensing, Sponsorships & Security Disclosures

| Tier | Channel | Access & Scope | Contact / Endpoint |
|---|---|---|---|
| **Pay-Per-Call Protocol** | `x402` / Hosted MCP | `$0.001–$0.25` Base USDC (`eip155:8453`) per endpoint call; zero subscription required | `https://genesis402.com/` |
| **GitHub Sponsors & SLAs** | GitHub Sponsors | Recurring `$25–$5,000/mo` ecosystem, integration desk, rulepack SLA & retainer tiers | `https://github.com/sponsors/FTHTrading` |
| **Private Repo Evaluation** | Commercial Seat | 30-day read-only evaluation access to licensed RWA, compliance, or carbon repositories | `ops@unykorn.org` |
| **Enterprise White-Label** | Sovereign VPC License | Full commercial licensing, custom `TEV` rulepacks, ERC-3643/7540 RWA suites & SLA | `ops@unykorn.org` |

- **Enterprise Licensing, White-Label Rails & Integration Desk:** `ops@unykorn.org`
- **Security Disclosures:** `security@unykorn.org` (or GitHub Private Vulnerability Reporting on any repository)
