# Canonical Working Baseline Transition — 2026-12-12

## Owner-designated working archives

The owner explicitly designated these two Library archives as the canonical engineering baselines for continued work. They supersede the earlier original ZIPs as the active development inputs. They are **working baselines only**, not release candidates.

| Target | Library path | Size | Owner-provided SHA-256 |
|---|---|---:|---|
| Web | `/HamiFund/final-zarid-offline-working.zip` | 93,469,205 bytes | `a6fd311d49fdf53cfb36f39c3e297cb58f0529ee2fc5002a1cd1dcbaadfad99d` |
| Mobile | `/HamiFund/zarid-mobile-offline-working.zip` | 11,254,798 bytes | `7c1cce17ebec467a8d5db136d3b174f43c37c4bd0c9646282e082bb2819db726` |

Reported archive inventories:
- Web: 10 modified files; 53,159 ZIP entries.
- Mobile: 41 modified files, 3 new files; 3,642 ZIP entries.

## Verification performed in this session

- Library root listing confirmed both exact filenames under `/HamiFund/`.
- Listed byte sizes match the owner-provided sizes above.
- Attempted raw-byte materialization of both Library files. The Files service returned: `This Project file does not have an authorized raw-byte materialization path.`
- Consequently, SHA-256 was **not independently recomputed in this session**. The hashes above are recorded as owner-provided identifiers, not as newly verified cryptographic results.
- No archive contents were changed. No server, production, database, wallet, provider, Mainnet, or app-store operation was performed.

## Engineering decision

1. Use only these two owner-designated archives as active web/mobile engineering baselines.
2. Do not use the former `final.zip` or `zarid-mobile.zip` as active development inputs.
3. Preserve the two working baselines; make subsequent changes in traceable versioned work products.
4. Do not describe either working archive as release-ready or uploadable.
5. Continue the existing release gates. Stage 0 and backend source provenance remain open/blocking; full builds and integration verification remain outstanding.
6. No server commands or deployment work during this engineering phase. Deployment requires separate explicit owner approval after final verification.

## Next critical work

- Resolve a supported raw-byte access path for the two Library archives, then recompute SHA-256 before inspecting or changing contents.
- Recover exact backend source/build provenance before any backend clean/build/remediation.
- Continue the API contract, fiat webhook, ledger/idempotency, SPOT order/deposit, withdrawal/reversal, WebSocket authorization, and mobile signing/toolchain reviews.
