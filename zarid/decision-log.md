# ZARID Architecture Decision Log

This log records decisions explicitly approved in architecture discussions. Conditions remain binding.

## Approved

### ADR-001 — Preserve Bicrypto Core with ZARID extension layer
Status: Approved.

Preserve standard Bicrypto Core capabilities and introduce a dedicated ZARID extension layer for ledger, security, ICP, NFID, and ZAR-specific controls. This does not approve an automatic upgrade to a different Bicrypto major version.

### ADR-002 — Binance as optional Spot provider
Status: Approved with conditions.

Binance may be supported as an optional Spot liquidity provider, independent of ICP infrastructure and the ZAR treasury. Require customer-liability/backing reconciliation, independent operational verification, and legal/geographic eligibility.

### ADR-003 — KuCoin as optional Spot provider
Status: Approved with conditions.

KuCoin may be supported as an optional replacement Spot provider. Require backing reconciliation, separate Main/Trade account controls, independent operational verification, and legal/geographic eligibility.

### ADR-004 — XT as optional Spot provider
Status: Approved with conditions.

XT may be supported as an optional replacement Spot provider. Require backing/customer-liability reconciliation, independent operational verification, a complete settlement plan before switching, and legal/geographic eligibility.

### ADR-005 — Mutually exclusive Spot provider selection
Status: Approved as a design constraint based on documented Bicrypto behavior.

Treat Binance, KuCoin, and XT as alternatives, not simultaneously active providers. The documented design permits one active Spot provider globally among these three; do not assume per-market provider selection or automatic failover. Provider changes require a complete settlement plan.

### ADR-006 — Chart Engine integration
Status: Approved with conditions.

Use Chart Engine as a chart presentation and technical-analysis layer through controlled ZARID market-data APIs/WebSockets. It must not access or control the financial ledger, custody, settlement, or independent order execution. Audit licensing/provider changes, assess settings synchronization, and verify compatibility with the deployed Bicrypto version before implementation.

## Pending / not approved

### EcoSystem Core
Status: Pending review; not approved.

Continue detailed review of the module's actual market, asset, wallet, order execution, pricing, fee, settlement, and ledger behavior. Evaluate how it could support ZAR-denominated internal markets and ICP-native assets, while keeping internal matching distinct from external Spot and on-chain DEX execution.

### Other Bicrypto addons and financial products
Status: Pending individual review.

No blanket approval is granted to the remaining modules, addons, protocols, payment integrations, cards, banking connections, or investment products.

## Cross-cutting conditions

- ICP is the primary blockchain infrastructure target; other chains require controlled adapters.
- NFID and Internet Identity are identity integration targets, with authentication separated from transaction-signing permissions.
- The authoritative ledger, external-provider assets, treasury, and on-chain balances must remain separately identifiable and reconcilable.
- DFINITY and GERAM-ICP source repositories are evaluation sources, not automatically trusted dependencies. Review exact revision, license, maintenance, security, and compatibility before adoption.
- Banking, payment, card, trade-finance, and cross-border capabilities are feasibility targets subject to partner, legal, licensing, sanctions, AML/KYC, and geographic checks.
- No implementation or production change is authorized by architecture approval alone; implementation needs separate scoped approval.

## ADR-007 — Canonical final.zip baseline
Status: Approved as the project baseline, based on the user's explicit direction and verified archive identity.

The sole canonical archive is the previously supplied and fully reviewed `final.zip`, served at `https://zarid.ir/final.zip` and located on the server at `/var/www/zarid-download/final.zip`. Verified size: 93,470,232 bytes; 53,159 ZIP entries; SHA-256: `2f8fd2ae59d2d87bf77f09026bdcb8db11d399523bf4df544d144a4e5a36dddf`; ZIP integrity: PASS. The earlier snapshot archive is not a replacement baseline. Do not repeat full archive analysis unless the hash changes or the user requests it. No parallel project structure or roadmap may be introduced.

## ADR-008 — ZAR-specific product architecture
Status: Approved as target scope; individual financial products and integrations remain subject to separate legal, technical, partner and production approval.

