# 0010 · Premium bank search is checked with anonymous tokens

**Status:** accepted · **Date:** 2026-11-27 · **Spec:** `12-accounts.md` (`ACCT-038`) · **Issue:** #30

## Context

The owner made bank search with suggestions, details and logos a Premium
option, with a free Standard way to add a bank (`ACCT-035`). OwnFolio is AGPL
and local-first, and ADR 0009 says the bank directory service must not learn
who searches. A check only in the app would leave the service open to anyone;
a purchase token on each request would tie every search to a buyer.

## Decision

- The directory service serves shards only to a client that has spent one
  valid anonymous token for a 15-minute signature, following the Privacy
  Pass architecture (RFC 9576) with publicly verifiable blind RSA tokens
  (RFC 9578). The backend's spec 05 and ADR 0005 hold the details.
- An OwnFolio token issuer checks proof of a Premium purchase and signs a
  batch of tokens the app has blinded. The issuer never sees the unblinded
  tokens, so a token spent at the directory cannot be linked to the purchase.
- The app fetches batches ahead of need and at random times, keeps tokens on
  the device only, and falls back to the Standard field when it has none
  (`ACCT-038`, `ACCT-043`).
- This amends ADR 0009's "no tokens" rule: a request may carry one
  short-lived signature bought with an anonymous token, and nothing else
  that identifies the user.
- The issuer, purchase checks, token verification and double-spend store are
  designed in the bank directory service's repository, under its own spec
  and ADRs.

## Alternatives considered

- **Unlock in the app only**: no new server, but the service stays usable
  by anyone. Not chosen by the owner.
- **The service checks a purchase token**: simple, but links searches to a
  buyer. Rejected for privacy (`SVC-001` of the service).
- **Keep bank search free for everyone**: not chosen by the owner.

## Consequences

- The service needs compute at the edge to verify tokens and a small store
  of spent tokens, so it is no longer purely static. Its cost and free tier
  fit must be checked again in the backend repository.
- A second OwnFolio-operated endpoint, the issuer, sees purchase proofs. It
  must not log them beyond what the store requires.
- Shard caching on the device matters more, since a cached shard costs no
  token.
