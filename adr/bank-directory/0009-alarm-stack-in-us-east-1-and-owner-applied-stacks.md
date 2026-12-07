# 0009 · The 5xx alarm in its own us-east-1 stack; the owner applies stack changes

**Status:** accepted by the owner, 2026-11-29 (issue #1: "yes, yes, a") · **Date:** 2026-11-29 · **Spec:** `04-hosting-and-operations.md` · **Work order:** WO-0005 · **Issue:** [#1](https://github.com/vjmgoncalves-bit/ownfolio-bank-directory/issues/1) · **Amends:** `OPS-001`, `OPS-005`, ADR 0003 · **Partly superseded by:** [0010](https://github.com/vjmgoncalves-bit/ownfolio-bank-directory/blob/main/factory/adr/0010-it-admin-applies-stacks.md) (who applies the service and monitoring stacks)

## Context

WO-0005 puts the whole service in one CloudFormation stack in
`eu-central-1` (`OPS-001`), including the CloudWatch alarm on the
distribution's 5xx error rate (`OPS-008`), and gives the GitHub deploy role
the right to update that stack (`OPS-005`). Two facts get in the way:

1. **CloudFront publishes its metrics only in `us-east-1`.** CloudFront is a
   global service, and its CloudWatch metrics (including `5xxErrorRate`)
   exist only in US East (N. Virginia). A CloudWatch alarm watches metrics
   of its own region, and its SNS action must be a topic in that region. An
   alarm created by a stack in `eu-central-1` would never see a data point.
2. **"Update the stack" cannot be written without `*` (`OPS-007`).**
   CloudFormation acts with the caller's permissions or with a service role.
   Either way, that role needs the create and update actions of every
   resource type in the stack (CloudFront distributions, cache policies,
   response headers policies, Origin Access Control, bucket policies, SNS,
   CloudWatch, Budgets), and CloudFront gives new resources generated ids,
   so their ARNs are not known before they exist. Least privilege then
   needs `cloudfront::<account>:cache-policy/*` and the like, which
   `OPS-007` forbids. The CI test of WO-0005 would fail on the very role
   `OPS-005` asks for.

## Decision

- **Three templates.** `infra/template.yaml` (the service, `eu-central-1`:
  bucket, bucket policy, Origin Access Control, cache and response headers
  policies, distribution, budget); `infra/monitoring.yaml` (`us-east-1`:
  the 5xx alarm and the SNS topic it emails, nothing else, no directory
  data); `infra/bootstrap.yaml` (`eu-central-1`: the GitHub OIDC provider
  and the deploy role). `OPS-007`'s residency rule holds: the bucket and
  every stored copy of the directory stay in `eu-central-1`; the alarm and
  the topic hold only a metric threshold and an email subscription.
- **The owner applies every stack change.** A change under `infra/` is
  reviewed and merged as a PR (H4), then the owner applies it once, from
  the merged template, with their own credentials, as they do for the
  bootstrap. The GitHub deploy role can only put the `/v1/` objects in the
  bucket and create invalidations on the distribution, each named exactly.
  CI never creates, changes or deletes an AWS resource.
- **Object paths are named with `?`, never `*`.** The bucket policy and the
  deploy role name exactly the two path shapes of the contract:
  `v1/manifest.json` and `v1/shards/??.json` (`SHARD-001`, `SHARD-003`).
  `?` matches one character, so the set is exactly the manifest and the
  1,296 two-character shards. This is the reading of `OPS-007` the owner
  confirmed by accepting this ADR.

## Alternatives considered

| Option | Why not |
| :--- | :--- |
| One stack, alarm in `eu-central-1` | It never fires: no CloudFront metrics there. |
| One template deployed as a StackSet to both regions | StackSets need extra administration and execution roles in the account, more IAM than the two stacks they replace. |
| A Lambda in `eu-central-1` that polls `us-east-1` metrics | Per-request compute and logs to suppress, against `SVC-005` and `SVC-003`, for one alarm. |
| No 5xx alarm; rely on the budget alarms | Drops `OPS-008`, which the owner adopted in ADR 0004. |
| CI updates the stack through a CloudFormation service role | That role needs `*` in resources (above). It also lets a compromised `main` push change the public surface without the owner. |
| List the 1,297 object ARNs one by one | About 65 KB of policy, over IAM's size limits for a role. |

## Consequences

- `OPS-001` says "one CloudFormation stack"; it would read "the service's
  resources in one stack in `eu-central-1`, and the 5xx alarm and its topic
  in one stack in `us-east-1`".
- `OPS-005` loses "update the stack"; it would read "can only put the `/v1/`
  objects in the bucket and create invalidations on the distribution".
- `infra/README.md` gives the order in two phases. Phase 1: the service
  stack, then the monitoring stack with the distribution id from its
  outputs, the repository's OIDC subject setting and the `publish`
  environment. Phase 2: the bootstrap, with the distribution id and bucket
  name from the service stack's outputs, which waits until WO-0006 has
  merged `.github/workflows/publish.yaml` into `main`, because the deploy
  role trusts that workflow file and its first run prints the real subject
  to check.
- Adding the token functions of spec 05 later is again a reviewed PR that
  the owner applies; it does not widen the deploy role.
