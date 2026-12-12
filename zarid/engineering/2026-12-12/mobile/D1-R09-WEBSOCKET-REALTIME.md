# D1-R09 — Mobile WebSocket and realtime authorization

**Status: PARTIAL; client-side containment verified, backend authorization remains unverified.**

- Only support calls `AuthenticatedWebSocketConnector`; no private notification WebSocket callsite was found.
- Native connector now fails closed unless access token, session ID and CSRF token are all present; all three are sent as handshake headers.
- Browser/Web path relies on same-origin cookie behavior; actual origin/cookie policy was not runtime-tested.
- Client headers do not prove that the backend enforces identity or per-ticket ownership.

Open: verify support route auth metadata, origin/session checks, per-ticket ownership and reconnect behavior against backend source/runtime.