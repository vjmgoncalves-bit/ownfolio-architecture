# 13 · Web build hosting

**Status:** draft · **ADRs:** app 0016 · **Issue:** [ownfolio-app #30](https://github.com/vjmgoncalves-bit/ownfolio-app/issues/30) (owner question 7)

## Model

```
GitHub Actions (main, web-publish) ──OIDC──▶ deploy role ──▶ S3 bucket (private, eu-central-1)
                                                                │ Origin Access Control
                                                                ▼
            browser ◀── CloudFront (HTTPS, own headers, no logs) ─┘
               │
               └──▶ bank directory and token functions (other origins, Premium only)
```

Release 0.2.0 is desktop web first: the Flutter web build in a desktop
browser, with Premium bank search free in a web beta (`ACCT-062`). This
spec says where that build is served from and how it is published. The
web build's tokens live in the browser storage of the origin it is served
from, so that origin is a security boundary (app ADR 0016). The bank
directory's own hosting is the service's spec 04 (`OPS`); this spec
follows its posture (no request logs, one narrow deploy role, free tier)
and names the service's rules it borrows.

## Rules

- **WEB-001** The web build is served only from its own `https://`
  origin: a private S3 bucket in `eu-central-1` behind a CloudFront
  distribution of its own, in the project's AWS account (app ADR 0016),
  at first on the distribution's own `cloudfront.net` host name. Nothing
  but the web build is ever served from that origin, because its browser
  storage holds the web beta's tokens (`ACCT-038`, `ACCT-062`). It is
  provisioned only by CloudFormation from the app repository: the site
  stack `ownfolio-web` (`infra/web.yaml`), applied by the IT admin through
  a change set from `main`, and the bootstrap stack
  `ownfolio-web-bootstrap` (`infra/web-bootstrap.yaml`, IAM only), applied
  by the owner. A custom domain is a later, separate change that also
  moves the token functions' web origins (the service's `TOK-017`,
  `TOK-018`).
- **WEB-002** The bucket has all four Block Public Access settings on,
  object ownership `BucketOwnerEnforced` and SSE-S3 encryption, and no
  website hosting, versioning, lifecycle, logging, notification,
  replication, inventory, analytics or metrics configuration. Its policy
  allows exactly one thing: the CloudFront service principal, only for
  this distribution (`aws:SourceArn`), may `s3:GetObject` the bucket's
  objects. No `s3:ListBucket`, so a missing path is a 403, never a
  listing. The distribution reaches the bucket only through its Origin
  Access Control, signing every request (SigV4, always).
- **WEB-003** No visitor logs of any kind (`CORE-005`, as the service's
  `SVC-003`): no CloudFront standard logs (legacy or log delivery), no
  real-time logs, no S3 server access logs, no WAF, no CloudTrail data
  events for the bucket, and no additional CloudFront metrics; only the
  default aggregate metrics. No code runs at the edge (no CloudFront
  Functions, no Lambda@Edge).
- **WEB-004** The distribution redirects HTTP to HTTPS, allows only `GET`
  and `HEAD`, compresses, has the default root object `index.html`, uses
  price class `PriceClass_100`, has no alternate domain name, one origin
  (the bucket) and no custom error response. Every cache behaviour uses
  the site's cache policy (`WEB-005`) and response headers policy
  (`WEB-006`) and no origin request policy, so nothing a browser sends
  (query string, cookie, header) reaches the bucket.
- **WEB-005** The cache policy puts nothing from the request in the cache
  key except CloudFront's normalised `Accept-Encoding` (gzip and Brotli):
  no query string, cookie or other header. Its minimum, default and
  maximum TTL are all one year (31536000 seconds), so CloudFront keeps
  each file until a publish invalidates it (`WEB-011`), whatever the
  file's own `Cache-Control` says to browsers.
- **WEB-006** The response headers policy overrides the origin and sends:
  `Referrer-Policy: no-referrer` (besides the page's meta tag,
  `ACCT-062`); `Strict-Transport-Security` with a `max-age` of one year
  (31536000) and `includeSubDomains`, without `preload`;
  `X-Content-Type-Options: nosniff`; `X-Frame-Options: DENY`; and the
  content security policy of `WEB-007`. It sets no CORS headers (no other
  origin reads the site) and no `Server-Timing` header.
