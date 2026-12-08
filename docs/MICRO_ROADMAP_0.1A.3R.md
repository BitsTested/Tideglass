# Tideglass Universe — 0.1A.3R micro-session roadmap

Director: Christopher S. Heinberg. Date: 2026-12-08. This revision supersedes the broad 0.1A.3 assignment; no earlier gate is declared accepted. Both commercial titles remain independent; Windows x64 first; native Linux and stock Dreamcast hardware are required targets. 56 bounded sessions, all pending acceptance.

## Mandatory worker contract
Before edits verify latest authorized commit, read START_HERE, ROADMAP, HANDOFF, this revision and relevant approved artwork; recover and hash accepted source and save restorable baseline. R01/R02 are inventory-only and may run without source. If durable storage is unavailable, stop before edits.
One ID, one behavior, one regression test or evidence target. Preserve prior tests. No unrelated cleanup. If complexity grows, checkpoint and split into a/b sessions. Save source after each successful change, not just at the end. After work return complete source archive (when applicable), SHA-256, exact commands/results, changed paths, actual screenshots where relevant, limitations, rollback and next ID. Verify checkpoint retrievability. Manager reviews evidence and Director authorizes each next ID. GPT and Codex interchangeable. No physical runtime claims from cross-compilation. Public repository: only authorized docs and approved artwork; no proprietary source or binaries absent explicit authorization or verified private storage. Do not auto-advance.

## R — Recovery and durability
| ID | Objective | Acceptance evidence |
|---|---|---|
| R01 | Remote inventory | Record branch, commit, paths, permissions; separate remote facts from local reports. |
| R02 | Archive inventory | Locate 0.1A.1/0.1A.2 archives, hash or declare missing. |
| R03 | Restore source | Extract latest recoverable source, compare manifest with bootstrap, save complete copy. |
| R04 | Portable baseline tests | Run existing tests unchanged; capture command/results and failures. |
| R05 | Windows baseline build | Cross-compile x64, hash executable; no runtime claims. |
| R06 | Blocked movement defect | Regression: stationary against wall must not animate walking. |
| R07 | Recover diagnostics | Restore verified HUD/controller status/minimap individually; split R07a-c if reconstructing. |
| R08 | Engine feasibility gate | Measure baseline renderer cost; document perspective and asset constraints; management decides engine direction. |

## C — Perspective and 360-degree camera
Keep primitive character and scene while isolating camera math.
| ID | Objective | Acceptance evidence |
|---|---|---|
| C01 | Perspective projection | Known vertices verify perspective scale and aspect. |
| C02 | Near-plane clipping | Crossing geometry produces no exploding triangles or invalid depth. |
| C03 | Orbit yaw | Full 360-degree orbit; front, sides, rear, wrap continuity. |
| C04 | Orbit pitch | Clamped vertical angle, stable horizon, no singularity. |
| C05 | Camera follow | Track stationary/moving target without changing orbit. |
| C06 | Camera controls | Right stick and mouse; dead zone, sensitivity, frame-rate independence. |
| C07 | Recenter | Single input resets behind facing; wrap and stationary tests. |
| C08 | Obstruction handling | Shorten distance at obstacle; smooth recovery when clear. |

## M — Movement and input
| ID | Objective | Acceptance evidence |
|---|---|---|
| M01 | Input adapter | Isolate keyboard/XInput states; press/release/disconnect. |
| M02 | Analog normalization | Dead zones, magnitude, diagonal speed; no drift. |
| M03 | Camera-relative walk | Forward at yaw 0/90/180/270, lateral and reverse tests. |
| M04 | Facing direction | Rotate toward movement vector; no wrap snap. |
| M05 | Acceleration and stop | Start/stop, varying time steps, limits and idle state. |
| M06 | Collision resolution | Walls, corners, sliding; no penetration or blocked walk animation. |
| M07 | Running toggle | Left-stick click and keyboard; correct speed/state, no repeated toggles. |
| M08 | Jump and landing | Gravity, grounded state, one jump per press, no floor penetration. |

## A — Angelina model and cel shading
Approved RPG art controls appearance; family art controls shared setting. Original low-poly 3D geometry, not flat poster masquerading as gameplay.
| ID | Objective | Acceptance evidence |
|---|---|---|
| A01 | Reference sheet | Record approved art paths/hashes, palette and silhouette; preserve originals. |
| A02 | Body proportions | Low-poly blockout; front/profile/rear silhouettes against reference. |
| A03 | Head and face | Recognizable geometry; front and three-quarter render. |
| A04 | Hair and goggles | Red-orange hair/goggles; silhouette/color from rotating camera. |
| A05 | Torso and clothing | Outfit shapes and color blocks from approved art; all sides. |
| A06 | Limbs and footwear | Limbs, gloves, boots; pivots and ground contact. |
| A07 | Equipment | Sword/accessories; attachment, scale, no obvious intersection. |
| A08 | Cel shading and outline | Discrete light bands, stable edges, gameplay legibility; actual render. |

