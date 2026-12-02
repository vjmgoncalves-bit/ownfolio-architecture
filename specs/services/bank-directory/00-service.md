# 00 · The service and what it may learn

**Status:** draft · **ADRs:** 0001 · **Issue:** [#1](https://github.com/vjmgoncalves-bit/ownfolio-bank-directory/issues/1)

## Purpose

The OwnFolio app lets a household add a bank account by typing the bank's
name and picking it from suggestions with the bank's logo. This service
publishes the bank list and the logos for that search. It is the first
server OwnFolio operates, so it is held to the app's privacy promise: no
OwnFolio server ever receives ledger data, and any network access is
opt-in, visible and free of holdings and balances (app `CORE-001`,
`CORE-005`).

## Rules

- **SVC-001** The service has no user accounts, no API keys, no write API and
  no way to receive anything from a client except the path it requests. It
  never receives ledger data, names, IBANs, balances or the household
  country. For the OwnFolio-hosted copy, spec 05 (`TOK-008`) amends this
  once ADR 0005 is accepted: a purchase proof at the token issuer and one
  token at the redeemer.
- **SVC-002** Clients request static files only: `GET` (and `HEAD`) of
  `/v1/manifest.json` and `/v1/shards/<prefix>.json`. Query strings, cookies
  and request headers are not forwarded to the origin and do not change the
  response, so they cannot carry data into the service or bust its cache.
  One exception, decided by the owner on 2026-11-30: CloudFront's normalised
  `Accept-Encoding` (`gzip`, `br` or none) may be part of the cache key and
  forwarded to the origin, so the files can be served compressed
  (`SHARD-009`). No other request header is forwarded. For the
  OwnFolio-hosted copy, shard requests also carry the signed URL query
  parameters of `TOK-001`, checked by CloudFront and never forwarded.
- **SVC-003** Nothing logs individual requests: CDN standard and real-time
  logs are off, storage access logging is off, there is no WAF logging and
  no audit logging of reads on the bucket. Only aggregate metrics (request
  counts, bytes, error rates) are kept.
- **SVC-004** Responses set no cookies and load nothing from third parties.
  They allow cross-origin `GET` from any origin, so the app's web build can
  read them.
- **SVC-005** The service is static files on a CDN. Adding code that runs per
  request (functions, an API, a database lookup) needs an accepted ADR that
  shows it keeps `SVC-001` to `SVC-004`. ADR 0005 (proposed) is that ADR
  for the token issuer and redeemer (`TOK-008`).
- **SVC-006** The published files are public. Anyone may mirror them or run
  the generator and host their own copy, within the source licences
  (`DIR-003`); the app's base URL is a build setting.

## Open questions

- None of its own. See the other specs.
