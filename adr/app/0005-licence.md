# 0005 · AGPL-3.0 with an app store exception

**Status:** accepted · **Date:** 2026-11-26

## Context

The owner wants copyleft so that derivatives stay open. Plain (A)GPL conflicts
with the terms of some app stores (notably Apple's), which would block an
official iOS or Mac App Store build.

## Decision

AGPL-3.0 (`LICENSE`) plus an additional permission under section 7 for app
store distribution (`LICENSE-EXCEPTIONS.md`). Contributions are accepted under
the same terms (`CONTRIBUTING.md`).

## Consequences

- Copyleft is preserved; app store builds are permitted when source stays
  available.
- The exception wording is not lawyer-reviewed. Review before the first store
  release.
- Third-party dependencies must be compatible with AGPL-3.0. Check licences
  when adding packages.
