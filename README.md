# OwnFolio architecture

The single source of truth for what **OwnFolio** must do and how its parts
fit together: the specs (normative rules), the domain models and schemas, the
architecture decisions (ADRs) and the system model shared by every OwnFolio
repository. OwnFolio is the first product of FinFriend; the factory that builds
it is described in
[`finfriend-organization`](https://github.com/vjmgoncalves-bit/finfriend-organization).

The aim is to **design before building**: a release is specified and reviewed
here first, then the product repositories build against its pinned tag.
Release and tag mechanics are in [`releases/README.md`](releases/README.md).

## Who writes here

| Role | Writes | Reads |
| :--- | :--- | :--- |
| **Spec Writer** | `specs/`, `schemas/`, `releases/` | everything |
| **Software Architect** | `architecture/`, `adr/`, `schemas/`, `mirrors/` | everything |
| **Owner** (human) | records decisions and approvals reserved by policy; signs off spec releases and creates their tags | everything |
| Other roles | read through the pinned spec tag, unless a work order assigns a different scope | everything needed for that work |

Role responsibilities and write scopes follow the organization
[role contracts](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/ROLES.md),
[Design Division](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/divisions/design.md),
[Software Production Division](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/divisions/software-production.md),
[model policy](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/MODELS.md),
[factory workflow](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/FACTORY.md)
and [review policy](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/REVIEW.md).
Changes here are proposed by PR and independently reviewed; Owner approval
applies when reserved by decision or risk policy, not automatically to every
PR. See [`AGENTS.md`](AGENTS.md) for this repository's paths and rules.

## Releases and spec tags

A meaningful iteration is a **spec release**, tagged `spec-vMAJOR.MINOR.PATCH`
(the first is `spec-v0.1.0`). The tag freezes what that release of the
product must do. Product repositories record the tag they implement, and a
change after the tag goes into the next spec version. The process is in
[`releases/README.md`](releases/README.md); the release being specified now
is [`releases/0.1.0.md`](releases/0.1.0.md).

## Layout

| Path | What |
| :--- | :--- |
| [`specs/`](specs/) | Normative rules with stable IDs (`AREA-NNN`), one section per domain: core, household, accounts, securities, P2P, real estate, tax, app-wide, and services. |
| [`schemas/`](schemas/) | Machine-readable contracts (Apache-2.0): journal events, MCP tools, the bank directory's published files. |
| [`architecture/`](architecture/) | The system model: every component with its fully qualified name, where it runs, its AWS resources, and the interfaces between components. |
| [`adr/`](adr/) | Architecture decision records: `shared/` for decisions that span products, plus the product decisions moved here from each repository. |
| [`releases/`](releases/) | One file per spec release: its scope, the rules it includes, its open questions and its sign-off. |
| [`mirrors/`](mirrors/), [`bin/mirror`](bin/mirror) | Which files each product repository keeps a read-only copy of, and the script that copies or checks them. |
| [`bin/check`](bin/check) | Run by CI on every PR: rule IDs are unique and every mirrored file exists. |
| [`bin/model-slice`](bin/model-slice) | Prints only the components, interfaces and stacks a job touches from `architecture/system.yaml` (by fqn prefix, component id or stack name), so a role need not read the whole model. |
| [`bin/next-rule-id`](bin/next-rule-id) | Prints the next free rule ID in an area (`bin/next-rule-id ACCT`), or every area's highest ID (`--list`). |

## Domains

The domains are sections of this repository and Dart packages in the app,
not separate repositories (ADR [shared/0001](adr/shared/0001-architecture-repository-and-spec-releases.md)).

| Domain | Spec section | Areas |
| :--- | :--- | :--- |
| Core shared structures | [`specs/core/`](specs/core/) | `CORE`, `LEDGER`, `MONEY` |
| User and household | [`specs/household/`](specs/household/) | `HH` |
| Accounts (bank, later broker) | [`specs/accounts/`](specs/accounts/) | `ACCT` |
| Securities | [`specs/securities/`](specs/securities/) | `EQ`, `BOND` |
| P2P lending | [`specs/p2p/`](specs/p2p/) | `P2P` |
| Real estate and mortgages | [`specs/real-estate/`](specs/real-estate/) | `MORT` |
| Tax system | [`specs/tax/`](specs/tax/) | none yet |
| App-wide (look, languages, LLM, import) | [`specs/app/`](specs/app/) | `UI`, `L10N`, `LLM`, `IMPORT` |
| Bank directory service | [`specs/services/bank-directory/`](specs/services/bank-directory/) | `SVC`, `DIR`, `SHARD`, `LOGO`, `OPS`, `TOK` |

## How product repositories use this

Agents and CI in a product repository read specs and schemas from that
repository's own `factory/` folder, so each product repository keeps a
**read-only copy** of the files it builds against, plus
`factory/SPEC_VERSION` naming the tag (or `unreleased@<commit>` before the first
tag). The copy is made with `bin/mirror`, never edited by hand:

```sh
git -C ../ownfolio-architecture checkout spec-v0.1.0
../ownfolio-architecture/bin/mirror app .            # in the app repository
../ownfolio-architecture/bin/mirror app . --check    # does the copy match?
```

| Product repository | Mirror map | Copies |
| :--- | :--- | :--- |
| [`ownfolio-app`](https://github.com/vjmgoncalves-bit/ownfolio-app) | [`mirrors/app.map`](mirrors/app.map) | app specs and schemas, `architecture/system.yaml` |
| [`ownfolio-bank-directory`](https://github.com/vjmgoncalves-bit/ownfolio-bank-directory) | [`mirrors/bank-directory.map`](mirrors/bank-directory.map) | bank directory specs and schemas |

What stays only in the product repositories: work orders, golden fixtures,
evals, code, and the ADRs about how the factory itself runs.

## Licence

The schemas are Apache-2.0 (see each `schemas/*/LICENSE`), as in the product
repositories, so anyone may read and write OwnFolio files.
