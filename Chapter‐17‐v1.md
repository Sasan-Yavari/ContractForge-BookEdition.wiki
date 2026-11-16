# Chapter 17 - Improve Your Product and Know When to Stop

Resources for the first English edition of *AI Writes Code. You Build the Product.*

## Public examples

- [Codebase map](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/docs/architecture/CODEBASE-MAP.md)
- [Architecture invariants](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/docs/architecture/INVARIANTS.md)
- [Document-deletion design](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/docs/architecture/DOCUMENT-DELETION.md)
- [Local operations guide](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/docs/LOCAL-OPERATIONS.md)

These files are pinned to `book-example-v1`. They illustrate records useful for understanding, maintaining and stopping a product.

They are not evidence of a fresh inventory, completed cloud retirement or final bill. Follow the distinction between stopping local services and a reset that deletes local data.

The invoice improvement, capacity and retirement examples are fictional teaching material.

## Sources

The numbers below match the chapter. Access dates are those recorded in the book.

### [1] GitHub — Dependency review

[About dependency review](https://docs.github.com/en/code-security/concepts/supply-chain-security/dependency-review)

Availability depends on the repository and plan.

Accessed 14 November 2026.

### [2] Private proof-of-concept closeout

The private October 2026 closeout distinguishes completed work, optional work that was stopped and checks that were not performed.

It does not establish a fresh inventory, recovery result or later billing outcome.

### [3] AWS — Deleting versioned S3 objects

[Deleting object versions from a versioning-enabled bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html)

Delete markers, older versions and remaining storage charges are separate concerns.

Accessed 14 November 2026.

### [4] Private teardown evidence

Private records dated 16 October 2026 describe inventory checks, a partial failure, replanning and key-deletion scheduling.

They establish bounded observations, not a final bill, a global inventory or completed key deletion. The records are not publicly distributed.

### [5] AWS — KMS pricing

[AWS Key Management Service pricing](https://aws.amazon.com/kms/pricing/)

Relevant to key-storage charges and the treatment of scheduled or cancelled deletion. Check current pricing before making a cost decision.

Accessed 14 November 2026.

### [6] Microsoft — Dangling DNS and subdomain takeover

[Prevent dangling DNS entries and avoid subdomain takeover](https://learn.microsoft.com/en-us/azure/security/fundamentals/subdomain-takeover)

During retirement, remove or redirect the relevant DNS records and verify the change before releasing the endpoint they reference.

Accessed 14 November 2026.

### [7] Author-reported experiment

The author's November 2026 account describes an experiment lasting less than two months, including tool subscriptions and AWS runtime use.

It is not an audited bill, a model comparison or a productivity benchmark.

---

[Previous: Chapter 16](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9016%E2%80%90v1) | [All chapters](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Home)