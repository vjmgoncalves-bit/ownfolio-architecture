# Spec releases

A spec release is a set of rules that one release of OwnFolio must satisfy,
frozen by a git tag. Engineers build against a tag, never against a moving
`main`.

## Life of a release

| Status | What it means | Who moves it |
| :--- | :--- | :--- |
| `draft` | The scope is being written. Rules and open questions change freely on `main`. | Spec Writer, Software Architect |
| `ready for sign-off` | Every rule in scope is written, every open question that blocks the release is answered, and the Software Architect's design covers every rule. | Spec Writer |
| `signed off` | The Owner accepted the scope. The Owner tags `main` as `spec-vX.Y.Z`. | Owner |
| `implemented` | Every product repository's work for the release is merged and pins this tag. | Spec Writer, after the Software Engineers report |

After the tag:

- a change to a rule, a new rule or a new open question goes to the **next**
  version's file (create it if needed) and to `main`;
- a mistake that blocks implementation of the tagged release is fixed in a
  patch release (`0.1.0` → `0.1.1`), never by moving the tag;
- product repositories move to a new tag with a PR that runs `bin/mirror` and
  updates `factory/SPEC_VERSION`.

## Releases

| Version | Status | Scope |
| :--- | :--- | :--- |
| [0.1.0](0.1.0.md) | signed off, tagged `spec-v0.1.0` | The app as it is, its look, household registration, adding bank accounts (Standard and Premium) |
| [0.2.0](0.2.0.md) | draft | Desktop web first; Premium bank search free in a web beta |
