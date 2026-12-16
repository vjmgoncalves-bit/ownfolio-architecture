# System architecture

This folder is the single view of the whole OwnFolio system, shared by every
repository (app ADR 0011, in the app repository's `factory/adr/`). It moved
here from the app repository's `architecture/` folder with
[ADR shared/0001](../adr/shared/0001-architecture-repository-and-spec-releases.md).
The app repository keeps a read-only copy of `system.yaml` (made with
`bin/mirror`) because its engineer reads it at run time; the bank directory
repository reads it from here.

| File | What |
| :--- | :--- |
| [`system.yaml`](system.yaml) | Every component with its fully qualified name, its repository, where it runs, and the AWS resources it is allocated to; and every interface between components, with its signature and properties (sync or async, idempotent, batched, cacheable, whether it identifies the user). |

The **Software Architect** maintains this folder, within the role scope in
the organization's [Design Division contract](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/divisions/design.md).
Every change is proposed by PR and independently reviewed under the
organization's [review policy](https://github.com/vjmgoncalves-bit/finfriend-organization/blob/main/factory/REVIEW.md);
Owner approval is required only when reserved by the applicable risk policy.

## How it is used

1. **Design.** After the Spec Writer, the Software Architect reads the spec and work
   order, updates `system.yaml` when a component or resource is added, moved
   or removed, specifies the interfaces between components, and writes the
   work order's **Design** section: the components touched, the resources
   they use, the interfaces, and the **activities** (one per repository)
   needed to reach the goal. Activities are technology agnostic; each
   repository's Software Engineer turns them into code-level tasks. An activity for another repository
   becomes an issue labelled `factory` there.
2. **Verify.** `architect verify` compares every `deployed` component with
   what is actually running (for AWS, the CloudFormation stacks and their
   resources, read-only) and reports any drift: a missing resource, a
   resource of the wrong type, a setting that breaks a spec rule, or a
   resource that the model does not know about.

The model never holds secrets, account ids or anything about users.

To read only the part of the model a job touches, run
`bin/model-slice <fqn prefix | component id | stack name>...`: it prints the
header, the matching components and every interface they call or provide.
