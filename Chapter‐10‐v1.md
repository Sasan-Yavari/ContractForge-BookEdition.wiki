# Chapter 10 - Build Features That Work Beyond the Happy Path

Resources for the first English edition of *AI Writes Code. You Build the Product.*

## Public examples

- [Public sample task: issue #2](https://github.com/Sasan-Yavari/ContractForge-BookEdition/issues/2)
- [Architecture invariants](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/docs/architecture/INVARIANTS.md)
- [Bedrock extraction adapter](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/backend/src/main/java/io/contractforge/backend/infrastructure/extraction/BedrockContractExtractionAdapter.java)
- [Optional synthetic Bedrock probe test source](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/backend/src/test/java/io/contractforge/backend/infrastructure/extraction/SyntheticBedrockSchemaProbeTests.java)

The files are pinned to `book-example-v1`. The sample issue is a live teaching record.

Inspecting the adapter or probe source does not establish successful provider execution. The optional probe can make real provider calls; it is not required for the local walkthrough.

## Sources

The numbers below match the chapter. Access dates are those recorded in the book.

### [1] AWS Builders' Library — Safe retries

[Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

Explains request identity, retries and the distinction between a repeated request and changed intent.

Accessed 4 November 2026.

### [2] AWS Prescriptive Guidance — Transactional outbox

[Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

Explains the dual-write problem and why consumers may still need duplicate handling.

Accessed 4 November 2026.

### [3] ContractForge reader edition — Accounting boundary

[Architecture invariants](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/docs/architecture/INVARIANTS.md)

Invariant I-08 records a limitation around accounting publication. Source inspection does not establish an alarm-delivery or recovery test.

### [4] Private provider-compatibility evidence

Private October 2026 records distinguish provider request rejection, the request correction, and later accepted requests that encountered processing failures.

The records are not publicly distributed. They describe a historical configuration, not a universal claim about a model or provider.

### [5] Private normalization and probe evidence

Private records describe a normalization correction and a bounded probe using three fixtures.

The invoice walkthrough, failure contract and diagram are fictional teaching examples. They are not newly executed results.

---

[Previous: Chapter 9](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9009%E2%80%90v1) | [All chapters](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Home) | [Next: Chapter 11](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9011%E2%80%90v1)