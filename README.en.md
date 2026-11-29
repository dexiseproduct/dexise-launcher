# Some Launcher

**A Minecraft launcher for Windows with the Some Visuals client.** It installs the
game, keeps separate instances, connects visuals, mods, resource packs and shaders,
and stores your somevisuals.ru account, subscription and Simki.

[Русская версия](README.md)

**[Download the latest version](https://github.com/someproduct/somelauncher-releases/releases/latest)** ·
[Website](https://somevisuals.ru) ·
[All releases](https://github.com/someproduct/somelauncher-releases/releases)

> Windows 10/11, 64-bit. `.exe` installer (recommended) or `.msi`.

## What it is

Every instance runs its own Minecraft with its own version, mods, settings, worlds
and folder. The launcher downloads the game and Java for you, keeps everything up
to date and connects the Some Visuals client — no manual mod installs.

## Features

### Instances

- As many instances as you like: create, rename and delete them right in the launcher.
- Pick a Minecraft version and loader: **Fabric** for any instance, **Quilt** for
  clean ones.
- A **clean instance** comes with optimisation mods (Sodium, Lithium, FerriteCore
  and others). They live outside `mods`, so you cannot delete them by accident, and
  the game starts faster.

### Some Visuals

- The client downloads and updates itself, then connects to the game on launch.
- It is stored separately from the instance, so it cannot be removed or replaced by
  a mod from the catalog.
- If the client is not downloaded yet, the launcher warns you in the instance card
  instead of silently starting plain Minecraft.

### Catalog

- Modrinth search: mods, resource packs and shaders.
- Filters by Minecraft version and the selected instance's loader.
- One-click install with file verification and resume on connection loss.
- Every mod gets its own icon and a translated description.

### Resource packs and shaders

A pack is downloaded once into a shared cache and connected to any instance without
downloading it again. The instance card shows what is already cached.

### Accounts and subscription

- **No login** — a local nickname for singleplayer and offline servers.
- **Microsoft** — sign in with a code at `microsoft.com/link`; your password never
  reaches the launcher.
- **somevisuals.ru account** — for the subscription and Simki: balance and expiry
  are shown in the launcher, top-ups happen on the website.
- Seasonal battle pass "Cubic Path": quests and rewards in Simki and subscription days.

### Settings

- Memory for the game, built-in or custom Java.
- Russian, Ukrainian and English, four accent colours.
- Minimise on game launch, keep logs, quick access to folders.

## Getting started

1. Download `SomeLauncher_<version>_x64-setup.exe` from the
   [latest release](https://github.com/someproduct/somelauncher-releases/releases/latest).
2. Run the installer. If Windows shows SmartScreen, click **"More info" → "Run
   anyway"**: the build is not code-signed yet.
3. Open the launcher and enter a nickname or sign in with Microsoft.
4. Create an instance: name, Minecraft version, client and loader.
5. Click **Install**, wait for the download and start the game.

Mods, resource packs and shaders are installed from the **Catalog** tab.

## Requirements

- Windows 10 or 11, 64-bit.
- 4 GB of RAM minimum, 8 GB is comfortable for instances with visuals.
- About 2 GB of disk space for the game; instances with packs take more.
- Internet for installation, updates and the catalog.

## Updates

- A new version appears as a card in the corner of the window — the game stays open.
- Installation starts when you click the button. If you are in game, the installer
  runs right after you quit, and your world is left untouched.
- Some Visuals updates in the background: immediately or after you quit the game.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| The game started without visuals | The Some Visuals client is not downloaded yet: check the warning in the instance card and your connection. |
| Windows says "Unknown publisher" | The installer is not code-signed: "More info" → "Run anyway". |
| The game does not start | Check memory and Java mode in settings, then open `logs/latest.log` in the instance folder. |
| Worlds are gone | Worlds live in `%APPDATA%\SomeVisuals\instances\<instance>\saves`. Deleting an instance deletes its world too. |

## Not available yet

- Forge, NeoForge and OptiFine loaders.
- Cosmetics.
- macOS and Linux builds.

Some Launcher is not affiliated with Mojang or Microsoft. Minecraft is a trademark
of Mojang Studios.

---

© 2026 Some Product · [somevisuals.ru](https://somevisuals.ru)