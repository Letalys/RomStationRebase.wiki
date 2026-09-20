**[Français](Utilisation) · English**

# Usage

## The library

<div align="center">
  <img alt="Library" src="images/en/01-bibliotheque.png" />
</div>

- **Top**: the **Preset** area, then the **Sync RomStation DB**, **Select all**, **Deselect all**, **Rebase to…** and **Settings** buttons
- **Left**: the systems of the RomStation library, with the number of games of each one
- **Center**: the games, as a mosaic of covers or as a detailed list
- **Right**: the A-Z rail, to jump to a letter
- **Bottom**: the status bar, with the number of selected games, the date of the last sync and the **Update available** link when a new version exists, see [Updating RSRebase](Installing#updating-rsrebase)

<div align="center">
  <img alt="Library as a list" src="images/en/01b-bibliotheque-liste.png" />
</div>

---

## Syncing the library

RSRebase works on a copy of the RomStation database, made again at every startup. The **Sync RomStation DB** button makes it again without restarting the application, for example after downloading games in RomStation.

> RomStation must be closed during the sync.

---

## Browsing and filtering

- **By system**: check or uncheck a system in the left list. **Show empty consoles** also shows the systems without games
- **By title**: the **Search a game…** field
- **By letter**: the A-Z rail on the right
- **Sort**: the **Sort** menu, by title or by system
- **Display**: the two icons at the top right switch between mosaic and list. In mosaic mode, the **Size** menu offers Normal and Large
- **Issues only**: shows only the games without a cover or whose file is missing. The button only appears when the library contains some

---

## Game details

<div align="center">

<img width="822" height="694" alt="Gamedetails-view" src="https://github.com/user-attachments/assets/78d9b9ff-a590-4196-b85a-acfef64c7e48" />

</div>

The detail window opens with a **double-click** on a game, or with the **eye icon** that appears on hover. Two buttons open the game page on the RomStation website and its folder in Explorer.

---

## Selecting games

Checking the box of a game adds it to the next rebase.

- **Check all** and **Uncheck all**, at the bottom of the systems list, show or hide every system. They do not change which games are selected
- **Select all** and **Deselect all**, at the top, act on the games shown

**Hiding a system does not uncheck its games.**

- The **N games selected** badge counts every checked game, including those hidden by filters. Its cross clears the whole selection
- Each system of the list shows its own number of checked games

To get a selection back from one time to the next, see [presets](Presets).

---

## Starting a rebase

**Rebase to…** opens the rebase window with the checked games: see [The rebase](The-rebase).

---

## Settings

<div align="center">
  <img alt="Settings" src="images/en/05-parametres.png" />
</div>

| Section | Content |
|---|---|
| **General** | Interface language: automatic, French or English. Changing the language requires restarting the application |
| **Display** | Light or dark theme, applied right away |
| **Locations** | Open the install folder, the RSRebase data folder, the RomStation folder |
| **Preconfigured target architectures** | Open the [architecture editor](Target-architectures) and the [external tools](External-tools) window |
| **Presets** | Associate `.rsrgp` files with RSRebase, see [Presets](Presets) |
| **About** | GitHub repository, wiki, update check |
