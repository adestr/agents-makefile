# Agent instructions

These rules apply to all work that changes this repository.

[workflow.md](./workflow.md) is the product this repository publishes for other repositories to use. You do not need to follow it when working here.

## 1. Work from an issue

All work must be based on a GitHub issue that defines clear requirements or acceptance criteria.

- Read the issue and its comments before you change anything: `gh issue view <number> --json title,body,comments`
- If there is no issue, or its requirements are unclear, stop and ask the human. Agree the requirements and record them in an issue before you start.
- Keep the change within what the issue asks for. If the requirements change, update the issue.

## 2. Commit to a feature or bugfix branch

All changes must be committed to a feature or bugfix branch. Never commit directly to `main`.

- Start the branch from an up-to-date `origin/main`.
- Name it `feat/<issue-number>-<short-description>` for a feature, or `fix/<issue-number>-<short-description>` for a bugfix.
- Do not add new work to a branch whose pull request has already been merged or closed.
