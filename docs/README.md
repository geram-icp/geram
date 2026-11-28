# GERAM Documentation

This directory contains governed documentation for GERAM and its ecosystem. The current integrated target architecture is **v3.0.0**, documented under [architecture/v3.0.0](architecture/v3.0.0/README.md).

## Document hierarchy

1. **Architecture baseline** — domain responsibilities, sources of truth, ICP technical design and cross-project contracts.
2. **Operating-domain specifications** — guarantee, finance, identity, settlement, tokenization, energy/MRV, AI/risk, security and institutional governance.
3. **Delivery controls** — roadmap, acceptance gates, evidence register and release records.
4. **Historical material** — previous README, implementation baselines, snapshots and archived decisions.

## Precedence

For target-state architecture, use v3.0.0 unless a later approved architecture decision supersedes it. Historical baseline documents remain evidence of what was recorded at the time; they are not silently rewritten by a newer target design. Existing source code and deployed systems must be assessed independently before a target-state document is treated as implemented behavior.

Where documents conflict:
- a legal or regulatory requirement prevails over a technical proposal;
- the authorized institutional decision prevails for the institution's own obligations;
- the designated domain source of truth prevails for its own state;
- a frozen implementation baseline remains unchanged until a documented change request and impact analysis approve modification;
- the newest approved Architecture Decision Record (ADR) prevails over an unapproved proposal.

Use **Repository-observed**, **Baseline-recorded**, **Implemented, test-evidenced**, **Integrated, test-evidenced**, **Deployed, verified**, **Target / planned** and **Blocked / pending specification**. Do not use "production-ready", "certified", "guaranteed", "live" or "fully integrated" without evidence and an accountable owner.

Do not delete backups, snapshots, baseline reports or prior README material as part of ordinary documentation work. Archive and cleanup operations require separate provenance checks and explicit impact review.
