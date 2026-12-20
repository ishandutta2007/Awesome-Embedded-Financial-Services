<p align="center">
  <img src="assets/banner.svg" alt="Awesome Embedded Financial Services Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.g//jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Embedded-Financial-Services/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Embedded-Financial-Services?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Embedded-Financial-Services/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub oollowers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🏦 Awesome Embedded Financial Services

## 🚀 Top Embedded Financial Services, Banking-as-a-Service (BaaS) & Core Banking Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Banking-as-a-Service (BaaS), Payment Orchestration, Embedded Finance APIs & Self-Hosted Core Banking Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Embedded Financial Services**. These tools help fintechs and software platforms embed banking, payments, card issuing, and treasury capabilities directly into their products—covering everything from BaaS APIs that provision FDIC-insured accounts to open-source core banking engines that provide double-entry ledgers, KYC/AML compliance, and payment orchestration primitives on your own infrastructure.

**Examples** include Stripe Treasury, Modern Treasury, Unit, Treasury Prime, Synctera, Moov, Hyperswitch, Kill Bill, and Apache Fineract.

**Open-source emphasis**: Highlighting major active projects for self-hosted core banking, open-source payment orchestration, and programmable financial ledgers—ideal for fintechs seeking data sovereignty, avoiding per-account or per-transaction SaaS fees, and maintaining full control over their ledger and compliance logic.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global embedded finance market is estimated at **$114.7 billion to $189.2 billion in 2026** (up from ~$100B–$142B in 2025), driven by B2B embedded payments, lending, and vertical SaaS adoption. Overall, the sector is **moderately fragmented (low concentration)** because regional banking regulations and sponsor-bank relationships localize BaaS and compliance—though the **payments layer** exhibits higher concentration around global infrastructure leaders like Stripe and Adyen.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Valuation / Scale | Starting Price | Free Tier / Sandbox Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Treasury](https://stripe.com/treasury)** | Embedded banking infrastructure natively integrated into Stripe. Provides FDIC-insured bank accounts, money movement, and card issuing through Stripe Connect. | **$159B** valuation (Feb 2026); ~$6.8B revenue (2025) | **$0/mo** platform fee; $0.50/next-day ACH, $1.00/same-day ACH, $2.50/RTP after free allowance | **50 free domestic payouts/month**; unlimited free Test Mode sandbox (API rate limits apply) |
| **[Modern Treasury](https://moderntreasury.com/)** | Payment operations platform for money movement at scale. Covers ACH, wires, RTP, and FedNow with reconciliation and ledgering. | **$2.0B–$2.2B** valuation (Series C); ~$10M–$50M est. revenue | Starts at **~$2,000/mo** ($24,000/yr minimum commitment) + per-transaction rail fees | **No free production tier**; free developer Sandbox for API/ledger testing (requires sales contract for live) |
| **[Unit](https://unit.co/)** | Banking-as-a-Service platform with white-label UI components (`<unit-elements-white-label-app>`), accounts, cards, payments, and compliance. | **$1.2B** valuation (Series C); $100B+ annual transaction volume | **Custom enterprise** (platform minimum + interchange/deposit revenue share; contact sales) | **No free production tier**; free developer Sandbox (`api.s.unit.sh`) for KYC/KYB, accounts & card testing (no live funds) |
| **[Treasury Prime](https://treasuryprime.com/)** | Banking-as-a-Service API platform providing accounts, payments, and card issuing through direct partner bank relationships. | **$376.8M** valuation (Series C); ~$11.4M est. revenue | **Custom enterprise** (monthly platform fee + partner bank minimums + per-transaction/card fees) | **No free production tier**; free developer Sandbox (`sandbox.treasuryprime.com`) for API & webhook simulation (no live funds) |
| **[Synctera](https://synctera.com/)** | BaaS platform for fintechs and sponsor banks combining ledger, cards, and compliance tooling with bank partnership orchestration. | **$100M–$250M** est. valuation ($118M+ raised) | **Synctera Labs from $60,000/yr** (+$10k fraud reserve, ~$1.50/acct/mo, ~$0.35/ACH); Enterprise from ~$240k/yr | **No free production tier**; free developer Sandbox with simulated funds (Labs tier capped at ~1,000 consumer / ~100 business accounts) |
| **[Moov](https://moov.io/)** | Embedded payments infrastructure with a developer-first API covering ACH, cards, and wallet transfers. | **$110M–$250M** est. valuation ($78M–$100M+ raised) | **$0 setup fee**, pay-as-you-go (flat-rate or interchange cost-plus; e.g., ~$4.50/KYB check) | **No free production tier**; free developer Sandbox (`mode: sandbox`) for test money movement & instant $0.00 micro-deposits (API rate limits apply) |

## 🔓 Open-Source GitHub Projects

- **[Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch)** [![GitHub_Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)  
  **The most complete open-source payment orchestration switch.** **Rust-based** for performance and reliability, with **120+ payment processor connectors** (Stripe, Adyen, Braintree, Worldpay, Checkout.com). Features **Intelligent Routing**, **Revenue Recovery**, **Vault** (PCI-compliant tokenization), **Reconciliation**, and **Cost Observability**.

- **[Kill Bill](https://github.com/killbill/killbill)** [![GitHub_Stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers)  
  **Open-source subscription billing and payments platform.** **Java-based**, handling product catalogs, usage-based/subscription pricing, invoicing, and multi-gateway payment processing with an extensible plugin architecture.

- **[Apache Fineract (Mifos X)](https://github.com/apache/fineract)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/fineract?style=social&color=white)](https://github.com/apache/fineract/stargazers)  
  **The most widely deployed open-source core banking platform.** **MPL-2.0 licensed**, Java/Spring Boot, powering **500+ institutions serving 65+ million clients across 70 countries**. Includes customer management, accounts/wallets, loans, savings, general ledger, and RESTful APIs.

- **[Formance Ledger](https://github.com/formancehq/ledger)** [![GitHub_Stars](https://img.shields.io/github/stars/formancehq/ledger?style=social&color=white)](https://github.com/formancehq/ledger/stargazers)  
  **Programmable, high-performance financial core ledger for modern fintechs.** Handles atomic multi-party transactions, double-entry accounting, and custom transaction modeling via **Numscript**.

- **[BankSystem](https://github.com/banksystembg/BankSystem)** [![GitHub_Stars](https://img.shields.io/github/stars/banksystembg/BankSystem?style=social&color=white)](https://github.com/banksystembg/BankSystem/stargazers)  
  **Open-source ASP.NET Core banking system.** Supports user accounts, card management, secure payments, and cross-instance bank communication.

- **[FinAegis Core Banking Platform](https://github.com/FinAegis/core-banking-prototype-laravel)** [![GitHub_Stars](https://img.shields.io/github/stars/FinAegis/core-banking-prototype-laravel?style=social&color=white)](https://github.com/FinAegis/core-banking-prototype-laravel/stargazers)  
  **Architecturally ambitious open-source core banking reference platform.** **Laravel 12 / PHP 8.4**, **61 DDD domain modules** with event sourcing, CQRS, GraphQL API, 3-tier KYC/AML, RegTech adapters, and multi-tenancy.

- **[Open Source Bank (ishanperera)](https://github.com/ishanperera/opensourcebank)** [![GitHub_Stars](https://img.shields.io/github/stars/ishanperera/opensourcebank?style=social&color=white)](https://github.com/ishanperera/opensourcebank/stargazers)  
  **Developer-friendly open-source core banking engine with a clean REST API.** **Apache 2.0 licensed**, Python 3.12 + FastAPI, PostgreSQL 16. Features double-entry ledger, idempotent transactions, RBAC, AES-256 PII encryption, and one-command `docker compose up`.

- **[Treasury for Claude Code](https://github.com/Enterprise-DNA-OS/treasury-for-claude-code)** [![GitHub_Stars](https://img.shields.io/github/stars/Enterprise-DNA-OS/treasury-for-claude-code?style=social&color=white)](https://github.com/Enterprise-DNA-OS/treasury-for-claude-code/stargazers)  
  **Open-source treasury management system for AI agents.** Built on Postgres and agent commands covering cash positioning, 13-week cash forecasting, FX exposure, debt covenants, and compliance checks.

### 🧩 Additional Strong Open-Source Options
- **money (thedavidweng)** — **Local-first, self-hostable personal finance backend for AI agents**. **CLI-first** with stable JSON contracts, **encrypted SQLite** storage, provider-neutral adapters (Plaid, Bridge, CSV), and **no required server**.

**Frameworks for building custom systems**: Choose **Apache Fineract** for a proven core banking foundation, **Hyperswitch** for payment orchestration across 120+ processors, **Formance Ledger** for programmable multi-party ledgering, or **Open Source Bank** for a clean REST API core banking engine.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

⭐ Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Embedded financial services platforms handle sensitive financial data, PII, and payment credentials; enforce PCI DSS compliance where card data is involved, and ensure your deployment meets applicable banking and lending regulations.
- **Open-source software does not make a deployment compliant.** **FinAegis** is a reference platform, not a bank or licensed financial service. **Apache Fineract** is production-grade, but requires a sponsor bank or license to operate as a financial service. **Hyperswitch** handles payment orchestration but does not hold funds. **Open Source Bank** is a developer foundation—you still need a banking partner for FDIC insurance and regulatory coverage.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Embedded-Financial-Services&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Embedded-Financial-Services&type=date&legend=top-left)

## 💖 Support

Thank you for visiting **Awesome Embedded Financial Services**! 🙏 If you found this curated list helpful:

- ⭐ **Star** this repository to bookmark it and help others discover it
- 🍴 **Fork** it to customize or contribute new platforms and open-source tools
- 📢 **Share** it with fellow fintech developers and platform engineers
- ☕ **Buy me a coffee** on my [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

**Made for fintech developers, platform engineers, and organizations building embedded financial infrastructure.**  
Let's make embedded financial services more open, auditable, and developer-friendly.
