**[Français](Outils-externes) · English**

# External tools

Some targets prefer another format than the one RomStation provides. The most common example: RomStation ships Dreamcast games as GDI, several files per disc, when a single CHD file, smaller, suits a handheld better. RSRebase can do that conversion during the rebase, by driving an external tool.

> RSRebase does not ship any of these programs: it is up to the user to point at the executable of each tool. The emulators installed by RomStation already contain two of them, chdman and DolphinTool: RSRebase finds them and suggests their location, you only have to accept it.

---

## The default tools

| Tool | Converts | Program | Minimum version |
|---|---|---|---|
| **chdman: CD to CHD** | `.gdi`, `.cue`, `.toc`, `.nrg` to `.chd` (Dreamcast, Playstation, Saturn, Mega-CD…) | `chdman.exe` | MAME 0.230 |
| **chdman: DVD to CHD** | DVD `.iso` to `.chd` (Playstation 2) | `chdman.exe` | MAME 0.255 |
| **chdman: PSP to CHD** | PSP `.iso` to `.chd`, with the block size PPSSPP requires | `chdman.exe` | MAME 0.255 |
| **maxcso: PSP to CSO** | PSP `.iso` to `.cso` | `maxcso.exe` | |
| **DolphinTool: GameCube and Wii to RVZ** | `.iso`, `.gcm`, `.gcz`, `.wbfs` to `.rvz` | `DolphinTool.exe` | |

All these conversions are lossless.

### Where to find these programs

- **chdman** comes with [MAME](https://www.mamedev.org/release.html)
- **DolphinTool** comes with [Dolphin](https://dolphin-emu.org/download/)
- **maxcso** can be downloaded from [its GitHub page](https://github.com/unknownbrackets/maxcso/releases)

Often there is nothing to download: **the emulators RomStation installs already contain chdman (in its MAME) and DolphinTool (in its Dolphin)**. RSRebase reads their location in the RomStation database and suggests it.

---

## Pointing at an executable

<div align="center">
  <img alt="External tools" src="images/en/04-outils-externes.png" />
</div>

The window opens with **Manage external tools…**, from the rebase window, the architecture editor or the Settings.

1. Select a tool in the left list. Its state is **Ready** or **Executable not set**
2. If RSRebase found the program, click **Use this location**. Otherwise, **Browse…** and pick the `.exe` file
3. **Test** runs the tool to read its version. The result shows the version, or reports a version that is too old
4. **Save**

Each tool has its own location, even when several share the same program: the three chdman tools are set one by one.

When RomStation updates an emulator, it changes its folder. RSRebase then follows the location into the new folder of the same emulator.

---

## Choosing what gets converted

**Per system, in the architecture.** The **Conversion** column of the [architecture editor](Target-architectures) gives a tool to every game of a system. No default architecture enables a conversion: it is a choice to make.

**Per game, in the rebase window.** The **Conversion** column of the table is pre-filled by the architecture and can be changed row by row. The list only offers the tools whose executable is set **and** that can read the content of the game. With no usable tool, it only offers *None*.

The **Convert files with external tools** switch of the Files card turns every conversion of the rebase on or off. When a tool set by the architecture has no executable, a red message says so, and the games concerned are copied without conversion.

A romset and a game in a folder (DOS, Windows) are never converted.

---

## How a conversion goes

1. The archive of the game is extracted to a work folder on the local disk: `%LOCALAPPDATA%\RomStationRebase\work`
2. The tool runs there. Its progress feeds the bar and the time left
3. Only the converted file is copied to the destination, under the name planned for the game
4. The work folder is emptied

Nothing is written to the destination until the tool has succeeded. One conversion runs at a time, while copies carry on. **Cancel** stops the tool and deletes its partial file. A tool that stops writing anything for too long is stopped. A failed conversion is not retried.

The M3U, the metadata, the cover and the duplicate detection all point to the converted file. The [rebase log](Rebase-log) keeps the command line and what the tool printed.

> The local disk needs room for the largest game to convert, extracted. RSRebase checks it before starting.

### Special cases

- **Dreamcast as `.cdi`**: chdman cannot read this format. The game is copied as is, and Dreamcast emulators read it
- **CUE naming a missing BIN**: in many RomStation archives, the BIN was renamed but the CUE still names the old one. RSRebase fixes the `FILE` line before running the tool
- **Playstation and the `.sbi` file**: European games protected by LibCrypt come with a `.sbi`. It is copied next to the converted file, under the same name
- **Pause**: it takes effect between two files, not in the middle of a conversion

---

## Advanced settings

**Show advanced settings**, under the Executable card, unfolds the full description of the tool: what it can read, its command line, and how its work is followed. For a default tool, there is nothing to change there. This is where you describe your own tool, after **Add** or **Duplicate**.

<div align="center">
  <img alt="Advanced settings of a tool" src="images/en/04b-outils-avances.png" />
</div>

### General

| Field | Role |
|---|---|
| **Label** | The name shown in the list, in the Conversion column of the architecture editor and in the one of the rebase window |
| **Description** | One line that tells what the tool converts |
| **Executable name** | The file name alone, for example `chdman.exe`. RSRebase uses it to find the program in the RomStation emulators. The full path is set in **Location** |

### Conversion

| Field | Role |
|---|---|
| **Input extensions** | The files the tool can read, separated by spaces: `.gdi .cue .toc .nrg`. For a game shipped as an archive, the main file of the archive must carry one of these extensions. A game whose content does not match does not offer this tool |
| **Output extension** | The extension of the converted file: `.chd`. This is the file the M3U, the metadata and the cover then point to |
| **Arguments (one per line)** | The command line, one argument per line. Each line is passed as is to the program, with no quotes and no command interpreter: a game name with spaces or special characters is not a problem |

### Monitoring

| Field | Role |
|---|---|
| **Progress read on** | The stream where the tool writes its progress: standard output (`stdout`), error output (`stderr`), or both. chdman writes to `stderr` |
| **Progress pattern** | Regular expression whose first group captures a percentage. For chdman: `(\d+(?:\.\d+)?)% complete`. With no pattern, the progress bar only moves at the end of the conversion |
| **Success exit codes** | The exit codes that mean everything went well, separated by spaces. `0` most of the time |
| **Version arguments (one per line)** | What the **Test** button runs to make the tool talk: `-help`, `--version`… |
| **Version pattern** | Regular expression whose first group captures the version number in what the tool answered |
| **Minimum version** | The test fails below this version, with the `RSR-4008` code. Empty: no requirement |

During a rebase, a tool that stops writing anything for too long is stopped (`RSR-4006`), an unexpected exit code gives `RSR-4004`, and a tool that ends without producing its file gives `RSR-4005`. See the [error codes](Error-codes).

### Argument markers

| Marker | Replaced by |
|---|---|
| `{input}` | The file to convert |
| `{output}` | The file to produce |
| `{inputDir}`, `{outputDir}` | Their folders |
| `{base}` | The file name without extension |
| `{threads}` | The number of processor cores |

Example, the command line of *chdman: CD to CHD*, visible on the screenshot:

```
createcd
-i
{input}
-o
{output}
-f
```

The tools live in `%LOCALAPPDATA%\RomStationRebase\tools\`. **Restore default tools** puts the five original tools back to their initial state, without touching yours.
