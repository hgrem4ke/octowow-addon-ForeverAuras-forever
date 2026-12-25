<!-- export-addons-octowow -->
# ForeverAuras — OctoWoW Forever

ForeverAuras displays anything you want to watch — buffs, debuffs, cooldowns, resources, alerts — as icons, bars, text or textures that you design yourself. It is a fork of M33kAuras, itself derived from WeakAuras.

Target client: OctoWoW Forever (interface 16001).

## How it works

Each display is called an **aura**. An aura is made of:
1. a **type** (icon, bar, text, texture, progress texture, stop motion, model, or a group / dynamic group of other auras);
2. one or more **triggers** saying when it is shown (a buff is present or missing, a cooldown, a unit's state, the cooldown viewer, boss mod timers, custom code...);
3. **load conditions** (class, spec, zone, combat...) so only relevant auras run;
4. **conditions, animations and actions** that change its look or play a sound when something happens.

### Modules
| Folder | Role |
|---|---|
| `ForeverAuras` | The engine that runs your auras |
| `ForeverAurasOptions` | Editor window, loaded when you open it |
| `ForeverAurasTemplates` | Ready-made templates |
| `ForeverAurasModelPaths` | 3D model list for model displays |
| `ForeverAurasArchive` | History storage used by the editor |

### Importing
Type `/fa`, choose **Import** and paste a shared string (for example `!WA:2!...`). Strings made for other game versions may use spells or functions that do not exist here.

### Limits of this client
The modern client hides some aura and combat information from addons during combat, so a trigger that works out of combat may not see the same data in combat.

## Commands

`/fa`, `/wa` or `/foreverauras` open the editor. Sub-commands: `help`, `minimap`, `unloadall`, `unloadgroup <text>`, and performance profiling (`pstart`, `pstop`, `pprint`, `pfocus <name>`, `memscan`).

## Installation

1. On GitHub, use **Code → Download ZIP** and unzip it.
2. Copy `ForeverAuras`, `ForeverAurasOptions`, `ForeverAurasArchive`, `ForeverAurasModelPaths`, `ForeverAurasTemplates` into `_forever_\Interface\AddOns` inside your game folder.
3. Restart the game completely (a `/reload` is not enough for new files).

## Credits

m33shoq, the M33kAuras and WeakAuras contributors — version 1.4.75-octo1. See `ForeverAuras/NOTICE.txt`.

## Licence

GPL-2.0 (see `LICENSE`). This repository is a modified version. Bundled libraries, fonts and media keep their own licences.

See [CHANGELOG.md](CHANGELOG.md) for the history of this repository.
