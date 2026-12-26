# Changelog

## 2026-12-26 — Mount / spell icon error

### Fixed
- Lua error when casting a spell such as summoning a mount (`bad argument #1 to 'GetSpellBookItemTexture'`): spell icons are now requested through `C_Spell.GetSpellTexture`, which accepts spell names (`Compatibility.lua`). Confirmed working in game.

## 2026-12-25 — Version 1.4.75-octo1 import

### Fixed
- LibRangeCheck-3.0: reading the spellbook no longer fails. `BOOKTYPE_SPELL` exists on this client but the modern API expects a number.

### Repository
- Backup files are not part of the repository.
- Added the GPL-2.0 licence at the root and an English README describing how the addon works.
