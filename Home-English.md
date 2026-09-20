**[Français](Home) · English**

<img width="1280" height="283" alt="banner" src="https://github.com/user-attachments/assets/69d25abc-ff38-420d-b956-e3bb426eb029" />


# RomStation Rebase

RomStation Rebase (RSRebase) is a Windows tool that copies games from a RomStation library to an SD card or a folder, arranged and named the way a handheld or a frontend expects them: ArkOS and dArkOS, RetroArch, Batocera, EmulationStation, ES-DE, Onion, Cocoon, stock Anbernic firmware.

> RomStation is never modified. RSRebase always works on copies.

---

## Why RSRebase?

RomStation stores its games in a structure of its own, with internal file names. Frontends and handhelds expect something else:

```
psx/Alundra.m3u
psx/.Alundra/…
snes/Secret of Mana.zip
snes/images/Secret of Mana-image.png
snes/gamelist.xml
```

One folder per system, readable names, games extracted when the emulator cannot read archives, covers and a metadata file where the target looks for them. RSRebase does that work for the checked games, according to the chosen target.

---

<div align="center">
  <img alt="Library" src="images/en/01-bibliotheque.png" />
</div>

## What RSRebase does

- Browse the RomStation library by console, title or letter, and check the games to copy
- Copy to the destination following a **preconfigured target architecture**: folder names, extraction, M3U playlists, covers and metadata
- Convert files during the copy with an **external tool** (GDI to CHD with chdman, for example)
- Save a **preset**: the checked games and every rebase setting in a `.rsrgp` file
- Keep a **detailed log** of every rebase

> RSRebase copies games, their covers and their metadata. It **does not transfer the saves** made in RomStation, and copies neither BIOS files nor emulators: see [Limitations](Limitations).

## About version 1.3.0

- It was co-written with an AI: [Claude Code](https://claude.com/claude-code), Anthropic's Claude Fable 5.1 model. Letalys defined the needs, made every call and validated the result
- Device testing was done on an **Anbernic RG353V running dArkOS**. The other target architectures follow each system's documentation

## Wiki pages

| Page | Content |
|---|---|
| [Requirements](Requirements) | Windows, RomStation installed and launched once, disk space, and what is needed depending on what you do |
| [Installing](Installing) | Download, first launch, updates |
| [Usage](Usage) | The library: filters, selection, game details, settings |
| [The rebase](The-rebase) | The rebase window, its options, the games table, the result on the card |
| [Target architectures](Target-architectures) | The eight default architectures, the editor, the rules per system |
| [External tools](External-tools) | Converting during the copy: chdman, DolphinTool, maxcso, or your own tool |
| [Presets](Presets) | `.rsrgp` files: saving, reopening, associating them with RSRebase |
| [Rebase log](Rebase-log) | The log file and its viewer window |
| [Limitations](Limitations) | What RSRebase does not do: game saves, BIOS files, deletion, archive formats |
| [Troubleshooting](Troubleshooting) | The most common situations and how to solve them |
| [Error codes](Error-codes) | What each `RSR-nnnn` code means, and what to do |

---
