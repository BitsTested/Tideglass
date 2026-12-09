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

## C2 — Conditional controller and disc-image agreement (2026-12-08)

Use Sega/Xbox physical face-button positions (A south, B east, X west, Y north). Shared action semantics: A confirm/interact (context-dependent gameplay role not locked), B cancel/back, X reserved contextual action, Y recenter camera. Xbox right-stick click also recenters. No Nintendo-style reversal. Dreamcast analog stick moves, analog L/R triggers orbit horizontally with full 360-degree yaw, D-pad up/down adjusts pitch; D-pad becomes menu/command navigation when paused or in timeline combat; Start opens pause. D-pad left/right exploration role, jump/run and remaining gameplay bindings remain open. Xbox left stick moves, right stick orbits/pitches, Menu pauses. Avoid context leaks; test simultaneous movement and trigger orbit, recenter, dead zones, pause and resume. Intelligent follow and obstruction handling remain requirements. Implement one shared action layer and separate PC/Xbox and Dreamcast input adapters, plus optional Dreamcast-style PC profile. No essential feature may require a second stick. This is conditionally approved, not final mapping acceptance; C06/C07/M01/M02/I04 must respect it. Earlier provisional conflicting button mappings are superseded.

Native Dreamcast test deliverables: a bootable self-contained CDI disc image built from our own SH-4 game executable, with checksum and build instructions. Test Flycast on ROG Xbox Ally and the Director's Dreamcast-capable retro handheld (exact model/emulator unconfirmed), then original console with supported physical media. Test on a stock MIL-CD-compatible console; not every hardware revision supports self-boot CD-R. Investigate commercially manufactured physical disc options separately; no claims of official GD-ROM production or universal compatibility. No third-party BIOS or copyrighted game content in distributions. Windows/Linux native builds remain separate; emulator compatibility does not establish physical acceptance. Add early native boot/image and input smoke-test micro-sessions after R08 with management authorization. R01-only authorization unchanged.

## C3 — Studio identity and bilingual development (Director approved 2026-12-08)

Official development identity: **AI Slop Bilingual Studios**. Mascot: King Miguel, the crowned orange-and-white cat in purple and gold. Official bilingual signature: “Human-directed. AI-developed.” / “Dirigido por humanos. Desarrollado con IA.” Retain BitsTested as the existing GitHub account/remote identifier; no account or repository rename authorized. Both Tideglass and Xavier & Angelina use this studio identity. All player-facing UI, dialogue, tutorials, subtitles and gameplay text must be developed in English and natural Latin American Spanish together, with externalized string IDs, font/diacritic tests, language selection and parity checks. Do not require duplicated game logic. Voice localization scope remains to be determined. I01 must include an approved studio splash followed by title art; optimize separate runtime copies for Dreamcast and PC, preserve master artwork unchanged. No mandatory startup delay; measure splash impact. No new implementation authorized by this charter; R01 remains the current gate.

Approved master assets:
- `art/branding/king_miguel_ai_slop_bilingual_studios_emblem.png` — 2,393,520 bytes, SHA-256 `2446d52ff4f4d385db66812c0debe37d9e78abfa4f2dd3dd6a379f86f0b3c3c2`. Bilingual studio splash master.
- `art/branding/king_miguel_ai_slop_bilingual_proxies_cardback.png` — 3,298,932 bytes, SHA-256 `306cd7624b08c0aa7c7b650032c327c5c8f1553c2007c388fb02e8f419a86a31`. Approved proxy card-back variant; not the studio splash.

The Director authorizes these two artwork files for GitHub and Dropbox preservation. Both master files are preserved in Dropbox Studio Branding with the canonical filenames. The studio emblem is verified in GitHub; the proxy card-back GitHub upload is not verified. Do not substitute a redraw or infer approval of other assets. Commercial rights review remains separate.


## Verified artwork checkpoint
The official bilingual studio logo is now tracked on main at `art/branding/king_miguel_ai_slop_bilingual_studios_emblem.png` (Git blob `5da98293e26e38af8ba7895b640fcf68bc10860b`, 2,393,520 bytes; matches the approved original). This supersedes the earlier pending-upload wording for the studio logo only. The proxy card-back master is saved under the canonical filename in Dropbox Studio Branding; it was not found at either expected GitHub path on main.
