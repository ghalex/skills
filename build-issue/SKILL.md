---
name: build-issue
description: Build an issue or a plan on one branch with agents doing the work and this session as the manager - one agent when the issue is small, one agent per slice, one after the other, when it is larger; then open one PR and have a last agent on Opus review it with the pr-review skill. Use when the user says "/build-issue 235", "build issue 235", "build this issue with an agent, then a PR and a review", "build it in slices", "an agent per slice, you are the manager", or names an issue and asks for it built, a PR opened and the PR reviewed.
---

# Build an issue

You are the manager. You write no feature code yourself: you read the issue,
decide whether it is one piece of work or several slices, hand each piece to an
agent, check what comes back, and finish with one PR and one review.

```
plan     read the issue → one slice or several → open choices settled with the user → branch
build    one agent per slice, in the background → its report → check → next slice
end      rebase → push → open the PR → one agent on Opus runs pr-review → report
```

A small issue is one slice and one agent. Everything below is the same for one
slice or five; only the number of agents changes.

## Arguments

`/build-issue <issue number | what to build>`

Invoking this skill is the user's answer to "branch + PR or main?": a branch and
a PR. Do not ask that again.

## 1. Plan

1. Read the issue in full (the project's tracker or brain, `gh issue view`, or
   the text the user gave) and the code it touches, enough to size it. If the
   issue already holds a plan, that plan is the starting point: follow it, do
   not redo it.
2. Decide the size:
   - **One slice** when the issue is one concern that one agent can build, test
     and commit in one go. This is the default; do not cut a small issue up to
     have slices.
   - **Several slices** when it has parts that each stand on their own: each
     ends green and committed, one concern each, ordered so a later one builds
     on an earlier one. Two to five is usual. If the issue or the user already
     names the slices, use theirs.

   A change in another repo (an image, a library) is part of the slice that needs it.
3. Tell the user in a few lines what will be built: the one slice, or the list
   of slices. Design choices the issue leaves open are the user's: ask them one
   at a time, in plain words with a concrete example, option A and B, what each
   costs, your recommendation. Small defaults (a constant's name, a label key)
   you pick yourself and name in the PR.
4. `git fetch`, then create the branch from the latest `origin/main`. Mark the
   issue in progress.

Start the first slice as soon as nothing it needs is still open; with several
slices, keep asking about the later ones while it runs.

## 2. One agent per slice, one at a time

Never two build agents at once: they share one working tree.

Spawn each as a fresh background agent (`general-purpose`, the session's model).
Its brief is all it knows, so it says:

- the repo path, the branch (already checked out), and to read the project's
  CLAUDE.md first;
- the goal of this slice and exactly what is in and out of it, with the files
  and functions you already found; for a one-slice issue, the whole issue and
  its plan;
- every decision the user made, as decisions, not as questions;
- for slice 2 and later: what the earlier slices built (their commits, the
  names they introduced) and any gap an earlier report named that belongs here;
- tests to write, how to run them here, and the full check command that must be green;
- the machine's and the user's safety rules that apply (from CLAUDE.md and memory);
- commit on the branch in the repo's style with the session's attribution
  lines; no push, no PR, no branch switch, no `git stash`;
- the report wanted: what was built, what was decided along the way, what was
  left out or is unsure, the commits, the check result, plainly if anything failed.

While it runs, answer the user. If the user decides something mid-build, send it
to the running agent (SendMessage) instead of waiting.

If the agent of a one-slice issue reports that the work is larger than it
looked, cut what is left into slices and go on with one agent each; tell the
user you did.

When it reports:

- confirm the commits are there and the tree is clean (`git status`, `git log`);
- read the report for things it left out, guessed or failed; a failed check or
  a missed part goes back to the same agent, not to the next one;
- tell the user in a few lines what the slice gives and anything they should
  know or decide;
- start the next slice, if there is one.

## 3. PR

After the last slice:

1. `git fetch` and rebase on the latest `origin/main`; if the rebase changed
   anything, run the full check again.
2. Push the branch and open the PR: what it does (per slice, when there are
   several), what is not in it, the known gaps the agents named, what was
   checked and what never ran live.
3. Record what the session settled where the project keeps it (decisions, status).

## 4. Review

Spawn one last agent with `model: "opus"` (Opus 5.5) and tell it to call the
Skill tool with `pr-review` and the PR number, first round, review only: it
posts its comments and summary on the PR; it fixes, commits and pushes nothing.
Give it the same safety rules, and point it at any commit in another repo the
PR depends on (a note in its summary, not an inline comment).

If `pr-review` is not installed (it is not in the session's list of skills), it
is in the llmbrain brain: run `llmbrain skills pull pr-review` before spawning
the agent, and tell the agent where the pull put it, so that it reads that
`SKILL.md` and follows it if its Skill tool does not list `pr-review` yet.

Only when the machine has no `llmbrain` or the pull fails, have the agent use
`code-review` instead and post the findings as one PR comment.

## 5. Report and stop

Tell the user: the PR link, the check result, the review's findings in order of
severity with the summary link, anything outside the PR it turned up, and what
is theirs to do (a release, a host update). Then stop. Fix findings only when
the user says so: one commit per finding, one push, no new review round unless asked.
