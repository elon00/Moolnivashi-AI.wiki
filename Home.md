# Moolnivashi AI

**Moolnivashi AI** is an ICP-native multichain Web3 and AI orchestration platform designed to unify wallet operations, cross-chain execution, AI agent workflows, x402-based payment flows, post-quantum cryptographic verification, automation, governance, and observability under a single control plane.

> **Repository:** `elon00/Moolnivashi-AI`  
> **Current Status:** Engineering baseline green; production/mainnet remains reality-gated until live on-chain evidence and permanent ICP deployment are independently verified.

---

## 1. Project Vision

Moolnivashi AI is designed around a simple objective:

> Build one secure, auditable, AI-assisted control plane for multichain Web3 execution.

Instead of treating every blockchain as a separate application, Moolnivashi AI provides a common architecture for:

- Wallet derivation and account management
- Cross-chain transaction orchestration
- Chain-specific adapters
- AI-assisted transaction planning
- Human approval and safety policies
- ICP threshold signing
- x402 micropayment settlement
- Post-quantum artifact verification
- Governance
- Monitoring and automation
- Production truth verification

The long-term goal is to provide a unified infrastructure layer capable of coordinating activity across multiple blockchain ecosystems while keeping security, auditability, and operational control centralized on the Internet Computer.

---

# 2. Core Architecture

```text
                           User / Application
                                  |
                                  v
                         Moolnivashi Web UI
                                  |
                                  v
                     ICP Identity / Authentication
                                  |
                                  v
                    +---------------------------+
                    |   Moolnivashi Control     |
                    |          Plane            |
                    +---------------------------+
                       |       |       |       |
                       v       v       v       v
                    Wallet   Agent   x402   Governance
                    Manager   Layer  Gateway
                       |
                       v
                Transaction Orchestrator
                       |
                       v
                    Chain Router
                       |
        +--------------+--------------+----------------+
        |              |              |                |
        v              v              v                v
      Bitcoin        EVM           Solana         Other Chains
        |              |              |                |
        +--------------+--------------+----------------+
                       |
                       v
               External Blockchains
```

---

# 3. Supported Multichain Architecture

The project currently contains a 14-chain adapter architecture.

The integration model is divided into three practical tiers.

## Tier A — Deep ICP / Chain Fusion Integration

Primary production targets:

- Bitcoin
- Ethereum / EVM-compatible networks
- Solana

These networks are intended to use the deepest possible ICP-native integration, including threshold cryptography, direct RPC/state access, and transaction orchestration.

## Tier B — Extended Chain Integrations

Examples include:

- Dogecoin
- Polkadot
- Stellar
- Cosmos
- Avalanche

These networks may use a combination of Chain Fusion capabilities, RPC access, HTTPS outcalls, and chain-specific transaction signing.

## Tier C — Adapter-Based Integrations

Additional supported architectures include:

- Aptos
- Cardano
- NEAR
- TON
- XRP
- Other compatible blockchain networks

Not every chain has the same level of integration maturity. A chain is only considered production-ready when live transaction evidence exists.

---

# 4. Eight-Gate Chain Definition of Done

Every blockchain adapter must pass the following production gates:

1. Address generation
2. Balance read
3. Network status verification
4. Fee estimation
5. Unsigned transaction construction
6. Cryptographic signing
7. Transaction broadcast
8. On-chain confirmation

Architecture or mock support alone does not qualify as a production integration.

A chain is marked green only after independently verifiable evidence exists.

---

# 5. ICP Backend Canisters

Moolnivashi AI currently uses the following ICP backend architecture:

## `chain_router`

Responsible for:

- Selecting the appropriate blockchain adapter
- Routing chain-specific operations
- Applying network policies
- Coordinating cross-chain execution

## `identity_auth`

Responsible for:

- ICP identity integration
- Principal-based authentication
- Authorization checks
- Identity-to-wallet relationships

## `wallet_manager`

Responsible for:

- Multichain account derivation
- Wallet metadata
- Chain address management
- User wallet mappings

## `transaction_orchestrator`

Responsible for the transaction lifecycle.

Typical transaction flow:

```text
CREATED
  |
  v
VALIDATED
  |
  v
AWAITING_APPROVAL
  |
  v
SIGNING
  |
  v
SIGNED
  |
  v
BROADCAST
  |
  v
CONFIRMING
  |
  v
CONFIRMED
```

Failure states include:

```text
FAILED
EXPIRED
CANCELLED
```

## `agent_orchestrator`

Coordinates AI-assisted operations.

The intended safe workflow is:

```text
User Intent
    |
    v
AI Planning
    |
    v
Policy Evaluation
    |
    v
Simulation
    |
    v
Human Approval
    |
    v
Transaction Construction
    |
    v
Signing
    |
    v
Broadcast
```

AI agents must not receive unrestricted authority over user funds.

## `x402_gateway`

Provides payment-gated services using x402-style challenge and settlement logic.

Security requirements include:

- Fail-closed verification
- Recipient validation
- Amount validation
- Memo/invoice binding
- Expiration checks
- Replay protection
- Independent ledger or RPC verification

