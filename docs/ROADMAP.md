# Tideglass Universe — master roadmap v0.1A

Date: 2026-12-08. Windows first; native Linux and stock Dreamcast hardware are required release targets, subject to actual validation. Two original titles: Tideglass (oceanic RPG) and Xavier & Angelina: Help Mom and Dad at Work! (accessible educational harbor game). Preserve original October concept artwork privately as reference, not production models or retail branding. Commercial rights and originality audit required. No official Sega affiliation.

| Gate | RPG track | Children's track / shared foundation | Acceptance evidence |
|---|---|---|---|
| 0.1A | 4×4 m harbor walking prototype | Shared simulation/rendering foundation and original artwork | Win x64 build, portable tests, real Ally launch/controller/collision |
| 0.1A.1 | Independently verify baseline and correct demonstrated defects | Preserve shared foundation | Verified source, tests, build, device-test checklist |
| 0.1B | Refine movement and camera; input diagnostics | Study touch/mouse/controller access; distinct UI | Frame timings, input tests, playable package, hardware report |
| 0.2 | Low-poly characters, lighting, geometry/asset pipeline | Shared asset conventions; approachable visuals | Reproducible asset import, visual comparison and licensing inventory |
| 0.3 | Harbor exploration, interaction and scene transitions | One accessible workshop activity prototype | Independent loops; accessible prompts; restart and controls |
| 0.4 | Party and timeline combat sandbox | Matching, sequencing and task feedback | Tests for combat order and educational tasks |
| 0.5 | Vertical slice: harbor, dungeon, encounter | Vertical slice: complete workshop activity chain | Playable builds; QA; user feedback |
| 0.6 | Story chapter, save/load, audio | More activities and accessibility testing | Save integrity, original audio/art, playtest results |
| 0.7 | Complete content production | Complete planned activity set | Content and feature freeze criteria |
| 0.8 | Alpha | Alpha | Regression suite; bug tracker; performance budgets |
| 0.9 | Beta and commercial packaging | Beta and accessibility validation | Store assets, licensing, controller and install validation |
| 1.0 | Windows/Linux retail-ready release | Independent Windows retail-ready release | Director approval; no critical defects; release and rollback plans |
| DC-R1 | Research separate native Dreamcast target | Reuse appropriate low-cost assets where feasible | Toolchain, memory and geometry budgets, test binary in Flycast; real hardware later |

## Continuity rules
1. Manager issues one bounded milestone with requirements, exclusions and acceptance tests. GPT may implement while Codex credits are unavailable. Codex picks up the same checkpoint when available; do not duplicate work.
2. Worker reads START_HERE, ROADMAP, HANDOFF and latest source before edits. Preserve original artwork, accepted functionality and user data. Use isolated branches. Never claim commits or CI that did not happen.
3. Worker returns updated source, runnable build if possible, exact build command, changes, tests and raw results, known defects, acceptance status, next task and updated handoff. Include platform/environment and hashes when available.
4. Manager independently reviews evidence. Director runs hardware tests and authorizes progression. Do not confuse a prototype, cross-compile, successful CI or generated artwork with release-ready gameplay.
5. Architecture choice is provisional: Go 1.23 pure software rasterizer with Win32/XInput adapter, no external dependencies. Do not lock retail engine selection until profiling, asset-pipeline and Dreamcast feasibility review. Keep simulation separate from platform code. Dreamcast cannot run this Windows binary; native port/toolchain and renderer may require a rewrite. No platform promise.

## Retail readiness
Reproducible builds, controller and keyboard validation, performance evidence, original or licensed assets, crash and save integrity testing where relevant, accessible controls, storefront compliance, appropriate packaging, rollback plan and no unresolved critical defects. Independent acceptance for each game.

## Current gate — superseding micro-session revision

The controlling current execution plan is [0.1A.3R — 56 micro-sessions](MICRO_ROADMAP_0.1A.3R.md). Earlier broad worker authorizations are superseded; R01 only is the next read-only inventory. The original gates below are retained as historical context and long-range objectives, not instructions to advance. All micro-sessions are pending management acceptance.

## Historical 0.1A gate
0.1A physical validation remains pending. 0.1A.1 is the bounded initial worker assignment for baseline recovery and verification; do not proceed to 0.1B without Director acceptance. Initial repository contains documentation only. Source, original concept art and binary are retained in the Director's bootstrap archive and should not be committed to a public repository without explicit authorization.

This Markdown roadmap is the canonical worker-readable counterpart to the existing 0.1A Word roadmap. It incorporates the repository establishment and baseline verification addendum.


## Controlling Director charter — 0.1A.3R-C1

Read [DIRECTOR_CHARTER.md](DIRECTOR_CHARTER.md) before engineering. Stock Dreamcast native compatibility is a required design and eventual release gate, not optional. 120 FPS at 1080p on the ROG Xbox Ally is a measurable modern-PC target; stable 30 FPS is the initial Dreamcast target. Native Linux and Windows Steam releases. R08 must evaluate portable core and native backend feasibility; early separate native smoke-test and hardware-budget sessions require management authorization. Existing 56 IDs and R01-only authorization remain unchanged. This charter supersedes older optional-port wording.
