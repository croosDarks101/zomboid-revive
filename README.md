# pz-revive

Revive a dead **Project Zomboid Build 42 single-player** character on Windows, Linux, or macOS.

It fixes the classic problem where you set `isDead = 0` in `players.db` and the character still
dies the instant you load in: the real health is stored inside the binary `data` blob, and a dead
character's body health is 0. This tool rewrites that blob to full health, clears all wounds,
bleeding, bites, zombie infection, fever and food sickness, then verifies everything.

Features: cross-platform game-running detection, automatic Zomboid folder discovery, support for
worldversions 249–253 (up to 42.23.0) in addition to 247 (B42.20), a confirmation prompt, and a
`list` command.

## Requirements

- Python 3.8 or newer (standard library only — nothing to `pip install`)
- Project Zomboid **closed** while the tool runs
- A local single-player save (Build 42, worldversion 247 or 249–253). Tested on 247 and 253
  (game 42.23.0); 249–252 use the same layout for the body-damage data this tool edits.
  Build 41 saves (worldversion 195) are not supported.

## Windows: easiest way

1. Close Project Zomboid.
2. Double-click **`Revive.bat`**.
3. It finds your Zomboid folder (`%USERPROFILE%\Zomboid`) and the newest save, shows the character
   and its state, and asks `Back up this save and revive this character? [y/N]`.
4. Type `y` and press Enter.
5. Start Project Zomboid and press **Continue**.

If Python is not installed, install it from <https://www.python.org/downloads/> (tick
"Add python.exe to PATH").

## Command line

Works the same on Windows (`python` or `py`) and Linux/macOS (`python3`).

```text
python pz_revive.py                              interactive revive of the newest save (same as Revive.bat)
python pz_revive.py list                         list all saves and whether each character is alive/dead
python pz_revive.py inspect                      read-only report for the newest save (changes nothing)
python pz_revive.py revive --yes                 revive without asking
python pz_revive.py revive --save "C:\Users\You\Zomboid\Saves\Sandbox\2026-12-19_20-18-49"
python pz_revive.py revive --zomboid-dir "D:\Games\Zomboid"
python pz_revive.py revive --player-name "Rudolph McElroy"
python pz_revive.py revive --force-version       try an untested worldversion anyway
```

On Linux/macOS you can also run `./revive.sh` (same as `revive`).

| Option | Meaning |
|---|---|
| `--save PATH` | Save folder (or its `players.db`). Default: the most recently modified local save with a `players.db`. |
| `--zomboid-dir PATH` | Your Zomboid data folder. Auto-detected (`%USERPROFILE%\Zomboid`, `~/Zomboid`, and common Steam Proton prefixes on Linux). |
| `--player-name NAME` / `--player-id N` | Pick a character when a save has more than one local player. |
| `--backup-root PATH` | Where to put backups. Default: `<Zomboid folder>/revive-backups`. |
| `--yes`, `-y` | Skip the confirmation question. |
| `--force-version` | Allow reviving a save whose `worldversion` is not in the tested set. Strict layout verification still runs. |

## What it does when reviving

1. Confirms Project Zomboid is not running (Windows: checks `ProjectZomboid*.exe` and `javaw/java`
   command lines; Linux: `/proc`; macOS: `ps`).
2. Reads `players.db` read-only, runs SQLite `integrity_check`, and checks the save schema.
3. Parses the player's `data` blob and requires **exactly one** valid Build 42 body-damage block.
4. Errors out for an untested `worldversion` unless `--force-version` is passed.
5. Creates a timestamped backup **before** changing anything.
6. Sets `localPlayers.isDead = 0`.
7. Rebuilds the body-damage records at full health: all 17 body parts at 100, no wounds, bleeding,
   bites, burns, fractures, zombie infection or fever; resets physical danger stats
   (pain, poison, sickness, food sickness, wetness, discomfort, temperature, zombie fever/infection).
8. Leaves inventory, XP, traits, position and all other stats untouched (verified byte-for-byte).
9. Commits once, reruns `integrity_check`, and re-parses the stored blob to verify body health 100.

If the character is already alive with positive body health, it does nothing and says so.

## Backup and restore

Each revive creates a folder such as:

```text
<Zomboid folder>\revive-backups\zomboid-revive-20261221-224515\
    players.db.before          raw database before the edit
    players.db-journal.before  (only if a journal file existed)
    save-before-revive.tar.gz  full save folder archive
    manifest.json              hashes, player info, old health values
```

To undo: close the game, then copy `players.db.before` over
`<Zomboid folder>\Saves\<Mode>\<Save folder>\players.db` (or extract the archive).

## Limitations

- Local single-player only (`localPlayers` table). Multiplayer/server characters are not supported.
- Does not resurrect characters stored only in `networkPlayers`.
- Only works with the Build 42 player-blob layout (worldversion 247 and 249–253 accepted by
  default). Build 41 saves are not supported. If a future game update changes the layout, the
  strict parser will refuse instead of guessing — run `list` / `inspect` to check.
- Clears zombie infection so a bite cannot kill the character again. If you *wanted* to stay
  infected, do not use this.
- If the save cannot be backed up, nothing is changed.
- Not affiliated with The Indie Stone. Keep your backups.

## Files

| File | Purpose |
|---|---|
| `pz_revive.py` | The tool (single file, Python 3.8+, standard library only). |
| `Revive.bat` | Windows double-click launcher (runs the script, pauses at the end). |
| `revive.sh` | Linux/macOS launcher. |
| `README.md` | This file. |
