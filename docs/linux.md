# Building on Linux

`uv run build.py` makes the PS Vita VPK on Linux. The Python side of the build runs natively; the Windows programs
the build starts (Sony's compilers, Unity's `il2cpp.exe`, the C# tools it compiles) run through Mono and Wine.
It is not a fully native build, and cannot be: Sony's PS Vita SDK host tools exist only as Windows executables.

## What you need

Debian or Ubuntu package names; other distributions have equivalents.

| Needed | Package | For |
| --- | --- | --- |
| [uv](https://docs.astral.sh/uv/) | (its installer) | runs build.py and the tools |
| Wine, 64-bit | `wine` or `wine64` | Sony's compilers and `il2cpp.exe` |
| Mono and its C# compiler | `mono-runtime mono-mcs` | the C# tools the build compiles and runs |
| 7-Zip with an NSIS reader | `7zip` (`7zz`) or `p7zip-full` (`7z`) | reads Unity's installers |

Plus Crow Country, about 13 GB of free disk space for the build and several more for the downloads, and a console on
HENkaku or Ensō with VitaShell. The build reads the game's Windows files (`Crow Country.exe` and its data folder). Linux
Steam's library folders are searched for them (`~/.local/share/Steam`, `~/.steam/steam`, the Flatpak's); if they are
somewhere else, for example copied from a Windows install, pass `--game <folder with Crow Country.exe>` to setup.

```
uv run tools/setup.py --vita     # downloads and installs the build's tools, makes the Wine prefix
uv run build.py                  # setup (if needed), then rip, project, build, package
uv run tools/setup.py doctor --target vita    # what is installed and what is missing
```

Everything is installed under `~/.local/share/vita-port-kit` (`$XDG_DATA_HOME/vita-port-kit`, or `VITA_PORT_KIT_HOME`):
AssetRipper and the .NET 8 SDK (native Linux builds, pinned by hash), the files taken from Unity 2018.2.19f1's
installers, the PS Vita SDK, and the Wine prefix (`wineprefix`). Variables setup would set in the Windows registry
(`SCE_PSP2_SDK_DIR`, ...) are kept in `user-env.json` there; `build.py` and the tools read it, and no shell file is
touched.

A space in the folder name (`~/Games/My Project/...`) is handled: the one place the build writes a path into free
text for Sony's linker is quoted. Several of the Windows tools were written for short paths without spaces, though, so if
a later stage fails on a path, moving the two folders somewhere without spaces is the first thing to try.

## What is Windows-only

- `build.py --windows`, `--il2cpp` and `--unity`, and `setup.py --unity` / `--windows`: the Unity editor and its PS Vita
  module are Windows programs, and the Windows players' shaders are compiled with Direct3D's compiler. They stop with
  a message. Ports whose `port.toml` has `[setup] vita = "editor"` are Windows-only for the same reason.
- `cpuprofile.py`, `vitalike.py`, `allocreport.py`, and the other measuring tools for the Windows player.
- Authenticode checks of the Unity installers: off Windows the pinned SHA-256 of each download is what vouches for it.

## How the Windows programs run

`vitakit.winexec` makes every `subprocess` call that starts an `.exe` go through a runner: a .NET Framework program
(by its PE header) under `mono`, a native Windows program under `wine`, and `il2cpp.exe`, which starts the Sony
compilers itself, under `wine` so that they all share one prefix. Arguments that are absolute paths become `Z:\...`
paths for Wine, and so do the SDK path variables. Settings, all optional: `VITAKIT_WINE`, `VITAKIT_MONO`,
`VITAKIT_WINE_EXES`, `VITAKIT_MONO_EXES`, `VITAKIT_WINEPREFIX`, `VITAKIT_CSC` (another C# compiler than `mcs`).

## What has and has not been run

Run on Linux (Ubuntu 24.04, x86-64): the whole test suite of the kit (674 tests); `build.py --dry-run`, `setup.py
doctor` and `setup.py --vita --dry-run` against this repository; the AssetRipper step of setup for real (download,
hash check, extraction, running the binary); a C# tool of the build compiled with `mcs` and started through the Mono
route; the argument and environment conversion for Wine, in unit tests. No Wine process was started: Wine 9.0 from
Ubuntu's packages crashed on start in the container this was developed in, so the Wine route is untested end to end.

**Not run, because the inputs could not be fetched where this port was made: a full build.** In particular:

- Unity's files are extracted from the 2018.2.19f1 installers with 7-Zip. Windows names the installer's members with
  `\`; setup reads the file list first and adapts the filters to whichever separator 7-Zip for Linux reports, but this
  was tested with a made-up list only.
- The Windows file system ignores case and Linux's does not. The Unity files and the PS Vita SDK keep the names they
  have in their archives, and the build looks them up by the spelling it was written with. If a file is reported
  missing that is in the folder, a different capitalisation is the first thing to check.
- `il2cpp.exe` under Wine needs a .NET Framework 4 runtime in the prefix (Wine's Mono, which `wineboot` offers to
  download, or `winetricks dotnet48`). Without a network, install `wine-mono` first. If Wine cannot run it, the
  alternative is to run `il2cpp.exe` under Mono (`VITAKIT_MONO_EXES=il2cpp.exe`), which needs the kernel to start
  Windows programs through Wine for the compilers it launches (binfmt_misc, the `wine-binfmt` package).
- `psp2snc.exe` and the other Sony tools under Wine, and the C# tools that need Mono.Cecil (a NuGet package) built
  with `mcs` rather than Microsoft's compiler.

If a stage fails, the log under `work/` has the command line that was run; running it by hand shows whether the runner,
a path or a missing file is at fault, and an issue with that line is the most useful report.
