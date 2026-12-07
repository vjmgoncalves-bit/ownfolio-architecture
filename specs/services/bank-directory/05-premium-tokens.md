# 05 · Premium access with anonymous tokens

**Status:** draft · **ADRs:** 0005, 0009, 0010 · **Issue:** [#7](https://github.com/vjmgoncalves-bit/ownfolio-bank-directory/issues/7) · **Schemas:** `factory/schemas/token-keys.schema.json` (planned, WO-0016) · **Fixtures:** `factory/fixtures/tokens/` (planned) · **Work orders:** WO-0008 to WO-0018

## Model

```
rotation function (monthly) ──▶ next month's issuer key (SSM) + /v1/token-keys.json (S3)
app ──GET /v1/token-keys.json──▶ CloudFront (public, cached, the same for everyone)
app ──purchase proof + blinded token requests──▶ issuer (Lambda URL) ──▶ blind signatures
web build ──web beta request + blinded token requests──▶ issuer (while the beta is on, TOK-015)
app ──one token──▶ redeemer (Lambda URL) ──▶ CloudFront signed URL policy, at most 15 minutes
app ──signed URL──▶ CloudFront /v1/shards/<prefix>.json (cached, from S3)
```

The issuer knows who bought Premium but never sees the tokens it signs. The
redeemer and CloudFront see tokens and shard prefixes but not who bought
them. The issuer's keys are published in one file that every client gets
from the CDN, so the issuer cannot give one buyer a key of their own and
recognise their tokens later. The app's side is `ACCT-038` in the app's
spec 12 and app WO-0021.

During the web beta (`TOK-015` to `TOK-018`), the desktop web build gets
tokens with no purchase: it sends a web beta request that carries nothing
about the caller, and the issuer signs out of one shared daily budget, so
there is no per-user state to keep. The tokens are the same as bought
ones, under the same key, so the redeemer cannot tell them apart.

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
  stay public, each through a cache behaviour of its own exact path; every
  other path, the default behaviour included, requires the same signature,
  so a path that does not match a public file is never served unsigned
  (amended for release 0.2.0, proposed: spec question 17). This amends
  `SVC-002` for the OwnFolio-hosted copy: the three signed URL query
  parameters (`Policy`, `Signature`, `Key-Pair-Id`) are checked by
  CloudFront, never forwarded to the origin and left out of the cache key.
  The cache policy WO-0005 built already does this for every query string
  (`QueryStringBehavior: none`, shared by every behaviour), and
  `SVC-002`'s one exception, CloudFront's normalised `Accept-Encoding`, is
  unchanged.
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
  (`TOK-012`). The URLs allow CORS for `POST` as `TOK-017` says (amended
  for release 0.2.0; it was "from any origin"), with no credentials, and
  set no cookies. Each function is limited to 10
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
  execution environment, not per request. No private key or secret is ever
  in the repository, a stack parameter, a stack output, an environment
  variable or a log; the CloudFront public key is committed in
  `infra/template.yaml` (amended for release 0.2.0, proposed: spec
  question 17; it said "No key"). The issuer keys rotate by the rotation
  function, not by hand (decided by the owner, 2026-11-30). The HMAC
  secret, the Google key and the CloudFront key pair are created once by
  the owner, following `infra/README.md`, and replaced only if one is
  exposed, by a procedure written there: a new CloudFront public key is
  added to the key group by a reviewed `infra/` change before the redeemer
  uses it, and the old one is removed at least 15 minutes later; a new HMAC
  secret takes effect only on the first day of a month.
- **TOK-008** The amendments, which hold for the OwnFolio-hosted copy once
  ADR 0005 is accepted: `SVC-001` allows a purchase proof or a web beta
  request (`TOK-015`) at the issuer and one token at the redeemer, and
  nothing else. `SVC-002` allows the signed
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
  made it. CloudFront serves it from the bucket through a cache behaviour
  of its own exact path, publicly, with the manifest's CORS and
  `Cache-Control` (`SHARD-009`) (amended for release 0.2.0, proposed: spec
  question 17; it said "through the default behaviour"). It is written
  only by the rotation function, never by the publish workflow, and the
  manifest does not change. The app uses the issuer only with a key
  listed there and checks every signature it gets under that key before
  it keeps the token. The file is part of the `/v1/`
  contract (`SHARD-001`): app WO-0021 reads it.
- **TOK-010** A rotation function in `eu-central-1` runs on a monthly
  schedule, on the 20th at 00:00 UTC, and can also be started by hand. Each
  run creates the next month's issuer key if it does not exist, deletes the
  keys older than the previous month, and rewrites `/v1/token-keys.json`;
  running it twice gives the same result. It is the only writer of the
  issuer key parameters and of that file, and its role can do nothing else.
  It is not reachable from the internet and writes no logs (`TOK-005`).
  When the stacks are first applied, the IT admin starts it once so the
  current month has a key (decided by the owner, 2026-11-30). Because it
  writes no logs, a failed run is seen only through one CloudWatch alarm
  in `eu-central-1` on the function's `Errors` metric: statistic `Sum`,
  period one hour, one evaluation period, threshold `>= 1`, missing data
  treated as not breaching. The alarm emails the owner through an SNS
  topic in the tokens stack (`TOK-013`); the owner's address is the stack
  parameter `OwnerEmail`, given when the stack is applied and never
  committed to a repository, a default or a stack output. The alarm is
  counted in `OPS-008` (amended for release 0.2.0 by adding the alarm,
  decided by the owner, 2026-12-07).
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
  - Any other proof is refused, except the web beta request of `TOK-015`
    while the beta is on. Desktop and web builds get a purchase proof
    later (app ADR 0007), through a spec change. The store checks stay as
    written here for the release that ships the phone apps (WO-0009).
- **TOK-014** Until the app's privacy notice describes the issuer's
  processing (open question 3), the OwnFolio-hosted issuer accepts **only
  store test purchases** (App Store sandbox and TestFlight, Google Play
  licence testers; `TOK-011`) and refuses every production proof with the
  same answer as any other refused proof. Which kinds it accepts is a
  setting of the issuer's stack, off for production by default, and is
  turned on only by a spec change in a later release (release 0.1.0,
  decided by the owner, 2026-11-30). The redeemer, the signed shards and
  the app behave the same for tokens bought either way.
  Amended for release 0.2.0 (draft): the setting is a list of proof kinds,
  each named once: `store-test` (the store test purchases above) and
  `web-beta` (`TOK-015`). `store-production` is not a value it can take
  until the spec change above. The template's default is the empty list,
  so a stack applied without the setting accepts nothing. Until WO-0009
  is merged, a store proof is refused whatever the setting says. A value
  the issuer does not know makes it accept nothing (it never guesses).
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
    the schedule and the rotation alarm with its SNS topic and email
    subscription (`TOK-010`; the alarm amended into this list for release
    0.2.0), and a private bucket for the functions' code,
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

### Web beta (release 0.2.0, draft)

The owner's decisions of 2026-12-01 (Decisions): the desktop web build
comes first, and its users get Premium free during a web beta, with no
purchase, a tight monthly limit and a switch to turn it off. The owner
answered how (Decisions, open questions 11 to 16): "All as recommended".

- **TOK-015** A **web beta request** is an issue call (`TOK-003`) whose
  `proof` is exactly `{"kind": "web-beta"}`, with no other field. The
  issuer accepts it only while `web-beta` is in its accepted proof kinds
  (`TOK-014`) and the budget setting of `TOK-016` is valid; otherwise it
  refuses it with the same answer as any refused proof. It carries
  nothing about the caller, and the issuer keeps no state about any
  caller: no decision is based on, and nothing is stored from, the
  caller's IP address, any request header (`Origin`, `User-Agent`,
  `Referer`, `Accept-Language` or any other), the time of the call or
  anything else about it, and there is no counter per IP address, per
  hash of an IP address, per device or per browser (decided by the owner, 2026-12-01). A
  web beta call carries 1 to 10 token requests (decided by the owner, 2026-12-01); more
  is malformed, and nothing is signed or counted. The tokens use the
  current month's key and the fixed challenge of `TOK-002`, like bought
  tokens, so the redeemer (`TOK-004`, unchanged) cannot tell a beta token
  from a bought one. The request is not a secret and is not tied to the
  web build: any client may send it, and `TOK-016` is what limits it.
