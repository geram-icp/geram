# D1-R05 — Mobile runtime configuration

**Status: PARTIAL; Production configuration remains BLOCKED.**

- Canonical archive had loopback API/WebSocket defaults, unsuitable for a physical handset.
- Working copy replaces these with non-production placeholders: `https://your-backend-url.com` and `wss://your-backend-url.com`.
- This is intentionally not a live endpoint. Release endpoint validation must reject placeholder/demo hosts and require HTTPS/WSS.
- Stripe publishable key is empty by default and can be injected through `ZARID_STRIPE_PUBLISHABLE_KEY`; no Stripe secret key is included.
- App config version aligned to `5.2.0`.

No verified ZARID production/staging API origin was established; no hostname was guessed.