# Chapter 11 - Use AI to Test What Matters

Resources for the first English edition of *AI Writes Code. You Build the Product.*

## Public examples

All file links below are pinned to `book-example-v1`.

### Interface and API tests

- [Frontend workflow tests](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/frontend/src/WorkflowPages.test.tsx)
- [HTTP integration tests](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/backend/src/test/java/io/contractforge/backend/ContractReviewHttpIntegrationTests.java)
- [PostgreSQL integration-test setup](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/backend/src/test/java/io/contractforge/backend/PostgresIntegrationTest.java)
- [Controlled test identities](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/backend/src/test/java/io/contractforge/backend/api/security/SecurityTestConfiguration.java)

The tests cover different layers. A check of a version or row count is not automatically a check of the saved business value.

### Local walkthrough

- [Local development guide](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/docs/LOCAL-DEVELOPMENT.md)
- [Local API smoke-check script](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/scripts/local-walkthrough-smoke.py)

The local API check includes edited-value readback. It is not a browser walkthrough or a live AI-provider check.

### Optional provider probe

[ Synthetic Bedrock probe test source](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/backend/src/test/java/io/contractforge/backend/infrastructure/extraction/SyntheticBedrockSchemaProbeTests.java)

This optional probe can make real provider calls. It is separate from the local walkthrough and requires its own setup and authorization.

### Teaching task

[Public sample issue #2](https://github.com/Sasan-Yavari/ContractForge-BookEdition/issues/2)

This is a live teaching record, not evidence that the task was executed.

## Sources

This chapter uses an unnumbered source list.

### Playwright — Best practices

[Playwright best practices](https://playwright.dev/docs/best-practices)

Accessed 7 November 2026.

### Testing Library — Guiding principles

[Testing Library guiding principles](https://testing-library.com/docs/guiding-principles/)

Accessed 7 November 2026.

### JaCoCo — Coverage counters

[JaCoCo coverage counters](https://www.jacoco.org/jacoco/trunk/doc/counters.html)

Coverage describes execution of measured code structures; it does not establish that the assertions cover the required behavior.

Accessed 7 November 2026.

### Historical evidence and fictional fixtures

Private historical records describe five samples that completed processing while retaining factual errors. The records are not publicly distributed, and their checks were not rerun for this chapter.

The chapter's four fictional fixtures illustrate different assertions. One checks ten accuracy facts; the others address processing or structure. They must not be presented as four equivalent accuracy checks.

---

[Previous: Chapter 10](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9010%E2%80%90v1) | [All chapters](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Home) | [Next: Chapter 12](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9012%E2%80%90v1)