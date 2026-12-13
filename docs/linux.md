# Building on Linux

`uv run build.py` makes the PS Vita VPK on Linux. The Python side of the build runs natively; the Windows programs
the build starts (Sony's compilers, Unity's `il2cpp.exe`, the C# tools it compiles) run through Mono and Wine.
It is not a fully native build, and cannot be: Sony's PS Vita SDK host tools exist only as Windows executables.

## What you need

Debian or Ubuntu package names; other distributions have equivalents.

| Needed | Package | For |
| --- | --- | --- |
| [uv](https://docs.astral.sh/uv/) | (its installer) | runs build.py and the tools |
| Wine, 64-bit | `wine` (Arch: `wine` and `wine-mono`) | Sony's compilers and `il2cpp.exe` (the loader looks for `wine64` or `wine` on `PATH`; `VITAKIT_WINE` names another) |
| Mono and its C# compiler | `mono-runtime mono-mcs` (Arch: `mono`) | the C# tools the build compiles and runs |
| 7-Zip with an NSIS reader | `7zip` (`7zz`) or `p7zip-full` (`7z`); Arch: `7zip` | reads Unity's installers |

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

**A full build has been run on one Linux machine**: setup, rip, project, the type models, the IL2CPP compile and link
under Wine, and packaging. The VPK installed on a PS Vita and the game was playable. The distribution and the Wine and
Mono versions of that machine were not recorded, so treat other combinations as untested. Everything below was also
run on Linux (Ubuntu 24.04, x86-64) while the port was written: the kit's test suite, `build.py --dry-run`, `setup.py
doctor` and `setup.py --vita --dry-run` against this repository, the AssetRipper step of setup for real (download, hash
check, extraction, running the binary), a C# tool compiled with `mcs` and started through the Mono route, and the
type-model generator on .NET 8 against test assemblies that reproduce the resolver faults below.

Not run: the Windows build since these changes. They were written to leave it as it was (every Windows code path is
untouched, and Linux code sits beside it), and the kit's tests that need Windows are skipped here.

## Problems the first Linux build ran into

They are fixed; they are listed because the same kind of fault can show up in the next stage or the next port.

- **Mono.Cecil's assembly lookup** (type-model generator, .NET 8). Cecil keeps its GAC folders under `%WINDIR%`; without
  it, a reference missing from the managed folder ended in `ArgumentOutOfRangeException` where Windows goes on to the
  runtime's folder. The runtime's own assemblies are ReadyToRun images with an OS-tagged PE machine field that this
  Cecil cannot read either. The generator's resolver (`PortableResolver` in `typemodel/Program.cs`) handles both, and
  file names without regard to case.
- **A path inside il2cpp's free-text `--linker-flags`** (the object file given to Sony's linker). Unity's plugin pastes
  that text, as it is, into `psp2ld`'s command line. It is written in Windows form (`Z:\...`); with a space in it, it is
  quoted and not placed last, because il2cpp takes a quote that ends the value off it.
- **The file time check after a build**: Linux stamps files with a coarse clock, so a file written just after the build
  started can be dated a few milliseconds before it (`MTIME_SLACK`).
- **The shared build lock** relied on Windows rename and handle semantics; the POSIX version links a file in without
  replacing, checks the inode before deleting, and makes `lock.py run` wait for its command before releasing.

## If a stage fails

The log under `work/` has the command line that was run. Running it by hand shows whether the runner, a path or a
missing file is at fault. Things to try first:

- `uv run tools/setup.py doctor --target vita` for what is missing (Mono's compiler, Wine, the Wine prefix).
- A path without spaces, for the two repository folders.
- `il2cpp.exe` under Wine needs a .NET Framework 4 runtime in the prefix (Wine's Mono, or `winetricks dotnet48`). If
  Wine cannot run it, `VITAKIT_MONO_EXES=il2cpp.exe` runs it under Mono instead, which needs the kernel to start Windows
  programs through Wine for the compilers it launches (binfmt_misc, the `wine-binfmt` package).
- File names are case-sensitive here. If a file is reported missing that is in the folder, capitalisation is the first
  thing to check.
- A rebuild of the code module that you did not expect prints why (`The code module is built again: ...`, with the
  inputs that changed).

An issue with the failing command line and the end of the log is the most useful report.
