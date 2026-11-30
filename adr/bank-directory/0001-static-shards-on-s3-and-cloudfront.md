# 0001 · Static prefix shards on S3 and CloudFront, not a search API

**Status:** proposed · **Date:** 2026-11-27 · **Specs:** `00-service.md`, `02-shards.md`, `04-hosting-and-operations.md` · **App ADR:** 0009

## Context

The owner asked for a backend on AWS, preferably within free tier, and
suggested Lambda and DynamoDB, leaving the design open. The app searches as
the user types and shows logos. The service must not learn which bank a
household is looking for (app `CORE-001`, `CORE-005`).

## Decision

Publish the directory as 1,296 static JSON shards, one per two-character
prefix, with small logos inline, in a private S3 bucket behind CloudFront.
The app fetches one shard per search and ranks it on the device.

## Alternatives considered

| Option | Privacy | Cost on free tier | Work |
| :--- | :--- | :--- | :--- |
| **Static shards on S3 + CloudFront (chosen)** | Service sees two characters per search, never the pick | CloudFront always-free transfer and requests; cents for S3 | Generator plus a template; nothing runs per request |
| API Gateway + Lambda + DynamoDB search | Service sees every keystroke and, through logo requests, the pick | Lambda and DynamoDB always-free tiers; API Gateway's free tier ends after the first year | Ranking, rate limiting, log hygiene and patching per request path |
| Lambda function URL + data bundled in the function | Same as above | Always-free Lambda; no CDN caching | Less than API Gateway, same privacy problem |
| One file with the whole directory | Best: the service learns nothing | Cheapest | Several MB per first search; possible later as an offline copy |

## Consequences

- Ranking lives in the app; the shard contract and the normalization fixture
  must stay in step across two repositories (`SHARD-002`).
- There is no code running per request to secure, patch or pay for. Abuse is
  limited to downloading public files, which CloudFront absorbs and the
  budget alarm watches (`OPS-002`).
- Lambda and DynamoDB are not used. If a later feature needs them, it needs
  a new ADR under `SVC-005`.