- **TOK-016** The web beta has one shared budget, a setting of the tokens
  stack: `B` tokens per calendar month (UTC), an integer from 31 to
  10,000, set to 3,100 at first (decided by the owner, 2026-12-01). The issuer signs at most
  `floor(B / 31)` beta tokens per UTC day, so a month never exceeds `B`
  and a client that empties one day's budget empties only that day
  (decided by the owner, 2026-12-01). It counts them in one row per UTC day in the purchase
  count table of `TOK-003`, under a key that no HMAC of `TOK-003` can
  equal (`web-beta#` and the day), holding only that key, the day, the
  count and a TTL at the end of the following UTC day. The count is
  increased with a conditional write, so two calls at the same time
  cannot pass the budget together. A call that asks for more than is left
  today is refused whole, with the answer of `TOK-003` and the number
  left today; a refused or malformed call is not counted. A budget
  outside 31 to 10,000, or missing, turns the web beta off. Purchase
  quotas (`TOK-003`) are counted apart and are unchanged.
- **TOK-017** The issuer's and the redeemer's function URLs answer
  cross-origin requests through the function URL's own CORS
  configuration, not the functions' code: allowed origins exactly the
  ones in the tokens stack's web origins setting, each `https://` and a
  host (and a port only if not 443), with no path and no wildcard
  (decided by the owner, 2026-12-01; the setting is empty until the web build's address
  exists); method `POST`; request header `content-type`; no
  credentials; no exposed headers; preflight answers cached for 7,200
  seconds. An empty setting allows no browser origin. The functions add
  no `Access-Control-*` header themselves and answer with
  `Cache-Control: no-store`. A preflight (`OPTIONS`) signs, counts and
  spends nothing. CORS is not the limit on who may call (a client that is
  not a browser ignores it); it stops other web pages from using a
  visitor's browser to call the functions and read the answers. The
  static files keep `SVC-004` (cross-origin `GET` from any origin),
  `/v1/token-keys.json` and signed shard requests included, and a shard
  request that CloudFront refuses (`TOK-001`) carries the same CORS
  headers where CloudFront allows it, so the web build can tell a refusal
  from being offline; where it does not, the app treats an unreadable
  answer as a refusal (app `ACCT-043`).
