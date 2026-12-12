# D1-R11 — Mobile wallet and ECO deposit safety

**Status: PARTIAL; fail-closed paths confirmed.**

- ECO address-generation methods throw `UnsupportedError` pending authenticated deposit monitoring.
- ECO deposit WebSocket monitoring returns an unsupported/error stream because the archived backend route does not prove authenticated session binding.
- An ECO address-unlock endpoint remains, but it does not re-enable deposit address generation or monitoring.
- Wallet UI, balances and financial models exist; client code is not accepted as ledger authority.

Open: full wallet/deposit/withdraw/transfer API and ledger state-machine trace. No balance-correctness claim is made.