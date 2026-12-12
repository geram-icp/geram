# D1-R10 — Mobile order and SPOT safety

**Status: PARTIAL; protective client behavior present, backend lifecycle remains open.**

- `OrderRemoteDataSource.createOrder` requires a non-empty server-issued order ID. Missing ID throws an explicit unknown-acceptance error; no synthetic timestamp-based ID is generated.
- Open/history order queries use authenticated `DioClient` REST calls.
- SPOT deposit address generation and deposit creation throw `UnsupportedError` until backend credit is atomic and idempotent.
- SPOT verification polls REST transaction history. Backend `COMPLETED` is not treated as proof of wallet credit; it returns a conflict/manual-reconciliation message.

Keep SPOT deposit disabled until backend fix, source evidence and integration tests are accepted.