- **TOK-018** The off switch is the accepted proof kinds setting of
  `TOK-014`. The functions read it, the budget (`TOK-016`) and the web
  origins (`TOK-017`) from their configuration, set by the tokens stack,
  so a stack update takes effect from the next call, with no code change.
  Turning the web beta **off** or lowering its budget reduces what the
  service gives away, so the IT admin may apply it on the owner's word,
  recorded on the issue, without waiting for a PR; a PR then makes the
  value the repository records for the tokens stack match within 7 days
  (decided by the owner, 2026-12-01). In an emergency the IT admin may also set the
  issuer's reserved concurrency to 0 on the owner's word, which stops all
  issuing (and the cost of a flood of refused calls) until a merged PR
  restores it. Turning it **on**, raising the budget and adding a
  web origin are applied only from a merged PR through a change set
  (ADR 0010). Turning it off does not withdraw tokens already issued:
  they stay valid until their key leaves the redeemer's window
  (`TOK-002`, at most 62 days; decided by the owner, 2026-12-01): the beta has no key
  of its own, so every token stays in one anonymity set.

## Fixtures plan

Fixtures live in `factory/fixtures/tokens/` with ids `tokens/<name>`, and
validate against `factory/schemas/fixture.schema.json`. None is written yet:
the RFC test vectors could not be fetched from this session
(`www.rfc-editor.org` was refused by the network policy), and the others
need test keys the Software Developer generates. `verified` stays `false` until a human
has compared the values with their source.

