# 0011 · The token functions are TypeScript on the Node.js managed Lambda runtime

**Status:** accepted (owner, 2026-11-30) · **Date:** 2026-11-30 · **Spec:** `05-premium-tokens.md` · **Issue:** [#7](https://github.com/vjmgoncalves-bit/ownfolio-bank-directory/issues/7) · **Work orders:** WO-0008 to WO-0013

## Context

Spec 05 adds three AWS Lambda functions: the token issuer, the token
redeemer and the issuer key rotation function (ADR 0005). The repository is
Dart (ADR 0002), but Dart has no Lambda runtime, no AWS SDK, no X.509
certificate path validation in its SDK and no maintained RFC 9474 (blind
RSA) library. The functions need:

- **The RSA private-key operation on input the caller chooses.** The
  issuer's `BlindSign` is, as RFC 9474 says in its security considerations,
  a remote call that applies the private key. It must resist timing side
  channels (RSA blinding or constant-time arithmetic) and check its result
  (`m = RSAVP1(pk, s)`) against fault attacks.
- RSA-PSS verification (redeemer), RSA key generation (rotation), RSA
  PKCS#1 v1.5 signing for the CloudFront policy (redeemer), ES256 and an
  X.509 chain up to Apple Root CA - G3 (App Store proofs), an RS256 JWT and
  HTTPS for the Google Play Developer API.
- DynamoDB conditional writes, SSM Parameter Store reads and writes, and an
  S3 write, all signed with AWS Signature Version 4.
- Always-free Lambda use (`TOK-006`), no logs (`TOK-005`), a code package
  the IT admin rebuilds from the merged commit with a byte-identical
  SHA-256 (`TOK-013`).

The app is Flutter and Dart and blinds and finalises tokens itself (app
`ACCT-038`, app WO-0021). It has to agree with the functions byte for byte
on the RFC 9578 formats, which the shared fixtures in
`factory/fixtures/tokens/` pin down.

Two findings shaped the choice:

- The JavaScript Privacy Pass libraries (Apache-2.0, maintained, matching
  the RFC test vectors) do `BlindSign` on Node.js with a pure JavaScript
  big integer: `m^d mod n` with no CRT and no RSA blinding. Only on a
  platform with a native raw RSA operation (not Lambda) do they use it.
  That is the side channel RFC 9474 warns about.
- Node.js exposes OpenSSL's raw RSA private-key operation
  (`privateDecrypt` with no padding), which uses constant-time arithmetic
  and RSA blinding. Measured locally: 50 blind signatures with a 2048-bit
  key in about 20 ms, a 2048-bit key generation in about 30 ms.

## Decision

- **Runtime.** The three token functions run on the AWS Lambda managed
  Node.js runtime, `nodejs24.x` (supported until 2028-04-30, per the
  lifecycle data `cfn-lint` ships), `arm64`, in `eu-central-1`. AWS patches
  the runtime, including Node.js and its OpenSSL, without a redeploy.
- **Language.** TypeScript in strict mode, in a `functions/` folder with
  its own `package.json` and `package-lock.json`. The generator stays Dart
  (ADR 0002).
- **Cryptography comes from the runtime, not from a package.** Every RSA,
  ECDSA, X.509, SHA-2 and HMAC operation uses `node:crypto` (OpenSSL):
  - `BlindSign` is OpenSSL's raw RSA private-key operation, followed by the
    RSAVP1 check of RFC 9474;
  - token verification is OpenSSL's RSASSA-PSS verification (SHA-384,
    MGF1 with SHA-384, 48-byte salt), the RSABSSA-SHA384-PSS-Deterministic
    variant RFC 9578 names for token type 0x0002;
  - RFC 9578's formats (`TokenChallenge`, `TokenRequest`, `TokenResponse`,
    `Token`, the RSASSA-PSS `SubjectPublicKeyInfo` and the key id) are
    written in this repository, a few hundred lines checked byte for byte
    against the RFC 9578 and RFC 9474 test vectors. The public key encoding
    is built by this code, not exported by OpenSSL: OpenSSL writes the hash
    algorithm identifiers with NULL parameters (346 bytes for a 2048-bit
    key), the RFC's encoding has none (338 bytes), and the key id is the
    SHA-256 of those bytes.
