# Installation

## Download

Get the Q3Rally Launcher for your operating system and CPU from the [official downloads page](https://www.q3rally.com/downloads/) or [ModDB](https://www.moddb.com/games/q3rally/downloads). Windows and Linux builds are available for 32-bit and 64-bit x86. macOS builds are available for Intel and Apple Silicon.

Launcher v0.5.2 opens links in package descriptions and release notes in your default browser. It also uses the Q3Rally logo as its application icon. [Launcher v0.5.2 source](https://github.com/Q3Rally-Team/q3rally/tree/launcher-v0.5.2)

Extract the entire launcher ZIP, start the launcher, select the stable game version and choose **Install**. The launcher can also update, verify or repair the install. Q3Rally runs as a standalone game.

For a manual installation, get the full game package from [GitHub Releases](https://github.com/Q3Rally-Team/q3rally/releases) and extract it to its own directory.

## Starting the game

Use **Play** in the launcher. For a manual install, start the matching executable or app bundle.

| Platform | Executable |
|---|---|
| Windows (64-bit) | `q3rally.x86_64.exe` |
| Linux (64-bit) | `q3rally.x86_64` |
| macOS | the app bundle from the release |

On the first launch you'll see the **profile wizard**:

1. Enter your display name.
2. Optionally add gender, birth date, avatar and country. You can skip all of these.
3. Optionally opt in to the [Ladder](Ladder-for-Players). You can also skip this step.

## System requirements

Q3Rally runs on almost any hardware made in the last 20 years. You need:

* A supported Windows, Linux or macOS system. Choose a package that matches the operating system and CPU.
* A graphics card with **hardware OpenGL** support and up-to-date drivers
* Around 1 GB of free disk space

## Where your files are stored

The launcher keeps profiles, settings, screenshots, demos and ghosts in a separate `user-data/<version>/baseq3r/` directory for each game version. Its base data directory is `%LOCALAPPDATA%/Q3RallyLauncher` on Windows, `~/Library/Application Support/Q3RallyLauncher` on macOS and `${XDG_DATA_HOME:-~/.local/share}/q3rally-launcher` on Linux. See the [launcher guide](https://github.com/Q3Rally-Team/q3rally/blob/master/docs/launcher.md).

For manual installations, the game uses the following default locations.

| Platform | Location |
|---|---|
| Windows | `%APPDATA%\Q3Rally\baseq3r\` |
| Linux | `~/.q3rally/baseq3r/` |
| macOS | `~/Library/Application Support/Q3Rally/baseq3r/` |

Useful files and folders in there:

| Path | Contents |
|---|---|
| `q3config.cfg` | Your settings and key bindings |
| `ghosts/` | Your personal lap ghosts (see [Ghosts and Ghost Race](Ghosts-and-Ghost-Race)) |
| `ghosts/ladder/` | Ghosts downloaded from the ladder (🧪 Development build) |
| `demos/` | Recorded demos |
| `screenshots/` | Screenshots |

> 💡 If something gets messed up, close the game and rename `q3config.cfg`. Q3Rally then starts with default settings.

## Running from source

Building the game yourself? See [`engine/README.md`](https://github.com/Q3Rally-Team/q3rally/blob/master/engine/README.md) for build instructions. On Linux and macOS you can then start the game straight from the repository with:

```sh
./run.sh +set g_gametype 6 +map q3r_battlecanyon
```

`run.sh` builds the game if needed, links the compiled QVMs into `baseq3r/vm/` and launches it.

## Next steps

* Learn the keys: [Controls](Controls)
* Pick a mode: [Game Modes](Game-Modes)
* Something doesn't work? [Troubleshooting](Troubleshooting)
