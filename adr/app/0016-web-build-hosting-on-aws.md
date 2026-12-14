# 0016 · The web build is hosted on the project's AWS account

**Status:** accepted · **Date:** 2026-12-14 · **Specs:** `12-accounts.md` (`ACCT-038`, `ACCT-062`); the bank directory service's `05-premium-tokens.md` (`TOK-017`, `TOK-018`) · **Issue:** app #30 (owner question 7)

## Context

Release 0.2.0 is desktop web first: the Flutter web build in a desktop
browser, with Premium bank search free in a web beta (`ACCT-062`). The
web build needs a place to be served from. That choice is also a
security choice:

- The tokens the web build holds live in the browser storage of the
  address (origin) it is served from (`ACCT-038`, `ACCT-062`). Any other
  page served from the same origin could read them.
- The token issuer's and redeemer's function URLs accept browser calls
  only from the origins in the tokens stack's web origins setting
  (`TOK-017`). That setting must name exactly this origin, added by a
  merged PR and applied by the IT admin (`TOK-018`).
- A new origin starts with empty storage and needs another backend PR,
  so the origin should be stable.
- The page must send no referrer (`ACCT-062`) and should be served with
  its own security headers.
- The project promises not to track its users (`CORE-005`). The bank
  directory already runs with no request logs (banks `SVC-003`).

## Decision

Serve the web build as static files from a private S3 bucket in
`eu-central-1`, behind a CloudFront distribution of its own, in the
project's AWS account. It is provisioned only through CloudFormation
from the app repository and applied by the IT admin, as the bank
directory's stacks are (banks ADR 0003, ADR 0009).

- **Its own origin.** At first the distribution's own `cloudfront.net`
  host name, over `https://` only; a custom domain may come later, as a
  separate change that also moves the web origins setting. That
  `https://` origin is the value the bank directory's tokens stack gets
  in `WebOrigins`.
- **No visitor logs.** No CloudFront standard or real-time logs, no S3
  server access logs, no WAF logging; only aggregate metrics.
- **Its own response headers.** A response headers policy sends
  `Referrer-Policy: no-referrer` (in addition to the page's own meta
  tag), HSTS, `X-Content-Type-Options: nosniff`, a frame policy that
  forbids embedding, and a content security policy that allows scripts
  only from the site itself and connections only to the site, the bank
  directory's distribution and the token function URLs. The exact policy
  is set by the hosting work order and checked by the security reviewer.
- **Publishing.** A GitHub Actions workflow on the app repository's
  `main` builds the web build with the release values of the two build
  settings (`BANK_DIRECTORY_URL`, `BANK_DIRECTORY_SIGNED`, owner question
  8 of app issue #30), and uploads it through a deploy role it assumes
  with GitHub OIDC. The role can only put the site's files and invalidate
  the distribution. It trusts the account's one existing GitHub OIDC
  provider.
- **Cost.** Within the free tiers of S3 and CloudFront for a beta;
  covered by the account's existing cost budget.

## Alternatives considered

| Option | Origin | Headers | Logs | Work |
| :--- | :--- | :--- | :--- | :--- |
| **A. GitHub Pages with a custom domain** | Own, only with a custom domain; the default `github.io` address is shared by every Pages site of the account, which could read the tokens | Meta tags only, no response headers | GitHub keeps visitor logs | Least |
| **B. S3 and CloudFront on the project's account** (chosen) | Own (`cloudfront.net` host name) | Full control | None (off by configuration) | A template, a deploy role, a workflow |
| **C. Another static host** (for example Cloudflare Pages or Netlify) | Own | Through a headers file | The provider's own | Little, but a new provider and account |

B is the only option that keeps every request about the app inside the
same region, account, provisioning and no-logs rules as the bank
directory, with response headers the project controls. A was rejected
because it gives no control over headers or logs and, without a custom
domain, shares its origin. C was rejected because it adds a provider
with its own logging for no gain over B.

## Consequences

- The model gains the area `web` with `ownfolio.web.host` (bucket,
  distribution, policies) and `ownfolio.web.host.publisher` (the
  workflow and its deploy role).
- The app repository gains an `infra/` folder with the site's template
  and the bootstrap template of its deploy role. The owner applies the
  bootstrap (IAM), the IT admin applies the site stack.
- The bank directory repository gets one PR that sets `WebOrigins` to the
  distribution's `https://` origin once the stack exists (`TOK-017`,
  `TOK-018`).
- A hosting work order in the app repository builds all of this; app
  WO-0021's live check waits for it.
