**[Français](Présélections) · English**

# Presets

A **preset** is a `.rsrgp` file (*RomStation Rebase Game Preset*) that stores:

- the checked games
- every setting of the rebase window: destination, architecture, archives, covers, metadata, conversions, duplicates, concurrent copies, retries
- the rules changed game by game: Romset, M3U, Extraction, Conversion

It brings a working setup back without checking everything again: "my games for the Anbernic", "the kids' card", "full backup to the NAS".

---

## The Preset area

<div align="center">
  <img alt="Preset area" src="images/en/01c-zone-preselection.png" />
</div>

To the right of the logo, the **Preset** area shows the name of the loaded file, or *None loaded*, and gathers its actions:

| Button | Effect |
|---|---|
| **Open…** (Ctrl+O) | Loads a `.rsrgp` file: its games are checked, its settings kept for the next **Rebase to…** |
| **Save** (Ctrl+S) | Saves to the loaded file. With no file loaded, asks for a name |
| Arrow to the right of **Save** | **Save as…** (Ctrl+Shift+S) |
| **Close** | Closes the preset and unchecks its games |

Opening a preset opens no window: the result shows in the library, and **Rebase to…** is still yours to click.

The name of the preset appears in the title bar, followed by a dot as long as changes are left to save. RSRebase offers to save before quitting, opening another preset or closing it.

---

## In the rebase window

**Save this configuration**, next to **Start**, saves the games and the settings as they are set in the window. The arrow gives **Save as…**.

When a preset is loaded, a banner recalls it under the destination. Its settings belong to it: they do not replace the last settings used without a preset.

---

## Opening a preset with a double-click

`.rsrgp` files are associated from within RSRebase, whether the application comes from the MSI installer or from the ZIP. The installer does not create the association.

The first time a preset is saved, RSRebase offers to create it:

<div align="center">
  <img alt="Offer to associate .rsrgp files" src="images/en/12-association.png" />
</div>

The question is asked only once. It does not show if a copy of RSRebase is already associated.

At any time, in **Settings**, **Presets** section, the **Associate .rsrgp files with RomStation Rebase** button does the same.

| | |
|---|---|
| **Rights** | No administrator rights. Run RSRebase normally, not "as administrator" |
| **Scope** | The current Windows account. On a shared PC, each account creates its own |
| **Several copies of RSRebase** | Files open with the copy associated last. Settings tell which one |
| **Copy moved or updated** | If the associated executable no longer exists, RSRebase fixes the association at startup |

`.rsrgp` files then get their own icon in Explorer, and a double-click starts RSRebase and opens the preset. If RSRebase is already running, the open window loads it. A running rebase is never interrupted: the preset opens once the rebase window is closed.

**Remove the .rsrgp file association** undoes that link. Do it before uninstalling RSRebase or deleting the folder of the ZIP version: uninstalling does not remove the association.

If it fails, the message carries the code [RSR-6006](Error-codes).

---

## When the library has changed

The games of a preset are identified by their RomStation identifier. On opening, RSRebase compares the file with the library and reports the differences in a single dialog, **before changing anything**:

<div align="center">
  <img alt="Preset discrepancies" src="images/en/10-preselection-ecarts.png" />
</div>

| Mention | Meaning |
|---|---|
| **IGNORED** | Games missing from the library. They will be removed from the preset at the next save |
| **FOUND** | Games recognized by their title and system, their identifier having changed |
| **REPLACED** | The architecture of the preset no longer exists: the default architecture takes its place |
| **TO CHECK** | Destination folder not found (media unplugged), or file created by a more recent version of RSRebase |

**Continue** opens the preset, **Cancel opening** changes nothing.

---

## The file

A `.rsrgp` is a text file in JSON format, which can be copied, renamed or shared. `.rsr` files written by a development version still open, through **Open…**. On another machine, games are found by their RomStation identifier, then by their title and system.
