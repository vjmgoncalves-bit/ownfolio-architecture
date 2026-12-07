# 04 · Hosting and operations

**Status:** draft · **ADRs:** 0001, 0003 · **Issue:** [#1](https://github.com/vjmgoncalves-bit/ownfolio-bank-directory/issues/1)

## Model

```
GitHub Actions (main) ──OIDC──▶ deploy role ──▶ S3 bucket (private, eu-central-1)
                                                   │ Origin Access Control
                                                   ▼
                                  CloudFront (HTTPS, compression, no logs) ◀── app
```

## Rules

- **OPS-001** The service runs on AWS as one CloudFormation stack in
  `eu-central-1`, `infra/template.yaml`, and its 5xx alarm (`OPS-008`) as one
  stack in `us-east-1`, `infra/monitoring.yaml`, because CloudFront publishes
  its metrics only there (ADR 0009). The service stack holds a private S3
  bucket in `eu-central-1` with Block
  Public Access on, readable only by a CloudFront distribution through Origin
  Access Control; the distribution serves HTTPS only, uses a cache policy that
  ignores query strings, cookies and headers (`SVC-002`), a response headers
  policy for CORS and `Cache-Control` (`SVC-004`, `SHARD-009`), and the
  cheapest price class that covers Europe. Premium tokens add a tokens
  stack and a tokens bootstrap stack in `eu-central-1` (`TOK-013`).
- **OPS-002** The stack fits AWS's always-free offers: CloudFront's monthly
  free data transfer and requests, a few MB of S3 storage, and no per-request
  compute (`SVC-005`) other than the token functions of spec 05, which stay
  within Lambda's and DynamoDB's always-free offers (`TOK-006`). It has an AWS Budgets alarm that emails the owner at
  USD 1 and at USD 5 of forecast monthly cost.
- **OPS-003** Logging follows `SVC-003`. The template enables none of the
  logs it forbids, and a CI test fails if it does.
- **OPS-004** A publish runs only from `main`, after the PR is merged: build,
  validate every file against the schemas, check the size budget
  (`SHARD-007`), and compare with the live manifest; it stops if any country
  loses more than 5% of its entries or the total drops by more than 2%,
  unless the merged PR carries the label `allow-large-removal`. It then
  uploads the shards, uploads the manifest last, and invalidates only the
  manifest's path.
- **OPS-005** Deploys use GitHub's OIDC provider and a role that trusts only
  this repository's `main` branch through its `publish` environment, and can only
  put the `/v1/` objects in the bucket and create invalidations on the
  distribution. The IT admin applies every merged change under `infra/`
  from `main` through a CloudFormation change set, with its own Identity
  Center identity, never the root user (ADR 0010, amending ADR 0009). No
  long-lived AWS keys exist. The OIDC provider and the
  role are created once by the owner from `infra/bootstrap.yaml`, following
  `infra/README.md`.
- **OPS-006** The service has no SLA. The app works without it (app
  `ACCT-043`). A failed publish leaves the previous files in place.
- **OPS-007** Every IAM policy in `infra/` names its actions and resources
  exactly: no `*` in an action or a resource. A CI test fails on a wildcard
  (ADR 0004). The bucket and every stored copy of the directory stay in
  `eu-central-1`.
- **OPS-008** Besides the budget alarms (`OPS-002`), the account has AWS Free
  Tier usage alerts turned on, and the service has exactly two CloudWatch
  alarms, each emailing the owner through SNS: one on the distribution's
  5xx error rate (above 5% for 15 minutes) in `infra/monitoring.yaml`
  (`OPS-001`), and one on the token rotation function's errors in the
  tokens stack (`TOK-010`). Together they use 2 of CloudWatch's 10
  always-free alarms, and everything here stays within the always-free
  allowances (ADR 0004) (amended for release 0.2.0; it was one alarm, on
  the 5xx rate; decided by the owner, 2026-12-07).

## Decisions

- (decided by the owner, 2026-11-27, issue #1: "go with recommendations"): the service starts on its `*.cloudfront.net` address, and moves to a
  project domain before the first public app release. Code stays AGPL-3.0
  and `factory/schemas/` Apache-2.0, as in the app. The region is
  `eu-central-1` (`OPS-001`).
- (decided by the owner, 2026-11-29, issue #1: "yes, yes, a", to the three
  questions of WO-0005's design): the 5xx alarm and its topic go in a
  second stack in `us-east-1`, `infra/monitoring.yaml`, and ADR 0009 is
  accepted (`OPS-001`, `OPS-008`); the deploy role only uploads the `/v1/`
  objects and invalidates, and the owner applies template changes by hand,
  with the object paths named with `?` (`OPS-005`, `OPS-007`); WO-0006
  publishes only after the token work order (spec 05) merges, so shards are
  never served unsigned (`TOK-001`).
- (decided by the owner, 2026-11-30, issue #1: "Yes, allow gzip/Brotli
  header"): `infra/template.yaml` keeps `EnableAcceptEncodingGzip` and
  `EnableAcceptEncodingBrotli`, which put CloudFront's normalised
  `Accept-Encoding` in the cache key and forward it to the origin; `SVC-002`
  is amended with that one exception (`SHARD-009`).
- (decided by the owner, 2026-11-30, issue #1: "Pin main in the AWS role"):
  the deploy role trusts a subject that names this repository, the `publish`
  environment and the `publish.yaml` workflow on `main`, using the
  documented `include_claim_keys` `repo`, `context` and `job_workflow_ref`;
  the `publish` environment's `main`-only deployment branch rule is a second
  lock (`OPS-005`).
- (decided by the owner, 2026-12-07, issue #7: "Yes, add the alarm"): a
  second CloudWatch alarm, on the token rotation function's errors, in the
  tokens stack in `eu-central-1`; with the 5xx alarm it uses 2 of
  CloudWatch's 10 always-free alarms (`OPS-008`, `TOK-010`).

## Open questions

8. **AWS account.** Not a choice but a step for the owner: create or choose
   the account and run the one-time bootstrap (`OPS-005`, WO-0005). The
   current free tier terms are checked in WO-0005 before deploying.
