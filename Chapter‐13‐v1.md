# Chapter 13 - Use AI to Set Up Infrastructure and Deployment

Resources for the first English edition of *AI Writes Code. You Build the Product.*

## Public examples

[Companion Terraform reference](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/infrastructure/terraform/README.md)

This reference is pinned to `book-example-v1`. It does not authorize or establish a deployable cloud environment for the reader. Terraform is a worked example; infrastructure changes are conditional on what the product needs.

Planning, applying infrastructure changes, deploying an application and promoting a release are separate operations with their own scope and authorization.

## Sources

The numbers below match the chapter. Access dates are those recorded in the book.

### [1] HashiCorp — State locking

[State locking](https://developer.hashicorp.com/terraform/language/state/locking)

Locking support depends on the backend.

Accessed 11 November 2026.

### [2] HashiCorp — Sensitive data

[Manage sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)

Sensitive output handling does not remove the need to protect state and plan files.

Accessed 11 November 2026.

### [3] GitHub — OpenID Connect with AWS

[Configuring OpenID Connect in AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)

Trust conditions must match the actual repository and execution context.

Accessed 11 November 2026.

### [4] HashiCorp — Plan and apply

- [terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [terraform apply](https://developer.hashicorp.com/terraform/cli/commands/apply)

The saved plan being applied must be the plan that was reviewed and authorized.

Accessed 11 November 2026.

### [5] HashiCorp — Refresh-only operations

[Use refresh-only mode to sync Terraform state](https://developer.hashicorp.com/terraform/tutorials/state/refresh)

A preview and an operation that writes state are different actions.

Accessed 11 November 2026.

### [6] Private infrastructure campaign evidence

Private October 2026 summaries distinguish refresh-only work, normal plans, partial apply results and subsequent reconciliation.

The records are not publicly distributed. The chapter does not claim a new apply or production promotion.

### [7] Docker — Image digests

[Pull an image by digest](https://docs.docker.com/reference/cli/docker/image/pull/#pull-an-image-by-digest-immutable-identifier)

Accessed 11 November 2026.

### [8] GitHub — Deployment environments

[Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)

Protection features depend on the repository and plan.

Accessed 11 November 2026.

### [9] Private investigation and correction evidence

Private records describe an ingestion investigation and a separately planned permission correction.

The chapter's pagination-safe readback advice also draws on an incomplete GitHub environment-variable inspection. That was an inspection gap, not an established infrastructure defect.

These records were not re-investigated for the chapter. The invoice example and prompts are fictional teaching material.

### [10] AWS Builders' Library — Rollback safety

[Ensuring rollback safety during deployments](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)

Relevant to compatibility between application versions and stored data.

Accessed 11 November 2026.

---

[Previous: Chapter 12](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9012%E2%80%90v1) | [All chapters](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Home) | [Next: Chapter 14](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9014%E2%80%90v1)