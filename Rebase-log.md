**[Français](Journal-du-rebase) · English**

# Rebase log

Every rebase writes a detailed log to:

```
%LOCALAPPDATA%\RomStationRebase\logs\RSR_yyyymmdd_hhmmss.log
```

The name carries the date and time of the start. The thirty most recent logs are kept.

---

## The log window

<div align="center">
  <img alt="Rebase log" src="images/en/09-journal.png" />
</div>

**Show log**, at the bottom of the rebase window, opens the log of the running rebase, or the most recent one. The window is independent: it stays usable while the rebase runs, can be placed anywhere, and stays open after the rebase window is closed.

| Item | Role |
|---|---|
| **Filter** | Only shows the lines whose message contains the typed text: a game title, a file name |
| **Warnings and errors only** | Hides the information lines |
| **Follow** | Keeps the last line on screen while the log is being written. Scrolling up with the wheel turns it off |
| **Open…** | Shows an older log |
| **Open folder** | Shows the file in Explorer |

Warnings have a yellow background, errors a red one. The selected line is shown in full under the list. Selected lines are copied with Ctrl+C.

<div align="center">
  <img alt="Log filtered on one game" src="images/en/09b-journal-filtre.png" />
</div>

---

## What the log contains

**Configuration.** The RSRebase version, the RomStation location, the loaded preset, the destination, the architecture, every setting of the rebase window, and the executable of each external tool.

**Plan.** For each game: its target folder, then each file with its full source, its destination and its size, its M3U playlists and its cover.

**Run.** Every step with its time:

- start and end of each game, with its duration
- each file copied, extracted or converted, with its duration
- files already there, skipped
- CUE files written or fixed, M3U files written, covers copied
- retries, with the error that caused them
- for a conversion: the extraction to the work folder, the command line, what the tool printed, the progress by quarters, the size of the converted file
- metadata files written, and their backup
- pause, resume, cancel
- the summary: games done, failed, skipped, duration, volume, average speed

On failure, the log keeps the full error message of the system, more precise than the one in the **Error** column of the table, with the same [error code](Error-codes).

---

## File format

UTF-8 text, one line per event, three tab-separated fields:

```
2026-09-20 12:00:52.431	INFO	Alundra (Playstation): started
2026-09-20 12:01:07.902	INFO	.Alundra/Alundra.cue: written in 15.4 s
2026-09-20 12:01:08.115	WARN	images/Alundra-image.png: cover not copied. Access denied [RSR-5002]
```

Levels are `INFO`, `WARN` and `ERROR`. The file opens in any text editor, and can also be followed live in a tool such as CMTrace. Messages are written in the language of the interface.

---

## Reporting a problem

For an [issue](https://github.com/Letalys/RomStationRebase/issues/new/choose) about a rebase that went wrong, attach the log: it contains the configuration and the original error.

If RSRebase hits an unexpected error and closes, the detail is written to a `RSR_crash_….txt` file in the same `logs` folder.
