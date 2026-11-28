# GERAM Repository and Integration Status Register

**Observation date:** 2026-11-28  
**Repository reviewed:** geram-icp/geram  
**Branch reviewed:** main  
**Observed head at review:** 3eb3a0ab8ca941bd8b2cf748624cab2068df4cef  
**Scope:** Git tree and selected source/document review; not a full build, test or Mainnet audit

## 1. Status meanings

- **Repository-observed:** a file, module or directory is present in the inspected tree.
- **Baseline-recorded:** a project baseline records a test/result/decision; not rerun in this review.
- **Target / planned:** described by the architecture but not proven integrated here.
- **Pending evidence:** implementation or operational status cannot be established from reviewed artifacts.

## 2. GERAM repository observations

| Area | Observation | Status / limitation |
|---|---|---|
| Backend | backend/src/main.mo, backend/src/Protocol.mo and backend/backend.did are present | Repository-observed; no build run in this documentation change |
| Frontend | frontend contains React/Vite files, an App component and generated backend declarations | Repository-observed; not a complete UX acceptance assessment |
| ICRC-7 | backend/icrc7-mo-patched and ICRC-7 methods/interfaces appear in the backend tree/Candid | Repository-observed; deployed standard support must be checked on the actual ledger |
| Asset/rights domain | Protocol types and Candid methods cover projects, assets, certificates, collateral, economic rights, assignments, acceptances and related queries | Repository-observed; exact production behavior requires tests/deployment evidence |
| HamiFund references | HamiFund, FundAsset, FundPosition and FundTransaction-related types/interfaces appear in GERAM materials | Historical integration/reference presence; F19 boundaries assign financial-position authority to HamiFund |
| Identity/account/wallet | GERAM backend contains identity, account and wallet models/operations | Transitional overlap; NFID.ONE authority and migration boundaries must be resolved |
| Energy | Energy verification-related types and interface methods are present | Repository-observed; end-to-end MRV evidence not established by this review |
| Certificate/NFT issuance | T14-03 and T14-04 documents record PASS/CLOSED/FROZEN baselines, including direct initial-holder mint and 1:1 mapping | Baseline-recorded; not independently rerun here |
| Integration boundaries | F19-T10 and F19-T12 document domain/source-of-truth and lifecycle decisions | Baseline-recorded; preserve unless an approved ADR changes them |
| Architecture docs | v2.1.0 master reference, map, guide and multiple baselines exist | Repository-observed; v3.0.0 adds target integration/operating model |
| Repository hygiene | Large historical backup/snapshot inventory and malformed root-level artifact names are present | Needs separate provenance-based cleanup review; not changed here |

## 3. HamiFund repository

The [geram-icp/HamiFund repository](https://github.com/geram-icp/HamiFund) is present and its observed tree includes Motoko modules for account, identity, accounting, ledger, core primitives, query functions and tests, alongside architecture and governance documentation.

This is repository evidence, not proof that all fund, lending, credit, custody, production settlement or regulatory requirements are complete. Use HamiFund's own branch, release, Candid/build/test and deployment evidence.

## 4. ZAR repository

The [geram-icp/ZAR repository](https://github.com/geram-icp/ZAR) is private and was accessible through the connected GitHub context during review. Its README describes a controlled rebuild/verification phase, preserves a legacy ledger and states that a replacement ledger had not been created as part of the documented rebuild baseline. It also labels token properties as target design inputs, not a live mint/deployment authorization.

Before claiming production operation, verify the latest ZAR commit, selected official ledger release, build/test evidence, Candid, initialization arguments, deployed canister ID, controllers, Wasm hash, metadata, balances and operational controls. Do not infer current status from a historical README alone.

## 5. NFID.ONE, ZARID and FlowChain

The repository search available for this review surfaced GERAM and ZAR among the connected GERAM repositories. A dedicated ZARID, NFID.ONE or FlowChain source repository and a production integration contract were not confirmed in the inspected repository set.

Therefore these integrations are **Target / pending provider specification** in this register. This is not a claim that the services do not exist; it means their exact authoritative repositories/interfaces/deployment evidence were not established in this review.

Required evidence:
- NFID.ONE provider specification and testable authentication/signing contract;
- ZARID repository, build/release and service API map;
- FlowChain repository/interface, network and settlement/finality specification;
- end-to-end test records and verified deployment identifiers.

## 6. Historical baseline documents retained

The current tree includes docs/baselines/F19-T10_FINAL_BASELINE.md, docs/baselines/F19-T12_FINAL_BASELINE.md, docs/baselines/T14-03_FINAL_BASELINE.md and docs/baselines/T14-04_FINAL_BASELINE.md.

These documents record decisions and test claims at their respective dates. The documentation baseline does not amend or re-certify them.

## 7. Review limitations

This register is based on a Git tree inspection and selected file reads. The following were not performed: full repository clone/build/test; dependency/security scanning; full source-code audit; deployed canister inspection; Mainnet query/transaction verification; live NFID.ONE/ZARID/FlowChain provider test; legal or regulatory opinion; external ISO certification assessment.

Update this register only when new evidence is collected and link the exact commit, test, report, deployment or provider contract that supports the status change.
