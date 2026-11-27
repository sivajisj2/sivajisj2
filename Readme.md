<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:101828,55:155e75,100:18a999&height=190&section=header&text=Sivaji%20Gadidala&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Rust%20Systems%20%7C%20Solana%20%7C%20EVM%20%7C%20Permissioned%20Ledgers%20%7C%20AI%20Infrastructure&descAlignY=60&descSize=16" width="100%" alt="Sivaji Gadidala — Rust, Solana, EVM, permissioned ledgers and AI infrastructure" />

<a href="https://linkedin.com/in/sivaji-gadidala-b712ba221/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://sivajibuilds.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-Explore-18A999?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Portfolio" /></a>
<a href="mailto:sivajigsivajig703@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

## Building reliable systems across open and permissioned networks

I’m a software engineer with **2+ years of experience** building backend services and blockchain applications. I work primarily with **Rust, Axum, Tokio, SQLx, and PostgreSQL**, and build on-chain systems with **Solana/Anchor** and **Solidity/Foundry**.

I also have working knowledge of **enterprise permissioned ledgers**, including **Hyperledger Besu and Hyperledger Fabric**. I’m interested in how identity, consensus, privacy, governance, and application-level authorization shape networks shared by known organizations.

My broader focus is infrastructure engineering: systems where transaction correctness, durable processing, security boundaries, and useful observability matter. I’m also deepening my focus on **AI inference infrastructure** and Rust-based model-serving workflows.

## Permissioned ledger architecture

| Hyperledger Besu | Hyperledger Fabric |
|:--|:--|
| Permissioned Ethereum client for EVM-compatible consortium networks | Modular enterprise ledger with identities, policies, and channels |
| QBFT/IBFT validator sets, quorum, block finality, and validator governance | MSP/CA identity concepts, endorsement policies, chaincode, and transaction flow |
| Node access, participant onboarding, privacy choices, and integration boundaries | Channel-based data separation and private data collection concepts |
| Familiarity with operating-model trade-offs across public and consortium EVM networks | Familiarity with ordering concepts including Raft and SmartBFT |

**Cross-network concepts:** consortium membership · identity and access control · validator and ordering roles · transaction visibility · auditability · key-management architecture · business-system integration

## Engineering focus

| Rust backend & distributed systems | Solana & blockchain infrastructure |
|:--|:--|
| Async APIs and services with Axum and Tokio | Rust programs with Anchor |
| PostgreSQL, SQLx, migrations, and data modeling | PDA account design, instructions, and events |
| Idempotency, state transitions, workers, and retries | Transaction lifecycle and RPC integration |
| Structured logs, health checks, Docker, and CI | Permissioned relaying and replay protection |

| Smart contracts & EVM | AI infrastructure |
|:--|:--|
| Solidity, Foundry, and OpenZeppelin | Rust services around inference APIs |
| DeFi protocols, AMMs, and flash loans | Request routing and timeout budgets |
| Access control and reentrancy-aware design | Retry and circuit-breaker patterns |
| Contract testing and deployment workflows | Structured outputs and failure handling |

<div align="center">

![Rust](https://img.shields.io/badge/Rust-Systems-000000?style=flat-square&logo=rust&logoColor=white)
![Solana](https://img.shields.io/badge/Solana-Programs-9945FF?style=flat-square&logo=solana&logoColor=white)
![Anchor](https://img.shields.io/badge/Anchor-Framework-2B2B2B?style=flat-square)
![Solidity](https://img.shields.io/badge/Solidity-Contracts-363636?style=flat-square&logo=solidity&logoColor=white)
![Besu](https://img.shields.io/badge/Hyperledger-Besu-2D6A4F?style=flat-square)
![Fabric](https://img.shields.io/badge/Hyperledger-Fabric-1D3557?style=flat-square)
![Axum](https://img.shields.io/badge/Axum-APIs-111827?style=flat-square)
![Tokio](https://img.shields.io/badge/Tokio-Async-111827?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Data-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Delivery-2496ED?style=flat-square&logo=docker&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-Apps-3178C6?style=flat-square&logo=typescript&logoColor=white)

</div>

## Selected work

<table>
<tr>
<td width="50%" valign="top">

### [NexusStream](https://github.com/sivajisj2/nexusstream)
**Durable Rust event-ingestion service**

Versioned event batches, PostgreSQL transactions, idempotent acceptance, restart-safe delivery, bounded retries, dead-letter handling, and an operator dashboard.

Rust · Axum · Tokio · PostgreSQL · Docker

</td>
<td width="50%" valign="top">

### [RouterPulse](https://github.com/sivajisj2/routerpulse)
**Solana cross-cluster message-routing prototype**

Anchor program with PDA-based configuration, sender sequencing, bounded messages, domain-separated IDs, relayer-gated destination receipts, and replay protection.

Solana · Rust · Anchor · PDAs · PostgreSQL

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [DEX + Flash Loans](https://github.com/sivajisj2/defi-dex-flashloan)
**DeFi protocol engineering sandbox**

Constant-product swaps, liquidity provision, and atomic flash-loan flows, with deployments documented for public test networks.

Solidity · Foundry · DeFi · Flash Loans

</td>
<td width="50%" valign="top">

### [Invoice & Payment Service](https://github.com/sivajisj2/dodo-invoice-service)
**Rust backend with failure-aware payment flows**

Axum and PostgreSQL service for customers, invoices, payments, and webhooks, with a mock payment provider for exercising declines, timeouts, and network errors.

Rust · Axum · SQLx · PostgreSQL · Webhooks

</td>
</tr>
</table>

> **AI infrastructure direction:** I’m applying my Rust backend foundation to inference systems—learning how to design routing, retries, circuit breakers, latency budgets, and observability around model-serving APIs.

## How I approach engineering

- **Correctness first:** explicit state transitions, idempotency, validation, and clear failure behavior.
- **Operationally useful:** health checks, structured logs, migrations, containerized local workflows, and actionable dashboards.
- **Security-aware:** least privilege, bounded inputs, replay protection, and documented trust assumptions.
- **Practical delivery:** readable code, focused changes, reproducible setup instructions, and honest project status.

## Let’s connect

I’m interested in **Rust backend, Solana/Anchor, EVM smart contracts, permissioned ledger, and AI infrastructure** opportunities.

<div align="center">

[LinkedIn](https://linkedin.com/in/sivaji-gadidala-b712ba221/) · [Portfolio](https://sivajibuilds.netlify.app/) · [Email](mailto:sivajigsivajig703@gmail.com)

</div>
