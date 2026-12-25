<h1 align="center">Nothyia</h1>

<h3 align="center">An unofficial build of Rhythia with bug fixes and extra features.</h3>

<p align="center">
  <a href="https://github.com/noceep/Nothyia/releases"><img src="https://img.shields.io/github/v/release/noceep/Nothyia?include_prereleases&label=release" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue" alt="AGPL-3.0"></a>
  <a href="https://godotengine.org/download"><img src="https://img.shields.io/badge/Godot-4.7-%23478CBF?logo=godot-engine&logoColor=white" alt="Godot 4.7"></a>
</p>

---

> [!CAUTION]
> **Nothyia is an unofficial fork of [Rhythia/Client](https://github.com/Rhythia/Client).** It is not made, supported or endorsed by the Rhythia team, and it is not affiliated with CAPO Games, Steam Rhythia or rhythia.com.
> **Please don't ask the Rhythia team for help with this build.** Report problems here instead.

---

## Table of Contents

- [About](#about)
- [What's different](#whats-different)
- [Download and install](#download-and-install)
- [Your data](#your-data)
- [Getting maps](#getting-maps)
- [Reporting bugs](#reporting-bugs)
- [Building from source](#building-from-source)
- [Contributing](#contributing)
- [Staying in sync with upstream](#staying-in-sync-with-upstream)
- [License and credits](#license-and-credits)

---

## About

**Rhythia** (formerly *Sound Space Plus*) is a free and open-source rhythm game where you move your mouse across a 3×3 grid, built with **Godot 4.7** and **C#**.

**Nothyia** is a personal build of that game. It follows the Rhythia Rewrite client and adds fixes and changes that the main project hasn't taken (or hasn't taken yet). Everything that isn't listed in the [changelog](CHANGELOG.md) is exactly how upstream does it.

Versions are Rhythia's version plus a fork number: `0.2.0.1` is the first Nothyia build on top of Rhythia `0.2.0`.

---

## What's different

The full list is in [CHANGELOG.md](CHANGELOG.md). Right now:

- **Profile names are checked.** A name Windows can't store as a file (for example `800dpi?`) is refused with a message. Before, it was saved as your current profile and then broke settings on every launch.
- **Bad profile names can't break startup.** If `current_profile.txt` contains an invalid name, the game uses `default` instead.
- **The game can always close.** A failed settings or stats save used to leave the window stuck ("Not responding", music stopped, UI still visible) until you ended the task. Closing now works even if a save fails.

---

## Download and install

Builds are on the [Releases page](https://github.com/noceep/Nothyia/releases). Only Windows builds are provided for now. On Linux, [build from source](#building-from-source).

1. Download the `.zip` from the latest release.
2. Extract it to a folder of your choice.
3. Run `Rhythia.exe`.

> [!WARNING]
> You **must** have the [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe) installed to run the game on Windows.

---

## Your data

Nothyia uses the **same user folder as Rhythia**, so it shares your maps, replays, skins, profiles and settings with the original game.

| Platform | Path |
|---|---|
| **Windows** | `%appdata%\Rhythia` |
| **Linux** | `~/.local/share/Rhythia` |

> [!IMPORTANT]
> **Back this folder up before using Nothyia for the first time**, and again before trying a new build. Maps, replays and skins are plain files, but profiles, settings and stats can be changed by either game.

To keep Nothyia completely separate, set a different folder in **Settings → Other → Set User Folder Path**.

---

## Getting maps

Maps aren't included. Import them into the game by dropping them onto the window, or find them in the [Rhythia Discord](https://discord.gg/rhythia) (the community, not this fork).

---

## Reporting bugs

Open an [issue](https://github.com/noceep/Nothyia/issues) on this repository. Please include:

- your Nothyia version (shown on the main menu),
- what you did and what you expected,
- the end of the log file, which is at `%appdata%\Rhythia\logs\godot.log`.

If a bug also happens in the official Rhythia release, it is better reported to the [Rhythia team](https://github.com/Rhythia/Client/issues) as well.

---

## Building from source

| Tool | Version | Notes |
|---|---|---|
| [Godot Engine](https://godotengine.org/download) | **4.7.2** | The **.NET (C#)** build is required |
| [.NET SDK](https://dotnet.microsoft.com/download) | **10.0** | |
| [Git LFS](https://git-lfs.github.com/) | Latest | Needed for textures and audio |

```bash
git clone https://github.com/noceep/Nothyia.git
cd Nothyia

# Fetch large files (textures, audio, etc.)
git lfs install
git lfs pull

# Restore .NET tools
dotnet tool restore
```

Then open **Godot 4.7.2 (.NET)**, click **Import**, choose `project.godot`, press the **Build** (hammer) button, and run the project with **F5**. To make a Windows export, install the export templates (**Editor → Manage Export Templates**) and use **Project → Export → Windows Desktop**.

---

## Contributing

Bug reports, fixes and ideas are welcome.

- Make a branch for each change (`fix/...` or `feat/...`) and keep each pull request to one fix or feature.
- Format your code before committing:
  ```bash
  dotnet format Rhythia.csproj
  dotnet csharpier format .
  ```
- Test your change locally and describe how you tested it.
- Understand the code you submit. **If you used AI to help write it, say so in the pull request.**
- For large changes, open an issue first.

---

## Staying in sync with upstream

This fork tracks [Rhythia/Client](https://github.com/Rhythia/Client). Fixes that fit the main project are offered there as pull requests, so they don't have to live only in this fork.

```bash
git remote add upstream https://github.com/Rhythia/Client.git
git fetch upstream
git switch master
git merge upstream/master
```

Resolve any conflicts, build and test, then publish a new release.

---

## License and credits

Nothyia is licensed under the [GNU Affero General Public License v3.0](LICENSE), the same license as Rhythia. The full source for every release is in this repository.

All credit for the game goes to the [Rhythia contributors](https://github.com/Rhythia/Client/graphs/contributors) and the original Sound Space Plus community. This fork only adds the changes listed in the [changelog](CHANGELOG.md).