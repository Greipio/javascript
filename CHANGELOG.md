# Changelog

## 3.0.4 — 2026-12-31

### Changed

- Updated dependencies: axios 1.22.0 → 1.23.0, @types/node 20.17.57 → 26.6.12, webpack 5.105.0 → 5.114.4, ts-jest 29.3.4 → 29.4.16.
- Upgraded TypeScript to 6.0.3 for `@types/node` 26 compatibility.
- Dependabot PRs now routed to maintainers; scheduled version updates disabled (security updates only).
- README CDN example now points to `v3.0.4`.

## 3.0.0 — 2026-03-19

### Breaking

- **Greip API v2** base URL and routes (`https://v2.greipapi.com`).
- **Bearer** authorization; removed legacy `key` in request payloads where applicable.
- Unwraps v2 `success` / `data` responses for callers.
- Updated paths for lookup, scoring, country, ASN, IBAN, email, phone, profanity (POST), and payment fraud (POST).
- Consumers must use v2 property names (`ip.address`, `number` for ASN, `is_valid`, `risk_level`, etc.).

### Changed

- Tests require `GREIP_TOKEN` and assert v2 shapes.
