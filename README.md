# Maciej Lewandowski

I build the backend systems that hold and move digital assets: custody and wallet
infrastructure, tokenization platforms and multi-chain integrations. Seven-plus years across
blockchain, fintech and enterprise backends, for startups and regulated finance.

Field notes on custody engineering: **[maciejlewandowski.dev](https://maciejlewandowski.dev)**

## Open source

Tooling I built for my own work and cleaned up for release.

- **[agent-flight-recorder](https://github.com/NiceLeader/agent-flight-recorder)** - zero-token, local-only flight recorder for coding agents. One JSONL line per tool call, across Claude Code and Codex.
- **[agent-guardrails](https://github.com/NiceLeader/agent-guardrails)** - guardrails for unattended coding agents: secrets denial, destructive-git confirmation gates, token metering.
- **[llm-wiki-ops](https://github.com/NiceLeader/llm-wiki-ops)** - operations engine for an agent-maintained knowledge base: semantic lint, attention budgeting, provenance rules.
- **[agent-hooks-doctor](https://github.com/NiceLeader/agent-hooks-doctor)** - kills the flashing terminal windows that agent hooks spawn on Windows.

## Writing

- [Why Your Deposit Detection Misses Money](https://maciejlewandowski.dev/blog/deposit-detection/) - proxy contracts, fee-on-transfer tokens, reorgs, UTXO edge cases and Solana token accounts.
- [Transaction State Machines for Multi-Chain Custody](https://maciejlewandowski.dev/blog/transaction-state-machines/) - broadcast is not done, confirmed is not final, and retries are where money gets lost.
- [Money in Rust: Making Illegal States Unrepresentable](https://maciejlewandowski.dev/blog/rust-money-types/) - newtypes, phantom-typed currencies, checked arithmetic and typestate.

[All posts](https://maciejlewandowski.dev/blog/)

## What I work on

**Custody and wallet infrastructure.** Key management and signing flows (cloud KMS), multisig
and MPC wallets, deposit detection, transaction lifecycle and reorg handling across Bitcoin,
EVM chains and Solana.

**Tokenization and enterprise DLT.** Permissioned networks for financial institutions:
Hyperledger Besu (QBFT), Canton Network (Daml), Firefly middleware, Kaleido,
with Terraform-managed multi-environment infrastructure.

**Payment rails.** Stablecoin flows (USDC/USDT), account abstraction (ERC-4337), fiat
on- and off-ramp integrations, wallet connectivity.

**AI-assisted delivery.** Multi-agent development workflows with review gates, MCP servers
and automation pipelines, with the judgement to verify AI-generated code on paths where
correctness is not optional.

Public track record: I led development of the WORK token, shipped SDKs in
several languages and moved settlement onto L2 rollups for a 17-million-user platform. It is
listed and independently trackable: [CoinMarketCap](https://coinmarketcap.com/currencies/worken/) ·
[CoinGecko](https://www.coingecko.com/en/coins/paidwork-worken)

## Stack

**Languages** Rust · Solidity · TypeScript · Java · Python

**Chains** Solana (Anchor, Token-2022) · EVM · Bitcoin · Hyperledger Besu · Canton / Daml

**Backend** NestJS · Spring Boot · PostgreSQL · Solace · RabbitMQ · Redis · Liquibase

**Infra** AWS · GCP · Kubernetes · Terraform · Docker · Helm · ArgoCD

## Contact

Open to new projects (B2B, remote).

[maciejlewandowski.dev](https://maciejlewandowski.dev) ·
[LinkedIn](https://www.linkedin.com/in/maciejlewandowsky/) ·
contact@maciejlewandowski.dev
