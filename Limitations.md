**[Français](Limites) · English**

# Limitations

RSRebase copies RomStation games to another folder layout. This page tells what it does not do, to avoid bad surprises once the card is in the device.

---

## Game saves are not transferred

RSRebase does not read, copy or convert any save made in RomStation: neither in-game saves (memory cards, cartridge battery saves) nor save states.

On the device, a copied game therefore starts with no save. Saves stay in RomStation, where they keep working.

| | |
|---|---|
| **Why** | Each emulator stores its saves in its own way, and a file written by one emulator cannot always be read by another. A save state, in particular, is only valid for the emulator and version that created it |
| **Moving them by hand** | It is sometimes possible when the emulator on the device reads the same format. RSRebase does not handle it and guarantees nothing: keep a copy of the original files before trying |
| **Saves made on the device** | RSRebase does not touch them either. It deletes nothing on the destination |

> Not to be confused with the **Back up the existing file** option of the rebase window: it keeps a copy of the metadata file (`gamelist.xml`…) before completing it, and has nothing to do with game saves.

---

## BIOS files and emulators are not copied

RSRebase copies games, their covers and their metadata. The BIOS files some systems expect (Playstation, Neo-Geo, Dreamcast, Mega-CD…) have to be installed on the device as its system's documentation says. RomStation's emulators are not copied either.

---

## RSRebase copies, and never deletes anything

The RomStation library is never modified, and nothing is deleted on the destination. As a result:

- A game unchecked in a second rebase stays on the card. To remove it, delete it by hand
- A game whose name or layout changed is copied again, and the old copy stays in place. This applies, coming from 1.2.0, to multi-file games, arcade romsets and games sharing a title, and to any change of the **Hidden folder** setting of an architecture
- RSRebase does not sync two folders: it adds what is missing

---

## Archives

- Only **zip** archives are inspected and extracted. A game delivered as 7z or rar is copied as is, with no extraction or conversion
- An archive holding several `.bin` disc images without a `.cue` file is extracted as is: RSRebase only writes a `.cue` for a disc image delivered alone

---

## Conversion by external tool

- RSRebase ships no conversion tool: the executable of each tool has to be set, see [External tools](External-tools)
- A Dreamcast game delivered as **`.cdi`** is not converted to CHD: chdman does not read that format. The `.cdi` is copied or extracted as is, and Flycast reads it
- One conversion runs at a time. **Pause** suspends the copies, not a tool already started: it finishes its file
- Romsets (**Keep name**) and folder games (DOS, Windows) are never converted

---

## Target architectures

- Device tests were made on an **Anbernic RG353V running dArkOS**. The other default architectures follow each system's documentation and were not all tried on a device, *Onion / Miyoo Mini* and *Cocoon* in particular. Feedback goes through an [issue](https://github.com/Letalys/RomStationRebase/issues/new/choose), **Device or frontend report** template
- An architecture writes **a single metadata format**. For two frontends on the same card, run two rebases with two architectures
- With *ES-DE* and *Cocoon*, covers and metadata go to an `ES-DE` folder at the root of the destination, to be merged by hand with the one on the device
- The **hidden folder** (a single entry per game in EmulationStation) is only turned on for *ArkOS / dArkOS*. Frontends that show hidden files, ES-DE by default, get no benefit from it

---

## Metadata

Titles, descriptions, genres and dates come from the RomStation database. RSRebase fetches nothing from the Internet: a game with no description in RomStation will have none on the device.