ZARID's target product domains include ZAR-denominated accounts and FX, ledger/treasury/reconciliation, ICP/ICRC, NFID/Internet Identity, merchant payments, ZAR crowdfunding, decentralized investment funds, GERAM RWA/NFT profit-sharing and credit certificates, international ZAR transfers, ZAR FX/bank-account propositions, insured ZAR wallets, cards through licensed partners, and trade finance. A product is ZAR-native only when ZAR materially determines its accounting, asset, liquidity, settlement, risk or commercial function. No product claim implies backing, redemption, insurance, bank deposit, card acceptance or legal ownership without enforceable contracts and evidence.

## ADR-009 — Source-of-truth and staged delivery discipline
Status: Approved.

The final.zip archive defines the existing application structure; `architecture-final.md` defines the canonical target architecture and roadmap. Preserve Bicrypto Core where safe, implement ZARID-specific capabilities in its extension/domain layer, and use a modular monolith with strict boundaries. All work must map to an existing archive path/module and an approved roadmap item. The 12 integrated workstreams are a coordinated discovery/design structure, not authorization to launch all domains within 12 weeks. Production changes remain separately gated.

## ADR-010 — ZAR and ICP deployment safety
Status: Approved as a hard control.

Previously supplied ZAR technical metadata (ICRC-1/2/3, 3 decimals, zero stated fee, stated supply, legacy Canister ID) must be verified against authoritative Canister/source evidence before use. The recorded `mainnet_deployment_authorized=false` remains a stop condition. No mainnet deployment, migration, mint/burn, controller change or production token operation without separate explicit authorization.


## ADR-011 — Market growth, commercial distribution and developer ecosystem
Status: Approved as a target-architecture requirement; implementation and activation remain separately gated.

ZARID shall include market intelligence, marketing/campaign operations, CRM, sales, customer success, partner/agency management, referral/commission administration, growth analytics and a governed developer ecosystem (portal, sandbox, APIs/SDKs, webhooks, certification and product directory/marketplace) as first-class logical domains. These capabilities integrate with the modular monolith and existing identity, compliance, payments, ledger and analytics boundaries.

MLM is not presumed lawful or enabled. Referral and multi-level compensation are separate plan types; MLM remains disabled until jurisdiction-specific legal review, transparent plan design, anti-pyramid/fraud controls and separate explicit approval. Commissions are liabilities calculated by a dedicated domain and posted only through approved ledger commands. Agents, agencies and developers receive no custody, treasury, signing or ledger-write authority. Market success is measured by verified, reconciled ZAR utility and repeat usage, not vanity metrics.

This ADR authorizes documentation and design only, not implementation, campaigns, recruitment, partner activation, commission payments, grants, marketplace publication or production API issuance.


## ADR-012 — One ZARID product across web, Android and iOS (2026-12-12)

**Status:** Accepted as target architecture and design baseline; implementation and release remain separately gated.

ZARID shall be delivered as one coordinated product through the web client at `zarid.ir`, Android and iOS. All clients share the same backend domain authority, identity/customer model, versioned API contracts, financial state machines, ledger authority, capability policy, product terminology and release governance. Platform-specific presentation and device integrations are permitted; duplicated client-side business/financial rules are not.

The existing Modular Monolith remains the target backend unless evidence and a separately approved ADR justify a change. Contract-first API governance is required: inventory actual handlers and client calls, publish verified OpenAPI contracts, generate Dart and TypeScript clients, test compatibility and use controlled adapters for legacy routes. No route migration is inferred from matching path names.

Mobile sessions are per-device sessions for the same identity, with platform secure storage and server-side revocation. Financial state and balances remain server/ledger authoritative. Real-time events are non-authoritative updates and require reconciliation with server state.

The current mobile archive's demo endpoint, Android release manifest/signing, placeholder refresh-token and sensitive-log findings remain release blockers. iOS release configuration requires separate verification. This ADR authorizes documentation and design only; no source changes, deployment, signing, store submission, mainnet action or Production release is authorized.
