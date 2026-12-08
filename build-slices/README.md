# build-slices

Claude Code skill that builds an issue slice by slice on one branch, one agent per slice, then opens one PR and has it reviewed with `pr-review`.

## Install

```bash
npx skills add ghalex/skills --skill build-slices
```

## Usage

```
/build-slices 235
```

## What it does

1. Reads the issue and the code, cuts the work into slices, and asks the open design choices one at a time
2. Creates one branch from the latest `origin/main`
3. Runs one background agent per slice, one after the other; the session is the manager and checks each report and its commits
4. Rebases, pushes and opens one PR
5. Has a last agent on Opus run `pr-review` on the PR, review only
6. Reports the findings and stops; fixes only when asked

Needs the `pr-review` skill for the last step (falls back to `code-review`).
