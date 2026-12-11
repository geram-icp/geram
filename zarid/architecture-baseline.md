# ZARID Target Architecture Baseline

Status: working baseline for architecture review; not an implementation authorization.

## 1. Product direction

ZARID is being designed as a ZAR-centered international financial ecosystem / neobank platform. The intended scope includes retail and corporate accounts, ZAR-denominated holding and savings workflows, payments, salary and merchant flows, treasury, trade finance, investment, crowdfunding, tokenized assets, RWA/NFT certificates, and cross-border services.

All banking, card, payment-scheme, correspondent, exchange, and country-specific services are feasibility targets until partner access, legal permissions, technical APIs, and geographic eligibility are verified. No sanctions or regulatory restrictions may be bypassed.

## 2. Core platform

- Preserve Bicrypto Core capabilities as the starting platform baseline.
- Build a dedicated ZARID extension layer for financial controls, ledger integrity, security, ICP/NFID integration, and ZAR-specific business logic.
- Use a modular-monolith approach initially, with clear domain boundaries that permit later service extraction.
- Do not assume the checked-in repository corresponds to the latest Bicrypto release; verify deployed and source versions before planning upgrades.

## 3. ICP and identity

- ICP is the primary blockchain infrastructure target.
- Evaluate DFINITY-maintained SDKs, agents, standards, examples, and infrastructure from https://github.com/dfinity/.
- Evaluate GERAM-ICP repositories, including https://github.com/geram-icp/geram and related repositories, before reuse.
- Assess ICRC token standards, Canister architecture, transaction verification, cycles, monitoring, upgrades, and recovery.
- Assess NFID and Internet Identity for authentication and identity workflows.
- Keep authentication, authorization, transaction approval, and cryptographic signing as separate security concerns.
- Other chains may be supported through controlled adapters; they must not undermine the ICP-first architecture or create ambiguous asset ownership.

## 4. Ledger, assets, and settlement

- Define one authoritative internal financial ledger with immutable journal semantics, idempotency, balanced postings, reconciliation, and audit trails.
- Treat the ledger as the authoritative internal accounting record; separately verify on-chain balances and external provider balances.
- Do not equate database balances, cached balances, exchange balances, and on-chain balances.
- Separate customer liabilities, safeguarded assets, treasury assets, liquidity, fees, and provider exposures.
- ZAR denomination/reference accounting is distinct from actual settlement currency, payment rail, network, and executable liquidity.
- Cross-chain transfers require explicit asset identity, network identity, confirmation policy, custody model, and reconciliation controls.

## 5. Financial ecosystem scope

Target domains for feasibility and architecture review:
- Retail and corporate accounts, balances, statements, transfers, savings, salary, and treasury.
- IRR/ZAR conversion and domestic payment integrations through legally authorized Iranian banking and payment participants.
- ZAR payment gateways, merchant acquiring, QR/mobile payments, billing, and agent/representative workflows.
- Potential international card program through licensed issuing and processing partners and subject to scheme/country approval.
- Trade and commercial workflows, including import/export orders, documentary flows, and trade finance.
- International banking/exchange connectivity, subject to country-by-country licensing, sanctions, AML/KYC, and partner due diligence.
- Crowdfunding, investment funds, supply-chain finance, tokenization, NFT/RWA certificates, and marketplaces, each subject to securities, custody, issuer, and investor-protection analysis.

## 6. Market and exchange adapters

- Binance, KuCoin, and XT are optional alternative Spot liquidity providers.
- The documented Bicrypto design allows only one active Spot provider among these three at a time; no simultaneous active-provider assumption or per-market provider failover is made.
- Any provider switch requires a complete customer-asset/liability reconciliation and settlement plan before switching.
- Provider adapters remain independent of ICP infrastructure and the ZAR treasury.
- Require independent reconciliation of customer liabilities against provider assets, operational outcome verification, exposure limits, legal eligibility, and controlled incident response.
- Internal Ecosystem markets, external Spot execution, and on-chain DEX execution are distinct execution venues and must not be conflated.

## 7. Data, APIs, and presentation

- Use controlled ZARID APIs and WebSocket feeds for application-facing data.
- Market charts and analytics must not have authority over the ledger, custody, settlement, or order execution.
- Separate market-data freshness and provider health from financial-system health.
- Record data provenance, timestamps, reference-rate side, spread, and source for conversion displays.

## 8. Security, risk, and compliance

Required design areas include:
- Key management, signing boundaries, least privilege, multi-factor controls, privileged access, and auditable administration.
- Customer asset safeguarding, reserve/liquidity management, reconciliation, withdrawal controls, and incident response.
- AML/KYC, sanctions screening, transaction monitoring, fraud, dispute handling, chargebacks, consumer protection, and data protection.
- Legal and licensing review for each jurisdiction, product, payment rail, issuer, card scheme, and financial intermediary.
- Business continuity, backup, recovery, Canister upgrade governance, and change management.

## 9. Architecture review governance

Each module is reviewed individually. A general agreement to continue review is not approval of a module. The review record must distinguish verified existing behavior from proposed ZARID extensions and unresolved assumptions. No production changes, deployments, or irreversible operations are authorized by this document.
