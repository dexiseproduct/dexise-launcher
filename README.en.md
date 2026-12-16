# Dexise Launcher

[Русский](README.md) · **English**

A Minecraft launcher for Windows with the **Dexise Visuals** client. It installs
the game and Fabric, creates separate builds, adds visuals, mods, resource packs
and shaders, and keeps your dexisevisuals.ru account, subscription and Simki in
one place.

**[Download the latest version](https://github.com/dexiseproduct/dexise-launcher/releases/latest)** ·
[Website](https://dexisevisuals.ru) ·
[All releases](https://github.com/dexiseproduct/dexise-launcher/releases)

## What it does

- **Starts the game in one click.** Minecraft and Fabric are installed for you;
  there is no manual client setup.
- **Separate builds.** Every build has its own worlds, mods, resource packs,
  shaders and settings. Experiments in one build never break another.
- **Dexise Visuals client.** Rich visuals and optimisation without manual tuning.
  The client updates itself.
- **Modrinth catalog.** Search and install mods, resource packs and shaders with
  SHA-512 verification. Anything you do not need can be switched off without
  deleting the file.
- **dexisevisuals.ru account.** Subscription, Simki balance, cosmetics and rewards
  in one place, with no second sign-in.
- **Fast repeat launches.** The launcher does not rebuild its library list or
  wait for an update check every time you press Play.
- **Servers ready to go.** The launcher adds partner servers to every build's
  multiplayer list by itself: they stay on top and never disappear.
- **Clear settings.** Memory, Java, server auto-connect, interface language
  (Russian, English, Ukrainian) and an optimisation mode.
- **Updates without surprises.** A new launcher version shows what changed. A
  game that is already running is never closed: the installer waits for you to
  leave.

## Installation

1. Open the [latest release](https://github.com/dexiseproduct/dexise-launcher/releases/latest).
2. Download `DexiseLauncher_<version>_x64-setup.exe`.
3. Run the installer and follow the prompts.

Builds, worlds, settings and your account are kept when updating over an older
version. The MSI is only for corporate deployment tools; regular players need
the `setup.exe`.

## Windows warns during installation

SmartScreen may show “Windows protected your PC” or “Unrecognized app”. This is
a **reputation warning about the installer**, not a virus report: the file is
not signed with a paid code-signing certificate yet, and new builds have not
built up reputation with Microsoft.

What to click:

1. In the warning window, click **More info**.
2. Click **Run anyway**.
3. If the file was blocked after downloading: right-click it → **Properties** →
   **Unblock** at the bottom → **OK**.

Do not disable SmartScreen or Microsoft Defender entirely — that lowers your
system security. Download the installer only from
`github.com/dexiseproduct/dexise-launcher/releases`; other sites are not an official
source.

On the development side the warning is removed by code signing: a Windows
code-signing certificate (EV or OV) plus Microsoft reputation. Until a
certificate is in place, the warning is expected Windows behaviour for a new
installer.

## System requirements

- Windows 10 or Windows 11, 64-bit.
- 4 GB of RAM for Minecraft (8 GB or more recommended).
- Free disk space: about 1 GB for the game and libraries, plus room for builds,
  worlds and resource packs.
- Internet access for the first install and for downloading mods.

## Updates

- The launcher checks for new versions itself and shows what changed.
- The Dexise Visuals client updates in the background; the fresh file is swapped
  in after you leave the game.
- Old releases are removed: the repository always keeps only the three latest
  versions, so the releases page stays clean and players are not confused.

## Where things live

- `dexiseproduct/dexise-launcher` — this repository: installers and the update feed.
- Launcher sources live in a private repository.
- The Dexise Visuals client and its updates live in a separate private feed.

Dexise Launcher is not affiliated with Mojang or Microsoft. Minecraft is a
trademark of Mojang Studios.

---

© 2026 Dexise Product · [dexisevisuals.ru](https://dexisevisuals.ru)
