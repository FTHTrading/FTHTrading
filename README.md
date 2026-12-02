# FTH Trading / UnyKorn LLC

**Non-Custodial Institutional Backend Financial Infrastructure**

> **Rails, Not Vaults.** We build, license, and deploy production backend financial infrastructure directly from GitHub: x402 agent payment rails, cryptographic settlement verifiers, ERC-7540/ERC-3643 RWA smart contracts, evidence-gated compliance engines, and multi-tenant institutional control planes. Build your own frontend on top — we supply the rails.

---

## Commercial Backend Infrastructure Catalog

### 1. x402 & Autonomous Agent Payment Rails
| Repository | Architecture & Capability | Verification | License |
|---|---|---|---|
| [`genesis402-stellar-facilitator`](https://github.com/FTHTrading/genesis402-stellar-facilitator) | Non-custodial x402 payment facilitator for Stellar USDC via Soroban auth entries, atomic settlement contract, and Bazaar-style discovery. | 23/23 Soroban tests + CI | Apache-2.0 |
| [`genesis402-agent-kit`](https://github.com/FTHTrading/genesis402-agent-kit) | MCP server and x402/MPP pay-per-call agent kit for non-custodial USDC settlement on Base and XRPL with counterparty and sanctions screening. | Docker + CI verified | MIT |
| [`genesis402-plugins`](https://github.com/FTHTrading/genesis402-plugins) | Check-before-you-pay risk and sanctions screening plugins for ElizaOS, Coinbase AgentKit, LangChain, OpenClaw, and Claude Code. | 191/191 shared tests | MIT |
| [`btc402-verify`](https://github.com/FTHTrading/btc402-verify) | Zero-dependency cryptographic verifier for btc402 x402 settlement records (Ed25519 signature, key history, canonical digest, Base USDC). | 51/51 zero-install tests | MIT |
| [`402-truth`](https://github.com/FTHTrading/402-truth) | `genesis402-receipt-v1` specification and zero-dependency offline verifier for Ed25519 signatures, RFC 6962 proofs, and x402 lifecycles. | 21/21 tests + CI | MIT |
| [`truth-adapters-`](https://github.com/FTHTrading/truth-adapters-) | Translation-only observation adapters, x402-gated witness gateway, read-only verifier, and MCP server on the frozen truth substrate. | 76/76 zero-dep tests | MIT |

### 2. Institutional RWA Smart Contracts & DePIN Protocols
| Repository | Architecture & Capability | Stack | License |
|---|---|---|---|
| [`smart-contract-builder`](https://github.com/FTHTrading/smart-contract-builder) | 40+ non-custodial institutional Solidity contracts for ERC-7540/ERC-3643 RWA issuance, compliance registries, treasury policy, and settlement rails. | Solidity / Foundry | MIT |
| [`poly-avalanche-launch`](https://github.com/FTHTrading/poly-avalanche-launch) | Non-custodial Foundry EVM institutional RWA minting rail for Polygon and Avalanche with OpenZeppelin v5 compliance templates and audit schemas. | Solidity / Foundry | MIT |
| [`GA-RWA-EDGE`](https://github.com/FTHTrading/GA-RWA-EDGE) | Zero-dependency Solidity RWA infrastructure for edge data centers, QROF equity, PPA-anchored deals, ERC-3643 compliance, 4-eyes custody adapter, and CMBS. | Solidity 0.8.36 | MIT |
| [`Energy-Token`](https://github.com/FTHTrading/Energy-Token) | Verifiable DePIN solar energy protocol with Chainlink Functions kWh oracle minting, hardware NFT registry, P2P escrow, and DAO timelock. | Solidity / Chainlink | MIT |

### 3. Compliance, Multi-Tenant Control Plane & Simulation Engines
| Repository | Architecture & Capability | Verification | License |
|---|---|---|---|
| [`TEV`](https://github.com/FTHTrading/TEV) | Evidence-gated compliance and refusal engine for RWA tokenization with hash-chained witness ledger, IPFS anchoring, and YAML rulepacks. | 5 TypeScript services + CI | MIT |
| [`whitelabel`](https://github.com/FTHTrading/whitelabel) | Multi-tenant institutional control plane reference with PostgreSQL RLS, anti-self-approval quorum policy engine, and SHA-256 audit hash chaining. | 21/21 tests | MIT |
| [`Genesis`](https://github.com/FTHTrading/Genesis) | Deterministic multi-agent economic simulation engine in Rust (15 crates) with dual-chain cryptographic anchoring, replay verification, and x402 settlement. | `cargo check --workspace` | MIT |
| [`UnyKorn-Carbon`](https://github.com/FTHTrading/UnyKorn-Carbon) | Portfolio carbon accounting and SREC valuation CLI engine using EPA eGRID and GHG emission factors for private company portfolios. | Typecheck + CLI + CI | MIT |

---

## Architecture & Security Standards

Every public repository in this portfolio adheres to strict institutional engineering invariants:
- **Non-Custodial Software Infrastructure:** No omnibus vaults, pooled fund-holding, or unlicensed broker-dealer execution logic.
- **Integer-Only Financial Math:** Token, fee, cap-table, and settlement paths use deterministic integer arithmetic (`uint256`, `u128`/`i128`, `BigInt`).
- **Hardened Supply Chain:** `main` branch protection (no force-push or branch deletion), GitHub Secret Scanning + Push Protection, Dependabot vulnerability alerts + automated security fixes, `SECURITY.md`, `.env.example`, and zero GitHub Pages/website attack surface.

---

## Commercial Licensing, Integration & Endpoints

- **Hosted MCP Endpoint (x402 / Base USDC):** `https://twin.unykorn.org/mcp`
- **Enterprise Licensing, White-Label Rails & Integration Desk:** `kevan.burns@fthtrading.com`
- **Security Disclosures:** `security@fthtrading.com` (or GitHub Private Vulnerability Reporting on any repository)
