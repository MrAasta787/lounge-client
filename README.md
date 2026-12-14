# Lounge Client

A free launcher and in-game client for Minecraft: Java Edition, made by an independent developer.
**Status: in development. There is no download yet.**

![Lounge Client launcher, home page (development build with sample data)](docs/screenshots/phase-1/60-en-home.png)

## What it does

- **Launcher** for Windows first, macOS and Linux later. German and English.
- **Profiles** with Fabric, each in its own game folder.
- **Mods, resource packs and shaders** from [Modrinth](https://modrinth.com). They are always
  downloaded from the original source and never redistributed.
- **Skins and capes** in a 3D view. Players upload their own skin and choose from the official
  capes their account already owns.
- **Lounge Mod**: an in-game HUD and menu as a Fabric mod (planned).

## Sign-in and privacy

- Players sign in with their own Microsoft account in the system browser, using the
  authorization code flow with PKCE. The launcher never sees the password.
- Tokens stay in the operating system's keychain. They are never written to logs and never sent
  to any server other than Microsoft's and Minecraft's.
- Game files come only from Mojang's servers. Only players who own Minecraft can play.
- No cheats and no input automation.

## Progress

| Phase | Content | Status |
| --- | --- | --- |
| 1 | Launcher design, all pages, design system | done |
| 2 | Microsoft sign-in | next |
| 3 | Game launch | planned |
| 4 | Profiles and Modrinth | planned |
| 5 and later | Performance presets, Lounge Mod, more versions, release | planned |

The source code is not public yet. Questions and feedback: please open an
[issue](https://github.com/MrAasta787/lounge-client/issues).

## Legal

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

Kein offizielles Minecraft-Produkt. Nicht von Mojang oder Microsoft genehmigt oder mit ihnen
verbunden.
