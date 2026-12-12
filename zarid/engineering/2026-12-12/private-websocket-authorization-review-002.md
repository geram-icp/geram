# ZARID Stage 0 — Private WebSocket Authorization Review 002

Date: 2026-12-12
Status: CONFIRMED STATIC P0 SECURITY FINDING — BACKEND SOURCE PROVENANCE STILL OPEN
Canonical archive SHA-256:
- Web: `2f8fd2ae59d2d87bf77f09026bdcb8db11d399523bf4df544d144a4e5a36dddf`
- Mobile: `0db876c81a3cf52539aa1a460cf1cb91264cf7899e5cddaeec7728e69e33b971`

## Finding WS-AUTH-001 — private WebSocket routes trust caller-supplied identity when route auth metadata is absent

The archived compiled WebSocket dispatcher at `opt/zarid-deploy/backend/dist/src/handler/Websocket.js` invokes the authentication middleware only inside the `if (metadata.requiresAuth)` branch (line 95 onward). The inspected sensitive route metadata does not declare `requiresAuth: true`:
- `opt/zarid-deploy/backend/dist/src/api/finance/deposit/spot/index.ws.js`
- `opt/zarid-deploy/backend/dist/src/api/(ext)/ecosystem/deposit/index.ws.js`
- `opt/zarid-deploy/backend/dist/src/api/exchange/order/index.ws.js`
The handlers use `user.id` to select user-owned transactions, wallets, or orders. The archived route registry can therefore construct identity from the non-authenticated request context; the client-supplied `userId` query parameter is not a valid authentication factor.

### Affected archived clients
- Web order service: `opt/zarid-deploy-staging/frontend-544/services/orders-ws.ts`, lines 123–127, appends `?userId=${userId}` to the private order WebSocket.
- Web ECO deposit page: `opt/zarid-deploy-staging/frontend-544/app/[locale]/finance/deposit/client.tsx`, line 552, appends caller user ID.
- Web SPOT deposit page: same file, line 721, appends caller user ID.
- Mobile SPOT deposit: `lib/features/wallet/data/datasources/spot_deposit_remote_datasource.dart`, lines 111–141, obtains the cached user ID, appends it to the URL and sends only a User-Agent header.
- Mobile ECO deposit: `lib/features/wallet/data/datasources/eco_deposit_remote_datasource.dart`, lines 453–474, follows the same query-identity pattern and sends only a User-Agent header.

## Impact and severity
P0 / release-blocking. A caller may be able to claim another user's identity at the WebSocket layer and access user-scoped order/deposit monitoring or trigger actions associated with the selected identity, depending on each handler's subscription protocol and downstream checks. This must be treated as an authorization boundary failure, not merely a transport issue. The exact exploitability and reachable effects require controlled non-production tests after backend source recovery.

## Required permanent remediation
1. Make authentication mandatory by default for private WebSocket routes; public market-data routes must be explicitly allowlisted.
2. Set `requiresAuth: true` on all private user/order/wallet/deposit routes and fail closed if authentication context is absent.
3. Derive user identity exclusively from verified server-side session/token context. Ignore or reject `userId` query parameters for authorization.
4. For mobile WebSockets, pass the documented access/session/CSRF credentials through supported handshake headers; never substitute a cached user ID.
5. Bind every subscription to authenticated principal + authorized resource; validate ownership on every subscribe/command and every emitted message.
6. Add tests for unauthenticated, forged-userId, cross-user subscription, expired session, CSRF/session mismatch, reconnect and revoked-session cases.
7. Verify market-data WebSockets remain public only where intended and expose no private balances, orders, deposits or account state.

## Containment status
No permanent backend or canonical archive changes were made. Previous offline working copies applied limited client containment only; those are not complete, not release candidates and not approved for upload. Client-side changes cannot close this backend authorization defect.

## Evidence and validation
- Direct inspection of compiled WebSocket dispatcher and three route handlers.
- Direct inspection of original web and mobile private WebSocket connection code.
- No live exploit attempt, no external connection, no server access, no customer data, no database mutation, no provider call, no restart and no transaction.
- Backend maintainable source mapping and runtime provenance remain unresolved. Do not build or clean the backend until source-to-dist provenance is established.

## Acceptance criteria
This finding stays OPEN until the backend source remediation is reviewed, all regression tests pass in a disposable non-production environment, and both web and mobile clients are verified against the authenticated protocol. No P0 finding may be waived for release.
