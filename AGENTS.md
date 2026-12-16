# Rules for agents in ownfolio-architecture

This repository holds what OwnFolio must do and how its parts fit together.
It holds no code. Read [`README.md`](README.md) first.

## Who may write

The organization's [role contracts](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/ROLES.md),
[Design Division](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/divisions/design.md)
and [Software Production Division](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/divisions/software-production.md)
define responsibilities, authority and role write scopes. This repository's
additional path mapping is:

- **Spec Writer:** `specs/`, `schemas/`, `releases/`.
- **Software Architect:** `architecture/`, `adr/`, `schemas/`, `mirrors/`.
- Other roles read at the spec tag pinned by their product repository in
  `factory/SPEC_VERSION`, unless an assigned work order gives them another
  explicit scope.
- **Owner** records only decisions and approvals reserved by policy. Spec
  release sign-off and creation of its `spec-v*` tag are specific to the
  release process, not a requirement to approve every PR.

## Rules

1. **Every change is a PR** against `main`, linked to its tracking issue.
   Every PR receives the independent review required by the organization's
   [review policy](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/REVIEW.md);
   additional specialist reviews and Owner approval depend on the applicable
   risk policy.
2. **Rule IDs.** A rule is written as `- **AREA-NNN** text`. Use the next free
   number in its area across the whole repository (`bin/next-rule-id <AREA>`
   prints it). Never renumber or reuse an ID; a withdrawn rule stays, marked `(withdrawn)`. Areas are listed in
   [`specs/README.md`](specs/README.md).
3. **Open questions mean do not guess.** Route unresolved product intent and
   decisions reserved for human judgment to the Owner, as defined in the
   [role contracts](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/ROLES.md).
4. **Releases.** A tag `spec-vX.Y.Z` freezes a release. Never move or delete a
   tag. The Owner signs off the release and creates its tag; changes after
   the tag belong to the next version and are listed in that version's file
   in `releases/`. See [`releases/README.md`](releases/README.md).
5. **Paths inside specs** (`fixtures/…`, `schemas/…`, `factory/…`) are
   relative to the implementing product repository, because the specs are
   copied there unchanged. Keep spec files byte-for-byte copyable: no links
   that only work in this repository.
6. **Keep the mirrors whole.** A new spec or schema file is added to the
   right `mirrors/*.map` in the same PR, and the product repositories' copies
   are refreshed with `bin/mirror` in a PR there.
7. **Keep sensitive values out of the model.** Never add secrets, account
   identifiers or user data; this repository may be public.

The [provider and capability policy](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/MODELS.md)
and [factory workflow](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/FACTORY.md)
are maintained centrally; do not duplicate them here.
