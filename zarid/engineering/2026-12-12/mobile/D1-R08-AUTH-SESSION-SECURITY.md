# D1-R08 — Mobile authentication and session security

**Status: PARTIAL; static remediation applied, backend contract/runtime verification open.**

- Login/session credentials and cached user data use `FlutterSecureStorage`.
- `saveTokens` deletes the legacy refresh-token key rather than persisting a placeholder.
- Session renewal uses `GET ApiConstants.session` (`/api/auth/session`); the interceptor uses single-flight renewal and persists renewed access/session/CSRF values.
- Hardened 401 handling: only GET/HEAD/OPTIONS are automatically replayed. Non-safe requests are not silently re-submitted after a 401. Safe retries reload renewed session ID and CSRF headers.
- The previous placeholder-refresh-token finding was NOT REPRODUCED in this canonical archive.

Open: verify backend session response/cookie contract, expiry, rotation, revocation, CSRF and concurrency through integration tests.