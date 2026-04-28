<div align="center">

# Template

**Description for [Vintage Story](https://www.vintagestory.at/).**

TAGS · TAGS · TAGS · TAGS · TAGS · TAGS TAGS · TAGS · TAGS · TAGS · TAGS

[![CI](https://github.com/Elocrypt/VsModTemplate/actions/workflows/ci.yml/badge.svg)](https://github.com/Elocrypt/VsModTemplate/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Elocrypt/VsModTemplate?include_prereleases)](https://github.com/Elocrypt/VsModTemplate/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![VS 1.22.0](https://img.shields.io/badge/Vintage%20Story-1.22.0-purple)](https://www.vintagestory.at/)

</div>

---

> **IMPORTANT** MESSAGE: This is a Template README. Replace the description, tags, and features with your mod's actual content before publishing. Delete this message and the instructions below.

## Features

<table>
<tr>
<td width="50%" valign="top">

### Feature 1
- 
- 
- 

### Feature 3
- 
- 
- 
- 

### Feature 5
- 
- 
- 
- 

### Feature 7
- 
- 
- 

### Feature 9
- 
- 
- 

</td>
<td width="50%" valign="top">

### Feature 2
- 
- 
- 

### Feature 4
- 
- 
- 
- 

### Feature 6
- 
- 
- 
- 

### Feature 8
- 
- 
- 

### Feature 10
- 
- 
- 

</td>
</tr>
</table>

## Install

1. Download the latest `Template_<version>.zip` from the [Releases](https://github.com/Elocrypt/VsModTemplate/releases) page.
2. Drop the zip (don't extract it) into your Vintage Story `Mods/` folder:
   - **Windows:** `%AppData%\VintagestoryData\Mods`
   - **Linux:** `~/.config/VintagestoryData/Mods`
   - **macOS:** `~/Library/Application Support/VintagestoryData/Mods`
3. Launch Vintage Story. The mod should load automatically and be ready to use.

{SIDE}-side only — {no server install required.}

## Using it

- 
- 
- 

Detailed instructions for using the mod, with screenshots if helpful. If the mod has a settings dialog, explain how to access it and what each option does.

Settings are stored at:
- **Windows:** `%AppData%\VintagestoryData\ModConfig\Template\settings.json`
- **Linux:** `~/.config/VintagestoryData/ModConfig/Template/settings.json`
- **macOS:** `~/Library/Application Support/VintagestoryData/ModConfig/Template/settings.json`

Explain the settings file structure if it's not self-explanatory, and how users can edit it manually if they want to.

## Compatibility

- **Vintage Story 1.22.0** or later. Earlier versions aren't supported.
- Compatible with {list any known compatible mods or modpacks}. If you encounter issues with specific mods, please report them. 
- No known conflicts. If you encounter any, please report them.

## Languages

English, Spanish (Latin American), Spanish (Castilian), German, French, Italian, Japanese, Polish, Portuguese (Brazil), Portuguese (Portugal), Russian, Ukrainian. The game picks the right language automatically based on your client locale. Contributions welcome. See `src/Template/Lang/` for the existing lang files and `src/Template/Lang/README.md` for instructions on adding new languages or updating existing translations.

---

<details>
<summary><b>Building from source</b></summary>

### Requirements

- Vintage Story 1.22.0 or later (for the referenced game DLLs)
- .NET 10 SDK

### Setup

1. Install the Vintage Story client at a known location.
2. Set environment variables pointing at your install and data directories:
   - `VINTAGE_STORY` — the game install directory (contains `Vintagestory.exe`).
   - `VINTAGE_STORY_DATA` — the data directory VS creates/uses (contains `Mods/`, `ModConfig/`, `Saves/`). If your shortcut launches with `--datapath .\v`, this is `<install>\v`.

   ```powershell
   # Windows (PowerShell)
   [Environment]::SetEnvironmentVariable("VINTAGE_STORY",      "F:\VintageStory\Client_v1.22.0\Vintagestory",   "User")
   [Environment]::SetEnvironmentVariable("VINTAGE_STORY_DATA", "F:\VintageStory\Client_v1.22.0\Vintagestory\v", "User")
   ```

3. Restart your IDE so it picks up the new variables.
4. Open `Template.sln`.

If the variables are not set, `Directory.Build.props` falls back to `F:\VintageStory\Client_v1.22.0\Vintagestory` (install) and `<install>\v` (data) on Windows, so the default developer machine needs no configuration.

### Build

```powershell
dotnet build Template.slnx -c Release
```

Build output at `src/Template/bin/Release/net10.0/` is a complete, loadable mod folder (DLL + `modinfo.json` + assets). By default the build also deploys the mod to `$(VINTAGE_STORY_DATA)\Mods\Template` (the user-mods folder under the active data path) so it's picked up by the game on next launch. Disable with `/p:DeployMod=false`.

### Debug

Press <kbd>F5</kbd> in Visual Studio. The `Vintage Story` launch profile runs `%VINTAGE_STORY%\Vintagestory.exe --datapath .\v` with the debugger attached; the post-build deploy puts the freshly-built mod into the matching data path's `Mods` folder first. If you use a different datapath, edit `src/Template/Properties/launchSettings.json`.

### Test

```powershell
dotnet test Template.slnx -c Release
```

x tests in `src/Template.Tests/` run in a headless Vintage Story instance. The test project references the same game DLLs as the main mod, so you can write tests that use real game types and services. See `src/Template.Tests/README.md` for instructions on writing new tests.

### Package a release

```powershell
./build/package.ps1 -Configuration Release -Version 1.0.0
```

Produces `build/dist/Template_1.0.0.zip`, ready to upload to the Vintage Story mod portal. On push of a tag matching `v*.*.*`, GitHub Actions runs the same script and publishes a release automatically — see `.github/workflows/release.yml`.

### Architecture

The codebase is layered:

- **`src/Template/`** — main mod code, organized by feature. Each feature folder contains its own domain, infrastructure, and presentation code, so it's easy to find everything related to a specific feature in one place. The main mod class also lives here, as the entry point that ties everything together.
- **`Domain/`** — core logic, independent of Vintage Story. This is where the main features live, implemented as pure C# classes with no game-specific dependencies. This makes them easier to test and reuse in other contexts.
- **`Infrastructure/`** — VS-specific services and utilities, like the ticking system, event bus, and settings management. These are thin wrappers around game APIs that the domain layer depends on.
- **`Presentation/`** — UI components, view models, and other client-side code. This layer depends on both the domain and infrastructure layers to implement the actual user-facing features.
- **`Configuration/`** — settings classes and logic for loading/saving them. The main mod class also lives here, as the entry point that ties everything together.
- `Assets/` — icons, textures, and other static assets used by the mod. These are embedded into the DLL at build time and accessed via the `AssetLoader` service.

</details>

## License

MIT — see [LICENSE](LICENSE). Icons and textures are original work and ship under the same license.

## Credits

- 
- by [Elocrypt](https://github.com/Elocrypt).
