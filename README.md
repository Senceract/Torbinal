# Torbinal

A real terminal for your jailbroken PS4. Free.

Developed by Po.

Designed and directed by Po. Built with AI assistance, tested on real hardware.

Torbinal puts a working terminal on the console itself — on the dashboard and inside your games. Type commands, work with files, manage packs, back up your saves, and run Lua scripts, all without leaving the couch.

## What it does

- **Dashboard terminal.** A full shell on the dashboard: `ls`, `cat`, `cd`, `pwd`, `help`, `edit`, `find`, and more.
- **In-game terminal.** Open it inside a running game by holding Options + Touchpad. The same hold closes it. The terminal draws over the game — menus and gameplay — while the game keeps running.
- **Files.** The full file toolset, including `zip`, `unzip`, and `tar` for archives.
- **Fetch.** Download a file from a web address straight onto the console with `fetch`.
- **Lua.** Run Lua scripts in the terminal, on the dashboard and in-game.
- **Plugins.** Manage your GoldHEN plugins — list, add, remove — with a backup taken before every change.

## Packs

Packs are small files that teach Torbinal new words. These ship with Torbinal:

- **bo3 pack 1.6** — the debut pack, free. It carries the recipe that lets Torbinal inject a BO3 mod menu, plus `switch` to pick your menu. Proven swapping menus mid-session, in Zombies, Campaign, and Multiplayer. Ships without menus — the pack delivers any .gscc menu you add to the shelf yourself.
- **saves 1.2.4** — back up and restore your game saves. A restore asks first: it tells you what will be overwritten, then you press Enter again to go ahead — anything else stops it, and a safety copy of your current save is made before anything is overwritten, so a restore can be undone. Restores work on the same account only — that is a PS4 rule, not a Torbinal limit.
- **senses 1.4** — five small commands that answer questions about the console itself: `temp` (how hot it is running), `uptime` (how long it has been on), `ip` (its address on your network), `game` (the game Torbinal is running inside), and `freq` (the processor speed). If the console cannot answer one, the command says so plainly instead of guessing.
- **fetch 1.5** — the `fetch` command above, as a pack.
- **lua 1.2** — the Lua runner above, as a pack.
- **snap 1.2** — take a screenshot from inside a game.

The pack format is open: anyone can build one.

## Updating

- **Torbinal itself** updates by installing a new package file, the same way you installed it.
- **Packs** update in place: type `update` and Torbinal checks your installed packs against the newest verified versions and swaps in newer ones safely.

## What it runs on

- A PS4 on firmware **14.02 or below**, jailbroken with **GoldHEN**.
- There is no jailbreak for firmware 14.04. Do not update to it.
- Install through the dashboard **Package Installer** from a USB stick.

## Install

1. Download `IV0000-TORB00001_00-TORBINAL00000000.pkg` below.
2. Check its SHA-256 against the one published on this release page before you install it. If the hash does not match, do not install it.
3. Put it on a USB stick, plug it into the PS4, and install it from the dashboard Package Installer.
4. Open Torbinal from the home screen and type `help`.

```
File:    IV0000-TORB00001_00-TORBINAL00000000.pkg
Size:    6,619,136 bytes
SHA-256: 04c9f972c97131ec557f8b9cb5acfa0b4dabc62be3ac9e4d1d5592bd51086b26
```

## The bo3 pack (free debut pack)

The bo3 pack ships free with Torbinal. Download it alongside Torbinal, unzip it onto a USB stick — the `bo3` folder and the `verified.txt` file sit at the stick's root — then open Torbinal's Install Packs menu and pick it from the Autoscan list.

```
File:    bo3-pack-1.6.zip
SHA-256: 78727dd5fac5349e06ebf520aeda9aa2af8a62f0fae9d1819c8603d93bcdb117
```

## The system packs (all free)

The other five packs install the same way: download the zip, unzip it onto a USB stick — the pack folder and the `verified.txt` file sit at the stick's root — then open Torbinal's Install Packs menu and pick it from the Autoscan list.

```
saves-pack-1.2.4.zip   feeb491fe83c28bdfa00a2c4d7b2e9d22a3de3b6567b3dd346936a1d5b5297d2
senses-pack-1.4.zip    249df9f9943f44a73a9f931b730f022e44768f3fd8d32b3da48f70da67066257
fetch-pack-1.5.zip     eef161d22d949da80bbca9ea4bf7e30f6657d14a512d6bb21550f8d9087f9056
lua-pack-1.2.zip       50794dc8dd4a38ed4f0db6c289104c14e2db6cd110c5b4c61ec57fb2822ccf5c
snap-pack-1.2.zip      ebf7ebcfc2caac1dd8a69bc12c97e6acad40dfc3a8bd028398a3eb719fe7a2bb
```

## A note on plugins

Use a plugin only on its own game. A plugin built for one game can crash another game at launch — nothing permanent, removing the plugin's line fixes it, and Torbinal keeps backups you can revert to.

## What's next

Lifeguard, a rescue tool for frozen games, is not in this release. It is being built as a pack and will come as a free update.

## Found a bug?

Report it in **The Jade Palace** on Discord: https://discord.gg/sd4RdBEyU6

Bug reports are how fixes get into updates. If something breaks, post it in the server's #report-a-bug channel and tell us what game you were in and what you were doing when it happened. Every report goes on the fix list for the next update.

## Support and tips

- Questions and bug reports: **The Jade Palace** on Discord — https://discord.gg/sd4RdBEyU6
- If Torbinal saves you time, tips go to **ko-fi.com/po_panda**.

Torbinal is free, and it stays free. Packs for games that need something special may come later; the terminal itself never costs anything.
