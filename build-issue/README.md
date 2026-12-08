# build-issue

Claude Code skill that builds an issue on one branch with agents doing the work: one agent for a small issue, one agent per slice for a larger one. It then opens one PR and has it reviewed with `pr-review`.

## Install

```bash
npx skills add ghalex/skills --skill build-issue
```

## Usage

```
/build-issue 235
```

## What it does

1. Reads the issue and the code, decides whether it is one slice or several, and asks the open design choices one at a time
2. Creates one branch from the latest `origin/main`
3. Runs one background agent per slice, one after the other (a small issue is one slice, so one agent); the session is the manager and checks each report and its commits
4. Rebases, pushes and opens one PR
5. Has a last agent on Opus run `pr-review` on the PR, review only
6. Reports the findings and stops; fixes only when asked

Needs the `pr-review` skill for the last step. When it is not installed, it pulls it from the llmbrain brain (`llmbrain skills pull pr-review`); without that it falls back to `code-review`.
