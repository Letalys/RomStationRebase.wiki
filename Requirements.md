**[Français](Prérequis) · English**

# Requirements

What you need before installing RSRebase. In short: **Windows 10 or 11, 64-bit, RomStation installed and launched at least once, with games downloaded in it**.

---

## Required

| Need | Detail |
|---|---|
| **Windows 10 or 11, 64-bit** | RSRebase is a Windows application. There is no 32-bit, macOS or Linux version |
| **[RomStation](https://www.romstation.fr) installed** | From its setup program or as a portable ZIP. RSRebase reads the library of that installation, on the same machine |
| **RomStation launched at least once** | Its database is created at its first startup |
| **Games downloaded in RomStation** | RSRebase copies the files present on the disk: a game that is only listed in RomStation has nothing to copy |
| **About 350 MB of disk space** | For the application, which ships its .NET 10 runtime: nothing else to install, neither .NET nor Java |
| **A writable destination** | SD card, USB drive, disk or folder, with room for the chosen games. An extracted game takes more room than its archive: the rebase window tells the size before starting |

No administrator rights are needed to use RSRebase. The MSI installer asks for them to write to `Program Files`; the ZIP version never does.

---

## Depending on what you do

| Need | For |
|---|---|
| **RomStation closed** | Syncing the database (**Sync RomStation DB**): its database accepts one connection at a time |
| **An SD card reader** | Filling the card of a handheld. An exFAT or FAT32 card is fine |
| **chdman, DolphinTool or maxcso** | [Conversion by external tool](External-tools), optional. chdman and DolphinTool are already in the MAME and Dolphin emulators RomStation installs |
| **Room on the local disk** | Conversions: they go through a work folder, the size of the largest converted game, extracted |
| **An Internet connection** | The update check, at startup, which queries GitHub. RSRebase works without it |

---

## Before the first launch

1. Install [RomStation](https://www.romstation.fr) if it is not there yet, and launch it once until its library shows
2. Download at least one game in it
3. Close RomStation, then [install RSRebase](Installing)

If RSRebase cannot find RomStation or its database at startup, the [Troubleshooting](Troubleshooting) page tells what to do. What RSRebase does not do (game saves, BIOS files…) is on the [Limitations](Limitations) page.