- **WEB-007** The content security policy is exactly:
  `default-src 'none'`; `script-src 'self' 'wasm-unsafe-eval'`;
  `style-src 'self' 'unsafe-inline'`; `font-src 'self'`; `img-src 'self' data: blob:`;
  `connect-src 'self'` followed by the bank directory's origin and the
  token issuer's and redeemer's origins; `manifest-src 'self'`;
  `base-uri 'self'`; `form-action 'none'`; `frame-ancestors 'none'`;
  `object-src 'none'`. `'wasm-unsafe-eval'` is the only relaxation in
  `script-src`: never `'unsafe-eval'`, `'unsafe-inline'`, a nonce for
  inline script, `data:` or a wildcard host. The three connection origins
  are parameters of the site stack with no default, each `https://` and a
  host only (no path, no wildcard). The IT admin gives them when applying
  the stack, from the outputs of the bank directory's stacks, and keeps
  them on later updates; they are never committed, like
  `BANK_DIRECTORY_URL`. `'unsafe-inline'` is allowed in `style-src`
  because Flutter's web engine writes `<style>` elements at run time;
  blocking them logs a content security policy violation on every load
  and can hide the engine's text-editing input and reset its semantics
  styles.
- **WEB-008** The web build requests nothing from any host but its own
  origin, except the bank directory and the token functions, and those
  only while Premium is on and online search is allowed (`ACCT-042`).
  CanvasKit and every other web resource of the engine are bundled in the
  build, not loaded from Google's CDN (no request to `gstatic.com` or any
  other Google host), and the app's fonts are bundled (`UI-003`). The
  engine never downloads fallback fonts: a character that no bundled font
  has is shown as a box. The page registers no service worker.
- **WEB-009** The published build is a release build from `main`,
  compiled to JavaScript with dynamic code generation off (Flutter's
  `--csp`), with the CanvasKit renderer, bundled web resources (`WEB-008`),
  no source maps, no content hashes in file names and the base path `/`.
  It is built with the release values of `BANK_DIRECTORY_URL` and
  `BANK_DIRECTORY_SIGNED`, held as repository variables (public values,
  never secrets), so the build job reads them without entering the
  `web-publish` environment (`WEB-012`), and never committed.
- **WEB-010** The bank directory and the token functions must be on
  other origins than the web build: the browser client sends with
  `withCredentials` false, which is fetch's `credentials: 'same-origin'`,
  not `'omit'`. So the publish stops, and publishes nothing, when
  `BANK_DIRECTORY_URL` is set and is not an `https://` URL, or its origin
  is the web build's own origin. And the web build itself turns Premium
  off (the Standard field, `ACCT-037`, no request) when the base URL's
  origin is the page's own origin.
- **WEB-011** Each publish overwrites the files of the build under their
  fixed names, so nothing piles up in the bucket. Each file is uploaded
  with its own `Content-Type`, taken from a fixed table by file
  extension; a file whose extension is not in the table stops the
  publish before any upload. Every file gets `Cache-Control: no-cache`,
  so a browser revalidates it on every load. `index.html` is uploaded
  last, then one invalidation of the path `/*` is created (one path of
  CloudFront's 1,000 free paths a month). The publish runs on every push
  to `main` and can be run by hand on `main`.
- **WEB-012** The publish workflow (`.github/workflows/publish-web.yaml`)
  runs only on a push to `main` and by hand on `main`, never on a pull
  request; at most one run at a time, and a re-run converges. Its default
  token permissions are none. Its build job has `contents: read` only and
  no OIDC token. Only its upload job runs in the `web-publish`
  environment, whose deployment branch rule allows only `main`, and only
  that job has `id-token: write`. Every action it uses is pinned to a
  full commit SHA, with the version in a comment. It uses no secret: the
  role, the bucket and the distribution are environment variables. It
  never prints a token.
- **WEB-013** The deploy role is created only in the bootstrap stack. It
  trusts only the account's existing GitHub OIDC provider (created by the
  bank directory's bootstrap; an account has one per address; this stack
  never creates another), with `StringEquals` on the audience
  `sts.amazonaws.com` and on exactly one subject: the app repository, the
  `web-publish` environment, and the workflow file `publish-web.yaml` on
  `refs/heads/main`. The repository's OIDC subject claim is customised to
  the documented keys `repo`, `context` and `job_workflow_ref`, and the
  `web-publish` environment's `main`-only branch rule is a second lock.
  Maximum session one hour. One inline policy: `s3:PutObject` on the
  bucket's objects (`<bucket>/*`, the one `*` allowed in a resource, on
  this bucket only, because the build's file names change between
  Flutter versions) and `cloudfront:CreateInvalidation` on the
  distribution; no read, list, delete, stack or other permission, and no
  `*` in an action or in any other resource.
