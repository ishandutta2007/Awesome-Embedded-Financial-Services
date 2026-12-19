# Awesome-Embedded-Financial-Services

## Top Embedded Financial Services Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Banking-as-a-Service, Payment Orchestration & Self-Hosted Core Banking Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Embedded Financial Services**. These tools help platforms embed banking, payments, and treasury capabilities directly into their products—covering everything from BaaS APIs that provision accounts and issue cards to open-source core banking engines that provide ledger, compliance, and payment orchestration primitives on your own infrastructure.

**Examples** include Stripe Treasury, Unit, Synctera, Treasury Prime, Modern Treasury, Moov, Mifos/Fineract, and Hyperswitch (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted core banking, open-source payment orchestration, and community-driven financial infrastructure—ideal for fintechs seeking data sovereignty, avoiding per-account or per-transaction SaaS fees, and maintaining full control over their ledger and compliance logic. The open-source landscape is genuinely functional: **Apache Fineract** powers 500+ institutions serving 65 million clients across 70 countries , **Hyperswitch** provides a Rust-based payment switch with 120+ processor connectors , and **FinAegis** delivers a 61-domain core banking reference platform with event sourcing and GraphQL .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Description | Valuation / Scale | Starting Price | Free Tier / Sandbox Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Treasury](https://stripe.com/treasury)** | Embedded banking infrastructure natively integrated into Stripe. Provides FDIC-insured bank accounts, money movement, and card issuing through Stripe Connect. | **$159B** valuation (Feb 2026); ~$6.8B revenue (2025) | **$0/mo** platform fee; $0.50/next-day ACH, $1.00/same-day ACH, $2.50/RTP after free allowance | **50 free domestic payouts/month**; unlimited free Test Mode sandbox (API rate limits apply) |
| **[Modern Treasury](https://moderntreasury.com/)** | Payment operations platform for money movement at scale. Covers ACH, wires, RTP, and FedNow with reconciliation and ledgering. | **$2.0B–$2.2B** valuation (Series C); ~$10M–$50M est. revenue | Starts at **~$2,000/mo** ($24,000/yr minimum commitment) + per-transaction rail fees | **No free production tier**; free developer Sandbox for API/ledger testing (requires sales contract for live) |
| **[Unit](https://unit.co/)** | Banking-as-a-Service platform with white-label UI components (`<unit-elements-white-label-app>`), accounts, cards, payments, and compliance. | **$1.2B** valuation (Series C); $100B+ annual transaction volume | **Custom enterprise** (platform minimum + interchange/deposit revenue share; contact sales) | **No free production tier**; free developer Sandbox (`api.s.unit.sh`) for KYC/KYB, accounts & card testing (no live funds) |
| **[Treasury Prime](https://treasuryprime.com/)** | Banking-as-a-Service API platform providing accounts, payments, and card issuing through direct partner bank relationships. | **$376.8M** valuation (Series C); ~$11.4M est. revenue | **Custom enterprise** (monthly platform fee + partner bank minimums + per-transaction/card fees) | **No free production tier**; free developer Sandbox (`sandbox.treasuryprime.com`) for API & webhook simulation (no live funds) |
| **[Synctera](https://synctera.com/)** | BaaS platform for fintechs and sponsor banks combining ledger, cards, and compliance tooling with bank partnership orchestration. | **$100M–$250M** est. valuation ($118M+ raised) | **Synctera Labs from $60,000/yr** (+$10k fraud reserve, ~$1.50/acct/mo, ~$0.35/ACH); Enterprise from ~$240k/yr | **No free production tier**; free developer Sandbox with simulated funds (Labs tier capped at ~1,000 consumer / ~100 business accounts) |
| **[Moov](https://moov.io/)** | Embedded payments infrastructure with a developer-first API covering ACH, cards, and wallet transfers. | **$110M–$250M** est. valuation ($78M–$100M+ raised) | **$0 setup fee**, pay-as-you-go (flat-rate or interchange cost-plus; e.g., ~$4.50/KYB check) | **No free production tier**; free developer Sandbox (`mode: sandbox`) for test money movement & instant $0.00 micro-deposits (API rate limits apply) |

## Open-Source GitHub Projects

- **[Apache Fineract (Mifos X)](https://github.com/apache/fineract)**  
  **The most widely deployed open-source core banking platform.** **MPL-2.0 licensed**, Java/Spring Boot. **500+ institutions serving 65+ million clients across 70 countries** . **Core banking modules**: customer management, account/wallet management, loan and savings management, general ledger, financial reporting, and payment orchestration . **RESTful APIs** with OpenAPI specifications; **Angular web front-end** for staff, **Kotlin mobile app** for field operations, and customer-facing mobile banking/wallet apps . **Batch API** supports transactional rollback via `enclosingTransaction=true` . **Mifos Initiative** is a fintech non-profit building digital public goods for financial inclusion . **Best for organizations wanting a proven, production-grade core banking foundation** with global deployment history and active community.

- **[Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch)**  
  **The most complete open-source payment orchestration switch.** **Rust-based** for performance and reliability. **120+ payment processor connectors** including Stripe, Adyen, Braintree, Worldpay, and Checkout.com . **Modular architecture**: pick only the components you need—**Intelligent Routing** (route to highest predicted auth rate), **Revenue Recovery** (intelligent retry tuned by card bin, region, method), **Vault** (PCI-compliant tokenization with bring-your-own-vault support for VGS and TokenEx), **Reconciliation** (2-way and 3-way with backdated support), and **Cost Observability** (detect hidden fees and downgrades) . **Drop-in widgets** for PayPal, Apple Pay, Google Pay, Samsung Pay, Pay by Bank, and BNPL providers like Klarna . **Best for merchants and platforms wanting multi-PSP routing and payment orchestration** without vendor lock-in.

- **[FinAegis Core Banking Platform](https://github.com/FinAegis/core-banking-prototype-laravel)**  
  **The most architecturally ambitious open-source core banking reference platform.** **Laravel 12 / PHP 8.4**, **61 DDD domain modules** with **event sourcing and CQRS** . **Schema-first GraphQL API** via Lighthouse PHP covering 45 domains . **Core banking**: multi-asset accounts, SEPA/SWIFT transfers, **3-tier KYC and AML screening**, treasury portfolio management, P2P lending with credit scoring, and **rule-based/behavioral fraud detection** . **Digital assets**: non-custodial wallet sends on Polygon, Base, Arbitrum, and Solana; **x402 HTTP 402 micropayments** in USDC for paid API calls . **Agent protocol**: **MCP server** with 14 tools, A2A messaging, escrow, and reputation system . **RegTech**: MiFID II reporting, MiCA compliance, FATF Travel Rule, and 4-jurisdiction adapters . **Multi-tenancy** with team-based data isolation . **Requirements**: PHP 8.4+, MySQL/PostgreSQL, Redis, Node.js 18+ . **⚠️ Critical caveat**: **open-source software does not make a deployment compliant**—FinAegis is a reference platform, not a bank or licensed financial service . **Best for developers studying how accounts, payments, compliance, and wallets fit together** or as a starting point for a custom system .

- **[Open Source Bank (ishanperera)](https://github.com/ishanperera/opensourcebank)**  
  **The most developer-friendly open-source core banking engine with a clean REST API.** **Apache 2.0 licensed**, Python 3.12 + FastAPI, PostgreSQL 16 . **Double-entry ledger**—every transaction creates balanced debit/credit entries; balances always sum to zero . **Idempotent transactions**—network retries never cause double-charges; every transaction has a unique idempotency key . **Account management**: create, freeze, close accounts; supports asset, liability, equity, revenue, and expense account types . **Multi-operation support**: deposits, withdrawals, P2P transfers, and reversals . **REST API** with auto-generated OpenAPI docs; **developer portal** with interactive API explorer, key management, and webhook configuration . **Admin dashboard** for monitoring accounts, transactions, and system health . **Security**: JWT + API keys, RBAC (Admin, Developer, Viewer), PII encryption (AES-256 field-level), and **immutable audit logging** . **Integrations**: Plaid Sandbox, Stripe Test Mode, and HMAC-signed webhooks . **Fraud detection**: rule-based engine flagging high-value transactions and rapid activity . **One-command setup**: `docker compose up` . **Best for fintech startups and developers** wanting a clean, well-documented core banking foundation to build neobanks, lending platforms, or payment apps on top of .

- **[Treasury for Claude Code](https://github.com/Enterprise-DNA-OS/treasury-for-claude-code)**  
  **The most complete open-source treasury management system for AI agents.** **Free and open source**, works with Claude Code, Codex, OpenCode, or Cursor . **No web front end**—a Postgres database and agent commands. **19 commands** covering **cash positioning** (`/position`), **13-week cash forecasting** (`/forecast`), **FX exposure and hedge cover** (`/fx-cover`), **debt facilities and covenants** (`/covenants`), **bank mandate review** (`/signatories`), **compliance checks** (`/compliance`), and **board report drafting** (`/draft-board-report`) . **Compliance checks cite their sources**: NZ IFRS 9 and AASB 9 paragraph 6.4.1 for hedge documentation and hedge ratio . **Demo mode**: `npm run demo` runs an embedded Postgres inside Node with a throwaway demo database . **Kyriba import**: `/import` brings bank balances, cash flows, and FX deals from CSV . **Best for treasury teams and CFOs** wanting an open-source, agent-driven treasury system without per-seat fees .

### Additional Strong Open-Source Options

- **Conductor (malwarebo)** — **Open-source payment switch** supporting Stripe, Xendit, Airwallex, and Razorpay with **weighted scoring routing engine** (success rate, cost, latency, health), **circuit breakers**, **BIN/IIN routing**, **smart retry with exponential backoff**, and **experimental AI fraud detection** using OpenAI LLMs . **Best for merchants needing multi-provider payment routing** in Southeast Asia and India—smaller ecosystem than Hyperswitch but demonstrates the routing pattern clearly .
- **Nexus Treasury (azaharizaman)** — **Atomic PHP package for treasury management** with policy management, authorization limits, approval workflows, multi-currency support, and status tracking . **MIT licensed** . **Best for Laravel/PHP teams** wanting treasury primitives as a composable package rather than a full application .
- **money (thedavidweng)** — **Local-first, self-hostable personal finance backend for AI agents** . **CLI-first** with stable JSON contracts, **encrypted SQLite** storage, provider-neutral adapters (Plaid, Bridge, CSV), and **no required server**—runs on a laptop, in cron, or CI . **Best for power users and agents** wanting local financial data ownership—not a corporate embedded finance platform .

**Frameworks for building custom systems**: Choose **Apache Fineract** for a proven core banking foundation with global deployment history , **Hyperswitch** for payment orchestration and routing across 120+ processors , or **Open Source Bank** for a clean, developer-friendly REST API core banking engine . For treasury management, **Treasury for Claude Code** provides an agent-driven system with compliance citations .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded financial services platforms handle sensitive financial data, PII, and payment credentials; enforce PCI DSS compliance where card data is involved, and ensure your deployment meets applicable banking and lending regulations.
- **Open-source software does not make a deployment compliant.** **FinAegis explicitly states** it is a reference platform, not a bank or licensed financial service—using it does not make your deployment compliant . **Apache Fineract is production-grade** with 500+ institutions, but requires a sponsor bank or license to operate as a financial service . **Hyperswitch handles payment orchestration** but does not provide banking accounts or hold funds . **Open Source Bank is a developer foundation**—you still need a banking partner for FDIC insurance and regulatory coverage . **Validate whether you need a managed BaaS provider (Unit, Synctera, Treasury Prime), a self-hosted core banking engine (Fineract, Open Source Bank), or payment orchestration (Hyperswitch)** before committing.

---

**Made for fintech developers, platform engineers, and organizations building embedded financial infrastructure.**  
Let's make embedded financial services more open, auditable, and developer-friendly.
