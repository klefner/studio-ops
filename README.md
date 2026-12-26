# studio-ops

Shared operating policies for every game repo in this studio (currently Lumina, Holesy/Downtown Devour,
and the `klefner.github.io` hub — future games too).

## Why this exists

Holesy's development built up a large, elaborate governance system over months, largely to compensate for
repeated failures to apply basic SDLC discipline. That system worked, but it lived entirely inside the
Holesy repo, tangled together with Holesy-specific paths, build-numbering, and tooling. When Lumina came
along later, it ran a much lighter, independent process — which was fine, until it became clear the two
games needed the *same* underlying discipline (know what's actually live, don't work directly on `main`,
don't let local/branch/live state quietly drift apart) without needing to reinvent or duplicate it per game.

This repo is that shared layer. Anything specific to one game — its exact paths, its build-numbering
scheme, its own backlog — stays in that game's own repo. Anything that should be *true the same way across
every game* lives here once.

## What's here

- **`AGENTS.md`** — the portable operating contract. Any AI system (or human) working on any game repo
  should read this first.
- **[`GAME_STUDIO_WORKFLOW.md`](GAME_STUDIO_WORKFLOW.md)** — shared Game Studio integration, specialist selection, game-specific quality gates and handoff evidence.
- **`templates/SOURCE_OF_TRUTH_TEMPLATE.md`** — the shape every game repo's own `SOURCE_OF_TRUTH.md` should
  follow. Copy it into a game repo's root, fill it in with that game's real facts, keep it current.

## Adoption status

| Repo | Status |
| --- | --- |
| `klefner/lumina` | Adopted — `AGENTS.md` + `SOURCE_OF_TRUTH.md` in place (PR #21) |
| `klefner/Holesy` | Not yet — has its own larger, pre-existing governance system; migrating it is real surgery, not a drop-in. Tracked in [Holesy#2](https://github.com/klefner/Holesy/issues/2). Needs a dedicated Codex prompt, not a Claude session, since Codex holds the local-machine context that migration needs. |
| `klefner/klefner.github.io` | Not yet — small static hub page, low urgency |
| Any new game repo | Adopt from day one — see below, don't reinvent or duplicate |

## Adding a new game repo to the studio

1. Copy `templates/SOURCE_OF_TRUTH_TEMPLATE.md` into the new repo's root as `SOURCE_OF_TRUTH.md`, filled in
   with that game's real values.
2. Add a short `AGENTS.md` to the new repo that says, in effect: "This repo follows the shared studio
   operating model at [studio-ops](https://github.com/klefner/studio-ops) — read that first, then this
   repo's own `SOURCE_OF_TRUTH.md` for the specifics." (See Lumina's for a real example once it's added.)
3. Don't copy the *content* of this repo's docs into the new repo — reference them. If a shared policy
   needs to change, it should change once, here.

## Scope, deliberately

This starts lean: the core discipline (know what's true, don't work on `main`, keep state distinctions
straight) rather than the full weight of everything Holesy accumulated (issue-log numbering, local
automation scripts, build-package manifests). Add more shared policy here only when more than one game
repo actually needs it — otherwise it stays local to whichever repo needed it first.
