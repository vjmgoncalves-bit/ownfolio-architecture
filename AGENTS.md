# Rules for agents in ownfolio-architecture

This repository holds what OwnFolio must do and how its parts fit together.
It holds no code. Read [`README.md`](README.md) first.

## Who may write

- **Spec writer:** `specs/`, `schemas/`, `releases/`.
- **Software architect:** `architecture/`, `adr/`, `schemas/`, `mirrors/`.
- **Every other role** only reads, at the spec tag its product repository
  pins in `factory/SPEC_VERSION`. If a builder, engineer or reviewer finds a
  gap or a contradiction, it says so in its own PR or issue; it never edits
  this repository.
- The **owner** approves every PR here and is the only one who creates a
  `spec-v*` tag.

The role definitions are in
[`finfriend-organization/factory/ROLES.md`](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/ROLES.md);
the agent files that run them live in each product repository's
`.claude/agents/`.

## Rules

1. **Every change is a PR** against `main`, linked to the GitHub issue in the
   product repository that asked for it. The owner approves it.
2. **Rule IDs.** A rule is written as `- **AREA-NNN** text`. Use the next free
   number in its area across the whole repository. Never renumber or reuse an
   ID; a withdrawn rule stays, marked `(withdrawn)`. Areas are listed in
   [`specs/README.md`](specs/README.md).
3. **Open questions mean do not guess.** Financial conventions, privacy
   choices and anything about household members' personal data are always
   open questions for the owner, never assumptions.
4. **Releases.** A tag `spec-vX.Y.Z` freezes a release. Never move or delete a
   tag. A change after a tag belongs to the next version and is listed in
   that version's file in `releases/`. See [`releases/README.md`](releases/README.md).
5. **Paths inside specs** (`fixtures/…`, `schemas/…`, `factory/…`) are
   relative to the implementing product repository, because the specs are
   copied there unchanged. Keep spec files byte-for-byte copyable: no links
   that only work in this repository.
6. **Keep the mirrors whole.** A new spec or schema file is added to the
   right `mirrors/*.map` in the same PR, and the product repositories' copies
   are refreshed with `bin/mirror` in a PR there.
7. **The model never holds secrets**, account ids or anything about users.
   The repository may become public.
