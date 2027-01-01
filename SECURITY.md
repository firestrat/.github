# Security Policy

Security is foundational to FireStrat's Solana programs, embedded wallet infrastructure (`FireID`), and execution systems (`Fire Strategy`).

## Reporting a Vulnerability

**Do not open public GitHub issues, pull requests, or discussions for security vulnerabilities.**

Instead, please report potential vulnerabilities privately to:

- **Email:** `security@firestrat.net`
- **Subject:** `[SECURITY] <Component / Repo Name> — Brief Summary`

Please include:
1. Affected repository, program ID, endpoint, or commit hash.
2. Clear reproduction steps or a proof-of-concept exploit (on localnet/devnet only — never test against mainnet user funds).
3. Estimated impact and any suggested remediation.

## Scope

In scope:
- Solana on-chain programs (`firestrat-program` and strategy vaults)
- `FireID` authentication, session key, and wallet signing flows
- `Fire Strategy` execution and risk engines
- `Fire Scope` and `Fire Watch` APIs, indexers, and webhook/bot pipelines
- Web applications hosted under `*.firestrat.xyz` and `*.firestrat.net`

Out of scope:
- Third-party protocols, RPC providers, or wallets outside FireStrat's control
- Social engineering, phishing, or denial-of-service attacks against production infrastructure

## Response Timeline

- **Acknowledgment:** Within 48 hours of receipt.
- **Triage & Assessment:** Within 5 business days.
- **Coordinated Disclosure:** We ask for reasonable time to patch and verify fixes before any public disclosure.
