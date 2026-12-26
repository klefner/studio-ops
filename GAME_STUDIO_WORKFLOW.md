# Game Studio integration — studio operating standard

Adopted as a shared development methodology, not a runtime dependency or a replacement for the studio's operating controls. See [AGENTS.md](AGENTS.md). Applies to original browser games, including maintenance of existing games.

## Start every material game task

1. Team Sync establishes the real repository, source branch and SHA, candidate/build version, local/upstream parity (or what cannot be verified), applicable owner requirements and release target. Do not equate candidate with main or live.
2. Record the player-facing objective, existing behavior, scope/non-goals and observable acceptance criteria. Preserve the game's approved fantasy, mechanics, accessibility, commercial distribution and asset licensing constraints.
3. Identify the existing stack and the applicable Game Studio capability below. If available, load its current instructions; do not merely name the plugin. If unavailable in this agent/environment, apply the portable rules in this document and disclose the missing capability. Do not imply that a cloud plugin is installed on an owner's desktop or in another agent.
4. Identify existing test commands and the smallest safe baseline/implementation plan; note any blocked prerequisite. Use a reversible branch from the confirmed working baseline. Do not migrate a game, replace its renderer, change rules, introduce packages or change release targets merely because a plugin recommends a default.

## Select the specialist by work type

| Work | Game Studio capability | Evidence/deliverable |
| --- | --- | --- |
| New game concept or mixed design/implementation | Game Studio | player verbs, core loop, failure/reset, progression, target session length, stack decision, test approach |
| Architecture and performance | Web Game Foundations | actual state ownership, input map, render/camera boundaries, asset and save strategy, performance baseline |
| Existing Phaser game or approved new 2D engine | Phaser 2D Game | scenes, deterministic rules, animation/input integration, tests |
| Existing or approved vanilla Three.js | Three WebGL Game | scene and camera, renderer, physics and loader validation |
| Existing or approved React-hosted 3D | React Three Fiber Game | state ownership, scene/UI integration |
| 2D animation/assets | Sprite Pipeline | source/license, consistent anchors, scale, frame timing and preview |
| 3D asset delivery | Web 3D Asset Pipeline | source/license, GLB/glTF as appropriate, pivots/units, collision/LOD and runtime cost |
| HUD, menus, overlays, camera/input interaction | Game UI Frontend | actual game-state views, desktop and phone screenshots, no obstruction or input capture regressions |
| Candidate or regression validation | Game Playtest | player-oriented walkthrough, deterministic tests as applicable, screenshots, issues and severity |

Phaser is a default for **new** 2D browser games; vanilla Three.js or React Three Fiber are options for **new** 3D browser games. Existing Canvas 2D, custom WebGL and other runtimes remain valid; use the stack-neutral architecture, UI and QA guidance. Unity is a separate implementation track (Unity-specific tooling and validation, when available). No engine switch or Unity port is implied.

## Implementation and quality gates

- Simulate rules independently of the presentation where practical; establish a single gameplay state authority. Cameras, animations, replays and menus must not silently alter game rules, timers or saved progression. Keep changes incremental; do not refactor unrelated subsystems.
- Map input to actions; confirm keyboard, pointer and supported touch/controller paths; block gameplay input while modal/menu input owns it. Keep physical field/world coordinates independent of zoom and viewport.
- Prefer accessible interface controls and preserve the playable area. Validate HUD legibility, safe areas, responsive layout and reduced motion in representative states; use DOM UI where it fits the existing architecture.
- Track asset provenance and commercial licenses; confirm assets load locally in the actual distributable and do not introduce unapproved external dependencies.
- For each behavior change: establish a baseline, add or update targeted regression tests, run the applicable existing suite, inspect the diff and record test commands, results, failures/flakes and limitations. Never represent a passing unit test as evidence of actual rendering or playability.
- For browser changes: boot the exact candidate in a real browser; exercise core player verbs and scene transitions, inspect console/network errors, and capture and review representative screenshots (mandatory for Canvas/WebGL visual work). Compare desktop and phone profiles; exercise orientation/resize, overlays, touch mapping, pause/resume and game state continuity as applicable. Use physical-device testing where supported; emulation is not a physical-device pass. Record explicit not-run/unavailable items rather than silently waiving them.
- For performance-sensitive changes, reproduce the problem; record device/browser profile, frame times or FPS, memory/load or other relevant measurements before and after. Set criteria based on baseline and product requirements, not unsupported universal targets.
- For saves, verify fresh start, persistence/reload and compatibility with existing player data using isolated test storage. Do not wipe real player data.
- Before promotion, the QA/release role confirms source SHA, exact candidate/version, package identity, test and visual evidence, unresolved severity and release verdict. Block material regressions and required checks that are not verified; escalate exceptions to the owner. Respect each project's existing release authorization and production controls; this workflow does not grant deployment permission.

## Handoff record (keep in the game's existing records)

Record on the task/PR: objective; baseline SHA/build and distribution; selected skill(s) and availability; scope/acceptance criteria; changed files; test commands and results; screenshot/evidence locations; defects with reproduction, severity and affected subsystem; device coverage and not-run items; next action and release status. Keep artifacts in the project's existing durable QA location. Use the existing reporting system rather than a competing backlog or duplicate source of truth.

## Adoption

Keep the studio policy in this repository and link to it from existing game agent/handoff documentation. Respect each game's packaging exclusions (agent instructions and QA evidence are not public game assets). Existing projects should adopt architecture/UI/playtest gates first without an engine rewrite; apply runtime-specific guidance only where the runtime matches. New games start with the full workflow before selecting a stack. Existing, stronger game-specific controls remain binding.

OpenAI references: [skills](https://developers.openai.com/plugins/concepts/skills), [Codex project instructions](https://developers.openai.com/cookbook/examples/codex/codex_prompting_guide).
