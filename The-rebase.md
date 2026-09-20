**[Français](Le-rebase) · English**

# The rebase

The rebase copies the checked games to the destination, following the chosen target architecture. **Rebase to…**, in the main window, opens the window below.

<div align="center">
  <img alt="Rebase window" src="images/en/02-rebase.png" />
</div>

On opening, RSRebase analyzes the files of the checked games (size, archive content). The table at the bottom fills up: it tells what will be written for each game, before anything is copied.

---

## Destination and architecture

**Destination**: the SD card, the USB drive or the folder that will receive the games. **Browse…** opens the folder picker.

**Preconfigured target architecture**: the target to serve, for example *ArkOS / dArkOS* for an Anbernic handheld running ArkOS. The architecture sets the folder names and the rules of each system. See [Target architectures](Target-architectures).

---

## Files

| Setting | Role |
|---|---|
| **Archives** | *Extract as the architecture requires (recommended)*: only the systems whose emulator cannot read archives are extracted. *Never extract*: everything is copied as is. *Extract everything (except romsets)*: every archive is extracted, except arcade romsets |
| **Extracted files** | *Automatic*: a single extracted file takes the name of the game, several files go to a folder named after the game. *One folder per game*: always a folder |
| **Convert files with external tools** | Enables the conversions of the Conversion column. See [External tools](External-tools) |

The **Manage architectures…** and **Manage external tools…** links open the two matching windows.

---

## Metadata

| Setting | Role |
|---|---|
| **Copy covers** | Copies the cover of each game to the folder set by the architecture, resized when the target requires it |
| **Generate…** | Writes the metadata file of the target. The label carries its name: `gamelist.xml`, `miyoogamelist.xml`… Title, description, year, developer, publisher, genres, players |
| **Back up the existing file** | Keeps a dated copy of the existing file before completing it, for example `gamelist.xml.20260920` |
| **Metadata language** | French or English. A description missing in French is taken in English |

An existing metadata file is **merged**: the games already listed, favorites, play counts and entries from another tool are kept.

---

## Copy

| Setting | Role |
|---|---|
| **If file exists** | *Ignore*: the file already there is left alone. *Overwrite*: it is replaced |
| **Concurrent copies** | Number of games copied at the same time. On an SD card, 2 to 4 is enough |
| **Retry attempts** | Number of new tries after a failure |
| **Retry delay** | Wait, in seconds, between two tries |

---

## The games table

| Column | Content |
|---|---|
| **Title**, **System**, **Files** | The game, its system, the number of files it has in RomStation |
| **Romset** | The archive is copied under its original name, with no extraction and no M3U. Required for arcade: `mslug.zip` must not become `Metal Slug.zip` |
| **M3U** | A playlist gathers the discs of the game |
| **Extraction** | The archive is extracted instead of being copied |
| **Conversion** | The external tool that will convert the game, or *None* |
| **Output** | What will be written. On hover: the list of files |
| **Status** | Ready, then Copying, Extracting or Converting, and finally Done, Skipped or Failed |
| **Error** | The reason of a failure, or a warning about a cover, followed by its [error code](Error-codes) |

The last column holds a button that **removes the game** from this rebase. It is also unchecked in the library.

<div align="center">
  <img alt="Choosing a conversion for one game" src="images/en/02b-rebase-conversion.png" />
</div>

### Values of the Output column

| Value | Meaning |
|---|---|
| Copy | The file is copied under the name of the game |
| Romset (original name) | The archive keeps its name |
| Extraction | The archive is extracted |
| 2 discs + M3U | The discs are numbered and gathered in a playlist |
| 2 versions | Several versions of the same game (PAL, NTSC, revision), named after their RomStation label, with no playlist |
| Game folder | DOS or Windows game: its whole folder is copied |
| Converted to .chd | The game goes through an external tool |
| No mapping | The architecture has no folder for this system: the game will be skipped |

### Setting one game apart

Romset, M3U, Extraction and Conversion are pre-filled by the architecture, and can be changed row by row for the current rebase. The architecture is not modified.

A switch shows what will happen **to this game**. When a rule does not apply to it, it is off and greyed out, and its tooltip tells why:

- M3U of a single-disc game
- Extraction of a romset, or when the chosen **Archives** mode applies to every game
- Extraction on and locked when a conversion takes care of it
- Conversion with no tool able to read the content of the game

---

## During the rebase

**Start** launches the copy. The top bar gives the overall progress, the speed and the time left. **Pause** suspends copies between two files, **Cancel** stops everything and deletes the file being written.

Before starting, RSRebase checks that the destination exists, that it has enough room, and reports the systems with no mapping.

**Show log** opens the [rebase log](Rebase-log), which can be followed live.

---

## At the end

<div align="center">
  <img alt="Rebase done" src="images/en/08-rebase-termine.png" />
</div>

<div align="center">
  <img alt="End message" src="images/en/07-rebase-termine-dialogue.png" />
</div>

A message sums up the result: games done, failed, skipped, and the number of folders whose metadata was written. The table keeps the status of each game. **Open folder** shows the destination in Explorer.

---

## What ends up on the card

Result of the rebase above, with the *ArkOS / dArkOS* architecture, covers and metadata enabled:

```
gba\
    Advance Wars.zip
    Castlevania- Aria of Sorrow.zip
    gamelist.xml
    images\
        Advance Wars-image.png
        Castlevania- Aria of Sorrow-image.png
n64\
    Super Mario 64.zip
    gamelist.xml
    images\
        Super Mario 64-image.png
psx\
    Alundra.m3u
    gamelist.xml
    .Alundra\
        Alundra.cue
        Alundra.bin
    images\
        Alundra-image.png
snes\
    EarthBound.zip
    Mega Man X.zip
    Secret of Mana.zip
    gamelist.xml
    images\
        EarthBound-image.png
        Mega Man X-image.png
        Secret of Mana-image.png
```

A multi-disc game follows the same principle, with an M3U that lists its discs:

```
psx\
    Chrono Cross.m3u
    .Chrono Cross\
        Chrono Cross (Disc 1).cue
        Chrono Cross (Disc 1).bin
        Chrono Cross (Disc 2).cue
        Chrono Cross (Disc 2).bin
```

- A cartridge stays in its zip, which the emulator reads
- A Playstation game is extracted. With the **Hidden folder** option of the architecture, its files go to a folder whose name starts with a dot, and the M3U at the root is the only entry EmulationStation lists
- The internal names of a multi-file archive are kept: a `.cue` refers to its `.bin` by name
- A character that Windows forbids in file names is replaced: `Castlevania: Aria of Sorrow` becomes `Castlevania- Aria of Sorrow`
- RSRebase never deletes anything on the destination
