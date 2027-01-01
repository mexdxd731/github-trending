<div align="center">

<img src="assets/logo.png" width="160" alt="ValEngine">

# ValEngine

An aim and skins trainer for Windows, with the feel, weapons and look of VALORANT, on its own engine in C++ and Direct3D 11.

[![Version](https://img.shields.io/github/v/release/koalabrezo/ValEngine?label=version&color=ff4655)](https://github.com/koalabrezo/ValEngine/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/koalabrezo/ValEngine/total?label=downloads&color=ff4655)](https://github.com/koalabrezo/ValEngine/releases)
[![Check](https://github.com/koalabrezo/ValEngine/actions/workflows/check.yml/badge.svg)](https://github.com/koalabrezo/ValEngine/actions/workflows/check.yml)
[![License](https://img.shields.io/github/license/koalabrezo/ValEngine?color=lightgrey)](LICENSE)

**[Download](https://github.com/koalabrezo/ValEngine/releases/latest)**

<img src="assets/screenshot.jpg" width="900" alt="Jett holding the gold Forsaken Operator on Ascent, with an enemy ahead">

</div>

Models, sounds and stats are read from the game installed on your computer. The game itself is never changed or opened, and nothing of
it is distributed here.

ValEngine is a free project made by fans. It is not affiliated with Riot Games nor endorsed by it. VALORANT and everything read from it belong to
Riot Games.

## Play

You need 64-bit Windows 10 or 11 and VALORANT installed.

1. Download the `.zip` of the [latest release](https://github.com/koalabrezo/ValEngine/releases/latest) and extract it to a folder of its own.
2. Copy `.env.example` to `.env` and fill in the key of the installed game version. Put its type mappings in `local/valorant.usmap`. This project does not
   provide either, and some game updates change them.
3. Open `ValEngine.exe`.

The first time, the game reads the maps, the weapons and the sounds from your VALORANT before it opens, which takes a few
minutes: the screen shows what is being read and what went wrong, if anything. The agents, the voices and the banners keep being read
while you play, with a line in the chat until they are ready.

### Updates

When the game opens it asks GitHub whether there is a new version, and says so in the main menu and in the Esc menu. Nothing is downloaded or installed
until you press **Update**: then it is downloaded, checked and opened in the place of the old one. Your settings, drills, songs, chosen skins, key and
mappings stay as they are, and if the new version does not open, the previous one comes back.

What is read from VALORANT is not read all over again: each version knows which of those files it changed, and only these are read again, while
you play with the ones you had.

The application is not signed, so Windows may warn about it. To know that a file came from here, compare its SHA-256 with the one of the release, in
PowerShell:

```powershell
Get-FileHash ValEngine-*.zip
```

Releases are built by GitHub from the code of this repository. With the [GitHub CLI](https://cli.github.com), this checks it:

```powershell
gh attestation verify <file.zip> --repo koalabrezo/ValEngine
```

## In the game

B opens the buy menu, which changes the weapon and lets you keep walking, and Esc the menu with everything else: the match, the Collection, where the
skins are chosen, and the settings. The chat, on the left, says what is being read, how each round went and what went
wrong; Enter opens it, with everything said so far, and the mouse wheel scrolls it. With "Show Chat" or
"Show HUD" off no message comes up, but Enter still opens it. `data/chat.log` keeps all of it.

In the rhythm mode you shoot orbs that follow a music video. The menu creates a song from any MP4 and opens its editor; the songs
are saved in `beatmaps/`, and the ones put there by hand show up in the list ([file format](docs/BEATMAPS.md)).

A map has drills: rounds in one part of it, which the main menu lists by side, attack or defense, and by bomb site. F5 starts one again.

You make them yourself: choose "Walk the map" in the main menu, and in the Match page of the Esc menu open the editor. There you fly over the map, click where each bot may be, and say its weapon, where it
looks and where it comes out. Each round draws some of those places and ends when you clear them, die or run out of time. In a defense
drill the bots come to you instead: you draw the path of each one, and they keep coming, a few at once and always at the same pace,
until you leave.

Any of them can have the spike already planted: point at a bomb site and press G in the editor, and say in the menu how long until it
explodes. In an attack drill it is yours, and they come to defuse it; in a defense drill it is theirs, and only defusing it (hold 4) wins.

Some pieces of a map move or break, as in the game: on Ascent, the doors of A and B start open and F at their switch ("Use Object" in the
Controls page) closes and opens them, bullets turn them red and then destroy them, and the plates in mid and the glass of A break. Each round puts everything back.

You play as Jett in every mode but the rhythm one: smoke (C, hold to bend it), Updraft (Q), Tailwind (E, then E again to dash) and
Blade Storm (X, left button for one knife, right button for all of them), and holding the jump key glides. The keys are in the Controls
page. Smokes also hide you from the bots.

### Planned

- **Horde, as a drill.** Enemies that come from every side, without end, used to be a mode of its own. It was removed because it is not
  worth a whole mode: it is planned to come back as a drill, next to the others.

## Build

You need Git, Visual Studio with C++ and the .NET 10 SDK, besides the `.env` of "Play".

```powershell
git clone https://github.com/koalabrezo/ValEngine.git
cd ValEngine
powershell -ExecutionPolicy Bypass -File tools/dev.ps1 setup
powershell -ExecutionPolicy Bypass -File tools/dev.ps1 build
```

Then open `ValEngine.exe`, which the build leaves in the folder of the project. `dev.ps1 package` makes the same `.zip` of a release, in `build/package`.

## Structure

- `src/engine`: video, sound, collision and files
- `src/game`: player, weapons, bots, maps and modes
- `src/app`: window, menus and the main loop
- `tools/extractor`: reads the game files into `data/`
- `tests`: automatic tests

See [Architecture](docs/ARCHITECTURE.md) to change or add something, and [Testing](docs/TESTING.md) to check it. The game can stay
open meanwhile: what is played and what is worked on are separate copies.

Nothing read from the game goes into this repository: not the key, the mappings, or anything in `data/`. The only numbers of it here are
the table of the weapons that the tests use, `tests/weapon_stats.txt`. `tools/check_clean.ps1` looks for what must not be published, and GitHub
runs it on every change.

## Helping

Problems and ideas go in [Issues](https://github.com/koalabrezo/ValEngine/issues), and changes in a pull request. Never send a key, a mappings file or anything
extracted from the game, not even in an issue.

## License

[GNU GPL 3.0](LICENSE). What it uses from others is in [THIRD_PARTY.md](THIRD_PARTY.md).
