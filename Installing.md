**[Français](Installation) · English**

# Installing

## Requirements

- **Windows 10 or 11**, 64-bit
- **[RomStation](https://www.romstation.fr) installed**, launched at least once, with downloaded games
- About **350 MB** of disk space. The .NET 10 runtime ships with the application: neither .NET nor Java to install

Details, and what is needed depending on what you do (card reader, conversion tools, Internet), are on the [Requirements](Requirements) page.

---

## Download

The files are on the [Releases page of the GitHub repository](https://github.com/Letalys/RomStationRebase/releases/latest).

| Version | File | Description |
|---|---|---|
| **Installer** (recommended) | `RomStation-Rebase_x.x.x.msi` | Installs RSRebase with a shortcut and an uninstaller |
| **Portable** | `RomStation-Rebase_x.x.x.zip` | Extract it anywhere, then run `RomStationRebase.exe` |

Both versions ship the .NET 10 runtime: nothing else needs to be installed.

---

## Installing with the MSI

1. Double-click the downloaded `.msi` file
2. Follow the steps of the setup wizard
3. Keep the default install path, or choose another folder

> Windows may show a SmartScreen warning the first time the MSI runs. Click **More info**, then **Run anyway**.

---

## Portable version (ZIP)

1. Extract the content of the `.zip` to the folder of your choice
2. Run `RomStationRebase.exe`

---

## Where RSRebase keeps its data

Whatever the version, user data lives in:

```
%LOCALAPPDATA%\RomStationRebase\
```

| Item | Content |
|---|---|
| `user-preferences.json` | Language, theme, window sizes, last rebase settings |
| `app-state.json` | RomStation location, last update check |
| `database\` | Copy of the RomStation database, made again at every startup |
| `architectures\` | The target architectures, the default ones and your own |
| `tools\` | The external tools and the location of their executable |
| `logs\` | The rebase logs |
| `work\` | Work folder for conversions, emptied after use |

The **Open RSRebase data folder** button of the Settings leads there. Uninstalling RSRebase does not remove this folder.

---

## First launch

<div align="center">
<img width="520" height="480" alt="Splash" src="https://github.com/user-attachments/assets/7860ae70-d79d-4f69-87a1-3b9abaf878c8" />
</div>

**RomStation installed with its setup program**: RSRebase finds its folder in the Windows registry. Nothing to do.

**RomStation as a portable ZIP**: a window asks for the RomStation folder, the one that contains `RomStation.cfg`. The location is remembered.

---

## Updating RSRebase

### Knowing that a version is out

Once a day, after the library has loaded, RSRebase checks whether a newer version is published on GitHub. It downloads and installs nothing.

| Where | What shows |
|---|---|
| **Status bar** of the main window | **↑ Update available: 1.4.0**. A click opens the page of that version on GitHub |
| **Footer of the Settings window** | The installed version, followed by **Version 1.4.0 is available.** A click opens the same page |
| **Settings**, **About** section | The **Check for updates** button runs the check right away, and the date of the last check is recalled |

<div align="center">
  <img alt="Settings: version and updates in the window footer" src="images/en/05-parametres.png" />
</div>

Without an Internet connection, nothing shows at startup. The **Check for updates** button then answers "Unable to check for updates".

Every version is on the [Releases page](https://github.com/Letalys/RomStationRebase/releases), with its release notes.

### Installing the new version

Close RSRebase, then:

| Version | What to do |
|---|---|
| **MSI installer** | Download the new `.msi` and run it. It replaces the old version, with no need to uninstall first |
| **Portable ZIP** | Extract the new `.zip` and replace the content of the old folder. If the folder moves and `.rsrgp` files were associated, RSRebase fixes the association at startup |

Data does not live in the application folder: preferences, architectures, external tools and logs stay in `%LOCALAPPDATA%\RomStationRebase\`. Presets are files of yours, wherever you saved them.

### After updating

- A default architecture or tool added by the new version shows up at first launch
- Your architectures and tools are never overwritten, not even the default ones you modified. To get the fixes made to default architectures: **Restore default architectures**, in the [architecture editor](Target-architectures). Your custom architectures are kept

### Coming from 1.2.0

- Target architectures are no longer read from the install folder. At first launch, RSRebase copies its eight default architectures to `%LOCALAPPDATA%\RomStationRebase\architectures\`. An architecture written by hand in the old `config\architectures` folder has to be created again in the [architecture editor](Target-architectures)
- Multi-file games, arcade romsets and games sharing a title no longer get the same name as before. On a card filled by 1.2.0, they will not be recognized as already present and will be copied again. Single-file games keep their name

---

## Problems at startup

See the [Troubleshooting](Troubleshooting) page.
