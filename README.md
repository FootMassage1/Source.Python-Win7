# Source.Python-Win7

Source.Python for the current Counter-Strike: Source dedicated server, running natively on **Windows 7** with no VxKex or other compatibility layer.

This repo exists because stock Source.Python no longer works on Windows 7, and because the fixed CS:S build was only available as a loose zip on Google Drive. The release here is a documented, checkable package of that fix plus the Win7 runtime changes.

## Part of the Windows 7 CS:S + WCS stack

This repo is one of three releases that together run **WCS (Warcraft: Source) on a Windows 7 Counter-Strike: Source server**, with no VxKex or other compatibility layer. Each does a different job. The full setup needs all three, plus the third-party pieces listed below.

| Release | What it does | Depends on |
|---|---|---|
| [sourcemod-Win7](https://github.com/FootMassage1/sourcemod-Win7) | SourceMod 1.12 that loads on Windows 7. Provides the admin system and SourceMod plugins, including the Master Collection's `custom_ManifestCommandLibrary.smx`. | Metamod:Source |
| [Source.Python-Win7](https://github.com/FootMassage1/Source.Python-Win7) | Source.Python with Python 3.13 for Windows 7. WCS is a Source.Python plugin, so nothing else in the stack runs without this. | Metamod:Source |
| [EventScripts-Emulator-Win7](https://github.com/FootMassage1/EventScripts-Emulator-Win7) | Runs old EventScripts-format content as a Source.Python plugin. The Master Collection's 270+ races are in that format, so WCS needs it to load them. | Source.Python-Win7 |

SourceMod and Source.Python do not depend on each other; both load through Metamod. The emulator runs inside Source.Python, and WCS uses the emulator to read the races.

**Third-party pieces:**
- [Metamod:Source](https://www.metamodsource.net/) 1.12 (the official 32-bit files work as they are)
- [srpg/WCS, branch `Fixed`](https://github.com/srpg/WCS/tree/Fixed)
- [ManifestManah/Content-Package-Master-Collection](https://github.com/ManifestManah/Content-Package-Master-Collection) (races and items)

**Install order:**
1. Metamod:Source, then check the server starts.
2. [sourcemod-Win7](https://github.com/FootMassage1/sourcemod-Win7)
3. [Source.Python-Win7](https://github.com/FootMassage1/Source.Python-Win7)
4. WCS (`Fixed` branch)
5. [EventScripts-Emulator-Win7](https://github.com/FootMassage1/EventScripts-Emulator-Win7)
6. The Master Collection. Load order in `autoexec.cfg` matters: `es_emulator`, then `wcs`, then `commandsx`.

Tested together on Windows 7 with the current CS:S dedicated server: all three load and WCS runs with the Master Collection's races.

## What is in the release zip

The zip is a normal Source.Python install for `cstrike`, with two changes for Windows 7:

| Part | Source | Why |
|---|---|---|
| Source.Python CS:S build | srpg's precompiled build, posted in upstream [issue #536](https://github.com/Source-Python-Dev-Team/Source.Python/issues/536) | Built against the updated hl2sdk. Includes the `KeyValues` layout fix ([#537](https://github.com/Source-Python-Dev-Team/Source.Python/pull/537)) and the gamedata update ([#535](https://github.com/Source-Python-Dev-Team/Source.Python/pull/535)) |
| `python313.dll` (3.13.18, 32-bit) | [PythonVista](https://github.com/adang1345/PythonVista) `embed-win32` zip | Python 3.13 from python.org imports Win8+ APIs. PythonVista rebuilds it for Windows 7 |
| `api-ms-win-core-path-l1-1-0.dll` | [adang1345/api-ms-win-core-path](https://github.com/adang1345/api-ms-win-core-path), as shipped with PythonVista | Windows 7 lacks the `PathCch*` functions Python 3.13 imports from this API set |

## The problems this fixes

1. **Missing DLL error on startup.** Python 3.13 imports `PathCchCombineEx` and `PathCchSkipRoot` from `api-ms-win-core-path-l1-1-0.dll`, which Windows 7 does not have. Fixed by the PythonVista `python313.dll` and the shim DLL.
2. **`Could not retrieve interface ServerGameDLL010` crash.** Old Source.Python builds were compiled against an older SDK than the current server. Fixed by using a build compiled against the updated SDK.
3. **Instant crash when a player joins.** The 2026-09-16 CS:S update added a member to `KeyValues`, so Source.Python's compiled layout no longer matched. This broke `Event.variables`, `ev['userid']` and `get_int`. Fixed by the SDK update plus upstream #537.

## Requirements

- Windows 7 SP1, 32-bit srcds (the current CS:S server).
- Windows update **KB2533623** or **KB3063858**. These are needed for PythonVista's Python builds to load.
- Metamod:Source for the current CS:S server.

## Install

The zip is pre-packaged so that its contents drop straight into the server root.

1. Install Metamod:Source and confirm the server starts.
2. Download `Source.Python.-.Windows.7.zip` from the [release](../../releases) and extract it.
3. Open the extracted `Source Python - Windows 7` folder and copy **everything inside it** into your server root, the folder that contains `srcds.exe` (for example `C:\cssserver`). Merge folders if asked.
4. Check that these ended up in the right places:
   - `api-ms-win-core-path-l1-1-0.dll` in the server root, next to `srcds.exe`
   - `cstrike\addons\source-python.dll` and `cstrike\addons\source-python.vdf`
   - `cstrike\addons\source-python\bin\core.dll`
   - `cstrike\addons\source-python\Python3\plat-win\python313.dll`
5. Start the server. The console should show `[Source.Python] Loaded successfully.`
6. Join the server to check that it doesn't crash.

## Status and limits

Be clear about what has and has not been checked:

- **Verified on one server:** loads on Windows 7, accepts player joins, and runs plugins.
- **Not built here.** The Source.Python binaries are srpg's upstream-issue build, not compiled by this repo. This repo does not yet rebuild them from source, so there is no build log tying them to a commit.
- **Not yet scanned.** A full import scan of every bundled `.dll` and `.pyd` for Win8+ imports has not been run on this exact package. The compiled modules (for example `_ssl`, `_sqlite3`, `greenlet`, SQLAlchemy's cython extensions) have not been confirmed to import cleanly on Windows 7.
- **Future Valve updates** may change the SDK again. When that happens this package may need a rebuild against the new SDK.

Planned: a CI workflow that rebuilds from upstream source, runs a PE import scan that fails on any Win8+ import, and publishes checksums with each release.

## Checking your own install

A scan with [Dependencies](https://github.com/lucasg/Dependencies) lists the DLLs a binary imports. Run `Dependencies.exe -imports` on each `.dll`, `.pyd` and `.exe` under `source-python`, and look for functions that Windows 7 does not export.

## Credits

- The [Source.Python Development Team](https://github.com/Source-Python-Dev-Team/Source.Python) for Source.Python.
- srpg for the fixed CS:S build and the upstream pull requests.
- adang1345 for [PythonVista](https://github.com/adang1345/PythonVista) and the path API shim.

Each component keeps its own licence. See the upstream projects for terms.
