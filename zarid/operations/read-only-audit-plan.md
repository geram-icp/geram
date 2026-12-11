# ZARID Read-Only Technical Audit Plan

**Status:** Approved audit scope; execution pending an authorized read-only access path  
**Date:** 2026-12-12  
**Target:** Current ZARID production deployment and its source/configuration provenance  
**Mode:** Read-only inspection only

## 1. Safety boundary

This audit must not:
- edit, create, delete, rename, or chmod application files;
- change environment variables, secrets, service configuration, firewall, DNS, or database schema/data;
- restart, reload, stop, start, or signal any service, worker, queue, or process;
- send SMS, email, webhooks, payment instructions, exchange orders, deposits, or withdrawals;
- create, revoke, rotate, or expose credentials, API keys, wallet seeds, private keys, or tokens;
- delete Redis keys, sessions, accounts, customer data, logs, or backups;
- run migrations, seeders, repair commands, package installs, builds, or deployment commands.

Inspection output must redact secrets, personal data, access tokens, session cookies, private keys, database passwords, and full environment values. Do not copy raw `.env` files or credential-bearing config into reports.

The audit may write a report artifact only to a designated audit-output location after that location is explicitly agreed. It must not write inside application, deployment, database, or customer-data directories.

## 2. Evidence categories

Every finding must be tagged:
- **Verified active:** directly observed in the running deployment and validated by a safe read-only check.
- **Present, not operationally verified:** source/config/docs indicate presence, but runtime behavior is not proven.
- **Incomplete / defective:** evidence demonstrates a functional or control gap.
- **Absent:** no evidence after a defined and documented search.
- **Unknown / inaccessible:** insufficient access or evidence; never infer absence.

Every claim should carry evidence: timestamp, host/service scope, command or read-only query identifier, and sanitized output excerpt. Record the audit operator and environment. Avoid recording sensitive values.

## 3. Work packages

### A. Deployment and version provenance
- Host OS and kernel version.
- Runtime versions and package manager metadata.
- PM2 process inventory and process metadata without environment dumps.
- Application paths, release directories, symlink targets, git commit/revision if available.
- Frontend/backend version identifiers and build metadata.
- Compare installed version with repository and archive version.
- Identify source completeness and reproducible-build risks.

### B. Services and runtime topology
- Running services and process ownership.
- Listening ports and local service dependencies.
- Reverse proxy virtual hosts and upstream mapping, with secrets redacted.
- PM2 app names, status, uptime, restart counters, and resource use.
- Redis/MySQL availability metadata without changing state.
- Queue names, worker process inventory, and scheduler inventory; do not enqueue or consume jobs.

### C. Source, API, and permission map
- Repository/working tree status, branch, commit, and tracked/untracked file counts.
- Backend route inventory and API schema/OpenAPI references.
- Frontend route inventory and role/permission usage.
- Backend authorization enforcement for sensitive actions.
- Identify API endpoints for registration, KYC, deposit, withdrawal, internal transfer, trading, wallet, admin, and callbacks.
- Do not invoke mutating API endpoints. HTTP inspection is limited to safe GET/HEAD endpoints and static documentation.

### D. Database schema and financial data flow
- Database engine/version and schema/table inventory.
- Column/index/foreign-key metadata for accounts, wallets, assets, orders, deposits, withdrawals, transfers, trades, fees, and ledger-like tables.
- Read-only inspection of table definitions and limited aggregate metadata only where safe.
- Trace code paths for each balance mutation.
- No customer-row dumps, no balance changes, no SQL writes, no locks, and no schema migrations.
- Identify whether immutable double-entry journals, idempotency keys, and transaction state machines exist.

### E. Wallet, ICP, NFID, and blockchain
- Inventory installed ICP/ICRC dependencies and adapter code.
- Identify Canister IDs, networks, standards, and configuration references only where non-secret.
- Verify integration code paths and available safe status/read endpoints.
- Never expose signing keys, seed phrases, access tokens, or controller credentials.
- Do not submit a blockchain transaction or sign a message.

### F. Exchanges and payment providers
- Identify configured provider names and enablement flags without printing credentials.
- Inspect adapter implementation, order/deposit/withdrawal paths, callbacks, and reconciliation jobs.
- Determine which Spot provider is active, without triggering provider initialization or switching.
- Preserve the one-active-provider constraint for Binance, KuCoin, and XT.
- Do not query authenticated balances if doing so could create side effects or disclose sensitive account data; no orders or transfers.

### G. Security and operations
- File ownership and permissions for application/config paths (metadata only).
- TLS certificate metadata and expiry, not private keys.
- Firewall and exposed-port inventory.
- Log retention/rotation configuration and sanitized error patterns.
- Backup inventory and timestamps; do not restore, overwrite, or delete.
- Monitoring, alerting, incident response, and disaster recovery evidence.
- Dependency vulnerability metadata from already available lockfiles/SBOM; do not install or update packages.

## 4. Required outputs

1. Executive summary with critical/high/medium/low findings.
2. Current-state architecture diagram and deployment topology.
3. Feature inventory with the five evidence categories.
4. API and permission matrix.
5. Database schema and financial-flow map.
6. Wallet/ICP/NFID/exchange/payment integration inventory.
7. Ledger, reserve, reconciliation, and withdrawal-control gap assessment.
8. Security, reliability, backup, and operational readiness report.
9. Prioritized remediation backlog with dependencies and estimated effort.
10. Explicit unknowns and evidence limitations.

## 5. Priority and severity

- **Critical:** credible risk of customer asset loss, unauthorized transfer, privilege compromise, or materially incorrect balances.
- **High:** missing reconciliation, unsafe withdrawal paths, broken authorization, exposed secrets, or inability to recover.
- **Medium:** reliability, auditability, maintainability, incomplete tests, or degraded user workflows.
- **Low:** usability, documentation, non-critical performance, and cosmetic issues.

Any critical finding must be escalated before feature expansion. The audit must not attempt automatic remediation.

## 6. Execution sequence

1. Confirm target host and authorized access method.
2. Confirm audit account is read-only and has no sudo write capability; if elevated read access is needed, use narrowly scoped approved commands.
3. Record start time, operator, host fingerprint, and scope.
4. Perform non-invasive inventory checks.
5. Inspect source and configuration with secret redaction.
6. Perform schema-only/read-only database inspection.
7. Trace financial code paths without invoking mutation endpoints.
8. Validate evidence and mark unknowns.
9. Produce sanitized report and prioritized backlog.
10. Obtain separate approval for every remediation or production change.

## 7. Access and execution limitation

No SSH/remote-shell execution capability is currently established through this ChatGPT session. Therefore, this document records the approved scope and safe execution contract; it does not claim that the server has been inspected. Execution requires an available authorized read-only connector or a user-run audit package with sanitized output returned for analysis.
