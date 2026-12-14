# Architecture decision records

One file per decision, `NNNN-title.md`. Status: `proposed`, `accepted`,
`superseded by …`. An accepted ADR is not edited except to mark it
superseded. The Software Architect writes ADRs here. Changes are proposed by
PR and independently reviewed; Owner approval applies only when required by
the risk policy. Spec-release sign-off and tag creation are separate and
defined in [`../releases/README.md`](../releases/README.md). Role authority is
defined in the organization's
[Design Division contract](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/divisions/design.md)
and [review policy](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/REVIEW.md).

| Folder | What | Numbering |
| :--- | :--- | :--- |
| [`shared/`](shared/) | Decisions that span products or repositories. New cross-cutting ADRs go here. | `shared/0001` onwards |
| [`app/`](app/) | Product decisions moved from the app repository's `factory/adr/`. Cited as "app ADR NNNN". | the app repository's numbers, continued here |
| [`bank-directory/`](bank-directory/) | Product decisions moved from the bank directory repository's `factory/adr/`. Cited as "banks ADR NNNN". | that repository's numbers, continued here |

The moved files are unchanged copies, so links inside them that point at
`../specs/` or `factory/` refer to the product repository they came from.

**Factory ADRs stay where they are.** Decisions about how the factory runs
(app ADRs 0008, 0011 to 0014; banks ADRs 0004, 0006 to 0008, 0010) live in
the product repositories next to the agent files they govern, and the
factory's reference is
[`finfriend-organization`](https://github.com/vjmgoncalves-bit/finfriend-organization).
The product repositories also keep their copies of the moved ADRs; from now
on a new product ADR is written here, with the next number of its folder.

| ADR | Decision |
| :--- | :--- |
| [shared/0001](shared/0001-architecture-repository-and-spec-releases.md) | This repository, spec releases as tags, domains as sections |
| [app/0001](app/0001-flutter-dart-workspace.md) | Flutter app in a Dart pub workspace |
| [app/0002](app/0002-event-journal-as-canonical-store.md) | An append-only event journal is the canonical store |
| [app/0003](app/0003-mcp-server-as-separate-dart-cli.md) | The MCP server is a separate Dart CLI |
| [app/0004](app/0004-money-as-integer-minor-units.md) | Money as integer minor units |
| [app/0005](app/0005-licence.md) | AGPL-3.0 with an app store exception |
| [app/0006](app/0006-import-plugins-as-separate-processes.md) | Import plugins run as separate processes |
| [app/0007](app/0007-licensing-and-business-model.md) | Open core app, permissive formats, CLA |
| [app/0009](app/0009-bank-directory-service.md) | The bank directory is an OwnFolio-operated service |
| [app/0010](app/0010-premium-anonymous-tokens.md) | Premium bank search is checked with anonymous tokens |
| [app/0016](app/0016-web-build-hosting-on-aws.md) | The web build is hosted on the project's AWS account (S3 and CloudFront) |
| [bank-directory/0001](bank-directory/0001-static-shards-on-s3-and-cloudfront.md) | Static prefix shards on S3 and CloudFront, not a search API |
| [bank-directory/0002](bank-directory/0002-dart-generator-built-in-github-actions.md) | The generator is Dart, run in GitHub Actions |
| [bank-directory/0003](bank-directory/0003-cloudformation-and-github-oidc.md) | CloudFormation, deployed through GitHub OIDC |
| [bank-directory/0005](bank-directory/0005-premium-tokens.md) | Premium access with anonymous tokens and short-lived signed URLs |
| [bank-directory/0009](bank-directory/0009-alarm-stack-in-us-east-1-and-owner-applied-stacks.md) | The 5xx alarm in its own us-east-1 stack |
| [bank-directory/0011](bank-directory/0011-token-functions-in-typescript-on-node.md) | Token functions are TypeScript on the Node.js runtime |
