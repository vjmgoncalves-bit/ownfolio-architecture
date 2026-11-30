# 0003 · CloudFormation template, deployed through GitHub OIDC

**Status:** proposed · **Date:** 2026-11-27 · **Spec:** `04-hosting-and-operations.md`

## Decision

The AWS resources are one CloudFormation template (`infra/template.yaml`)
plus a one-time bootstrap template (`infra/bootstrap.yaml`) that creates the
GitHub OIDC identity provider and the narrow deploy role (`OPS-005`). CI
lints the templates with `cfn-lint` and checks the privacy settings
(`OPS-003`).

## Why

- CloudFormation needs no extra tool licence or state backend, and its YAML is
  easy for the reviewers to read line by line. Terraform's licence is no
  longer open source; the AWS CDK would add a Node.js toolchain for a handful
  of resources.
- OIDC means no AWS keys are stored in GitHub.

## Consequences

- The owner runs the bootstrap once in their AWS account. After that every
  change to AWS goes through a reviewed PR (risk trigger H4).
