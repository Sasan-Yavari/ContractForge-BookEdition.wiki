# Chapter 16 - Use AI to Investigate Problems and Recover Safely

Resources for the first English edition of *AI Writes Code. You Build the Product.*

## Public examples

- [Document-deletion design](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/docs/architecture/DOCUMENT-DELETION.md)
- [Account-deletion lifecycle test source](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/backend/src/test/java/io/contractforge/backend/AccountDeletionLifecycleIntegrationTests.java)
- [Local operations guide](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/docs/LOCAL-OPERATIONS.md)

These files are pinned to `book-example-v1`. They provide inspectable design, test source and local operating instructions.

The local guide is not a cloud recovery runbook. Reading the design or tests does not establish that a restore or recovery exercise succeeded.

The invoice incident and restore sequence are fictional, unexecuted teaching examples.

## Sources

The numbers below match the chapter. Access dates are those recorded in the book.

### [1] Google SRE — Managing incidents

[Managing incidents](https://sre.google/sre-book/managing-incidents/)

Accessed 13 November 2026.

### [2] Private recovery and deletion evidence

Private October 2026 planning and closeout records inform the recovery and deletion discussion.

The records are not publicly distributed. They do not establish a completed live restore. Related public design and test source are linked above.

### [3] Private Development-environment investigation

Private evidence dated 16 October 2026 records one authorized SQS receive, unavailable application-state evidence and no replay.

The operation was not rerun for the chapter.

### [4] AWS — SQS visibility timeout

[Amazon SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)

Receiving a message can temporarily hide it from other consumers. Inspection is therefore not automatically read-only.

Accessed 13 November 2026.

### [5] Google SRE — Postmortems

[Postmortem culture: learning from failure](https://sre.google/sre-book/postmortem-culture/)

Accessed 13 November 2026.

### [6] AWS Well-Architected — Recovery objectives

[Define recovery objectives](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)

Relevant to recovery point and recovery time objectives.

Accessed 14 November 2026.

---

[Previous: Chapter 15](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9015%E2%80%90v1) | [All chapters](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Home) | [Next: Chapter 17](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9017%E2%80%90v1)