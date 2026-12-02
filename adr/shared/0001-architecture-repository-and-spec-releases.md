# shared/0001 · One architecture repository, spec releases as tags, domains as sections

**Status:** proposed · **Date:** 2026-11-30

## Context

OwnFolio's specs, schemas, ADRs and system model were spread over the
product repositories: the app (`ownfolio`) held its specs, the shared system
model (`architecture/system.yaml`) and the decisions that span repositories;
the bank directory service (`ownfolio-bank-directory`) held its own specs,
including the Premium token spec. A Spec Writer or Software Architect working on a
feature that touches both had to change both, and nothing said which state
of the spec a given build was meant to satisfy. Rules were also being
settled late, during builds and review rounds, which is the most expensive
place to settle them.

## Decision

1. **One repository, `ownfolio-architecture`, is the source of truth** for
   OwnFolio's specs, schemas (domain models and contracts), product ADRs and
   the system model. Spec Writer and Software Architect write the canonical
   architecture artifacts within their assigned paths; other roles read via
   pinned spec tags unless a work order assigns a different scope. PRs
   receive independent review, with Owner approval only when required by
   reserved decisions or risk policy.
2. **Spec releases are tags.** A meaningful iteration is released as
   `spec-vMAJOR.MINOR.PATCH`, starting with `spec-v0.1.0`. The tag freezes
   what that release must do. A change after a tag belongs to the next
   version. Each release has a file in `releases/` with its scope, rules,
   open questions and sign-off.
3. **Product repositories pin a tag** in `factory/SPEC_VERSION` and keep an
   unchanged, read-only copy of the files they build against, made with
   `bin/mirror`. Their agents and CI keep reading `factory/specs/` and
   `factory/schemas/` exactly as before, so nothing that loads at run time
   breaks.
4. **Domains are sections, not repositories.** User and household, core
   shared structures, accounts, securities, P2P, real estate and tax are
   folders under `specs/` here and Dart packages in the app. A domain moves
   to its own repository only when it gets its own deployable or its own
   team.
5. **What stays in the product repositories:** work orders, golden fixtures,
   evals, code, and the ADRs about the factory itself.

## Consequences

- The Spec Writer and Software Architect work on one checkout for cross-repository
  features, and design is reviewed once, before any build.
- A build can always say which spec it implements, and a reviewer checks it
  against that tag, not against a moving target.
- The copies in product repositories can drift if edited by hand. They are
  only changed by `bin/mirror`, and `bin/mirror --check` shows any drift.
  A CI check for this can follow once the repository is reachable from the
  product repositories' CI.
- Rule IDs stay unique across products (they already were), so a copy never
  collides with another.
