# Chapter 12 - Review the Evidence Before You Merge

Resources for the first English edition of *AI Writes Code. You Build the Product.*

## Public examples

- [Reviewer configuration](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/.codex/agents/reviewer.toml)
- [CI workflow](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/.github/workflows/ci.yml)
- [HTTP integration-test source](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/backend/src/test/java/io/contractforge/backend/ContractReviewHttpIntegrationTests.java)

These files are pinned to `book-example-v1`. They show configuration and test source, not a fresh clean review or passing run.

The chapter's invoice defect, revisions A and B, review records and correction results are fictional teaching examples. The human merge decision remains separate from the reviewer's findings.

## Sources

The numbers below match the chapter. Access dates are those recorded in the book.

### [1] Private historical review evidence

Private September 2026 records describe a maintainability concern and a workflow correction involving material outside the immediate diff.

The records are not publicly distributed. The invoice review sequence is new fictional teaching material, not a historical execution result.

### [2] GitHub — Protected branches and pull-request workflows

- [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Events that trigger workflows: pull_request](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request)

Relevant distinctions include protection availability, stale approvals, and whether a check ran against the branch head or a test merge.

Accessed 9 November 2026.

### [3] Google Engineering Practices — Code-review standard

[The standard of code review](https://google.github.io/eng-practices/review/reviewer/standard.html)

An engineering reference, not a requirement to adopt Google's complete process.

Accessed 9 November 2026.

### [4] OpenAI — Subagents

[Subagents](https://developers.openai.com/codex/multi-agent/)

Relevant to parent-session permissions, sandbox boundaries and custom-agent configuration.

Accessed 15 November 2026.

---

[Previous: Chapter 11](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9011%E2%80%90v1) | [All chapters](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Home) | [Next: Chapter 13](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9013%E2%80%90v1)