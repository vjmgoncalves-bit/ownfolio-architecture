# 05 · Premium access with anonymous tokens

**Status:** draft · **ADRs:** 0005, 0009, 0010 · **Issue:** [#7](https://github.com/vjmgoncalves-bit/ownfolio-backend-banks/issues/7) · **Schemas:** `factory/schemas/token-keys.schema.json` (planned, WO-0016) · **Fixtures:** `factory/fixtures/tokens/` (planned) · **Work orders:** WO-0008 to WO-0017

## Model

```
rotation function (monthly) ──▶ next month's issuer key (SSM) + /v1/token-keys.json (S3)
app ──GET /v1/token-keys.json──▶ CloudFront (public, cached, the same for everyone)
app ──purchase proof + blinded token requests──▶ issuer (Lambda URL) ──▶ blind signatures
app ──one token──▶ redeemer (Lambda URL) ──▶ CloudFront signed URL policy, at most 15 minutes
app ──signed URL──▶ CloudFront /v1/shards/<prefix>.json (cached, from S3)
```

The issuer knows who bought Premium but never sees the tokens it signs. The
redeemer and CloudFront see tokens and shard prefixes but not who bought
them. The issuer's keys are published in one file that every client gets
from the CDN, so the issuer cannot give one buyer a key of their own and
recognise their tokens later. The app's side is `ACCT-038` in the app's
spec 12 and app WO-0021.

## Rules

- **TOK-001** Shards on the OwnFolio-hosted service are served only with a
  valid CloudFront signed URL made with a key of the distribution's trusted
  key group (`TOK-007`). The `/v1/shards/*` cache behaviour of
  `infra/template.yaml` requires it; a request without a valid signature is
  refused by CloudFront and never reaches the bucket. The signature uses a
  custom policy whose only statement names
  `https://<distribution host>/v1/shards/*` and a `DateLessThan` expiry,
  and nothing else: no start time, no IP address, nothing about the token
  or the client. The expiry is 15 minutes after the redemption, rounded
  down to the whole minute (UTC), so every policy issued in the same minute
  is identical. `/v1/manifest.json` and `/v1/token-keys.json` (`TOK-009`)
  stay public. This amends `SVC-002` for the OwnFolio-hosted copy: the
  three signed URL query parameters (`Policy`, `Signature`, `Key-Pair-Id`)
  are checked by CloudFront, never forwarded to the origin and left out of
  the cache key. The cache policy WO-0005 built already does this for
  every query string (`QueryStringBehavior: none`, shared by both
  behaviours), and `SVC-002`'s one exception, CloudFront's normalised
  `Accept-Encoding`, is unchanged.
- **TOK-002** Tokens follow RFC 9578, token type 0x0002 (publicly
  verifiable blind RSA with a 2048-bit key, the RFC 9474 variant RFC 9578
  names for that type). Every token uses one fixed `TokenChallenge`: token
  type 0x0002, the `issuerName` published in `/v1/token-keys.json`
  (`TOK-009`), an empty `redemption_context` and an empty `origin_info`,
  because the app fetches tokens ahead of need, never in answer to a
  challenge. There is one issuer key per calendar month (UTC). The issuer
  signs only with the current month's key, and the redeemer accepts a token
  only under the current or the previous month's key, so a token lives at
  most 62 days. The key id is the SHA-256 of the key's encoding as RFC 9578
  defines it.
- **TOK-003** The issuer accepts one purchase proof (`TOK-011`) and 1 to 50
  RFC 9578 token requests per call. It signs at most **60 tokens per
  purchase per calendar month (UTC)** (decided by the owner, 2026-11-30).
  A call that asks for more than the purchase has left this month is
  refused whole: nothing is signed, nothing is counted, and the answer gives
  only the number left. A refused proof is not counted either. The count is
  increased with a conditional write, so two calls at the same time cannot
  pass the quota together. The issuer stores only an HMAC-SHA256 of the
  store and the purchase id (`TOK-011`) under a server secret (`TOK-007`),
  the month and the count, and the row expires (DynamoDB TTL) at the end of
  the following month. It never stores the proof, the blinded requests, the
  signatures or anything about the caller.
- **TOK-004** The redeemer accepts exactly one token per call and nothing
  else (no purchase id, no device id, no cookie). It refuses a token that
  is malformed, whose signature does not verify against the fixed challenge
  of `TOK-002`, whose key is not accepted (`TOK-002`), or whose nonce is
  already in the spent-token table. Otherwise it records the nonce with a
  conditional write (so the same token cannot be spent twice at the same
  time) and a TTL of 62 days, and returns the signed URL policy of
  `TOK-001`: the policy, its signature, the key pair id and the expiry.
  A malformed call gets one answer and every refused token another, with
  no reason given, so the answer says nothing about the token beyond "not
  accepted".
- **TOK-005** No token function writes logs. Their execution roles have no
  CloudWatch Logs permissions, the templates define no log group, no Lambda
  logging configuration, no log subscription, no X-Ray tracing and no Lambda
  Insights, and a CI test fails if they do (`SVC-003`, `OPS-003`,
  `OPS-007`). This also holds for the rotation function (`TOK-010`). Errors
  are visible only as aggregate Lambda and DynamoDB metrics.
- **TOK-006** The issuer and the redeemer run in `eu-central-1` behind
  Lambda function URLs whose only check is the proof or the token itself
  (`TOK-012`). The URLs allow CORS from any origin for `POST`, with no
  credentials, and set no cookies. Each function is limited to 10
  concurrent executions with reserved concurrency (the owner checks the
  account's quota first, see Decisions). Everything stays within the always-free
  allowances of Lambda and DynamoDB: the two tables use provisioned
  capacity whose total stays within DynamoDB's always-free read and write
  capacity, with no auto scaling (decided by the owner, 2026-11-30).
- **TOK-007** Keys live in SSM Parameter Store as `SecureString` parameters
  encrypted with the AWS managed key `aws/ssm` (no customer managed KMS key,
  `OPS-002`), each readable only by the function that uses it: the issuer's
  RSA private keys (one parameter per month, readable by the issuer and
  written only by the rotation function, `TOK-010`), the HMAC secret
  (`TOK-003`, issuer), the Google Play service account key (`TOK-011`,
  issuer) and the CloudFront signing private key (redeemer). The matching
  CloudFront public key and the trusted key group are resources of
  `infra/template.yaml`. A function reads each parameter at most once per
  execution environment, not per request. No key is ever in the
  repository, a stack parameter, a stack output, an environment variable or
  a log. The issuer keys rotate by the rotation function, not by hand
  (decided by the owner, 2026-11-30). The HMAC
  secret, the Google key and the CloudFront key pair are created once by
  the owner, following `infra/README.md`, and replaced only if one is
  exposed, by a procedure written there: a new CloudFront public key is
  added to the key group by a reviewed `infra/` change before the redeemer
  uses it, and the old one is removed at least 15 minutes later; a new HMAC
  secret takes effect only on the first day of a month.
- **TOK-008** The amendments, which hold for the OwnFolio-hosted copy once
  ADR 0005 is accepted: `SVC-001` allows a purchase proof at the issuer and
  one token at the redeemer, and nothing else. `SVC-002` allows the signed
  URL query parameters of `TOK-001`. `SVC-005` and `OPS-002` allow the
  issuer and the redeemer as the only code that runs per request, and the
  rotation function, which runs on a schedule. `OPS-001` gains the stacks
  of `TOK-013`. Anyone who runs the generator and hosts the files
  themselves may serve them without tokens (`SVC-006`).
- **TOK-009** The issuer's public keys are published in
  `/v1/token-keys.json`, which follows `factory/schemas/token-keys.schema.json`
  (decided by the owner, 2026-11-30). It holds
  the `issuerName` of `TOK-002`, the issuer's and the redeemer's URLs, and
  one entry per key (month, key id, the public key encoded as RFC 9578
  says, base64url, and the time from which it signs): the previous and the
  current month's keys, and the next month's once the rotation function has
  made it. CloudFront serves it from the bucket through the default
  behaviour, publicly, with the manifest's CORS and `Cache-Control`
  (`SHARD-009`). It is written only by the rotation function, never by the
  publish workflow, and the manifest does not change. The app uses the
  issuer only with a key listed there and checks every signature it gets
  under that key before it keeps the token. The file is part of the `/v1/`
  contract (`SHARD-001`): app WO-0021 reads it.
- **TOK-010** A rotation function in `eu-central-1` runs on a monthly
  schedule, on the 20th at 00:00 UTC, and can also be started by hand. Each
  run creates the next month's issuer key if it does not exist, deletes the
  keys older than the previous month, and rewrites `/v1/token-keys.json`;
  running it twice gives the same result. It is the only writer of the
  issuer key parameters and of that file, and its role can do nothing else.
  It is not reachable from the internet and writes no logs (`TOK-005`).
  When the stacks are first applied, the IT admin starts it once so the
  current month has a key (decided by the owner, 2026-11-30).
- **TOK-011** The issuer accepts purchase proofs from two stores (decided
  by the owner, 2026-11-30):
  - **App Store:** a signed transaction (JWS) as StoreKit returns it,
    checked offline: the certificate chain in its header ends at Apple Root
    CA - G3, which the function carries, and the signature (ES256) verifies;
    the bundle id is the app's; the product id is the Premium product; it
    has no revocation date; and an auto-renewable subscription's expiry
    date is in the future. The purchase id is the original transaction id.
    Because the check is offline, a refund is noticed only through the
    revocation date of a newer transaction or the subscription's expiry.
  - **Google Play:** the package name, the product id and the purchase
    token, checked with the Google Play Developer API under a service
    account key (`TOK-007`). The purchase must be purchased or, for a
    subscription, active, and not cancelled or refunded. The issuer sends
    Google nothing but those three values. The purchase id is the purchase
    token.
  - Store test purchases (App Store sandbox and TestFlight, Google Play
    licence testers) are accepted with the same quota, and counted apart
    from production ones, because the stores' app review uses them
    (decided by the owner, 2026-11-30).
  - Any other proof is refused. Desktop and web builds get a proof later
    (app ADR 0007), through a spec change.
- **TOK-014** Until the app's privacy notice describes the issuer's
  processing (open question 3), the OwnFolio-hosted issuer accepts **only
  store test purchases** (App Store sandbox and TestFlight, Google Play
  licence testers; `TOK-011`) and refuses every production proof with the
  same answer as any other refused proof. Which kinds it accepts is a
  setting of the issuer's stack, off for production by default, and is
  turned on only by a spec change in a later release (release 0.0.1,
  decided by the owner, 2026-11-30). The redeemer, the signed shards and
  the app behave the same for tokens bought either way.
- **TOK-012** The two function URLs use auth type `NONE`. The resource-based
  permissions AWS requires for a public function URL (`lambda:InvokeFunctionUrl`
  with `lambda:FunctionUrlAuthType` `NONE`, and the invoke permission
  limited to calls through the function URL) are the only place in
  `infra/` where a principal may be `*`: only on `AWS::Lambda::Permission`
  resources of the issuer and the redeemer, only with those conditions. The
  `OPS-007` test allows exactly that and still fails on any other `*`
  (decided by the owner, 2026-11-30).
- **TOK-013** Where the token resources live and who applies them
  (ADR 0009, ADR 0010):
  - `infra/template.yaml` (`ownfolio-banks`, IT admin): the CloudFront
    public key, the trusted key group on `/v1/shards/*` (`TOK-001`), and
    `v1/token-keys.json` added to the bucket policy's readable paths.
  - A tokens stack in `eu-central-1` (IT admin): the three functions, the
    two function URLs and their permissions (`TOK-012`), the two tables,
    the schedule (`TOK-010`), and a private bucket for the functions' code,
    which the IT admin fills from the merged commit and checks against the
    SHA-256 CI prints for the same build (decided by the owner, 2026-11-30).
  - A tokens bootstrap stack in `eu-central-1` (owner): the functions'
    execution roles and any role the schedule needs. They are IAM, which
    the IT admin and its execution role cannot change; the stack's name
    ends in `-bootstrap` so the IT admin's permission set is denied it.
  - The GitHub deploy role is unchanged: it never writes a key, a
    function, its code or `/v1/token-keys.json` (ADR 0009).
  - The bucket, both tables, every parameter and the functions stay in
    `eu-central-1` (`OPS-007`). Only the CloudFront public key and key
    group are global, as CloudFront is.
  - The IT admin's CloudFormation execution role (`ownfolio-cfn-exec`, app
    repository `ops/aws/`) gains exactly the actions these resources need,
    and `iam:PassRole` on exactly the roles of the tokens bootstrap stack.
    That change is in the app repository and is approved by the owner.

## Fixtures plan

Fixtures live in `factory/fixtures/tokens/` with ids `tokens/<name>`, and
validate against `factory/schemas/fixture.schema.json`. None is written yet:
the RFC test vectors could not be fetched from this session
(`www.rfc-editor.org` was refused by the network policy), and the others
need test keys the builder generates. `verified` stays `false` until a human
has compared the values with their source.

| Fixture | Covers | Cases | Source of expected values | Work order |
| :--- | :--- | :--- | :--- | :--- |
| `factory/fixtures/tokens/rfc9578-vectors.json` | `TOK-002` | The token type 0x0002 issuance vectors (key, challenge, nonce, blind, token request, token response, token) and the matching RSABSSA vectors | RFC 9578 Appendix A and RFC 9474 Appendix A, copied verbatim from www.rfc-editor.org | WO-0008 |
| `factory/fixtures/tokens/redeem.json` | `TOK-002`, `TOK-004` | Under the RFC 9578 test key, with a given "now": a valid token; one signature bit flipped; an unknown key id; a key two months old; a token for another challenge; the same token a second time; wrong length, wrong token type, extra fields. Each with the expected answer (accepted, refused or malformed) | Derived from the RFC token by the rules' definitions; each change named in the case | WO-0017 (verification), WO-0011 (spent table) |
| `factory/fixtures/tokens/token-keys.json` | `TOK-009` | A valid file (previous, current, next key), one with a key id that does not match its key, one with a missing current key, one with an unknown field | The schema and RFC 9578's key encoding, keys from the RFC test vector | WO-0016 |
| `factory/fixtures/tokens/quota.json` | `TOK-003` | Starting counts and requests: 50 then 10 accepted, then 1 refused with 0 left; 51 or 0 requests malformed; 59 used and 2 asked refused with 1 left and nothing counted; the last second of a month and the first of the next (UTC); TTL of a row | The definition in `TOK-003` | WO-0010 |
| `factory/fixtures/tokens/signed-url-policy.json` | `TOK-001` | Given "now" and a host: the exact custom policy text and its expiry (rounding at 00, 59 and 60 seconds), and the signature under a test RSA key | The CloudFront Developer Guide's custom policy format; the signature computed independently with `openssl` by the builder, command in `source` | WO-0011 |
| `factory/fixtures/tokens/purchase-proofs.json` | `TOK-011` | App Store: a valid JWS; wrong bundle id; wrong product; revoked; expired subscription; a chain to another root; a bad signature; a sandbox transaction. Google Play: API answers for purchased, pending, cancelled, refunded, active and expired subscriptions. Each with accepted or refused and the purchase id | Field names from Apple's App Store Server documentation (JWSTransaction) and the Google Play Developer API reference; test certificates and JWS made by the builder with a test root (never a real purchase or a real key) | WO-0009 |

Rules covered by tests rather than fixtures: `TOK-001` (trusted key group),
`TOK-005`, `TOK-006`, `TOK-007`, `TOK-012`, `TOK-013` by
`test/infra_test.dart` on the templates (WO-0013, WO-0014); `TOK-010` by
unit tests of the rotation function with a fake parameter store and bucket
(WO-0012).

## Decisions

- **Monthly quota** (decided by the owner, 2026-11-30: "Yes, both
  recommended"): 60 tokens per purchase per calendar month (`TOK-003`),
  enough for two searching sessions a day.
- **Purchase proofs** (decided by the owner, 2026-11-30: "Yes, both
  recommended"): the App Store, with its signed transactions (JWS) checked
  offline against Apple's root certificate, and Google Play, checked with
  the Google Play Developer API under a service account key in Parameter
  Store (`TOK-011`, `TOK-007`). Desktop and web builds come later (app
  ADR 0007).

The owner answered the seven questions that came up while reconciling this
spec with WO-0005, ADR 0009 and ADR 0010 on 2026-11-30: "all as
recommended".

- **Where the issuer's keys are published** (decided by the owner,
  2026-11-30): in a separate public file, `/v1/token-keys.json`, written by
  the rotation function and served by CloudFront like the manifest, so
  every client sees the same keys (`TOK-009`). Not in the manifest, which
  stays the generator's deterministic output published by the deploy role
  (`SHARD-008`), and not by the issuer itself, which could then give one
  buyer a key of their own.
- **How the issuer key rotates** (decided by the owner, 2026-11-30): a
  scheduled rotation function in AWS makes each month's key, so the
  private key never leaves AWS and CI gains no AWS access (`TOK-007`,
  `TOK-010`). Not a GitHub workflow, and not by hand.
- **Store test purchases** (decided by the owner, 2026-11-30): App Store
  sandbox and TestFlight purchases and Google Play licence tester purchases
  are accepted with the same quota, counted apart from production ones,
  because the stores' app review uses them (`TOK-011`).
- **DynamoDB capacity** (decided by the owner, 2026-11-30): provisioned
  capacity within DynamoDB's always-free offer, 10 read and 10 write units
  per table, no auto scaling, so it costs nothing; a burst above that rate
  is throttled and the app falls back to the Standard field (`TOK-006`,
  `ACCT-043`). Not on-demand, which is billed from the first request.
- **Lambda concurrency quota** (decided by the owner, 2026-11-30): reserved
  concurrency of 10 per function needs the account's concurrent executions
  quota to leave 100 unreserved, so at least 120. The owner checks the
  quota and, if it is lower, asks AWS for an increase (free) before the
  tokens stack is applied (`TOK-006`, `infra/README.md`).
- **A public principal for the function URLs** (decided by the owner,
  2026-11-30): the one `*` principal allowed in `infra/` is on the two
  functions' `AWS::Lambda::Permission` resources, with the function URL
  conditions; the `OPS-007` test allows exactly that and fails on any other
  `*` (`TOK-012`). Not CloudFront in front of the functions, and not API
  Gateway, whose free tier lasts only 12 months.
- **How the functions' code reaches AWS** (decided by the owner,
  2026-11-30): a private code bucket in the tokens stack. The IT admin
  builds the code from the merged commit with the pinned toolchain and
  uploads it; its upload deny in the app repository's `ops/aws/` is
  narrowed to the shard bucket and its upload allow limited to the code
  bucket. CI builds the same code and prints its SHA-256, and the IT admin
  compares the two before applying (`TOK-013`). Not a new GitHub role, and
  not ECR.

## Open questions

Questions 1, 2 and 4 to 10 are decided (above). Question 3 is a step for
the owner before launch and does not block design or any work order.

3. **GDPR notice before launch.** The issuer processes purchase data, so
   it is personal-data processing under the GDPR. The app's privacy notice
   must say what the issuer receives (the proof), what it stores (`TOK-003`:
   an HMAC of the purchase id, the month and a count, deleted after the
   following month), that Google Play proofs are checked with Google, and
   that nothing about searches is linked to a purchase. A note for the
   owner, to be done before the issuer accepts production proofs; not a
   design choice.
