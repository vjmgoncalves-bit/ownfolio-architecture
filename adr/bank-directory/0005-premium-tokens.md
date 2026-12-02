# 0005 · Premium access with anonymous tokens and short-lived signed URLs

**Status:** proposed · **Date:** 2026-11-27, revised 2026-11-30 · **Spec:** `05-premium-tokens.md` · **Issue:** [#7](https://github.com/vjmgoncalves-bit/ownfolio-bank-directory/issues/7)

## Context

The owner made the app's bank search a Premium option and chose anonymous,
unlinkable tokens to check it (app ADR 0010, `ACCT-038`). Until now the
service was static files with no per-request compute (`SVC-005`) and no way
to tell clients apart (`SVC-001`). The service must now refuse shards to
clients without Premium, without learning which buyer searched, and it
should stay within AWS's always-free offers.

## Decision

- **Tokens.** Privacy Pass (RFC 9576) with publicly verifiable blind RSA
  tokens (RFC 9578, token type 0x0002, RSA 2048). The issuer key rotates
  every month; a token is valid only under the key it was issued with, for
  the month it was issued and the next.
- **Published keys.** The issuer's public keys are in one public file,
  `/v1/token-keys.json`, served by CloudFront from the bucket, so every
  client sees the same keys and the issuer cannot tag a buyer with a key of
  their own. A scheduled rotation function makes each month's key inside
  AWS and rewrites that file (decided by the owner, 2026-11-30).
- **Issuer.** One Lambda function behind a Lambda function URL in
  `eu-central-1`. It checks a store purchase proof, counts the purchase's
  tokens for the month in DynamoDB under a hash of the purchase id, and
  returns blind signatures. It never sees the tokens it signs.
- **Redeemer.** A second Lambda function URL takes one token, checks the
  signature, records the token's nonce in a DynamoDB table of spent tokens
  (with a TTL past the key's lifetime), and returns a CloudFront signed URL
  policy valid for 15 minutes for `/v1/shards/*`. The policy carries only an
  expiry, nothing about the token or the client.
- **Purchase proofs.** App Store signed transactions, checked offline
  against Apple Root CA - G3, and Google Play purchases, checked with the
  Google Play Developer API (decided by the owner, 2026-11-30). 60 tokens
  per purchase per month (decided by the owner, 2026-11-30).
- **Shards stay static.** CloudFront serves shards only with a valid
  signature (a trusted key group), still from S3, still cached, and still
  with query strings left out of the cache key and the origin request. The
  manifest stays public.
- **No logs.** Neither function writes logs: their role has no
  `logs:CreateLogStream` or `logs:PutLogEvents`, so even the runtime's
  START and END lines are dropped. Only aggregate Lambda and DynamoDB
  metrics are kept (`SVC-003`).
- **Stacks and who applies them** (ADR 0009, ADR 0010). The CloudFront
  public key and trusted key group go in the service stack. The functions,
  function URLs, tables, schedule and code bucket go in a tokens stack in
  `eu-central-1`, applied by the IT admin. The functions' execution roles
  are IAM, so they go in a tokens bootstrap stack the owner applies. The
  GitHub deploy role is not widened (`TOK-013`).
- **This amends `SVC-001`, `SVC-002`, `SVC-005`, `OPS-001` and `OPS-002`**
  as spec 05 states (`TOK-008`). The
  generator and the data stay open (`SVC-006`): only the OwnFolio-hosted
  copy asks for a token.

## Alternatives considered

- **Lambda@Edge checks a token on every shard request**: no extra round
  trip, but no free tier, a deploy in `us-east-1`, and one token spent per
  shard.
- **CloudFront Functions check the token**: free, but they cannot verify RSA
  signatures.
- **The redeemer returns the shard itself**: one call instead of two, but
  every Premium search then runs compute and skips the CDN cache.
- **Signed cookies instead of signed URLs**: they would make the app send a
  cookie, against `SVC-004` and app `ACCT-041`.

## Consequences

- Always-free fit: Lambda (1M requests and 400,000 GB-seconds a month) and
  DynamoDB (25 GB, 25 read and 25 write capacity units) cover thousands of
  users. CloudFront signed URLs cost nothing extra.
- The redeemer sees one token and the client's IP address at redemption,
  and CloudFront sees the shard prefixes in the 15 minutes after it. Both
  happen under the same IP address. That is no more than CloudFront already
  saw before, and nothing links them to a purchase.
- The issuer handles purchase proofs, so it is personal-data processing
  under the GDPR. It stores only a hash of the purchase id and a monthly
  count, and the privacy notice says so.
- The CloudFront signing key, the issuer's RSA keys, the HMAC secret and
  the Google Play service account key live in SSM Parameter Store as
  `SecureString` parameters under the AWS managed key (`TOK-007`). Standard
  parameters are free; Secrets Manager and customer managed KMS keys are
  not, so neither is used.
- DynamoDB is free only with provisioned capacity within its always-free
  units, so a burst of redemptions can be throttled; the app then falls
  back to the Standard field (`ACCT-043`; decided by the owner,
  2026-11-30).
- The IT admin's execution role in the app repository's `ops/aws/` needs
  the actions for Lambda, DynamoDB, the schedule and CloudFront keys, and
  `iam:PassRole` on the tokens bootstrap roles. That is an owner-approved
  change in the app repository.
