# Kanoel Edition — Unreal Engine 5.9 Fork

> [!IMPORTANT]
> **Independent Fork Disclosure (Unreal Engine EULA — Section 7)**
>
> **Kanoel Edition** is an **independently maintained fork** of Unreal&reg; Engine 5.9. It is **not** an official Epic Games product and is not endorsed by, sponsored by, or affiliated with Epic Games, Inc.

---

## How to Install & Get Automatic Updates (For Developers / Users)

You do **not** need Git, Visual Studio, or to compile Unreal Engine from source. **Kanoel Edition** is distributed via **itch.io**, which works like a lightweight launcher and delivers **automatic binary delta updates** (~20–50 MB per update instead of re-downloading the whole engine).

### Step-by-Step Setup (3 Minutes)
1. **Install the free itch app**: download and install from **[https://itch.io/app](https://itch.io/app)** (and sign in / create a free itch.io account).
2. **Install Kanoel Edition**:
   - Open **[https://kanoel77.itch.io/ue59-kanoel-edition](https://kanoel77.itch.io/ue59-kanoel-edition)** (or search for `Kanoel Edition` inside the itch app).
   - Click **Install** and choose a short folder path on an SSD (e.g., `E:\UnrealEngine\UE_5.9_KanoelEdition`).
3. **Launch the Editor**:
   - Click **Launch** in the itch app, or run `Engine\Binaries\Win64\UnrealEditor.exe` directly.
4. *(Optional)* **Link `.uproject` files**:
   - To open your Unreal projects directly with Kanoel Edition via right-click → *Switch Unreal Engine version...*, run once:
     ```powershell
     Engine\Binaries\Win64\UnrealVersionSelector-Win64-Shipping.exe /register
     ```

### How Updates Work Automatically
- Whenever a new version of **Kanoel Edition** is released, the **itch app** detects it automatically and downloads **only the changed bytes** (delta patch, usually 20–50 MB).
- You never need to manually download archives from GitHub or reinstall the engine.

---

## How GitHub & itch.io Work Together
- **[itch.io](https://kanoel77.itch.io/ue59-kanoel-edition)** — hosts the precompiled Windows (`Win64`) engine builds and delivers fast automatic delta updates via the itch app.
- **[GitHub Releases](https://github.com/Kanoel7/UE_5.9_KanoelEdition/releases)** — official version history, release notes, and links to each update.
- **[GitHub Issues](https://github.com/Kanoel7/UE_5.9_KanoelEdition/issues)** — bug reports, crash logs, and feature requests.

---

## What's Different in Kanoel Edition
- Built on top of **Unreal Engine 5.9** (regularly synced with upstream `5.9` updates from Epic Games).
- Includes built-in independent fork UI disclosure (`KanoelBranding` Editor plugin).
- See [CHANGELOG.md](CHANGELOG.md) for the full list of features, improvements, and fixes.

---

## License & End User Notice (Unreal Engine EULA)

This fork and any precompiled binaries distributed here contain **Licensed Technology** governed by the **Unreal&reg; Engine End User License Agreement** ([LICENSE.md](LICENSE.md) | [unrealengine.com/eula](https://www.unrealengine.com/eula)).

- By downloading, installing, or using **Kanoel Edition**, you agree to be bound by the terms of the Unreal&reg; Engine End User License Agreement.
- **Exported Projects & Content (EULA Section 7)**: Any game, application, code, or content you build, package, or export using Kanoel Edition that contains Unreal Engine Licensed Technology is a separate Product governed by the Unreal&reg; Engine End User License Agreement, including its royalty, reporting, and seat subscription terms where applicable.
- **Disclaimer of Warranties & Liability (EULA Section 4)**: Kanoel Edition and any embedded Unreal&reg; Engine Licensed Technology are provided **"AS IS"** without warranty of any kind. Kanoel7 and Epic Games, Inc. explicitly disclaim all representations, warranties, conditions, and liabilities related to the Licensed Technology to the fullest extent permitted by law.
- **Third-Party Software**: All third-party software notices and licenses bundled with Unreal Engine remain preserved under `Engine/Source/ThirdParty/Licenses` and `Engine/Extras/ThirdPartyNotUE` inside each distribution.

---

## Attribution & Trademarks

- Kanoel Edition uses Unreal&reg; Engine. Unreal&reg; is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere.
- Unreal&reg; Engine, Copyright 1998 - 2026, Epic Games, Inc. All rights reserved.