## `automation`

Coordinates:

- Scheduled operations
- Monitoring workflows
- Maintenance actions
- Policy-triggered automation

## `governance`

Provides governance primitives and is intended to evolve toward controlled, auditable decentralized governance.

## `token_registry`

Maintains approved asset metadata and supported token information.

## `audit_registry`

Stores structured audit and execution records.

## `pqc_attestation`

Provides post-quantum artifact attestation and verification metadata.

---

# 6. Universal Wallet Architecture

Moolnivashi AI is designed around one ICP identity that can coordinate multiple blockchain accounts.

Conceptual model:

```text
ICP Principal
     |
     v
Deterministic Derivation Namespace
     |
     +--> Bitcoin
     +--> Ethereum / EVM
     +--> Solana
     +--> Dogecoin
     +--> Polkadot
     +--> Stellar
     +--> Cardano
     +--> Cosmos
     +--> NEAR
     +--> TON
     +--> XRP
     +--> Aptos
     +--> Avalanche
     +--> Additional compatible chains
```

The production goal is to avoid storing traditional private keys in application databases wherever threshold cryptography can be used.

---

# 7. Threshold Cryptography

Moolnivashi AI is designed to use ICP threshold signing where supported.

Relevant signing families include:

- Threshold ECDSA
- Threshold Schnorr
- Ed25519-compatible signing flows
- secp256k1-based signing flows

These can support different blockchain families depending on chain requirements.

Local key generation or software-only signature tests do not count as proof of ICP threshold signing.

Production verification requires real Management Canister signing evidence.

---

# 8. x402 Payment Layer

The x402 layer allows services to require payment before granting access.

Typical flow:

```text
Client Request
     |
     v
HTTP 402 / Payment Challenge
     |
     v
Invoice Generated
     |
     v
User Sends Payment
     |
     v
Transaction Hash Submitted
     |
     v
Blockchain / Ledger Verification
     |
     +--> Recipient check
     +--> Amount check
     +--> Memo check
     +--> Chain check
     +--> Expiration check
     +--> Replay check
     |
     v
Payment Settled
     |
     v
Access Granted
```

The gateway must remain fail-closed if independent payment verification is unavailable.

---

# 9. Post-Quantum Cryptography

Moolnivashi AI includes NIST FIPS 204 ML-DSA-65 verification for artifact-level security.

Current verified cryptographic checks include:

- ML-DSA-65 key generation
- Signature creation
- Positive signature verification
- Tampered-message rejection
- Wrong-key rejection
- SHA-256 artifact digest generation

PQC is intended for:

- Deployment manifests
- Release artifacts
- Governance packages
- Configuration bundles
- Software update attestations
- Audit evidence

PQC does not replace the native transaction signature schemes required by external blockchains.

---

# 10. AI Agent Safety Model

AI agents must operate under strict policy constraints.

Recommended production rules include:

- Maximum transaction value
- Daily spending limits
- Approved chain list
- Approved token list
- Approved destination list
- Denylist support
- Human confirmation thresholds
- Emergency pause
- Cooling-off periods
- Simulation before broadcast

No AI-generated transaction should bypass policy evaluation.

---

# 11. Production Monitoring

Moolnivashi AI includes a monitoring architecture intended to track:

- Request volume
- Transaction success rate
- Transaction failures
- RPC latency
- RPC provider health
- Blockchain confirmation latency
- Threshold signing latency
- x402 settlement success
- Replay rejection
- Canister errors
- Cycle consumption
- Estimated cycle runway
- Service uptime

Sensitive information must never appear in logs.

Examples of prohibited log content:

- Seed phrases
- Private keys
- Identity PEM files
- API secrets
- Authentication tokens

---

# 12. Security Model

The project follows a fail-closed security philosophy.

Primary controls include:

- Authentication
- Authorization
- Replay prevention
- Transaction validation
- Rate limiting
- RPC redundancy
- Human approval
- Spending policies
- Artifact signing
- Audit logging
- Secret scanning
- Dependency verification
- Emergency pause capability

Before handling substantial real funds, an independent external security review is recommended.

---

# 13. CI/CD and Master Automation

The project includes a reality-based automation pipeline.

Main commands:

```bash
npm run master
```

Runs the engineering baseline.

Typical checks include:

- Unit tests
- Integration tests
- Adapter checks
- Router tests
- x402 verification
- ML-DSA verification
- Frontend build
- Project truth checks

For deeper verification:

```bash
npm run production:finisher
```

For the authoritative strict production gate:

```bash
npm run master:strict
```

The strict command is expected to fail until every required production evidence gate has been completed.

This behavior is intentional.

---

# 14. Reality Gate

Moolnivashi AI explicitly distinguishes between:

## Engineering Green

Examples:

- Tests passing
- Build passing
- Canisters compiling
- Cryptographic tests passing
- Architecture verified

## Production Green

Requires additional live evidence:

- Live RPC connectivity
- Real ICP threshold signing
- Real testnet/mainnet transactions
- Broadcast transaction hashes
- Confirmations
- Permanent ICP canister IDs
- Independent deployment verification
- Production monitoring
- Security review

