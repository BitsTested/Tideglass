# Engineering handoff — 0.1A

2026-12-08. Documentation checkpoint. Prior local engineering reported successful cross-compilation and four portable tests; worker must independently reproduce. Windows/Ally execution and hardware controller validation remain pending.

## Local bootstrap archive contents (not yet committed)
- engine/engine.go: independent simulation and software rasterizer; fixed orthographic camera, flat colors, depth buffer and outlines; 4 × 4 world units, 16 tiles.
- engine/engine_test.go: boundary, movement, diagonal normalization and renderer image-change tests.
- cmd/tideglass/main_windows.go: Win32 window and GDI blit, keyboard, XInput polling and aspect-preserving resize.
- cmd/preview: portable PNG rendering.
- builds/0.1A/Tideglass.exe: unsigned Windows x64 GUI executable, with SHA256SUMS.txt.
- art/: original concept art for both games. harbor_preview.png is a portable renderer output, not a Windows runtime capture.
- docs/: existing Word roadmap and supporting documentation.

## Reproduction commands
From source root:
```sh
go test ./engine
go run ./cmd/preview harbor_preview.png
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags='-H=windowsgui -s -w' -o Tideglass.exe ./cmd/tideglass
```

## Director hardware checklist
Extract archive; verify checksum and source before deciding whether to run unsigned software. Do not disable security protections. Launch on Windows x64; confirm visible character and harbor. Test left stick, D-pad, WASD/arrows, diagonal movement, idle stop, all boundaries, resize, focus, R reset, Esc exit. Record any crashes, flicker, stutter and measured frame rate if available.

## Limitations
Primitive placeholder character; fixed camera; CPU renderer; no combat, audio, save system, independent children's build or Dreamcast binary. Provisional architecture only. No physical acceptance, measured Ally FPS, or GitHub CI established.

## Next assignment
0.1A.1: recover source, independently reproduce and fix defects, preserve scope, submit evidence and downloadable Windows build to management. Do not progress to 0.1B without approval.

## Management addendum — 0.1A.3R, December 8, 2026

The previous broad worker assignments are superseded. Use [the micro-session roadmap](MICRO_ROADMAP_0.1A.3R.md) and START_HERE.md. At last pre-revision audit, main was 76d480b93ca8b3dc5a3086b529fdc39c70ea4570; approved art and documentation were present, but no engine source, engineering branch or CI run. Local 0.1A.1/0.1A.2 changes are reported, not independently accepted. The second worker became read-only; its engineering results are not verified. No cause for read-only status is established. R01 verifies remote inventory only; R02 checks archives. Do not begin edits before an accessible durable checkpoint exists. No physical testing until the integrated candidate reaches I08. All 56 IDs pending.