## N — Character animation
| ID | Objective | Acceptance evidence |
|---|---|---|
| N01 | Articulation hierarchy | Joints/pivots, parent transforms, neutral pose. |
| N02 | Idle | Stable loop; no drift, sliding or clipping. |
| N03 | Walk cycle | Repeatable limb motion; front/side and loop seam. |
| N04 | Walk speed sync | Actual displacement drives cycle; slow, diagonal, blocked movement. |
| N05 | Run cycle | Distinct run, speed transition, ground contact. |
| N06 | Jump pose | Takeoff/airborne/landing state transitions. |
| N07 | Turn transitions | Facing and idle/walk/run blending; no flips or stale poses. |
| N08 | Animation regression | Scripted state sequence and actual frame captures; no new features. |

## H — Harbor environment
Small actual 3D harbor, initially up to 16 x 16 m.
| ID | Objective | Acceptance evidence |
|---|---|---|
| H01 | Map bounds and scale | Verify dimensions, character scale, spawn, bounds. |
| H02 | Dock geometry | Plank surfaces/paths; collision and navigation. |
| H03 | Ocean | Stylized water outside walkable area; depth ordering and no walk-through. |
| H04 | Harbor buildings | Approved architecture; silhouettes from orbit angles. |
| H05 | Crates and barrels | Placement and obstacle collision. |
| H06 | Nautical vessel | Docked boat; bow, stern, side views. |
| H07 | Sky and banners | Clouds and signage; visibility and palette. |
| H08 | Scene regression | Perimeter/obstacle traversal at all angles; clipping/collision/spawn recovery. |

## I — Integration and first Director build
No combat or quests. Only this stage creates the next Director-facing candidate.
| ID | Objective | Acceptance evidence |
|---|---|---|
| I01 | Title screen | Exact approved RPG artwork, correct aspect ratio, unchanged original. |
| I02 | Main menu and preview | Harbor Prototype, children's artwork/status preview, Settings, Exit; no false playable claim. |
| I03 | Settings | Camera sensitivity/basic controls; bounds and persistence if implemented. |
| I04 | Pause and focus | Menu/Esc, input clearing, resume/exit. |
| I05 | Performance diagnostics | Resolution, frame-time distribution, host and bottlenecks; no guessed Ally FPS. |
| I06 | Integrated regression | Prior suites, scripted movement, actual multi-angle renders; defects split into micro-sessions. |
| I07 | Windows candidate packaging | Accepted source, x64 ZIP, checksums, offline dependencies, controls. |
| I08 | Director hardware acceptance | Actual Ally launch, sticks, camera, walk/run/jump, collision and frame pacing. |

## Beyond prototype
0.1B: integrated prototype review, physical validation and engine direction. 0.2: production assets/lighting/shared asset conventions. 0.3: RPG exploration/interactions and children's touch/mouse controls/first workshop task. 0.4: RPG timeline combat sandbox; children's matching, sequencing, feedback. 0.5: independent vertical slices; 0.6: content, save/audio where appropriate, accessibility; 0.7: content completion; 0.8: alpha; 0.9: beta/packaging; 1.0: independently approved Windows/Linux Steam commercial releases and native Dreamcast acceptance. DC-R1: native Dreamcast toolchain, memory and geometry budgets, Flycast and hardware feasibility only after authorization. No compatibility claim until actual testing. Xavier & Angelina remains separate non-combat accessible game; preview is not release. Expand future gates into equally narrow sessions before assignment.

## Handoff fields
ID, base commit or source hash, pending/blocked/submitted/accepted status, changed paths, test commands and results, source location/hash, build location where applicable, limitations, rollback, next proposed ID. Preserve approved art unchanged. No engine replacement or release without authorization.

**Current authorization: R01 only.** All 56 pending. Last verified pre-revision main: 76d480b93ca8b3dc5a3086b529fdc39c70ea4570. Repository contains docs and approved art, not engine source.

## Director visual acceptance addendum — 2026-12-08

Wind Waker is the primary visual reference; Jet Grind Radio is secondary. Maintain original characters, approved artwork and distinct intellectual property. Replace isometric view with true perspective third-person camera, unrestricted 360-degree yaw and camera-relative walking. C01–C08 remain separate micro-sessions. For each engine-changing micro-update, save three actual renderer or runtime captures (e.g. front, side, rear or before/action/after as relevant) with source hash and capture method in the durable evidence package. Do not embed them in engineering worker chat; management retrieves and displays them directly. For nonvisual inventory/documentation work record N/A or clearly label unchanged baseline captures; do not fabricate images. No physical Director playtest until I08, after integrated candidate acceptance. Stock Dreamcast compatibility is mandatory; do not promise Wind Waker parity. R01 remains the next authorized session.


## Controlling Director charter — 0.1A.3R-C1

Read [DIRECTOR_CHARTER.md](DIRECTOR_CHARTER.md) before engineering. Stock Dreamcast native compatibility is a required design and eventual release gate, not optional. 120 FPS at 1080p on the ROG Xbox Ally is a measurable modern-PC target; stable 30 FPS is the initial Dreamcast target. Native Linux and Windows Steam releases. R08 must evaluate portable core and native backend feasibility; early separate native smoke-test and hardware-budget sessions require management authorization. Existing 56 IDs and R01-only authorization remain unchanged. This charter supersedes older optional-port wording.