- **WEB-014** The web build offers Premium only when the browser has Web
  Locks (`navigator.locks`): without them every token write fails and
  refills are bounded only by the issuer's daily budget. A browser
  without Web Locks gets the Standard field (`ACCT-037`) and sends
  nothing, and the online search notice (`ACCT-042`) is not shown.
- **WEB-015** The site stays within AWS's free offers and the account's
  cost budget (the service's `OPS-002`): no resource billed by the hour,
  no alarm beyond the two of the service's `OPS-008`, one invalidation
  path per publish. A test fails when either template declares a
  resource the system model does not list, any logging, edge code or
  WAF, a wildcard in an IAM action or a resource other than the one of
  `WEB-013`, or an account id, ARN or address written as a literal.

## Out of scope for this spec

- A custom domain for the web build (a later change, `WEB-001`).
- Opening a ledger folder in a browser and the supported browsers
  (`CORE-002` for the web, release 0.2.0 decision 3), a separate app issue.
- The token functions' web origins setting (the service's `TOK-017`,
  `TOK-018`), changed by a PR in the bank directory's repository once the
  site stack exists.

## Fixtures plan

No golden fixtures: nothing here computes money. The expected values (the
content security policy, the header values, the trusted subject's shape,
the content type table) are stated in the rules. The implementing work
order (app WO-0027) checks the templates and the workflow with tests that
build their own bad inputs.

## Decisions

- **Where the web build is hosted** (decided by the owner, 2026-12-14, app
  issue #30, owner question 7, option B): a private S3 bucket in
  `eu-central-1` behind its own CloudFront distribution in the project's
  AWS account, within the free tier (app ADR 0016). Not GitHub Pages, not
  another static host.
- **The questions of app WO-0027** (decided by the owner, 2026-12-14, app
  issue #30, all as recommended):
  1. The deploy role may put objects under `<bucket>/*`, the one `*` in a
     resource, on the site bucket only (`WEB-013`).
  2. `'unsafe-inline'` in `style-src` only, and only if the build is shown
     not to start without it (`WEB-007`). Superseded by the owner's
     decision of 2026-12-15 below.
  3. No fallback font download: characters no bundled font has show as
     boxes (`WEB-008`).
  4. The content security policy's connection origins are stack
     parameters given at apply time and never committed (`WEB-007`).
  5. A redirect on the web may cost a second token; accepted, no change.
  6. Fixed file names overwritten on each publish, `no-cache` for
     browsers, CloudFront keeps files until the publish's invalidation
     (`WEB-005`, `WEB-009`, `WEB-011`).
  7. Publish on every merge to `main`, and by hand on `main` (`WEB-011`,
     `WEB-012`).
- **Where the release build values live** (decided by the owner,
  2026-12-14, app issue #30, design question 2 of app WO-0027, as
  recommended): `BANK_DIRECTORY_URL` and `BANK_DIRECTORY_SIGNED` are
  repository variables, not variables of the `web-publish` environment.
  A job reads an environment's variables only when it runs in that
  environment, and `WEB-012` keeps the build job out of it (`WEB-009`).
- **Inline styles in the content security policy** (decided by the owner,
  2026-12-15, decision card "Allow inline styles", superseding question 2
  of app WO-0027): `style-src 'self' 'unsafe-inline'`, unconditionally;
  `script-src` stays `'self' 'wasm-unsafe-eval'`, never `'unsafe-inline'`
  (`WEB-007`). Evidence from the hand check of app PR #91 (task T20): the
  release `--csp` build starts and renders under `style-src 'self'` in
  en-US, el-GR and bg-BG, but the engine's two inline `<style>` elements
  (one in `flutter-view`, one in the glass pane's shadow root) are
  blocked, logging two `style-src-elem` violations on every load, against
  the acceptance criterion of no violation in the console. With
  `'unsafe-inline'` there are no violations and the screenshots are
  pixel-identical. The security review added that the blocked styles hide
  the engine's text-editing input and reset the semantics range input,
  which T20 did not exercise.

## Open questions

None.
