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
