# Dreams Menu for Horizon (unofficial port)

A living 3D main menu with you in it, for [Horizon](https://playhorizon.dev). This is an unofficial port of
[Dreams Menu](https://modrinth.com/mod/dreams-menu) by **MrDmCreeepeR**, made by **kwent** with the author's
permission. MrDmCreeepeR did not make this port and does not support it.

The port is free and always will be.

## Download

Get `dreamsmenu-1.3.7-update2-66610a2.hmod` from [Releases](https://github.com/kwent1/dreams-menu-horizon/releases).

It is for Horizon with Minecraft 26.4.1, Nightly of December 30, 2026 (`66610a2`). It is a native mod, so it only fits
that Nightly, and the launcher builds it on your computer. The last part of the file's name is the Nightly's commit.

1. Close the game and put the file in the `horizon-native-mods` folder of your instance.
2. Add the line `mod.dreamsmenu:true` to `horizon-mods.txt`, beside `options.txt`.
3. Press **Build** on the launcher's Mods page and start the game.

Native mods run with the same access to your computer as the game. Only install them from people you trust.

## Where the source is

The whole source is inside the `.hmod`, which is a zip: open it and look in `src/`. This page holds no separate copy of
it. The source is there to be read and to be built by the launcher. It is not open source: see the license below.

## Permission

MrDmCreeepeR's written permission stands on [the mod's page](https://modrinth.com/mod/dreams-menu), in the FAQ, under
"Can I use the code, models, animations or textures?":

> I allow kwent to publish an unofficial native port of Dreams Menu, including its art, models and animations, in
> Horizon's mod registry and on the port's own GitHub page. The source is readable inside the mod file, and Horizon's
> reviewers may read it. The port is free, credits me and links back to this page. The port stays All Rights Reserved,
> and Dreams Menu itself stays mine. The music belongs to its authors and stays under the licenses listed in
> `CREDITS.md`. Please report bugs in the port to kwent, not to me.

That permission is for this port only.

## License and credits

All Rights Reserved, under the original Dreams Menu License: see [LICENSE](LICENSE). Dreams Menu belongs to MrDmCreeepeR.

The music and the sounds belong to their authors and stay under the licenses in [CREDITS.md](CREDITS.md). Two tracks are
CC BY 3.0:

- "A Warm Fireplace" by MouthlessGames, CC BY 3.0, https://opengameart.org/content/snowy-cozyness-calm-pianoguitar
- "Cicha noc - instrumental" by Studio Accantus / Stowarzyszenie Wikimedia Polska, CC BY 3.0,
  https://commons.wikimedia.org/wiki/File:Cicha_noc_-_instrumental.wav

Every track was levelled to the same loudness and re-encoded. None was cut or remixed.

Block models and textures come from your own Minecraft and resource packs. Minecraft belongs to Mojang and Microsoft.
This is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft.

## What it does on your computer and online

- It talks only to Minecraft's own services, and only for skins: it looks up a player's skin when you type their name,
  and it changes your account's skin when you ask for that and confirm it. It collects nothing.
- To let you pick a skin or a wallpaper it opens your system's file window (through PowerShell on Windows, osascript on
  macOS, zenity or kdialog on Linux).
- It keeps its settings, skins and wallpapers in the game's `config` folder.

**Sensitive to flashing lights?** Some cutscenes have short bright flashes and inverted colors. You can turn off the ones
for joining and leaving a world, and the kick and ban scenes can be skipped.

## Build proof

`dreamsmenu-1.3.7-update2-66610a2.hmod`, SHA-256 `5e2070327deec80e7fe25004a8c145f7cb9d35a7abda8bc4f1bedf6b9847fdde`

- `cargo horizon-mod check`: passed, format
  `native-1/66610a21ef0f07dd79a9c333f58d96a10c3b4186/4b21053b491513f3991272cca1898e39889de06c`.
- Built with Horizon's launcher against exactly that Nightly on Linux x86-64: "Your mods are built". The game started
  with it, alone and beside five other mods, and the menu and the cutscene for joining a world were checked.
- `cargo test`: 130 passed.

## Problems

Found a bug in the port? [Open an issue here](https://github.com/kwent1/dreams-menu-horizon/issues). Please don't
report it to MrDmCreeepeR.

## The original

[Modrinth](https://modrinth.com/mod/dreams-menu) ·
[CurseForge](https://www.curseforge.com/minecraft/mc-mods/dreams-menu) ·
[Support the author on Patreon](https://www.patreon.com/cw/MrDmCreeepeR)
