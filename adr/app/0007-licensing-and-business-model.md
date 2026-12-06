# 0007 · Licensing model: open core app, permissive formats, CLA

**Status:** accepted · **Date:** 2026-11-26 · **Extends:** 0005

*Not legal advice. A lawyer must review `LICENSE-EXCEPTIONS.md`, `CLA.md`
and any commercial licence before anything is sold.*

## Context

The owner plans three revenue streams on top of the open-source app:

1. paid builds in app stores;
2. paid import plugins (ADR 0006), desktop first;
3. B2B commercial licences for financial advisors and fintechs who embed or
   host OwnFolio code, or who build services on data users choose to share
   with them.

## Decision

- **App:** AGPL-3.0 plus the app store permission (ADR 0005).
- **Dual licensing:** the owner may also license OwnFolio under commercial
  terms that waive AGPL obligations. This is only possible while the owner
  holds or controls the rights to all code, so **every outside contributor
  signs the CLA** (`CLA.md`) before their first merge. The CLA also promises
  that contributed code stays available under the AGPL.
- **Formats are permissive:** `factory/schemas/` is Apache-2.0, so third
  parties can read and write OwnFolio files (and import batches) without
  touching AGPL code.
- **Data is not code:** a user's ledger is their data. Exporting all or part
  of it to an advisor creates no licence obligation for anyone. Sharing
  features (redacted snapshots, scoped read-only access) build on the
  redaction levels in `LLM-004`.
- **No OwnFolio servers in the data path** (`CORE-001`). Sharing is file-based
  or peer-to-peer. If the project ever relays user data through its own
  servers, it becomes a GDPR data processor; that would need a new ADR.

## Consequences

- PRs from people who have not signed the CLA cannot be merged. Some
  contributors dislike CLAs; that is the cost of keeping dual licensing open.
- Third-party AGPL dependencies are fine for the AGPL build, but a commercial
  licence can only cover code the owner controls. Before adding a dependency,
  check that its licence is permissive (MIT, BSD, Apache-2.0) or is the
  owner's own; copyleft dependencies need an explicit decision.
- Open question: should `factory/specs/01-ledger-and-storage.md` (the
  human-readable file format description) also be published under a
  permissive documentation licence (for example CC-BY-4.0)?

## Third-party data: Unicode CLDR (2026-11-27)

The app's country and currency names in the 24 supported languages
(spec 11, Decisions; `WO-0014`) are generated from **Unicode CLDR 49.0.0**,
JSON form, read from
`https://raw.githubusercontent.com/unicode-org/cldr-json/49.0.0` by
`tool/cldr_names.dart`.

- **Licence:** Unicode License v3 (SPDX `Unicode-3.0`), a permissive licence
  that allows use, copying, modification and distribution, including in
  commercial and closed builds, as long as the copyright and permission
  notice is kept with the data or in its documentation. It is not one of
  MIT, BSD or Apache-2.0, so it needed an explicit decision: the human
  approved it on 2026-11-27 (issue #14, spec 11 Decisions).
- **Where:** the generated tables and the licence text are in
  `apps/ownfolio_app/lib/src/l10n/cldr/` (`LICENSE` next to the data), and
  the licence text ships in the app as an asset, like the fonts' OFL.
- **Not a runtime dependency:** the tables are Dart constants compiled into
  the app; nothing is fetched at runtime and no package is added. Updating
  to a later CLDR release is a reviewed PR that changes the pinned version
  and regenerates the tables.
- `ownfolio_core` keeps its own English country table (MIT
  `i18n-iso-countries` data) for logs and tests.

## Third-party data: GeoNames postal codes (2026-12-06)

The postal code table that suggests places for a household address
(spec 09, `HH-060`; app `WO-0023`) is generated from the **GeoNames postal
code dump** (`https://download.geonames.org/export/zip/`), one file per
covered country, from one pinned download.

- **Licence:** Creative Commons Attribution 4.0 (SPDX `CC-BY-4.0`). It
  allows use, copying, modification and distribution, including in
  commercial and closed builds, as long as GeoNames is credited, the
  licence is linked and changes are indicated. It is not one of MIT, BSD or
  Apache-2.0, so it needed an explicit decision: the owner approved it on
  2026-12-06 (app issue #63, spec 09 Decisions).
- **Where:** the generated files and the licence notice live in the app
  repository next to the data; the app credits GeoNames in Settings, About.
- **Not a runtime service:** native builds bundle the files; the web build
  loads one country's file from its own origin (`HH-061`). GeoNames' own
  servers are never contacted at runtime. Updating the data is a reviewed
  PR that changes the pinned download and regenerates the files.