- **No third-party code at run time.** The AWS SDK for JavaScript v3 that
  the managed runtime includes is used for DynamoDB, SSM and S3; the
  function package holds only this repository's compiled code. Development
  dependencies (TypeScript, Node.js type definitions, the AWS SDK clients
  for type checking) are pinned to exact versions in the lockfile, are
  permissively licensed, and are installed with install scripts off. A
  JavaScript Privacy Pass library may be a development dependency, used
  only by tests as an independent cross-check, never in the package.
- **Tests and gates.** Tests use Node.js's built-in test runner and load
  the same language-neutral fixtures as the Dart tests
  (`factory/fixtures/tokens/`). `dart run tool/check.dart` also runs the
  functions' type check and tests, and `tool/traceability.dart` also reads
  the functions' sources and tests for rule IDs and fixture loads, so the
  merge gates stay one command.
- **Build.** Each function's package is a deterministic zip of the
  compiled code (fixed file order and times), so CI and the IT admin get
  the same SHA-256 from the same commit (`TOK-013`, WO-0013).

## Alternatives considered

- **Dart, compiled ahead of time on the `provided.al2023` runtime.** One
  language and fast cold starts, and the app is Dart. But the runtime loop,
  Signature Version 4 and the DynamoDB, SSM and S3 calls would be
  hand-written or come from small community packages; Dart's SDK has no
  X.509 path validation, so the App Store chain check (`TOK-011`) would be
  hand-written; and `BlindSign` would run on Dart's `BigInt.modPow`, which
  is not constant-time, with home-made blinding. Sharing one Dart blind RSA
  library with the app is not an advantage either: two independent
  implementations that meet at the RFC test vectors catch errors a shared
  one would carry to both sides.
- **Go on `provided.al2023`.** The runner-up: small static binaries, the
  fastest cold start of the managed options, reproducible builds, a
  checksum-verified module system, AWS's own SDK and runtime library, and
  Cloudflare's `circl` (BSD-3-Clause) for RFC 9474. But `circl` does the
  private-key operation with `math/big` (variable time, mitigated by base
  blinding), Go's constant-time RSA is not exposed for a raw operation,
  and every security fix in Go's standard library needs a rebuild and a
  redeploy by the IT admin, where the managed runtime is patched by AWS.
  It is the fallback if Node.js ever stops exposing the raw operation.
- **Rust on `provided.al2023`.** The fastest and smallest at run time, with
  AWS's runtime and SDK and a maintained RFC 9474 crate, but the largest
  toolchain and dependency tree to review, and the slowest builds for the
  factory's Software Developers and reviewers.
- **Python, managed runtime.** The AWS SDK is in the runtime, but the
  `cryptography` package has no raw RSA private-key operation and there is
  no maintained RFC 9474 library, so `BlindSign` would be Python's `pow`,
  which is not constant-time.
- **The JavaScript Privacy Pass libraries in the functions.** They match
  the RFC, but their `BlindSign` on Node.js is the pure JavaScript path
  above, and they bring at least seven more packages into the code that
  holds the issuer key.

## Consequences

- Fit with the free tier: the functions are small and short (one call
  signs at most 50 tokens, about 20 ms of RSA on a laptop), well within
  Lambda's always-free 1M requests and 400,000 GB-seconds a month. A cold
  start of the managed Node.js runtime with no bundled SDK is a few hundred
  milliseconds, inside the app's 5-second budget (`ACCT-043`). WO-0013
  picks the memory size.
- The repository gains a second toolchain: CI and `tool/check.dart` need
  Node.js 24 (pinned in CI), and the Software Developers, the code reviewer and the
  security reviewer read TypeScript. The owner updates the Engineer,
  Software Developer and reviewer instructions in `.claude/agents/` (which name Dart
  and `pubspec.lock`) when accepting this ADR. The dependency scan
  (`osv-scanner`, recursive) already reads `package-lock.json`.
- The runtime's bundled AWS SDK can change under the functions when AWS
  patches the runtime. The functions use only long-stable calls
  (`GetParameter`, `PutParameter`, `DeleteParameter`, `UpdateItem`,
  `PutItem`, `PutObject`), behind interfaces with fakes in tests.
- `nodejs24.x` is deprecated on 2028-04-30; moving to its successor is a
  template change, tested like any other.
- The app implements the client side (prepare, blind, finalise, verify) in
  Dart, checked against the same fixtures. Those operations use only the
  public key, so the timing concern above does not apply to them.
