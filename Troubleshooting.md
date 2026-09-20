**[Français](Dépannage) · English**

# Troubleshooting

This page lists the most common situations and how to solve them. Every RSRebase error message ends with a code, such as `[RSR-3004]`: the [Error codes](Error-codes) page lists them all.

If the problem is not here, open an issue on the [GitHub repository](https://github.com/Letalys/RomStationRebase/issues/new/choose), and attach the [rebase log](Rebase-log).

---

## At startup

### RomStation is not detected (RSR-1001)

**Message shown:** *RomStation was not detected on this machine. If you are using the portable ZIP version, please manually indicate the folder where RomStation is located.*

**Possible causes:**
- RomStation is installed as a portable ZIP: the Windows registry does not hold its location
- RomStation was uninstalled or moved since RSRebase was last used

**Solution:** click **Browse…** and select the root folder of RomStation, the one that contains `RomStation.cfg`. The path is remembered.

---

### The RomStation database is not initialized (RSR-1002)

**Message shown:** *RomStation's database has not been initialized.*

**Cause:** RomStation was never launched on this machine. Its database is created at its first startup.

**Solution:** launch RomStation once, let it start completely, then restart RSRebase.

---

### The RomStation database is locked (RSR-1004)

**Message shown:** *Database is locked by another process. Close DBeaver or any tool accessing the database and retry.*

**Cause:** RomStation, or a database tool such as DBeaver, is open at the same time as RSRebase.

**Solution:** close RomStation and any tool reading its database, then restart RSRebase.

---

### Corrupted configuration file (RSR-1005, RSR-1006)

**Message shown:** *app-state.json is corrupted. RSRebase needs to recreate it…* or *user-preferences.json is corrupted. Reset to default preferences?*

**Solution:**
- For `app-state.json`: click **Continue**. RSRebase recreates the file and finds RomStation again
- For `user-preferences.json`: click **Reset**. Language, theme and last rebase settings return to their default values

---

### No target architecture defined (RSR-2005)

**Message shown:** *No target architecture defined. Rebase unavailable.*

**Cause:** every architecture was deleted.

**Solution:** open **Settings**, **Edit preconfigured architectures…**, then **Restore default architectures**.

---

## During a rebase

### The destination folder is invalid or not found (RSR-2002, RSR-2003, RSR-2010)

**Cause:** the typed path is incomplete or relative, or the media (USB drive, SD card, external disk) is no longer connected.

**Solution:** check that Windows sees the media, then use **Browse…** to pick the destination again.

---

### Not enough disk space (RSR-2007, RSR-2008, RSR-3004)

**Cause:** the destination does not have room for the selected games. The announced size accounts for extraction: an extracted game takes more room than its archive.

**Solution:** free some space, reduce the selection, or choose **Never extract** if the target reads archives.

The **Not enough space in the work folder** message is about the local disk: a conversion needs room for the largest game, extracted, in `%LOCALAPPDATA%\RomStationRebase\work`.

---

### Some games end up as "Failed" (RSR-3xxx)

- Look at the **Error** column of the table: the code at the end of the message leads to the [Error codes](Error-codes) page. The [rebase log](Rebase-log) keeps the full error message
- If several games show "source file not found" (RSR-3001): run **Sync RomStation DB**, the library changed since startup
- If the error comes from the destination: check that the media is connected, that there is room left and that it is not write-protected

---

### Games are marked "No mapping"

**Cause:** the chosen architecture has no folder for their system. Those games are skipped.

**Solution:** add the system in the [architecture editor](Target-architectures), with its target folder.

---

### The Conversion column only offers "None"

**Possible causes:**
- The executable of the tool is not set: open **Manage external tools…**
- No tool reads the content of the game. This is the case of a Dreamcast game shipped as `.cdi`, which chdman does not convert: it is copied as is, and the emulator reads it
- The game is a romset or a game in a folder

---

### A conversion fails (RSR-4xxx)

The log keeps the command line and what the tool printed. Common causes:

- Tool version too old: the **Test** button of the tools window reports it
- Local disk full
- Incomplete RomStation archive

The game is marked **Failed**, nothing is written to the destination for it, and the other games carry on.

---

## On the device

### The copied games do not show up

- Check that the card is the one the device reads for games. Under ArkOS and dArkOS with two cards, the games are on the second one
- In EmulationStation, **UI SETTINGS** menu: **START ON SYSTEM** and **HIDE SYSTEM VIEW** can limit the display to a single system
- Restart EmulationStation or reboot the device so that it reads the folders again

---

### A game shows up several times, or as a folder to open

**Cause:** EmulationStation lists the M3U and each of its discs, or the folder of an extracted game.

**Solution:** enable **Hidden folder for multi-file games** in the architecture, see [Target architectures](Target-architectures). On the device, the EmulationStation option that shows hidden files must stay off. Games copied before that change stay where they were: RSRebase deletes nothing.

---

### A Playstation or Dreamcast game does not start

- Check that the system is marked **Extract** in the architecture: a CUE and its BIN inside a zip do not load
- A multi-disc game is launched through its `.m3u` file
- Swapping discs in game: open the RetroArch menu, then **Disc Control**. On an Anbernic RG353V running dArkOS, the menu opens with **Select + X**

---

### My RomStation saves are not on the device

This is expected: RSRebase transfers neither in-game saves nor save states. They stay in RomStation. Details are on the [Limitations](Limitations) page.

---

### An arcade game does not start

**Likely cause:** the system is not marked **Keep name**. FBNeo and MAME refuse a renamed romset.

**Solution:** enable **Keep name** for arcade, Neo-Geo, Naomi and Atomiswave in the architecture. Also check that the expected BIOS (`neogeo.zip` for example) is present on the device.

---

## During a sync

### The sync fails: database locked (RSR-1009)

**Solution:** close RomStation and any tool reading its database, then run **Sync RomStation DB** again.

---

## In the game details

### "Open folder": folder not found

**Cause:** the game was moved or deleted in RomStation since the last sync.

**Solution:** run **Sync RomStation DB**.

---

## After updating RSRebase

### A default architecture was fixed, but mine did not change

Architectures live in the user data folder, and an update does not overwrite them. **Restore default architectures**, in the architecture editor, takes the versions of the new release. Custom architectures are left alone, changes made to a default architecture are lost.

---

## The application closes on an error (RSR-9001, RSR-9003)

The detail of the error is written to a `RSR_crash_….txt` file, in `%LOCALAPPDATA%\RomStationRebase\logs`. Attach it to the issue.

---

## Problem not listed

Open an issue on the [GitHub repository](https://github.com/Letalys/RomStationRebase/issues/new/choose) with:
- The RSRebase version, shown in **Settings**, **About** section
- The RomStation version
- The steps to reproduce the problem
- The error message shown with its code, and the rebase log if it is about a copy

The **Bug report** template, offered when opening an issue, asks for these one by one.
