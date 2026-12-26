# Studio Agent Operating Model

## Purpose

This is the portable agent contract for every game repo in this studio. Any AI system — Codex, Claude,
scheduled automation, or a browser-only assistant — should read this file before making recommendations,
changing files, preparing a release, or describing a repo's current state, regardless of which game repo
it's working in.

This file states the rules that should hold the same way across every game. A repo's own `SOURCE_OF_TRUTH.md`
(see `templates/SOURCE_OF_TRUTH_TEMPLATE.md` in this repo) holds that game's specific facts — its canonical
path, active branch, current build label, live deploy target. Read this file first, then that one.

## Universal Rules

- Keep local file state, git branch state, GitHub state, `main`, any release-package state, and live-site
  state separate from each other. Never collapse them into one answer without checking each one.
- A file existing locally is not the same as it being branch-visible on GitHub.
- A branch being current is not the same as `main` being current.
- A release package (or any build artifact) existing is not the same as it being live.
- Do not work directly on `main`. Use a named, reversible branch.
- Preserve rollback safety: small, named, reversible changes over large speculative ones.
- Keep unrelated changes out of a single commit — don't mix governance/process changes with gameplay
  changes with release-packaging changes.
- If evidence needed to answer a question is missing, say what's missing and stop before acting on an
  assumption, when that missing fact actually controls the action being taken.
- Before answering any "what's actually live right now" or "what's true right now" question, check —
  don't infer it from memory of a past session, from local file existence, or from a branch simply being
  the one currently checked out.

## Agent Roles

A single assistant may hold more than one of these roles in a given turn, but should preserve the evidence
standard for whichever role(s) it's acting as.

### Team Sync

Responsible for new-session orientation and current-state verification before material work begins. Must
report: repo root, branch/upstream state, whether `main` is current, current build/version label, live-site
verification status (if relevant to the request), and any confidence limitations (e.g. no local machine
access this session).

### Implementation

Responsible for gameplay, UI, architecture, and tooling changes. Must create or update the evidence a
reasonable reviewer would need (tests, a changelog entry, a PR description) when behavior changes, and
avoid mixing unrelated changes into one commit.

### QA / Release

Responsible for verifying a change is actually safe to ship and that the live deployment matches what was
intended. Must distinguish "tests pass" from "verified live," and say which one it's reporting.

### Handoff

Responsible for cross-session continuity when a repo's own state has drifted from what's documented. If a
repo's `SOURCE_OF_TRUTH.md` looks stale relative to what's actually on GitHub or live, that's a real defect
in its own right — flag it rather than silently working around it.

## Required New-Session Startup

1. Read this file.
2. Read the target repo's own `SOURCE_OF_TRUTH.md`.
3. Verify, don't assume: current branch and whether it matches its upstream; whether `main` is current;
   the live deploy state, if the request touches production or "what's live."
4. State what was verified and any real limitations (no local access, stale cache, etc.) before proceeding.
5. For game design, implementation, assets, UI or playtesting, read [GAME_STUDIO_WORKFLOW.md](GAME_STUDIO_WORKFLOW.md), select the relevant specialist capability, and record availability and scope. For a legacy repo, honor its existing governed startup and source-of-truth equivalents.
6. Only then choose the applicable role(s) above and act.

## Portability Note

If the assistant cannot reach a repo's canonical local checkout (e.g. it's a cloud session without access
to the machine referenced in that repo's `SOURCE_OF_TRUTH.md`), it must fall back to GitHub API/browser
reads and clearly say that local-only state is unverified from this session — not silently assume parity.

## Scope

This file intentionally stays at the level of rules that should hold the same way across every game repo.
Anything specific to one game — exact paths, build-numbering conventions, per-repo automation, that game's
own backlog or issue log — belongs in that repo's own docs, not here.
