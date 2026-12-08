# Permanent Director charter — 0.1A.3R-C1

December 8, 2026. This charter supersedes earlier language that treated Dreamcast as an optional future port. It governs both GPT and Codex workers and does not authorize any additional micro-session.

**Imagine if Sonic Team developed a Wind Waker-inspired RPG with the tactical combat of Grandia II, designed to run natively on Sega Dreamcast hardware.**

## Creative direction
Wind Waker is the primary aesthetic reference; Jet Grind Radio is secondary. Expressive original characters, vivid maritime environments, crisp cel shading, hard lighting bands and strong silhouettes. True perspective third-person camera, unrestricted 360-degree yaw, camera-relative movement; not isometric. Grandia II inspires later tactical timeline combat. Use approved original art, not copied models, textures, music, logos, characters or source. No affiliation with reference-game publishers. Xavier & Angelina remains an independent, accessible non-combat game.

## Required targets
- Stock, unmodified Dreamcast: native SH-4/PowerVR build, 16 MB main RAM, 8 MB video RAM and 2 MB sound RAM. Target stable 30 FPS at 640x480 in supported 60 Hz modes; aim for 60 where practical. Provide a usable single-stick camera-control mapping. Flycast is a test stage, not a substitute for physical hardware acceptance.
- Windows x64 first; native Linux x64 and Steam distribution for both. Target 120 FPS at 1080p on the Director's ROG Xbox Ally (8.33 ms/frame); measure actual frame-time distribution, settings and power mode. Provide adjustable caps and frame-rate-independent gameplay. These targets are not measured results.
- Shared game logic and source assets; isolate rendering, input, audio, timing and storage. R08 must evaluate portable C/C++ and KallistiOS/PowerVR feasibility alongside the provisional Go renderer. No migration without approval. After R08, schedule a separate early native smoke-test and budget series before architecture lock, not at the end of the project. Use memory, geometry, texture, audio and frame budgets backed by measurement. Native PC and Dreamcast builds need not share an identical renderer or binary.

## Evidence and continuity
One worker, one authorized ID, one recoverable checkpoint. Three actual renderer or runtime images per visual micro-update, with source hash and capture method. Save images as evidence files, not inline in worker chats; management retrieves and displays them. Nonvisual work: N/A or labeled unchanged baseline. Preserve source, tests, build and handoff in durable authorized storage. No unapproved source publication. No hardware claims until tested. R01 remains the next authorized ID. All 56 sessions remain pending; no scope expansion.

References: https://kallistiosunchained.github.io/KallistiOS/ and https://partner.steamgames.com/doc/store/application/platforms/linux