| Fixture | Covers | Cases | Source of expected values | Work order |
| :--- | :--- | :--- | :--- | :--- |
| `factory/fixtures/tokens/rfc9578-vectors.json` | `TOK-002` | The token type 0x0002 issuance vectors (key, challenge, nonce, blind, token request, token response, token) and the matching RSABSSA vectors | RFC 9578 Appendix A and RFC 9474 Appendix A, copied verbatim from www.rfc-editor.org | WO-0008 |
| `factory/fixtures/tokens/redeem.json` | `TOK-002`, `TOK-004` | Under the RFC 9578 test key, with a given "now": a valid token; one signature bit flipped; an unknown key id; a key two months old; a token for another challenge; the same token a second time; wrong length, wrong token type, extra fields. Each with the expected answer (accepted, refused or malformed) | Derived from the RFC token by the rules' definitions; each change named in the case | WO-0017 (verification), WO-0011 (spent table) |
| `factory/fixtures/tokens/token-keys.json` | `TOK-009` | A valid file (previous, current, next key), one with a key id that does not match its key, one with a missing current key, one with an unknown field | The schema and RFC 9578's key encoding, keys from the RFC test vector | WO-0016 |
| `factory/fixtures/tokens/quota.json` | `TOK-003` | Starting counts and requests: 50 then 10 accepted, then 1 refused with 0 left; 51 or 0 requests malformed; 59 used and 2 asked refused with 1 left and nothing counted; the last second of a month and the first of the next (UTC); TTL of a row | The definition in `TOK-003` | WO-0010 |
| `factory/fixtures/tokens/signed-url-policy.json` | `TOK-001` | Given "now" and a host: the exact custom policy text and its expiry (rounding at 00, 59 and 60 seconds), and the signature under a test RSA key | The CloudFront Developer Guide's custom policy format; the signature computed independently with `openssl` by the Software Developer, command in `source` | WO-0011 |
| `factory/fixtures/tokens/purchase-proofs.json` | `TOK-011` | App Store: a valid JWS; wrong bundle id; wrong product; revoked; expired subscription; a chain to another root; a bad signature; a sandbox transaction. Google Play: API answers for purchased, pending, cancelled, refunded, active and expired subscriptions. Each with accepted or refused and the purchase id | Field names from Apple's App Store Server documentation (JWSTransaction) and the Google Play Developer API reference; test certificates and JWS made by the Software Developer with a test root (never a real purchase or a real key) | WO-0009 |
| `factory/fixtures/tokens/web-beta.json` | `TOK-014`, `TOK-015`, `TOK-016` | With the setting `[]`, `["web-beta"]`, `["store-test"]` and `["web-beta", "nonsense"]`: `{"kind":"web-beta"}` accepted or refused; a beta proof with an extra field, 0 and 11 token requests: malformed. With `B` = 3,100 (100 a day): 90 used and 10 asked accepted (count 100); then 1 asked refused with 0 left; 95 used and 10 asked refused with 5 left and nothing counted; the last second of a UTC day and the first of the next; the last day of a 28-day and a 31-day month; `B` of 30, 10,001 and missing (beta off); the row's key, attributes and TTL. Each with the expected answer and count | The definitions in `TOK-014` to `TOK-016` (numbers decided by the owner, 2026-12-01). Written by WO-0018 before the code | WO-0018 |

