# 0002 · The generator is Dart, run in GitHub Actions

**Status:** proposed · **Date:** 2026-11-27 · **Spec:** `01-directory-data.md`

## Decision

The generator that reads registers, applies the overlay and logos, and
writes shards is a Dart command-line program in this repository
(`bin/build_directory.dart`, `lib/`). It runs in GitHub Actions: on every PR
(build and validate, no upload), on merge to `main` (publish, `OPS-004`), and
monthly (refresh PR, `DIR-009`).

## Why

- The app is Dart. The factory's tooling (`tool/traceability.dart`,
  `tool/check.dart`) and reviewers already work in Dart, and the
  normalization the app must match is easiest to keep in step in the same
  language.
- GitHub Actions is free for this workload and keeps every data change in a
  reviewed PR. A scheduled Lambda would need its own permissions and could
  publish data no one reviewed.

## Consequences

- Image scaling needs a Dart image package (`image`, MIT), added in the work
  order that uses it.
- Builds must be deterministic (`SHARD-008`) so a PR's preview equals what
  is published.