A project should never be marked production-ready solely because local tests pass.

---

# 15. Current Verified Status

Current engineering status:

```text
Repository / Architecture       GREEN
Unit & Integration Tests        GREEN
14-Chain Adapter Architecture   GREEN
Frontend Build                  GREEN
ML-DSA-65 Verification          GREEN
x402 Fail-Closed Rules          GREEN
GitHub CI                       GREEN
Security Workflow               GREEN
```

Current production status:

```text
Live Multichain Evidence        PARTIAL
ICP Threshold Signing Proof     PENDING
Real Tx Broadcast Evidence      PENDING
On-Chain Confirmation Evidence  PENDING
Permanent ICP Mainnet Deploy    PENDING
Independent Mainnet Verify      PENDING
```

---

# 16. Mainnet Deployment

Permanent ICP deployment must only happen after the technical gates are green.

Typical deployment flow:

```bash
dfx identity use moolnivashi-deployer
dfx ping ic
dfx cycles balance --network ic

npm run production:finisher
```

After funding the deployer identity:

```bash
export MOOLNIVASHI_CONFIRM_MAINNET=YES
npm run deploy:mainnet
```

Deployment evidence should be recorded in:

```text
deployments/mainnet-evidence.json
```

Initial verification state should remain:

```json
{
  "independentlyVerified": false
}
```

It should only become `true` after external verification.

---

# 17. Independent Verification

Each permanent ICP canister must be verified using:

```bash
dfx canister id --network ic <canister>
dfx canister status --network ic <canister>
```

The following values must agree:

```text
DFX Canister ID
=
ICP Dashboard Canister ID
=
Deployment Manifest Canister ID
```

Only then may the mainnet evidence gate become green.

---

# 18. Production Launch Strategy

Moolnivashi AI should use a controlled rollout.

Recommended stages:

## Stage 1 — Internal Testing

Core team only.

## Stage 2 — Closed Beta

Small invited user group.

## Stage 3 — Capped Public Beta

Low transaction limits and selected chains.

## Stage 4 — Production

Expanded access with monitoring and support.

## Stage 5 — Governance Decentralization

Gradual transition toward decentralized governance.

---

# 19. Market-Ready Product Requirements

A technically functional backend is not enough.

A market-ready release should also include:

- Professional landing page
- Smooth wallet onboarding
- Send and receive flows
- QR payments
- Transaction tracking
- Explorer links
- AI assistant
- x402 marketplace
- User documentation
- Developer documentation
- API documentation
- Status page
- Privacy Policy
- Terms of Service
- Security disclosures
- Contact and support channels

---

# 20. Production Definition of Done

Moolnivashi AI is considered fully production-ready only when all of the following are green:

- All automated tests pass
- All configured ICP canisters compile
- Frontend production build succeeds
- ML-DSA verification succeeds
- x402 settlement uses real ledger/RPC verification
- Threshold signing is proven on ICP
- Bitcoin end-to-end transaction flow is verified
- EVM end-to-end transaction flow is verified
- Solana end-to-end transaction flow is verified
- Remaining chain integrations meet their individual DoD
- Transactions are broadcast and confirmed
- Permanent ICP mainnet canisters are deployed
- All mainnet canister IDs are independently verified
- Monitoring and alerting are active
- Cycle runway monitoring is active
- Security review is complete
- Disaster recovery procedures are tested
- User-facing documentation is complete
- Legal and operational policies are published

Only after all of these gates are satisfied should the project state:

> **Moolnivashi AI is fully production and market ready.**

---

# 21. Project Philosophy

Moolnivashi AI follows four engineering principles:

### Reality Before Claims

No simulated result should be presented as live production evidence.

### Security Before Convenience

Transaction execution must fail closed when required evidence is missing.

### Automation With Verification

Automation should accelerate work, but it must not bypass safety or evidence requirements.

### Multichain With One Control Plane

Different blockchain networks should be coordinated through a consistent, auditable operating model.

---

# 22. Roadmap

## Phase 1

Engineering baseline, CI, tests, frontend, cryptographic verification.

**Status:** substantially complete.

## Phase 2

Real Chain Fusion threshold signing.

**Status:** pending live proof.

## Phase 3

Bitcoin, Ethereum/EVM, and Solana golden-path transactions.

**Status:** pending real transaction evidence.

## Phase 4

Remaining multichain integrations.

**Status:** architecture present; live evidence required.

## Phase 5

Permanent ICP mainnet deployment.

**Status:** pending funded deployment.

## Phase 6

Independent verification and operational hardening.

**Status:** pending.

## Phase 7

Controlled market launch.

**Status:** future production phase.

---

# 23. Final Status Statement

Current authoritative project status:

> **The engineering, code, security automation, cryptographic verification, and CI baseline are green. The full production and mainnet mission remains reality-gated until threshold signing, real transaction broadcasts, confirmations, and permanent ICP deployment are independently verified.**

This distinction is intentional and is part of the Moolnivashi AI production truth protocol.