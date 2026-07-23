# <Game Name> Source of Truth

_Copy this into the game repo's root as `SOURCE_OF_TRUTH.md`, fill in the real values, and keep it current._
_This is the one place that answers "what's actually true right now" for this repo — checked and updated_
_whenever it materially changes, not left to go stale. See [studio-ops/AGENTS.md](https://github.com/klefner/studio-ops/blob/main/AGENTS.md)_
_for the rules this file exists to support._

## Current State As Of <YYYY-MM-DD>

| Layer | Current value | Meaning |
| --- | --- | --- |
| Canonical repo | | Where this game's real work happens. |
| Active development branch | | The branch new work lands on before merging to `main`. |
| Is `main` current? | | Yes/no — if no, say what actually is current and why `main` lags. |
| Current build/version label | | However this repo marks a build (a version string, a commit hash, etc). |
| Live deploy URL | | |
| Live deploy verification method | | The concrete check — e.g. "curl `<url>/version.json`, compare the build hash to the latest merge commit." Must be something any session can actually run, not "ask the person who last checked." |
| Deploy source (branch / folder) | | Where the live deploy actually pulls from — call this out explicitly if it's ever different from the active development branch. |

## Non-Negotiable Distinctions

_Keep the shared ones from `studio-ops/AGENTS.md` in mind; add any game-specific ones here if this repo has_
_a history of a particular kind of state confusion (e.g. multiple build-candidate files, a package step_
_that can drift from source)._

## Known Open Risk Areas

_A short, living list — link out to actual issues rather than duplicating detail here. Delete resolved_
_items rather than letting them accumulate as stale history; that's what git history and closed issues are for._