Rules covered by tests rather than fixtures: `TOK-017` (the function URLs'
CORS, and that the functions set no `Access-Control-*` header) and
`TOK-018` (the settings come from the stack, the default accepts nothing)
by `test/infra_test.dart` and the functions' unit tests (WO-0013,
WO-0018); `TOK-001` (trusted key group),
`TOK-005`, `TOK-006`, `TOK-007`, `TOK-012`, `TOK-013` by
`test/infra_test.dart` on the templates (WO-0013, WO-0014); `TOK-010` by
unit tests of the rotation function with a fake parameter store and bucket
(WO-0012), and its alarm, topic and `OwnerEmail` parameter (no default) by
`test/infra_test.dart` on the tokens stack (WO-0013).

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
- **Desktop web first, Premium free in a web beta** (decided by the
  owner, 2026-12-01, issue #7): "I want to focus on the Desktop web
  version first. the app will come later." The Flutter web build in a
  desktop browser is the first target; the phone store apps come later.
  Desktop web users get Premium bank search in a free web beta: a beta
  issuer with no purchase, a tight per-month limit, and a switch to turn
  it off later (`TOK-015` to `TOK-018`). The store checks of `TOK-011`
  stay specified for the phone apps; their work order (WO-0009) waits.

- **An alarm on failed key rotations** (decided by the owner,
  2026-12-07, issue #7: "Yes, add the alarm"): one CloudWatch alarm in
  `eu-central-1` on the rotation function's `Errors` metric, `Sum >= 1`
  over one hour, missing data not breaching, emailing the owner through an
  SNS topic whose address is the `OwnerEmail` stack parameter, never
  committed (`TOK-010`, `TOK-013`, `OPS-008`). The functions write no logs
  (`TOK-005`), so without it a failed rotation is silent, and if no run
  succeeds before the 1st the issuer answers "try later" for the whole
  month. It uses the second of CloudWatch's 10 always-free alarms.

The owner answered questions 11 to 16, about the web beta, on 2026-12-01:
"All as recommended".

- **How the web beta is limited** (question 11, decided by the owner,
  2026-12-01): one shared budget, released per UTC day, with at most 10
  tokens per call and no per-user state (`TOK-015`, `TOK-016`). The issuer
  stores no personal data for the beta; the worst abuse is a lost day of
  free search, answered by the off switch. Not a per-call cap alone
  (unlimited tokens), not a proof of work (stops only casual scripts), not
  a per-IP counter (stores pseudonymous personal data and blocks shared
  addresses), not invitation codes (links one code's calls; kept as the
  next step if the budget is abused).
- **The numbers** (question 12, decided by the owner, 2026-12-01): `B` =
  3,100 a month (100 a day) and 10 token requests per call; the IT admin
  may change `B` within 31 to 10,000 without a spec change (`TOK-016`,
  `TOK-018`).
- **The switch** (question 13, decided by the owner, 2026-12-01): off and
  lower on the owner's word, on and higher only from a merged PR, and an
  emergency stop by setting the issuer's reserved concurrency to 0
  (`TOK-018`).
- **Tokens issued before the switch is off** (question 14, decided by the
  owner, 2026-12-01): they stay valid until their key leaves the
  redeemer's window, at most 62 days; no separate beta key (`TOK-018`).
- **Web origins** (question 15, decided by the owner, 2026-12-01): only
  the origins in a stack setting, empty until the web build's address
  exists (`TOK-017`).
- **A notice for the web beta** (question 16, decided by the owner,
  2026-12-01): the web build says, where Premium is offered, that the
  beta asks the issuer for tokens and sends nothing about the user; the
  full notice of question 3 waits for purchases. A lawyer confirms it, as
  for question 3.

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
Questions 11 to 16, about the web beta, are decided (above). Question 17
was raised by the architect for banks WO-0014 on 2026-12-07 and blocks
that work order.

3. **GDPR notice before launch.** The issuer processes purchase data, so
   it is personal-data processing under the GDPR. The app's privacy notice
   must say what the issuer receives (the proof), what it stores (`TOK-003`:
   an HMAC of the purchase id, the month and a count, deleted after the
   following month), that Google Play proofs are checked with Google, and
   that nothing about searches is linked to a purchase. A note for the
   owner, to be done before the issuer accepts production proofs; not a
   design choice.

17. **Signed by default, and "no private key"** (raised by the architect
    for banks WO-0014, 2026-12-07). Two wording changes, both proposed in
    the rules above and marked "proposed":
    - `TOK-001` and `TOK-009`: the two public files each get a cache
      behaviour of their own exact path, and every other path, the
      default behaviour included, requires the signature. Today's text
      serves `/v1/token-keys.json` through the default behaviour, which
      must then stay public; the bucket lets CloudFront read the shards
      too, so a shard requested through an encoded path that CloudFront
      does not match to `/v1/shards/*` (for example `%2F` for the `/`)
      could reach the bucket through that public behaviour and be served
      unsigned. Whether CloudFront and S3 actually behave that way could
      not be checked from the design session; denying by default makes it
      not matter. It costs nothing (cache behaviours are free) and changes
      nothing for a client.
    - `TOK-007`: "No key is ever in the repository" becomes "No private
      key or secret", because the same rule puts the CloudFront public key
      in `infra/template.yaml`.
    Recommendation: **yes** to both. If no, banks WO-0014 keeps the
    default behaviour public and its live check records what CloudFront
    answers for an encoded shard path.
