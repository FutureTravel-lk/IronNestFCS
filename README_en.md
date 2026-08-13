<p align="center">English | <a href="./README.md">中文</a></p>

# Iron Nest Heavy Turret Simulator: Fire Control System Enhanced

> Features integrated from:
>
> 1. [svr2kos2/IronNestFCS](https://github.com/svr2kos2/IronNestFCS) (v1.0.7: Core functionality, supports the full release version of the game)
> 2. [gxpppp/IronNestFCS](https://github.com/gxpppp/IronNestFCS) (v1.0.8: Feature enhancements, Demo version only)

---

## 📦 Latest Release

- v1.0.1: Initial release, supports the full version of the game (updated 2026-08-10), includes all the features below.
- **Download & Changelog**: [GitHub Release v1.0.1](https://github.com/FutureTravel-lk/IronNestFCS/releases/tag/v1.0.1) (see the Release page for detailed changes)

---

## Features

- `Tactical Radar`: Automatically scans the battlefield every 3 seconds, using entity Icon/Role bitmasks to precisely identify enemy factions (based on [Iron Nest DB](https://ironnestdb.com/enemies) data), automatically excluding non-hostile targets such as civilians, police, allies, and reference points.
- `Sustained Sweep Mode`: `Numpad 0` toggles sustained sweep — when enabled, newly appearing hostile targets are automatically queued for strikes, and targets already in the queue are not added again. The panel displays `[Sweep ON]` status.
- `Dual Marking Mode`: `Numpad 5` toggles auto/manual marking — in auto mode the radar automatically places `T1-T4` markers on the map, while manual mode preserves player-dragged markers. The radar title in the top-right corner displays `[Auto]` / `[Manual]`.
- `Priority Strikes`: Auto-sweep sorts targets by priority — Artillery & FDC Commander (P4) → Armored Targets (P3) → Other Hostiles (P2). P3+ targets are automatically moved to the front of the queue.
- `Smart Reload Skip`: Before firing, checks the barrel state — if the ammo type matches and the charge is sufficient, it skips reloading/charging and directly adjusts the elevation to fire.
- `Barrel Force Reset`: `Numpad 7/8/9` resets the left barrel / right barrel / both barrels respectively — stops the current coroutine, releases all locks, and automatically places aborted tasks back at the front of the queue for retry.
- `One-Click Strike`: Click the target buttons (T1\~T4) on the right side of the map or press `Numpad 1-4` to automatically enqueue a full strike task for that target.
- `Dual-Barrel Task Scheduling`: Once tasks enter the queue, the scheduler assigns them to idle barrels; after a barrel fires one round it automatically pulls the next task, with both barrels working in parallel.
- `Automatic Ballistics Calculation`: Reads the target's bearing and distance, automatically sets the charge and ammo type, and calculates the required elevation.
- `Multiple Ammo Types`: AP / HCHE / HE / STAR / SMK, selectable via the buttons next to the console; when the magazine runs out of ammo, it automatically purchases more at the procurement station.
- `Auto Fire (optional)`: Toggle whether to automatically complete the final firing action via the `Auto Fire` switch on the panel.
- `Max Charge (optional)`: The `Max Charge` switch can force charge #6, for scenarios pursuing maximum range.
- `Status Panel`: An IMGUI window that displays both barrels' current tasks, target parameters, estimated elevation/charge, queue wait count, and sweep switch status.
- `Hot Reload Development`: The fire control logic is separated into an unloadable assembly; during development, press `F9` after editing the code to reload it without restarting the game.
- `Custom Record Player (bundled standalone Mod)`: Scans audio files (.mp3/.wav/.flac) under UserData/CustomRecords/, replacing the in-game RecordDisk with their embedded cover art and audio.

---

## Keyboard Shortcuts

| Key (Numpad) | Laptop Alternative | Function                                               |
| :----------: | :----------------: | ------------------------------------------------------ |
|     `F9`     |         —          | Hot reload fire control logic (development)            |
|  `Numpad 0`  |     `Ctrl + 0`     | Toggle sweep (panel `[Sweep ON]`, forces auto marking) |
| `Numpad 1-4` |    `Ctrl + 1-4`    | Fire at T1-T4                                          |
|  `Numpad 5`  |     `Ctrl + 5`     | Toggle auto/manual marking                             |
|  `Numpad 7`  |     `Ctrl + 7`     | Reset left barrel                                      |
|  `Numpad 8`  |     `Ctrl + 8`     | Reset right barrel                                     |
|  `Numpad 9`  |     `Ctrl + 9`     | Reset both barrels                                     |
|  `Numpad +`  |         —          | Open all steam valves fully (maximum)                  |
|  `Numpad -`  |         —          | Close all steam valves (shut off)                      |

---

## Architecture

The project is split into four assemblies, centered on a **host / logic separation** design for **hot reload**:

|           Project           |          Role          | Description                                                                                                                                                                 |
| :-------------------------: | :--------------------: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|        `IronNestFCS`        |      **Host Mod**      | Loaded once, never reloaded. Responsible for first-time Logic loading, listening for F9 hot reload, and forwarding lifecycle callbacks.                                     |
| `IronNestFCS.Abstractions`  |      **Contract**      | Contains only the `IFcsModule` interface. Loaded only once; the only type that can safely cross `AssemblyLoadContext` boundaries.                                           |
|     `IronNestFCS.Logic`     | **Fire Control Logic** | All frequently-changed fire control code: ballistics calculation, task scheduling, turret/barrel control, UI. Packaged into a collectible ALC, unloaded and reloaded on F9. |
| `IronNestFCS.CustomRecords` |   **Standalone Mod**   | Scene decoration unrelated to fire control; scans audio files under `UserData/CustomRecords/` and clones a RecordDisk for each file, replacing the track and cover art.     |

> Key point of hot reload: The Logic assembly is loaded from in-memory bytes (so the disk dll is not locked), into an `isCollectible` `AssemblyLoadContext`; on reload, it first calls `Shutdown` (undoing Harmony patches, stopping coroutines, clearing IL2CPP references), then unloads the old ALC, and finally reloads the new version from disk. See the comments in [LogicReloader.cs](IronNestFCS/LogicReloader.cs) and [FSC.cs](IronNestFCS.Logic/FSC.cs).

---

## Installation & Development

### Prerequisites

- .NET 6.0 SDK [official download](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
- MelonLoader [GitHub download](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.3)
- Install MelonLoader for the game (Windows)
  > 1. Double-click MelonLoader-Installer.exe to open it
  > 2. Select the detected game to install
  > 3. After success, launch the game once so MelonLoader downloads the related resources
  >
  > The game will show the MelonLoader console on startup; to hide it, set `hide_console = true` in `./UserData/Loader.cfg` in the game root directory
  >
  > Note: You'll need to handle your network environment yourself

### Installation

1. Download the latest version from [GitHub Releases](https://github.com/IronNestFCS/IronNestFCS-enhanced/releases/tag/v1.0.1)
2. Extract the archive and copy the following **directories** to the game root directory

> `/Mods`
>
> `/UserLibs`
>
> `/UserData`

### Development

#### Configure the Game Path

1. Each `.csproj` locates the `MelonLoader` assemblies in the game directory via the `GameDir` property. Change the `GameDir` in [Directory.Build.props](Directory.Build.props) to your local game installation path:

```xml
<GameDir>\SteamLibrary\steamapps\common\Iron Nest Heavy Turret Simulator</GameDir>
```

2. Build the project with the command below

```bash
dotnet build IronNestFCS.sln -c Release
```

Building the project automatically copies the `*.dll` files to the relevant directories under the game root directory — no need to manually copy the build artifacts.

Build artifacts

|           Project           |          Role          | In-game path                                  |
| :-------------------------: | :--------------------: | --------------------------------------------- |
|        `IronNestFCS`        |      **Host Mod**      | `/Mods/IronNestFCS.dll`                       |
| `IronNestFCS.Abstractions`  |      **Contract**      | `/UserLibs/IronNestFCS.Abstractions.dll`      |
|     `IronNestFCS.Logic`     | **Fire Control Logic** | `/UserData/IronNestFCS/IronNestFCS.Logic.dll` |
| `IronNestFCS.CustomRecords` |   **Standalone Mod**   | `/Mods/IronNestFCS.CustomRecords.dll`         |

Third-party dependencies

|                     Dependency                      |            Purpose            | Notes                                    |
| :-------------------------------------------------: | :---------------------------: | ---------------------------------------- |
|      [CSCore](https://github.com/filoe/cscore)      | Audio decoding (mp3/wav/flac) | CustomRecords only, pure managed library |
| [TagLibSharp](https://github.com/mono/taglib-sharp) |    Audio tag/cover reading    | CustomRecords only, pure managed library |

---

## License

MIT License

---

## Disclaimer

This Mod is an unofficial third-party mod, unrelated to the game developer. It is intended for learning, research, and non-commercial use only. The author assumes no responsibility or liability for any damages; use at your own risk.
