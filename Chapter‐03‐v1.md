# Chapter 3 - Prepare Your Workspace for AI

Resources for the first English edition of *AI Writes Code. You Build the Product.*

## Public examples

These files show the public companion's setup. They are reference examples, not a configuration to copy without checking your own project and tools.

- [Repository instructions: AGENTS.md](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/AGENTS.md)
- [Reviewer agent configuration](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/.codex/agents/reviewer.toml)
- [GitHub Actions workflow](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/.github/workflows/ci.yml)
- [Local development guide](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/docs/LOCAL-DEVELOPMENT.md)

The files are pinned to `book-example-v1`. The local example uses substitutes for cloud services; it does not establish production readiness.

The chapter's disposable practice task is separate from the companion application. Check which tools can actually read and write before assigning the issue write: a read-only connection can prepare the text for a verified writer to save.

## Sources

The numbers below match the chapter. Access dates are those recorded in the book.

### [1] GitHub — Quickstart for repositories

[Quickstart for repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories)

Accessed 27 October 2026.

### [2] OpenAI — Codex CLI and repository instructions

- [Codex CLI](https://developers.openai.com/codex/cli)
- [Custom instructions with AGENTS.md](https://developers.openai.com/codex/agent-configuration/agents-md)

Accessed 27 October 2026.

### [3] GitHub — Creating an issue

[Creating an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue)

Accessed 27 October 2026.

### [4] Private historical evidence

Private ContractForge records describe coordination risks when agents share a checkout. They are not publicly distributed and do not demonstrate a completed automated parallel workflow.

### [5] Agent Skills and OpenAI — Skill format and discovery

- [Agent Skills specification](https://agentskills.io/specification)
- [OpenAI: Build skills](https://developers.openai.com/codex/build-skills)

The format and the runner's discovery behavior are separate concerns. Check the installed tool's instructions.

Accessed 27 October 2026.

### [6] ContractForge reader edition

- [Pinned README](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/README.md)
- [Pinned CI workflow](https://github.com/Sasan-Yavari/ContractForge-BookEdition/blob/book-example-v1/.github/workflows/ci.yml)

These are inspectable setup examples, not evidence that the reader's environment or cloud deployment works.

### [7] GitHub — Credential caching

[Caching your GitHub credentials in Git](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git)

Accessed 27 October 2026.

### [8] OpenAI — Sandboxing

[Sandboxing](https://learn.chatgpt.com/docs/sandboxing)

Permission settings and profile names can change. Check the documentation for the installed version.

Accessed 27 October 2026.

### [9] GitHub CLI — Reading an issue

[gh issue view](https://cli.github.com/manual/gh_issue_view)

Tool availability and authentication must be verified in the runner being used.

Accessed 27 October 2026.

### [10] GitHub — Fine-grained token permissions

[Permissions required for fine-grained personal access tokens](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens)

The required grant depends on the integration and operation.

Accessed 27 October 2026.

### [11] OpenAI — Connecting GitHub to ChatGPT

[Connecting GitHub to ChatGPT](https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt)

The chapter distinguishes a read-only connection from an integration verified to perform writes.

Accessed 28 October 2026.

### [12] GitHub — Protected branches

[About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

Availability depends on the repository and plan. Do not assume that a private repository has every protection described.

Accessed 15 November 2026.

---

[Previous: Chapter 2](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9002%E2%80%90v1) | [All chapters](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Home) | [Next: Chapter 4](https://github.com/Sasan-Yavari/ContractForge-BookEdition/wiki/Chapter%E2%80%9004%E2%80%90v1)