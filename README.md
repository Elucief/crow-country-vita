# Crow Country Vita

[Crow Country](https://store.steampowered.com/app/1996010/) on a PS Vita. A pipeline takes the PC release (Unity 2022.3.49f1) and rebuilds it as a Unity 2018.2 project, since 2018.2 is the last Unity with a Vita build module, then builds that for the Vita. It builds on [vita-port-kit](https://github.com/xob0t/vita-port-kit) for the shared pipeline, setup and console tools, following [The Drifter's port](https://github.com/xob0t/the-drifter-vita).

There are no game files in this repository. You bring your own copy, and the pipeline only reads it.

> **This is a fork of [xob0t/crow-country-vita](https://github.com/xob0t/crow-country-vita) that adds Linux support.** It needs the matching fork of the shared kit, [vita-port-kit](https://github.com/YOUR-USERNAME/vita-port-kit), checked out in the folder next to this one. Everything else is the upstream project. See [docs/linux.md](docs/linux.md) for what changed and what is Linux-specific.

## Where it stands

The game is fully playable from start to finish, at 30 fps nearly everywhere.

- Loading a large area takes a while, up to about 20 seconds.
- The biggest fights can drop a little below 30 fps.

Other than that there are no known issues. [docs/status.md](docs/status.md) has the measurements.

## Building

The build runs on Windows 10 or 11 and on Linux. It needs two repositories in the same parent folder: this one and [vita-port-kit](https://github.com/YOUR-USERNAME/vita-port-kit), which `pyproject.toml` points to as `../vita-port-kit`. Use folder names without spaces.

### Requirements

| | Windows 10 or 11 | Linux (64-bit; tested on x86-64) |
| --- | --- | --- |
| [uv](https://docs.astral.sh/uv/) | install it | install it |
| Python | uv fetches 3.13 itself (3.12 or newer works) | the same |
| git | optional (zip downloads work) | to clone the two repositories |
| Wine | not needed | `wine` (64-bit): runs Sony's compilers and Unity's `il2cpp.exe`. On Arch also `wine-mono`, Wine's .NET runtime, which `il2cpp.exe` needs |
| Mono and its C# compiler | not needed (Windows has .NET Framework's) | Debian/Ubuntu: `mono-runtime` and `mono-mcs`. Arch: `mono` (runtime and compiler in one) |
| 7-Zip that reads NSIS installers | setup downloads it if missing | Debian/Ubuntu: `7zip` or `p7zip-full`. Arch: `7zip` |
| Crow Country | the Windows files, from Steam or GOG | the same (Linux Steam's library folders are searched) |
| Disk space | about 20 GB free (the first build alone needs 13 GB; rebuilds about 4 GB) | the same |
| Console | HENkaku or Ensō, with VitaShell | the same |
| Network, for setup | github.com, builds.dotnet.microsoft.com, download.unity3d.com, archive.org, api.nuget.org | the same |

Setup installs everything else itself, into a shared tools folder, and checks each download against a pinned hash (below). `uv run tools/setup.py doctor --target vita` shows which requirements are met and which are missing.

### What the build installs

`build.py` builds the PS Vita player with `vitakit.builder` without installing Unity or needing a Unity license (`uv run build.py --unity` builds with the Unity editor instead, on Windows only). The first time it runs, setup puts what the build needs into a shared tools folder (`%LOCALAPPDATA%\vita-port-kit` on Windows, `~/.local/share/vita-port-kit` on Linux; reused across ports; `VITA_PORT_KIT_HOME` moves it):

- **Files extracted from Unity 2018.2.19f1's installers** (the PS Vita player, IL2CPP tools and shaders, without installing the editor).
- **Sony's PS Vita SDK 3.570**, from archive.org, in the tools folder under `psp2-sdk` (0.6 GB, skipped if `SCE_PSP2_SDK_DIR` or an existing SDK is already on the machine). Setup sets the `SCE_PSP2_SDK_DIR` variable for your user (on Linux it keeps it in `user-env.json` in the tools folder). To use your own copy of the SDK instead, pass `--vita-sdk <archive or folder>`.
- **AssetRipper 2.0.0, the .NET 8 SDK, Mono.Cecil and USCSandbox**.
- **Python packages**, in `.venv` inside the extracted folder.

Every download is checked against a pinned hash. On Windows the Unity installers must also carry Unity's signature before anything is extracted from them; elsewhere the pinned hash is the check. `uv run tools/setup.py --vita --dry-run` lists what setup would install, and changes nothing. To remove it all later, delete the extracted folders and the tools folder.

### On Windows

1. Install [uv](https://docs.astral.sh/uv/): open PowerShell from the Start menu and run

   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

2. Get this repository and [vita-port-kit](https://github.com/YOUR-USERNAME/vita-port-kit) into one folder (clone both, or download both as zip files and extract them next to each other). Keep the folder path short if Windows long paths are off ([docs/build.md](docs/build.md#build)).

3. Open the `crow-country-vita` folder, right-click in it, choose **Open in Terminal** (on Windows 10: Shift + right-click, **Open PowerShell window here**), and run:

   ```powershell
   uv run build.py
   ```

   The VPK is `builds/crow-2018.2.19f1-vita.vpk`. Install it with VitaShell.

The changes in this fork were written to leave the Windows build as it was, but only the Linux build has been run since.

### On Linux

The build runs natively except for the programs that only exist for Windows: Sony's compilers and linker, and Unity's `il2cpp.exe`, run under Wine, and the C# tools the build compiles run under Mono. It is not a fully native build, and cannot be one. It has been built end to end on one Linux machine, and the VPK installed and played on a PS Vita; other setups are untested.

1. Install the tools.

   On Debian or Ubuntu:

   ```sh
   sudo apt install git wine mono-runtime mono-mcs 7zip
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

   (7-Zip needs an NSIS reader: `7zz` from `7zip`, or `7z` from `p7zip-full`.)

   On Arch Linux and its derivatives (Manjaro, EndeavourOS and others), everything is in the official repositories:

   ```sh
   sudo pacman -S --needed git uv wine wine-mono mono 7zip
   ```

   `mono` includes the C# compiler (`mcs`). `wine-mono` is Wine's replacement for the .NET Framework, which `il2cpp.exe` runs on. If `pacman` cannot find `wine-mono`, enable the `multilib` repository in `/etc/pacman.conf` (older Arch installs had it there), or install `winetricks` and run `winetricks dotnet48` in the build's Wine prefix (`WINEPREFIX=~/.local/share/vita-port-kit/wineprefix`).

2. Clone both repositories into one folder without spaces in its path, and build:

   ```sh
   mkdir -p ~/Games/cc && cd ~/Games/cc
   git clone https://github.com/YOUR-USERNAME/vita-port-kit.git
   git clone https://github.com/YOUR-USERNAME/crow-country-vita.git
   cd crow-country-vita
   uv run build.py
   ```

   Linux Steam's library folders are searched for the game. If it is somewhere else, run `uv run tools/setup.py --vita --game "<folder with Crow Country.exe>"` first.

   The VPK is `builds/crow-2018.2.19f1-vita.vpk`. Install it with VitaShell.

The first build takes a long time (reading the project alone took about 14 minutes on the machine it was built on), and later runs reuse what has not changed. `uv run tools/setup.py doctor --target vita` shows what is installed and what is missing. [docs/linux.md](docs/linux.md) has the settings, what only works on Windows (`--windows`, `--il2cpp`, `--unity` and the profiling tools), and what to try when a stage fails.

After the first run, `build.py` skips what is already installed. [docs/build.md](docs/build.md) has the details and what to do when something fails. [docs/vita.md](docs/vita.md) covers installing the VPK on the console.

## License

The pipeline is MIT-licensed ([LICENSE](LICENSE)). The USCSandbox patches it applies come from `vita-port-kit` under GPL-3.0, like the code they change ([THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)).
