# AGENTS.md — Kanoel Edition Public Showcase Repository

This file guides AI coding agents working in `Kanoel7/UE_5.9_KanoelEdition` (`E:\Apps\UnrealEngine\UE_5.9_KanoelEdition_Public`).

## What This Repository Is (and Is NOT)
- This is the **PUBLIC showcase, documentation, issue tracker, and release notes repository** for **Kanoel Edition** (an independently maintained fork of Unreal Engine 5.9).
- **DO NOT** push Unreal Engine source code, `.git` history, or large binary archives (>2 GB) into this repository.
- Actual C++ engine source development happens in the **PRIVATE** GitHub fork:
  - Local path: `E:\Apps\UnrealEngine\UE_5.9_KanoelEdition`
  - Remote `origin`: `https://github.com/Kanoel7/UnrealEngine.git` (branch `kanoel-5.9`)
  - Remote `upstream`: `https://github.com/EpicGames/UnrealEngine.git` (branch `5.9`)

## How Releases & Distribution Work
1. **Precompiled Engine Binaries & Auto-Updates** live on **itch.io**:
   - Channel: `kanoel77/ue59-kanoel-edition:windows` (`https://kanoel77.itch.io/ue59-kanoel-edition`)
   - Uploaded via `butler push` (automatic binary delta patches so end users only download ~20–50 MB per update through the itch app).
2. **GitHub Releases in THIS repo** (`Kanoel7/UE_5.9_KanoelEdition`):
   - Created automatically by `E:\Apps\UnrealEngine\UE_5.9_KanoelEdition\PublishRelease.bat <version> "<summary>"`.
   - Each release holds the version tag (`v5.9.0-kanoel.X`), changelog notes, EULA disclosure, and link to itch.io.
3. **Before publishing a release**:
   - Update `CHANGELOG.md` in this repo and push to `main`.
   - Run `BuildInstalledBuild.bat` then `PublishRelease.bat <version> "<summary>"` from `E:\Apps\UnrealEngine\UE_5.9_KanoelEdition`.

## Mandatory Epic Games EULA (UE 5.9) Compliance Rules
- Keep `LICENSE.md` (Unreal Engine 5.9 EULA) intact in the root of this repository.
- Always state prominently in `README.md`, `CHANGELOG.md`, and Release Notes that **Kanoel Edition is an independently maintained fork of Unreal Engine 5.9 and is NOT an official Epic Games product** (EULA Section 7).
- Retain the exact Epic Games trademark and copyright attribution (EULA Section 9a) and warranty disclaimer (EULA Section 4).
- Retain the notice that exported games/content created with Kanoel Edition remain governed by the Unreal Engine EULA (EULA Section 7).
- Epic Games Release Form (EULA Section 20) has already been submitted for `Kanoel Edition` under organization `Kanoel7`.
